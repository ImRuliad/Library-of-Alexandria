---
aliases:
  - PQ Signature Aggregation
  - leanXMSS
  - leanSig
  - Hash-Based Multi-Signatures
  - Lattice Multi-Signatures
tags:
  - distributed-systems
  - frontier
  - cryptography
  - post-quantum
  - consensus
  - proof-of-stake
  - blockchain
status: complete
sources:
  - https://eprint.iacr.org/2025/055
  - https://eprint.iacr.org/2025/1332
  - https://notes.ethereum.org/@b-wagn/r1kf3JEbGx
  - https://github.com/leanEthereum/leanSig
  - https://github.com/leanEthereum/leanVM
  - https://registry.projecteleven.com/algorithms/leansig
  - https://ethlabs.org/writings/demystifying-leanvm-part-1.html
  - https://ethlabs.org/writings/pq-orbit.html
  - https://blog.ethereum.org/2026/11/24/pqai-1
  - https://blog.ethereum.org/2026/12/08/pqai-2
  - https://pq.ethereum.org/blog/snark-aggregation/
  - https://eips.ethereum.org/EIPS/eip-8288
  - https://ethresear.ch/t/post-quantum-signature-aggregation-a-folding-approach/23639
  - https://ethresear.ch/t/lattice-based-signature-aggregation/22282
  - https://iacr.org/news/item/22624
  - https://eprint.iacr.org/2022/694
  - https://iacr.org/news/item/22049
  - https://arxiv.org/pdf/2609.24689
  - https://hackmd.io/@goatresearch/H1G2tOCwGx
  - https://eth2book.info/latest/part2/building_blocks/aggregator/
  - https://rfc-editor.org/rfc/rfc8391.html
  - https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003
  - https://eips.ethereum.org/EIPS/eip-8558
  - https://pq.ethereum.org/updates/
  - https://github.com/ethereum/EIPs/pull/12825
  - https://eips.ethereum.org/EIPS/eip-8483
created: 2026-12-12
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What BLS Aggregation Gives Today|What BLS Aggregation Gives Today]]
    - [[#Hash-Based One-Time and Few-Time Signatures|Hash-Based One-Time and Few-Time Signatures]]
    - [[#Synchronized Signatures and Why Statefulness Fits Validators|Synchronized Signatures and Why Statefulness Fits Validators]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#leanXMSS: Target-Sum Winternitz Plus a Merkle Tree|leanXMSS: Target-Sum Winternitz Plus a Merkle Tree]]
    - [[#Aggregation by Proof: leanVM and Recursive STARKs|Aggregation by Proof: leanVM and Recursive STARKs]]
    - [[#The Aggregation Tree and Its Latency Budget|The Aggregation Tree and Its Latency Budget]]
    - [[#Lattice Multi-Signatures and Aggregate Proofs|Lattice Multi-Signatures and Aggregate Proofs]]
    - [[#Folding Instead of Full Recursion|Folding Instead of Full Recursion]]
    - [[#Transaction Signatures: EIP-8288 Mempool Aggregation|Transaction Signatures: EIP-8288 Mempool Aggregation]]
    - [[#No Aggregation at All: Fewer Voters|No Aggregation at All: Fewer Voters]]
    - [[#The Routes Side by Side|The Routes Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*BLS lets a proof-of-stake chain squeeze thousands of validator votes into one 96-byte signature, and a quantum computer would break it. No post-quantum signature aggregates that way, so the replacement is either a hash-based signature whose checks are bundled into a succinct proof, a lattice multi-signature, or simply fewer votes per slot.*

- **The gap:** [[Proof-of-Stake Consensus]] at Ethereum's scale depends on adding BLS signatures together: one aggregate per committee, about 10 KiB of signature data per block in total ([goatresearch survey, Aug 2026](https://hackmd.io/@goatresearch/H1G2tOCwGx)). Post-quantum signatures are 20 to 500 times larger than BLS and have no algebra that lets two of them be added.
- **Ethereum's main route:** sign votes with **leanXMSS**, a hash-based scheme of about 2.2 to 3 KB per signature, and have aggregators prove "I checked these N signatures" with a hash-based zkVM called **leanVM**. On an M4 Max laptop leanVM proves 1,400 leanXMSS signatures in 1.15 s into a 359.5 KiB proof that verifies in 7.4 ms, and merges two proofs in 0.31 s ([leanVM README](https://github.com/leanEthereum/leanVM)).
- **The lattice route:** synchronized multi-signatures (Squirrel, Chipmunk) and Falcon signatures bundled with the LaBRADOR proof system. Chipmunk packs 8,192 signatures into about 136 KB ([Fleischhacker et al.](https://iacr.org/news/item/22049)); Falcon plus LaBRADOR packs 10,000 into 74 KB but takes 2.65 s to verify ([Nevado, Kim, Stopar](https://ethresear.ch/t/lattice-based-signature-aggregation/22282)).
- **The fallback:** don't aggregate. Ethlabs' pq-orbit proposal (December 10, 2026) caps voting at about 8,000 to 16,000 attesters per epoch, so roughly 0.55 MB of raw signatures per slot, to make Ethereum's consensus post-quantum by Q1 2027 without waiting for leanVM ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)).
- **As of December 25, 2026:** nothing is on a mainnet. Ethereum's devnets have run leanXMSS with leanVM aggregation, the Ethereum Foundation has picked Keccak-256 as the hash for its hash-based cryptography and leanVM, and the December 22 consensus call chose PQ Orbit, which doesn't aggregate, as the lead change for the first post-quantum consensus fork, Izar ([pq.ethereum.org](https://pq.ethereum.org/updates/)).

## ***The Problem***

---

*A large validator set means many votes per slot, and every vote needs a signature that someone has to send, check and store. BLS made that cheap by collapsing signatures together; post-quantum signatures are both bigger and impossible to collapse, so the cost lands on bandwidth, block space and finality time.*

**Votes are the load.** Ethereum has about 900,000 active validators ([goatresearch survey](https://hackmd.io/@goatresearch/H1G2tOCwGx)); the leanVM explainer counts "770k+ validators across 8k+ physical nodes" ([Chiang, Nov 30, 2026](https://ethlabs.org/writings/demystifying-leanvm-part-1.html)). Each one votes once per epoch, in a committee (see [[Proof-of-Stake Consensus]]). Finality needs two thirds of all stake, so the chain must collect and count a vote from most of them every 6.4 minutes, and faster finality ([[One-Round BFT Finality]]) means collecting them more often.

**Why size matters.** Drake, Khovratovich, Kudinov and Wagner put it in bandwidth terms: an aggregator for a committee of $2^{12}$ signers, with signatures of 32 KiB and one second of a four-second slot to collect them, needs to receive

$$2^{12} \times 2^{15}\ \text{bytes} = 2^{27}\ \text{bytes} = 2^{30}\ \text{bits in one second} \approx 1\ \text{Gbit/s},$$

far more than a validator's link, and they say signatures below 4 KiB "would significantly soften this requirement" ([eprint 2025/055](https://eprint.iacr.org/2025/055)).

*In plain English:* each signer's signature has to reach the aggregator before it can be counted, so signature size times committee size is a hard floor on the aggregator's download rate.

*Worked example* (this note's arithmetic, with the sizes below). The same $2^{12} = 4{,}096$ signers with 2.4 KiB leanXMSS signatures send about 9.6 MiB, which is about 80 Mbit if it has to arrive in one second: still a lot for a home validator, but no longer a datacenter link. With 96-byte BLS signatures the same committee sends 384 KiB.

**Why it can't just be added up.** BLS aggregation works because signatures live in a group where $\sigma_1 \cdot \sigma_2$ is a valid signature under $pk_1 \cdot pk_2$. The standardized post-quantum signatures have no such operation:

| Scheme | Public key | Signature | Aggregates natively |
|---|---|---|---|
| BLS12-381 (today) | 48 B | 96 B | Yes |
| ML-DSA-44 / 65 (FIPS 204, lattice) | 1,312 / 1,952 B | 2,420 / 3,309 B | No |
| Falcon-512 (FN-DSA, lattice) | 897 B | 666 B | No |
| SLH-DSA-128s / 128f (FIPS 205, hash) | 32 B | 7,856 / 17,088 B | No |
| leanXMSS (hash, stateful) | 32 to 52 B | about 1.2 to 3 KB, by parameter set | No |

Sources: [Lie and Marsh, Table 4](https://arxiv.org/pdf/2609.24689) for the NIST schemes; leanXMSS sizes from the sources in [[#leanXMSS: Target-Sum Winternitz Plus a Merkle Tree|the leanXMSS section]].

A naive swap to ML-DSA-65 would mean about 90 MB of consensus data per slot for about 28,000 votes, by the goatresearch survey's estimate ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). So the question is not which signature to use but how to get many votes counted without shipping every signature.

## ***Foundations***

---

*Three ideas carry the note: what BLS aggregation actually buys a protocol, how hash-based signatures are built from hash chains and Merkle trees, and why a validator that signs once per slot can safely use a "stateful" signature that would be dangerous anywhere else.*

### What BLS Aggregation Gives Today

On Ethereum each committee shares a gossip subnet. About 16 members per committee are chosen as aggregators by a private lottery (each signs the slot number, hashes the signature and checks it modulo `len(committee) // 16`), collect the votes that match their own view, combine them and broadcast one aggregate to a global channel for the next proposer ([eth2book, aggregator](https://eth2book.info/latest/part2/building_blocks/aggregator/)). The properties that a replacement has to match, or explicitly give up:

| Property | What it means for BLS | Why consensus cares |
|---|---|---|
| Constant size | 96 B whatever the number of signers | Block space and gossip load stay flat |
| Non-interactive | Anyone holding signatures can aggregate, no rounds with signers | Aggregators can be untrusted and redundant |
| Incremental | An aggregate plus one late vote is one multiplication | Late votes and overlapping aggregates merge cheaply |
| Cheap verification | Two pairings for a same-message aggregate (plus summing public keys) | Every node verifies every aggregate |
| Accountable | A bitfield says who signed | Rewards, penalties and slashing |

Lie and Marsh's comparison concludes that no current post-quantum scheme matches BLS across all of these ([arXiv 2609.24689](https://arxiv.org/pdf/2609.24689)).

### Hash-Based One-Time and Few-Time Signatures

Hash-based signatures assume only that a hash function is hard to invert and to collide, which is why they are the conservative post-quantum choice. This is the short version for validators; [[Hash-Based One-Time and Few-Time Signatures]] covers the whole family (Lamport, HORS, FORS, LMS, SLH-DSA) and how stateful keys are managed.

- **Hash chains (Winternitz).** The secret key is a set of random starting values. Hashing each one $2^w - 1$ times gives the chain ends, which form the one-time public key. To sign, the message digest is split into $v$ digits $x_1, \dots, x_v$ in base $2^w$, and the signer reveals each chain at position $x_i$. The verifier hashes each revealed value the remaining $2^w - 1 - x_i$ times and checks that it lands on the chain end.
- **Why an encoding is needed.** Anyone who sees position $x_i$ can hash forward to $x_i + 1$, so a forger could sign any message whose digits are all at least as large. The fix is an *incomparable encoding*: no valid codeword may dominate another digit by digit. Classic Winternitz appends a checksum; the *target-sum* variant instead requires that the digits add up to a fixed $T$, and the signer retries with fresh randomness until they do ([eprint 2025/055](https://eprint.iacr.org/2025/055)).
- **Merkle tree (XMSS).** A one-time key can sign once. XMSS generates $2^h$ one-time keys, puts their public keys at the leaves of a Merkle tree, and publishes the root as the long-term public key. A signature is the one-time signature plus the leaf's authentication path. Lamport described the first one-time signature in an October 1979 SRI report and Merkle proposed hash trees in the same period ([Lamport](https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/)), and Buchmann, Dahmen and Hülsing proposed XMSS in 2011 ([RFC 8391](https://rfc-editor.org/rfc/rfc8391.html), May 2018). (The same tree structure is the subject of [[Authenticated Data Structures]].)
- **Stateless variants (SPHINCS+, SLH-DSA).** Replace "use leaf $i$ at step $i$" with "pick a pseudorandom leaf in a huge hypertree", so no state is kept, at the price of much larger signatures.

### Synchronized Signatures and Why Statefulness Fits Validators

A stateful signature must never use the same one-time key twice; the leanSig README states that "each pair of secret key and epoch must not be used twice as input to `sign`" ([leanSig](https://github.com/leanEthereum/leanSig)). In general that is a hazard; RFC 8391 warns that "If a secret key state is used twice, no cryptographic security guarantees remain" ([RFC 8391](https://rfc-editor.org/rfc/rfc8391.html)). A restored backup or a second machine with the same key can sign twice with one leaf and leak enough chain values for a forgery.

Validators are a special case. A validator is supposed to sign at most one vote per slot anyway, and signing twice in a slot is already slashable. Drake et al. build on this: keys are indexed by epoch (slot), and "signing twice per epoch is considered malicious behavior and punished" ([eprint 2025/055](https://eprint.iacr.org/2025/055)). The same *synchronized* model (one signature per time step, aggregation only among signatures for the same step) is what the lattice multi-signatures Squirrel and Chipmunk assume, and the Squirrel authors note that it suits blockchains, where validators are naturally synchronized by the blocks they sign ([eprint 2022/694](https://eprint.iacr.org/2022/694)).

So in this design the slashing rule that protects consensus safety also protects the signature scheme, and the operational rule for validators (never run two copies of a key) is the same rule for both.

**December 2026 change.** Ethereum's specs no longer rely on this. leanVM's proofs don't attest which leaf was used, and duties other than votes also spend leaves, so verifiers now accept any leaf and the signer takes the next one from a counter it must never rewind ([EIPs PR 12825](https://github.com/ethereum/EIPs/pull/12825); [EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)). [[Stateful Signature Key Management for Validators]] covers what that asks of operators.

## ***How We Got Here***

---

*Hash-based signatures are the oldest public-key signatures there are, but blockchains only started designing them for aggregation around 2022. Lattice multi-signatures came first, hash-based signatures plus proof systems won Ethereum's attention in 2025, and in late 2026 the timeline pressure made "don't aggregate yet" a live option.*

```mermaid
timeline
    title Post-quantum signature aggregation for consensus
    1979 : Merkle, one-time signatures and hash trees
    2011 : XMSS, stateful hash-based signatures with a Merkle tree
    2018 : RFC 8391 documents XMSS
    2022 : Squirrel, synchronized lattice multi-signatures (CCS)
    2023 : Chipmunk, 5.6x smaller lattice multi-signatures (CCS)
         : LaBRADOR lattice proof system (CRYPTO)
    2024 : Aggregating Falcon signatures with LaBRADOR
    2025 : Hash-based multi-signatures for post-quantum Ethereum (Jan)
         : Falcon plus LaBRADOR benchmarked for Ethereum (May)
         : LeanSig technical note, target-sum encoding (Jul)
         : Folding vs recursion for aggregation (Dec)
    2026 : pq-devnet-1, XMSS with leanVM aggregation
         : EIP-8288, STARK aggregation of transaction signatures (Jun)
         : Keccak-256 picked as the one hash (Nov)
         : pq-orbit, a first fork without aggregation (Dec)
```

- **2022 to 2024, lattices first.** Fleischhacker, Simkin and Zhang's Squirrel (CCS 2022) gave non-interactive, rogue-key-resistant multi-signatures from SIS in the synchronized setting ([eprint 2022/694](https://eprint.iacr.org/2022/694)). Chipmunk (Fleischhacker, Herold, Simkin, Zhang) made the aggregate 5.6 times smaller ([IACR news, Nov 2023](https://iacr.org/news/item/22049)). Aardal, Aranha, Boudgoust, Kolby and Takahashi showed how to aggregate Falcon, the NIST lattice signature, with the LaBRADOR proof system ([IACR news, Feb 2024](https://iacr.org/news/item/22624)).
- **2025, hash-based multi-signatures.** Drake, Khovratovich, Kudinov and Wagner proposed XMSS variants for Ethereum's consensus, analyzed in the standard model so that the verifier could later be put inside a proof without random-oracle heuristics ([eprint 2025/055](https://eprint.iacr.org/2025/055), CIC 2025). Their July technical note added the encoding that became leanSig ([eprint 2025/1332](https://eprint.iacr.org/2025/1332)). Ethereum researchers benchmarked Falcon plus LaBRADOR against the hash route ([ethresear.ch, May 2025](https://ethresear.ch/t/lattice-based-signature-aggregation/22282)), and Coratger and Setty laid out recursion versus folding ([ethresear.ch, Dec 2025](https://ethresear.ch/t/post-quantum-signature-aggregation-a-folding-approach/23639)).
- **2026, engineering.** The "lean" consensus devnets ran leanXMSS: the goatresearch survey reports a devnet5 interop on May 29, 2026 with 1,024 validators and 8 clients ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)), and pq-devnet-1 "prototyped replacing BLS with hash-based XMSS signatures for validators, and leanVM to aggregate them" ([EF, Dec 8, 2026](https://blog.ethereum.org/2026/12/08/pqai-2)). In the autumn the Ethereum Foundation moved to a near-term "PQAI" (post-quantum and post-AI) target, and in December Ethlabs proposed shipping consensus without aggregation first ([[#Where It Is Now|below]]).

## ***How It Works***

---

*Each subsection is one route to counting many post-quantum votes. The hash route keeps signatures small and simple and moves all the cleverness into a proof system; the lattice route gets small aggregates directly but pays in verification time or bounded use; the no-aggregation route pays in how many validators get to vote.*

### leanXMSS: Target-Sum Winternitz Plus a Merkle Tree

leanXMSS (the "leanSig" implementation) is generalized XMSS with a target-sum Winternitz encoding, a key lifetime of $2^{32}$ epochs, and a hash built from Poseidon over the 31-bit KoalaBear field ([Wagner, parameter note](https://notes.ethereum.org/@b-wagn/r1kf3JEbGx); [Project Eleven registry](https://registry.projecteleven.com/algorithms/leansig)). Benedikt Wagner's parameter note compares two sets:

| Parameter | Conservative | Sub-MTU |
|---|---|---|
| Log lifetime | 32 | 32 |
| Chains (dimension $v$) | 46 | 42 |
| Base $2^w$ | 8 | 8 |
| Target sum $T$ | 200 | 184 |
| Hash output (field elements) | 8 | 4 |
| One-time part | 1.42 KiB | 0.66 KiB |
| Merkle path | 0.97 KiB | 0.48 KiB |
| Proven security, classical / quantum (bits) | 134.68 / 64.18 | 78.29 / 12.70 |

Wagner argues for the conservative set: "we should be conservative about security of a critical part of the protocol" ([note](https://notes.ethereum.org/@b-wagn/r1kf3JEbGx)).

*Worked example: where the bytes go* (this note's arithmetic, assuming field elements are packed at 31 bits). Conservative: 46 chain values of 8 field elements is $46 \times 8 \times 31 / 8 \approx 1{,}426$ bytes, plus 7 field elements of encoding randomness (about 27 bytes), giving about 1,453 bytes, the 1.42 KiB in the table. The Merkle path is 32 levels of 8 field elements, $32 \times 8 \times 31/8 = 992$ bytes, the 0.97 KiB. Total about 2.4 KiB, which matches the leanVM explainer's "2.4KB" ([Chiang](https://ethlabs.org/writings/demystifying-leanvm-part-1.html)). The parameters published in December 2026 are different again: 80 chains, base 4, target sum 160 and 20-byte hashes, for a 2,264-byte signature and a 40-byte public key ([EIP-8483](https://eips.ethereum.org/EIPS/eip-8483)). Older published sizes vary with the parameter set and version: pq-orbit uses "about 2.2 KB" ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)), the goatresearch survey reports about 2,524 bytes on devnet5 and 1,208 bytes on the main branch ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)), and the Project Eleven registry lists 3,072 bytes ([registry](https://registry.projecteleven.com/algorithms/leansig)).

**Why target sum.** Drake et al. give the verifier's worst-case chain hashing as $v(2^w - 1) - \min \sum x_i$ ([eprint 2025/055](https://eprint.iacr.org/2025/055)). With a fixed target, $\sum x_i = T$ always, so verification cost is a constant:

$$\text{chain hashes} = v(2^w - 1) - T.$$

*In plain English:* the signer reveals each chain partway, the verifier finishes the walk, and fixing the total of the signer's positions fixes how much walking is left for the verifier.

*Worked example* (this note's arithmetic). Conservative: $46 \times 7 - 200 = 122$ chain hashes, plus the leaf hash over the 46 chain ends and 32 Merkle hashes. The average digit of a uniform base-8 digest is 3.5, so an unconstrained signature would put the signer's positions at about $46 \times 3.5 = 161$; choosing $T = 200$, above that average, makes the signer walk further and leaves the verifier less. That is the point: the signer signs once, but the verifier runs inside an aggregation proof for every signature, so moving hashing from verifier to signer saves prover time. The cost is that the signer must retry until the digits hit exactly $T$, which Drake et al. bound by choosing the number of retries so the failure probability is at most $2^{-\lambda}$.

**Keys are expensive.** A key covers $2^{32}$ epochs, far more than can be computed up front; the leanSig README notes that key generation is expensive and expects callers to sign epochs in order and call `advance_preparation()` in the background ([leanSig](https://github.com/leanEthereum/leanSig)).

### Aggregation by Proof: leanVM and Recursive STARKs

Instead of combining signatures, an aggregator proves a statement: "for the message $m$ and the public keys marked in this bitfield, I hold valid leanXMSS signatures." A hash-based proof system (a STARK) keeps the whole stack post-quantum, and its verifier needs only hashing.

- **Why a VM.** The leanVM explainer says a custom circuit can be "2x faster or more" than a custom VM, but the team chose a VM for recursion, crypto agility and formal verification; leanVM has "only 5 opcodes and 1 precompile (KECCAK)" ([Chiang](https://ethlabs.org/writings/demystifying-leanvm-part-1.html)).
- **Design.** The leanVM README describes "a minimal hash-based zkVM, for post-quantum Ethereum" with "128-bit ROM (64-bit QROM) soundness" and "no proximity gap conjecture", a 192-bit binary field, and the WHIR polynomial commitment scheme; an earlier design over KoalaBear with Poseidon is kept on a branch ([leanVM](https://github.com/leanEthereum/leanVM)).
- **Measured numbers** (M4 Max MacBook Pro, CPU only, same README):

| Job | Items | Prove | Proof | Verify | Peak memory |
|---|---|---|---|---|---|
| leanXMSS aggregation | 1,400 signatures | 1.15 s | 359.5 KiB | 7.4 ms | 8.6 GiB |
| leanSPHINCS aggregation | 975 signatures | 1.10 s | 330.5 KiB | 7.7 ms | 7.1 GiB |
| Recursion 2 to 1 | two proofs of 900 leanXMSS each | 0.31 s | 216.9 KiB | 9.2 ms | 2.3 GiB |

The README reports about 1,217 leanXMSS signatures per second and about 558,000 Keccak permutations per second; the Ethereum Foundation says leanVM "proves above 500K keccak-f/s on EIP-7870 hardware", which it maps to about 1,000 attestations per second ([EF, PQAI #1](https://blog.ethereum.org/2026/11/24/pqai-1)).

*Worked example: when proving pays* (this note's arithmetic from the table). 1,400 raw signatures at 2.4 KiB are about 3.3 MiB; the proof is 359.5 KiB, about 9 times smaller, and every node checks one 7.4 ms proof instead of 1,400 signatures. Below a certain count a proof costs more than the signatures it replaces: at 2.4 KiB per signature and proofs of 128 to 377 KiB, break-even is roughly 50 to 150 signatures. The goatresearch survey cites about 50 signatures as the break-even against naive multi-signatures ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). Compared with BLS, the proof is still about 3,800 times larger than a 96-byte aggregate.

**Recursion makes it incremental, at a price.** A STARK aggregate cannot absorb one more signature by multiplication the way BLS does. Two aggregates are merged by proving "I verified both proofs", which is the 0.31 s, 217 KiB recursion step above. Duplicate signers across the two inputs must be removed inside the proof (EIP-8288's circuit does exactly that for its dependencies; [EIP-8288](https://eips.ethereum.org/EIPS/eip-8288)).

### The Aggregation Tree and Its Latency Budget

```mermaid
flowchart TB
    subgraph S1["Subnet 1"]
        V1["validators sign vote (leanXMSS)"] --> A1["aggregator: leaf proof"]
    end
    subgraph S2["Subnet 2"]
        V2["validators sign vote"] --> A2["aggregator: leaf proof"]
    end
    subgraph S3["Subnet k"]
        V3["validators sign vote"] --> A3["aggregator: leaf proof"]
    end
    A1 --> M1["merge 2 to 1"]
    A2 --> M1
    A3 --> M2["merge 2 to 1"]
    M1 --> R["root proof + participation bitfield"]
    M2 --> R
    R --> P["proposer includes it in the block"]
```

Leaf aggregators work in parallel, then recursion merges their proofs up a tree, so wall-clock time is one leaf proof plus one merge per tree level. The leanVM explainer gives the shape (1,000 signatures as 10 batches of 100, proved in parallel, combined into one proof) without fixing a topology ([Chiang](https://ethlabs.org/writings/demystifying-leanvm-part-1.html)). The goatresearch survey reports a three-level tree over 5,519 signers producing a 128 KiB root proof in 0.635 s ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). [[Recursive Proof Aggregation]] covers the tree's shape, how overlapping aggregates are counted and how proofs move between nodes.

*Worked example* (this note's arithmetic from the M4 Max numbers, not a protocol design). Take 16,384 votes in a slot spread over 16 subnets of 1,024. Each leaf aggregator proves 1,024 signatures at about 1,200 per second: about 0.85 s. Merging 16 leaf proofs takes $\log_2 16 = 4$ levels at 0.31 s each: about 1.2 s. Total about 2.1 s of proving, plus the network hops between levels. That fits inside a 12-second slot with room for gossip but is tight against a 4-second slot, which is why proving speed and the number of tree levels come up whenever faster slots are discussed. The Ethereum Foundation's 2026 targets, as the goatresearch survey lists them, were 1,000 signatures per second, 200 ms recursion and 256 KB proofs ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)).

### Lattice Multi-Signatures and Aggregate Proofs

Lattices keep some algebra, so they can compress without a general-purpose proof system, but not as cheaply as pairings.

**Synchronized multi-signatures.** Squirrel signs at time step $t$ with a one-time key derived for that step and aggregates signatures on the same message from the same step, under SIS in a polynomial ring with security in the random oracle model ([eprint 2022/694](https://eprint.iacr.org/2022/694)). With $2^{24}$ time steps and up to 4,096 signatures per step:

| | Squirrel | Chipmunk |
|---|---|---|
| Individual signature | 52 KB | (not given in abstract) |
| Aggregate | 771 KB for 4,096 signers | about 136 KB for 8,192 signers, at 112-bit security |
| Sign / verify aggregate | 68 ms / 36 ms | (not given in abstract) |
| State | 112 MB cache for 5 years at one signature per 10 s | Bounded number of messages, like Squirrel |

Sources: [Squirrel](https://eprint.iacr.org/2022/694), [Chipmunk](https://iacr.org/news/item/22049). Lie and Marsh judge Chipmunk "the strongest direct lattice option" for quorum certificates ([arXiv 2609.24689](https://arxiv.org/pdf/2609.24689)). Note the shape: these are synchronized and stateful exactly like leanXMSS, with no proof system needed, but individual signatures are far larger than leanXMSS's, which hurts the first hop to the aggregator.

**Proving Falcon signatures with LaBRADOR.** Falcon signatures are small (666 B) but do not combine; LaBRADOR is a lattice proof system with compact proofs, so an aggregator proves it holds valid Falcon signatures ([Aardal et al.](https://iacr.org/news/item/22624)). Benchmarks by Nevado, Kim and Stopar, single-threaded on an Intel i5-11400H ([ethresear.ch, May 2025](https://ethresear.ch/t/lattice-based-signature-aggregation/22282)):

| Signatures | Prove | Verify | Proof |
|---|---|---|---|
| 3,000 | 1.69 s | 0.77 s | 77.83 KB |
| 10,000 | 5.96 s | 2.65 s | 74.07 KB |

The proof barely grows with the count, which is the attraction; verification time is the problem the authors name, against 106 ms for the hash-based prototype they compared with (whose proof was then 1.7 MB). A 2.65 s check that every node must run on every aggregate does not fit a seconds-scale slot.

### Folding Instead of Full Recursion

Coratger and Setty split the recursive designs into two paths ([ethresear.ch, Dec 2025](https://ethresear.ch/t/post-quantum-signature-aggregation-a-folding-approach/23639)):

- **Path A, full recursion:** a whole SNARK verifier runs inside the next proof, usually in a zkVM. General, and the route leanVM takes.
- **Path B, folding or accumulation:** combine statements without verifying a full proof at each step. Neo is a lattice-based folding scheme; WARP is a hash-based split accumulation scheme with a linear-time prover. Folded output is not succinct, so a final SNARK is still needed, and the witness data has to be available to whoever folds next, which moves complexity into the peer-to-peer layer.

They conclude that the better path "is not yet determined". (Lattice folding also appears in [[Post-Quantum Homomorphic Authentication]], where it is the general way to authenticate data mixed along a path.)

### Transaction Signatures: EIP-8288 Mempool Aggregation

User transactions have the opposite constraints to validator votes: many different messages, signers that cannot be trusted to keep state, and no slot schedule. EIP-8288 (Buterin and Coratger, created June 3, 2026, Draft) uses **leanSPHINCS**, a stateless hash-based scheme, as the only valid signature scheme in its first version ([EIP-8288](https://eips.ethereum.org/EIPS/eip-8288)):

- A transaction frame declares its signatures as dependencies; they are not checked by the EVM but proven by one recursive STARK per block.
- Every 1,000 ms a node bundles its pending transactions with one recursive proof over their signatures and forwards that, replacing transactions it already sent with their hashes. The builder runs the same aggregation for the block.
- The motivation section gives "~2-3 kB" and "~150,000 to 200,000 gas" for hash-based signatures verified one by one, and STARKs of "over 128 kB, or as much as 512 kB if fast generation is a goal". The block's dependency proof is capped at 1 MiB, "about three times the size of measured aggregate proofs", with a fixed builder overhead of about 256 kB per interval.

The same leanVM aggregates both kinds of signature; the Ethereum Foundation's December update says the Daisugi devnet prototypes EIP-8288 on top of frame transactions ([EF, PQAI #2](https://blog.ethereum.org/2026/12/08/pqai-2)).

### No Aggregation at All: Fewer Voters

pq-orbit (Schwarz-Schilling, with Francesco and Barnabé, December 10, 2026; mechanics in [[Orbit and Validator Set Rotation]]) keeps Gasper, swaps BLS for leanXMSS, and limits how many validators attest per epoch instead of aggregating ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)):

- Preliminary estimates put the limit at $N$ = 8,000 to 16,000 attesters per epoch. The example uses 8,192: 7,168 "core" seats for the largest validators and 1,024 "orbit" seats sampled from everyone else, with rewards scaled so expected earnings match today's. At 100,000 validators an orbit validator attests about twice a day in the medium scenario. The EIP-8558 draft (December 11 to 15) instead uses 6,144 core and 2,048 orbit seats and counts only core votes for finality and the fork choice; an open revision would move to 7,168 and 1,024 ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558); [pq.ethereum.org](https://pq.ethereum.org/updates/)).
- Blocks are capped at 1,024 signatures (about 2.2 MB), and first simulations suggest 32,000 attesters could work if blocks propagate in chunks.
- Every validator still proposes blocks.

*Worked example* (this note's arithmetic, matching the proposal's figure). 8,192 attesters over 32 slots is 256 votes per slot; at about 2.2 KB each that is about 563 KB, the proposal's "about 0.55 MB of signatures per slot", against about 10 KiB of BLS signature data per block today.

The cost is less stake behind finality until stake consolidates: the note estimates that reverting finality would cost about 8.8M ETH in its low-consolidation scenario versus about 14.3M ETH today. Its comparison table also says roughly 4M versus 14M; the ~4M matches a full core at today's 2,048 ETH cap (EIP-8558 gives about 4.2M), while 8.8M assumes the raised 8,192 ETH cap, so the two likely describe different caps (this vault's reading; the post doesn't show its arithmetic). This is the [[Weighted and Dynamic Quorums]] trade made explicit: weight the vote toward large stakers so a small, fixed number of signatures carries most of the stake.

### The Routes Side by Side

| Route | Per-vote signature | Aggregate | Verify | Assumption | Status (Dec 2026) |
|---|---|---|---|---|---|
| BLS (baseline) | 96 B | 96 B | 2 pairings | Pairings, not post-quantum | Mainnet |
| leanXMSS + leanVM | about 2.2 to 3 KB | 128 to 377 KiB proof | about 7 to 9 ms | Hashes only | Devnets |
| leanSPHINCS + STARK (transactions) | about 2 to 3 KB | under 1 MiB per block | proof check | Hashes only | Draft EIP, devnet |
| Squirrel | 52 KB | 771 KB at 4,096 | 36 ms | Ring-SIS, ROM | Paper |
| Chipmunk | not in abstract | about 136 KB at 8,192 | not in abstract | SIS | Paper, implementation |
| Falcon + LaBRADOR | 666 B | about 74 KB at 10,000 | 2.65 s | Lattices | Paper, benchmarks |
| No aggregation (pq-orbit) | about 2.2 KB | none, 256 per slot | per signature | Hashes only | Proposal |

## ***Where It Is Now***

---

*As of December 25, 2026: hash-based signatures with proof-based aggregation are Ethereum's longer-term direction and run on devnets, lattice aggregation is research, and the first post-quantum consensus fork (Izar) is now planned without aggregation. The bullets below date from December 12 unless they say otherwise.*

- **Signatures first, aggregation later?** On November 25 the transaction-signature breakout agreed to put leanSPHINCS into the next execution-layer devnet without aggregation ([pq.ethereum.org news](https://pq.ethereum.org/blog/snark-aggregation/)). On December 10 Ethlabs proposed pq-orbit for the consensus layer by about Q1 2027, with "pq-gasper" (all validators voting every epoch, with leanVM aggregation) around H1 2027, its table putting leanVM readiness at March to July 2027 ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)). The EF's December 8 update favours shipping the Hegotá fork on mainnet in Q1 2027 and says paths to a post-quantum consensus layer "are currently being explored", with leanSPHINCS and leanXMSS parameters expected to be frozen "in the coming days" ([EF, PQAI #2](https://blog.ethereum.org/2026/12/08/pqai-2)). The pq.ethereum.org news log also reports pq-devnet-2 launching on December 8 ([news](https://pq.ethereum.org/blog/snark-aggregation/)).
- **One hash.** The EF recommends "Keccak-256 as the hash function for Ethereum's hash-based cryptography" and says "Signature, blob and recursive aggregation runs in leanVM, the zkVM we will use in the protocol" ([PQAI #1, Nov 24](https://blog.ethereum.org/2026/11/24/pqai-1)). The leanVM README already uses Keccak-256 as a placeholder ([leanVM](https://github.com/leanEthereum/leanVM)). The leanSig reference code and Wagner's parameter note still describe Poseidon over KoalaBear, so the frozen leanXMSS parameters may differ from the table above.
- **Proof sizes are the new bottleneck.** The survey reports devnet5 blocks of about 200 KB, down from several MB before aggregation ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)); PQ-CL #1 (November 17) worked on "aggregation topology, proof bandwidth and a global devnet" ([news](https://pq.ethereum.org/blog/snark-aggregation/)). See [[Gossipsub and Its Successors]] for how those proofs and votes travel.
- **Other chains don't aggregate.** CometBFT v0.40.0 added an ML-DSA-65 validator key type, a signature per validator with no aggregation (see [[Proof-of-Stake Consensus]]), and the Cosmos SDK v0.55 change listed in the goatresearch survey takes the same route ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). With a few hundred validators per chain, 3.3 KB signatures are affordable without aggregation.
- **Why hashes over lattices for Ethereum.** Toolabi's September 2026 survey sums it up: the wider internet moves to ML-DSA and FN-DSA, while Ethereum chooses hashes because signatures are aggregated inside STARK proofs, where hashing is cheap and lattice arithmetic is expensive to prove ([ethresear.ch](https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003)). The web's own answer to "too many large signatures" is not aggregation but [[Merkle Tree Certificates]]: one CA signature over millions of certificates, with a short inclusion proof per connection.

## ***Trade-offs & Open Problems***

---

*Every route trades one of BLS's properties for post-quantum security: aggregate size, verification time, incremental merging, or how many validators get to vote. The open work is mostly engineering (faster provers, topology, bandwidth), plus a few protocol questions about who aggregates and how much stake finality rests on.*

| Choice | Gets | Gives up |
|---|---|---|
| Hash signatures + STARK aggregation | Hash-only security; fast verification; one assumption family across signatures, blobs and proofs | Proofs of 100s of KiB; prover hardware for aggregators; merging costs a recursion step |
| Lattice multi-signatures | Smaller aggregates with no general proof system | Large individual signatures (Squirrel 52 KB); bounded lifetime; a second assumption family in the protocol |
| Falcon + LaBRADOR | 74 KB for 10,000 signatures | Seconds to verify |
| No aggregation | Ships now with standard tooling | Fewer voters per epoch, less stake behind finality, more reward variance for small stakers |
| Conservative vs sub-MTU leanXMSS | Proven 64-bit quantum security | Twice the signature size; sub-MTU fits one packet but proves only 12.70 quantum bits |

- **Prover centralization.** Aggregators must prove within a slot. The goatresearch survey lists EF thresholds of at most 10 kW and $100,000 for provers in general ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)); the leanVM explainer warns that slow general-purpose zkVMs "could push validators toward centralization" ([Chiang](https://ethlabs.org/writings/demystifying-leanvm-part-1.html)). Aggregation can be redundant (several aggregators per subnet), but each needs real hardware. [EIP-8292](https://eips.ethereum.org/EIPS/eip-8292) leaves aggregator rewards open; see [[Proving Markets and Prover Incentives]].
- **Topology.** How many leaf aggregators, how many tree levels, and how proofs gossip between them are open; every level adds a network hop and a 0.3 s recursion step. *This note's reasoning:* this interacts directly with [[One-Round BFT Finality]], which wants more frequent votes from a larger fraction of stake. The November 18 PQ-CL call moved attestation inclusion two slots back so that recursion is off the critical path ([pq.ethereum.org](https://pq.ethereum.org/blog/snark-aggregation/)); see [[Recursive Proof Aggregation]] for arity, depth and proof bandwidth.
- **Late votes.** BLS adds a late vote with one multiplication; a STARK aggregate needs a new recursion or a second aggregate. Lie and Marsh flag this as the main operational gap of SNARK-style aggregation ([arXiv 2609.24689](https://arxiv.org/pdf/2609.24689)).
- **Key state.** A validator that signs two messages with one leanXMSS leaf risks both slashing and a forgery. Since December 2026 the signer picks leaves from a counter, so backups, failover and distributed validators (several machines sharing a key) all have to guarantee one message per leaf. Generating all $2^{32}$ leaves takes hours on one core. See [[Stateful Signature Key Management for Validators]].
- **Hash agility.** Parameters, the hash (Poseidon to Keccak-256) and the proof field (KoalaBear to a binary tower) have all moved within 2026, so benchmarks taken on one branch do not carry over cleanly; the goatresearch survey reports a 16% throughput and 15% proof-size cost for the standard-model parameters ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)).
- **Stake behind finality.** pq-orbit's numbers for the cost of reverting finality are preliminary (8.8M ETH under an 8,192 ETH cap in the low scenario, about 4M at today's cap) and depend on how far validators consolidate; see [[Orbit and Validator Set Rotation#Economic Finality Under a Core|Economic Finality Under a Core]].
- **Leader privacy.** Aggregator and proposer selection today uses BLS signatures as private lotteries ([eth2book](https://eth2book.info/latest/part2/building_blocks/aggregator/)); the post-quantum replacement for those lotteries is part of [[Secret Leader Election]] and [[Verifiable Delay Functions and Randomness Beacons]].

## ***Resources***

---

*Start with Drake et al. for the signature design and the leanVM README for current numbers; the goatresearch survey is the best single map of the field as of August 2026, but cross-check its figures against primary sources.*

- [Hash-Based Multi-Signatures for Post-Quantum Ethereum](https://eprint.iacr.org/2025/055): Drake, Khovratovich, Kudinov, Wagner, CIC 2025. The design and standard-model analysis.
- [Technical Note: LeanSig for Post-Quantum Ethereum](https://eprint.iacr.org/2025/1332): same authors, Jul 2025. The encoding leanSig uses.
- [Comparing XMSS Parameters (conservative vs subMTU)](https://notes.ethereum.org/@b-wagn/r1kf3JEbGx): Wagner. Concrete parameter sets and sizes.
- [leanSig](https://github.com/leanEthereum/leanSig) and [leanVM](https://github.com/leanEthereum/leanVM): reference code and benchmarks.
- [Demystifying leanVM, Part 1](https://ethlabs.org/writings/demystifying-leanvm-part-1.html): Chiang, Nov 30, 2026. Why a custom zkVM.
- [pq-orbit](https://ethlabs.org/writings/pq-orbit.html): Ethlabs, Dec 10, 2026. Consensus without aggregation.
- [PQAI #1](https://blog.ethereum.org/2026/11/24/pqai-1) and [PQAI #2](https://blog.ethereum.org/2026/12/08/pqai-2): Ethereum Foundation, Nov and Dec 2026.
- [pq.ethereum.org news log](https://pq.ethereum.org/blog/snark-aggregation/): EF post-quantum team's dated log of calls and decisions.
- [EIP-8288](https://eips.ethereum.org/EIPS/eip-8288): in-mempool signature and proof aggregation.
- [Post Quantum Signature Aggregation: a Folding Approach](https://ethresear.ch/t/post-quantum-signature-aggregation-a-folding-approach/23639): Coratger and Setty, Dec 2025.
- [Lattice-based signature aggregation](https://ethresear.ch/t/lattice-based-signature-aggregation/22282): Nevado, Kim, Stopar, May 2025. Falcon plus LaBRADOR benchmarks.
- [Aggregating Falcon Signatures with LaBRADOR](https://iacr.org/news/item/22624): Aardal, Aranha, Boudgoust, Kolby, Takahashi, 2024.
- [Squirrel](https://eprint.iacr.org/2022/694) (CCS 2022) and [Chipmunk](https://iacr.org/news/item/22049) (2023): synchronized lattice multi-signatures.
- [Domain Specific Post Quantum Signatures for Blockchains](https://arxiv.org/pdf/2609.24689): Lie and Marsh, Jul 2026. Size table and requirements for quorum certificates.
- [From Aggregate Signatures to Aggregate Proofs](https://hackmd.io/@goatresearch/H1G2tOCwGx): goatresearch survey, Aug 2026 (secondary; anonymous).
- [RFC 8391](https://rfc-editor.org/rfc/rfc8391.html): XMSS, with the state-reuse warning.
- [eth2book: aggregator selection](https://eth2book.info/latest/part2/building_blocks/aggregator/): how BLS aggregation works today.
- [Post-Quantum Lattice or Hash-Based](https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003): Toolabi, Sep 2026.

## ***Related Notes***

---

*Consensus notes explain why votes must be counted fast; the cryptography notes explain what the proofs and commitments underneath are made of.*

- [[Proof-of-Stake Consensus]]: committees, attestations and where BLS aggregation sits today.
- [[One-Round BFT Finality]]: faster finality needs more votes counted per second.
- [[Byzantine Fault Tolerance]]: quorum certificates in general.
- [[Weighted and Dynamic Quorums]]: pq-orbit's core seats as stake-weighted voting.
- [[Orbit and Validator Set Rotation]]: pq-orbit and EIP-8558 in full, and the safety cost of rotating voters.
- [[Gossipsub and Its Successors]]: how votes and aggregate proofs travel.
- [[Recursive Proof Aggregation]]: aggregation trees, folding versus recursion and participation accounting as a distributed computation.
- [[Proving Markets and Prover Incentives]]: who pays aggregators and other provers, and what happens when nobody does.
- [[Post-Quantum Homomorphic Authentication]]: the same hashes-versus-lattices choice for network coding.
- [[Erasure Code Commitments]] and [[Data Availability Sampling]]: the post-quantum data-availability side, also proved in leanVM.
- [[Authenticated Data Structures]]: Merkle trees, the backbone of XMSS.
- [[Merkle Tree Certificates]]: the same signature-count problem in TLS, solved with Merkle logs instead of aggregation.
- [[Stateful Signature Key Management for Validators]]: leaf records, client migration, failover and threshold leanXMSS.
- [[Hash-Based One-Time and Few-Time Signatures]]: the hash-based signature family in full, SLH-DSA and its limited-use sets, and state management for stateful keys.
- [[Verifiable Delay Functions and Randomness Beacons]] and [[Secret Leader Election]]: the lotteries that pick aggregators and proposers.
- [[Decoupled Consensus and Heartbeat Committees]]: a few hundred unaggregated signatures per slot on the heartbeat, aggregation only on the finality track (PQ-DC).
- [[Succinct Light Clients]]: the sync committee's single BLS aggregate is what light clients and bridges check today, and it has no post-quantum replacement yet.
