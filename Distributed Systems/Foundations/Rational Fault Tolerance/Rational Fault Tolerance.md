---
aliases:
  - BAR Model
  - BAR Fault Tolerance
  - Rational Consensus
  - Baiting Consensus
  - Existential Honesty
tags:
  - distributed-systems
  - foundations
  - fault-tolerance
  - consensus
  - game-theory
  - incentives
  - mechanism-design
  - proof-of-stake
status: complete
sources:
  - https://www.cs.utexas.edu/~lorenzo/papers/sosp05.pdf
  - https://www.cs.utexas.edu/~lorenzo/papers/clement08Bar.pdf
  - https://www.usenix.org/legacy/event/osdi06/tech/full_papers/li/li_html/index.html
  - https://www.usenix.org/legacy/events/osdi08/tech/full_papers/li_h/li_h_html/index.html
  - https://www.usenix.org/legacy/event/nsdi07/tech/piatek/piatek_html/index.html
  - https://www.cs.cornell.edu/home/halpern/papers/stoc04.pdf
  - https://www.cs.huji.ac.il/~dolev/pubs/dg53.pdf
  - https://www.cs.huji.ac.il/%7Edolev/pubs/ADH-TCC08.pdf
  - https://people.reed.edu/~agroce/ICALP2012.pdf
  - https://www.ifaamas.org/Proceedings/aamas2020/pdfs/p43.pdf
  - https://arxiv.org/pdf/2105.04357
  - https://gramoli.github.io/pubs/TRAP-AsiaCCS2022.pdf
  - https://arxiv.org/pdf/2405.07557
  - https://arxiv.org/pdf/2603.23458
  - https://arxiv.org/html/2503.16783v3
  - https://arxiv.org/abs/2503.16783v2
  - https://arxiv.org/html/2611.24586v1
  - https://eprint.iacr.org/2024/1799.pdf
  - https://arxiv.org/abs/2612.30737
  - https://arxiv.org/abs/2510.25144v1
  - https://eprint.iacr.org/2026/1234
  - https://docs.anza.xyz/proposals/timely-vote-credits
  - https://www.anza.xyz/blog/feature-gate-spotlight-timely-vote-credits
  - https://cointelegraph.com/news/solana-passes-proposal-speed-up-transactions
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Kinds of Node|Three Kinds of Node]]
    - [[#What Counts as Stable|What Counts as Stable]]
    - [[#How Many Nodes It Takes|How Many Nodes It Takes]]
    - [[#It Depends What They Want|It Depends What They Want]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Making Every Step Worth Taking|Making Every Step Worth Taking]]
    - [[#BAR Gossip: Trading With Strangers|BAR Gossip: Trading With Strangers]]
    - [[#The Free-Rider Inside a Committee|The Free-Rider Inside a Committee]]
    - [[#Baiting: Paying a Traitor to Talk|Baiting: Paying a Traitor to Talk]]
    - [[#Why One Baited Vote Is Not a Blockchain|Why One Baited Vote Is Not a Blockchain]]
    - [[#CoBRA: Finalize No More Than You Can Fine|CoBRA: Finalize No More Than You Can Fine]]
    - [[#Existential Honesty: No Honest Validator at All|Existential Honesty: No Honest Validator at All]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Classic fault tolerance counts bad nodes and trusts the rest. Rational fault tolerance trusts nobody's goodwill: it assumes most nodes do whatever pays best, and designs the protocol so that following it is what pays best.*

- **Three kinds of node.** The *BAR* model (2005) splits nodes into **B**yzantine (anything goes), **A**ltruistic (follows the rules regardless) and **R**ational (follows the rules only while that pays) ([Aiyer et al., SOSP 2005](https://www.cs.utexas.edu/~lorenzo/papers/sosp05.pdf)).
- **Correct protocols can fail with rational nodes.** A textbook broadcast protocol loses safety once several nodes each skip a little relay work to save bandwidth ([Clement et al., 2008](https://www.cs.utexas.edu/~lorenzo/papers/clement08Bar.pdf)).
- **Fines alone have a ceiling.** Slashing deters a double spend only if the loot is smaller than the stake lost. A single agreement has bounded loot. A chain that keeps finalizing blocks doesn't, unless something caps it.
- **Three modern answers.** *TRAP* pays one conspirator to expose the others. *CoBRA* caps how much value can become final before a fork would be noticed. *Existential honesty* has clients compare notes through a full node before they accept anything.
- **The price is timing.** CoBRA proves that with a full third of validators Byzantine, a *single* rational validator is enough to break a quorum protocol under partial synchrony, if clients just trust certificates. The two chain-level fixes both assume a known bound on network delay.
- **Where it is now (Dec 26, 2026).** An active research area, with new preprints in November and December 2026. I found no production chain that claims one of these proofs. What production does have is a record of rational behavior, such as Solana validators delaying votes for extra credits until the reward rule changed.

## ***The Problem***

---

*Calling a selfish node "Byzantine" is safe but wasteful, and calling it "honest" is wrong. If everyone is a little selfish, neither label leaves you with a proof.*

[[Byzantine Fault Tolerance]] works by counting. With $n = 3f+1$ nodes, up to $f$ may do anything and the other $2f+1$ follow the protocol to the letter. That is reasonable when one company runs all the machines. It is a strange thing to assume when each node belongs to a different owner who pays for its bandwidth.

Suppose every owner installs a tweak that saves 5% of upload. None of them is malicious, but none runs the specified protocol either. Two bad choices follow:

- **Count them all as Byzantine.** Then 100% of nodes are faulty and no theorem applies.
- **Count them all as honest.** Then the theorem applies to a system that doesn't exist.

This isn't hypothetical. BitTorrent's tit-for-tat was meant to reward sharing. In 2007 a modified client, *BitTyrant*, uploaded only as much to each peer as it needed to get something back, and downloaded a median 70% faster on real swarms ([Piatek et al., NSDI 2007](https://www.usenix.org/legacy/event/nsdi07/tech/piatek/piatek_html/index.html)). When every peer in a test network also held back its spare capacity, an average low-capacity peer's download went from 314 to 733 seconds.

A blockchain has the same shape with more money attached. The question of this note is: **what can a protocol guarantee if it only assumes that people follow their interest?**

Two neighbours cover other parts of this. [[Bribery and Commitment Attacks on Consensus]] is the attacker's side, about the price of changing what a rational node wants. [[Verifier's Dilemma and Watcher Incentives]] is about checking work when nobody seems to cheat. This note is the designer's side.

## ***Foundations***

---

*Four ideas: who the players are, what it means for a protocol to be stable, how many nodes that takes, and why the answer changes with what the players want.*

### Three Kinds of Node

| Kind | Behavior | What the designer owes it |
|---|---|---|
| **Byzantine** | Arbitrary: broken, hacked, or paid by someone outside the system | Enough other nodes to outvote it |
| **Altruistic** | Follows the protocol exactly | Nothing |
| **Rational** | Maximizes a known utility, and follows the protocol when it is a tie | A reason to follow each step |

The original paper defines two levels of guarantee ([SOSP 2005](https://www.cs.utexas.edu/~lorenzo/papers/sosp05.pdf)):

- **Incentive-compatible BFT (IC-BFT):** safe and live with $f$ Byzantine nodes, *and* every rational node does best by following the protocol exactly.
- **BAR-tolerant (BART):** safe and live even if rational nodes deviate to suit themselves. Every IC-BFT protocol is also BART.

It then drops altruists from the proof. They may exist, but the protocol may not depend on them.

This differs from [[Hybrid Fault Models]], which also split faults into classes. A crashed node is *less able* to do harm than a Byzantine one. A rational node is fully able, and is held back only by its interest.

### What Counts as Stable

A **Nash equilibrium** means nobody gains by changing their own behavior while the others keep theirs ([[Bribery and Commitment Attacks on Consensus#Byzantine, Altruistic, Rational|basics here]]). Distributed systems need more than that, for two reasons given by Abraham, Dolev, Gonen and Halpern ([PODC 2006](https://www.cs.huji.ac.il/~dolev/pubs/dg53.pdf)): players form coalitions, and some players don't respond to incentives as expected.

| Term | Meaning |
|---|---|
| **$k$-resilient** | No group of up to $k$ players can gain by deviating together |
| **$t$-immune** | No group of up to $t$ players can make the *others* worse off, however strangely it behaves |
| **$(k,t)$-robust** | Both at once: $k$ schemers don't gain even with $t$ Byzantine helpers, and the $t$ can't hurt the rest |
| **$\varepsilon$ version** | Deviating may gain something, but at most $\varepsilon$ |

**Worked example.** An ordinary Nash equilibrium is $(1,0)$-robust: one schemer, nobody faulty. Classic BFT asks for $t$-immunity and says nothing about $k$. A validator set where three exchanges might collude and two servers might be hacked needs $(3,2)$-robustness.

### How Many Nodes It Takes

Theorists ask when players who can only send each other messages can replace a trusted referee. The answers bracket everything later in this note ([Abraham, Dolev, Halpern, TCC 2008](https://www.cs.huji.ac.il/%7Edolev/pubs/ADH-TCC08.pdf)):

| Players needed | What else is needed | Example: $k = 1$, $t = 1$ |
|---|---|---|
| $n > 3(k+t)$ | Nothing, not even knowing what players want | 7 |
| $n > 2k + 3t$ | A punishment the others can impose, and known preferences | 6 |
| $n > 2(k+t)$ | A broadcast channel, and accepting a small $\varepsilon$ | 5 |
| $n > k + t$ | Cryptography with a public-key setup, and accepting a small $\varepsilon$ | 3 |

**In plain English:** a schemer costs as much as a traitor if you know nothing about it. If you know what it wants and can take that away, it costs less. That is the whole reason to separate the two.

### It Depends What They Want

"Rational" isn't one assumption. It has to say *what pays*, and small changes flip the result.

Groce, Katz, Thiruvengadam and Zikas study one adversary who controls $t$ nodes, with no key setup ([ICALP 2012](https://people.reed.edu/~agroce/ICALP2012.pdf)):

| What is known about the adversary | Agreement among $n$ nodes is possible when |
|---|---|
| It likes disagreement *most* | $t < n/3$, the same as if it were malicious |
| It likes disagreement *least* | $t < n/2$ |
| Its exact value for every outcome | any $t < n$ |

Srivastava and Gujar sort rational validators by the bad outcome they would profit from ([arXiv 2405.07557](https://arxiv.org/pdf/2405.07557), 2024):

| They profit from | Result when Byzantine plus rational is between a third and a half |
|---|---|
| Forks only | Solvable (their protocol pRFT needs $t < n/4$ and $t + k < n/2$) |
| Forks or censorship | Impossible to rule out censorship. Leaving a transaction out looks like a slow node |
| Forks, censorship or a halt | Impossible to guarantee progress. They simply stay silent |

So a claim like "tolerates a third Byzantine plus a third rational" always carries hidden words: *rational in this particular sense*.

## ***How We Got Here***

---

*Two communities reached the idea separately: cryptographers worrying about who sends the last message, and systems builders worrying about freeloaders. Proof of stake merged them and raised the stakes.*

```mermaid
timeline
    title Designing for self-interest
    2004 : Rational secret sharing (Halpern, Teague)
    2005 : BAR model and BAR-B backup (SOSP)
    2006 : (k,t)-robustness (PODC) : BAR Gossip (OSDI)
    2008 : FlightPath, approximate equilibrium (OSDI) : BAR Primer
    2012 : Byzantine agreement with a rational adversary
    2020 : Committee blockchains as a game (AAMAS)
    2022 : TRAP, baiting (AsiaCCS)
    2024 : Baiting's second equilibrium, pRFT
    2025 : CoBRA (Mar)
    2026 : SNARE (Mar) : Existential honesty (Nov) : IC-BFT for proof of stake (Dec)
```

- **2004: nobody sends the last message.** In secret sharing, each player holds a piece, and enough pieces reveal the secret. Halpern and Teague show that rational players would send nothing. Your piece only helps *others*, so in the last round you keep it. Knowing that, everyone keeps theirs in the round before, and so on back to the start. Their fix is to make the end unpredictable, by having players flip coins about whether this round is real ([STOC 2004](https://www.cs.cornell.edu/home/halpern/papers/stoc04.pdf)).
- **2005 to 2008: cooperative services.** A University of Texas group builds a backup service, a video stream and a broadcast protocol where every node is assumed selfish. BAR-B's replicated state machine ran 15 requests per second, slow even then, but proved the point.
- **2008: strictness relaxed.** *FlightPath* accepts an approximate equilibrium: cheating may gain up to 10%, on the argument that writing and installing a cheating client also costs something ([OSDI 2008](https://www.usenix.org/legacy/events/osdi08/tech/full_papers/li_h/li_h_html/index.html)).
- **2020 onward: proof of stake.** Now nodes hold deposits that can be destroyed and trade with assets that can be stolen. Rewards, fines and loot are all money, so utilities can be written down.

## ***How It Works***

---

*First the older toolbox, for making nodes do their share. Then the newer problem, stopping them from selling the ledger.*

### Making Every Step Worth Taking

Take a standard broadcast protocol, Dolev-Strong, in which nodes relay what they hear so that everyone ends up with the same message ([[Reliable Broadcast]]). Relaying costs bandwidth and one node's relays are rarely the ones that matter. So a "lazy" node relays to fewer peers. If one node does it, nothing breaks. If they all reason alike, two groups can end up with different messages, and safety is gone ([Clement et al.](https://www.cs.utexas.edu/~lorenzo/papers/clement08Bar.pdf)).

The BAR papers respond with a set of reusable moves:

| Temptation | Counter-move | Why it works |
|---|---|---|
| Skip a message | **Predictable traffic.** Every node knows exactly which messages to expect | Silence becomes visible |
| Stay silent anyway | **Local retaliation.** Queue everything for that peer until the expected message arrives | It cuts itself off from a service it wants |
| Choose the cheaper of two answers | **Balanced costs.** Pad the short answer to the length of the long one | Lying saves nothing |
| Answer late | **Penance.** A node seen as late must send an extra, costly message | Being late costs more than it saves |
| Let others lead | **Rotating turns.** Each node gets to propose its own requests | Everyone needs the machine to keep running |
| Break the rules in writing | **Proof of misbehavior.** Two signed messages that contradict each other mean eviction | See [[Accountability and BFT Forensics]] |

There is a small price in machines. The BAR state machine needs $3f+2$ nodes, not $3f+1$, so that the node whose proposal is being decided can be kept out of deciding it.

**Worked example (balanced costs).** A node is asked: "did you see the leader's proposal?" *Yes* means resending a 4 KB proposal. *No* means a 50-byte reply. A selfish node says no. If *no* must be padded to 4 KB, both answers cost the same, and the model assumes ties go to the honest answer. The system wastes some bandwidth to buy truthfulness. (The sizes are mine.)

Two assumptions do a lot of work here: rational nodes expect the *worst* from Byzantine ones, and they don't collude. Colluding nodes are counted as Byzantine.

### BAR Gossip: Trading With Strangers

Live video is a harder setting: there are only seconds to deliver each piece, and no time to build a reputation. BAR Gossip makes every [[Gossip and Membership|gossip]] exchange a self-contained trade ([OSDI 2006](https://www.usenix.org/legacy/event/osdi06/tech/full_papers/li/li_html/index.html)).

```mermaid
sequenceDiagram
    participant A as Node A
    participant B as Node B
    Note over A,B: Partner drawn from a signature on the round number
    A->>B: Hash of my history
    B->>A: My history
    A->>B: My history (must match the hash)
    A->>B: Updates you lack, encrypted
    B->>A: Same number of updates you lack, encrypted
    A->>B: Key
    B->>A: Key
```

- **Partners can't be chosen.** The partner comes from a random generator seeded with A's signature on the round. Anyone can check it and nobody can steer it, so you can't pick rich partners or gang up on one.
- **Histories can't be tailored.** A commits to its list by hash before seeing B's.
- **Trades are one for one.** You receive only as many updates as you give.
- **Keys come last.** By then the expensive part, uploading, is already paid for. Keeping your key saves almost nothing, and the partner will keep asking for it. A perfectly fair swap is impossible without a referee, so the design aims for "fairly enough".

With everyone selfish but not colluding, over 99% of updates arrived in time. With 20% Byzantine nodes it was over 93%. A second channel for nodes that have fallen behind sends *junk* data as payment when you have nothing useful to offer. The junk is deliberately larger than real updates so that nobody prefers it.

The proof is narrower than the system. It shows the one-for-one trade is an equilibrium for two rational nodes, and the authors say plainly that they can't prove it for the catch-up channel.

### The Free-Rider Inside a Committee

Move to a blockchain committee. Each member can *check* a block, which costs $c_{check}$, and *vote*, which costs $c_{send}$. Voters share a reward $R$ if the block is accepted. Everyone suffers a loss $\kappa$ if an invalid block gets in ([Amoussou-Guenou et al., AAMAS 2020](https://www.ifaamas.org/Proceedings/aamas2020/pdfs/p43.pdf)).

Even when the Byzantine members are too few to meet the voting threshold, three different futures are all equilibria:

| Everyone expects | So each member | Outcome |
|---|---|---|
| Nobody to vote | Doesn't vote, since one vote changes nothing | Chain halts |
| Everyone to vote blindly | Skips the check and votes | Live, but an invalid block can pass |
| Early rounds to be checked | Checks, and votes only for valid blocks | Correct, if $R$ and $\kappa$ are large enough |

The good outcome needs roughly

$$
R \;\ge\; \max\!\left(\tfrac{n}{n-f}\,c_{send},\;\; c_{send} + \tfrac{n}{n-f}\,c_{check}\right)
$$

plus a loss $\kappa$ big enough to make checking worthwhile.

**In plain English:** the reward must cover checking *and* voting, scaled up a little because the block you check may turn out to be a bad one that pays nothing.

**Worked example.** With $n = 4$, $f = 1$, $c_{send} = 1$ and $c_{check} = 3$, the reward has to be at least $\max(1.33,\ 1 + 4) = 5$ per block, against a direct cost of 4.

Meeting the condition makes the good equilibrium *exist*. It doesn't remove the bad ones. [[Verifier's Dilemma and Watcher Incentives]] follows the "skip the check" branch into rollups.

### Baiting: Paying a Traitor to Talk

Now suppose the rational nodes aren't lazy but greedy. A coalition of $k$ rational and $t$ Byzantine nodes can fork the ledger and split a gain $G$. With $k + t \ge n/3$, plain BFT is broken.

*TRAP* ([Ranchal-Pedrosa and Gramoli, AsiaCCS 2022](https://arxiv.org/pdf/2105.04357)) turns the coalition against itself. To make a fork, members must sign two conflicting votes. Every member therefore holds proof against the others.

1. Every node posts a deposit $L$.
2. Nodes run an *accountable* consensus, one that yields proof of guilt if it forks ([[Accountability and BFT Forensics]]). Its result is only a **predecision**.
3. Before the predecision becomes final, nodes run a *commit-reveal* round. Each commits, in encrypted form, either to its predecision or to a **proof of fraud**. Then all commitments are opened.
4. If a proof of fraud appears, the culprits lose their deposits, one baiter is picked at random and paid $R$, and a fixed rule picks one of the two predecisions (or merges them, if the application can).

The encryption matters. If conspirators could see that someone had already baited, they could switch sides once the fork had plainly failed and still compete for the reward.

It works when

$$
n \;>\; \max\!\left(\tfrac{3}{2}k + 3t,\;\; 2(k+t)\right), \qquad L > d\,G, \qquad R = t_0 L
$$

where $t_0 = \lceil n/3 \rceil - 1$ and $d$ is a fraction that depends on how many baiters are needed.

**In plain English:** a Byzantine node still costs three, but a rational one costs only one and a half to two. The reward comes entirely from the culprits' deposits, so honest nodes pay nothing.

**Worked example** (my numbers, using the paper's formulas). Take $n = 10$, $k = 2$, $t = 2$. The bound asks for more than $\max(9, 8) = 9$, so 10 is enough. Classic BFT with 10 nodes stops at 3 bad ones, and here there are 4.

- To fork, both sides need 7 signatures. The six honest nodes split 3 and 3, and the four conspirators sign both.
- Say the fork is worth $G = 600$. Each rational member expects $600 / 2 = 300$.
- One baiter is enough here, so it is sure of the reward, and the deal only needs $R = 3L$ to beat 300. Any deposit above 100 works. Take $L = 101$, which gives $R = 303$.
- Baiting pays 303 and forking pays 300. Someone talks, and the other three culprits' deposits ($3 \times 101 = 303$) cover the reward.

Both rational members can work this out in advance, so the fork isn't worth starting.

(The paper's own example, $n = 7$, $k = 1$, $t = 2$, seems to miss its stated bound, since $\tfrac{3}{2} + 6 = 7.5 > 7$.)

**The catch: there is a second equilibrium.** Srivastava and Gujar show that once there are enough rational conspirators ($k > 2 + t_0 - t$), "everyone in the coalition forks" is *also* stable, and pays them more ([Theorem 3](https://arxiv.org/pdf/2405.07557)). If stopping the fork takes several baiters, one alone changes nothing and just loses its share. The example above has too few conspirators to be in that zone ($2$ is not more than $2 + 3 - 2 = 3$).

**A structural shortcut.** *SNARE*, from the same first author at Sei Labs, carries baiting over to $n = 5f+1$ protocols ([arXiv 2603.23458](https://arxiv.org/pdf/2603.23458), marked work in progress). Its simplest result needs no money at all. Add a round that requires $4f+1$ signatures. Two such quorums overlap in $2(4f+1) - (5f+1) = 3f+1$ nodes, so a coalition of up to $3f$ can't fork, whatever it is paid. With 101 nodes that is 60 of them. The same arithmetic drives [[One-Round BFT Finality]]. Up to $f$ silent nodes can still be waited out, so the scheme relies on the rest preferring progress to a halt.

### Why One Baited Vote Is Not a Blockchain

TRAP decides *one* thing, so the loot $G$ is known. A chain keeps deciding. While a network split lasts, a coalition can spend the same coins again in block after block, and no deposit is large enough to cover that. This is CoBRA's starting point ([Avarikioti, Kokoris-Kogias, Neiheiser, Stefo](https://arxiv.org/html/2503.16783v3)).

It makes a second assumption explicit. Most users are **silent clients**: a wallet or exchange that sees a certificate with enough signatures, accepts it and doesn't ask around. Under that assumption the limits are harsh. Let $h = n - f - k$ be the honest nodes:

| Network | Impossible when | With $n = 3f + 1$ |
|---|---|---|
| **Partially synchronous** (delays unbounded for a while) | $f \ge \lceil h/2 \rceil$ | One rational node is enough |
| **Synchronous** (delays below a known $\Delta$) | $f \ge h$ | $f + 1$ rational nodes, two thirds in total |

**Worked example.** Four validators: Z is Byzantine, R is rational, H1 and H2 are honest. A certificate takes 3 signatures.

1. The network splits, with H1 on one side and H2 on the other.
2. Z and R sign block A with H1, and block B with H2. Both certificates are valid.
3. Exchange 1 sees A and pays out. Exchange 2 sees B and pays out on the same coins.
4. R is slashable, but the honest nodes can't yet tell an attack from a slow network. By the time the two certificates meet, R may have withdrawn its stake.

Four nodes with one Byzantine is the textbook BFT setup. A single node that takes a good offer breaks it.

### CoBRA: Finalize No More Than You Can Fine

If delays are bounded by $\Delta$, a fork is noticed within about $\Delta$, and slashing follows. The remaining danger is what can be stolen *inside* that window. CoBRA adds a finality rule on top of an existing quorum protocol ([paper](https://arxiv.org/html/2503.16783v3)):

- **Old blocks:** if a block is more than $\Delta$ old and no conflict has shown up, finalize it.
- **Recent blocks:** finalize them only until the transactions in the current window add up to $C$ coins. The default is $C = D$, the stake each validator has locked.
- **Withdrawals** take longer than $2\Delta$, so evidence always arrives before the stake leaves.

This holds with up to a third Byzantine and another third rational.

**Why the cap equals one validator's stake.** The paper's proof counts branches: at most $f + 1$ conflicting ledgers can exist. Take 100 validators: 33 Byzantine, 33 rational, 34 honest, quorum 67. The 66 conspirators need just one honest signature per branch, so they can open up to 34 branches, one per honest node. The rest is my arithmetic. That is 33 *extra* copies of the same money, each worth at most $C$. Shared among the 33 rational nodes, it is $C$ each. Every one of them loses $D$. With $C = D$ the crime at best breaks even, and the model assumes ties go to honesty.

**More signatures raise the cap.** If a block has $2f + 1 + i$ signatures, at least $i + 1$ of them are honest, and those nodes aren't available for other branches. That cuts the number of possible extra branches from $f$ to $f - i$. The paper's rule for $i > f/4$ is

$$
C = \frac{f}{f - i}\,D
$$

**Worked example.** With $f = 33$ and 77 signatures, $i = 10$, so $C = \tfrac{33}{23} D \approx 1.43\,D$. Above roughly **five sixths** of validators the cap disappears entirely. That number has a simple origin: two thirds could be conspirators, and more than half of the honest third brings the total to five sixths. Honest nodes sign only one branch, so two branches can't both have a majority of them.

That makes the rule cheap in good times. In a million Cosmos blocks, over 99% passed the five-sixths mark. The rest came in stretches of up to 147 blocks, about 15 minutes. An average 15-minute window moved about \$180,000, against a smallest validator stake of about \$470,000, so even then the cap would rarely have been felt.

### Existential Honesty: No Honest Validator at All

CoBRA still needs a third of validators to be honest. The follow-up by Avarikioti, Sofikitis and Stefo asks what is left if *none* are: $f$ Byzantine and $2f+1$ rational out of $3f+1$ ([arXiv 2611.24586](https://arxiv.org/html/2611.24586v1), Nov 19, 2026).

With silent clients the answer is nothing, since the validators can sign anything they like. So the paper changes the clients. It assumes one honest **full node** somewhere: always online, reachable by everyone, holding no stake, and *nobody knows which one it is*. That is the "existential honesty".

1. A client that receives a certificate passes it on to the full nodes.
2. It waits $2\Delta$: one $\Delta$ to reach the honest full node, one for the news to reach other clients.
3. If no conflicting certificate has appeared, it accepts. If one has, it **freezes** and accepts nothing more.

The freezing step comes from Sridhar, Tas, Neu, Zindros and Tse, who showed that clients who talk to each other can get up to 99% safety resilience with 49% liveness resilience, far beyond what silent ones get ([ePrint 2024/1799](https://eprint.iacr.org/2024/1799.pdf)).

- **Safety is unconditional.** Two honest clients never accept conflicting ledgers, *whatever* the validators do. No incentive argument is needed.
- **Incentives protect liveness.** A fork can't steal, but it can freeze everyone. It needs $f+1$ double signers, so at least one rational validator must be paid more than its stake. An attacker whose free funds are below $D$ minus one block's fees can't afford it.
- **Censorship has a price.** An attacker can use its own share of the fees to bribe the others into leaving a transaction out. If it signs a fraction $\rho$ of the quorum, it can keep censoring for free only as long as the omitted fees stay below a fraction $\rho$ of the total.

**Worked example.** With 100 validators and a quorum of 67, an attacker with 33 votes has $\rho = 33/67 \approx 0.49$. Say the other waiting transactions offer 100 coins in fees. Yours gets in for certain if it pays at least $\tfrac{33}{34} \times 100 \approx 97$, assuming the attacker has no savings left to spend. So inclusion is guaranteed, but only by nearly matching everyone else's fees together. A normal-sized fee has no protection at all, and the paper says so. [[Fair Ordering]] and [[Rollup Escape Hatches and Forced Inclusion]] look at other ways to force inclusion.

### Side by Side

| | TRAP | CoBRA | Existential honesty |
|---|---|---|---|
| **Decides** | One value | A growing chain | A growing chain |
| **Network** | Partially synchronous | Synchronous, known $\Delta$ | Synchronous, known $\Delta$ |
| **Byzantine limit** | $t < n/3$, less as $k$ grows | $f < n/3$ | $f < n/3$ |
| **Byzantine plus rational** | Below half | Below two thirds | All validators |
| **Clients must** | Trust the decision | Trust certificates, respect the cap | Relay, wait $2\Delta$, maybe freeze |
| **Safety rests on** | A conspirator taking the bait | Loot staying below the stake | One honest full node |
| **If the bet fails** | Fork | Fork, then refunds from slashed stake | Freeze, with no built-in recovery |

CoBRA's refund step goes further than its normal limits. The abstract claims full repayment of provable losses with up to 5/9 Byzantine and 1/9 rational.

## ***Where It Is Now***

---

*As of December 26, 2026: lively theory, almost no adoption of the theory, and a growing record of real validators acting exactly as it predicts.*

**In research**

- **December 18, 2026:** Wang, Yu and Fang propose *IC-BFT*, a proof-of-stake protocol whose rewards and penalties are meant to make participating worthwhile even when a validator can't put probabilities on what others will do ([arXiv 2612.30737](https://arxiv.org/abs/2612.30737)). The name repeats the 2005 term. I could read only the abstract, so its limits and conditions aren't covered here.
- **December 2026:** *VIPER* ([arXiv 2612.33652](https://arxiv.org/abs/2612.33652)) is titled "Scalable Volume Tracking for Economic Safety and Accountability", which sounds like the bookkeeping that a volume cap needs. I couldn't open it and haven't checked its claims.
- **November 2026:** the existential honesty paper above. Purely theoretical, with no implementation.
- **CoBRA** is listed as an arXiv preprint, with no venue, on the [research page](https://www.commonprefix.com/research) of Common Prefix, the first author's second affiliation.

**In production.** I found no chain that says it runs TRAP, CoBRA or a volume cap tied to stake. Chains do use the simpler half of the toolbox, deposits and evidence ([[Proof-of-Stake Consensus]]), and they patch incentives when misbehavior shows up:

- **Solana's vote laggards.** A vote used to earn one credit however late it came. Some validators waited to see which fork would win before voting, and earned *more* credits for it while slowing everyone's confirmations ([proposal](https://docs.anza.xyz/proposals/timely-vote-credits)). *Timely Vote Credits*, which validators approved with 98% on April 9, 2024 ([Cointelegraph](https://cointelegraph.com/news/solana-passes-proposal-speed-up-transactions)), pays 16 credits for a vote within two slots and one less for each further slot, down to 1 ([Anza](https://www.anza.xyz/blog/feature-gate-spotlight-timely-vote-credits)). This is the BAR lesson again: price the lateness.
- **Slow leaders.** A leader who waits a little longer collects more valuable transactions. This has been seen on Ethereum and Solana, and it defeats protocols built to run at network speed. A June 2026 paper works out how much stake would deter it with one leader, and finds that several competing leaders need no stake at all ([Kelkar, Tas, Bahrani, Roughgarden](https://eprint.iacr.org/2026/1234)). An earlier one models it as a prisoner's dilemma and proposes block rewards that shrink with time ([Alpturer, Babel, Saraf, Oct 2025](https://arxiv.org/abs/2510.25144v1)).

## ***Trade-offs & Open Problems***

---

*Every result here swaps an assumption about honesty for one about money, time or users. It's worth asking each time whether the new one is easier to believe.*

- **Is the utility right?** The proofs hold for the stated payoffs only. A validator that has shorted the token, serves a government or fears a lawsuit has other payoffs. The 2005 paper files such nodes under Byzantine, which is honest but moves the difficulty into $f$.
- **Collusion.** BAR assumes rational nodes don't collude. The proof-of-stake papers assume they do and can be bribed. Contracts have made coordinating easier ([[Bribery and Commitment Attacks on Consensus]]), so the later view looks safer.
- **Can the fine be collected?** Baiting and volume caps both assume the slashing happens. *Too Late to Slash* argues that a large enough coalition can censor the evidence until it has withdrawn ([[Accountability and BFT Forensics#Where It Is Now|details]]). CoBRA avoids this by keeping a third honest and the network synchronous. Remove either and the question is back.
- **Synchrony.** CoBRA and existential honesty both need a real bound $\Delta$. Set it high and every payment above the cap waits. Set it low and one bad network day voids the proof. The impossibility result says that this can't be designed away for silent clients.
- **What is a transaction worth?** A cap in coins is easy for transfers. For tokens, NFTs or a contract call that triggers a liquidation elsewhere, the protocol can't see the value at risk. CoBRA's authors name this as a difficulty. A bridge or exchange that reacts to finality can multiply the loot off-chain ([[Restaking and Shared Security]] meets the same problem).
- **Equilibria that exist, and ones people choose.** Committees have a lazy equilibrium beside the good one, and TRAP has a forking one beside the baiting one. Most proofs show only that the good one is there.
- **Overhead.** Padding, penance and junk data burn resources to keep nodes truthful. FlightPath tolerates small gains in exchange for more freedom in the design, and reports about half the overhead of BAR Gossip.
- **Users carry more.** Existential honesty gets its strong safety by asking wallets to relay, wait and sometimes freeze for good. Whether wallets would do that is itself an incentive question. [[Succinct Light Clients]] push the other way, toward less client work.

## ***Resources***

---

*Start with the SOSP 2005 paper for the model, the BAR Primer for one protocol worked out completely, and CoBRA's introduction for why blockchains are harder.*

**The BAR line**
- [BAR Fault Tolerance for Cooperative Services](https://www.cs.utexas.edu/~lorenzo/papers/sosp05.pdf), Aiyer, Alvisi, Clement, Dahlin, Martin, Porth, SOSP 2005.
- [BAR Primer](https://www.cs.utexas.edu/~lorenzo/papers/clement08Bar.pdf), Clement et al., 2008.
- [BAR Gossip](https://www.usenix.org/legacy/event/osdi06/tech/full_papers/li/li_html/index.html), Li et al., OSDI 2006.
- [FlightPath: Obedience vs. Choice in Cooperative Services](https://www.usenix.org/legacy/events/osdi08/tech/full_papers/li_h/li_h_html/index.html), Li et al., OSDI 2008.
- [Do Incentives Build Robustness in BitTorrent?](https://www.usenix.org/legacy/event/nsdi07/tech/piatek/piatek_html/index.html), Piatek et al., NSDI 2007.

**Theory**
- [Rational Secret Sharing and Multiparty Computation](https://www.cs.cornell.edu/home/halpern/papers/stoc04.pdf), Halpern and Teague, STOC 2004.
- [Distributed Computing Meets Game Theory](https://www.cs.huji.ac.il/~dolev/pubs/dg53.pdf), Abraham, Dolev, Gonen, Halpern, PODC 2006; [lower bounds](https://www.cs.huji.ac.il/%7Edolev/pubs/ADH-TCC08.pdf), TCC 2008.
- [Byzantine Agreement with a Rational Adversary](https://people.reed.edu/~agroce/ICALP2012.pdf), Groce et al., ICALP 2012.
- [Rational vs Byzantine Players in Consensus-based Blockchains](https://www.ifaamas.org/Proceedings/aamas2020/pdfs/p43.pdf), Amoussou-Guenou et al., AAMAS 2020.

**Consensus with rational validators**
- [TRAP](https://arxiv.org/pdf/2105.04357), Ranchal-Pedrosa and Gramoli, AsiaCCS 2022; [author copy](https://gramoli.github.io/pubs/TRAP-AsiaCCS2022.pdf).
- [Towards Rational Consensus in Honest Majority](https://arxiv.org/pdf/2405.07557), Srivastava and Gujar, 2024.
- [SNARE](https://arxiv.org/pdf/2603.23458), Ranchal-Pedrosa and Marsh, 2026, work in progress.
- [CoBRA](https://arxiv.org/html/2503.16783v3), Avarikioti et al., 2025; [abstract](https://arxiv.org/abs/2503.16783v2). The bounds here follow version 3.
- [Playing the SMR Game with Existential Honesty](https://arxiv.org/html/2611.24586v1), Avarikioti, Sofikitis, Stefo, Nov 2026.
- [Consensus Under Adversary Majority Done Right](https://eprint.iacr.org/2024/1799.pdf), Sridhar et al., 2024.
- [Towards Achieving Incentive Guarantees for PoS BFT Consensus](https://arxiv.org/abs/2612.30737), Wang, Yu, Fang, Dec 2026 (abstract read).

**Incentives in live systems**
- [Timely Vote Credits proposal](https://docs.anza.xyz/proposals/timely-vote-credits) and [Anza's summary](https://www.anza.xyz/blog/feature-gate-spotlight-timely-vote-credits).
- [Designing Incentives for Responsive Consensus Protocols](https://eprint.iacr.org/2026/1234), Kelkar et al., Jun 2026 (abstract read).
- [Timing Games in Responsive Consensus Protocols](https://arxiv.org/abs/2510.25144v1), Alpturer et al., Oct 2025 (abstract read).

## ***Related Notes***

---

*The fault models this one extends, the attacks it answers, and the mechanisms it borrows.*

- [[Failure Models]] — crash, omission and Byzantine faults, the ladder that rational faults sit beside.
- [[Hybrid Fault Models]] — splitting faults by ability, where this note splits them by motive.
- [[Byzantine Fault Tolerance]] — the counting argument that rational nodes undermine.
- [[Accountability and BFT Forensics]] — the evidence that baiting and slashing both need.
- [[Bribery and Commitment Attacks on Consensus]] — the attacker's side: what a vote costs.
- [[Verifier's Dilemma and Watcher Incentives]] — skipping the check when nobody seems to cheat.
- [[Proof-of-Stake Consensus]] — deposits, slashing and finality in deployed chains.
- [[Validator Reward Design and Anti-Correlation Penalties]] — how Ethereum prices each duty.
- [[Incentive Attacks on Ethereum Consensus]] — making honest behavior lose money.
- [[Reliable Broadcast]] — the kind of protocol that breaks when relaying is optional.
- [[Gossip and Membership]] and [[Gossipsub and Its Successors]] — gossip among nodes that are assumed to cooperate, or are scored.
- [[One-Round BFT Finality]] — the $5f+1$ quorum arithmetic that SNARE reuses.
- [[Restaking and Shared Security]] — comparing profit from corruption with stake lost, across services.
- [[Subjective Slashing and Dispute Resolution]] — punishing faults that leave no signed proof.
- [[Quick Slots and Slot Deadlines]] — timing games and what late blocks cost.
- [[Fair Ordering]] and [[Rollup Escape Hatches and Forced Inclusion]] — other answers to censorship.
- [[Succinct Light Clients]] — clients that rely on certificates alone.
- [[Proofs of Storage and Retrievability]] — keeping storage nodes honest, the job BAR-B did with audits.
- [[Synchronous BFT]] (planned) — Dolev-Strong, and what a known delay bound buys.
- [[Peer Prediction and Truthful Reporting]] (planned) — paying for honest answers nobody can check.
