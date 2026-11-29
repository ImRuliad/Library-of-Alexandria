---
tags:
  - distributed-systems
  - consensus
  - byzantine
  - quorums
  - heterogeneous-trust
  - stellar
  - frontier
status: complete
sources:
  - https://www.scs.stanford.edu/~dm/blog/simplified-scp.html
  - https://datatracker.ietf.org/doc/html/draft-mazieres-dinrg-scp-05
  - https://ilyasergey.net/CS6213/_static/papers/stellar.pdf
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.OPODIS.2020.5
  - https://core.ac.uk/download/231819233.pdf
  - https://arxiv.org/pdf/1811.03642
  - https://arxiv.org/pdf/1902.06493
  - https://link.springer.com/article/10.1007/s00446-022-00430-0
  - https://arxiv.org/pdf/2002.08101v4
  - https://arxiv.org/pdf/1906.09314v2
  - https://arxiv.org/abs/2011.08253v2
  - https://arxiv.org/abs/2304.04979v3
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2023.28
  - https://mohsenlesani.github.io/companion/dc26/DC26.pdf
  - https://arxiv.org/abs/2304.02156v1
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol319-disc2024/LIPIcs.DISC.2024.52/LIPIcs.DISC.2024.52.pdf
  - https://arxiv.org/abs/2505.17891v1
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol361-opodis2025/LIPIcs.OPODIS.2025.8/LIPIcs.OPODIS.2025.8.pdf
  - https://arxiv.org/pdf/1802.07242
  - https://xrpl.org/docs/concepts/consensus-protocol/unl
  - https://xrpl.org/blog/2025/default-unl-migration
  - https://developers.stellar.org/docs/validators/admin-guide/configuring
  - https://developers.stellar.org/docs/validators/tier-1-orgs
  - https://stellar.org/blog/developers/why-quorums-matter-and-how-stellar-approaches-them
  - https://stellar.org/blog/developers/may-15th-network-halt
  - https://www.scs.stanford.edu/~dm/blog/safety-vs-liveness.html
  - https://stellar.org/blog/developers/decentralization-double-time
  - https://range.org/blog/range-is-now-a-tier-1-validator-on-stellar
  - https://stellar.org/press/moneygram-figure-markets-and-range-to-help-secure-the-stellar-network-by-joining-as-tier-1-validators
  - https://isa-afp.org/browser_info/current/AFP/Stellar_Quorums/document.pdf
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#From One Quorum System to One Per Node|From One Quorum System to One Per Node]]
    - [[#Slices, Quorums and Blocking Sets|Slices, Quorums and Blocking Sets]]
    - [[#Who Is Guaranteed What|Who Is Guaranteed What]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Federated Voting: Vote, Accept, Confirm|Federated Voting: Vote, Accept, Confirm]]
    - [[#The Stellar Consensus Protocol|The Stellar Consensus Protocol]]
    - [[#Checking a Configuration: Quorum Intersection Is NP-Hard to Refute|Checking a Configuration: Quorum Intersection Is NP-Hard to Refute]]
    - [[#Asymmetric Quorum Systems: Wise, Naive and Guilds|Asymmetric Quorum Systems: Wise, Naive and Guilds]]
    - [[#Satrapy: Why Intersection and Availability Are Not Enough|Satrapy: Why Intersection and Availability Are Not Enough]]
    - [[#Open Membership: Joining and Leaving Safely|Open Membership: Joining and Leaving Safely]]
    - [[#The XRP Ledger: Per-Node Lists Without Slices|The XRP Ledger: Per-Node Lists Without Slices]]
    - [[#Heterogeneous Learners|Heterogeneous Learners]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*In a heterogeneous quorum system every node picks its own quorums instead of everyone sharing one validator set and one threshold. That buys open, permissionless-feeling membership, but safety and liveness then hold only for the nodes whose choices happen to fit together, and checking whether they fit is computationally hard.*

- **The idea.** Classic [[Byzantine Fault Tolerance]] assumes one global list of $N = 3f + 1$ replicas where any $2f + 1$ form a quorum. Heterogeneous (also "personal", "federated" or "asymmetric") quorum systems let each node $p$ declare its own set of quorums $\mathcal{Q}(p)$, so trust can be subjective: "I trust a majority of company X *and* a majority of company Y" ([Mazières, Losa, Gafni, 2019](https://www.scs.stanford.edu/~dm/blog/simplified-scp.html)).
- **Stellar made it real.** The Stellar Consensus Protocol (SCP) is the production example: each validator lists *quorum slices*, and a *quorum* is any set containing a slice for each of its members ([IETF draft, 2018](https://datatracker.ietf.org/doc/html/draft-mazieres-dinrg-scp-05)).
- **Guarantees become local.** Agreement is impossible across two groups that have disjoint quorums, so protocols only promise consensus inside a *consensus cluster*: a set of correct nodes whose quorums all intersect at correct nodes and each of whom has a quorum inside the set ([Losa, Gafni, Mazières, DISC 2019](https://core.ac.uk/download/231819233.pdf)).
- **Three properties, not two.** Quorum intersection plus availability was long thought sufficient. Satrapy proves it is not, and adds *quorum subsumption*: every member of a quorum must have one of its own quorums inside it ([Li, Chan, Lesani, Distributed Computing 2026](https://mohsenlesani.github.io/companion/dc26/DC26.pdf)).
- **Checking is hard.** Deciding whether a configuration has two disjoint quorums is NP-complete ([Lachowski, 2019](https://arxiv.org/pdf/1902.06493)); Stellar ships a checker that searches cleverly rather than in polynomial time.
- **Where it is now (Nov 2026):** Stellar and the XRP Ledger run per-node trust in production, but both converge on a small, near-symmetric core: Stellar's Tier 1 (growing from 7 organizations toward 13 since 2025, with three more joining in July 2026) and the XRP Ledger's two published default validator lists. Research has moved to open membership (safe join and leave), DAG-based and asynchronous protocols, and weaker assumptions that do not collapse back to symmetric trust.

## ***The Problem***
---
*Standard BFT protocols need everyone to agree up front on who the replicas are. That works inside one company, but not for a network of independent organizations that trust different subsets of each other and want to join or leave without a central gatekeeper.*

A threshold quorum system answers two questions globally: *who are the participants?* and *how many may be faulty?* Everyone gets the same answer. That hides three assumptions:

| Hidden assumption | When it breaks | What goes wrong |
|---|---|---|
| One shared membership list | Independent banks, exchanges and anchors want to participate without asking a central authority | Someone must curate the list; that curator is a point of control |
| One failure model for everyone | A European bank trusts other EU banks more than an unknown node elsewhere, and vice versa | A uniform $f$ either over-trusts strangers or under-trusts close partners |
| Trust is symmetric | $A$ trusts $B$, but $B$ has never heard of $A$ | Majorities over "everyone" stop being meaningful |

Proof-of-work and [[Proof-of-Stake Consensus|proof-of-stake]] avoid curated lists by weighting votes by burned energy or locked money. Heterogeneous quorum systems take a third path: weight nothing, and let each node name the peers it relies on. The price is that safety and liveness can no longer be stated for "the system", only for nodes whose choices are compatible.

## ***Foundations***
---
*Everything here generalizes the one property that makes quorum-based protocols safe: any two quorums share a correct node. What changes is that quorums now belong to individual nodes, so the property has to be stated per pair of nodes.*

### From One Quorum System to One Per Node

In a classic Byzantine quorum system with $N = 3f + 1$ nodes and quorums of $2f + 1$, any two quorums overlap in at least $f + 1$ nodes, so at least one is correct ([Mazières et al.](https://www.scs.stanford.edu/~dm/blog/simplified-scp.html)). In a *personal Byzantine quorum system* (PBQS), each participant $p$ has a non-empty set of quorums $\mathcal{Q}(p)$, constrained by **quorum sharing**: if $Q$ is a quorum of $p$ and $p' \in Q$, then $Q$ also contains a quorum of $p'$ ([Losa et al., DISC 2019](https://core.ac.uk/download/231819233.pdf)).

The safety property becomes:

$$
\forall\, p, p' \in S,\ \forall\, Q \in \mathcal{Q}(p),\ \forall\, Q' \in \mathcal{Q}(p'):\quad Q \cap Q' \cap W \neq \emptyset
$$

**In plain English:** a set $S$ of well-behaved nodes is *intertwined* when every quorum of any member of $S$ meets every quorum of any other member in at least one well-behaved node ($W$ is the set of well-behaved nodes). Only intertwined nodes can be forced to agree.

**Worked example.** Take 3 honest nodes. $p_1$ trusts only itself: quorum $\{p_1\}$. $p_2$ and $p_3$ each trust $p_2$ and $p_3$ together. Then $\{p_1\}$ and $\{p_2, p_3\}$ are disjoint quorums. $p_1$ can decide "A" alone while $p_2, p_3$ decide "B", and no protocol can stop it. Losa et al. prove this in general: consensus across two participants with disjoint quorums is impossible even with zero faults (Lemma 4).

### Slices, Quorums and Blocking Sets

Stellar's federated Byzantine agreement system (FBAS) builds quorums from local declarations ([IETF draft](https://datatracker.ietf.org/doc/html/draft-mazieres-dinrg-scp-05)):

| Term | Definition | Example |
|---|---|---|
| **Quorum slice** | A set of nodes (including itself) that a node considers enough to speak for the network | "3 of $\{A, B, C, D\}$" |
| **Quorum set** | A $k$-of-$n$ threshold over validators and nested inner sets, at most two levels deep | "2 of {X's 3 nodes} AND 2 of {Y's 3 nodes}" |
| **Quorum** | A non-empty set that contains at least one slice for *each* of its members | If $A$'s slice is $\{A,B,C\}$ and $B$, $C$ each have slices within $\{A,B,C\}$, then $\{A,B,C\}$ is a quorum |
| **Blocking set** (v-blocking) | A set that intersects *every* slice of node $v$ | For "3 of $\{A,B,C,D\}$", any 2 nodes block $v$ |

A blocking set is the mirror of a slice. A slice can *convince* $v$ (enough agreement); a blocking set can *stop* $v$ (every slice includes one of them). For a $k$-of-$n$ set, a blocking set needs $n - k + 1$ members: with 3-of-4, the draft's rule "more than $n - k$ have spoken" means 2.

**Worked example (from [Florian et al., 2022](https://arxiv.org/pdf/2002.08101v4), Fig. 1).** Five nodes. Node 0 requires any 3 of all five. Nodes 1 and 2 require 3 of $\{0, 1, 2\}$. Nodes 3 and 4 require 3 of $\{0, 3, 4\}$. The minimal quorums are $\{0,1,2\}$ and $\{0,3,4\}$. They intersect only at node 0, so node 0 alone is a *splitting set*: if it is Byzantine, it can tell $\{1, 2\}$ one thing and $\{3, 4\}$ another, and they fork.

### Who Is Guaranteed What

Because guarantees are per node, each line of research names the "good" nodes differently. They are close cousins:

| Model | Nodes with guarantees | Condition |
|---|---|---|
| Stellar SCP (2015) | **Intact** set | Correct nodes that form a quorum and stay intertwined even after faulty nodes are deleted from all slices ([Mazières et al.](https://www.scs.stanford.edu/~dm/blog/simplified-scp.html)) |
| PBQS (Losa, Gafni, Mazières, 2019) | **Consensus cluster** | Intertwined correct set where each member has a quorum inside the set; every intact set is a cluster but not vice versa ([DISC 2019](https://core.ac.uk/download/231819233.pdf)) |
| Asymmetric quorums (Cachin et al.) | **Wise** processes in a **guild** | Wise: the real faulty set is one the process anticipated. Guild: wise set where each member has a quorum inside it ([Alpos et al.](https://arxiv.org/pdf/1906.09314v2)) |
| Satrapy (Li, Chan, Lesani) | Processes with a **complete quorum** | A quorum of only well-behaved processes, each of whom has a quorum inside it ([DC 2026](https://mohsenlesani.github.io/companion/dc26/DC26.pdf)) |

Two useful results about clusters: if two consensus clusters overlap, their union is a cluster, so maximal clusters are disjoint; and a node all of whose quorums contain a Byzantine node cannot be guaranteed liveness ([Losa et al.](https://core.ac.uk/download/231819233.pdf), Lemmas 7, 12, 13).

## ***How We Got Here***
---
*The ideas came in three waves: payment networks that needed open membership (up to 2015), theory that pinned down what those networks actually guarantee (2018 to 2022), and work on reconfiguration, asynchrony and weaker assumptions (2023 onward).*

```mermaid
timeline
    title Heterogeneous quorum systems
    2015 : stellar-core ships with SCP (April) and enters production (September)
    2018 : Chase and MacBrough show XRP Ledger needs over 90 percent UNL overlap
         : Garcia-Perez and Gotsman relate FBAS to Byzantine quorum systems
         : SCP IETF draft
    2019 : Lachowski proves disjoint-quorum detection NP-complete
         : Losa, Gafni, Mazieres define personal Byzantine quorum systems and consensus clusters
         : Cachin and Tackmann propose asymmetric trust
         : Stellar network halts 67 minutes on May 15
         : Stellar SOSP paper reports production experience
    2020 : Heterogeneous Paxos lets learners differ
    2022 : Florian et al. analyze Stellar's real top tier
    2023 : Li, Chan, Lesani introduce quorum subsumption (DISC 2023)
    2024 : Reconfigurable heterogeneous quorum systems (DISC 2024)
    2025 : DAG-based consensus with asymmetric trust
         : Weaker assumptions for asymmetric trust (OPODIS 2025)
         : Stellar plans Tier 1 growth from 7 to 13 organizations
    2026 : Satrapy published in Distributed Computing
         : MoneyGram, Figure Markets and Range join Stellar Tier 1
```

- **Up to 2015, payment networks.** The XRP Ledger let each server choose a *Unique Node List* (UNL) of validators to listen to ([Chase and MacBrough](https://arxiv.org/pdf/1802.07242)). Stellar went further: stellar-core shipped in April 2015 with a description and proof of SCP, built on quorum slices and intact sets, and the network has run it in production since September 2015 ([Lokhava et al., SOSP 2019](https://ilyasergey.net/CS6213/_static/papers/stellar.pdf)).
- **2018 to 2019, what is actually guaranteed.** Chase and MacBrough showed the XRP Ledger needs roughly 90% UNL overlap for fork safety, far above earlier estimates ([2018](https://arxiv.org/pdf/1802.07242)). García-Pérez and Gotsman showed an FBAS with quorum intersection induces a classical dissemination quorum system, so Stellar's federated voting is close to Bracha broadcast ([2018](https://arxiv.org/pdf/1811.03642)). Losa, Gafni and Mazières abstracted SCP into personal Byzantine quorum systems and showed consensus clusters are the right unit ([DISC 2019](https://core.ac.uk/download/231819233.pdf)).
- **2019 to 2022, operations meet theory.** Stellar halted for 67 minutes when one validator went down for maintenance while others were already misconfigured or down ([SDF](https://stellar.org/blog/developers/may-15th-network-halt)). Florian et al. measured the real network's safety and liveness buffers and argued that changing its top tier requires the cooperation of current top-tier nodes, which undercuts "open membership" ([Distributed Computing 2022](https://link.springer.com/article/10.1007/s00446-022-00430-0)).
- **2023 onward, sufficient conditions and change.** Li, Chan and Lesani proved intersection and availability insufficient and added quorum subsumption (DISC 2023, then Satrapy in 2026), then tackled safe join, leave and quorum changes (DISC 2024). Cachin's group extended asymmetric trust to DAG-based protocols and questioned whether guild assumptions are any weaker than symmetric ones (2025).

## ***How It Works***
---
*Every protocol here is a known symmetric protocol ([[Reliable Broadcast|Bracha broadcast]], Byzantine Paxos, DAG-Rider) with "a quorum" replaced by "one of my quorums" and "f+1 nodes" replaced by "a blocking set for me". The subtlety is entirely in which substitutions stay sound.*

### Federated Voting: Vote, Accept, Confirm

Federated voting is SCP's building block for agreeing on one statement $a$ ([Mazières et al.](https://www.scs.stanford.edu/~dm/blog/simplified-scp.html); [IETF draft](https://datatracker.ietf.org/doc/html/draft-mazieres-dinrg-scp-05)):

| Step | Rule | Symmetric analogue |
|---|---|---|
| **Vote** $a$ | Any valid statement not contradicting your earlier votes or accepts | Bracha ECHO |
| **Accept** $a$ | (1) You are in a quorum where every node voted for or accepted $a$; or (2) a *blocking set* for you has accepted $a$, even if you voted against it | READY, and READY amplification from $f + 1$ |
| **Confirm** $a$ | You are in a quorum where every node accepted $a$ | Delivering after $2f + 1$ READYs |

Rule (2) is what lets a node that voted the "wrong" way switch: if every one of its slices contains someone who accepted $a$, it can never assemble a quorum for the opposite, so it may as well join. García-Pérez and Gotsman showed this local-only version gives *weakly reliable* broadcast (safety for all correct nodes, liveness for intact ones), and that changing only the amplification rule yields full Bracha broadcast over the induced quorum system ([2018](https://arxiv.org/pdf/1811.03642)).

**Worked example.** Node $v$ has one slice: 3 of $\{A, B, C, D\}$. Its blocking threshold is 2.

```mermaid
sequenceDiagram
    participant A
    participant B
    participant C
    participant D
    participant V as v (3 of A,B,C,D)
    Note over V: v voted for not-a
    A->>V: accept a
    B->>V: accept a
    Note over V: A and B touch every 3-of-4 slice, so they block v
    V->>V: accept a (overrides its vote)
    C->>V: accept a
    Note over V: A, B, C plus v form a quorum that all accept a
    V->>V: confirm a
```

### The Stellar Consensus Protocol

SCP runs one instance per ledger ("slot") in phases, each a sequence of federated votes ([IETF draft](https://datatracker.ietf.org/doc/html/draft-mazieres-dinrg-scp-05); [Mazières et al.](https://www.scs.stanford.edu/~dm/blog/simplified-scp.html)):

1. **Nominate.** Nodes vote `NOMINATE x` for candidate values. Nominate statements never contradict each other. Once a node confirms any nomination it stops voting for new values, and confirmed candidates are combined deterministically (for Stellar, merging transaction sets). New values come from leaders chosen by *federated leader selection*, which weights priority by slice structure so that, for example, 1,000 nodes in one region do not drown out 4 nodes in another.
2. **Prepare.** `PREPARE ⟨n, x⟩` asserts that no value other than $x$ was or will be chosen in any ballot $\le n$, the federated equivalent of Paxos phase 1 ([[Paxos]]).
3. **Commit.** After confirming `PREPARE ⟨n, x⟩`, a node may vote `COMMIT ⟨n, x⟩`. Confirming the commit means $x$ is decided.
4. **Externalize.** The node announces the decision; the message also helps lagging nodes catch up.

Ballot timeouts grow with each ballot, as in other partially synchronous protocols ([[Failure Models]]). Under eventual synchrony SCP guarantees liveness for intact sets even when their members do not know who else is in the set.

**Stellar's own quorum geometry.** In practice validators rarely write raw slices. Early nested quorum sets gave operators "too much flexibility and too little guidance", so Stellar moved to trust levels per organization: each organization becomes a 51% threshold set, and organizations are grouped at 67% or 100% thresholds by quality ([Lokhava et al., SOSP 2019](https://ilyasergey.net/CS6213/_static/papers/stellar.pdf)). Stellar Core's automatic configuration groups validators by organization (`HOME_DOMAIN`), uses a majority within an organization, and a Byzantine threshold across organizations; orgs rated HIGH form the top level, MEDIUM orgs together count as one HIGH vote, and LOW orgs together as one MEDIUM vote ([Stellar docs](https://developers.stellar.org/docs/validators/admin-guide/configuring); [SDF](https://stellar.org/blog/developers/why-quorums-matter-and-how-stellar-approaches-them)). HIGH orgs must run at least three validators with history archives, and the docs warn that a quorum of fewer than four entities tolerates no failures.

**Worked example (SDF's set in 2025).** SDF's quorum set listed 7 organizations with threshold 5, each organization counted as satisfied by any 2 of its 3 validators ([SDF, 2025](https://stellar.org/blog/developers/decentralization-double-time)). So SDF's validators halt if 3 organizations are down or disagree; they tolerate 2. Because Tier 1 orgs listed only each other, the whole network had that same 2-organization tolerance.

### Checking a Configuration: Quorum Intersection Is NP-Hard to Refute

Whether a configuration is safe depends on all the slices together, which nobody controls. Lachowski proved that deciding whether an FBAS has two disjoint quorums is NP-complete, by reduction from set splitting; checking that all quorums intersect is therefore coNP-complete ([2019](https://arxiv.org/pdf/1902.06493)).

Stellar Core 11.2 added a background checker implementing Lachowski's algorithm: it runs when a node's transitive quorum changes, prunes the $2^N$ search space by exploring sets in order and skipping ones that cannot matter, and reports any split it finds ([SDF](https://stellar.org/blog/developers/why-quorums-matter-and-how-stellar-approaches-them)). In 2019 transitive closures of about 20 to 30 nodes usually checked in seconds on one CPU, and a *criticality* check simulated a worst-case misconfiguration of each organization in turn, warning operators when the network was one mistake away from disjoint quorums ([Lokhava et al., SOSP 2019](https://ilyasergey.net/CS6213/_static/papers/stellar.pdf)). Florian et al.'s open-source `fbas_analyzer` goes further, enumerating minimal *blocking sets* (failures that break liveness) and minimal *splitting sets* (failures that break safety); these problems are also NP-hard, so the algorithms are exponential in the worst case but practical at Stellar's size ([2022](https://link.springer.com/article/10.1007/s00446-022-00430-0)).

### Asymmetric Quorum Systems: Wise, Naive and Guilds

Cachin and colleagues start from failure assumptions instead of slices ([Alpos, Cachin, Tackmann, Zanolini](https://arxiv.org/pdf/1906.09314v2)):

- Each process $p_i$ has its own **fail-prone system** $\mathcal{F}_i$: the sets of processes it thinks might fail together.
- An **asymmetric Byzantine quorum system** gives each $p_i$ quorums $\mathcal{Q}_i$ that are *consistent* (any $Q_i \cap Q_j$ is not contained in a set both $i$ and $j$ think could fail) and *available* (for each $F \in \mathcal{F}_i$, $p_i$ has a quorum avoiding $F$).
- Such a system exists if and only if the **B3 condition** holds: no two fail-prone sets plus a commonly feared set can cover everyone, the asymmetric version of $N > 3f$.

$$
\forall i, j,\ \forall F_i \in \mathcal{F}_i,\ F_j \in \mathcal{F}_j,\ F_{ij} \in \mathcal{F}_i^* \cap \mathcal{F}_j^*:\quad F_i \cup F_j \cup F_{ij} \neq \mathcal{P}
$$

**In plain English:** for every pair of processes, the worst case each imagines, plus whatever both fear in common, must still leave someone out. With a single shared $\mathcal{F}$ of "any $f$ nodes", this reduces to $3f < N$.

When the real faulty set $F$ appears, a correct process is **wise** if it anticipated $F$ and **naive** otherwise. Protocols (registers, reliable broadcast, consensus) guarantee safety only to wise processes and liveness only within a **guild**: a set of wise processes each with a quorum inside the set. In their five-process example with $F = \{p_2, p_4\}$, $p_3$ and $p_5$ are wise while $p_1$ is naive and can read stale register values despite being correct.

### Satrapy: Why Intersection and Availability Are Not Enough

Earlier work proved quorum intersection and availability *necessary*. Li, Chan and Lesani proved them *insufficient* ([arXiv 2023](https://arxiv.org/abs/2304.04979v3); [DISC 2023](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2023.28); [Satrapy, DC 2026](https://mohsenlesani.github.io/companion/dc26/DC26.pdf)).

**The counterexample.** Three processes: $\mathcal{Q}(a) = \{\{a, c\}\}$, $\mathcal{Q}(b) = \{\{a, b\}\}$, $\mathcal{Q}(c) = \{\{b, c\}\}$. Every pair of quorums intersects ($\{a,c\} \cap \{a,b\} = \{a\}$, and so on), and everyone has an all-honest quorum. Yet no deterministic protocol satisfies validity, agreement and termination in every execution (Theorem 1). The problem: $a$'s quorum $\{a, c\}$ contains $c$, but none of $c$'s quorums lies inside $\{a, c\}$. When $a$ hears from its quorum, $c$ is waiting on $b$, so the quorum cannot actually act as a unit.

**The fix: quorum subsumption.**

$$
\text{subsumption}(q) \iff \forall p \in q\ \exists\, q' \in \mathcal{Q}(p):\ q' \subseteq q
$$

**In plain English:** a quorum is usable only if each of its members would also be satisfied by a quorum inside it. *Quorum sharing* is the stronger version demanding this of every quorum, which is exactly Stellar's definition of a quorum. Satrapy asks only for **strong availability**: each process has at least one *complete* quorum (all well-behaved and subsuming).

With quorum intersection plus strong availability, the paper builds a stack:

| Layer | What it is |
|---|---|
| Reliable broadcast | Bracha-style BCast, Echo, Ready over heterogeneous quorums; a "federated" variant allows several senders |
| Abstract Byzantine Consensus (ABC) | Leader-based rounds, one federated broadcast per ballot; correct but needs infinite state and messages |
| Bunched Voting | Batches echo and ready votes across ballots into a finite prepare phase and commit phase |
| **Satrapy** | Practical consensus with finite state and messages, without ABC's batched-network assumption; inspired by SCP |

Satrapy is a theory paper: the visible text gives correctness proofs, not throughput or latency numbers.

### Open Membership: Joining and Leaving Safely

Open membership is the point of the whole idea, yet changing quorums can silently break intersection. Li and Lesani studied four operations: process join, process leave, quorum add and quorum remove ([arXiv 2023](https://arxiv.org/abs/2304.02156v1); [DISC 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol319-disc2024/LIPIcs.DISC.2024.52/LIPIcs.DISC.2024.52.pdf)):

| Operation | What can be preserved |
|---|---|
| Join | Everything: consistency, availability, inclusion, and each process's declared policy |
| Leave or remove quorum | Not both policy and availability: one protocol keeps policy, another keeps availability; both keep consistency and inclusion |
| Add quorum | Not both policy and consistency; since consistency is never sacrificed, add gives up policy |

They also show the quorum graph has exactly one *sink component*, and preserving consistency reduces to preserving intersections inside the sink; changes outside it need no coordination. This matches the operational finding that Stellar's top tier can only change with the top tier's cooperation ([Florian et al.](https://link.springer.com/article/10.1007/s00446-022-00430-0)). Membership change in symmetric systems is covered in [[Reconfiguration]].

### The XRP Ledger: Per-Node Lists Without Slices

The XRP Ledger gives each server a UNL and sets its quorum to $q_i = \lceil 0.8\, n_i \rceil$ ([Chase and MacBrough, 2018](https://arxiv.org/pdf/1802.07242)). There is no slice structure; heterogeneity lives only in which validators each node lists. Their Theorem 8 gives fork safety when

$$
\lvert \mathrm{UNL}_i \cap \mathrm{UNL}_j \rvert > \frac{n_j}{2} + n_i - q_i + t_{i,j}
$$

**In plain English:** with 80% quorums and up to 20% faults, two nodes' lists must overlap by more than about 90% to rule out a fork. Earlier estimates were 20% (the original whitepaper) and about 41%; the companion Cobalt protocol lowers the requirement to above 60%. They also show an XRP network can get stuck with 99% overlap and no faults, so liveness is not guaranteed in general.

**Worked example (illustrative numbers).** Two servers each list 35 validators, with quorum $\lceil 0.8 \times 35 \rceil = 28$ and tolerating $t = 7$ faults. The bound asks for overlap greater than $17.5 + 35 - 28 + 7 = 31.5$, so at least 32 shared validators, about 91%. In practice almost everyone uses the same published list, so heterogeneity is mostly theoretical (see [[#Where It Is Now|Where It Is Now]]).

### Heterogeneous Learners

A different axis: in Heterogeneous Paxos, *learners* (the parties who read decisions, such as two blockchains in a cross-chain deal) each specify which acceptor failures they tolerate, captured in a *learner graph*. The protocol extends Byzantine Paxos, reaches consensus for any viable learner graph, and decides in a best case of three message sends ([Sheff, Wang, van Renesse, Myers, OPODIS 2020](https://arxiv.org/abs/2011.08253v2)). Compared with [[Weighted and Dynamic Quorums]], which give some nodes more votes in one shared system, this keeps one acceptor set but lets each observer judge it differently.

## ***Where It Is Now***
---
*As of November 2026, heterogeneous trust runs in two production payment networks, but both have settled on a small, near-symmetric core. The research frontier is making open membership safe and getting asynchronous protocols without assumptions that quietly reduce to symmetric trust.*

**Stellar.**
- The production network is organized around *Tier 1* organizations, which most other nodes include in their quorum sets. Requirements include three geographically dispersed full validators with history archives, 99.9% uptime, SEP-1 and SEP-20 self-verification, and existing Tier 1 orgs choosing to add the newcomer; SDF does not decide alone ([Stellar docs, reviewed May 2026](https://developers.stellar.org/docs/validators/tier-1-orgs)).
- In 2025 SDF set a goal of doubling Tier 1 resilience by growing from 7 to 13 organizations, which roughly doubles fault tolerance from 2 organizations, after Stellar Core 22.1 overlay changes and 22.3 performance work ([SDF](https://stellar.org/blog/developers/decentralization-double-time)).
- In July 2026 MoneyGram, Figure Markets and Range announced they were joining Tier 1, with Range's nodes expected in the Tier 1 quorum configuration by mid-August 2026 ([Range, July 17, 2026](https://range.org/blog/range-is-now-a-tier-1-validator-on-stellar); [SDF press](https://stellar.org/press/moneygram-figure-markets-and-range-to-help-secure-the-stellar-network-by-joining-as-tier-1-validators)). Neither source states the resulting total.
- Safety over liveness remains the explicit design choice: Mazières argues a double-spend is far worse than a halt, so operators should pick large slices ([2019](https://www.scs.stanford.edu/~dm/blog/safety-vs-liveness.html)). The 2019 halt played out exactly that way: no fork, 67 minutes of no ledgers ([SDF](https://stellar.org/blog/developers/may-15th-network-halt)). A misconfiguration soon after let some nodes diverge; it was contained with no conflicting transactions ([Lokhava et al.](https://ilyasergey.net/CS6213/_static/papers/stellar.pdf)).
- For scale, the 2019 SOSP paper reported 126 active full nodes (66 signing votes), about 17 de facto tier-one validators, a 5-second ledger target and a mean consensus time of 1,061 ms; those are 2019 figures, not current ones.

**XRP Ledger.**
- Each server still picks a UNL, but the XRPL Foundation and Ripple each publish a recommended list, usually near-identical, which together form the *default UNL*; the docs now cite the 90% worst-case overlap requirement ([xrpl.org](https://xrpl.org/docs/concepts/consensus-protocol/unl)).
- In September 2025 stewardship moved to a new XRPL Foundation, which publishes the default UNL from a new URL and key; operators had to update `validators.txt` ([XRPL blog, Sept 18, 2025](https://xrpl.org/blog/2025/default-unl-migration)).

**Research (2025 to 2026).**
- **Practical consensus with the right conditions.** Satrapy (Distributed Computing, May 2026) gives finite-state consensus under intersection plus strong availability.
- **DAG-based and asynchronous.** Amores-Sesar, Cachin, Villacis and Zanolini found that plugging asymmetric quorums into DAG-Rider's gather primitive is unsound, and built the first asymmetric common-core protocol, giving randomized asynchronous DAG consensus with expected constant rounds ([arXiv, May 2025](https://arxiv.org/abs/2505.17891v1)). See [[Leaderless Consensus]] and the planned [[Asynchronous Consensus]] note for the symmetric versions.
- **Are guilds really weaker?** Amores-Sesar, Cachin, Kamp and Villacis prove that whenever a guild exists you can derive a symmetric fail-prone system at least as good for everyone, so guild-based protocols are no more general than symmetric ones; they propose depth-based assumptions instead, with reliable broadcast at depth 3 ([OPODIS 2025](https://drops.dagstuhl.de/storage/00lipics/lipics-vol361-opodis2025/LIPIcs.OPODIS.2025.8/LIPIcs.OPODIS.2025.8.pdf)).

## ***Trade-offs & Open Problems***
---
*Heterogeneous trust moves the hard decision from protocol designers to operators, and gives them a safety property they cannot check cheaply and do not fully control.*

| Gain | Cost |
|---|---|
| No central membership list | Safety depends on everyone's combined choices; one careless slice can create a splitting set |
| Subjective trust | Guarantees only for intertwined, wise or intact nodes; "naive" correct nodes can be misled |
| Open join | Leave and remove cannot preserve both policy and availability; top tier changes need the top tier |
| Same protocol shape as BFT | Configuration checking is coNP-complete; Stellar relies on exponential-worst-case tools |

- **Convergence to a core.** Both production networks ended up with a small, curated, mostly symmetric core (Stellar Tier 1, the XRP default UNL). Florian et al. argue the top tier is effectively closed to outsiders who lack its cooperation ([2022](https://link.springer.com/article/10.1007/s00446-022-00430-0)); the OPODIS 2025 result suggests that, in theory too, common assumptions collapse to symmetric trust.
- **Safety versus liveness tuning.** Larger slices make forks less likely but halts more likely; the 2019 Stellar halt came from newer validators taking on "too much consensus responsibility too soon" ([SDF](https://stellar.org/blog/developers/may-15th-network-halt)).
- **Leader election.** SCP's federated leader selection succeeds with non-zero probability, but Losa et al. give no bound; fair leader choice when the trust graph is lopsided remains open ([DISC 2019](https://core.ac.uk/download/231819233.pdf)).
- **Optimal guarantees.** Every intact set is a consensus cluster, but not the reverse; whether consensus clusters are the largest sets that can be served is conjectured, not proved.
- **Evaluation gap.** The newest protocols (Satrapy, asymmetric DAG consensus, reconfigurable systems) come with proofs, not benchmarks at network scale. Compare [[Wide-Area Consensus]], where deployed systems publish latency numbers.
- **Verification.** The static theory is mechanized: Losa's Isabelle/HOL *Stellar Quorum Systems* entry (Archive of Formal Proofs, Feb 2026 version) proves cluster unions, blocking-set facts and the cascade theorem for intact sets ([AFP](https://isa-afp.org/browser_info/current/AFP/Stellar_Quorums/document.pdf)). End-to-end verified heterogeneous protocols are still rare; see [[Formal Methods in Practice]].

## ***Resources***
---
*Start with Mazières's simplified SCP post for intuition, then Losa et al. for the clean model, then Satrapy for the sufficient conditions.*

- [Simplified SCP](https://www.scs.stanford.edu/~dm/blog/simplified-scp.html) (Mazières, Losa, Gafni, 2019): readable SCP walkthrough with slices, intact sets and federated voting.
- [Fast and Secure Global Payments with Stellar](https://ilyasergey.net/CS6213/_static/papers/stellar.pdf) (Lokhava et al., SOSP 2019): SCP in production, quorum configuration by organization, the intersection checker.
- [The Stellar Consensus Protocol, IETF draft 05](https://datatracker.ietf.org/doc/html/draft-mazieres-dinrg-scp-05) (Barry, Losa, Mazières, McCaleb, Polu, 2018): wire format, quorum set structure, phases.
- [Stellar Consensus by Instantiation](https://core.ac.uk/download/231819233.pdf) (Losa, Gafni, Mazières, DISC 2019): personal Byzantine quorum systems and consensus clusters.
- [Federated Byzantine Quorum Systems](https://arxiv.org/pdf/1811.03642) (García-Pérez, Gotsman, 2018): FBAS as dissemination quorum systems; Stellar broadcast versus Bracha.
- [Complexity of the quorum intersection property of the FBAS](https://arxiv.org/pdf/1902.06493) (Lachowski, 2019): NP-completeness.
- [The Sum of Its Parts](https://link.springer.com/article/10.1007/s00446-022-00430-0) (Florian et al., Distributed Computing 2022) and [arXiv version](https://arxiv.org/pdf/2002.08101v4): blocking and splitting sets, Stellar's real top tier.
- [Asymmetric Distributed Trust](https://arxiv.org/pdf/1906.09314v2) (Alpos, Cachin, Tackmann, Zanolini): asymmetric quorums, B3, wise processes, guilds.
- [Heterogeneous Paxos](https://arxiv.org/abs/2011.08253v2) (Sheff et al., OPODIS 2020): heterogeneous learners.
- [Quorum Subsumption for Heterogeneous Quorum Systems](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2023.28) (Li, Chan, Lesani, DISC 2023) and [Satrapy](https://mohsenlesani.github.io/companion/dc26/DC26.pdf) (Distributed Computing 2026).
- [Open Heterogeneous Quorum Systems](https://arxiv.org/abs/2304.02156v1) and [Reconfigurable Heterogeneous Quorum Systems](https://drops.dagstuhl.de/storage/00lipics/lipics-vol319-disc2024/LIPIcs.DISC.2024.52/LIPIcs.DISC.2024.52.pdf) (Li, Lesani, DISC 2024).
- [DAG-based Consensus with Asymmetric Trust](https://arxiv.org/abs/2505.17891v1) (2025) and [Weaker Assumptions for Asymmetric Trust](https://drops.dagstuhl.de/storage/00lipics/lipics-vol361-opodis2025/LIPIcs.OPODIS.2025.8/LIPIcs.OPODIS.2025.8.pdf) (OPODIS 2025).
- [Stellar Quorum Systems](https://isa-afp.org/browser_info/current/AFP/Stellar_Quorums/document.pdf) (Losa, Archive of Formal Proofs): Isabelle/HOL proofs of the static theory.
- [Analysis of the XRP Ledger Consensus Protocol](https://arxiv.org/pdf/1802.07242) (Chase, MacBrough, 2018) and [XRPL UNL docs](https://xrpl.org/docs/concepts/consensus-protocol/unl).
- Stellar operations: [configuring validators](https://developers.stellar.org/docs/validators/admin-guide/configuring), [Tier 1 orgs](https://developers.stellar.org/docs/validators/tier-1-orgs), [why quorums matter](https://stellar.org/blog/developers/why-quorums-matter-and-how-stellar-approaches-them), [May 15 halt](https://stellar.org/blog/developers/may-15th-network-halt), [decentralization double time](https://stellar.org/blog/developers/decentralization-double-time), [safety vs. liveness](https://www.scs.stanford.edu/~dm/blog/safety-vs-liveness.html).

## ***Related Notes***
---
*The symmetric versions of every idea here, and the other ways to break "one node, one vote".*

- [[Byzantine Fault Tolerance]] — the $3f + 1$ threshold model this generalizes; Bracha broadcast and PBFT.
- [[Reliable Broadcast]] — Bracha's echo/ready broadcast, the symmetric original of federated voting.
- [[Flexible Quorums]] — which quorums must intersect, in the crash-fault setting.
- [[Weighted and Dynamic Quorums]] — unequal votes inside one shared system, including stake weights.
- [[Proof-of-Stake Consensus]] — the other answer to open membership: weight votes by stake.
- [[Paxos]] and [[Raft]] — the ballot structure SCP's prepare and commit phases mirror.
- [[Reconfiguration]] — membership change when everyone shares one configuration.
- [[Wide-Area Consensus]] — consensus across independent sites and regions.
- [[Leaderless Consensus]] and [[Asynchronous Consensus]] — DAG-based and randomized protocols that asymmetric trust is now being grafted onto.
- [[Failure Models]] — partial synchrony and Byzantine faults.
- [[Formal Methods in Practice]] — verifying quorum properties and protocols.
- [[Gossip and Membership]] — how nodes learn who else exists.
- [[Hybrid Fault Models]] — Another relaxation of the single threshold: separate budgets per fault kind instead of per-node trust choices
