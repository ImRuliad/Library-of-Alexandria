---
aliases:
  - SSLE
  - Single Secret Leader Election
  - Whisk
  - Homomorphic Sortition
  - Sassafras
  - Cryptographic Sortition
  - SnSLE
tags:
  - distributed-systems
  - frontier
  - cryptography
  - consensus
  - blockchain
  - denial-of-service
status: complete
sources:
  - https://eprint.iacr.org/2020/025
  - https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763
  - https://eips.ethereum.org/EIPS/eip-7441
  - https://ethereum.github.io/consensus-specs/specs/_features/eip7441/beacon-chain
  - https://ethereum.org/roadmap/secret-leader-election/
  - https://vitalik.eth.limo/general/2024/10/14/futures1.html
  - https://arxiv.org/abs/2206.11519v1
  - https://eprint.iacr.org/2023/113
  - https://arxiv.org/html/2509.24955v1
  - https://ceur-ws.org/Vol-4353/paper7.pdf
  - https://people.csail.mit.edu/dtl/pdf/gilad-algorand.pdf
  - https://eprint.iacr.org/2017/573
  - https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html
  - https://iacr.org/archive/pkc2023/13940024/13940024.pdf
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2023.26
  - https://crypto.ethereum.org/blog/pq-ssle
  - https://eprint.iacr.org/2025/122
  - https://www.usenix.org/conference/usenixsecurity25/presentation/wang-yunhao
  - https://eprint.iacr.org/2026/1619
  - https://eprint.iacr.org/2026/2809
  - https://eips.ethereum.org/EIPS/eip-7998
  - https://ethresear.ch/t/vrfs-and-single-secret-leader-election/22787
  - https://eips.ethereum.org/EIPS/eip-7917
  - https://eips.ethereum.org/EIPS/eip-7607
  - https://eips.ethereum.org/EIPS/eip-8449
  - https://eips.ethereum.org/EIPS/eip-8321
  - https://ethresear.ch/t/randao-breaks-at-l-a-post-quantum-vrf-for-ethereum/24906
  - https://arxiv.org/abs/2409.04366v2
  - https://www.usenix.org/conference/usenixsecurity25/presentation/heimbach
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an Election Must Guarantee|What an Election Must Guarantee]]
    - [[#Single vs Non-Single|Single vs Non-Single]]
    - [[#Where the Anonymity Comes From|Where the Anonymity Comes From]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#VRF Sortition: Algorand and Praos|VRF Sortition: Algorand and Praos]]
    - [[#The BEHG Constructions|The BEHG Constructions]]
    - [[#Whisk: Shuffled Trackers|Whisk: Shuffled Trackers]]
    - [[#Sassafras: Ring-VRF Tickets|Sassafras: Ring-VRF Tickets]]
    - [[#Homomorphic Sortition and FHE Elections|Homomorphic Sortition and FHE Elections]]
    - [[#Post-Quantum Options|Post-Quantum Options]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A leader-based protocol that announces its schedule in advance hands attackers a list of whom to knock offline and when. Secret leader election picks the leader at random but lets only the winner know it won, until it proves so by publishing its block. The ideas are old and work in production as non-single VRF lotteries; electing exactly one hidden leader is still too complex for Ethereum, which in late 2026 publishes its schedule further ahead than ever.*

- **The goal (SSLE):** each slot has exactly one leader, nobody but the leader knows who it is until it reveals itself, and the reveal can be checked by everyone ([Boneh, Eskandarian, Hanzlik, Greco, 2020](https://eprint.iacr.org/2020/025)).
- **The cheap relative:** a VRF lottery where each validator privately checks whether it won. Algorand and Ouroboros Praos work this way; it hides the leader but can produce zero or several leaders per slot ([Algorand, SOSP 2017](https://people.csail.mit.edu/dtl/pdf/gilad-algorand.pdf); [Praos](https://eprint.iacr.org/2017/573)).
- **Ethereum's candidate, Whisk:** blinded "trackers" shuffled by a day's worth of proposers, with zero-knowledge shuffle proofs. Specified as [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441) (2023), now marked Stagnant.
- **Why it stalled:** hundreds of lines of spec and new cryptographic assumptions, plus no post-quantum version ([Buterin, Oct 2024](https://vitalik.eth.limo/general/2024/10/14/futures1.html)); a 2025 to 2026 simulation study also found Whisk's public candidate set lets an attacker with about 1.8% of validators match today's targeted-DoS damage ([Burianová et al., ETHReS 2026](https://ceur-ws.org/Vol-4353/paper7.pdf)).
- **Post-quantum work:** lattice and threshold-FHE elections ([Qelect](https://eprint.iacr.org/2025/122), USENIX Security 2025; [Relect](https://eprint.iacr.org/2026/1619), CCS 2026) now run in seconds for up to 2,048 parties, still orders of magnitude slower than the DDH schemes.

## ***The Problem***

---

*In a rotating-leader protocol the leader is a single point of failure for one slot. If its identity and network address are known in advance, a cheap, short DoS attack can skip it, and repeated attacks can censor chosen validators or steal their rewards.*

Most [[Proof-of-Stake Consensus]] protocols, and many classic [[Byzantine Fault Tolerance]] protocols, rotate a leader that proposes the next block. The schedule is usually derived from shared randomness (on Ethereum, [[Verifiable Delay Functions and Randomness Beacons|RANDAO]]) so anyone can compute it. That is convenient for clients, builders and [[Gossip and Membership|gossip]] layers, and also for attackers.

The attack Ethereum worries about ([ethereum.org](https://ethereum.org/roadmap/secret-leader-election/); [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)):

1. Map validator keys to IP addresses. This is practical: four listening nodes over three days deanonymized more than 15% of Ethereum validators from attestation traffic ([Heimbach et al., USENIX Security 2025](https://arxiv.org/abs/2409.04366v2); how it works in [[Validator Network Anonymity#How Validators Get Located|Validator Network Anonymity]]).
2. Read the public schedule (the next two epochs, about 12.8 minutes, on Ethereum since [EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)).
3. Flood each upcoming proposer for the few seconds around its slot. The slot is missed; the next proposer (perhaps the attacker) collects the extra fees and MEV of two slots.

| What the attacker gets | Why it matters |
|---|---|
| Missed slots | Throughput loss; [[Fair Ordering|ordering]] power moves to the next proposer |
| Rewards from the skipped slot | Profit motive, so the attack pays for itself |
| Targeted censorship | Persistently skip chosen validators (e.g. ones that include certain transactions) |
| Centralization pressure | Home validators with one IP suffer most; institutions with sentry nodes and DDoS protection suffer least ([ethereum.org](https://ethereum.org/roadmap/secret-leader-election/)) |

The same issue shows up wherever a leader's term is short and predictable. Long-lived leaders in [[Raft]] or [[Paxos]] inside a datacenter face it less, because the network is private and failover is the defence. Permissionless networks have neither.

## ***Foundations***

---

*Three ideas carry the whole topic: what "secret" and "single" mean precisely, why the single part is the hard part, and where the anonymity actually comes from (a crowd of candidates, a cryptographic computation, or the network).*

### What an Election Must Guarantee

[Boneh, Eskandarian, Hanzlik and Greco](https://eprint.iacr.org/2020/025) defined SSLE as a protocol with three properties:

| Property | Plain English |
|---|---|
| **Uniqueness** | Exactly one party can produce a valid proof that it won this election |
| **Unpredictability** | No one but the winner can guess the winner better than chance (allowing for the parties the adversary controls) |
| **Fairness** | Each honest registered party wins with equal probability (or in proportion to stake) |

The election also has to keep working when many registered parties are offline, and the winner proves it won only when it chooses to, typically by attaching the proof to its block.

$$
\Pr[\mathcal{A} \text{ guesses winner}] \le \frac{1}{n - c} + \text{negl}
$$

*Reading:* if $c$ of the $n$ registered parties are corrupt (and the winner isn't one of them), the adversary does no better than picking uniformly among the $n-c$ honest ones. *Example:* 1,000 parties, 100 corrupt; a good election leaves the attacker a 1-in-900 guess per slot, so taking out the leader needs flooding all 900 honest parties, not one.

Weaker schemes relax this: Whisk's anonymity set is a public candidate list, not all $n$ parties, and the bound becomes $1/(D - c_D)$ for $D$ candidates of which $c_D$ are corrupt.

### Single vs Non-Single

A VRF lottery (each party privately evaluates $\text{VRF}_{sk}(\text{seed}\,\|\,\text{slot})$ and wins if the output is below a threshold) is secret and simple. The number of winners per slot is random.

$$
\Pr[\text{no leader}] = (1-p)^N \approx e^{-pN}, \qquad \Pr[\ge 2 \text{ leaders}] \approx 1 - e^{-pN}(1 + pN)
$$

*Reading:* with $N$ validators each winning with probability $p$, the number of winners is roughly Poisson with mean $pN$. *Worked example:* ethereum.org's secret non-single leader election (SnSLE) sketch uses $p = 5/N$ so that at least one proposer exists in 99.3% of slots ([ethereum.org](https://ethereum.org/roadmap/secret-leader-election/)); that is $1 - e^{-5} \approx 0.993$. The same formula gives about $1 - 6e^{-5} \approx 96\%$ of slots with two or more eligible proposers (my calculation), each of which may publish a competing block.

Several leaders per slot means competing blocks and more work for the fork-choice rule, and Whisk's authors add that it opens "MEV time-buying attacks" ([EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)). Making it exactly one requires the candidates to be coordinated somehow (shuffled, sorted, or computed under encryption), which is where all the complexity comes from. [Buterin](https://vitalik.eth.limo/general/2024/10/14/futures1.html) puts it the same way: the non-single version is easy; "single" is the hard part.

### Where the Anonymity Comes From

| Source | Idea | Example |
|---|---|---|
| A shuffled crowd | Blind each candidate's identity, shuffle many times, pick a position | Whisk, BEHG's DDH scheme |
| Anonymous credentials | Prove "I am one of the validators" with a ring signature or ring VRF; submit through an anonymity network | Sassafras |
| Encrypted computation | Run the election inside threshold FHE so nobody sees intermediate values | BEHG's TFHE scheme, Homomorphic Sortition, Qelect, Relect |
| The network | Hide the leader's IP rather than its identity (Dandelion, Tor, mixnets, sentry nodes) | Out-of-protocol mitigations; see [[Validator Network Anonymity]] |

The first three hide *who* the leader is. The last hides *where* it is, which is enough against DoS but not against bribery or targeted censorship by other means.

## ***How We Got Here***

---

*Private lotteries came first and stuck; exact single-leader election was formalised in 2020; Ethereum turned it into a concrete spec by 2023 and then let it stall, while academic work moved to post-quantum and private-stake variants.*

- **2017.** [Algorand](https://people.csail.mit.edu/dtl/pdf/gilad-algorand.pdf) (SOSP 2017) introduces *cryptographic sortition*: VRF-based, stake-weighted, private selection of proposers and committee members, so "an adversary does not know which user to target until that user starts participating." [Ouroboros Praos](https://eprint.iacr.org/2017/573) (Eurocrypt 2018) does the same for slot leaders with a VRF secure under malicious key generation.
- **2020.** [Boneh, Eskandarian, Hanzlik, Greco](https://eprint.iacr.org/2020/025) (AFT 2020) name and define SSLE and give three constructions: an obfuscation-based existence proof, a threshold-FHE scheme with circuit depth "as low as 10", and a practical DDH scheme with relaxed security.
- **Jan 2022.** [Whisk](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763) (asn with Drake, Feist, Herold, Khovratovich, Maller, Simkin) adapts the DDH scheme to the beacon chain, with Bayer-Groth-style shuffle proofs (later [Curdleproofs](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763)). The post compares against Polkadot's SASSAFRAS.
- **Jun 2022.** [Homomorphic Sortition](https://arxiv.org/abs/2206.11519v1) (Freitas et al.) gives an asynchronous SSLE with non-expiring registration, built on threshold FHE, and generalises to Secret Leader Permutation.
- **Aug 2022.** EF's [first look at a post-quantum Whisk](https://crypto.ethereum.org/blog/pq-ssle) on isogenies (CSIDH) finds no known isogeny shuffle proof, so only a fraud-proof version works.
- **2023.** [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441) (Sep 2023) specifies Whisk for the beacon chain. [Catalano, Fiore, Giunta](https://iacr.org/archive/pkc2023/13940024/13940024.pdf) (PKC 2023) give a UC-secure pairing-based SSLE. [Boneh, Partap, Rotem](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2023.26) (AFT 2023) give lattice-based SSLE from re-randomizable commitments. Polkadot's [Sassafras RFC-0026](https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html) starts (Sep 2023).
- **Oct 2024.** [Buterin](https://vitalik.eth.limo/general/2024/10/14/futures1.html): SSLE implementations "add hundreds of lines of spec code, and introduce new assumptions in complicated cryptography"; quantum-resistant SSLE is "an open problem".
- **2025.** [Qelect](https://eprint.iacr.org/2025/122) (USENIX Security 2025) makes lattice SSLE practical. [EIP-7917](https://eips.ethereum.org/EIPS/eip-7917) puts the proposer lookahead in state and ships in Fusaka on Dec 3, 2025 ([EIP-7607](https://eips.ethereum.org/EIPS/eip-7607)). [EIP-7998](https://eips.ethereum.org/EIPS/eip-7998) (Aug 2025) proposes making the RANDAO reveal a per-slot VRF. [Burianová et al.](https://arxiv.org/html/2509.24955v1) simulate Whisk and Homomorphic Sortition under DoS (Sep 2025).
- **2026.** [Relect](https://eprint.iacr.org/2026/1619) (CCS 2026) speeds up lattice SSLE and drops trusted setup; [Pastel](https://eprint.iacr.org/2026/2809) (Nov 2026) adds private stake weights. Ethereum's post-quantum work replaces BLS RANDAO reveals ([EIP-8321](https://eips.ethereum.org/EIPS/eip-8321), Jul 2026) without addressing secrecy.

## ***How It Works***

---

*Each design answers the same question differently: how does one party learn privately that it won, while everyone else can later check the claim and nobody else can claim it too?*

### VRF Sortition: Algorand and Praos

Each user $i$ with stake $w_i$ computes $(h, \pi) = \text{VRF}_{sk_i}(\text{seed} \,\|\, \text{role})$. Algorand treats each unit of currency as a sub-user selected with probability $p = \tau / W$ ($W$ = total stake) and reads $h$, scaled into $[0,1)$, against the binomial distribution $B(k; w_i, p)$ to get $j$, the number of the user's sub-users chosen ([Algorand §5.1](https://people.csail.mit.edu/dtl/pdf/gilad-algorand.pdf)). Anyone can check $\pi$ against $i$'s public key and recompute $j$. Splitting stake across pseudonyms doesn't change the expected number of selections.

- **Seed:** derived from VRF outputs in earlier blocks, refreshed every $R$ rounds ($R = 1{,}000$ in the prototype).
- **Proposers:** $\tau_{\text{proposer}} = 26$, which gives "at least one, and no more than 70" proposers with probability about $1 - 10^{-11}$. Among proposers the block with the highest priority (a hash of the VRF output and sub-user index) wins.
- **Why it resists DoS:** committee members speak once and are replaced each step, so by the time an attacker learns who they are, they are no longer needed ("player replaceability").

The cost of being non-single is paid elsewhere: Algorand's BA★ agreement reconciles multiple proposals, and Praos's longest-chain rule tolerates empty and multi-leader slots.

### The BEHG Constructions

[Boneh et al.](https://eprint.iacr.org/2020/025) give three schemes with decreasing security and increasing practicality:

| Construction | Assumption | Status |
|---|---|---|
| Ideal SSLE | Indistinguishability obfuscation | Existence proof only |
| TFHE | Threshold FHE, circuit depth about 10 | Full security; heavy |
| DDH shuffle | Decisional Diffie-Hellman | Relaxed security, lightweight; the basis of Whisk |

The DDH idea: each party publishes a blinded commitment to its secret; commitments get re-randomized and shuffled until nobody can link them to owners; a beacon picks one; only the owner can recognise and open it.

### Whisk: Shuffled Trackers

Whisk ([ethresear.ch, 2022](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763); [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)) runs on BLS12-381.

**Trackers.** Validator Alice holds a long-term secret $k$ and publishes a tracker and a commitment:

$$
\text{tracker} = (rG,\; k\,rG), \qquad \text{com}(k) = kG
$$

Anyone can re-randomize a tracker with a fresh secret $z$: $(rG, krG) \mapsto (z\,rG, z\,krG)$. Under DDH the new pair can't be linked to the old one, but Alice can still recognise it: for any tracker $(A, B)$ she checks whether $kA = B$.

*Worked example (toy numbers, additive group):* Alice's $k = 7$, $r = 3$, so her tracker is $(3G, 21G)$. Shuffler Bob picks $z = 5$ and outputs $(15G, 105G)$. Alice computes $7 \cdot 15G = 105G$: a match, so it is hers. Carol with $k = 4$ gets $4 \cdot 15G = 60G \ne 105G$: not hers. An observer who sees $(3G, 21G)$ go in and $(15G, 105G)$ come out among the other re-randomized trackers in the same shuffle can't tell which output came from which input without solving DDH.

**Opening.** When her slot comes, Alice proves with a DLEQ proof (192 bytes) that the same $k$ links the elected tracker and her registered $\text{com}(k)$. The uniqueness check on $\text{com}(k)$ at registration stops two validators sharing a $k$, and the binding stops Alice selling her slot: a buyer's own $\text{com}$ wouldn't verify ([ethresear.ch](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763)).

**The pipeline.** The 2022 post's numbers carried into the [EIP-7441 consensus spec](https://ethereum.github.io/consensus-specs/specs/_features/eip7441/beacon-chain) mostly unchanged: 16,384 candidate trackers, 8,192 proposer trackers, a 256-epoch (8,192-slot, about one day) shuffling phase, and 124 trackers per shuffle plus 4 Curdleproofs blinders (128 slots in the proof). The spec widens the gap before proposer selection from the post's one epoch to two.

```mermaid
flowchart LR
    A["All validators' trackers"] -->|"RANDAO picks 16,384"| B["Candidate list"]
    B -->|"8,192 slots: each proposer<br/>re-randomizes and permutes 124<br/>+ shuffle proof"| C["Shuffled candidates"]
    C -->|"selection gap: 2 epochs,<br/>then RANDAO picks 8,192"| D["Proposer list<br/>(one tracker per slot)"]
    D -->|"next day's 8,192 slots"| E["Owner opens tracker<br/>with DLEQ proof in its block"]
```

```mermaid
sequenceDiagram
    participant Alice
    participant Bob as Bob (proposer, slot s)
    participant Chain as Beacon chain
    Alice->>Chain: register tracker (rG, krG) and com(k)=kG + DLEQ
    Chain->>Chain: RANDAO samples candidate list (Alice's tracker in it)
    Bob->>Chain: block with 124 trackers re-randomized by z, permuted, + shuffle proof
    Note over Chain: repeated by every proposer for a day
    Chain->>Chain: after the selection gap, RANDAO picks proposer list
    Alice->>Alice: scans list: finds (A,B) with kA = B at slot t
    Alice->>Chain: block at slot t + DLEQ(k: kA=B and kG=com)
    Chain->>Chain: verify DLEQ, accept Alice as slot t's proposer
```

**Costs** (2022 proof-of-concept; the spec caps shuffle proofs at 32 KiB and opening proofs at 1 KiB): shuffle proof about 4,272 bytes, 880 ms to prove on a laptop, 21 ms to verify, with a 4x to 10x speedup expected in production. Each block body grows by about 16.5 KB (12,288 bytes of trackers plus the proof); state grows by about 45.5 MB at 300,000 validators (per-validator state from 139 to 283 bytes) ([ethresear.ch](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763)).

**Anonymity set.** At least the 8,192 candidates not selected as proposers. Validators aren't nodes: under a "20% of nodes run 80% of validators" assumption that set covers about 2,108 nodes on average ([EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)).

**The candidate-list weakness.** The candidate list is public. An attacker who can't find the leader can attack every candidate node instead. Burianová et al. model the gain as an amplification factor $|V|/D$ for $|V|$ validators and $D$ distinct candidates ([ETHReS 2026](https://ceur-ws.org/Vol-4353/paper7.pdf)):

$$
\text{amplification} = \frac{|V|}{D}
$$

*Reading:* an attacker that spreads its budget over all $|V|$ validators today can concentrate it $|V|/D$ times more under Whisk. *Example:* with about one million validators and $D = 16{,}384$ candidates the factor is about 61 (my calculation). Their own mainnet projection puts the attacker that matches today's proposer-aware miss rate at about 1.8% of validators. Candidates are known 27 to 55 hours before their slot, long enough to map them to IP addresses.

**RANDAO grinding.** The two selection points are RANDAO-seeded, so the last revealer before candidate selection can withhold to choose between two lists. In the 2022 analysis a 10% adversary in that position aborts 48% of the time and gains on average 31.5 extra proposals per abort ([ethresear.ch, Appendix B](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763)). See [[Verifiable Delay Functions and Randomness Beacons]] for RANDAO bias in general.

### Sassafras: Ring-VRF Tickets

Polkadot's Sassafras ([RFC-0026](https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html)) avoids shuffling. Each authority generates up to $a$ (attempts) tickets for a future epoch. A ticket's ID is a ring-VRF output with a Bandersnatch ring proof: "one of the authorities made this, and it is valid", without saying which.

$$
\text{ticket valid} \iff \text{id} < T = \frac{r \cdot s}{a \cdot v}
$$

*Reading:* $s$ slots, $v$ authorities, $a$ attempts each, redundancy $r$; on average $a \cdot v \cdot T = r \cdot s$ tickets pass, so there are about $r$ times as many valid tickets as slots. *Example:* $v = 1{,}000$, $a = 3$, $s = 600$, $r = 2$ gives $T = 1200/3000 = 0.4$ and about 1,200 valid tickets for 600 slots; the RFC estimates the chance of fewer than 600 at about $4 \cdot 10^{-13}$.

Valid tickets are sorted on-chain and assigned outside-in (lowest, highest, next lowest, …). The slot owner claims it by sealing its block with a plain (non-ring) VRF signature from its authority key over the same ticket input; verifiers check that the signed output equals the ticket ID stored for that slot, which reveals the owner only at that moment. Tickets are handed to the next epoch's authorities ("relayers") to submit, because submitting directly would leak the sender's IP; the RFC leaves a mixnet to future work (a Substrate mixnet for transaction submission exists; see [[Validator Network Anonymity#Mixnets|mixnets]]). Empty slots fall back to a public, hash-chosen authority. Whisk's authors noted Sassafras's anonymity set is the whole validator set, but that it depends on a network anonymity layer and (in its 2022 proof of concept) a trusted setup ([ethresear.ch](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763)).

### Homomorphic Sortition and FHE Elections

[Homomorphic Sortition](https://eprint.iacr.org/2023/113) runs the whole election under threshold fully homomorphic encryption (ThFHE). It works with arbitrary stake distributions, registration doesn't expire, it runs off-chain after setup, and it is asynchronous, so it suits partially-synchronous consensus. It also outputs a *permutation* of leaders for many rounds at once. In the Burianová simulation it held up best against coordinated DoS (7.8% missed slots versus Whisk's 28.2% in the moderate-budget profile), but per-slot online computation grows with validator count; a linear extrapolation gives about 17 days per 12-second slot at mainnet scale ([ETHReS 2026](https://ceur-ws.org/Vol-4353/paper7.pdf)).

[Catalano, Fiore, Giunta](https://iacr.org/archive/pkc2023/13940024/13940024.pdf) (PKC 2023) take a middle path with pairings and public-key encryption with keyword search: for $2^{14}$ users, about 34.3 KB on-chain per election and 1.57 MB of partial decryptions exchanged off-chain, with a 256-byte claim. Their 100-election simulation needs about 1.8 GB off-chain and 5.9 MB on-chain, versus about 6.2 GB for the shuffle-based scheme.

### Post-Quantum Options

Whisk's security rests on DDH, which a quantum computer breaks ([EF Cryptography Research, 2022](https://crypto.ethereum.org/blog/pq-ssle)). The routes so far:

| Approach | Work | Status |
|---|---|---|
| Isogeny trackers (CSIDH) | [Sanso, 2022](https://crypto.ethereum.org/blog/pq-ssle) | No isogeny shuffle proof; fraud-proof version only |
| Lattice re-randomizable commitments | [Boneh, Partap, Rotem, AFT 2023](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2023.26) | LWE and Ring-LWE; first efficient lattice SSLE |
| Threshold BFV FHE | [Qelect](https://eprint.iacr.org/2025/122), USENIX Security 2025 | Under 10 s local compute for up to 2,048 parties; about 983 KB ciphertexts; trusted setup in the prototype; 2 to 3 orders of magnitude slower than DDH |
| Threshold FHE, custom circuits | [Relect](https://eprint.iacr.org/2026/1619), CCS 2026 | 7 to 48x faster local compute than Qelect, transparent setup, new leader each round |
| Private weights | [Pastel](https://eprint.iacr.org/2026/2809), Nov 2026 | Exactly one leader, hidden stakes, claims both malicious and post-quantum security; no benchmarks in the abstract |
| PQ VRF for RANDAO | [Raghi, May 2026](https://ethresear.ch/t/randao-breaks-at-l-a-post-quantum-vrf-for-ethereum/24906) | Hash-based VRF with 116 KB WHIR proof; a building block for a VRF lottery, not SSLE itself |

### The Designs Side by Side

| | VRF lottery | Whisk | Sassafras | FHE (HS, Qelect, Relect) |
|---|---|---|---|---|
| Exactly one leader | No | Yes | Yes (fallback slots public) | Yes |
| Anonymity set | All stake | Public candidate list (8,192 to 16,384) | All authorities | All parties |
| Hidden from network | No | No | Needs relayers or mixnet | No |
| Per-block cost | One VRF proof | About 16.5 KB + shuffle proof | Ring proofs per ticket | Heavy off-chain compute |
| Post-quantum | Only with a PQ VRF | No (DDH) | No (ring VRF on curves) | Yes (lattice) |
| Deployed | Algorand, Cardano (Praos) | No | RFC approved; deployment left to another RFC | No |

## ***Where It Is Now***

---

*As of December 2026, nobody runs exact single secret leader election in a large production chain. Ethereum publishes its proposer schedule two epochs ahead and is building on that, while research has moved to post-quantum and private-stake schemes.*

- **Ethereum mainnet: the schedule is public, by design.** [EIP-7917](https://eips.ethereum.org/EIPS/eip-7917) (Final) stores the proposer lookahead for the current and next epoch in the beacon state, mainly so [[Based Preconfirmations and Proposer Lookahead|based-preconfirmation]] protocols can rely on it; it shipped in Fusaka on Dec 3, 2025 ([EIP-7607](https://eips.ethereum.org/EIPS/eip-7607)). A draft from Oct 2026, [EIP-8449](https://eips.ethereum.org/EIPS/eip-8449), would pass that schedule to execution clients so they can prepare for upcoming proposals. EIP-7917 notes a future SSLE could reuse the field with encrypted indices.
- **Whisk is parked.** [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441) is marked Stagnant. ethereum.org (updated Jun 24, 2026) lists SSLE and non-single SnSLE as competing proposals still "in the research phase", with no specification or timeline ([ethereum.org](https://ethereum.org/roadmap/secret-leader-election/)).
- **The case against, from inside Ethereum.** Complexity and new assumptions; a quantum-resistant version is open; out-of-protocol (P2P-layer) DoS mitigations may be enough; with [[Execution Tickets and Attester-Proposer Separation|attester-proposer separation]] only consensus blocks would still need it ([Buterin, Oct 2024](https://vitalik.eth.limo/general/2024/10/14/futures1.html)).
- **The empirical study.** Burianová, Perešíni and Homoliak (arXiv Sep 2025; extended abstract at ETHReS 2026, CEUR published Dec 9, 2026) simulate Ethereum with Rust. Against an attacker targeting known leaders, both Whisk and Homomorphic Sortition cut missed blocks from 64% to near zero. Against a budgeted attacker who floods a set of nodes, Whisk misses 28.2% of slots versus 6.2% for today's schedule, because of its public candidate list; persistently censoring a group would take about 1,600 validators under Whisk versus about 90,000 under the status quo or HS ([arXiv](https://arxiv.org/html/2509.24955v1); [ETHReS 2026](https://ceur-ws.org/Vol-4353/paper7.pdf)). Their conclusion: SSLE is a deterrent layer, not a complete defence.
- **Post-quantum Ethereum doesn't include it yet.** [EIP-8321](https://eips.ethereum.org/EIPS/eip-8321) (Draft, Jul 2026) replaces BLS RANDAO reveals with hash-chain reveals that open a per-validator commitment, which identifies the proposer; hiding it would need a set-membership proof ([discussion](https://ethresear.ch/t/randao-breaks-at-l-a-post-quantum-vrf-for-ethereum/24906)). [EIP-7998](https://eips.ethereum.org/EIPS/eip-7998) (Draft) would make the BLS reveal a per-slot VRF that "paves the way" for secret election, but BLS itself retires in the post-quantum plan.
- **Elsewhere.** VRF-lottery chains (Algorand, Ouroboros Praos) keep leaders private by construction. Polkadot's Sassafras RFC is approved; the RFC leaves deployment to a separate RFC, and I couldn't confirm it is live.

## ***Trade-offs & Open Problems***

---

*Secret election trades protocol simplicity and an easy-to-reason-about schedule for DoS resistance. The open questions are whether a small enough anonymity set is worth it, how to make it post-quantum, and whether network-layer privacy makes it unnecessary.*

| Choice | Gains | Costs |
|---|---|---|
| Public schedule | Simple; preconfirmations, builders and tooling can plan; missed slots attributable | Targeted DoS and censorship |
| VRF lottery (non-single) | Simple, private, already deployed | Zero or several leaders; forks and MEV games |
| Shuffle-based SSLE | Exactly one leader; cheap crypto | Public candidate set amplifies DoS; big blocks and state; RANDAO grinding at selection points; not PQ |
| Ring-VRF tickets | Whole-set anonymity | Needs anonymous submission; curve-based |
| FHE-based SSLE | Whole-set anonymity; PQ possible | Seconds to days of compute; threshold-key setup |
| Network anonymity only | No consensus change | Dandelion variants too weak for Ethereum ([EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)); Tor and mixnets add latency ([[Validator Network Anonymity]]) |

Open problems:

- **Protocol features that need a known proposer.** SSLE makes it impossible to penalise missed proposals and blocks designs where the proposer speaks first, such as broadcasting an inclusion list ([Whisk drawbacks](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763)); builders can't pre-register a fee recipient, and explorers can't attribute missed slots ([EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)). [[Based Preconfirmations and Proposer Lookahead|Preconfirmations]] rely on the opposite. How to keep both is open.
- **Sizing the anonymity set against a real attacker.** Burianová et al. argue a public set smaller than the validator set must be sized against a realistic attacker budget; the right size for mainnet, and whether shuffling can stay safe at larger candidate lists, is unresolved ([ETHReS 2026](https://ceur-ws.org/Vol-4353/paper7.pdf); [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)).
- **Post-quantum and practical at once.** Lattice schemes work for thousands of parties in seconds but not for a million validators at 12-second (or shorter) slots; isogeny shuffles lack zero-knowledge proofs.
- **Validators are not nodes.** The protocol hides validators, but the attacker targets IP addresses; when many validators share a node, the effective anonymity set shrinks (8,192 validators to about 2,108 nodes in Whisk's estimate). Validator deanonymization from P2P traffic is already practical ([Heimbach et al.](https://arxiv.org/abs/2409.04366v2)), and a hidden proposer's own earlier attestations can locate its node ([[Validator Network Anonymity#How It Combines With Secret Leader Election|Validator Network Anonymity]]).
- **Grinding at the selection points.** Any SSLE seeded by a biasable beacon inherits its bias; Whisk concentrates it into two moments a day that are worth bribing for. An unbiasable beacon ([[Verifiable Delay Functions and Randomness Beacons]]) would close it.
- **Network layer studies.** Existing simulations omit the P2P layer, so eclipse and timing attacks against hidden leaders haven't been measured ([ETHReS 2026](https://ceur-ws.org/Vol-4353/paper7.pdf)).

## ***Resources***

---

*Start with the BEHG paper for the definitions, the Whisk post for the practical design and its costs, Buterin's 2024 post for why it stalled, and Burianová et al. for the only empirical comparison.*

**Papers**
- [Single Secret Leader Election](https://eprint.iacr.org/2020/025): Boneh, Eskandarian, Hanzlik, Greco, AFT 2020.
- [Algorand: Scaling Byzantine Agreements for Cryptocurrencies](https://people.csail.mit.edu/dtl/pdf/gilad-algorand.pdf): Gilad et al., SOSP 2017.
- [Ouroboros Praos](https://eprint.iacr.org/2017/573): David, Gaži, Kiayias, Russell, Eurocrypt 2018.
- [Homomorphic Sortition](https://eprint.iacr.org/2023/113) ([arXiv](https://arxiv.org/abs/2206.11519v1)): Freitas et al., 2022 to 2023.
- [Efficient and Universally Composable SSLE from Pairings](https://iacr.org/archive/pkc2023/13940024/13940024.pdf): Catalano, Fiore, Giunta, PKC 2023.
- [Post-Quantum SSLE from Publicly Re-Randomizable Commitments](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2023.26): Boneh, Partap, Rotem, AFT 2023.
- [Qelect: Lattice-based SSLE Made Practical](https://eprint.iacr.org/2025/122): Wang, Zhang, [USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/wang-yunhao).
- [Relect](https://eprint.iacr.org/2026/1619): Liang et al., CCS 2026.
- [Pastel: SSLE with Private Weights](https://eprint.iacr.org/2026/2809): Cheon et al., Nov 2026.
- [Secret Leader Election in Ethereum PoS](https://arxiv.org/html/2509.24955v1): Burianová, Perešíni, Homoliak, Sep 2025; [extended abstract](https://ceur-ws.org/Vol-4353/paper7.pdf), ETHReS 2026.
- [Deanonymizing Ethereum Validators](https://arxiv.org/abs/2409.04366v2): Heimbach et al., [USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/heimbach).

**Specs and proposals**
- [Whisk: a practical shuffle-based SSLE protocol for Ethereum](https://ethresear.ch/t/whisk-a-practical-shuffle-based-ssle-protocol-for-ethereum/11763), ethresear.ch, Jan 2022.
- [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441) (Whisk) and its [consensus spec](https://ethereum.github.io/consensus-specs/specs/_features/eip7441/beacon-chain), [EIP-7917](https://eips.ethereum.org/EIPS/eip-7917) (proposer lookahead), [EIP-7607](https://eips.ethereum.org/EIPS/eip-7607) (Fusaka), [EIP-8449](https://eips.ethereum.org/EIPS/eip-8449), [EIP-7998](https://eips.ethereum.org/EIPS/eip-7998), [EIP-8321](https://eips.ethereum.org/EIPS/eip-8321).
- [Sassafras RFC-0026](https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html), Polkadot Fellowship.
- [ethereum.org: secret leader election](https://ethereum.org/roadmap/secret-leader-election/).

**Analysis**
- [Possible futures of the Ethereum protocol, part 1: The Merge](https://vitalik.eth.limo/general/2024/10/14/futures1.html), Buterin, Oct 2024.
- [Towards practical post quantum SSLE, Part 1](https://crypto.ethereum.org/blog/pq-ssle), Sanso, EF Cryptography Research, Aug 2022.
- [VRFs and Single Secret Leader Election](https://ethresear.ch/t/vrfs-and-single-secret-leader-election/22787) and [RANDAO Breaks at L*](https://ethresear.ch/t/randao-breaks-at-l-a-post-quantum-vrf-for-ethereum/24906), ethresear.ch, 2025 to 2026.

## ***Related Notes***

---

*Where the leader schedule comes from, what the leader does, and the network it hides in.*

- [[Proof-of-Stake Consensus]] — the proposer rotation that secret election would hide.
- [[Verifiable Delay Functions and Randomness Beacons]] — RANDAO, its bias, and the beacon every election is seeded from.
- [[Post-Quantum Signature Aggregation]] — the BLS-based private lotteries for aggregators, and the post-quantum migration that SSLE must follow.
- [[Gossipsub and Its Successors]] and [[Gossip and Membership]] — the P2P layer that leaks validator IPs and would carry anonymous tickets.
- [[Byzantine Fault Tolerance]], [[Asynchronous Consensus]] and [[One-Round BFT Finality]] — leader-based protocols whose leaders are DoS targets.
- [[Fair Ordering]] — the ordering power a skipped leader hands to the next one.
- [[Leaderless Consensus]] — avoiding a single leader altogether.
- [[Validator Network Anonymity]] — hiding the leader's IP instead of its identity: the subnet deanonymization attack, Dandelion, Tor-push, mixnets, SPREAD, sentries and DVT.
- [[Based Preconfirmations and Proposer Lookahead]] — why Ethereum's schedule got more public: based rollups, preconfirmations, EIP-7917 and EIP-8449, and how preconfs could live with SSLE.
- [[Execution Tickets and Attester-Proposer Separation]] — if the protocol sells the valuable half of the slot to someone else, there is less reason to attack, or hide, the validator.
- Planned: [[Threshold Cryptography for Consensus]], [[Encrypted Mempools and Threshold Decryption]].
- [[Peer Discovery and Kademlia DHTs]]: how validators find peers, and its [[Peer Discovery and Kademlia DHTs#Eclipse Attacks and Peer Selection|eclipse attacks and peer selection]] section.
- [[Bribery and Commitment Attacks on Consensus]] — why hiding the schedule doesn't stop a bribe that is offered to anyone who can prove a vote.
