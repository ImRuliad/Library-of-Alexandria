---
aliases:
  - Proofs of Storage
  - Proof of Retrievability
  - PoR
  - Provable Data Possession
  - PDP
  - Proof of Replication
  - PoRep
  - Proof of Spacetime
  - Storage Challenges
tags:
  - distributed-systems
  - frontier
  - storage
  - erasure-coding
  - byzantine
  - cryptography
  - blockchain
status: complete
sources:
  - https://eprint.iacr.org/2007/202
  - https://people.eecs.berkeley.edu/~dawnsong/papers/p598-ateniese
  - https://eprint.iacr.org/2007/243
  - https://www.arijuels.com/wp-content/uploads/2013/09/JK07.pdf
  - https://iacr.org/archive/asiacrypt2008/53500093/53500093.pdf
  - https://eprint.iacr.org/2013/796
  - https://filecoin.io/proof-of-replication.pdf
  - https://eprint.iacr.org/2018/678
  - https://spec.filecoin.io/algorithms/sdr/
  - https://spec.filecoin.io/algorithms/pos/post/
  - https://docs.filecoin.io/basics/the-blockchain/proofs
  - https://docs.filecoin.io/provide-storage/architecture/sealing-pipeline
  - https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0092.md
  - https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0090.md
  - https://fil.org/blog/announcing-the-filecoin-nv23-waffle-upgrade-enhancing-filecoins-efficiency-and-security
  - https://filecoin.io/blog/introducing-proof-of-data-possession-pdp-verifiable-hot-storage-on-filecoin
  - https://filecoin.io/blog/filecoin-onchain-cloud-is-live-on-mainnet
  - https://www.filecoin.io/blog/the-2026-filecoin-network-strategy
  - https://cookbook.ar.io/references/specs/ans/ANS-103.html
  - https://www.businesswire.com/news/home/20250127112212/en
  - https://sia.tech/whitepaper.pdf/
  - https://static.storj.io/storjv3.pdf
  - https://docs.wal.app/walrus.pdf
  - https://arxiv.org/html/2505.05370v2
  - https://arxiv.org/html/2505.05370v4
  - https://www.sui.io/blog/celebrating-walrus-one-year-anniversary
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Sampling Catches Big Losses|Sampling Catches Big Losses]]
    - [[#Erasure Coding Turns Most Into All|Erasure Coding Turns Most Into All]]
    - [[#Aggregated Tags, One Short Answer|Aggregated Tags, One Short Answer]]
    - [[#Possession, Retrievability, Replication, Time|Possession, Retrievability, Replication, Time]]
    - [[#Four Ways to Cheat|Four Ways to Cheat]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Sentinels and Compact PoR|Sentinels and Compact PoR]]
    - [[#PDP on Filecoin, Hot Storage|PDP on Filecoin, Hot Storage]]
    - [[#Filecoin PoRep, Sealing a Unique Replica|Filecoin PoRep, Sealing a Unique Replica]]
    - [[#Proof of Spacetime, Proving Every Day|Proof of Spacetime, Proving Every Day]]
    - [[#Racing for Data, Arweave SPoRA|Racing for Data, Arweave SPoRA]]
    - [[#Contract Windows and Audits, Sia and Storj|Contract Windows and Audits, Sia and Storj]]
    - [[#Why Timing-Based Challenges Fail Under Asynchrony|Why Timing-Based Challenges Fail Under Asynchrony]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A proof of storage lets you check that someone still holds your data without downloading it. Every design is the same trick, random spot checks plus a short cryptographic answer, and they differ in what they prove and in what they assume about time.*

- **The core move:** challenge a few random blocks; a server that threw away a fraction $t$ of the data fails at least one check with probability $1 - (1 - t)^c$ after $c$ checks. With 1% missing, 460 checks catch it 99% of the time ([Ateniese et al., CCS 2007](https://people.eecs.berkeley.edu/~dawnsong/papers/p598-ateniese)).
- **PDP vs PoR:** *provable data possession* shows the server holds most blocks; a *proof of retrievability* adds an [[Erasure Coding|erasure code]] so "most blocks" means "the whole file can be rebuilt" ([Juels and Kaliski](https://eprint.iacr.org/2007/243); [Shacham and Waters](https://iacr.org/archive/asiacrypt2008/53500093/53500093.pdf)).
- **PoRep and PoSt:** Filecoin also proves each copy is a *distinct, dedicated* replica (proof of replication) and keeps proving it over time (proof of spacetime: every sector, every 24 hours, in 48 half-hour deadlines) ([Filecoin spec](https://spec.filecoin.io/algorithms/pos/post/)).
- **The timing assumption:** a replica-proof is safe only if rebuilding or fetching the data takes visibly longer than answering honestly. That needs a bound on delays.
- **Asynchrony breaks it:** if the network can delay anyone by any amount, "too slow" means nothing, and a cheater can quietly fetch missing data from honest peers before answering. Walrus's design fixes this by having honest nodes *stop serving* during a challenge, so there is nothing to fetch ([Walrus whitepaper v2.0](https://docs.wal.app/walrus.pdf)); the full argument is in [[Data Availability Sampling#Storage Challenges Without Synchrony|Data Availability Sampling]].
- **Dec 2026:** Filecoin runs both cold (PoRep/PoSt) and hot (PDP, daily proofs, payments that stop when proofs stop) tiers; Walrus stores 477 TB of active data, but its CCS 2026 paper no longer describes the asynchronous challenge, and no source found shows it running.

## ***The Problem***

---

*You pay someone to keep a file you no longer hold. Downloading it to check would defeat the point, and trusting their word fails when they are paid per byte stored.*

A client hands a large file to a storage provider and deletes its local copy. Later it wants to know three things, each harder than the last:

| Question | Name | What a cheater would do |
|---|---|---|
| Do you still have it? | Possession (PDP) | Delete some blocks to save disk |
| Could I get *all* of it back? | Retrievability (PoR) | Delete a little, hoping spot checks miss it |
| Are you spending real, separate disk on *each* copy I paid for? | Replication (PoRep) | Keep one copy and claim three |
| Have you held it the whole time? | Spacetime (PoSt) | Delete it between checks, fetch it back when asked |

The naive answers don't work. Downloading the file costs as much bandwidth as the file. Asking for a hash of the whole file lets the provider keep only the hash. Asking for the hash of a random block works only if the client still knows the right answer, which means keeping the file or a precomputed table of answers that runs out.

Two settings make this matter:

- **Cloud auditing**, where the provider is a company and the worry is silent loss or a cost-cutting operator. This is close to [[Silent Data Corruption]] and scrubbing, except the party you are checking may lie.
- **Decentralized storage networks** (Filecoin, Walrus, Arweave, Sia, Storj), where anonymous nodes are *paid* for storage, so a node gains money by pretending. Here the provider is [[Byzantine Fault Tolerance|Byzantine]], and the network may be slow or adversarial.

Storage proofs are different from [[Data Availability Sampling]]. DAS asks "was this block published, so anyone who wants it could download it now?" and stops caring after a retention window (about 18 days on Ethereum). Storage proofs ask "is this data *still* held, month after month, by the nodes paid to hold it?"

## ***Foundations***

---

*Five ideas carry everything: spot checks catch large losses, erasure codes make small losses harmless, homomorphic tags shrink many checks to one answer, replication proofs need data-dependent slow encoding, and every replication proof leans on time.*

### Sampling Catches Big Losses

If a file has $n$ blocks and the server has lost or corrupted $t$ of them, then checking $c$ blocks chosen at random catches the loss with probability

$$
P_{\text{detect}} \;\approx\; 1 - \left(1 - \frac{t}{n}\right)^{c}
$$

*In plain English:* each random check has a $t/n$ chance of landing on a bad block, and you only miss if every check lands on a good one. The detection rate depends on the *fraction* lost, not on the file size.

*Worked example* (the paper's numbers, [Ateniese et al.](https://people.eecs.berkeley.edu/~dawnsong/papers/p598-ateniese)): $n = 10{,}000$ blocks, $t = 100$ missing (1%).

| Checks $c$ | Miss probability $0.99^c$ | Detect |
|---|---|---|
| 10 | 0.904 | 9.6% |
| 300 | 0.049 | 95.1% |
| 460 | 0.0098 | 99.0% |

So 460 blocks, 4.6% of this file, give 99% confidence, and the same 460 would do for a file of a billion blocks.

The catch: sampling is good at catching *big* losses and bad at catching *small* ones. A server that deletes one block in 10,000 survives 460 checks about 95% of the time. That one block might be the one you need.

### Erasure Coding Turns Most Into All

The fix is to make one lost block harmless. Before upload, the client encodes the file with an [[Erasure Coding|erasure code]] of rate $k/n$, so any $k$ of the $n$ coded blocks rebuild everything. Now the server must delete more than $n - k$ blocks to destroy *any* data, and deleting that many is a big loss that sampling catches.

*Worked example:* a rate-1/2 code doubles the file. To make the file unrecoverable the server must lose more than half the coded blocks, so each check fails with probability above $1/2$, and 20 checks all pass with probability below $0.5^{20} \approx 9.5 \times 10^{-7}$. Losing 1% of the coded blocks is harmless, because the code repairs it.

This is exactly the step from *possession* to *retrievability*. A proof of retrievability is formally a promise that an **extractor**, a program allowed to query the server many times and rewind it, can reconstruct the whole file from any server that passes checks often enough ([Juels and Kaliski](https://www.arijuels.com/wp-content/uploads/2013/09/JK07.pdf); [Shacham and Waters](https://iacr.org/archive/asiacrypt2008/53500093/53500093.pdf)). *In plain English:* if you keep passing my tests, the file is in there and I can get it out.

### Aggregated Tags, One Short Answer

Checking 460 blocks should not mean downloading 460 blocks. The trick is a **homomorphic tag**: before upload, the client attaches a short authenticator to each block, built so that tags of several blocks combine into one tag for their weighted sum. The server answers a challenge with one combined block and one combined tag, both of constant size.

Shacham and Waters' private-verification scheme is the simplest to read ([ASIACRYPT 2008](https://iacr.org/archive/asiacrypt2008/53500093/53500093.pdf)). With a secret key $\alpha$ and a pseudorandom function $f_k$, block $i$ (a number $m_i$ mod a prime $p$) gets the tag

$$
\sigma_i = f_k(i) + \alpha \, m_i \pmod p
$$

A challenge is a set of pairs $(i, \nu_i)$ of block indices and random weights. The server returns

$$
\mu = \sum \nu_i m_i, \qquad \sigma = \sum \nu_i \sigma_i
$$

and the verifier, who knows only $k$ and $\alpha$, accepts if

$$
\sigma \stackrel{?}{=} \sum \nu_i f_k(i) + \alpha \, \mu \pmod p
$$

*In plain English:* the tag is a secret linear function of the block, so a weighted sum of tags is the same secret linear function of the weighted sum of blocks. Without $\alpha$ and $f_k$ the server cannot forge a tag for a sum it doesn't actually have.

*Worked example* (toy numbers, $p = 97$, $\alpha = 5$): blocks $m_1, m_2, m_3 = 10, 20, 30$ and $f_k(1), f_k(2), f_k(3) = 7, 11, 13$ give tags $\sigma_1 = 57$, $\sigma_2 = 111 \bmod 97 = 14$, $\sigma_3 = 163 \bmod 97 = 66$. Challenge blocks 1 and 3 with weights 2 and 3:

- Server: $\mu = 2 \cdot 10 + 3 \cdot 30 = 110 \equiv 13$, and $\sigma = 2 \cdot 57 + 3 \cdot 66 = 312 \equiv 21$.
- Verifier: $2 \cdot 7 + 3 \cdot 13 + 5 \cdot 13 = 118 \equiv 21$. Match, accept.

The response is two numbers however many blocks were challenged. The public-verification version swaps the secret linear function for BLS signatures, so *anyone* can check a proof with a public key; at 80-bit security its response is 40 bytes ([Shacham and Waters](https://iacr.org/archive/asiacrypt2008/53500093/53500093.pdf)). The original PDP did the same with RSA, with a response of about 148 bytes regardless of file size ([Ateniese et al.](https://people.eecs.berkeley.edu/~dawnsong/papers/p598-ateniese)).

### Possession, Retrievability, Replication, Time

PDP and PoR prove the data is *somewhere the server can reach in time*. They don't prove *how many* copies exist or that the server spent its own disk. Three servers could share one copy and all pass.

A **proof of replication** closes that gap by making each copy different. The provider encodes the data with a key derived from its own identity, using an encoding that is deliberately *slow and sequential*, and is then challenged on the encoded replica, not on the raw data ([Benet, Dalrymple and Greco, 2017](https://filecoin.io/proof-of-replication.pdf)). Two replicas of the same file under two identities share nothing, so storing two costs two disks.

This makes a PoRep a cousin of a **proof of space** ([Dziembowski et al., CRYPTO 2015](https://eprint.iacr.org/2013/796); see [[Proofs of Space and Depth-Robust Graphs]]): it proves disk is dedicated, but the disk holds useful data. Fisch's formal treatment draws the hard line: a PoRep can prove possession unconditionally, but it "fundamentally cannot guarantee that the data is stored redundantly" by cryptography alone, so it must rely on *either* rational time/space trade-offs (cheating is not worth it) *or* timing bounds on how fast the prover answers ([Fisch, ePrint 2018/678](https://eprint.iacr.org/2018/678)). That sentence is the root of this note's last section.

A **proof of spacetime** is a proof of replication repeated on a schedule, so the provider has to hold the replica *continuously*, not just at sign-up.

### Four Ways to Cheat

The 2017 PoRep report names three attacks, and a fourth falls out of them ([Benet et al.](https://filecoin.io/proof-of-replication.pdf)):

| Attack | What the cheater does | What stops it |
|---|---|---|
| Lazy deletion | Throws away some blocks | Random sampling plus erasure coding |
| Sybil | Runs $n$ identities that share one copy and claim $n$ | Identity-bound encoding, so each identity's replica differs |
| Outsourcing | Holds nothing; on a challenge, quickly fetches the data from another provider | Answer must come faster than a fetch, *or* nobody serves the data during a challenge |
| Generation | Picks data it can regenerate (say, all zeros), deletes it, rebuilds on demand | Seal is slow, so regenerating misses the deadline |

The last two are the ones that need time. The report spells out the test: an honest answer takes $T_{\text{honest}} = \text{RTT} + T_{\text{prove}}$, an answer that has to re-encode first takes $T_{\text{attack}} = \text{RTT} + T_{\text{prove}} + T_{\text{encode}}$, and the verifier rejects anything slower than a threshold between them. The design target was a seal 10x to 100x slower than an honest answer ([Benet et al.](https://filecoin.io/proof-of-replication.pdf)).

## ***How We Got Here***

---

*The cryptography was settled by 2008 for honest-but-curious clouds. Decentralized storage turned the server into a paid adversary and added replication and time, and the newest work removes the time assumption.*

```mermaid
timeline
    title Proofs of storage
    2007 : PDP, homomorphic tags (CCS)
         : PoR with sentinels (Juels, Kaliski)
    2008 : Compact PoR, public verification (Shacham, Waters)
    2014 : Sia storage proofs in contracts
    2015 : Proofs of space (CRYPTO)
    2017 : Proof of Replication report (Protocol Labs)
    2018 : PoReps formalized (Fisch)
         : Storj v3 moves to erasure-share audits
    2024 : Filecoin NI-PoRep live (August 6)
    2025 : Arweave 2.9 new packing (January)
         : Walrus mainnet (March), async challenges in whitepaper (April)
         : PDP live on Filecoin (May 1)
    2026 : Filecoin Onchain Cloud mainnet (March 26)
         : Walrus CCS paper drops the challenge section
```

- **2007, two papers at once.** Ateniese et al. introduced *provable data possession*: random sampling plus RSA-based homomorphic tags, so the client keeps constant metadata and the server sends a constant-size proof; they found cost bounded by disk I/O, not cryptography ([ePrint 2007/202](https://eprint.iacr.org/2007/202), full version of the CCS 2007 paper). Juels and Kaliski's *proofs of retrievability* encrypted and permuted an erasure-coded file and hid random **sentinel** blocks inside it; checking sentinels catches large deletions, and the code covers small ones ([ePrint 2007/243](https://eprint.iacr.org/2007/243)).
- **2008, compact and unbounded.** Shacham and Waters gave PoRs with stateless verifiers, unlimited audits and short responses, plus a publicly verifiable version, with full proofs ([ASIACRYPT 2008](https://iacr.org/archive/asiacrypt2008/53500093/53500093.pdf)).
- **2014, money enters.** Sia's whitepaper wrote storage proofs into on-chain contracts: miss a proof and the host's collateral goes to an unspendable address ([Vorick and Champine](https://sia.tech/whitepaper.pdf/)).
- **2015 to 2018, space and replication.** [[Proofs of Space and Depth-Robust Graphs|Proofs of space]] made disk a consensus resource ([CRYPTO 2015](https://eprint.iacr.org/2013/796)); Protocol Labs' report named Sybil, outsourcing and generation attacks and leaned on slow sealing ([2017](https://filecoin.io/proof-of-replication.pdf)); Fisch proved the trade-off between rational and timing-based security ([2018](https://eprint.iacr.org/2018/678)).
- **2024 to 2026, production shapes.** Filecoin made sealing non-interactive (NI-PoRep, network version 23, August 6, 2024) ([Filecoin Foundation](https://fil.org/blog/announcing-the-filecoin-nv23-waffle-upgrade-enhancing-filecoins-efficiency-and-security)), added PDP for hot data in May 2025 ([Filecoin](https://filecoin.io/blog/introducing-proof-of-data-possession-pdp-verifiable-hot-storage-on-filecoin)), and wrapped it in a paid service in March 2026. Walrus published the first storage challenge that assumes nothing about network timing ([whitepaper v2.0, April 11, 2025](https://docs.wal.app/walrus.pdf)).

## ***How It Works***

---

*Production systems pick a point on two axes: what is proven (possession, retrievability, a unique replica) and what keeps a cheater from fetching or rebuilding in time (a deadline, a race, or honest nodes going silent).*

### Sentinels and Compact PoR

**Sentinels** ([Juels and Kaliski](https://www.arijuels.com/wp-content/uploads/2013/09/JK07.pdf)):

1. Split the file into chunks and erasure-code each chunk.
2. Encrypt every block and shuffle them with a pseudorandom permutation, so the server can't tell data from check values.
3. Insert random **sentinel** blocks at secret positions; keep only the key, since positions and values can be regenerated from it.
4. To audit, ask for $q$ sentinel positions and compare.

The cost is a budget: each sentinel can be revealed only once. The paper's example uses 1,000,000 sentinels and 1,000 per challenge, so about 1,000 audits, with roughly 15% total expansion (same source).

**Compact PoR** removes the budget. Tags like the ones in [[#Aggregated Tags, One Short Answer|Foundations]] can be checked forever because the challenge weights are fresh each time, and blocks split into $s$ sectors trade a $(1 + 1/s)$ storage overhead against a response $(1 + s)$ tags long ([Shacham and Waters](https://iacr.org/archive/asiacrypt2008/53500093/53500093.pdf)).

### PDP on Filecoin, Hot Storage

Filecoin's PDP, built by the FilOz team and live on mainnet since May 1, 2025, is the plain possession check applied to data kept *unsealed*, ready to serve ([Filecoin, May 2025](https://filecoin.io/blog/introducing-proof-of-data-possession-pdp-verifiable-hot-storage-on-filecoin)):

- The provider keeps the raw bytes; no sealing, no unsealing, sub-second reads.
- Smart contracts issue random sampling challenges on a schedule; each challenge costs 160 bytes of proof, whatever the dataset size.
- Hashing is SHA2, the same as Filecoin's piece commitments, so content identifiers stay consistent, and no special hardware is needed.

What it gives up is replication: PDP shows *a* copy is held, not that it is a distinct dedicated copy. Filecoin Onchain Cloud gets redundancy the old way, by storing two copies with independent providers by default ([Filecoin, March 2026](https://filecoin.io/blog/filecoin-onchain-cloud-is-live-on-mainnet)).

### Filecoin PoRep, Sealing a Unique Replica

Filecoin's proof of replication is **Stacked DRG (SDR)** ([spec](https://spec.filecoin.io/algorithms/sdr/)):

1. **Prepare.** Split a 32 GiB or 64 GiB sector into 256-bit slices and build a Merkle tree, root **CommD**.
2. **Label layer by layer.** Each node's label is a hash of the *ReplicaID* (tied to the provider and sector), the layer, the node index and the labels of its parents: parents in the same layer from a [[Proofs of Space and Depth-Robust Graphs#Depth-Robust Graphs|depth-robust graph]], and parents in the layer below through an expander graph. The spec states the goal as "a sequential and regeneration resistant encoding scheme." Production sectors use 11 layers ([Filecoin docs](https://docs.filecoin.io/provide-storage/architecture/sealing-pipeline)).
3. **Encode.** The last layer's labels are the key: replica node $R_i = D_i + K_i$ in the field. The replica looks random and is unique to this ReplicaID.
4. **Commit.** Hash each column (one node across all layers) into a tree, root **CommC**; hash the replica into **CommR**; post both on-chain.
5. **Prove.** Challenged nodes come with their columns, parent columns and Merkle paths; a SNARK proves the labels were computed correctly.

*Why this is slow on purpose:* each label waits for its parents, so labeling cannot be parallelized within a layer. The PreCommit 1 step runs single-threaded on a CPU with SHA extensions and takes about 3 hours for a 32 GiB sector, with $1 + 11$ sector-sizes of scratch space, 384 GiB ([Filecoin docs](https://docs.filecoin.io/provide-storage/architecture/sealing-pipeline)). That cost is the defense against generation and outsourcing: a provider who deleted the replica would need hours to rebuild it.

**Interactive vs non-interactive.** The original flow waits a *WaitSeed* of 150 epochs (about 75 minutes at 30 seconds per epoch) after PreCommit for on-chain randomness, then answers 180 challenges per layer; the wait closes off consensus attacks that could fake storage ([FIP-0092](https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0092.md)). **NI-PoRep** derives challenges locally from the commitments, which needs far more of them, 2,268 per layer (the 128-bit minimum is 2,253, rounded up to a multiple of 18), but removes the wait and makes outsourced sealing trustless. It is limited to sectors with no client data, and 65 aggregated 32 GiB proofs came to 40,948 bytes in benchmarks (same source). It went live in network version 23 on August 6, 2024 ([Filecoin Foundation](https://fil.org/blog/announcing-the-filecoin-nv23-waffle-upgrade-enhancing-filecoins-efficiency-and-security)).

```mermaid
sequenceDiagram
    participant SP as Storage provider
    participant C as Chain
    SP->>SP: PC1: 11 sequential SDR layers (~3 h, 32 GiB)
    SP->>SP: PC2: column and replica trees (GPU, 10-20 min)
    SP->>C: PreCommit (CommD, CommR)
    Note over SP,C: WaitSeed 150 epochs (~75 min)
    C-->>SP: challenge seed
    SP->>SP: C1/C2: open challenged nodes, SNARK
    SP->>C: ProveCommit
    loop every 24 h, one 30-min deadline per partition
        C-->>SP: WindowPoSt randomness
        SP->>C: proof over up to 2,349 sectors
    end
```

### Proof of Spacetime, Proving Every Day

Sealing proves a replica existed once. **WindowPoSt** proves it keeps existing ([spec](https://spec.filecoin.io/algorithms/pos/post/)):

- Each provider's 24-hour proving period is cut into 48 non-overlapping 30-minute deadlines, and every sector belongs to one.
- Sectors are proved by **partition**, up to 2,349 sectors per proof, with randomness released at a fixed lookback before each deadline opens.
- A missed or invalid proof marks those sectors faulty: part of the pledge collateral is forfeited and the provider's storage power drops ([Filecoin docs](https://docs.filecoin.io/basics/the-blockchain/proofs)).

**WinningPoSt** is the consensus check: a provider elected to make a block must prove storage of a random sector before the epoch ends. Missing it costs only the block reward. The spec gives the reason for the short window directly: it makes it infeasible to seal a replica on demand, so the proof shows a copy existed at challenge time ([spec](https://spec.filecoin.io/algorithms/pos/post/)).

The security of both rests on one inequality:

$$
T_{\text{rebuild}} \;\gg\; T_{\text{deadline}} \;>\; T_{\text{honest proof}} + \Delta_{\text{network}}
$$

*In plain English:* an honest provider with the replica on disk can always answer before the deadline, even with network delay $\Delta$; a provider that deleted it cannot rebuild it in time.

*Worked example:* a provider deletes a 32 GiB replica to free disk. A WindowPoSt deadline opens. Rebuilding needs about 3 hours of PC1, and the deadline closes in 30 minutes, so it misses, takes a fault and loses collateral. Over a day it would need to rebuild every sector once per proving period, 3 hours of sequential work per 32 GiB, which costs more than keeping the disk. The spec's rationale is exactly that: re-sealing for each proof costs more than storing ([spec](https://spec.filecoin.io/algorithms/pos/post/)). Note what the inequality needs: $\Delta_{\text{network}}$ must be *known and bounded*, and much smaller than 30 minutes.

### Racing for Data, Arweave SPoRA

Arweave turns storage into a race rather than an audit ([ANS-103](https://cookbook.ar.io/references/specs/ans/ANS-103.html)). A miner repeatedly picks a nonce, computes a slow hash (RandomX), derives a *recall byte* from it within a search space of 10% of the stored weave, finds the chunk (up to 256 KiB) holding that byte *in local storage*, hashes it with the slow hash, and wins the block if the result beats the difficulty. A miner without the chunk just tries another nonce.

Nobody is ever caught cheating. A miner that fetches chunks remotely simply loses the race, because each attempt waits on a network round trip. The security is rational, not timing-based per challenge: holding more of the data locally gives more attempts per second. The 2.9 release (January 2025) replaced the packing that makes each miner's copy distinct with a cheaper algorithm and a new entropy scheme, RandomXSquared ([Arweave](https://www.businesswire.com/news/home/20250127112212/en)).

### Contract Windows and Audits, Sia and Storj

- **Sia** ([2014 whitepaper](https://sia.tech/whitepaper.pdf/)): a storage contract defines challenge windows. The segment to prove is chosen from $H(\text{contract ID} \,\|\, H(B_{i-1}))$, the block just before the window, and the host posts the segment with its Merkle path on-chain. A missed window sends coins to an unspendable "missed proof" address; too many misses end the contract. The whitepaper recommends long windows so miners cannot censor proofs out of blocks, a timing assumption in the other direction.
- **Storj** ([v3 whitepaper, v3.1 2024](https://static.storj.io/storjv3.pdf)): a central coordinator, the Satellite, audits random stripes of erasure-coded data, and failing nodes are disqualified and lose held funds. Storj dropped its earlier Merkle-based PoR because its challenges and answers "must be pregenerated", so a node could pass most audits by storing only the expected answers. Erasure-coded audits avoid that, because the auditor can check a stripe against the other pieces.

### Why Timing-Based Challenges Fail Under Asynchrony

Every design above uses time somewhere: a deadline (Filecoin), a race (Arweave), a window (Sia). In the **asynchronous** model of [[Failure Models]] and [[Asynchronous Consensus]], the adversary controls message delays, and there is no bound $\Delta$. Then the inequality from the PoSt section has no right-hand side.

Two things go wrong:

1. **You can't punish slowness.** An honest node whose network is being delayed looks exactly like a cheater who is busy fetching. Set a deadline and you punish honest nodes under attack; drop it and you give cheaters as long as they need.
2. **Outsourcing becomes free.** In a decentralized store, the data a cheater deleted is *still held by honest peers*, who serve reads and help nodes recover. Given enough time, the cheater just reads its missing pieces from them and answers correctly. The Walrus whitepaper puts the goal as making sure the adversary "cannot read any missing data from honest nodes and reply to challenges in time", and notes that "current solutions always assume that the network is synchronous" ([Walrus, arXiv v2](https://arxiv.org/html/2505.05370v2)).

Walrus's answer removes the source instead of racing it. When an on-chain "challenge start" event appears, honest nodes **stop serving reads and recovery**. A threshold of $2f+1$ acknowledgments means at least $f+1$ honest nodes have gone silent, so a cheater can collect at most $2f - 1$ of the $2f + 1$ symbols it needs to rebuild a sliver, however long it waits; the inequality and an $f = 1$ walk-through are in [[Data Availability Sampling#Storage Challenges Without Synchrony|Data Availability Sampling]]. The same $2f+1$ quorum logic as in [[Byzantine Fault Tolerance]] does the work that a clock did before.

```mermaid
flowchart TD
    A[Challenge issued] --> B{Can the cheater fetch<br/>missing data from honest nodes?}
    B -- "yes, and delays are bounded" --> C[Deadline must beat the fetch:<br/>Filecoin, Sia, 2017 PoRep]
    B -- "yes, and delays are unbounded" --> D[Cheater waits, fetches, passes:<br/>timing proofs break]
    B -- "no, honest nodes stop serving" --> E[Cheater can never collect 2f+1 symbols:<br/>Walrus asynchronous challenge]
    C --> F[Safe only while network delay << deadline]
```

The price is real (same source):

- **Reads pause** during a challenge, for everything the challenged nodes hold, and are re-enabled only when the challenge ends.
- **Bandwidth:** every node broadcasts its primary slivers for the challenged blobs to every other node. Challenging only a random subset of blobs and symbols cuts this; the paper's example is that a node holding 90% of blobs passes a 640-file challenge with probability below $10^{-30}$.
- **A lighter variant** that keeps most blobs readable during a challenge was planned, trading some security ([whitepaper v2.0](https://docs.wal.app/walrus.pdf)).
- **Proves possession by a quorum, not replication per node.** It catches a node that deleted its slivers; it does not, by itself, stop Sybil identities sharing a disk, which Walrus handles with staking rather than encoding.

A note of caution on status: the CCS 2026 version of the Walrus paper (arXiv v4) no longer contains the challenge protocol or the "first asynchronous storage proof" claim; availability there rests on the on-chain certificate that obliges nodes to keep slivers ([arXiv v4](https://arxiv.org/html/2505.05370v4)). No source found shows challenges running on Walrus mainnet.

### The Designs Side by Side

| | Classic PDP/PoR | Filecoin PoRep + PoSt | Filecoin PDP | Arweave SPoRA | Sia | Walrus (whitepaper) |
|---|---|---|---|---|---|---|
| Proves | Possession / retrievability | Unique replica, held over time | Possession | Fast local access to data | Possession of a segment | Quorum still holds slivers |
| Replica unique per node | No | Yes (SDR seal) | No | Yes (packing) | No | No (staking instead) |
| Verifier | Client (or anyone, public PoR) | Chain, SNARKs | Chain, Merkle proofs | Every miner | Chain | Other storage nodes, chain |
| Time assumption | None for possession | Seal hours $\gg$ 30-min deadline | Proof deadlines | Race, rational | Window length | **None** (honest nodes go silent) |
| Cost of a check | Constant-size response | Heavy seal once, SNARK per partition daily | 160 B per challenge | Built into mining | One Merkle path | Slivers broadcast, reads pause |
| Penalty | Client walks away | Collateral, lost power | Payments stop | Lost block reward | Collateral to burn address | Lost rewards, penalties |

## ***Where It Is Now***

---

*As of December 12, 2026: Filecoin has split proofs into a cold replication tier and a hot possession tier with payments wired to proofs; Walrus runs at petabyte capacity on certificates, with its asynchronous challenge on paper only.*

- **Filecoin Onchain Cloud** went live on mainnet on March 26, 2026: PDP proofs verified on-chain every 24 hours, payments that settle as proofs succeed and halt when they stop, two copies on independent providers by default, and providers removed if their PDP fault rate passes 1% or retrieval success drops below 95%. It launched with 49.41 TiB stored and storage from $2.50 per TiB per month per copy ([Filecoin](https://filecoin.io/blog/filecoin-onchain-cloud-is-live-on-mainnet)). Filecoin's 2026 strategy, from February 19, makes this service a priority but names no new proof systems ([Filecoin](https://www.filecoin.io/blog/the-2026-filecoin-network-strategy)).
- **Filecoin's cold tier** is unchanged in shape: SDR sealing, WindowPoSt and WinningPoSt, with NI-PoRep available for committed-capacity sectors since August 2024 ([FIP-0092](https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0092.md)).
- **Walrus**, in production since March 2025, had 95 storage nodes in 17 countries, 686 TB registered and 477 TB still active, against 4.00 PB of capacity, as of July 29, 2026 ([CCS 2026 version, arXiv v4](https://arxiv.org/html/2505.05370v4)). Its one-year post in March 2026 reported 467 TB ([Sui](https://www.sui.io/blog/celebrating-walrus-one-year-anniversary)). Neither source says the asynchronous challenge is deployed.
- **Arweave** runs the 2.9 packing format introduced in January 2025 ([Arweave](https://www.businesswire.com/news/home/20250127112212/en)).
- **The research line** that matters most here is the one the Walrus whitepaper opened: storage proofs that hold without timing. In the sources read for this note, no other deployed system makes that claim.

## ***Trade-offs & Open Problems***

---

*Every design pays somewhere: in sealing hours, in a trusted clock, in paused reads, or in proving less than you'd like. The deepest gap is that none of them prove the data will actually be served.*

| Choice | Buys | Costs |
|---|---|---|
| Private vs public verification | Private: tiny, fast tags | Only the key holder can audit; public needs pairings or SNARKs |
| Possession vs retrievability | PDP: no expansion | A small loss goes unseen without an erasure code |
| Sealed replica vs raw copy | Sybil and generation resistance | Hours of sequential work per sector; reads need unsealing or a second copy |
| Deadline-based proofs | Simple, cheap checks | Safe only while network delay is far below the deadline |
| Racing (SPoRA) | No audits, no false accusations | Rewards fast miners, not specifically all data; incentive not proof |
| Asynchronous challenge | No timing assumption at all | Reads pause; all-to-all sliver traffic; still not deployed per sources found |

Open problems:

- **Possession is not service.** Every scheme here proves the provider *could* answer; none proves it *will* send you the data when you ask. Filecoin Onchain Cloud measures retrieval success as a separate metric for exactly this reason ([Filecoin](https://filecoin.io/blog/filecoin-onchain-cloud-is-live-on-mainnet)). A provider can pass every proof and still refuse reads.
- **Redundancy without timing.** Fisch shows a replication proof needs either rational assumptions or timing bounds ([ePrint 2018/678](https://eprint.iacr.org/2018/678)). Walrus's asynchronous challenge sidesteps this by proving a *quorum* holds the data, not that each node holds a separate copy. A per-node replication proof under asynchrony is still open.
- **The cost of silence.** Pausing reads to run a challenge trades availability for verifiability. A lighter variant that keeps most data readable was planned but not specified in the sources read here.
- **Dynamic data.** All of the schemes above are for write-once data; files that change need [[Authenticated Data Structures|authenticated data structures]] over the tags, which adds cost (dynamic PDP moves proofs from constant to logarithmic size).
- **Correlated providers.** Two "independent" providers on the same cloud region or the same operator can pass all proofs and fail together; proofs say nothing about [[Failure Models|correlated failure]] (see [[Durability Modeling]]).

## ***Resources***

---

*Start with Ateniese for the sampling math, Shacham–Waters for the clean tag construction, the Filecoin spec for production replication proofs, and the Walrus whitepaper for the asynchronous argument.*

**Papers**

- [Provable Data Possession at Untrusted Stores](https://eprint.iacr.org/2007/202): Ateniese, Burns, Curtmola, Herring, Kissner, Peterson, Song; CCS 2007 ([conference version](https://people.eecs.berkeley.edu/~dawnsong/papers/p598-ateniese)).
- [PORs: Proofs of Retrievability for Large Files](https://eprint.iacr.org/2007/243): Juels, Kaliski, 2007 ([PDF](https://www.arijuels.com/wp-content/uploads/2013/09/JK07.pdf)).
- [Compact Proofs of Retrievability](https://iacr.org/archive/asiacrypt2008/53500093/53500093.pdf): Shacham, Waters, ASIACRYPT 2008.
- [Proofs of Space](https://eprint.iacr.org/2013/796): Dziembowski, Faust, Kolmogorov, Pietrzak, CRYPTO 2015.
- [Proof of Replication](https://filecoin.io/proof-of-replication.pdf): Benet, Dalrymple, Greco (Protocol Labs), technical report, July 2017.
- [PoReps: Proofs of Space on Useful Data](https://eprint.iacr.org/2018/678): Fisch, 2018.
- [Walrus whitepaper v2.0](https://docs.wal.app/walrus.pdf): Mysten Labs, April 2025 (asynchronous storage challenges, section 4.6).
- [Walrus: An Efficient Decentralized Storage Network](https://arxiv.org/html/2505.05370v2): Danezis et al., arXiv v2 (with challenges) and [v4, CCS 2026](https://arxiv.org/html/2505.05370v4) (without).

**Specs and docs**

- [Filecoin spec: Stacked DRG](https://spec.filecoin.io/algorithms/sdr/) and [Proof-of-Spacetime](https://spec.filecoin.io/algorithms/pos/post/).
- [Filecoin docs: proofs](https://docs.filecoin.io/basics/the-blockchain/proofs) and [sealing pipeline](https://docs.filecoin.io/provide-storage/architecture/sealing-pipeline).
- [FIP-0092: Non-Interactive PoRep](https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0092.md) (supersedes [FIP-0090](https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0090.md)).
- [ANS-103: Succinct Proofs of Random Access](https://cookbook.ar.io/references/specs/ans/ANS-103.html), Arweave.
- [Sia whitepaper](https://sia.tech/whitepaper.pdf/), 2014; [Storj v3 whitepaper](https://static.storj.io/storjv3.pdf), v3.1, 2024.

**Announcements**

- [PDP on Filecoin](https://filecoin.io/blog/introducing-proof-of-data-possession-pdp-verifiable-hot-storage-on-filecoin), May 2025; [Filecoin Onchain Cloud on mainnet](https://filecoin.io/blog/filecoin-onchain-cloud-is-live-on-mainnet), March 2026; [nv23 Waffle](https://fil.org/blog/announcing-the-filecoin-nv23-waffle-upgrade-enhancing-filecoins-efficiency-and-security), August 2024.
- [Walrus one year](https://www.sui.io/blog/celebrating-walrus-one-year-anniversary), March 2026; [Arweave 2.9](https://www.businesswire.com/news/home/20250127112212/en), January 2025.

## ***Related Notes***

---

*Storage proofs sit between the coding notes (what is stored), the Byzantine notes (who may lie) and the timing notes (what "too slow" can mean).*

- [[Data Availability Sampling]]: proves publication for a window, not storage; holds the Walrus code and the full $2f-1 < 2f+1$ challenge argument.
- [[Erasure Coding]]: the code that turns possession of most blocks into retrievability of all.
- [[Erasure-Coded Consensus]]: coded fragments inside consensus logs, the same "any $k$ pieces" idea.
- [[Reliable Broadcast]]: verifiable information dispersal, the agreement-side cousin of coded storage.
- [[Byzantine Fault Tolerance]] and [[Proof-of-Stake Consensus]]: the threat model, and stake as the Sybil defense Walrus uses.
- [[Asynchronous Consensus]] and [[Failure Models]]: what the asynchronous model takes away, and why deadlines stop meaning anything.
- [[Silent Data Corruption]] and [[End-to-End Data Integrity]]: checking honest-but-faulty storage, where scrubs replace challenges.
- [[Anti-Entropy and Repair]]: rebuilding lost pieces, the operation Walrus pauses during a challenge.
- [[Object Storage]]: the centralized stores these networks compete with.
- [[Proofs of Space and Depth-Robust Graphs]]: the graph pebbling and stacked depth-robust graphs behind SDR sealing, and Chia's and Spacemesh's use of disk as a consensus resource.
- [[Erasure Code Commitments]]: binding each sampled piece to one codeword (KZG, FRIDA, ZODA), the publication-side counterpart of storage proofs.
- [[Network Coding for Data Availability]]: sampling by coding, a random linear challenge answered with one combination and checked against public homomorphic commitments, the same move as compact PoR.
- [[Authenticated Data Structures]]: Merkle proofs over mutable data, including dynamic PDP's rank-based skip list.
- [[Durability Modeling]] — What durability numbers assume about independent failures, and why correlated providers break them.
- [[Proving Markets and Prover Incentives]]: the same pay-for-proofs pattern applied to succinct computation proofs: who pays, and what happens when proofs stop.
- [[Hardware-Enabled Compute Governance]]: the same challenge idea aimed at GPU memory and compute, to see whether the hardware is free.
- [[Peer Prediction and Truthful Reporting]]: paying checkers for what a storage proof can't show, such as whether a node was reachable.
- Planned: [[Verifiable Information Dispersal]], [[Content-Addressed Storage]], [[Tamper-Evident Logs and Auditing]].
