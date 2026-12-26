---
tags:
  - distributed-systems
  - broadcast
  - reliable-broadcast
  - byzantine
  - bracha
  - asynchrony
  - erasure-coding
status: complete
sources:
  - https://doi.org/10.1016/0890-5401(87)90054-x
  - https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast
  - https://dcl.epfl.ch/site/_media/education/sdc_byzconsensus.pdf
  - https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf
  - https://microsoft.com/en-us/research/wp-content/uploads/2016/02/msr-tr-2008-162.pdf
  - https://samlaf.github.io/blockchain/bft-broadcast.html
  - https://ar5iv.labs.arxiv.org/html/2109.12454
  - https://arxiv.org/abs/2102.07240v3
  - https://arxiv.org/pdf/2610.05445
  - https://eprint.iacr.org/2021/777
  - https://eprint.iacr.org/2024/571
  - https://eprint.iacr.org/2026/2337
  - https://arxiv.org/pdf/2312.16253
  - https://arxiv.org/abs/1908.01738v3
  - https://arxiv.org/pdf/2104.03673
  - https://arxiv.org/pdf/2105.11827.pdf
  - https://arxiv.org/pdf/2310.14821
  - https://docs.monad.xyz/monad-arch/consensus/raptorcast
  - https://eprint.iacr.org/2026/2504
  - https://blog.can.ac/2025/12/25/optimizing-brachas-reliable-broadcast/
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Broadcast Family|The Broadcast Family]]
    - [[#Crash Faults: Regular and Uniform|Crash Faults: Regular and Uniform]]
    - [[#Byzantine Faults: Consistent vs Reliable|Byzantine Faults: Consistent vs Reliable]]
    - [[#Not to Be Confused With|Not to Be Confused With]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Eager Reliable Broadcast for Crashes|Eager Reliable Broadcast for Crashes]]
    - [[#Echo Broadcast: Consistency Without Totality|Echo Broadcast: Consistency Without Totality]]
    - [[#Bracha's Double-Echo Broadcast|Bracha's Double-Echo Broadcast]]
    - [[#Why the Thresholds Work|Why the Thresholds Work]]
    - [[#Worked Example: Four Nodes, a Lying Sender|Worked Example: Four Nodes, a Lying Sender]]
    - [[#Cutting the Bytes: Erasure-Coded Broadcast|Cutting the Bytes: Erasure-Coded Broadcast]]
    - [[#Cutting the Steps: Two-Round Fast Paths|Cutting the Steps: Two-Round Fast Paths]]
    - [[#Where Reliable Broadcast Sits Inside Bigger Protocols|Where Reliable Broadcast Sits Inside Bigger Protocols]]
    - [[#The Variants Side by Side|The Variants Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Reliable broadcast lets one sender give a message to everyone so that all correct nodes deliver the same thing or nothing, even if the sender lies or crashes halfway. It does not order messages, so it is weaker and cheaper than consensus, and it is the layer that asynchronous BFT protocols, DAG mempools and federated voting are built on.*

- **The promise.** If a correct node delivers message $m$ from a sender, every correct node eventually delivers $m$, and no correct node delivers anything else for that broadcast. A faulty sender can make the broadcast deliver nothing, but it cannot make correct nodes disagree ([Cachin, EPFL notes](https://dcl.epfl.ch/site/_media/education/sdc_byzconsensus.pdf)).
- **Crash faults are easy.** Every node relays a message the first time it sees it. That costs $O(n^2)$ messages per broadcast but survives a sender that crashes mid-send ([Kleppmann, Cambridge notes](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf)).
- **Byzantine faults need two rounds of voting.** Bracha's protocol (1987) adds ECHO and READY rounds. With $n > 3f$ nodes, a node sends READY after a supermajority of matching ECHOs, *or* after $f + 1$ READYs (the **amplification** rule), and delivers after $2f + 1$ READYs. It needs no signatures and works with no timing assumptions at all ([Bracha, Information and Computation 1987](https://doi.org/10.1016/0890-5401(87)90054-x); [Decentralized Thoughts](https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast)).
- **Consistent vs reliable.** Drop the READY round and you get *consistent* broadcast: still no disagreement, but some correct nodes may deliver while others never do. Narwhal's availability certificates are consistent broadcast plus a pull step to recover totality ([Narwhal and Tusk](https://arxiv.org/pdf/2105.11827.pdf)).
- **The two costs people attack.** Bytes: Bracha sends the whole message $O(n^2)$ times; erasure-coded versions bring that to $O(n|m| + \kappa n^2)$ bits ([Das, Xiang, Ren, CCS 2021](https://eprint.iacr.org/2021/777)). Steps: Bracha takes 3 message steps; 2 are possible only with $n \ge 4f$ when signatures are not used ([Abraham, Ren, Xiang](https://ar5iv.labs.arxiv.org/html/2109.12454)).
- **Where it is now (Nov 2026).** Production DAG chains moved away from per-block certificates (Sui switched to the uncertified Mysticeti DAG in July 2024, cutting median latency from 2,890 ms to 650 ms in its benchmark), block propagation uses erasure-coded fan-out such as Monad's RaptorCast, and October 2026 papers target stake-weighted bandwidth balance and optimistic two-step delivery.

## ***The Problem***
---
*Sending one message to many nodes sounds trivial until the sender can crash partway through or tell different nodes different things. Reliable broadcast is the guarantee that the group ends up with one story about what the sender said.*

Picture a validator that wants to share a block with 99 others. Three things can go wrong:

1. **The sender crashes mid-send.** It reaches 40 nodes and dies. Now 40 have the block and 59 never will unless someone else passes it on.
2. **The network drops or delays.** Some copies arrive minutes late. In an asynchronous network, nobody can tell "late" from "never" ([[Failure Models]]).
3. **The sender is Byzantine.** It sends block $A$ to half the validators and block $A'$ to the other half, both validly signed. This is **equivocation**, and a naive "relay what you got" scheme spreads both versions.

Every higher-level protocol has to deal with these cases somewhere. Reliable broadcast handles them once, below everything else, so that consensus, [[Replication|state machine replication]] or a mempool can assume: "if any correct node accepted this sender's message for slot $k$, everyone will, and it is the same message."

What reliable broadcast does **not** do is order messages from different senders. Two senders broadcasting at once may be delivered in different orders at different nodes. Agreeing on an order is [[Asynchronous Consensus|consensus]] (atomic broadcast), which is strictly harder: FLP rules it out deterministically in asynchrony, while Bracha's broadcast is deterministic and always terminates when the sender is correct.

## ***Foundations***
---
*Broadcasts form a ladder: each rung adds an ordering or fault guarantee on top of the one below. Knowing which rung a protocol needs tells you its minimum cost.*

#### **The Broadcast Family**
The crash-fault hierarchy, as taught in Kleppmann's Cambridge course ([notes, §4](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf)):

| Broadcast | Adds | Typical use |
|---|---|---|
| Best-effort | Send once to everyone; may lose messages if the sender fails | Monitoring, metrics |
| **Reliable** | Every non-faulty node delivers every message | Base layer for everything below |
| FIFO | Messages from one sender delivered in send order | Per-client update streams |
| Causal | If broadcast $a$ happened before $b$, everyone delivers $a$ first | Op-based [[CRDTs]] |
| Total order (atomic) | Every node delivers all messages in the same order | Replicated logs; equivalent to consensus |

Each row implies the rows above it. Causal broadcast is FIFO broadcast; total order is the expensive jump.

```mermaid
flowchart LR
    BE[Best-effort] --> RB[Reliable]
    RB --> FIFO[FIFO]
    FIFO --> C[Causal]
    RB --> TO[Total order<br/>= consensus]
    C --> FTO[FIFO-total order]
    TO --> FTO
```

#### **Crash Faults: Regular and Uniform**
Hadzilacos and Toueg's 1994 report fixed the vocabulary that later papers reuse ([as cited by Zhang and Chen, MSR-TR-2008-162](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/msr-tr-2008-162.pdf)):

- **Validity:** if a correct process broadcasts $m$, it eventually delivers $m$.
- **Integrity:** each message is delivered at most once, and only if it was broadcast. The uniform version applies this to faulty processes too.
- **Agreement (regular):** if a *correct* process delivers $m$, all correct processes eventually deliver $m$.
- **Uniform agreement:** if *any* process delivers $m$, even one that crashes right afterward, all correct processes eventually deliver $m$.

The difference matters when delivery has side effects. A node that delivers, writes to a client, then crashes has leaked $m$ to the outside world. Regular agreement allows the survivors to never see $m$; uniform agreement forbids it. Uniformity typically means waiting for a majority to hold $m$ before delivering.

#### **Byzantine Faults: Consistent vs Reliable**
With Byzantine nodes, "the same message" becomes the hard part. Cachin's definitions ([EPFL notes, Defs. 1 and 6](https://dcl.epfl.ch/site/_media/education/sdc_byzconsensus.pdf)):

| Property | Consistent broadcast | Reliable broadcast |
|---|---|---|
| **Validity:** correct sender's $m$ is delivered by all correct nodes | ✓ | ✓ |
| **Integrity:** at most one delivery; if the sender is correct, it really sent $m$ | ✓ | ✓ |
| **Consistency:** correct nodes that deliver, deliver the same $m$ | ✓ | ✓ |
| **Totality:** if one correct node delivers, all correct nodes eventually deliver | ✗ | ✓ |

Totality is the property a faulty sender attacks in consistent broadcast: it gathers just enough endorsements to convince some correct nodes and then never shows the proof to the rest ([BFT broadcast notes](https://samlaf.github.io/blockchain/bft-broadcast.html)). Consensus layered on top then waits forever for a message some peers have and others never will.

The resilience bound is $n > 3f$ for both, the same bound as [[Byzantine Fault Tolerance|BFT consensus]], and it holds even under partial synchrony ([Decentralized Thoughts](https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast)).

#### **Not to Be Confused With**
- **Byzantine broadcast** (Dolev-Strong, 1983): a *synchronous*, terminating primitive where everyone must output something even if the sender is silent, solvable for $f < n$ with signatures. Recent work brought it to $\tilde{O}(n^2)$ communication ([Efron, Komatovic, Ren, Oct 2026](https://eprint.iacr.org/2026/2504)). Reliable broadcast is the asynchronous cousin that allows "deliver nothing" when the sender is faulty.
- **Collective broadcast** in MPI and NCCL ([[Collective Communication]]): moving one buffer to many GPUs as fast as possible, with no faulty participants assumed.
- **[[Gossip and Membership|Gossip]]**: a way to *implement* best-effort or probabilistic reliable dissemination, with guarantees "with high probability" rather than always.

## ***How We Got Here***
---
*The Byzantine protocol was settled in the mid-1980s; the 1990s added signed variants and crash-fault vocabulary; the 2000s added erasure coding; and since blockchains made it a hot path, work has gone into bytes, steps and stake.*

```mermaid
timeline
    title Reliable broadcast
    1984 : Bracha conference version
    1987 : Bracha double-echo in Information and Computation : Srikanth-Toueg authenticated echo
    1994 : Reiter signed echo : Hadzilacos-Toueg modular broadcasts
    2005 : Cachin-Tessaro erasure-coded dispersal
    2016 : HoneyBadgerBFT builds ACS from n reliable broadcasts
    2019 : Scalable BRB with random samples
    2021 : Das-Xiang-Ren O(n|m| + kn^2) : Good-case latency bounds : DAG-Rider and Narwhal
    2024 : MiniCast : Message-adversary BRB : Sui moves to Mysticeti
    2026 : Stake-balanced coded RBC : Optimistic RBC in three steps
```

| Year | Step | What it added | Source |
|---|---|---|---|
| 1987 | **Bracha** | ECHO/READY broadcast with $f+1$ amplification; optimal $n > 3f$ without signatures; used to lift Ben-Or's agreement from $n > 5f$ to $n > 3f$ | [Bracha 1987](https://doi.org/10.1016/0890-5401(87)90054-x); [DT](https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast) |
| 1987 | **Srikanth, Toueg** | Authenticated echo broadcast: consistent broadcast in two steps | [Cachin notes](https://dcl.epfl.ch/site/_media/education/sdc_byzconsensus.pdf) |
| 1994 | **Reiter** | Signed echo broadcast: $O(n)$ messages by having the sender collect signatures | [Cachin notes](https://dcl.epfl.ch/site/_media/education/sdc_byzconsensus.pdf) |
| 1994 | **Hadzilacos, Toueg** | Modular crash-fault definitions: reliable, uniform, FIFO, causal, atomic | [cited in MSR-TR-2008-162](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/msr-tr-2008-162.pdf) |
| 2005 | **Cachin, Tessaro** | Asynchronous verifiable information dispersal: broadcast coded fragments, not copies | [cited in Albouy et al.](https://arxiv.org/pdf/2312.16253) |
| 2019 | **Guerraoui et al.** | Replace quorums with small random samples; logarithmic per-node cost, probabilistic guarantees | [DISC 2019](https://arxiv.org/abs/1908.01738v3) |
| 2021 | **Das, Xiang, Ren** | $O(n\lvert m\rvert + \kappa n^2)$ bits with only hash functions, no trusted setup | [CCS 2021](https://eprint.iacr.org/2021/777) |
| 2021 | **Abraham, Ren, Xiang** | Tight good-case latency: 2 rounds iff $n \ge 4f$, else 3 | [arXiv 2109.12454](https://ar5iv.labs.arxiv.org/html/2109.12454) |
| 2024 | **Locher, Shoup (MiniCast)** | $1.5\lvert m\rvert n + O(\kappa n^2 \log n)$ bits, down from $2\lvert m\rvert n$ for long messages | [ePrint 2024/571](https://eprint.iacr.org/2024/571) |
| 2024 | **Albouy et al.** | BRB that also survives an adversary dropping messages, at near-optimal cost | [OPODIS 2024](https://arxiv.org/pdf/2312.16253) |
| 2026 | **Shoup** | Coded RBC that does not overload the highest-stake validators | [ePrint 2026/2337](https://eprint.iacr.org/2026/2337) |
| 2026 | **Polianskii** | Signature-free RBC delivering in 2 steps optimistically and 3 in the good case | [arXiv 2610.05445](https://arxiv.org/pdf/2610.05445) |

## ***How It Works***
---
*Every protocol here answers two questions: how does a node know enough others saw the same message (a quorum of echoes), and how does it know everyone else will come to know it too (a second round or a transferable proof). The variants trade messages, signatures and bytes against each other.*

#### **Eager Reliable Broadcast for Crashes**
When a node first receives message $m$, it delivers $m$ and re-sends it to every other node ([Kleppmann](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf)). If the sender crashes after reaching even one correct node, that node finishes the job. The cost: with no faults, each message is sent $O(n^2)$ times. [[Gossip and Membership|Gossip]] cuts that by forwarding to a few random peers, at the price of delivery that is only very likely.

This is *regular* reliable broadcast. For *uniform*, a node delivers only after it knows a majority holds $m$, so a delivering node that crashes cannot be the only one with it.

None of this survives a Byzantine sender: relaying whatever arrives first lets an equivocating sender split the group.

#### **Echo Broadcast: Consistency Without Totality**
**Authenticated echo (Srikanth-Toueg)** ([Cachin, Alg. 2](https://dcl.epfl.ch/site/_media/education/sdc_byzconsensus.pdf)):

1. Sender sends `SEND(m)` to all.
2. On the sender's `SEND(m)`, each node sends `ECHO(m)` to all, once.
3. On $\lceil (n+f+1)/2 \rceil$ matching `ECHO(m)`, deliver $m$.

Two steps, $O(n^2)$ messages. It is consistent: two echo quorums overlap in a correct node, which echoes only once. It is not total: a faulty sender can arrange that one correct node sees the quorum and another sees too few echoes to ever decide.

**Signed echo (Reiter)** has nodes sign their echo and send it back to the sender. The sender collects $\lceil (n+f+1)/2 \rceil$ signatures and sends `FINAL(m, Σ)` to all; anyone holding a valid `FINAL` delivers. That is $O(n)$ messages and three steps. The signature set is a **certificate**: transferable proof that a quorum endorsed $m$. Forwarding the certificate to everyone restores totality ([BFT broadcast notes](https://samlaf.github.io/blockchain/bft-broadcast.html)), which is exactly what Narwhal's pull step does.

#### **Bracha's Double-Echo Broadcast**
Bracha gets totality *without* signatures by adding a second all-to-all round ([Cachin, Alg. 7](https://dcl.epfl.ch/site/_media/education/sdc_byzconsensus.pdf); [Decentralized Thoughts](https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast)):

| Step | Trigger | Action |
|---|---|---|
| 1. Send | Sender broadcasts $m$ | `SEND(m)` to all |
| 2. Echo | First `SEND` from the sender | `ECHO(m)` to all (once only) |
| 3. Ready | $\lceil (n+f+1)/2 \rceil$ matching `ECHO(m)` | `READY(m)` to all (once only) |
| 3'. Amplify | $f + 1$ matching `READY(m)` | `READY(m)` to all, even without the echoes |
| 4. Deliver | $2f + 1$ matching `READY(m)` | Deliver $m$ |

With $n = 3f + 1$, both the echo threshold and the delivery threshold are $2f + 1 = n - f$, which is how Decentralized Thoughts writes them. Three message steps in the good case, $O(n^2)$ messages, authenticated point-to-point channels only.

```mermaid
sequenceDiagram
    participant S as Sender P1
    participant P2
    participant P3
    participant P4
    Note over S,P4: n = 4, f = 1. Echo and deliver thresholds are 3, amplify threshold is 2
    S->>P2: SEND(m)
    S->>P3: SEND(m)
    S->>P4: SEND(m)
    Note over S,P4: Step 2: every node ECHOes m to all
    P2-->>P3: ECHO(m)
    P4-->>P3: ECHO(m)
    S-->>P3: ECHO(m)
    Note over P3: 3 ECHOs, send READY
    Note over S,P4: Step 3: every node sends READY(m) to all
    P2-->>P3: READY(m)
    P4-->>P3: READY(m)
    Note over P3: 3 READYs (own plus 2), deliver m
```

#### **Why the Thresholds Work**
**Echo quorums intersect in a correct node.** Two sets of size $q = \lceil (n+f+1)/2 \rceil$ out of $n$ overlap in

$$|A \cap B| \;\ge\; 2q - n \;\ge\; f + 1$$

*In words:* any two echo quorums share at least $f+1$ nodes, so at least one shared node is correct. A correct node echoes only one value, so two different values can never both gather an echo quorum. *Example:* $n = 4, f = 1$ gives $q = 3$; two 3-node subsets of 4 nodes share at least 2 nodes, and at most one of those 2 is faulty.

**Amplification only follows correct nodes.** Among $f + 1$ READYs at least one comes from a correct node, and the first correct READY for any value must have come from an echo quorum (amplification needs a correct READY to already exist). So every correct READY is for the one value that could reach an echo quorum.

**Delivery forces everyone else over the line.** A node that delivers saw $2f + 1$ READYs, so at least

$$2f + 1 - f = f + 1$$

came from correct nodes. *In words:* those correct nodes sent READY to everyone, so every correct node eventually receives $f+1$ READYs, amplifies, and the $n - f \ge 2f+1$ correct READYs then reach everyone. *Example:* with $n = 4$, a delivering node holds 3 READYs, at least 2 from correct nodes, which is exactly the amplify threshold at every other node. That is totality.

**Why $n > 3f$.** A correct node can wait for at most $n - f$ messages (the other $f$ may never send). For two such waits to intersect in a correct node, $2(n-f) - n > f$, which is $n > 3f$.

#### **Worked Example: Four Nodes, a Lying Sender**
$n = 4$, $f = 1$, and the sender **P4 is Byzantine**. Thresholds: ECHO quorum 3, amplify 2, deliver 3.

1. **Equivocate.** P4 sends `SEND(v)` to P1 and P2 and `SEND(v')` to P3.
2. **Echo.** P1 and P2 echo $v$ to all; P3 echoes $v'$ to all. P4 sends `ECHO(v)` to P1 only and `ECHO(v')` to P3 only.
3. **Who reaches an echo quorum?**
   - P1 holds `ECHO(v)` from P1, P2, P4: 3. It sends `READY(v)`.
   - P2 holds `ECHO(v)` from P1, P2: 2. Not yet.
   - P3 holds `ECHO(v)` from P1, P2 and `ECHO(v')` from P3, P4: 2 and 2. Nothing.
   - $v'$ can never reach 3 echoes: only P3 and P4 echoed it, and correct P1 and P2 have already echoed once.
4. **Amplify.** P4 sends `READY(v)` to P2. P2 now holds `READY(v)` from P1 and P4: 2 = $f+1$, so it sends `READY(v)` without ever seeing 3 echoes.
5. **Pull in the dissenter.** P3 receives `READY(v)` from P1 and P2: 2, so it sends `READY(v)`, though it echoed $v'$.
6. **Deliver.** P1, P2 and P3 each hold `READY(v)` from P1, P2, P3: 3. All three deliver $v$.

If P4 had stopped after step 2 instead, P1's lone READY would never reach anyone's amplify threshold and **nobody** would deliver, which reliable broadcast allows for a faulty sender. What it never allows is P1 delivering $v$ while P3 delivers $v'$ or nothing.

#### **Cutting the Bytes: Erasure-Coded Broadcast**
Bracha sends the full message in every ECHO, so a 1 MB block among 100 nodes moves on the order of $n^2 |m|$ = 10 GB. The fix, from Cachin and Tessaro onward, is to broadcast **fragments**:

1. The sender erasure-codes $m$ into $n$ fragments, any $f+1$ of which rebuild $m$ ([[Erasure Coding]]), and commits to them with a Merkle root.
2. Node $i$ gets fragment $i$ plus a Merkle proof, and echoes only *its fragment and the root*.
3. Bracha's ECHO/READY logic runs on the root (a hash), so the voting costs $O(\kappa n^2)$ bits, where $\kappa$ is the hash size.
4. A node that delivers the root collects enough fragments to decode and checks the result against the root.

| Protocol | Total bits | Assumptions |
|---|---|---|
| Bracha | $O(n^2 \lvert m\rvert)$ | Authenticated channels |
| Best before 2021 | $O(n\lvert m\rvert + \kappa n^2 \log n)$ | Hashes |
| Das, Xiang, Ren (CCS 2021) | $O(n\lvert m\rvert + \kappa n^2)$ | Hashes only, no trusted setup ([ePrint 2021/777](https://eprint.iacr.org/2021/777)) |
| MiniCast (2024) | $1.5\lvert m\rvert n + O(\kappa n^2 \log n)$ | Hashes; improves the long-message constant from 2 to 1.5 ([ePrint 2024/571](https://eprint.iacr.org/2024/571)) |
| Albouy et al. (MBRB, OPODIS 2024) | $O(n\lvert m\rvert + n^2 \kappa)$, at most $4n^2$ messages | Threshold signatures, vector commitments; tolerates $d$ dropped messages with $n > 3t + 2d$ ([arXiv 2312.16253](https://arxiv.org/pdf/2312.16253)) |

The $n|m|$ term is unavoidable (everyone must receive the message), and $\Omega(n^2)$ messages are needed even for one bit (Dolev-Reischuk), which is why these are called near-optimal ([Albouy et al.](https://arxiv.org/pdf/2312.16253)).

#### **Cutting the Steps: Two-Round Fast Paths**
Bracha always takes three steps (SEND, ECHO, READY) when the sender is correct. Abraham, Ren and Xiang characterized the best possible for signature-free protocols in asynchrony ([arXiv 2109.12454](https://ar5iv.labs.arxiv.org/html/2109.12454)):

| Nodes | Good-case rounds, tight |
|---|---|
| $n \ge 4f$ | **2** |
| $3f+1 \le n < 4f$ | **3** (Bracha is optimal here) |

They also pinned down the bad case: a (2, 3) protocol (2 rounds good case, 3 otherwise) exists for $n \ge 5f - 1$ and is impossible for $n \le 5f - 2$ when $f \ge 3$; Bracha is (3, 4).

Below $4f$, the trick is to be **optimistic**: deliver in two steps when only a few nodes, $b$, are actually faulty, using a larger quorum, and fall back otherwise. Polianskii (October 2026) gives a protocol with latency (optimistic 2, good case 3, totality 3) for $3f+1 \le n < 4f$, and proves any deterministic two-step-optimistic protocol in part of that range needs a totality delay of at least 3 ([arXiv 2610.05445](https://arxiv.org/pdf/2610.05445)). A practitioner write-up explores the same larger-quorum idea, $\lfloor n/2 \rfloor + f + 1$, with TLA+ specs ([Can Bölük, Dec 2025](https://blog.can.ac/2025/12/25/optimizing-brachas-reliable-broadcast/)).

#### **Where Reliable Broadcast Sits Inside Bigger Protocols**
- **Asynchronous common subset.** HoneyBadgerBFT runs $n$ reliable broadcasts, one per node's batch, plus $n$ binary agreements on which batches to keep ([[Asynchronous Consensus]]).
- **DAG mempools.** DAG-Rider reliably broadcasts each DAG vertex; Narwhal instead collects $2f+1$ acknowledgments into a *certificate of availability* and adds a pull mechanism, because "a certificate-of-availability does not guarantee the totality property needed for reliable broadcast" ([Narwhal and Tusk §4.1](https://arxiv.org/pdf/2105.11827.pdf)). Tusk explicitly replaces DAG-Rider's classic reliable broadcast with Narwhal's version.
- **PBFT-style consensus.** PBFT's pre-prepare / prepare / commit has the same shape as SEND / ECHO / READY: prepare is an echo quorum that blocks equivocation, commit is a second quorum that makes the decision stick ([[Byzantine Fault Tolerance]]).
- **Federated voting.** Stellar's vote / accept / confirm is Bracha with "a quorum" replaced by "one of my quorums" and "$f+1$" by "a blocking set for me" ([[Heterogeneous Quorum Systems]]).
- **Proof-of-stake chains.** The same thresholds are counted in stake instead of nodes ([[Proof-of-Stake Consensus]], [[Weighted and Dynamic Quorums]]).

#### **The Variants Side by Side**

| Variant | Faults | Totality | Steps (good case) | Messages | Signatures |
|---|---|---|---|---|---|
| Eager relay | Crash | ✓ (regular) | 1 | $O(n^2)$ | No |
| Gossip | Crash | With high probability | Several hops | A fixed fan-out per node | No |
| Authenticated echo | $n > 3f$ Byzantine | ✗ | 2 | $O(n^2)$ | No |
| Signed echo | $n > 3f$ Byzantine | Only if certificate forwarded | 3 | $O(n)$ | Yes |
| Bracha double-echo | $n > 3f$ Byzantine | ✓ | 3 | $O(n^2)$ | No |
| Coded (Das et al., MiniCast) | $n > 3f$ Byzantine | ✓ | 3+ | $O(n^2)$, small | Hashes only |
| Sampled (Guerraoui et al.) | Byzantine, probabilistic | With chosen small failure probability | More | Logarithmic per node | – |

Gossip follows Kleppmann's description: each node forwards to a fixed number of random peers, so delivery is very likely but not certain ([notes](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf)).

## ***Where It Is Now***
---
*As of November 2026, reliable broadcast is everywhere in BFT systems but increasingly hidden: production DAGs infer certificates from the graph instead of collecting them, and block propagation relies on erasure-coded fan-out tuned to stake. Research has moved to bandwidth balance under stake, optimistic latency and messier networks.*

- **Implicit certificates in production.** Mysticeti argues that collecting a certificate per DAG vertex "requires multiple round-trips to broadcast each block", and instead reads the same "2f+1 support, no conflicting block" guarantee from DAG patterns. It commits in 3 message delays versus Bullshark's 6. Sui mainnet validators voted to switch from Bullshark to Mysticeti on July 25, 2024; in the paper's 137-validator benchmark P50 latency fell from 2,890 ms to 650 ms at 5,000 TPS ([Mysticeti, NDSS 2025](https://arxiv.org/pdf/2310.14821)).
- **Erasure-coded block propagation.** Monad's RaptorCast Raptor-codes each block, sends chunks through a two-level tree with first-hop chunks assigned in proportion to stake, and uses a redundancy factor of 2.5 by default (a 2 MB block becomes 1,640 source chunks and 4,100 encoded ones). Delivery is "guaranteed if a 2/3 supermajority of the stake weight is non-faulty", with no retransmission: loss is covered by sending extra chunks ([Monad docs](https://docs.monad.xyz/monad-arch/consensus/raptorcast)). That is a latency-first design rather than a textbook reliable broadcast with totality.
- **Stake breaks bandwidth balance.** Handing out fragments in proportion to stake overloads the heaviest validators. With Monad's stake distribution at $n = 200$, Cachin-Tessaro with proportional fragments puts a maximum relay upload of about 72.2× the message size on one validator; Shoup's Balanced CT cuts that to about 8.7× and Balanced MiniCast to about 2.2× (October 2026, preprint) ([ePrint 2026/2337](https://eprint.iacr.org/2026/2337)).
- **Latency.** Signature-free optimistic two-step delivery below $n = 4f$ now has a protocol matching Bracha's 3-step good case and a matching totality lower bound (October 2026, preprint) ([arXiv 2610.05445](https://arxiv.org/pdf/2610.05445)).
- **Messier networks.** Variants tolerate an adversary that also drops messages ([Albouy et al., OPODIS 2024](https://arxiv.org/pdf/2312.16253)) and networks where not every pair is connected. On partially connected networks, combining Bracha with Dolev's path-based relay plus 12 optimizations cut latency by up to about 25% and bandwidth by up to about 50% in simulation with $N = 31$, $f = 4$ ([Bonomi et al.](https://arxiv.org/pdf/2104.03673)).

## ***Trade-offs & Open Problems***
---
*The core choice is between all-to-all voting (no signatures, quadratic messages) and certificates (fewer messages, signature cost and a separate totality step); on top of that sit bytes versus decode work and latency versus resilience.*

| Choice | Gain | Cost |
|---|---|---|
| Bracha (no signatures) | Simple, deterministic, no PKI | $O(n^2)$ messages, full message in every echo |
| Signed certificates | $O(n)$ messages, transferable proof | Signing and verification CPU; totality needs forwarding or pull |
| Erasure coding | Near-optimal bytes | Encode/decode CPU, Merkle proofs, more message types |
| Larger optimistic quorums | 2-step delivery when few nodes are faulty | Slower fallback or totality; more parameters to get wrong |
| Implicit (DAG-pattern) certificates | Fewer message delays | Guarantees live in the DAG interpretation logic, harder to reason about in isolation |
| Probabilistic sampling | Logarithmic per-node cost | Small but nonzero failure probability per property |

Open problems:

- **Stake-weighted optimality.** Node-count bounds do not map cleanly to stake. How to keep both bytes and per-validator upload near optimal for skewed stake is an active question ([Shoup 2026](https://eprint.iacr.org/2026/2337)).
- **Maximal optimism at $n = 3f+1$.** Whether a quadratic-message protocol gets latency (2, 3, 3) with the largest possible optimistic budget across the whole $3f+1 \le n < 4f$ range is left open ([Polianskii](https://arxiv.org/pdf/2610.05445)).
- **Totality vs latency in practice.** Production designs such as RaptorCast skip retransmission for speed; how much totality risk that carries under real packet loss and targeted attacks depends on redundancy tuning that is not standardized.
- **Verification.** The thresholds are short but easy to get subtly wrong; a model checker found an agreement bug in one extension in the Bölük write-up. [[Formal Methods in Practice|Formal verification]] of broadcast layers remains uneven.

## ***Resources***
---
*Bracha's paper and Cachin's notes for the protocol, Decentralized Thoughts for the proofs in plain language, and the coded-broadcast papers for the modern cost picture.*

**Papers**
- [Asynchronous Byzantine Agreement Protocols (Bracha, Information and Computation 75(2), 1987)](https://doi.org/10.1016/0890-5401(87)90054-x).
- [Good-case and Bad-case Latency of Unauthenticated Byzantine Broadcast (Abraham, Ren, Xiang)](https://ar5iv.labs.arxiv.org/html/2109.12454) and [Good-case Latency of Byzantine Broadcast: A Complete Categorization (Abraham, Nayak, Ren, Xiang)](https://arxiv.org/abs/2102.07240v3).
- [Asynchronous Data Dissemination and its Applications (Das, Xiang, Ren, CCS 2021)](https://eprint.iacr.org/2021/777).
- [MiniCast (Locher, Shoup, 2024)](https://eprint.iacr.org/2024/571).
- [Near-Optimal Communication BRB under a Message Adversary (Albouy et al., OPODIS 2024)](https://arxiv.org/pdf/2312.16253).
- [Scalable Byzantine Reliable Broadcast (Guerraoui et al., DISC 2019)](https://arxiv.org/abs/1908.01738v3).
- [Practical Byzantine Reliable Broadcast on Partially Connected Networks (Bonomi et al.)](https://arxiv.org/pdf/2104.03673).
- [Narwhal and Tusk (Danezis et al.)](https://arxiv.org/pdf/2105.11827.pdf) and [Mysticeti (NDSS 2025)](https://arxiv.org/pdf/2310.14821).
- [Bandwidth-Balanced Reliable Broadcast in Stake-Weighted Networks (Shoup, Oct 2026)](https://eprint.iacr.org/2026/2337).
- [Optimistic Reliable Broadcast in Three Steps (Polianskii, Oct 2026)](https://arxiv.org/pdf/2610.05445).
- [Byzantine Broadcast in Õ(n²) Communication (Efron, Komatovic, Ren, Oct 2026)](https://eprint.iacr.org/2026/2504): the synchronous cousin.

**Courses and notes**
- [Cachin: Byzantine Broadcasts and Randomized Consensus (EPFL, 2009)](https://dcl.epfl.ch/site/_media/education/sdc_byzconsensus.pdf): definitions and all three Byzantine algorithms.
- [Kleppmann: Concurrent and Distributed Systems notes (Cambridge, 2021/22)](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf): the crash-fault broadcast hierarchy.
- [Zhang and Chen, MSR-TR-2008-162](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/msr-tr-2008-162.pdf): uniform reliable broadcast, citing Hadzilacos and Toueg's 1994 definitions.

**Practitioners**
- [Decentralized Thoughts: Living with Asynchrony, Bracha's Reliable Broadcast (Abraham, Nayak, 2020)](https://decentralizedthoughts.github.io/2020-09-19-living-with-asynchrony-brachas-reliable-broadcast).
- [BFT broadcast notes: consistent vs reliable](https://samlaf.github.io/blockchain/bft-broadcast.html).
- [Monad: RaptorCast](https://docs.monad.xyz/monad-arch/consensus/raptorcast).
- [Can Bölük: Optimizing Bracha's Reliable Broadcast (Dec 2025)](https://blog.can.ac/2025/12/25/optimizing-brachas-reliable-broadcast/): fast path explored with TLA+; safety argued by sketch.

## ***Related Notes***
---
*Reliable broadcast is the bottom layer of the Byzantine stack; these notes cover what is built on it, the fault models it assumes, and the coding and dissemination tricks that make it cheap.*

- [[Failure Models]] — crash vs Byzantine, asynchrony, and why "late" and "never" look the same.
- [[Byzantine Fault Tolerance]] — PBFT, HotStuff and DAG BFT; prepare/commit mirror echo/ready.
- [[Asynchronous Consensus]] — Bracha's agreement, HoneyBadgerBFT's ACS and DAG-Rider, all built on reliable broadcast.
- [[Heterogeneous Quorum Systems]] — federated voting as Bracha over per-node quorums.
- [[Proof-of-Stake Consensus]] — stake-weighted thresholds and DAG mempools in production chains.
- [[Weighted and Dynamic Quorums]] — counting votes by weight, the problem behind stake-balanced broadcast.
- [[Gossip and Membership]] — probabilistic dissemination, the crash-fault cousin.
- [[Gossipsub and Its Successors]] — best-effort broadcast for open blockchain networks, with peer scoring instead of quorums.
- [[Erasure Coding]] — the coding behind near-optimal broadcast bytes.
- [[Leaderless Consensus]] — DAG protocols that order what reliable broadcast delivers.
- [[Flexible Quorums]] — quorum intersection, the counting argument behind every threshold here.
- [[CRDTs]] — op-based CRDTs need reliable causal broadcast underneath.
- [[Collective Communication]] — the GPU meaning of "broadcast", with no faulty participants.
- [[Formal Methods in Practice]] — model checking threshold protocols.
- [[One-Round BFT Finality]] — the consensus counterpart of good-case latency: two message delays need $n \ge 5f - 1$ with signatures.
- [[Erasure-Coded Consensus]] — the crash-fault counterpart (CRaft, Crossword, eAID), plus DispersedLedger and eAVID's pruned dispersal.
- [[Data Availability Sampling]] — checking that coded data was published by sampling a few pieces, without agreement on delivery.
- [[Rational Fault Tolerance]] — why broadcast loses agreement when selfish nodes skip relays, and how to price that.
