---
tags:
  - distributed-systems
  - byzantine
  - accountability
  - forensics
  - accountable-safety
  - accountable-liveness
  - slashing
status: complete
sources:
  - https://arxiv.org/abs/2010.06785
  - https://ar5iv.labs.arxiv.org/html/2010.06785
  - https://arxiv.org/pdf/2305.09123
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.3
  - https://eprint.iacr.org/2019/587
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2020.45
  - https://gramoli.github.io/pubs/ABC-IPDPS2022.pdf
  - https://infoscience.epfl.ch/record/296216?ln=en
  - https://eprint.iacr.org/2022/121.pdf
  - https://arxiv.org/pdf/2105.06075
  - https://arxiv.org/abs/2308.16902
  - https://eprint.iacr.org/2025/693
  - https://arxiv.org/pdf/2504.12218
  - https://arxiv.org/abs/2609.18778
  - https://arxiv.org/pdf/2609.30509
  - https://courses.mpi-sws.org/ds-ws16/papers/PeerReview-SOSP-2007.pdf
  - https://ar5iv.labs.arxiv.org/html/2105.13116
  - https://www.usenix.org/conference/nsdi22/presentation/shamis
  - https://docs.cosmos.network/cometbft/next/spec/consensus/Evidence.md
  - https://docs.cosmos.network/cometbft/next/spec/light-client/Accountability
  - https://arxiv.org/pdf/2611.15847
  - https://community.starknet.io/t/accountability-and-incentives-for-consensus/115031
  - https://arxiv.org/pdf/2408.01896
  - https://anza.xyz/blog/simd-0204-the-first-step-to-slashing-on-solana
  - https://www.helius.dev/blog/bringing-slashing-to-solana
  - https://crypto.news/ethereum-slashes-39-validators-ssv-network-error-2025/
  - https://eth2book.info/latest/part2/consensus/casper_ffg
  - https://arxiv.org/pdf/2305.02498
  - https://arxiv.org/pdf/2204.08670
  - https://consensus.ethereum.foundation/themes/fast-finality
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Vocabulary|The Vocabulary]]
    - [[#Why Quorum Overlap Produces Culprits|Why Quorum Overlap Produces Culprits]]
    - [[#Commission Faults Leave Evidence, Omission Faults Do Not|Commission Faults Leave Evidence, Omission Faults Do Not]]
    - [[#Why Synchronous 2t+1 Protocols Cannot Do Forensics|Why Synchronous 2t+1 Protocols Cannot Do Forensics]]
    - [[#Not to Be Confused With|Not to Be Confused With]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The General Recipe|The General Recipe]]
    - [[#Worked Example: Four Replicas, Two Liars, One View|Worked Example: Four Replicas, Two Liars, One View]]
    - [[#The Hard Case: Conflicts Across Views|The Hard Case: Conflicts Across Views]]
    - [[#Small Design Choices, Big Forensic Differences|Small Design Choices, Big Forensic Differences]]
    - [[#Tendermint and the Amnesia Gap|Tendermint and the Amnesia Gap]]
    - [[#Making Any Protocol Accountable: Polygraph and ABC|Making Any Protocol Accountable: Polygraph and ABC]]
    - [[#Forensics for Crash-Fault Protocols: CFT-Forensics|Forensics for Crash-Fault Protocols: CFT-Forensics]]
    - [[#Individual Accountability: PeerReview and IA-CCF|Individual Accountability: PeerReview and IA-CCF]]
    - [[#From Evidence to Punishment|From Evidence to Punishment]]
    - [[#Accountable Liveness|Accountable Liveness]]
    - [[#The Availability-Accountability Dilemma|The Availability-Accountability Dilemma]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Every BFT protocol has a fault budget, usually fewer than a third of nodes. Accountability is what the protocol still guarantees after that budget is blown: if safety breaks, the honest side can produce cryptographic proof naming a large set of the nodes that caused it.*

- **The promise.** Classic [[Byzantine Fault Tolerance|BFT]] says "safe if $f < n/3$". An *accountably safe* protocol adds "and if two honest nodes ever decide differently, at least $n/3$ culprits can be proven guilty, and no honest node is ever blamed" ([Neu, Tas, Tse](https://arxiv.org/pdf/2105.06075); [eth2book on Casper FFG](https://eth2book.info/latest/part2/consensus/casper_ffg)).
- **Where the proof comes from.** Two quorums of $2t+1$ out of $3t+1$ overlap in at least $t+1$ replicas. If both quorums certified conflicting values in the same view, those $t+1$ replicas signed both, and the two certificates are the evidence ([Sheng et al., CCS 2021](https://ar5iv.labs.arxiv.org/html/2010.06785)).
- **Details decide everything.** *BFT protocol forensics* measures support as a triple $(m, k, d)$. PBFT with signatures and HotStuff-view reach the best possible $(2t, 1, t+1)$; PBFT with MACs has none; a HotStuff variant that drops one field can name only one culprit. No synchronous protocol with $n = 2t+1$ can name more than one ([Sheng et al.](https://arxiv.org/abs/2010.06785)).
- **Generic and crash-fault versions exist.** ABC wraps any Byzantine consensus protocol to make it accountable at $O(n^2)$ extra common-case cost, with an optimal $O(n^3)$ worst case ([Civit et al., IPDPS 2022](https://gramoli.github.io/pubs/ABC-IPDPS2022.pdf)). CFT-Forensics adds hash chains and signed certificates to [[Raft]] so that one Byzantine replica that breaks a crash-fault protocol can still be caught, at about 12% peak throughput cost in a 4-node test ([Tang et al.](https://arxiv.org/pdf/2305.09123)).
- **Liveness is the new frontier.** Proving who *stalled* a protocol is much harder, because a withheld message looks like a slow network. It is possible only if the network is synchronous more than half the time and $f < n/2$ ([Lewis-Pye, Neu, Roughgarden, Zanolini, CCS 2025](https://eprint.iacr.org/2025/693)).
- **Where it is now (Nov 2026).** Ethereum slashes on accountable-safety evidence (39 validators in one September 2025 operator error; fewer than 500 of 1.2 million slashed by then), CometBFT punishes double votes but not *amnesia*, Solana's slashing is still at the "record violations" stage, and two September 2026 preprints push on liveness accountability and argue that a coordinated majority can still dodge slashing by censoring the evidence.

## ***The Problem***
---
*BFT bounds are assumptions, not laws. When more nodes misbehave than the bound allows, a protocol without accountability fails silently and anonymously; one with accountability fails loudly, with names attached.*

Consensus protocols are proven safe under a fault bound: [[Paxos]] and [[Raft]] assume only crashes, PBFT and HotStuff assume fewer than a third of replicas are Byzantine. Nothing stops reality from exceeding the bound. Keys get stolen, an operator runs two copies of a validator by mistake, or a cartel controlling 40% of stake decides that a double spend is worth it.

When that happens, two honest clients can see conflicting decisions: client A is told block $x$ is final at height 100, client B is told block $y$ is. Without accountability, three bad things follow:

1. **Nobody knows who did it.** Every replica can claim it was honest and the others lied.
2. **Nobody can be punished.** [[Proof-of-Stake Consensus|Proof of stake]] security rests on "misbehave and you lose your deposit". If misbehavior cannot be attributed, the deposit is decoration.
3. **Nobody can repair the system.** You cannot exclude the bad replicas and continue if you cannot say which ones they are.

Permissioned systems care just as much. A consortium ledger run by five banks wants a court to be able to see *which bank's replica* signed a false history ([IA-CCF, NSDI 2022](https://ar5iv.labs.arxiv.org/html/2105.13116)). Accountability turns "the protocol broke" into "these named parties broke it, here is the signed proof".

## ***Foundations***
---
*Four ideas carry the field: what counts as proof, why quorum intersection produces it, why only some faults leave a trace, and why synchronous protocols cannot leave one.*

### The Vocabulary

| Term | Meaning |
|---|---|
| **Accountability** | After a violation, the protocol (or an outside auditor) can output a set of nodes with proof that each deviated from the protocol, and never outputs an honest node ([Neu, Tas, Tse, Def. 5](https://arxiv.org/pdf/2105.06075)). |
| **Accountable safety resilience** | The minimum number of nodes such an adjudicator names after any safety violation. Casper FFG and PBFT-style protocols reach about $n/3$. |
| **Forensic support $(m, k, d)$** | Forensics works whenever $t < f \le m$ Byzantine replicas cause a conflict; it needs transcripts from $k$ honest replicas; it proves $d$ replicas culpable ([Sheng et al.](https://ar5iv.labs.arxiv.org/html/2010.06785)). |
| **Irrefutable proof** | Signed messages that any third party can verify without trusting anyone or assuming how many replicas were honest. |
| **Transcript** | The log of protocol messages a replica received. Forensics reads transcripts, so storing them is part of the cost. |
| **Commission fault** | Sending a message the protocol forbids (two conflicting votes). Leaves signed evidence. |
| **Omission fault** | Not sending a message the protocol requires (withholding a vote). Leaves no signature at all. |

### Why Quorum Overlap Produces Culprits

The same intersection that makes BFT protocols safe makes them accountable. With $n$ replicas and quorums of size $q$:

$$
|Q_1 \cap Q_2| \;\ge\; |Q_1| + |Q_2| - n \;=\; 2q - n
$$

**Plain English:** two groups that each contain more than half the room must share members, and the bigger the groups, the more they share. In BFT with $n = 3t+1$ and $q = 2t+1$:

$$
2(2t+1) - (3t+1) = t + 1
$$

**Worked example.** Take $n = 4$ replicas, A, B, C, D, so $t = 1$ and quorums have 3 members. If A sees a commit certificate for $x$ signed by $\{A, C, D\}$ and B sees one for $y$ signed by $\{B, C, D\}$ in the same view, the overlap is $\{C, D\}$: exactly $t + 1 = 2$ replicas. Each of them signed for both $x$ and $y$ in one view, which no honest replica ever does. In a setting with 100 validators of equal weight ($t = 33$, quorum 67), any two conflicting quorums share at least 34.

This is the source of the "one third" in accountable safety. More generally, with quorum $q = n - f$ the overlap is $n - 2f$, which Neu, Tas and Tse give as the accountable safety resilience of their BFT-based gadget ([Theorem 2](https://arxiv.org/pdf/2105.06075)).

### Commission Faults Leave Evidence, Omission Faults Do Not

Only commission faults can be *proven*. A signature on two conflicting votes is self-contained evidence. A missing vote is not: the replica can say "I sent it, your network dropped it", and in a network with unknown delays nobody can refute that ([[Failure Models]]). PeerReview, the first general accountability system, states this limit directly: omissions produce *suspicion* that a node can clear by answering a challenge, never *exposure*, and omissions "can't be distinguished from long delays without a smoking gun" ([PeerReview, SOSP 2007](https://courses.mpi-sws.org/ds-ws16/papers/PeerReview-SOSP-2007.pdf)).

Civit et al. make this the design principle for generic transformations: irrevocable detection must rest on a detected commission fault, and any consensus safety violation requires at least $t_0 + 1$ processes to commit one, where $t_0 = \lceil n/3 \rceil - 1$ ([Crime and Punishment](https://eprint.iacr.org/2022/121.pdf)). Their transformation masks *evasion* (omission-style) faults so that only equivocation can cause a safety violation, and equivocation is provable.

### Why Synchronous 2t+1 Protocols Cannot Do Forensics

Synchronous BFT protocols tolerate up to half Byzantine replicas ($n = 2t + 1$) instead of a third, which sounds strictly better. Sheng et al. show the price: for any secure BFT protocol in this setting, **at most one** culprit can be identified after a safety violation, even with transcripts from $t$ honest replicas ([Sheng et al.](https://arxiv.org/abs/2010.06785)).

The intuition: asynchronous and partially synchronous protocols decide on *positive* evidence, a quorum of signatures, and two conflicting positive certificates must overlap. Synchronous protocols also decide on *silence*: "I waited $\Delta$ and heard no conflicting message, so I commit." Quorums of $t + 1$ out of $2t + 1$ overlap in as little as one replica, and a Byzantine replica that claims "I never received that message in time" commits only an omission. The adversary can build two executions with identical transcripts in which different replicas are guilty, so any adjudicator that blames more than one replica is wrong in one of them. This is a real trade-off for protocol designers: you can have the higher fault threshold or the forensics, not both.

### Not to Be Confused With

- **Failure detection.** A failure detector *suspects* a node is down, may be wrong, and needs no proof. Accountability *proves* a node misbehaved and must never be wrong about an honest node.
- **Fault tolerance.** Tolerance keeps the system correct while faults stay under the bound. Accountability says what happens when they do not. A protocol can be fully BFT and have zero forensic support (PBFT with MACs, below).
- **[[Reliable Broadcast]] and equivocation prevention.** Broadcast and trusted hardware stop equivocation from *succeeding*; accountability catches it *after* it succeeds.

## ***How We Got Here***
---
*Accountability started as a general systems idea in 2007, became an economic necessity with proof of stake in 2017, and turned into a precise research area around 2020 when blockchain teams needed to know exactly which protocols could support slashing.*

```mermaid
timeline
    title From tamper-evident logs to accountable liveness
    2007 : PeerReview (SOSP), tamper-evident logs and witness replay
    2017 : Casper FFG names accountable safety and slashing
    2019 : Polygraph, first accountable Byzantine consensus algorithm
    2021 : BFT Protocol Forensics (CCS) classifies PBFT, HotStuff, Algorand
         : Accountability gadgets and the availability-accountability dilemma
    2022 : ABC (IPDPS), generic and optimal transformation
         : IA-CCF (NSDI), individual accountability for permissioned ledgers
    2023 : Accountable safety implies finality
    2024 : CFT-Forensics (AFT) for Raft, Solana SIMD-0204 proposed
    2025 : Accountable Liveness (CCS)
    2026 : Vigil and Too Late to Slash preprints
```

- **2007, PeerReview.** Haeberlen, Kouznetsov and Druschel gave every node a hash-chained log and a set of *witnesses* that replay it against a reference implementation. Every detectably faulty behavior is eventually detected, and no correct node is ever exposed ([SOSP 2007](https://courses.mpi-sws.org/ds-ws16/papers/PeerReview-SOSP-2007.pdf)). It was general but costly: two witnesses cut NFS throughput to about a third.
- **2017, Casper FFG.** Buterin and Griffith made accountability an economic property: "if conflicting checkpoints are ever finalised, validators representing at least one-third of the staked Ether will be slashed" ([eth2book](https://eth2book.info/latest/part2/consensus/casper_ffg)). See [[Proof-of-Stake Consensus#Accountable Safety|Proof-of-Stake Consensus]].
- **2019 to 2020, Polygraph.** Civit, Gilbert and Gramoli built the first accountable Byzantine consensus algorithm: consensus when fewer than a third are malicious, otherwise eventual identification of at least $n/3$ culprits, at $O(\kappa n^4)$ communication ([ePrint 2019/587](https://eprint.iacr.org/2019/587); [DISC 2020 brief announcement](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2020.45)).
- **2021, BFT Protocol Forensics.** Sheng, Wang, Nayak, Kannan and Viswanath asked the question protocol by protocol and found that "minor variants of the same protocol differ widely" ([CCS 2021](https://arxiv.org/abs/2010.06785)). Neu, Tas and Tse showed that dynamically available protocols cannot be accountably safe and proposed accountability gadgets ([arXiv 2105.06075](https://arxiv.org/pdf/2105.06075)).
- **2022, generic and permissioned.** ABC made any Byzantine consensus accountable with optimal accountability complexity ([IPDPS 2022, pp. 560 to 570](https://infoscience.epfl.ch/record/296216?ln=en)); IA-CCF brought receipts and courts-as-enforcers to Microsoft's CCF ledger ([NSDI 2022](https://www.usenix.org/conference/nsdi22/presentation/shamis)).
- **2023, unification.** Neu, Tas and Tse proved that accountable safety *implies* finality, tying together two properties studied separately ([arXiv 2308.16902](https://arxiv.org/abs/2308.16902)).
- **2024 to 2026, beyond BFT safety.** Forensics reached crash-fault protocols ([CFT-Forensics, AFT 2024](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.3)) and liveness ([Accountable Liveness, CCS 2025](https://eprint.iacr.org/2025/693); [Vigil, Sep 2026](https://arxiv.org/abs/2609.18778)), while game theorists questioned whether slashing deters at all ([Too Late to Slash, 2026](https://arxiv.org/pdf/2609.30509)).

## ***How It Works***
---
*All forensic protocols follow one recipe: sign everything that matters, keep transcripts, and when two conflicting certificates surface, intersect their signer sets. The art is making sure the protocol's messages carry enough information for the intersection to be provable across view changes.*

### The General Recipe

1. **Authenticate with signatures, not MACs.** A MAC proves to the receiver who sent a message but proves nothing to a third party. Forensics needs transferable proof.
2. **Keep transcripts.** Honest replicas store the protocol messages they received, at least for as long as evidence can still be acted on.
3. **Detect a conflict.** A client, light client or auditor sees two conflicting finalized outputs, each backed by a quorum certificate.
4. **Gather the missing links.** If the conflict spans views, ask honest replicas for the messages that connect the two certificates.
5. **Intersect and publish.** Output the replicas that signed contradictory statements, with the signed messages as proof.
6. **Act.** Slash, jail, exclude, or hand the proof to a court. The protocol only produces evidence; punishment is a separate layer ([CometBFT evidence spec](https://docs.cosmos.network/cometbft/next/spec/consensus/Evidence.md)).

### Worked Example: Four Replicas, Two Liars, One View

PBFT with signatures (PBFT-PK), $n = 4$, $t = 1$, quorum 3. Replicas C and D are Byzantine, so $f = 2 > t$: the safety assumption is broken. D is the leader of view 7.

```mermaid
sequenceDiagram
    participant A as A (honest)
    participant B as B (honest)
    participant C as C (Byzantine)
    participant D as D (Byzantine leader)
    D->>A: PRE-PREPARE(view 7, x), signed
    D->>B: PRE-PREPARE(view 7, y), signed
    C->>A: PREPARE and COMMIT for x, signed
    C->>B: PREPARE and COMMIT for y, signed
    D->>A: PREPARE and COMMIT for x, signed
    D->>B: PREPARE and COMMIT for y, signed
    Note over A: Commit certificate for x: A, C, D
    Note over B: Commit certificate for y: B, C, D
    Note over A,B: Client sees both replies and asks for proof
    Note over A,B: Intersection C, D signed both x and y in view 7
```

1. A decides $x$ with commit certificate $\{A, C, D\}$; B decides $y$ with $\{B, C, D\}$.
2. A client receives conflicting replies and requests the certificates.
3. The intersection $\{C, D\}$ has $t + 1 = 2$ members. Their four signatures (commit $x$ in view 7, commit $y$ in view 7) are the proof.
4. Anyone with the public keys can verify it. A and B are not blamed, because neither signed two conflicting values.

The client needed one honest transcript and named $t + 1$ culprits: the best possible support, $(2t, 1, t+1)$ ([Sheng et al.](https://ar5iv.labs.arxiv.org/html/2010.06785)).

### The Hard Case: Conflicts Across Views

Real attacks rarely happen in one view. Suppose $x$ commits in view $e$ and $y$ in a later view $e'$. Nobody signed two votes in the same view, so simple intersection fails. Forensics instead follows the **locks**: at the end of view $e$, the $2t + 1$ replicas in $x$'s commit quorum are locked on $(x, e)$ and should never support a conflicting value without seeing a higher certificate.

- **PBFT-PK.** The forensic client finds the first view $e^\ast > e$ where a lock on a different value formed. Its leader justified the move with a *status certificate* of $2t + 1$ reported locks. The replicas in both that certificate and $x$'s commit quorum held a lock on $x$ but reported a lower one: they are culpable, and there are at least $t + 1$ of them.
- **HotStuff-view.** There is no status certificate, but each Prepare message carries the *view number* of the highest certificate it extends. If the first conflicting prepare certificate after $e$ points to a view $\le e$, everyone who signed it voted for $y$ without justification. Intersect with $x$'s commit quorum: $t + 1$ culprits, from one transcript.

### Small Design Choices, Big Forensic Differences

The same protocol family can land anywhere from "best possible" to "nothing", depending on one field in a message ([Sheng et al.](https://ar5iv.labs.arxiv.org/html/2010.06785)):

| Protocol variant | What changes | Forensic support $(m, k, d)$ | Plain reading |
|---|---|---|---|
| PBFT-PK | All messages signed | $(2t, 1, t+1)$ | Best possible: one honest transcript names $t+1$ culprits |
| PBFT-MAC | Prepare and Commit use MACs | None | Byzantine replicas can forge honest replicas' votes, so two worlds with different culprits look identical |
| HotStuff-view | Prepare carries the view of its highest certificate | $(2t, 1, t+1)$ | Best possible |
| HotStuff-hash | Prepare carries only a *hash* of that certificate | $(2t, t+1, t+1)$ | Same culprits, but the preimage and the certificate may sit with different replicas, so up to $t+1$ transcripts are needed |
| HotStuff-null | Prepare carries nothing extra | $(t+1, 2t, 1)$ | A Byzantine replica can withhold the linking message, so only one culprit can be proven |
| LibraBFT (Diem) | Chained HotStuff; validators keep the full chain | $(n-2, 1, t+1)$ | Works even with up to $n - 2$ Byzantine replicas |
| Algorand | Committee sampling | None above $1/3$ Byzantine | No culprits provable once the bound is exceeded |

Two general facts from the same paper: $d$ is always either $0$ or $t + 1$ for $n = 3t+1$ protocols (HotStuff-null is the exception with $d = 1$), and nothing is gained by supporting $m > 2t$, since any support achievable at some $m$ also holds at $m = 2t$. The authors built a forensic module for a Diem client and tested it with the Twins Byzantine-testing framework (see [[Deterministic Simulation Testing]]). The communication added is just the proof the client fetches: $O(|v| + |\sigma|)$ for HotStuff-view versus $O(n(|v| + |\sigma|))$ for PBFT-PK.

**Lesson for designers:** an optimization that shaves bytes off a message (hash instead of view number, MAC instead of signature) can silently destroy accountability.

### Tendermint and the Amnesia Gap

CometBFT (Tendermint) is the clearest production example of partial forensic support. Its specification lists the ways a fork can happen ([CometBFT fork accountability](https://docs.cosmos.network/cometbft/next/spec/light-client/Accountability)):

| Fault | What it is | Provable from signatures alone? |
|---|---|---|
| Equivocation | Two conflicting votes in the same round | Yes |
| Amnesia | Voting for a new value after locking another, without the polka (2/3 prevotes) that would unlock it | No: needs the message history and the locking rules |
| Back to the past | Signing precommits for an earlier round's value later | Hard to separate from delay; reduces to the two above |
| Phantom validators | Voting at heights where the signer is not in the set | Yes, with validator-set context |
| Lunatic | Signing an application state that did not result from valid transitions | Needs application state |

Amnesia is the cross-view case above without the extra field. A 2026 Tendermint survey states it bluntly: "the signed votes alone do not prove this deviation", and "Tendermint does not punish amnesia" ([Taheri-Boshrooyeh, Hassanzadeh-Nazarabadi](https://arxiv.org/pdf/2611.15847)). The fix mirrors HotStuff-view: Informal Systems proposed, for Starknet's Tendermint-based consensus, a modified version that "adds one round field to votes" so that amnesia becomes provable, which together with double-vote evidence would cover every behavior that can cause disagreement ([Widder, Starknet forum, Nov 2024](https://community.starknet.io/t/accountability-and-incentives-for-consensus/115031)).

### Making Any Protocol Accountable: Polygraph and ABC

Rather than auditing each protocol, Civit et al. built transformations that bolt accountability onto any Byzantine consensus protocol.

**ABC** runs the base protocol unchanged, then feeds its decision into an *accountable confirmer* ([Civit, Gilbert, Gramoli, Guerraoui, Komatovic, IPDPS 2022](https://gramoli.github.io/pubs/ABC-IPDPS2022.pdf)):

1. Each process broadcasts a signed `submit` with a partial threshold signature on its decision.
2. On $n - t_0$ matching submits, it confirms and broadcasts a compact *light certificate*.
3. If it ever sees two conflicting light certificates, it broadcasts its *full certificate*: the $n - t_0$ individually signed messages.
4. Two conflicting full certificates prove guilt for every sender that appears in both.

With $t_0 = \lceil n/3 \rceil - 1$, the guarantee is: consensus as usual while at most $t_0$ processes are faulty; if two correct processes ever disagree, every correct process eventually detects at least $t_0 + 1$ faulty ones, with proof.

| Cost | Value |
|---|---|
| Common case (no attack) | Two extra all-to-all rounds, $O(n^2)$ bits; total stays $\max(X_{bc}, O(n^2))$ for a base protocol costing $X_{bc}$ |
| Worst case (accountability complexity) | $O(n^3)$, matching a proven $\Omega(n^3)$ lower bound for any accountable Byzantine consensus |
| Polygraph (2019, for comparison) | $O(\kappa n^4)$ communication; over 10,000 TPS on 80 geo-distributed machines ([ePrint 2019/587](https://eprint.iacr.org/2019/587)) |

The light certificate is the trick: in the common case you pay for one threshold signature; only when a conflict appears do you pay for the full, individually attributable certificate. The same authors generalized the idea to other agreement tasks, such as reliable and consistent broadcast ([Crime and Punishment](https://eprint.iacr.org/2022/121.pdf)).

**Accountability as a recovery tool.** Once culprits are provable, a protocol can exclude them and keep going. ZLB combines accountable agreement with exclusion of proven culprits, lowering the voting threshold as they are removed, and claims to tolerate an adversary controlling more than half the system as long as fewer than a third are fully Byzantine ([Ranchal-Pedrosa, Gramoli, 2023](https://arxiv.org/pdf/2305.02498)). Its fault model, which separates *deceitful* from *benign* faults, comes from Basilic ([arXiv 2204.08670](https://arxiv.org/pdf/2204.08670)); see [[Hybrid Fault Models]].

### Forensics for Crash-Fault Protocols: CFT-Forensics

[[Raft]] and [[Paxos]] assume nodes only crash. A single Byzantine node, for example a compromised replica in a payments system, can break their safety, and they keep no evidence. CFT-Forensics adds just enough to catch it ([Tang, Sheng, Ni, Roy, Wang, Fanti, Viswanath, AFT 2024](https://arxiv.org/pdf/2305.09123)):

| Addition | Purpose |
|---|---|
| Hash pointers on log entries | Each entry commits to the whole log before it, as in a blockchain |
| Proposer stamps | The leader signs the hash pointer of every entry it proposes |
| Leader certificates | A quorum of signed votes justifying a leader's term; election gains one extra round |
| Commitment certificates | A quorum of signed AppendEntries responses, sent with the commit notification |

An auditor that queries replicas after a safety violation outputs **at least one** culprit with irrefutable proof, tolerating up to $b \le n - 2$ Byzantine nodes. One is the right target: in a crash-fault protocol a single Byzantine node is enough to break safety, so there may be only one to find. Raft and Multi-Paxos both satisfy the paper's "forensics-compliant" conditions.

**Cost.** Raft-Forensics is about 2,500 lines of C++ on eBay's NuRaft. With 4 nodes and 256-byte messages it reaches 87.8% of vanilla Raft's peak throughput with 46% higher latency (+44 ms). Inside the OpenCBDC central-bank digital currency prototype across 3 AWS regions, the hit drops to -2.2% throughput and +14.5% latency, because WAN latency dominates signing costs. Each AppendEntries carries 162 extra bytes, versus 388 for PeerReview.

### Individual Accountability: PeerReview and IA-CCF

Blockchain forensics names *a third* of replicas. Some deployments want more: blame for each misbehaving operator, even if all replicas are compromised.

- **PeerReview** ([SOSP 2007](https://courses.mpi-sws.org/ds-ws16/papers/PeerReview-SOSP-2007.pdf)) is protocol-agnostic. Every node keeps a hash-chained log; *authenticators* (signed log hashes) are exchanged with every message, so a node commits to its history; witnesses check that each node keeps one linear log and replay it against a deterministic reference implementation. It guarantees that detectably faulty behavior is eventually exposed, and that no correct node is ever exposed. The cost is high: NFS round trips went from 78 μs to 1,624 μs with 1024-bit RSA, and logs grew about 14.4 MB per hour in ePOST.
- **IA-CCF** ([Shamis et al., NSDI 2022](https://ar5iv.labs.arxiv.org/html/2105.13116)) specializes the idea to a permissioned ledger. Clients keep **receipts**: signed protocol messages from $N - f$ replicas plus a Merkle path to their transaction. An auditor replays the ledger against receipts; any mismatch yields a *universal proof of misbehavior* that blames at least $f + 1$ replicas, and an external **enforcer** (such as a court) punishes the members operating them. Members running only correct replicas are never punished. It reaches about 47,800 tx/s with four replicas, and receipts cost only about 3% of throughput, an order of magnitude faster than PeerReview-style accountability.

### From Evidence to Punishment

Evidence is useless unless it lands somewhere that can act on it before the culprit escapes.

```mermaid
flowchart LR
    A[Conflicting signed votes observed] --> B[Verify signatures and validator set]
    B --> C{Within evidence window?}
    C -- no --> X[Ignored: stake may already be withdrawn]
    C -- yes --> D[Gossip to peers]
    D --> E[Included in a block with priority]
    E --> F[Application slashes, jails or tombstones]
```

- **CometBFT** gossips verified `DuplicateVoteEvidence` and `LightClientAttackEvidence`, rebroadcasting every 10 seconds until committed, gives evidence strict priority over transactions in blocks, and passes it to the application, which decides the punishment. Evidence older than both `MaxAgeNumBlocks` and `MaxAgeDuration` is ignored, and the spec warns that in bonded proof of stake this age must stay below the unbonding period ([CometBFT evidence spec](https://docs.cosmos.network/cometbft/next/spec/consensus/Evidence.md)).
- **Ethereum** slashes double votes and surround votes under Casper FFG's rules, with penalties that scale with how much stake was slashed together; see [[Proof-of-Stake Consensus#Slashing: Turning Evidence Into Punishment|Proof-of-Stake Consensus]] for the numbers.
- **Babylon (Bitcoin staking)** has no smart contracts to slash with, so it makes the evidence *be* the punishment. Validators sign with *extractable one-time signatures* (EOTS): a Schnorr variant where the nonce for each height is committed in advance. Signing two conflicting blocks at the same height reuses the nonce, and anyone can solve for the secret key from the two signatures. With the key exposed, anyone can complete a pre-signed Bitcoin slashing transaction that burns the stake ([Dong et al., arXiv 2408.01896](https://arxiv.org/pdf/2408.01896)).

The timing constraint is the same everywhere: stake must stay locked longer than it takes evidence to surface and be included. That is why Ethereum limits exit churn (EIP-8061, due in January 2027, raises the limit about fivefold and shortens the weak subjectivity period from about 15.7 to 7 days; [[Liquid Staking and Stake Concentration]]) and Cosmos ties evidence age to the unbonding period, and why [[Proof-of-Stake Consensus#Nothing at Stake, Long-Range Attacks and Weak Subjectivity|weak subjectivity]] exists for keys whose stake is already gone. Restaking platforms make the same choice: EigenLayer keeps queued withdrawals slashable for about 14 days, and a Symbiotic vault guarantees a captured stake snapshot for one epoch ([[Restaking and Shared Security]]).

### Accountable Liveness

Safety violations leave conflicting signatures. Liveness violations (the chain just stops) leave *absence*. Can a protocol still name who stalled it?

Lewis-Pye, Neu, Roughgarden and Zanolini answer with a sharp boundary ([CCS 2025](https://eprint.iacr.org/2025/693); [arXiv](https://arxiv.org/pdf/2504.12218)). They define an *$x$-partially-synchronous* network, where at most a fraction $x$ of time steps in any long enough interval are asynchronous, and prove:

$$
\text{accountable liveness is achievable} \iff x < \tfrac{1}{2} \;\text{ and }\; f < \tfrac{n}{2}
$$

**Plain English:** if the network misbehaves more than half the time, a Byzantine node can frame honest nodes for silence faster than honest nodes can catch real silence. If adversaries are a majority, any certificate an honest minority could build against them could equally be forged against the honest minority. In between, their protocol identifies a number of culprits that shrinks as $x$ and $f$ grow. **Example:** with $x = 0$ (fully synchronous) the bound collapses to the familiar "honest majority"; with $x = 0.6$ no protocol can do it, whatever $f$ is. The authors frame Ethereum's *inactivity leak*, which drains the stake of non-participants statistically, as a heuristic that "lacks a formal specification" and that their certificates of guilt could replace.

**Selective silence.** A September 2026 preprint attacks the practical version: a Byzantine node that withholds messages from *some* honest peers while behaving correctly toward others. A node silent toward at most $f$ honest peers is indistinguishable from an honest node, so any scheme needs an identification threshold of at least $f + 1$. Vigil, a Tendermint variant, majority-accuses nodes silent toward more than a tunable $\tau_A$ of honest peers, reaching the optimal $f + 1$ at $\tau_A = f$, at $O(n)$ authenticators per node when nobody is attacking. The choice of threshold matters in practice: at 2% packet loss, an $f + 1$ accusation bar falsely accuses 91.2% of honest nodes, while a majority bar accuses 0.002% ([Cheng et al., arXiv 2609.18778](https://arxiv.org/abs/2609.18778)).

### The Availability-Accountability Dilemma

Some protocols cannot be accountable at all. Neu, Tas and Tse proved that a *dynamically available* protocol (one that stays live when an unknown fraction of nodes go offline, like Bitcoin's longest chain or Ethereum's LMD-GHOST fork choice) cannot also have positive accountable safety resilience ([arXiv 2105.06075, Theorem 1](https://arxiv.org/pdf/2105.06075)). If half the nodes build a conflicting chain in private, a judge sees the same evidence in two worlds with different culprits and cannot convict without risking an honest node.

Their resolution is an **accountability gadget**, a cousin of the ebb-and-flow construction in [[Ebb-and-Flow Protocols and Dynamic Availability]]: run a dynamically available chain for the live ledger, and periodically checkpoint it with a black-box accountable BFT protocol such as HotStuff. The checkpointed prefix has $n/3$ accountable safety; the full ledger stays live with an honest majority of online nodes. Ethereum's Gasper has the same two-layer shape, an available fork choice (LMD-GHOST) under a finality gadget (Casper FFG), though the paper argues Gasper itself has been shown vulnerable to several attacks. A related result: accountable safety *implies* finality, so any protocol that can name culprits after a fork must also be safe under partial synchrony below its threshold ([Neu, Tas, Tse, 2023](https://arxiv.org/abs/2308.16902)).

## ***Where It Is Now***
---
*As of November 2026, accountable safety is in production on the big proof-of-stake chains, but only for the easy fault (same-round double votes). Cross-round faults, liveness, and whether slashing deters a real cartel remain open.*

| System | What is accountable today | Status (as of the source date) |
|---|---|---|
| Ethereum | Double votes and surround votes; at least 1/3 of stake slashable after conflicting finality | Live. On Sep 10, 2025, 39 validators were slashed for duplicate setups during SSV-based operator maintenance and migration, about 0.3 ETH each; fewer than 500 of 1.2 million validators had been slashed since 2020 ([crypto.news, Sep 2025](https://crypto.news/ethereum-slashes-39-validators-ssv-network-error-2025/)) |
| CometBFT / Cosmos | Duplicate votes and light-client attacks (lunatic, equivocation) | Live; amnesia is not punished ([Tendermint SoK, 2026](https://arxiv.org/pdf/2611.15847)) |
| Solana | Duplicate blocks, recorded on chain with proof; no penalty | SIMD-0204 proposed Dec 2024 as "the first step"; SIMD-0212 penalties still under discussion as of Aug 2025, with voting violations waiting for Alpenglow ([Anza](https://anza.xyz/blog/simd-0204-the-first-step-to-slashing-on-solana); [Helius](https://www.helius.dev/blog/bringing-slashing-to-solana)) |
| Babylon | Double signing of finality votes extracts the signer's key and burns BTC stake | Described in the May 2026 revision of its paper ([arXiv 2408.01896](https://arxiv.org/pdf/2408.01896)) |
| Starknet (planned) | Double votes, and amnesia via an extra round field | Forum proposal Nov 2024; no agreed scheme in that thread ([Starknet forum](https://community.starknet.io/t/accountability-and-incentives-for-consensus/115031)) |

**Two observations from production.** First, the best-known slashing events have been *operational*, not adversarial: the September 2025 Ethereum case came from duplicate validator setups during maintenance and a migration, and the report stresses it was not malicious. Accountability works as designed, and so far it mostly catches careless operators. Second, production covers what signatures prove without history; the cross-round forensics that research worked out in 2021 (status certificates, view numbers in Prepare) are not in standard Tendermint, which does not punish amnesia.

**Research in late 2026.**

- **Can slashing be dodged?** *Too Late to Slash* argues that algorithmic slashing does not deter a coalition of rational validators, because the penalty must be executed by the consensus they control: a coalition enrolls through a public contract, equivocates only if it reaches the threshold needed to also censor, censors the slashing transactions, and withdraws its stake before the evidence lands. Any gain $\varepsilon > 0$ makes this an equilibrium, and the authors see social slashing (governance, recovery forks, courts) as the remaining recourse, which [[Subjective Slashing and Dispute Resolution#Who Judges the Judges|Subjective Slashing and Dispute Resolution]] examines ([Chung, Liu-Zhang, arXiv 2609.30509](https://arxiv.org/pdf/2609.30509)). This is a game-theoretic model with no measurements.
- **Liveness accountability** is moving from impossibility results (CCS 2025) to concrete protocols (Vigil, Sep 2026).
- **Fast finality vs accountability.** One-round finality protocols with $n \ge 5f + 1$ change quorum sizes, and therefore the overlap that accountability rests on; how much stake is provably slashable under them is still open ([[One-Round BFT Finality#Trade-offs & Open Problems|One-Round BFT Finality]]).

## ***Trade-offs & Open Problems***
---
*Accountability is never free: it costs signatures, storage and protocol fields, it forbids some fault thresholds, and it only helps if punishment is faster than escape.*

| Trade-off | One side | Other side |
|---|---|---|
| Fault threshold vs forensics | Synchronous $n = 2t+1$ tolerates up to half faulty | At most one culprit provable |
| Liveness under churn vs accountability | Dynamically available protocols stay live with unknown participation | Zero accountable safety; needs a BFT gadget on top |
| Message size vs forensics | Hashes, MACs and dropped fields save bytes | Can drop support from $(2t, 1, t+1)$ to $(t+1, 2t, 1)$ or nothing |
| Common-case cost vs worst case | Threshold signatures keep certificates small | Individual signatures needed to attribute; ABC defers them to the conflict path |
| Evidence window vs capital efficiency | Long unbonding keeps culprits slashable | Locks validators' capital longer |
| Strict vs lenient accusations | An $f+1$ bar catches every selective silencer | Falsely accuses most honest nodes under ordinary packet loss |

**Open problems.**

- **Cross-round evidence in production.** Making amnesia-style faults provable needs a protocol change (an extra field in votes); standard Tendermint has not made it, and Starknet's proposal was still under discussion in its forum thread.
- **Accountable liveness at scale.** The CCS 2025 protocol and Vigil are research systems; production chains penalize absence statistically (Ethereum's inactivity leak) rather than prove who caused a stall. The Ethereum Foundation lists attributing liveness failures in [[Simplex Consensus|Simplex]]-style protocols as an open problem ([EF fast finality](https://consensus.ethereum.foundation/themes/fast-finality)).
- **Enforcement under capture.** If the culprits control enough stake to censor evidence, accountability reduces to off-chain social consensus. How to make evidence inclusion censorship-resistant is unresolved.
- **Forensics for new protocol shapes.** DAG-based consensus, one-round finality and [[Heterogeneous Quorum Systems|heterogeneous quorums]] all change what a "conflicting quorum" looks like, and their forensic support has not been worked out the way Sheng et al. did for PBFT and HotStuff.
- **Accountability for crash-fault systems in practice.** CFT-Forensics shows a roughly 10% peak-throughput cost is enough to catch a Byzantine Raft replica, but it is a research extension of NuRaft; whether widely used Raft libraries will adopt signed certificates is open.

## ***Resources***
---
*Start with Sheng et al. for the concepts and the protocol-by-protocol table, ABC for the generic construction, and the accountability-gadgets paper for why some protocols cannot be accountable at all.*

**Papers**
- [BFT Protocol Forensics](https://arxiv.org/abs/2010.06785) (Sheng, Wang, Nayak, Kannan, Viswanath, CCS 2021): the $(m, k, d)$ framework, PBFT and HotStuff variants, LibraBFT, Algorand, the synchronous impossibility. [HTML version](https://ar5iv.labs.arxiv.org/html/2010.06785).
- [As easy as ABC: Optimal Accountable Byzantine Consensus is easy!](https://gramoli.github.io/pubs/ABC-IPDPS2022.pdf) (Civit, Gilbert, Gramoli, Guerraoui, Komatovic, IPDPS 2022; [EPFL record](https://infoscience.epfl.ch/record/296216?ln=en)).
- [Crime and Punishment in Distributed Byzantine Decision Tasks](https://eprint.iacr.org/2022/121.pdf) (Civit et al.): generic transformation for decision tasks, commission vs evasion faults.
- [Polygraph: Accountable Byzantine Agreement](https://eprint.iacr.org/2019/587) (Civit, Gilbert, Gramoli; [DISC 2020 brief announcement](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2020.45)).
- [The Availability-Accountability Dilemma and its Resolution via Accountability Gadgets](https://arxiv.org/pdf/2105.06075) (Neu, Tas, Tse).
- [Accountable Safety Implies Finality](https://arxiv.org/abs/2308.16902) (Neu, Tas, Tse, 2023).
- [CFT-Forensics](https://arxiv.org/pdf/2305.09123) (Tang et al., [AFT 2024](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.3)): forensics for Raft and Multi-Paxos.
- [PeerReview: Practical Accountability for Distributed Systems](https://courses.mpi-sws.org/ds-ws16/papers/PeerReview-SOSP-2007.pdf) (Haeberlen, Kouznetsov, Druschel, SOSP 2007).
- [IA-CCF: Individual Accountability for Permissioned Ledgers](https://ar5iv.labs.arxiv.org/html/2105.13116) (Shamis et al., [NSDI 2022](https://www.usenix.org/conference/nsdi22/presentation/shamis)).
- [Accountable Liveness](https://eprint.iacr.org/2025/693) (Lewis-Pye, Neu, Roughgarden, Zanolini, CCS 2025; [arXiv](https://arxiv.org/pdf/2504.12218)).
- [Vigil: Accountable Liveness against Selective Silence](https://arxiv.org/abs/2609.18778) (Cheng et al., preprint, Sep 2026).
- [Too Late to Slash: Coordinating a Risk-Free Equivocation Attack](https://arxiv.org/pdf/2609.30509) (Chung, Liu-Zhang, preprint, 2026).
- [ZLB, a Blockchain Tolerating Colluding Majorities](https://arxiv.org/pdf/2305.02498) (Ranchal-Pedrosa, Gramoli) and [Basilic](https://arxiv.org/pdf/2204.08670): accountability plus exclusion.
- [Bitcoin Staking (Babylon)](https://arxiv.org/pdf/2408.01896) (Dong et al.): EOTS key extraction as slashing.
- [SoK: Design Choices in Tendermint BFT Consensus](https://arxiv.org/pdf/2611.15847) (Taheri-Boshrooyeh, Hassanzadeh-Nazarabadi): accountability, amnesia and slashing in Tendermint variants.

**Specs and production**
- [CometBFT evidence specification](https://docs.cosmos.network/cometbft/next/spec/consensus/Evidence.md) and [fork accountability](https://docs.cosmos.network/cometbft/next/spec/light-client/Accountability).
- [eth2book: Casper FFG](https://eth2book.info/latest/part2/consensus/casper_ffg): accountable safety in Ethereum.
- [Anza: SIMD-0204](https://anza.xyz/blog/simd-0204-the-first-step-to-slashing-on-solana) and [Helius: Bringing Slashing to Solana](https://www.helius.dev/blog/bringing-slashing-to-solana).
- [Starknet forum: Accountability and Incentives for Consensus](https://community.starknet.io/t/accountability-and-incentives-for-consensus/115031) (Josef Widder, Nov 2024).
- [crypto.news: Ethereum slashes 39 validators](https://crypto.news/ethereum-slashes-39-validators-ssv-network-error-2025/) (Sep 2025).

## ***Related Notes***
---
*Accountability sits on top of BFT consensus and underneath proof-of-stake economics; these notes cover both sides.*

- [[Byzantine Fault Tolerance]] — the protocols (PBFT, HotStuff, Tendermint) whose forensic support this note compares
- [[Proof-of-Stake Consensus]] — Casper FFG's accountable safety, slashing rules, weak subjectivity
- [[One-Round BFT Finality]] — fast-finality protocols whose slashable fraction is still open
- [[Simplex Consensus]] — skip certificates, non-attributable threshold signatures, and who to blame when finality halts
- [[Failure Models]] — commission vs omission faults, synchrony assumptions
- [[Reliable Broadcast]] — equivocation and consistent broadcast; ABC's confirmer generalizes to broadcast
- [[Raft]] and [[Paxos]] — the crash-fault protocols CFT-Forensics extends
- [[Asynchronous Consensus]] — asynchronous BFT; Sheng et al. report strong forensic support for VABA
- [[Heterogeneous Quorum Systems]] and [[Weighted and Dynamic Quorums]] — quorum shapes that change what intersection proves
- [[Deterministic Simulation Testing]] — Twins-style Byzantine testing used to exercise forensic modules
- [[Merkle Tree Certificates]] — cosigners that refuse inconsistent log views, the split-view form of equivocation
- [[Hybrid Fault Models]] — counting omission and commission faults separately, the same line that decides what can be proven
- [[Succinct Light Clients]] — why a light client that checks full-set finality inherits slashable safety and one that trusts Ethereum's sync committee does not
- [[Restaking and Shared Security]] — slashing for services beyond consensus, where many faults leave no signed evidence
- [[Subjective Slashing and Dispute Resolution]] — what to do about faults that leave no evidence: committees, arbitrators, juries and forks
- [[Liquid Staking and Stake Concentration]] — the cost of making stake wait: queues, discounts and runs
- [[Inactivity Leak Attacks and Partition Safety]] — conflicting finalization with no slashable evidence, because the leak changes each branch's weights
- [[Ebb-and-Flow Protocols and Dynamic Availability]] — the availability-finality dilemma that accountability gadgets mirror
- [[Stateful Signature Key Management for Validators]] — post-quantum validator keys, where a reused leaf lets someone else produce slashable evidence
- [[TEE-Attested Block Building]] — why a TEE break that leaks secrets leaves no evidence while one that equivocates does
- [[Hardware-Enabled Compute Governance]] — sampling and tamper evidence as deterrents for AI chip owners, outside consensus
- [[Bribery and Commitment Attacks on Consensus]] — why the price of corrupting a vote depends on whether it leaves slashable evidence.
- [[Verifier's Dilemma and Watcher Incentives]] — evidence only helps if someone is looking for it.
- [[Rational Fault Tolerance]] — protocols that use this evidence as a weapon: baiting a conspirator, or capping finality at what can be slashed
- Planned: [[Threshold Cryptography for Consensus]], [[Asynchronous Fallback Protocols]]
