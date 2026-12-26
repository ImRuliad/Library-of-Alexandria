---
tags:
  - distributed-systems
  - consensus
  - asynchrony
  - randomization
  - quepaxa
  - ben-or
  - byzantine
status: complete
sources:
  - https://cs.nyu.edu/~apanda/classes/sp25/papers/benor83.pdf
  - https://courses.csail.mit.edu/6.852/15/papers/rabin.pdf
  - https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf
  - https://arxiv.org/abs/cs/0209014
  - https://brooker.co.za/blog/2014/01/12/ben-or/
  - https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast
  - https://eprint.iacr.org/2000/034
  - https://core.ac.uk/download/49503851.pdf
  - https://eprint.iacr.org/2016/199
  - https://eprint.iacr.org/2020/841
  - https://arxiv.org/pdf/2209.00750
  - https://arxiv.org/abs/2102.08325
  - https://arxiv.org/pdf/2102.08325v1
  - https://arxiv.org/abs/2105.11827
  - https://ar5iv.arxiv.org/html/2109.12616
  - https://cs.nyu.edu/~apanda/classes/sp24/papers/rabia-errata.pdf
  - https://bford.info/pub/os/quepaxa/quepaxa.pdf
  - https://github.com/dedis/quepaxa
  - https://arxiv.org/pdf/2404.04183
  - https://blog.cloudflare.com/meerkat-introduction
  - https://arxiv.org/abs/2611.01323
created: 2026-11-29
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What FLP Forbids and What It Leaves Open|What FLP Forbids and What It Leaves Open]]
    - [[#Local Coins and Common Coins|Local Coins and Common Coins]]
    - [[#Who Controls the Schedule: Adversary Models|Who Controls the Schedule: Adversary Models]]
    - [[#Binary, Multi-Valued and Atomic Broadcast|Binary, Multi-Valued and Atomic Broadcast]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Ben-Or's Protocol, Step by Step|Ben-Or's Protocol, Step by Step]]
    - [[#Why Ben-Or Is Safe|Why Ben-Or Is Safe]]
    - [[#Worked Example: Five Nodes, Two Crashes Allowed|Worked Example: Five Nodes, Two Crashes Allowed]]
    - [[#Swapping in a Common Coin|Swapping in a Common Coin]]
    - [[#Byzantine Asynchronous Agreement|Byzantine Asynchronous Agreement]]
    - [[#From One Bit to a Log: HoneyBadgerBFT, Dumbo and DAGs|From One Bit to a Log: HoneyBadgerBFT, Dumbo and DAGs]]
    - [[#Rabia: Randomized Crash-Fault SMR in One Datacenter|Rabia: Randomized Crash-Fault SMR in One Datacenter]]
    - [[#QuePaxa: Hedged Proposers Instead of Timeouts|QuePaxa: Hedged Proposers Instead of Timeouts]]
    - [[#RACS: A Raft Fast Path With a Randomized Fallback|RACS: A Raft Fast Path With a Randomized Fallback]]
    - [[#The Protocols Side by Side|The Protocols Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Asynchronous consensus is agreement that never waits on a clock: no timeouts, no assumption that messages arrive within any bound. FLP says a deterministic protocol cannot guarantee it finishes in that model, so every practical asynchronous protocol uses randomness, and the modern ones (QuePaxa, Cloudflare's Meerkat) use it to keep making progress where [[Paxos]] and [[Raft]] stall on leader timeouts.*

- **The wall.** In a fully asynchronous system, no deterministic consensus protocol is guaranteed to terminate if even one process may crash ([FLP, 1985](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf); see [[Failure Models]]).
- **The door.** Randomized protocols keep safety in every run and terminate *with probability 1*. Ben-Or (1983) did it with each process flipping its own coin, tolerating $t < n/2$ crashes or up to a fifth of the processes being Byzantine ($n \ge 5t$), but with possibly exponential expected rounds ([Ben-Or](https://cs.nyu.edu/~apanda/classes/sp25/papers/benor83.pdf)). A *common coin* that everyone sees the same way makes the expected number of rounds constant ([Rabin, 1983](https://courses.csail.mit.edu/6.852/15/papers/rabin.pdf); [Cachin, Kursawe, Shoup, 2000](https://eprint.iacr.org/2000/034)).
- **Two branches.** The Byzantine branch became blockchain infrastructure: HoneyBadgerBFT (2016), Dumbo (2020), DAG-Rider and Tusk (2021 to 2022). The crash-fault branch came back for ordinary replicated state machines: Rabia (SOSP 2021) and QuePaxa (SOSP 2023).
- **QuePaxa's idea.** Keep a leader for the one-round-trip fast path, but never *wait* for it with a timeout. Other replicas join as **hedged proposers** after short delays, and because concurrent proposals "do not destructively interfere" they can help a round finish rather than duel ([QuePaxa, SOSP 2023](https://bford.info/pub/os/quepaxa/quepaxa.pdf)). Under an adversarial WAN it kept at least 75k commands/s where Multi-Paxos and Raft saturated at 2.5k.
- **Where it is now (Nov 2026).** Cloudflare announced Meerkat, a global consensus service built on QuePaxa, in July 2026; it is experimental and internal, tested with up to 50 replicas worldwide ([Cloudflare](https://blog.cloudflare.com/meerkat-introduction)). Research is combining a leader fast path with a randomized fallback (RACS) and hardening leader-based protocols against an adversary that keeps crashing whoever leads (ML-FVS, November 2026).

## ***The Problem***
---
*Leader-based consensus is safe without timing assumptions but only live once timing behaves. The timeout that detects a dead leader is a guess, and on a wide-area or attacked network every guess is wrong in one direction or the other.*

[[Paxos]] and [[Raft]] split consensus into safety, which never depends on time, and liveness, which needs one leader to stay in charge long enough to finish. Choosing that leader needs a failure detector, and in practice that means a timeout ([[Failure Models]]). The timeout has two failure modes:

| Timeout set... | What goes wrong | Example |
|---|---|---|
| Too short | Normal latency spikes look like a dead leader. Followers start elections, leaders depose each other, and throughput collapses. | [[Gray and Fail-Slow Failures]]: a leader that is slow but alive. |
| Too long | A real crash leaves the group without writes for the whole timeout. | etcd advises election timeouts of at least 10 round trips, so a 400 ms US-to-Japan RTT means seconds of unavailability ([[Wide-Area Consensus]]). |

An adversary who controls delays can do worse: slow whichever replica currently leads, just past the timeout, every time. QuePaxa's authors measured exactly this attack. With a minority of replicas given up to 500 ms of extra egress delay in 5-second epochs, Multi-Paxos and Raft saturated at 2.5k commands/s ([QuePaxa §evaluation](https://bford.info/pub/os/quepaxa/quepaxa.pdf)).

Cloudflare's reason for building Meerkat on a timeout-free protocol is the same problem seen from operations: with Raft, "the system becomes unavailable until some other replica times out and a new leader is elected", timeouts are hard to tune on a network whose latency varies a lot, and Cloudflare had seen multiple incidents caused by unavailable leaders ([Cloudflare, July 2026](https://blog.cloudflare.com/meerkat-introduction)).

So the question this note answers: **can a protocol make progress no matter how messages are delayed, and still be fast when the network is normal?** The answer since 1983 is yes, if you are willing to flip coins.

## ***Foundations***
---
*Four ideas carry the whole topic: what FLP actually rules out, the difference between private and shared randomness, what the adversary is allowed to see, and how agreeing on one bit becomes agreeing on a log.*

#### **What FLP Forbids and What It Leaves Open**
FLP's model is asynchronous message passing with reliable links, no clocks, and at most one process that can crash. Its theorem: no *deterministic* protocol always decides in that model ([FLP](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf)). The proof builds an infinite run in which the system stays "bivalent" (both outcomes still possible) forever, by delaying exactly the message that would tip it.

The theorem does not rule out protocols that decide with probability 1. A randomized protocol can still have runs that never end, but those runs have total probability zero, because the scheduler cannot predict coin flips that haven't happened yet. Ben-Or's paper title says it: *Another Advantage of Free Choice* ([Ben-Or](https://cs.nyu.edu/~apanda/classes/sp25/papers/benor83.pdf)). Aspnes's survey describes randomization as one of four escapes from FLP, alongside timing assumptions (partial synchrony), failure detectors and stronger shared-memory primitives ([Aspnes, 2003](https://arxiv.org/abs/cs/0209014)).

The guarantees of a randomized consensus protocol:

| Property | Holds | Meaning |
|---|---|---|
| Agreement | In every run | No two correct processes decide differently. |
| Validity | In every run | If all start with $v$, the decision is $v$. |
| Termination | With probability 1 | Every correct process eventually decides, unless you are astronomically unlucky with coins. |

Safety is deterministic; only liveness is probabilistic. This is the same split Paxos makes, except that the thing that eventually breaks symmetry is a coin, not a timer.

#### **Local Coins and Common Coins**
- **Local coin.** Each process flips its own coin. Processes that are undecided only converge if enough of their independent coins happen to land the same way, which for $n$ processes can take exponentially many rounds in expectation ([Ben-Or, Theorem 3](https://cs.nyu.edu/~apanda/classes/sp25/papers/benor83.pdf)).
- **Common (shared) coin.** Every process sees the same random bit for round $r$, and nobody can predict it before enough processes have reached round $r$. Rabin got this from a non-faulty dealer that prepares secret-shared coins in advance, giving an expected four rounds for $t < n/10$ ([Rabin, 1983](https://courses.csail.mit.edu/6.852/15/papers/rabin.pdf)). Cachin, Kursawe and Shoup removed the dealer at run time with a threshold coin built on the Diffie-Hellman problem: each process releases a share, and any large enough set of shares reveals the coin ([CKS, PODC 2000](https://eprint.iacr.org/2000/034)). The key setup still has to happen once, by a dealer or by distributed key generation.
- **Crash-fault shortcut.** If nobody is malicious, the "coin" can be a pseudorandom function of the round number with a seed fixed at deployment. Rabia does exactly this, so the coin costs no messages ([Rabia](https://ar5iv.arxiv.org/html/2109.12616)). It is not unpredictable to a powerful adversary, which is why the adversary model matters.

#### **Who Controls the Schedule: Adversary Models**
In asynchronous consensus the "network" is modelled as an adversary that chooses which message is delivered next. How much it knows decides which coins work:

| Adversary | Sees | Consequence |
|---|---|---|
| Oblivious | Nothing; fixes the schedule in advance | Easiest; even weak randomness works. |
| Content-oblivious | Who sends to whom and when, but not message contents | QuePaxa's model: it can delay a leader but cannot see priorities in flight ([QuePaxa](https://bford.info/pub/os/quepaxa/quepaxa.pdf)). |
| Adaptive, full-information | Everything, including coin results once flipped, and can choose whom to crash | Needs unpredictable common coins (threshold cryptography) to get constant expected rounds. |

Real networks are not adversaries, but WAN congestion, [[Gray and Fail-Slow Failures|fail-slow nodes]] and DDoS traffic can produce schedules that look adversarial, which is the practical argument for designing against one.

#### **Binary, Multi-Valued and Atomic Broadcast**
Ben-Or agrees on one bit. Systems need to agree on a sequence of commands ([[Replication|state machine replication]]). The standard reductions:

- **Binary agreement (ABA):** decide 0 or 1.
- **Multi-valued agreement:** decide one of many proposals. A common trick is to run binary agreement on "should we accept proposal $i$?", or to have proposers draw random priorities and agree on the highest one, as QuePaxa does.
- **Asynchronous common subset (ACS):** each of $n$ processes proposes a batch, and everyone agrees on the same subset of at least $n - f$ batches. HoneyBadgerBFT builds ACS from $n$ [[Reliable Broadcast|reliable broadcasts]] plus $n$ binary agreements ([Dumbo](https://eprint.iacr.org/2020/841)).
- **Atomic broadcast:** a total order of messages, equivalent to consensus run repeatedly, one slot after another.

## ***How We Got Here***
---
*The theory was settled between 1983 and 1987, practical cryptographic coins arrived in 2000, and the topic stayed academic until blockchains wanted protocols that an attacker could not stall (2016 onward) and cloud operators got tired of tuning election timeouts (2021 onward).*

```mermaid
timeline
    title Asynchronous consensus
    1983 : Ben-Or local coins : Rabin dealer-shared coin
    1985 : FLP published in JACM
    1987 : Bracha reliable broadcast and n > 3t Byzantine agreement
    2000 : Cachin Kursawe Shoup threshold coin
    2014 : Mostefaoui Moumen Raynal signature-free binary agreement
    2016 : HoneyBadgerBFT
    2020 : Dumbo
    2021 : DAG-Rider : Rabia
    2022 : Narwhal and Tusk : Dumbo-NG
    2023 : QuePaxa
    2024 : RACS and SADL
    2026 : Cloudflare Meerkat on QuePaxa : ML-FVS against mobile crashes
```

| Year | Step | What it added | Source |
|---|---|---|---|
| 1983 | **Ben-Or** | First asynchronous consensus that terminates with probability 1; $n > 2t$ crash, $n \ge 5t$ Byzantine; local coins | [Ben-Or](https://cs.nyu.edu/~apanda/classes/sp25/papers/benor83.pdf) |
| 1983 | **Rabin** | Shared coin from a trusted dealer; constant expected rounds | [Rabin](https://courses.csail.mit.edu/6.852/15/papers/rabin.pdf) |
| 1985 | **FLP** | Proof that randomization (or timing) is necessary | [FLP](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf) |
| 1987 | **Bracha** | Echo/ready [[Reliable Broadcast]] and asynchronous Byzantine agreement at the optimal $n > 3t$ | [Decentralized Thoughts](https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast) |
| 2000 | **Cachin, Kursawe, Shoup** | Dealer-free threshold coin; constant expected time with optimal resilience in the random-oracle model | [CKS](https://eprint.iacr.org/2000/034) |
| 2014 | **Mostéfaoui, Moumen, Raynal** | Signature-free binary Byzantine agreement, $t < n/3$, $O(n^2)$ messages per round, constant expected rounds | [MMR](https://core.ac.uk/download/49503851.pdf) |
| 2016 | **HoneyBadgerBFT** | First practical asynchronous BFT; "tens of thousands of transactions per second", over a hundred nodes on a WAN | [Miller et al.](https://eprint.iacr.org/2016/199) |
| 2020 | **Dumbo** | Cuts HoneyBadger's $n$ binary agreements to a small constant | [Guo et al.](https://eprint.iacr.org/2020/841) |
| 2021 | **DAG-Rider** | Asynchronous BFT atomic broadcast ordered by locally reading a DAG | [Keidar et al.](https://arxiv.org/abs/2102.08325) |
| 2021 | **Rabia** | Crash-fault SMR from Ben-Or plus a free common coin; no fail-over protocol | [Pan et al.](https://ar5iv.arxiv.org/html/2109.12616) |
| 2022 | **Tusk** | Zero-message-overhead asynchronous consensus on the Narwhal mempool | [Danezis et al.](https://arxiv.org/abs/2105.11827) |
| 2023 | **QuePaxa** | Leader fast path plus hedged proposers, no timeouts for liveness | [Tennage et al.](https://bford.info/pub/os/quepaxa/quepaxa.pdf) |
| 2024 | **RACS** | Raft with a randomized asynchronous fallback | [Tennage et al.](https://arxiv.org/pdf/2404.04183) |
| 2026 | **Meerkat** | First announced industrial service built on QuePaxa | [Cloudflare](https://blog.cloudflare.com/meerkat-introduction) |

## ***How It Works***
---
*Every protocol here has the same skeleton: exchange values, check whether a large enough group already agrees, and if not, let a coin break the tie in a way that can never undo a decision already made. The differences are in what the coin is, who proposes, and how many messages it costs.*

#### **Ben-Or's Protocol, Step by Step**
Crash-fault version (Protocol A in the paper), $n > 2t$, each process $p$ starts with a bit $x_p$ ([Ben-Or](https://cs.nyu.edu/~apanda/classes/sp25/papers/benor83.pdf)):

1. Set round $r = 1$.
2. **Report.** Send $(1, r, x_p)$ to everyone.
3. Wait for $n - t$ round-$r$ reports. If **more than $n/2$** of them carry the same value $v$, send the proposal $(2, r, v, D)$. Otherwise send $(2, r, ?)$.
4. Wait for $n - t$ round-$r$ proposals.
    - If there is at least one $(2, r, v, D)$: set $x_p = v$.
    - If there are **more than $t$** messages $(2, r, v, D)$: **decide** $v$.
    - Otherwise: set $x_p$ to 0 or 1 with probability 1/2 each.
5. $r = r + 1$; go to step 2.

Waiting for $n - t$ messages, never for all $n$, is what makes it asynchronous: up to $t$ processes may be dead, so you can only wait for the rest. There is no timeout anywhere.

```mermaid
flowchart TD
    A[Round r: broadcast report x_p] --> B[Wait for n - t reports]
    B --> C{More than n/2 reports say v?}
    C -- yes --> D[Broadcast D-proposal for v]
    C -- no --> E[Broadcast '?']
    D --> F[Wait for n - t proposals]
    E --> F
    F --> G{More than t D-proposals for v?}
    G -- yes --> H[Decide v, set x_p = v]
    G -- no --> I{At least one D-proposal for v?}
    I -- yes --> J[x_p = v]
    I -- no --> K[x_p = coin flip]
    H --> L[r = r + 1]
    J --> L
    K --> L
    L --> A
```

#### **Why Ben-Or Is Safe**
Two counting facts carry the proof. First, in one round only one value can ever get a D-proposal:

$$
|S_v| > \tfrac{n}{2} \;\wedge\; |S_{v'}| > \tfrac{n}{2} \;\Rightarrow\; S_v \cap S_{v'} \neq \emptyset
$$

*Plain English:* a process sends D for $v$ only after more than half of all processes reported $v$ in this round. If someone else sent D for $v' \neq v$, more than half reported $v'$. Two majorities overlap, and nobody reports two values in one round, so $v = v'$. This is the same quorum-intersection argument as Paxos ([[Paxos]], [[Flexible Quorums]]).

Second, once one process decides, everyone follows within a round:

$$
\#D(v) \ge t + 1 \;\text{ and each process hears } n - t \text{ of } n \;\Rightarrow\; \text{each process sees at least one } D(v)
$$

*Plain English:* a decider saw more than $t$ D-proposals for $v$. Any other process misses at most $t$ of the $n$ proposals, so it sees at least one of them and sets $x_p = v$. Next round every process reports $v$, everyone sends D for $v$, and everyone decides $v$. Ben-Or's Theorem 1 states this: if some process decides $v$ in round $r$, the others decide $v$ by the next round.

The coin is only flipped by a process that saw no D-proposal at all, which can only happen when the inputs were split, so a coin can never override a value that is already locked in. That is why the coin hurts only speed, never safety ([Brooker's walkthrough](https://brooker.co.za/blog/2014/01/12/ben-or/)).

#### **Worked Example: Five Nodes, Two Crashes Allowed**
$n = 5$, $t = 2$, so each step waits for $n - t = 3$ messages. "More than $n/2$" means at least 3, so a D-proposal needs all 3 received reports to agree. Deciding needs more than $t$, so 3 D-proposals.

Inputs: A = 1, B = 1, C = 1, D = 0, E = 0.

| Round 1 | Reports received (first 3) | Sends | Proposals received (first 3) | Result |
|---|---|---|---|---|
| A | A1, B1, C1 | D(1) | A: D(1), B: ?, D: ? | 1 D-proposal: adopt 1 |
| B | A1, B1, D0 | ? | A: D(1), B: ?, E: ? | 1 D-proposal: adopt 1 |
| C | B1, C1, E0 | ? | B: ?, C: ?, D: ? | none: flip coin, gets 0 |
| D | C1, D0, E0 | ? | C: ?, D: ?, E: ? | none: flip coin, gets 1 |
| E | A1, D0, E0 | ? | A: D(1), D: ?, E: ? | 1 D-proposal: adopt 1 |

No one decided, but now A, B, D, E hold 1 and only C holds 0. In round 2, any process whose first three reports are all 1 sends D(1); if three processes do so and the others hear them, everyone decides 1. A scheduler that wants to prolong things can keep showing C's 0 to some processes, but it cannot stop every coin-flipping process from landing on 1 forever. Had the inputs been all 1, every process would have seen three 1s, sent D(1), received three D(1)s and decided in round 1, which is the validity case of Theorem 1.

#### **Swapping in a Common Coin**
Replace "flip a local coin" with "read the round-$r$ common coin $c_r$". At most one value $v$ can have D-proposals in a round, so the processes that did not flip all hold $v$. The ones that did flip all get the same $c_r$, and $c_r = v$ with probability 1/2 if the adversary cannot predict it. When that happens, every process starts the next round with $v$ and decides. So each round ends the protocol with probability at least about 1/2, and the expected number of rounds is a small constant instead of exponential. This is the step from Ben-Or to Rabin, Cachin-Kursawe-Shoup, MMR and Rabia.

#### **Byzantine Asynchronous Agreement**
With Byzantine processes, two things change:

- **Thresholds rise.** Ben-Or's Byzantine version needs $n \ge 5t$ and replaces "more than $n/2$" with "more than $(n+t)/2$" ([Ben-Or, Protocol B](https://cs.nyu.edu/~apanda/classes/sp25/papers/benor83.pdf)). Bracha's 1987 protocol reaches the optimal $n > 3t$, the same bound as [[Byzantine Fault Tolerance|PBFT]], by first passing values through [[Reliable Broadcast]] so a liar cannot tell different processes different things.
- **Values must be filtered.** MMR's *BV-broadcast* relays a binary value once $t + 1$ processes sent it (so at least one honest process did) and accepts it once $2t + 1$ did, so a value that only Byzantine processes sent never gets accepted. With a weak common coin this gives $t < n/3$, $O(n^2)$ messages per round, constant expected rounds, and no signatures ([Mostéfaoui, Moumen, Raynal](https://core.ac.uk/download/49503851.pdf)).

#### **From One Bit to a Log: HoneyBadgerBFT, Dumbo and DAGs**
**HoneyBadgerBFT (2016).** Its authors argued that PBFT-style protocols "rely critically on network timing assumptions" and that a protocol for adversarial deployments should not ([Miller et al.](https://eprint.iacr.org/2016/199)). Each epoch every node reliably broadcasts a batch; then $n$ binary agreements decide which batches made it, giving an asynchronous common subset. Threshold encryption of batches stops the adversary from censoring transactions it can read. It reported tens of thousands of transactions per second over a hundred-plus nodes on a WAN.

**Dumbo (CCS 2020).** The $n$ binary agreements were the bottleneck. Dumbo1 runs only a small number $k$ of them, independent of $n$, and Dumbo2 a constant number, using multi-valued validated agreement (MVBA). On 100 EC2 instances in 10 regions it reported multi-fold latency and throughput gains over HoneyBadgerBFT ([Guo et al.](https://eprint.iacr.org/2020/841)). **Dumbo-NG (CCS 2022)** runs transaction broadcast continuously alongside a sequence of MVBA instances, reporting 4 to 8 times Dumbo's peak throughput on up to 64 nodes across 16 AWS regions, with latency that stays nearly flat as load rises ([Gao et al.](https://arxiv.org/pdf/2209.00750)).

**DAG-Rider (PODC 2021) and Tusk (EuroSys 2022).** Processes reliably broadcast blocks that reference earlier blocks, building a DAG of who saw what. Ordering then needs no extra messages: each process reads the DAG locally. DAG-Rider groups rounds into waves of four; when a process finishes a wave it reads a common coin that names one process, whose block from the wave's first round becomes the wave leader. The leader is committed if at least $2f + 1$ blocks in the wave's fourth round have a path to it, which happens with probability about 2/3 per wave, so a commit takes about six rounds in expectation ([DAG-Rider](https://arxiv.org/pdf/2102.08325v1)). Because the coin is drawn after the DAG is built, the adversary cannot target the anchor in advance. Tusk runs this idea on the Narwhal mempool and reported about 160,000 transactions/s at about 3 s latency on a WAN ([Narwhal and Tusk](https://arxiv.org/abs/2105.11827)). The partially synchronous successors (Bullshark, Mysticeti) are in [[Byzantine Fault Tolerance]] and [[Leaderless Consensus]].

#### **Rabia: Randomized Crash-Fault SMR in One Datacenter**
Rabia (SOSP 2021) asks what randomized consensus buys a plain crash-fault replicated log ([Pan et al.](https://ar5iv.arxiv.org/html/2109.12616)):

- $n \ge 2f + 1$, crash faults, static membership.
- Each replica keeps pending client requests in a min-priority queue ordered by timestamp. For each log slot, every replica proposes the head of its queue.
- A **weak multi-valued consensus** runs an exchange step and then Ben-Or's binary agreement with a common coin taken from a seeded PRNG, which costs no messages. The binary question is effectively "do we commit the request most replicas proposed, or nothing?" A slot can decide NULL, and the proposals go back in the queue.
- No leader means no fail-over protocol, and log compaction is simple: a replica can drop a slot once it has executed it.
- The fast path is three message delays, taken 99.58% of the time in their open-loop runs; the proven average is five.
- The bet is a datacenter network where the oldest request usually reaches most replicas first, so their queue heads match. With three replicas in one availability zone it reported up to 1.5 times EPaxos's throughput; with more replicas or zones it was comparable to EPaxos. Safety was machine-checked in Ivy and Coq.

A later errata, credited to Wen Zhang and Aurojit Panda, describes a flaw in how a node recovered the agreed command after Ben-Or decided "commit": the node that saw the matching proposals could have crashed. The fix is to run Ben-Or directly over "NULL or this request" ([Rabia errata](https://cs.nyu.edu/~apanda/classes/sp24/papers/rabia-errata.pdf)). It is a good reminder that the reduction from bits to commands is where these protocols get subtle.

#### **QuePaxa: Hedged Proposers Instead of Timeouts**
QuePaxa (SOSP 2023, Tennage, Basescu, Kokoris-Kogias, Syta, Jovanovic, Estrada-Galiñanes, Ford) is crash-fault, $n \ge 2f + 1$, and assumes a content-oblivious adversary that controls delays but cannot read messages ([QuePaxa](https://bford.info/pub/os/quepaxa/quepaxa.pdf)). Each replica plays two roles:

- **Recorder (passive).** Stores, per slot, an *interval summary register* (ISR): a constant-size summary of the proposals it has seen in each step, aggregated with integer max. Proposals are triples $\langle \text{priority}, \text{proposer}, \text{value}\rangle$, so the highest-priority proposal wins.
- **Proposer (active).** Drives a slot through rounds of four phases. The logical clock is $\text{step} = 4 \times \text{round} + \text{phase}$, and every step is one round trip to $n - f$ recorders. Phase 0 sends prioritized proposals; phases 1 and 2 spread and gather what each proposer has seen and check for a decision; phase 3 runs only if the round did not decide, to set up the next.

**The fast path.** In round 1 the current leader proposes with the reserved top priority $H$. If that proposal reaches a quorum in phase 0, the slot is decided in **one round trip**, like Multi-Paxos.

**Hedging instead of timing out.** Other proposers are scheduled to start after increasing delays: the leader at 0, the second proposer after $\delta$, the third after $2\delta$, and so on. A proposer only starts if it has not yet seen the step complete. If the leader is slow or dead, the next proposer simply starts working on the same slot. Later rounds are leaderless: proposers draw random priorities between 1 and $H - 1$, and the highest wins. The paper shows each leaderless round succeeds with probability at least 1/2, so a slot finishes in fewer than two rounds in expectation, and "simultaneous proposers do not destructively interfere, and can even help each other complete consensus rounds faster." This is the [[Tail Latency and Hedging|hedged request]] idea from tail latency, applied to consensus.

Why hedging beats timeouts: a too-short timeout in Raft triggers an election that *stops* the current leader's work. A too-short hedge in QuePaxa only adds a second proposer whose proposal merges with the first. So $\delta$ affects efficiency, not availability; in their experiments, throughput held at 25k commands/s for any hedging delay, while Multi-Paxos and Raft needed timeouts above about 330 ms (about 1.8 times the 180 ms RTT).

**Picking the leader.** The leader choice is tuned like a multi-armed bandit: for the first $2n + 1$ epochs leadership rotates round-robin, then replicas are ranked by observed epoch completion time and the schedule is recomputed every epoch. In a five-replica heterogeneous setup it found a leader with 3.8 ms latency in about 4 s, 1.4 ms better than Multi-Paxos and Raft with a fixed leader.

```mermaid
sequenceDiagram
    participant L as Leader (delay 0)
    participant P2 as Proposer 2 (delay δ)
    participant R as Recorders (n - f)
    Note over L,R: Normal case: fast path
    L->>R: Phase 0, priority H, value x
    R-->>L: quorum stores ⟨H, L, x⟩
    Note over L: decided in 1 round trip
    Note over L,R: Leader slowed by the network
    L-)R: Phase 0, priority H (delayed)
    Note over P2: δ passes, step not complete
    P2->>R: Phase 0, priority H-k, value y
    R-->>P2: summaries of all proposals seen
    P2->>R: Phases 1 to 3 (spread, gather, decide)
    R-->>P2: decision: highest-priority proposal
    Note over L,P2: both proposers converge on one value, no view change
```

**Results** (Go prototype, AWS c4.4xlarge replicas; WAN across Tokyo, Mumbai, Singapore, Ireland and São Paulo):

| Scenario | QuePaxa | Comparison |
|---|---|---|
| LAN, normal case | 584k cmd/s at 5.8 ms median | Multi-Paxos 400k at 5.6 ms; EPaxos-commit 699k |
| WAN, normal case | 250k cmd/s | EPaxos-exec about 400 ms higher median latency at 50k to 200k |
| WAN, adversarial delays on a minority | at least 75k cmd/s at 380 ms median | Multi-Paxos and Raft saturate at 2.5k |
| Leader crash | recovers in 303 to 473 ms across hedging delays | Raft and Multi-Paxos wait out their election timeout |
| LAN, 3 to 13 replicas | 584k to 467k cmd/s | on average 35% above Multi-Paxos (credited to batch dissemination) |

#### **RACS: A Raft Fast Path With a Randomized Fallback**
RACS, from the same group, keeps Raft's structure: a leader commits in one round trip while the network behaves. When the leader stalls, replicas do not run a view change; they switch to a randomized fallback where every replica proposes blocks at once and a common coin picks one fallback chain. SADL, a separate dissemination layer, lets each replica build its own chain of command batches so that consensus blocks only carry small references ([Tennage, Desjardins, Kokoris-Kogias](https://arxiv.org/pdf/2404.04183)).

| Setting (5 replicas) | RACS | Multi-Paxos / Raft | SADL-RACS |
|---|---|---|---|
| Adversarial WAN (500 ms delay on a random minority) | about 28k cmd/s | about 2.8k | about 196k |
| Synchronous WAN | about 200k cmd/s at 300 ms | comparable | about 500k, about 500 ms more latency |
| Synchronous LAN | about 420k cmd/s | about 450k / 440k | |

The design point: pay nothing extra in the common case, and fall back to asynchronous progress only when timing breaks, instead of always running the asynchronous protocol.

#### **The Protocols Side by Side**

| Protocol | Faults | Coin | Messages / leader | Strength | Weakness |
|---|---|---|---|---|---|
| Ben-Or (1983) | $n>2t$ crash, $n \ge 5t$ Byzantine | Local | All-to-all; no leader | Simplest possible | Expected rounds can be exponential |
| Bracha (1987) | $t<n/3$ Byzantine | Local | Reliable broadcast first | Optimal resilience | Slow without a common coin |
| MMR (2014) | $t<n/3$ Byzantine | Weak common coin | $O(n^2)$ per round, no signatures | Constant expected rounds | Coin setup still needed |
| HoneyBadgerBFT (2016) | $t<n/3$ Byzantine | Threshold | $n$ broadcasts + $n$ ABAs per epoch | First practical async BFT | $n$ ABAs dominate latency |
| Dumbo / Dumbo-NG (2020, 2022) | $t<n/3$ Byzantine | Threshold | Few or constant ABAs; MVBA | Multi-fold faster | Heavier cryptography |
| DAG-Rider / Tusk (2021, 2022) | $t<n/3$ Byzantine | Threshold, revealed after the DAG | Zero extra messages to order | High throughput | Several seconds of latency |
| Rabia (2021) | $f<n/2$ crash | Seeded PRNG | All-to-all; no leader | No fail-over code | Assumes datacenter ordering |
| QuePaxa (2023) | $f<n/2$ crash | Random priorities | Leader fast path + hedged proposers | No timeouts for liveness, WAN-robust | Four-phase slow path |
| RACS (2024) | $f<n/2$ crash | Common coin in fallback | Raft path + randomized fallback | Raft-speed when synchronous | Two modes to get right |

## ***Where It Is Now***
---
*As of November 2026, asynchronous consensus has one announced industrial deployment on the crash-fault side (Cloudflare's Meerkat, still experimental) and a mature research line on the Byzantine side. The live research questions are how to get leader-speed in good periods without paying for asynchrony, and how to survive adversaries that move.*

- **Cloudflare Meerkat (announced July 8, 2026).** A global consensus service built on QuePaxa, written in Rust. Any replica can accept writes at any time; a leader is optional and only saves round trips (one round trip if the leader proposes, three if another replica does, more on collisions). Clients may send the same proposal to several replicas at once. Proofs of concept ran with up to 50 replicas worldwide, where "leaders failed constantly" with no rise in error rate. It is experimental and internal-only, first for small control-plane state such as which replica leads a replicated database, with a transactional key-value store and a leasing system planned. Cloudflare has promised posts on formal verification of parts of the Rust code and on [[Deterministic Simulation Testing|deterministic simulation testing]], and a peer-reviewed manuscript is in preparation ([Cloudflare](https://blog.cloudflare.com/meerkat-introduction)). It has not published latency numbers; see [[Wide-Area Consensus]] for how it fits among WAN designs.
- **Hybrid designs.** RACS/SADL shows the pattern most likely to reach production systems: a Raft-like one-round-trip path plus a randomized fallback, so a stalled leader triggers coin-driven progress instead of an election ([RACS](https://arxiv.org/pdf/2404.04183)).
- **Moving adversaries (November 2026).** Abraham, Alpturer, Garimidi, Neu, Roughgarden and Tas study an adversary that keeps crashing whoever is leading, which defeats many protocols even in a synchronous network. Their ML-FVS extends fixed-view [[Simplex Consensus|Simplex]] with several leaders per view; replicas vote on all proposals they have seen, and a threshold random beacon revealed *after* the votes ranks the leaders ([arXiv 2611.01323](https://arxiv.org/abs/2611.01323)). This is QuePaxa's "many proposers, randomness picks" idea arriving in the Byzantine, leader-based world.
- **Byzantine side.** Asynchronous BFT is the theory under DAG-based blockchain consensus. Most deployed DAG protocols now run partially synchronous variants for lower latency, keeping the asynchronous ones as the robust baseline ([[Byzantine Fault Tolerance]], [[Proof-of-Stake Consensus]]).
- **CFT DAGs.** Nemo-Nemo (2026) brings DAG-based ordering to crash-fault WAN consensus ([[Wide-Area Consensus]]).

## ***Trade-offs & Open Problems***
---
*Randomized protocols trade a bounded worst case for an unbounded but improbable one, and trade simple timeouts for more phases and more messages. Whether that is worth it depends on how often your network actually misbehaves.*

- **Expected, not bounded.** Termination has probability 1 and a small expected round count, but no fixed upper bound. Operators used to "election takes at most X" have to reason about tails instead.
- **Slow path cost.** Ben-Or-style rounds are two all-to-all exchanges; QuePaxa's slow path is four phases per round. When the network is good, a leader-based protocol with a well-tuned timeout is as fast or faster (Multi-Paxos had slightly lower LAN median latency than QuePaxa, and EPaxos-commit higher LAN throughput).
- **The coin is a trust assumption.** Unpredictable common coins need threshold cryptography and a setup phase (a dealer or distributed key generation). Seeded PRNG coins, as in Rabia, are free but only safe against an adversary that cannot exploit them; liveness, not safety, is what is at risk.
- **Adversary model fit.** QuePaxa assumes a content-oblivious adversary. A network operator, or a compromised router, may see more.
- **Reductions are subtle.** Going from binary agreement to commands is where bugs hide, as the Rabia errata shows. [[Leaderless Consensus]] has the same history with EPaxos.
- **Message complexity.** All-to-all rounds cost $O(n^2)$ messages; Meerkat's 50-replica proofs of concept are large for crash-fault consensus, and how they behave under load is not yet published.
- **Testing and verification.** Randomized protocols are hard to test with fixed schedules. [[Deterministic Simulation Testing]] with seeded coins and [[Formal Methods in Practice|formal methods]] (Ivy/Coq for Rabia; Cloudflare's planned verification) are the tools being used.
- **Open questions.** How to choose hedging delays and leaders automatically on changing WANs; how to bring asynchronous fallbacks into existing Raft codebases; and how to combine asynchrony with [[Reconfiguration]], where membership itself changes.

## ***Resources***
---
*Read Ben-Or's two-page protocol and Marc Brooker's walkthrough first, then the QuePaxa paper for the modern crash-fault design, then HoneyBadgerBFT for the Byzantine branch.*

**Papers**
- [Another Advantage of Free Choice (Ben-Or, 1983)](https://cs.nyu.edu/~apanda/classes/sp25/papers/benor83.pdf): the original randomized protocols.
- [Randomized Byzantine Generals (Rabin, 1983)](https://courses.csail.mit.edu/6.852/15/papers/rabin.pdf): the shared coin.
- [Impossibility of Distributed Consensus with One Faulty Process (FLP, 1985)](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf).
- [Randomized Protocols for Asynchronous Consensus (Aspnes, 2003)](https://arxiv.org/abs/cs/0209014): survey.
- [Random Oracles in Constantinople (Cachin, Kursawe, Shoup, 2000)](https://eprint.iacr.org/2000/034): threshold coins.
- [Signature-Free Asynchronous Binary Byzantine Consensus (Mostéfaoui, Moumen, Raynal)](https://core.ac.uk/download/49503851.pdf).
- [The Honey Badger of BFT Protocols (Miller et al., 2016)](https://eprint.iacr.org/2016/199).
- [Dumbo (Guo et al., CCS 2020)](https://eprint.iacr.org/2020/841) and [Dumbo-NG (Gao et al., CCS 2022)](https://arxiv.org/pdf/2209.00750).
- [All You Need is DAG (Keidar et al., PODC 2021)](https://arxiv.org/abs/2102.08325) and [Narwhal and Tusk (Danezis et al.)](https://arxiv.org/abs/2105.11827).
- [Rabia (Pan et al., SOSP 2021)](https://ar5iv.arxiv.org/html/2109.12616) and its [errata](https://cs.nyu.edu/~apanda/classes/sp24/papers/rabia-errata.pdf).
- [QuePaxa: Escaping the Tyranny of Timeouts in Consensus (SOSP 2023)](https://bford.info/pub/os/quepaxa/quepaxa.pdf); code at [dedis/quepaxa](https://github.com/dedis/quepaxa).
- [RACS and SADL (Tennage, Desjardins, Kokoris-Kogias)](https://arxiv.org/pdf/2404.04183).
- [Beyond Leaderless: Randomized Consensus Against Mobile Crashes (Nov 2026)](https://arxiv.org/abs/2611.01323).

**Practitioners**
- [Marc Brooker: Ben-Or's algorithm](https://brooker.co.za/blog/2014/01/12/ben-or/): a readable walkthrough with simulation.
- [Decentralized Thoughts: Bracha's reliable broadcast](https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast).
- [Cloudflare: Introducing Meerkat (July 2026)](https://blog.cloudflare.com/meerkat-introduction).

## ***Related Notes***
---
*Asynchronous consensus is the randomized branch of the consensus family; these notes cover the timing models it escapes, the leader-based protocols it competes with, and the building blocks it uses.*

- [[Failure Models]] — FLP, partial synchrony, and why timeouts are guesses.
- [[Paxos]] — the leader-based baseline; same quorum intersection, different way out of FLP.
- [[Raft]] — randomized election timeouts, the timing-based escape that QuePaxa replaces.
- [[Leaderless Consensus]] — EPaxos and DAG protocols; leaderless without randomized termination.
- [[Wide-Area Consensus]] — where timeouts hurt most, and where Meerkat fits.
- [[Simplex Consensus]] — the partially synchronous protocol that ML-FVS extends.
- [[Byzantine Fault Tolerance]] — PBFT, HotStuff and partially synchronous DAG protocols.
- [[Proof-of-Stake Consensus]] — stake-weighted BFT; DAG and threshold-coin ideas in production chains.
- [[Reliable Broadcast]] — Bracha's echo/ready broadcast, the building block under asynchronous BFT.
- [[Tail Latency and Hedging]] — the hedged request idea that QuePaxa's proposers borrow.
- [[Gray and Fail-Slow Failures]] — slow-but-alive leaders that fool timeouts.
- [[Flexible Quorums]] — quorum intersection, the counting argument behind every safety proof here.
- [[Deterministic Simulation Testing]] — how randomized protocols get tested reproducibly.
- [[Proofs of Storage and Retrievability]] — why deadline-based storage challenges break without a delay bound, and Walrus's asynchronous challenge.
- [[Verifiable Delay Functions and Randomness Beacons]] — threshold BLS beacons like drand, which produce the same kind of unpredictable common coin as a public service.
