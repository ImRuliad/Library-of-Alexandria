---
aliases:
  - Proof Aggregation
  - Proof-Carrying Data
  - PCD
  - Incrementally Verifiable Computation
  - IVC
  - Folding Schemes
  - Accumulation Schemes
  - Aggregation Trees
tags:
  - distributed-systems
  - frontier
  - cryptography
  - zero-knowledge
  - post-quantum
  - consensus
  - blockchain
  - p2p
status: complete
sources:
  - https://ic-people.epfl.ch/%7Eachiesa/docs/CT10.pdf
  - https://conference.iiis.tsinghua.edu.cn/ICS2010/content/slide/Jan6/pcd-ics-20100106.pdf
  - https://eprint.iacr.org/2019/1021
  - https://www.iacr.org/archive/tcc2020/12550115/12550115.pdf
  - https://eprint.iacr.org/2021/370
  - https://polygon.technology/blog/introducing-plonky2
  - https://eprint.iacr.org/2023/1784
  - https://eprint.iacr.org/2024/1586
  - https://eprint.iacr.org/2025/294
  - https://eprint.iacr.org/2025/753
  - https://ethresear.ch/t/post-quantum-signature-aggregation-a-folding-approach/23639
  - https://ethresear.ch/t/separator-based-participation-commitments-for-post-quantum-attestation-aggregation/24622
  - https://github.com/leanEthereum/leanVM
  - https://ethlabs.org/writings/demystifying-leanvm-part-1.html
  - https://hackmd.io/@goatresearch/H1G2tOCwGx
  - https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/
  - https://pq.ethereum.org/blog/snark-aggregation/
  - https://ethlabs.org/writings/pq-orbit.html
  - https://eips.ethereum.org/EIPS/eip-8288
  - https://minaprotocol.com/blog/22kb-sized-blockchain-a-technical-reference
  - https://docs.minaprotocol.com/mina-protocol/scan-state
  - https://blog.succinct.xyz/sp1-hypercube/
  - https://docs.succinct.xyz/docs/sp1/hypercube/shards
  - https://hackmd.io/@willcorcoran/S1A840ZMZg
  - https://blog.succinct.xyz/introducing-flock/
  - https://eips.ethereum.org/EIPS/eip-8390
created: 2026-12-12
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Proof-Carrying Data: a Proof That Travels With the Message|Proof-Carrying Data: a Proof That Travels With the Message]]
    - [[#Three Ways to Make a Proof Absorb Another|Three Ways to Make a Proof Absorb Another]]
    - [[#Why Hash-Based Recursion Lives or Dies on Verifier Cost|Why Hash-Based Recursion Lives or Dies on Verifier Cost]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Aggregation Tree as a Distributed Computation|The Aggregation Tree as a Distributed Computation]]
    - [[#Choosing Arity and Depth|Choosing Arity and Depth]]
    - [[#Overlapping Aggregates and Participation Accounting|Overlapping Aggregates and Participation Accounting]]
    - [[#Moving Proofs Through the Network|Moving Proofs Through the Network]]
    - [[#Folding Changes What Has to Travel|Folding Changes What Has to Travel]]
    - [[#Other Shapes: Mina's Scan State and zkVM Shard Trees|Other Shapes: Mina's Scan State and zkVM Shard Trees]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Recursive proof aggregation is how a network turns thousands of separate facts ("this signature is valid", "this shard of execution ran correctly") into one small proof that anyone can check in milliseconds. The cryptography makes each merge possible; the distributed-systems questions are where the merges happen, what has to travel between nodes, and how fast the whole tree finishes.*

- **The idea:** a proof can verify other proofs. If node $A$ proves its batch and node $B$ proves its batch, a third node can prove "both of those proofs verify", producing one proof no bigger than either. Repeat up a tree and any number of facts collapse into one. Chiesa and Tromer named the general pattern **proof-carrying data** (PCD): every message in a distributed computation carries a short proof that it and its whole history followed the rules ([Chiesa and Tromer](https://ic-people.epfl.ch/%7Eachiesa/docs/CT10.pdf)).
- **Three ways to merge:** *full recursion* (run the whole verifier inside the next proof; Plonky2, leanVM, zkVMs), *accumulation* (defer the expensive part of verification; Halo), and *folding* (squash two unproved statements into one; Nova, Neo, WARP). Folding is cheaper per step but needs the underlying data, not just the proof, at the next node.
- **The network part:** for [[Post-Quantum Signature Aggregation]] on Ethereum, leaf aggregators prove batches of signatures, merges climb a tree, and one proof reaches the block. leanVM merges two proofs in 0.31 s on a laptop, into 217 KiB ([leanVM README](https://github.com/leanEthereum/leanVM)), so every tree level costs about a third of a second of proving plus a network hop, and every proof that goes on a global gossip topic costs every node a few hundred KiB.
- **The bookkeeping part:** aggregates from different paths overlap. Proofs can merge overlapping signer sets (BLS with a plain bitfield cannot), but who signed still has to be recorded exactly for rewards and slashing, and naive designs carry a full validator bitfield through every merge.
- **As of December 12, 2026:** Ethereum's lean devnets run recursive aggregation with one block-level proof per block (devnet5, about 200 KB blocks), the November 18 consensus call moved vote inclusion two slots back to take recursion off the critical path, and a December 10 proposal (pq-orbit) would ship the first post-quantum fork with no aggregation at all. Mina has run a recursive chain since 2021, and zkVMs use the same shard-then-merge pattern to prove Ethereum blocks in real time.

## ***The Problem***

---

*Many independent parties each produce something that must be checked, the results have to reach everyone quickly, and nobody wants to check or ship everything. A tree of proofs solves the checking problem but creates a scheduling and bandwidth problem across the network.*

**Checking is the bottleneck, not computing.** In a proof-of-stake chain, every node must be convinced that two thirds of stake voted (see [[Proof-of-Stake Consensus]]). With BLS signatures the network already aggregates: committee aggregators combine votes into one 96-byte signature. Post-quantum signatures cannot be combined that way, so the replacement is to *prove* that the signatures verify. One proof over all signatures would need one machine to see all signatures, which puts the whole network's vote traffic on one download link. Splitting the work across many provers and merging their proofs is the only way the work scales out.

**The same shape appears outside consensus.**

| System | Leaves | Merge | Root goes to |
|---|---|---|---|
| Ethereum lean consensus | Batches of leanXMSS votes on subnets | leanVM proves two child proofs verify | The block |
| EIP-8288 mempool | Transactions' leanSPHINCS signatures | Each node re-aggregates every 1,000 ms | The block's dependency proof |
| Mina | One SNARK per transaction | Merge jobs in the scan state | The chain's single recursive proof |
| zkVM block provers | Shards of one block's execution | Recursion over shard proofs | One block proof |

Sources: [EIP-8288](https://eips.ethereum.org/EIPS/eip-8288), [Mina scan state](https://docs.minaprotocol.com/mina-protocol/scan-state), [SP1 Hypercube](https://blog.succinct.xyz/sp1-hypercube/).

**Why the tree is a distributed-systems problem.** Each merge step takes real time (hundreds of milliseconds on a laptop), each level is a network hop, intermediate proofs are hundreds of KiB, and the leaves are run by nodes that can be slow, offline or hostile. Those are the questions of [[Collective Communication]] (what reduction tree to use), [[Gossip and Membership]] (how partial results spread) and [[Tail Latency and Hedging]] (what to do when one branch is late), with the twist that every partial result is a cryptographic object that anyone can check but only a prover can make.

## ***Foundations***

---

*Three ideas: what it means for a proof to travel with a message (PCD), the three techniques that let one proof absorb another, and why post-quantum recursion depends on how cheap the verifier is.*

### Proof-Carrying Data: a Proof That Travels With the Message

Valiant's *incrementally verifiable computation* (IVC, 2008) compiles a long computation so that after every step the machine holds a short proof that its state is correct. Chiesa and Tromer's *proof-carrying data* generalizes this to many parties and arbitrary communication graphs: the designer fixes a local **compliance predicate** $C$, and every node, given its inputs and their proofs, runs its program and attaches a new short proof to its output. "Each such proof attests that the message's data and all of its history comply with the specified properties" ([Chiesa and Tromer](https://ic-people.epfl.ch/%7Eachiesa/docs/CT10.pdf); presented at ICS 2010, [slides](https://conference.iiis.tsinghua.edu.cn/ICS2010/content/slide/Jan6/pcd-ics-20100106.pdf)).

Written as the statement each node proves:

$$\pi_{out} \text{ proves: } \exists\, z_{loc}, (z_i, \pi_i)_{i} \;\text{ such that }\; C\big(z_{out}, z_{loc}, (z_i)_i\big) = 1 \;\wedge\; \forall i:\ \mathsf{Verify}(z_i, \pi_i) = 1$$

*In plain English:* "my output follows the rule from my local data and my inputs, and each input came with a proof that checks." Because each input proof said the same about *its* inputs, the root proof covers the whole history.

*Worked example* (this note's illustration). Five validators sign one vote on two subnets. Node $L_1$ receives signatures from validators 1, 2, 3; $C$ says "every listed signature verifies against the registered key"; $L_1$ outputs $z_1 = (\text{bitfield } 11100, \text{count } 3)$ with proof $\pi_1$. $L_2$ does the same for 4 and 5: $z_2 = (00011, 2)$, $\pi_2$. A merge node $M$ checks $\pi_1$ and $\pi_2$ *inside* its proof and outputs $z_3 = (11111, 5)$ with $\pi_3$. A block proposer who receives only $(z_3, \pi_3)$ knows five valid signatures exist without seeing any of them, and $\pi_3$ is about the same size as $\pi_1$.

### Three Ways to Make a Proof Absorb Another

The hard part of PCD is the term $\mathsf{Verify}(z_i, \pi_i)$ inside the next proof: proving that a verifier ran costs a lot of proving work if the verifier is big.

| Technique | What the next node proves | Who introduced it | Cost per merge |
|---|---|---|---|
| **Full recursion** | The whole verifier of each child proof ran and accepted | Valiant's IVC; fast hash-based recursion with Plonky2 ("170 milliseconds on a Macbook Pro", Jan 2022) | One verifier execution per child, inside the circuit |
| **Accumulation** | Only the cheap part of each child's verification; the expensive part is folded into a running *accumulator* checked once at the end | Halo, "the first practical example of recursive proof composition without a trusted setup" (2019); formalized by Bünz, Chiesa, Mishra, Spooner (TCC 2020) | Cheap accumulation verifier plus one final "decider" |
| **Folding** | That two unproved instances were correctly combined into one; no SNARK at intermediate steps | Nova (Kothapalli, Setty, Tzialla, CRYPTO 2022); lattice Neo (2025); hash-based WARP (2025) | Nova: "two group scalar multiplications" of overhead; final SNARK still needed |

Sources: [Plonky2 announcement](https://polygon.technology/blog/introducing-plonky2), [Halo](https://eprint.iacr.org/2019/1021), [BCMS](https://www.iacr.org/archive/tcc2020/12550115/12550115.pdf), [Nova](https://eprint.iacr.org/2021/370), [Neo](https://eprint.iacr.org/2025/294), [WARP](https://eprint.iacr.org/2025/753).

- **Accumulation, in one sentence.** Bünz et al. define an accumulation scheme as a prover that folds each new input into a running accumulator, a verifier that checks each fold, and a decider that checks the final accumulator once; with it, only the accumulation verifier has to be sublinear, not the full SNARK verifier ([BCMS](https://www.iacr.org/archive/tcc2020/12550115/12550115.pdf)).
- **Folding, in one sentence.** A folding scheme "reduces the task of checking two instances in some relation to the task of checking a single instance" ([Nova](https://eprint.iacr.org/2021/370)). The folded instance is valid but not succinct: whoever folds next needs the witness, not just a proof.
- **Post-quantum options.** Nova and Halo rely on elliptic curves. Neo adapts HyperNova's folding to lattices over small fields such as Goldilocks and claims "plausible post-quantum security", with commitment costs that scale with bit width (bits are 32 times cheaper to commit than 32-bit values) ([Neo](https://eprint.iacr.org/2025/294)). WARP is "the first accumulation scheme with linear prover time and logarithmic verifier time", hash-based and plausibly post-quantum, with unbounded depth ([WARP](https://eprint.iacr.org/2025/753)).

### Why Hash-Based Recursion Lives or Dies on Verifier Cost

Hash-based proofs (STARKs and their relatives) are the post-quantum choice for Ethereum because they assume only a hash function. Their proofs are built on testing that a committed function is close to a Reed-Solomon codeword, the same codes as in [[Erasure Coding]] and [[Erasure Code Commitments]]. The verifier mostly checks Merkle paths and hashes, so recursion cost is dominated by *how many hashes the verifier does*.

- **FRI and successors.** FRI was the original proximity test; STIR and BaseFold improved it. **WHIR** (Arnon, Chiesa, Fenzi, Yogev, EUROCRYPT 2025) is positioned as "a direct replacement for protocols like FRI, STIR, BaseFold", and its verifier "typically runs in a few hundred microseconds", 360 µs to open a degree-$2^{22}$ polynomial at 100 bits of security ([WHIR](https://eprint.iacr.org/2024/1586)). A smaller verifier means a smaller circuit to prove at each merge, which is why leanVM uses WHIR ([leanVM README](https://github.com/leanEthereum/leanVM); [goatresearch survey](https://hackmd.io/@goatresearch/H1G2tOCwGx)).
- **Binary fields.** Hashes like Keccak and SHA-256 are bit operations, expensive to express over large prime fields. Binius (Diamond and Posen, Irreducible, EUROCRYPT 2025) builds a SNARK over towers of binary fields that "treats small-field polynomials with no embedding overhead" ([eprint 2023/1784](https://eprint.iacr.org/2023/1784)). leanVM's current SNARK uses a "192-bit binary field (degree-3 tower over the 64-bit field)" with WHIR ([leanVM README](https://github.com/leanEthereum/leanVM)). Flock (Bünz, Rothblum, Wang, June 2026) proves standard hashes at "less than 250×" native cost on one core and is about 8.4 times faster than Binius64 on SHA-256 ([Succinct](https://blog.succinct.xyz/introducing-flock/)), but is not a recursive system.
- **Code rate is a size-for-time knob.** A lower Reed-Solomon rate means fewer queries and a smaller proof but more prover work. The goatresearch survey reports 377 KiB leaf proofs at rate 1/2 and a 128 KiB root proof at rate 1/16 in the same tree ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)): fast and big inside the network, slow and small for the block.

## ***How We Got Here***

---

*The theory came first (2008 to 2010), elliptic-curve recursion became practical around 2019 to 2022, and from 2024 the push for post-quantum, hash-only proofs pulled recursion toward fast hash-based verifiers and binary fields. In 2026 the engineering question moved from "can we merge proofs?" to "how do merges flow through a live peer-to-peer network?".*

```mermaid
timeline
    title Recursive proof aggregation
    2008 : Valiant, incrementally verifiable computation
    2010 : Chiesa and Tromer, proof-carrying data (ICS)
    2019 : Halo, recursion without trusted setup
    2020 : Accumulation schemes formalized (TCC)
    2021 : Mina, a chain verified by one recursive proof
    2022 : Plonky2, 170 ms recursion (Jan)
         : Nova folding (CRYPTO)
    2023 : Binius, SNARKs over binary towers
    2024 : WHIR, sub-millisecond verifier (Oct)
    2025 : Neo, lattice folding (Feb)
         : WARP, hash-based linear-time accumulation (Apr)
         : SP1 Hypercube, real-time block proving (May)
         : Folding vs recursion for Ethereum (Dec)
    2026 : lean devnet2, SNARK signature aggregation (Jan)
         : Separator participation commitments (Apr)
         : devnet5, one block-level proof (May)
         : PQ-CL calls, aggregation topology (Nov)
         : pq-orbit, ship without aggregation (Dec)
```

- **2008 to 2010, theory.** IVC and PCD defined what a proof that travels with data should guarantee, and noted that PCD over arbitrary graphs aggregates proofs in polynomially long chains rather than the logarithmic-depth trees of Valiant's construction, which demands a stronger knowledge extractor ([Chiesa and Tromer](https://ic-people.epfl.ch/%7Eachiesa/docs/CT10.pdf)).
- **2019 to 2022, practice.** Halo removed the trusted setup and pairing-friendly curves ([Halo](https://eprint.iacr.org/2019/1021)); Mina launched a chain whose state is one recursive proof, "about 22kb" in its headline claim and about 11 kB by its own later measurement ([Mina](https://minaprotocol.com/blog/22kb-sized-blockchain-a-technical-reference)); Plonky2 brought hash-based recursion to 170 ms ([Polygon](https://polygon.technology/blog/introducing-plonky2)); Nova cut per-step overhead to a constant ([Nova](https://eprint.iacr.org/2021/370)).
- **2023 to 2025, post-quantum and speed.** Binary-field SNARKs, WHIR, Neo and WARP all aim at hash-only or lattice security with cheap recursion. zkVMs began proving Ethereum blocks "in real time": SP1 Hypercube proved 93% of blocks in under 12 s, averaging 10.3 s, on about 160 RTX 4090s ([Succinct, May 2025](https://blog.succinct.xyz/sp1-hypercube/)). Coratger and Setty framed Ethereum's choice as recursion versus folding ([ethresear.ch, Dec 2025](https://ethresear.ch/t/post-quantum-signature-aggregation-a-folding-approach/23639)).
- **2026, the network.** Ethereum's lean consensus devnets moved from one aggregation level (devnet3) to recursive merging (devnet4) to a single block-level proof (devnet5) ([LambdaClass](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/)), and the first post-quantum consensus-layer call in November took up "aggregation topology, proof bandwidth and a global devnet" ([pq.ethereum.org](https://pq.ethereum.org/blog/snark-aggregation/)).

## ***How It Works***

---

*The subsections follow one proof from leaf to block: how the tree is laid out, how wide and deep it should be, how overlapping results are counted, what crosses the network, what folding changes, and how other systems shape the same tree.*

### The Aggregation Tree as a Distributed Computation

```mermaid
flowchart TB
    subgraph S1["Subnet 1"]
        V1["votes (raw signatures)"] --> L1["leaf aggregator: prove batch"]
    end
    subgraph S2["Subnet 2"]
        V2["votes"] --> L2["leaf aggregator: prove batch"]
    end
    subgraph S3["Subnet 3"]
        V3["votes"] --> L3["leaf aggregator: prove batch"]
    end
    subgraph S4["Subnet 4"]
        V4["votes"] --> L4["leaf aggregator: prove batch"]
    end
    L1 --> M1["merge: verify 2 proofs inside 1"]
    L2 --> M1
    L3 --> M2["merge"]
    L4 --> M2
    M1 --> R["root merge: multi-message block proof"]
    M2 --> R
    R --> P["proposer: block carries one proof + participation"]
```

- **Leaves verify raw data.** A leaf aggregator listens on one subnet, collects signatures for the same message and slot, and proves they verify. On an M4 Max laptop leanVM proves 1,400 leanXMSS signatures in 1.15 s (about 1,217 per second) into 359.5 KiB, using 8.6 GiB of memory ([leanVM README](https://github.com/leanEthereum/leanVM)).
- **Merges verify proofs, and can mix.** One leanVM program handles both kinds of input: the recursion program splits its signers into "one direct source (raw signatures verified in-circuit one by one)" and "some number of recursive sources (each carrying a sub-proof, checked in-circuit by the leanVM verifier)" ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). The leanVM explainer gives this as the reason for a VM over a fixed circuit: one guest program can take 10 signatures, or 5 aggregated proofs plus 3 signatures ([Chiang](https://ethlabs.org/writings/demystifying-leanvm-part-1.html)). A two-to-one merge takes 0.309 s, produces 216.9 KiB and verifies in 9.2 ms ([leanVM README](https://github.com/leanEthereum/leanVM)).
- **The root goes multi-message.** Votes on different messages (different heads or slots) aggregate separately into single-message proofs; "one block-level multi-message proof then closes over them all", with one digest per child in its public input ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)).
- **The verifier sees one proof.** Final verification is one leanVM check, "hash-dominated and independent of the signature count" ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)).

Two PCD properties matter for operations. First, **anyone can merge**: a merge needs only the child proofs and their public outputs, so aggregators can be redundant and untrusted, as with BLS today. Second, **a bad proof cannot spread**: every merge checks its children, so a forged leaf is rejected at the first merge rather than poisoning the root. The cost is that a *missing* leaf is invisible until someone notices its votes are absent, which is a liveness problem, not a safety one (the survey makes the same point about prover centralization, [goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)).

### Choosing Arity and Depth

With $k$ leaf proofs and merges of arity $a$ (children per merge), the tree has $\lceil \log_a k \rceil$ levels. If a merge's proving time grows roughly linearly with its children at $c$ seconds per child, and each level adds one network hop of $h$ seconds, the slot-time cost is

$$T(a) \approx T_{leaf} + \lceil \log_a k \rceil \cdot (a \cdot c + h).$$

*In plain English:* a wide tree has few hops but makes each merge node do a lot of serial proving; a narrow tree spreads proving across more nodes but pays a network hop and a proving step per level. The best arity sits between.

*Worked example* (this note's arithmetic and assumptions, not a protocol design). Take 16 leaf aggregators with 1,024 signatures each. Leaf proving at leanVM's 1,217 signatures per second gives $T_{leaf} \approx 0.84$ s. Take $c \approx 0.155$ s per child, from the 0.309 s two-to-one merge, and assume $h = 0.2$ s per gossip hop.

| Arity $a$ | Levels | Per level $a c + h$ | Merge time | Total |
|---|---|---|---|---|
| 2 | 4 | 0.51 s | 2.04 s | about 2.9 s |
| 4 | 2 | 0.82 s | 1.64 s | about 2.5 s |
| 16 | 1 | 2.68 s | 2.68 s | about 3.5 s |

Four-way merges win here, and all three use most of a 4-second slot. The goatresearch survey reports "0.3–0.9 s per recursive merge" and puts the gap to Ethereum's 2026 targets (1,000 signatures per second, 200 ms two-to-one recursion, 256 KB proofs) plainly; at 1,200 to 1,400 signatures per second, 10,000 signatures take 7 to 8.4 s on one prover ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). This is why the November 18 PQ-CL call moved attestation inclusion two slots back, taking proof recursion off the critical path ([pq.ethereum.org](https://pq.ethereum.org/blog/snark-aggregation/)): the tree is allowed to finish during the next slot instead of inside this one.

### Overlapping Aggregates and Participation Accounting

**Why overlap happens.** Several aggregators per subnet, gossip paths that cross, and late votes mean the same signer often appears in two aggregates that later meet. A merge that just adds counts would count that signer twice.

**BLS cannot merge overlaps with a bitfield; proofs can.** *This note's reasoning:* a BLS aggregate over $\{1,2,3\}$ multiplied by one over $\{3,4,5\}$ is a signature under $pk_1 + pk_2 + 2\,pk_3 + pk_4 + pk_5$. A verifier that reads a 0-or-1 bitfield computes $pk_1 + \dots + pk_5$ and rejects it, so combining overlapping BLS aggregates needs a multiplicity per signer, not a bit. A proof merge has no such algebra to respect: it proves "each set bit in the output has a valid signature somewhere below me", so its output bitfield is simply the OR of its inputs.

*Worked example.* Inputs: $z_A = (11100, 3)$ and $z_B = (00111, 3)$. A merge that adds counts claims 6 signers out of 5. A merge that ORs bitfields outputs $(11111, 5)$, which is right. leanVM's coverage check works this way: every public key must appear in the direct set or in some recursive group, duplicates are allowed, and the check reduces to one counting equation over a write-once array; the engineering cap is $2^{15}$ duplicates, and the survey lists the cost of deduplication as unanalyzed ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). EIP-8288 does the same for transaction signatures across merged mempool bundles ([EIP-8288](https://eips.ethereum.org/EIPS/eip-8288)).

**The accountability payload.** The chain still needs to know exactly *who* voted, for rewards, penalties and slashing (see [[Accountability and BFT Forensics]]). If every merge carries a full participation bitfield of $N$ validators, the internal payload over a tree with $k$ leaves is about $(k-1)N$ bits. The separator-based participation commitments posted by muellerberndt (ethresear.ch, April 9, 2026) cover the validator set with overlapping "patches", give each leaf a local bitfield plus small *separator* commitments for its overlaps with neighbours, check that neighbours agree exactly on the overlaps at each merge, and check the quorum "once at the root" ([ethresear.ch](https://ethresear.ch/t/separator-based-participation-commitments-for-post-quantum-attestation-aggregation/24622)).

$$\text{naive internal payload} = (k-1)\,N \qquad \text{separator internal payload} = (k-1)\,s$$

*Worked example* (the post's toy numbers, checked here). $N = 131{,}072$ validators, $k = 64$ patches, separator width $s = 256$: naive is $63 \times 131{,}072 = 8{,}257{,}536$ bits (about 1,008 KiB), separator is $63 \times 256 = 16{,}128$ bits (about 2 KiB), a factor of $N/s = 512$. With leaf bitfields and the root's full bitfield included the total is about 35.9 KiB. The author stresses this is only the accountability part, not prover time, and the scheme is a proposal with no implementation.

### Moving Proofs Through the Network

Every proof is a few hundred KiB, so *which* proofs reach *which* nodes decides the bandwidth bill.

- **Per-attestation proofs were too big.** Devnet4 put one leanVM proof per attestation in the block, averaging about 200 KB each with up to 16 per block, so blocks weighed "several MBs"; devnet5 replaced them with "a single block proof", bringing a full block to about 200 KB ([LambdaClass, Jun 2026](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/)).
- **Keep intermediate proofs local.** *This note's arithmetic:* if all 16 leaf proofs of 360 KiB were published on a global topic, every node would download about 5.6 MiB per slot before duplicates; if only the root (about 217 KiB) goes global and leaves and merges stay on subnet or point-to-point links, every node downloads one proof. In gossip every distinct message costs every subscriber at least one copy plus the duplicate overhead described in [[Gossipsub and Its Successors]], so the tree's internal edges belong on narrow topics.
- **Semantic duplicates defeat content IDs.** Two different merges covering mostly the same signers are different bytes with nearly the same meaning. Gossipsub's hash-of-content message IDs treat them as unrelated, which is the "message identity" problem the Waggle proposal raises ([[Gossipsub and Its Successors]]).
- **Large objects want different transport.** LambdaClass's devnet notes say the `ethp2p` stack would use "erasure-coded broadcast for large objects" and separate schemes for small ones like attestations ([LambdaClass](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/)); see [[Network Coding for Data Availability]] for coded broadcast.
- **Or take aggregation off the hot path.** Devnet 6 candidates use a small "heartbeat committee" ([[Decoupled Consensus and Heartbeat Committees]]) that emits head votes, which cuts bandwidth and "removes signature aggregation from the hot path" ([LambdaClass](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/)).

```mermaid
sequenceDiagram
    participant V as Validators (subnet)
    participant L as Leaf aggregator
    participant M as Merge aggregator
    participant P as Next proposer
    V->>L: signatures on subnet topic (2-3 KB each)
    Note over L: prove batch (about 0.8-1.2 s)
    L->>M: leaf proof (about 360 KiB), narrow topic
    Note over M: verify children inside proof (about 0.3 s per 2-to-1)
    M->>P: merged proof (about 217 KiB)
    Note over P: multi-message block proof, included two slots later
```

### Folding Changes What Has to Travel

Coratger and Setty spell out the network consequence of choosing folding over full recursion ([ethresear.ch, Dec 2025](https://ethresear.ch/t/post-quantum-signature-aggregation-a-folding-approach/23639)):

- **Recursion (their Path A):** a merge takes two proofs and outputs one proof. Only proofs travel, and every intermediate result is checkable by anyone.
- **Folding (Path B):** "the prover for any Merge step requires access to the witnesses of the two proofs being combined". They describe this as reframing the challenge "to a P2P data availability problem": nodes must find and fetch the witness chunks needed for each merge. Witnesses are split into constant-size chunks so "the resulting folded witness is itself only a single, small vector".
- **A final compression step.** The folded pair is valid "but it is not succinct in the traditional sense", so the final aggregator runs one more SNARK (for example (Super)Spartan with WHIR or BaseFold) before the result can go on chain.
- **Their verdict:** folding has a linear-time prover and is cheaper per merge, recursion has zkVM overhead, and "the optimal path for Ethereum is not yet determined", with P2P dynamics and witness distribution listed first among the open questions.

*This note's reading:* folding moves cost from CPU to network. A recursive merge is a pure function of public proofs; a folding merge is closer to a [[Data Availability Sampling]] problem, because the next node has to be able to get data that only the previous node held, and a withheld witness stalls that branch.

### Other Shapes: Mina's Scan State and zkVM Shard Trees

**Mina: a forest of merge jobs paid for in a market.** Mina's *scan state* "is comprised of a forest of full binary trees", where each node is a job: base jobs prove single transactions, merge jobs combine two proofs, and each tree's root proves all its transactions ([Mina docs](https://docs.minaprotocol.com/mina-protocol/scan-state)). Block producers do not prove; independent SNARK workers do the jobs and bid, only "the lowest fee is included in the SNARK pool", which is gossiped, and for every transaction added a block producer "must include an equivalent amount of completed SNARK work". If the work is not available the transactions are left out, possibly producing an empty block.

$$\text{max trees} = (\log_2 \text{capacity} + 1)(\text{work delay} + 1) + 1 \qquad \text{max proofs per block} = 2^{\log_2 \text{capacity} + 1} - 1$$

*Worked example* (the docs' example). With capacity 4 transactions ($\log_2 = 2$) and work delay 1: up to $(2+1)(1+1)+1 = 7$ trees and $2^3 - 1 = 7$ proofs of work per block. Transactions from block 1 reach the proven ledger in block 7, and the docs note that raising throughput increases "(logarithmically) the transaction proof latency". Mina pipelines the tree across blocks instead of finishing it inside one, the same move as Ethereum's two-slots-back inclusion.

**zkVMs: shard, prove in parallel, recurse.** A zkVM proving an Ethereum block proves its execution as shards across a GPU cluster (SP1's docs describe a proof per shard), then recursion combines them; SP1's pipeline ends with a low-latency recursion step, and it commits to "a single polynomial that contains the entire trace" because per-column commitments added recursion overhead that grew with the column count ([SP1 Hypercube](https://blog.succinct.xyz/sp1-hypercube/); [SP1 docs](https://docs.succinct.xyz/docs/sp1/hypercube/shards)). Here the tree runs inside one operator's cluster over a datacenter network, which is a [[Collective Communication]] problem rather than a gossip one.

### The Designs Side by Side

| Design | Merge technique | Where the tree runs | What travels between levels | Pipelining |
|---|---|---|---|---|
| lean consensus (devnet5) | Full recursion in leanVM, WHIR, binary field | Subnets then global, untrusted aggregators | Proofs (about 200 to 360 KiB) | Inclusion two slots back (agreed Nov 18, 2026) |
| Folding route (proposal) | Neo or WARP, final SNARK at root | Same | Witness chunks plus instances | Open |
| EIP-8288 mempool | Recursive STARK over leanSPHINCS | Every node re-aggregates every 1,000 ms | Proof bundles plus transaction hashes | Builder aggregates per block |
| Mina | Recursive SNARKs | Market of SNARK workers | Proofs via SNARK pool gossip | Several blocks of work delay |
| zkVM block proving | Shard proofs plus recursion | One cluster, GPUs | Proofs over datacenter links | Within one block's proving window |

## ***Where It Is Now***

---

*As of December 12, 2026: recursive aggregation works on Ethereum's devnets but not yet within a 4-second slot on commodity hardware, the protocol is moving it off the critical path, and a proposal to launch post-quantum consensus without it is on the table. The proof-system layer is still moving (hash, field, folding versus recursion).*

- **Ethereum devnets.** Devnet2 (January 2026) added SNARK aggregation, devnet3 decoupled aggregation from block production, devnet4 added recursive merging, and devnet5 (interop May 29, 2026, 1,024 validators, 8 clients) carries one block-level multi-message proof ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx); [LambdaClass](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/)). pq-devnet-2 launched December 8 ([pq.ethereum.org](https://pq.ethereum.org/blog/snark-aggregation/)).
- **Protocol decisions so far.** The November 17 PQ-CL call took up aggregation topology and proof bandwidth; the November 18 call moved attestation inclusion two slots back for recursion; no decision is recorded on topology itself ([pq.ethereum.org](https://pq.ethereum.org/blog/snark-aggregation/)). On December 10 Ethlabs proposed pq-orbit, a minimal change to Gasper meant to make the consensus layer post-quantum by Q1 2027 without waiting on leanVM, with leanVM aggregation in a later fork ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)). See [[Post-Quantum Signature Aggregation]] for the signature side and the schedule.
- **leanVM today.** A 192-bit binary field, WHIR, Keccak-256 as a placeholder hash, a planned move to RISC-V (rv64im), formal verification in progress, and not yet production ready ([leanVM README](https://github.com/leanEthereum/leanVM)). Its two-to-one recursion (0.31 s) is about 1.5 times the EF's 200 ms target.
- **Participation accounting.** Separator commitments are a proposal with a suggested three-step prototype in leanSpec and leanMultisig; no deployment ([ethresear.ch](https://ethresear.ch/t/separator-based-participation-commitments-for-post-quantum-attestation-aggregation/24622)).
- **zkVMs.** By December 2025 "four teams now hit sub-10s P99 using clusters under $100k CAPEX and 10kW power", in line with the EF's zkEVM guidance, and Ethproofs planned 2026 recursion-only benchmarks, including "n-to-1 recursive aggregation", tied to leanVM ([Ethproofs roadmap](https://hackmd.io/@willcorcoran/S1A840ZMZg)).
- **Proof systems.** Folding (Neo, revised September 2026 and subsumed by a later paper; WARP, TCC 2025) remains the main alternative to full recursion. Flock shows binary-field hash proving 8 to 14 times faster than Binius64 but has no recursion yet, and the survey notes that "no public 'binary field + recursion' combination exists yet" outside leanVM's own work ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx); [Succinct](https://blog.succinct.xyz/introducing-flock/)).

## ***Trade-offs & Open Problems***

---

*The knobs trade proving time against hops, proof size against prover work, and CPU against network data. The unsolved parts are mostly operational: tree shape on a churning gossip network, what happens when a branch misses its deadline, and who pays for proving.*

| Choice | Gets | Gives up |
|---|---|---|
| Wide merges (high arity) | Fewer hops | Serial proving at each merge node; one slow node delays more leaves |
| Narrow merges (low arity) | Proving spread across nodes | More hops and more recursion steps |
| Low code rate | Small proofs (128 KiB at rate 1/16) | More prover time; best kept for the root |
| Full recursion | Only proofs travel; anyone can merge | zkVM overhead per merge |
| Folding | Linear-time, cheap merges | Witnesses must travel; final SNARK still needed; withheld data stalls a branch |
| Global proof topics | Simple, redundant | Every node downloads every proof |
| Pipelining (finish later) | Fits the slot | Votes count later; finality and fork choice see older information |

- **Topology on a gossip network.** The survey lists "optimal aggregation-tree construction in a gossip network" and incentive design as unanalyzed ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). The tree has to be built over peers found by discovery (see [[Peer Discovery and Kademlia DHTs]]) and survive churn and eclipse attempts.
- **Missed deadlines.** The survey says "the degradation path for a slot whose proof misses the deadline is not spelled out publicly" ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). Options are the usual ones from [[Tail Latency and Hedging]]: redundant aggregators per branch, a cut-off after which the merge proceeds without the late child, or carrying late votes into the next slot's tree.
- **Withholding.** A merge node that sees children but never publishes can silently drop a subnet's votes. The separator proposal calls "separator withholding" "an obvious liveness issue" and lists multi-source fetching of separators as a security condition ([ethresear.ch](https://ethresear.ch/t/separator-based-participation-commitments-for-post-quantum-attestation-aggregation/24622)); folding makes this worse because witnesses, not just proofs, must be fetched.
- **Prover hardware.** leanVM's leaf proof used 8.6 GiB of memory on a high-end laptop ([leanVM README](https://github.com/leanEthereum/leanVM)). If aggregation needs more than ordinary validator hardware, a few well-equipped aggregators carry the network; proofs stay publicly checkable, so the risk is to liveness rather than safety ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)).
- **Who pays.** Mina makes proving a paid market and lets blocks go empty when work is missing ([Mina docs](https://docs.minaprotocol.com/mina-protocol/scan-state)); Ethereum's aggregators are an unpaid duty today, and EIP-8292 has "no explicit protocol rewards or penalties for aggregators" ([EIP-8292](https://eips.ethereum.org/EIPS/eip-8292)). Paying for merges invites fee competition and centralization; not paying relies on altruism plus redundancy. See [[Proving Markets and Prover Incentives]] for the markets and duties that answer this.
- **Moving foundations.** Hash, field and parameters changed during 2026 (Poseidon over KoalaBear to Keccak and a binary tower), so benchmarks do not carry across branches.
- **Light clients.** The survey found no written lean-route design for light clients or the sync committee, and notes that the block-level proof could serve them but at 128 to 377 KiB plus a STARK verifier instead of 96 bytes and one pairing ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). Separately, draft EIP-8390 (August 2026) would remove the BLS sync committee in favour of off-chain proofs of full-set FFG finality ([EIP-8390](https://eips.ethereum.org/EIPS/eip-8390)). A light client is exactly the reader that benefits most from one recursive proof, as Mina shows; see [[Succinct Light Clients]].

## ***Resources***

---

*For the concept read Chiesa and Tromer, then the BCMS paper on accumulation. For Ethereum's current state read the leanVM README, the goatresearch survey and the LambdaClass devnet post, then Coratger and Setty for the folding alternative.*

- [Proof-Carrying Data and Hearsay Arguments](https://ic-people.epfl.ch/%7Eachiesa/docs/CT10.pdf): Chiesa and Tromer, ICS 2010. The definition of PCD.
- [Recursive Proof Composition without a Trusted Setup (Halo)](https://eprint.iacr.org/2019/1021): Bowe, Grigg, Hopwood, 2019.
- [Recursive Proof Composition from Accumulation Schemes](https://www.iacr.org/archive/tcc2020/12550115/12550115.pdf): Bünz, Chiesa, Mishra, Spooner, TCC 2020.
- [Nova](https://eprint.iacr.org/2021/370): Kothapalli, Setty, Tzialla, CRYPTO 2022. Folding schemes.
- [Neo](https://eprint.iacr.org/2025/294): Nguyen and Setty, 2025. Lattice folding over small fields.
- [Linear-Time Accumulation Schemes (WARP)](https://eprint.iacr.org/2025/753): Bünz, Chiesa, Fenzi, Wang, TCC 2025.
- [WHIR](https://eprint.iacr.org/2024/1586): Arnon, Chiesa, Fenzi, Yogev, EUROCRYPT 2025.
- [Succinct Arguments over Towers of Binary Fields (Binius)](https://eprint.iacr.org/2023/1784): Diamond and Posen, EUROCRYPT 2025.
- [Introducing Plonky2](https://polygon.technology/blog/introducing-plonky2): Polygon, Jan 2022.
- [leanVM](https://github.com/leanEthereum/leanVM): reference implementation and benchmarks.
- [Demystifying leanVM, Part 1](https://ethlabs.org/writings/demystifying-leanvm-part-1.html): Chiang, Nov 2026.
- [From Aggregate Signatures to Aggregate Proofs](https://hackmd.io/@goatresearch/H1G2tOCwGx): goatresearch survey, Aug 2026 (secondary, anonymous; cross-check figures).
- [ethlambda: devnet 5 and beyond](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/): LambdaClass, Jun 2026.
- [Post Quantum Signature Aggregation: a Folding Approach](https://ethresear.ch/t/post-quantum-signature-aggregation-a-folding-approach/23639): Coratger and Setty, Dec 2025.
- [Separator-Based Participation Commitments](https://ethresear.ch/t/separator-based-participation-commitments-for-post-quantum-attestation-aggregation/24622): muellerberndt, Apr 2026.
- [pq.ethereum.org news log](https://pq.ethereum.org/blog/snark-aggregation/): dated decisions.
- [pq-orbit](https://ethlabs.org/writings/pq-orbit.html): Ethlabs, Dec 2026.
- [EIP-8288](https://eips.ethereum.org/EIPS/eip-8288): in-mempool signature aggregation.
- [Mina scan state](https://docs.minaprotocol.com/mina-protocol/scan-state) and [22kB-sized blockchain](https://minaprotocol.com/blog/22kb-sized-blockchain-a-technical-reference): Mina docs and Mina Foundation.
- [SP1 Hypercube](https://blog.succinct.xyz/sp1-hypercube/): Succinct, May 2025. Real-time block proving.
- [Ethproofs 2025 Review & 2026 Roadmap](https://hackmd.io/@willcorcoran/S1A840ZMZg): Dec 2025.
- [Introducing Flock](https://blog.succinct.xyz/introducing-flock/): Succinct, Jun 2026.

## ***Related Notes***

---

*The signature and consensus notes say why votes must be proved; the gossip and coding notes say how the proofs move; the reduction and latency notes give the general patterns the aggregation tree reuses.*

- [[Post-Quantum Signature Aggregation]]: the signatures being aggregated (leanXMSS, leanSPHINCS) and the lattice alternatives.
- [[Proof-of-Stake Consensus]] and [[One-Round BFT Finality]]: why many votes must be counted per slot.
- [[Gossipsub and Its Successors]] and [[Gossip and Membership]]: how votes and proofs travel; message identity for aggregates.
- [[Peer Discovery and Kademlia DHTs]]: the peers the tree is built over.
- [[Network Coding for Data Availability]] and [[Data Availability Sampling]]: coded broadcast of large objects; the witness-availability problem folding creates.
- [[Erasure Coding]] and [[Erasure Code Commitments]]: the Reed-Solomon codes that FRI and WHIR test.
- [[Authenticated Data Structures]]: Merkle commitments inside hash-based proofs.
- [[Hash-Based One-Time and Few-Time Signatures]]: how the leanXMSS and leanSPHINCS signatures being proved are built.
- [[Post-Quantum Homomorphic Authentication]]: proofs folded hop by hop along a network-coding path.
- [[Accountability and BFT Forensics]]: why exact participation bitfields matter.
- [[Collective Communication]] and [[In-Network Computing]]: reduction trees in datacenters.
- [[Tail Latency and Hedging]]: late branches and redundant aggregators.
- [[Proving Markets and Prover Incentives]]: who runs the tree's leaves and merges, who pays them, and what happens when nobody does.
- [[Succinct Light Clients]]: the readers of one recursive proof, from Mina to ZK bridges and Ethereum's sync committee.
