---
aliases:
  - RLNC
  - Random Linear Network Coding
  - RLNC-DAS
  - Network Coding
tags:
  - distributed-systems
  - frontier
  - data-availability
  - erasure-coding
  - network-coding
  - gossip
  - cryptography
  - blockchain
status: complete
sources:
  - https://web.stanford.edu/class/ee388/REFS/ahlswede2000network.pdf
  - https://www.comp.nus.edu.sg/~bleong/publications/itrandom-final.pdf
  - https://authors.library.caltech.edu/5107
  - https://www.microsoft.com/en-us/research/?p=156310
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ChouWJ03.pdf
  - https://www.microsoft.com/en-us/research/publication/network-coding-for-large-scale-content-distribution/
  - https://www.cs.princeton.edu/~mfreed/research/authcodes-ieee04.html
  - https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf
  - https://eprint.iacr.org/2008/316
  - https://arxiv.org/abs/2509.21586
  - https://arxiv.org/html/2509.21586v1
  - https://ethresear.ch/t/faster-block-blob-propagation-in-ethereum/21370
  - https://ethresear.ch/t/improving-column-propagation-with-cell-centric-erasure-network-coding/22298
  - https://ethresear.ch/t/alternative-das-concept-based-on-rlnc/22651
  - https://ethresear.ch/t/using-rateless-coding-for-das/23839
  - https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072
  - https://ethresear.ch/t/rlnc-optimizations/24149
  - https://arxiv.org/html/2508.04833v3
  - https://crypto.news/ethereum-p2p-protocol-mump2p-faster-block-delivery/
  - https://www.kucoin.com/news/flash/optimum-s-mump2p-protocol-speeds-up-ethereum-block-propagation-by-2-42x
created: 2026-12-12
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Coding Inside the Network|Coding Inside the Network]]
    - [[#Random Linear Codes and Recoding|Random Linear Codes and Recoding]]
    - [[#When Is a Coded Share Useful|When Is a Coded Share Useful]]
    - [[#Verifying Shares Nobody Signed|Verifying Shares Nobody Signed]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Sampling by Coding, RLNC-DAS|Sampling by Coding, RLNC-DAS]]
    - [[#Why One Coded Sample Is Worth Many Indexed Ones|Why One Coded Sample Is Worth Many Indexed Ones]]
    - [[#Collective Custody With Recoded Vectors|Collective Custody With Recoded Vectors]]
    - [[#RLNC Block Propagation|RLNC Block Propagation]]
    - [[#Three Ways to Authenticate a Recoded Share|Three Ways to Authenticate a Recoded Share]]
    - [[#Fixed-Rate Codes vs RLNC Side by Side|Fixed-Rate Codes vs RLNC Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Random linear network coding (RLNC) lets any node, not just the original publisher, make fresh coded pieces by taking random linear combinations of the pieces it already holds. Applied to data availability, it replaces "sample position 57 of a fixed codeword" with "send me this random combination of the original data", and the open question for years was whether a recoded piece can still be checked against the publisher's commitment. With a linearly homomorphic commitment or signature it can; with plain hashes it cannot.*

- **The idea:** split data into $k$ vectors over a finite field; a coded share is $\sum_i c_i v_i$ plus its coefficient vector $c$. Any $k$ independent shares decode, and anyone holding several shares can *recode* a new one without decoding ([Ho et al., IEEE Trans. IT 2006](https://www.comp.nus.edu.sg/~bleong/publications/itrandom-final.pdf)).
- **For sampling:** Grundei, Rajasekaran, Konwar and Médard (Optimum) commit to the *uncoded* data with Pedersen vector commitments and have the claimer answer each sample with a combination the verifier chose. They report one such sample giving about the assurance of 73 samples of a rate-1/4 2D Reed-Solomon code, and, for 32 MB at $P_f \le 10^{-9}$, about 4.9 kB of download versus 38.8 kB for 2D-RS + KZG, with no stored redundancy ([arXiv 2509.21586](https://arxiv.org/html/2509.21586v1)).
- **Do recoded shares verify?** Yes, if the commitment is linear: a Pedersen or KZG commitment to $\sum c_i v_i$ equals $\sum c_i C_i$, so a recoded share checks against the original commitments ([potuz](https://ethresear.ch/t/faster-block-blob-propagation-in-ethereum/21370), [fradamt](https://ethresear.ch/t/improving-column-propagation-with-cell-centric-erasure-network-coding/22298)). Linearly homomorphic signatures do the same with one group element per packet ([Boneh, Wagner, Zapico, Feb 2026](https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072)). None of these is post-quantum.
- **As of December 12, 2026:** RLNC is in production for Ethereum *block* propagation through Optimum's mump2p sidecar (mainnet since October 20, 2026, company-reported 2x to 4x faster delivery, an independent test found no significant gain). No Ethereum spec uses RLNC for data availability; PeerDAS still samples Reed-Solomon cells with KZG proofs.

## ***The Problem***

---

*Fixed-rate erasure codes make data availability sampling work, but they fix the redundancy up front, store it everywhere, and make repair awkward: a missing cell must be rebuilt as exactly that cell, with exactly its proof. Network coding asks whether the code can be made on demand instead.*

[[Data Availability Sampling]] extends data with a rate-$r$ [[Erasure Coding|erasure code]] (rate 1/2 in PeerDAS, 1/4 in 2D designs) and lets light nodes sample random *positions* of the codeword. Three costs follow from fixing the codeword in advance:

- **Stored redundancy.** At rate 1/4 the claimers hold at least 4x the original data; for 32 MB that is 96 MB more ([Grundei et al., Table 2](https://arxiv.org/html/2509.21586v1)).
- **Weak per-sample evidence.** A withholder only has to hide just over $1 - r$ of the symbols, so each indexed sample misses the hole with probability close to $r$. Confidence comes from many samples.
- **Brittle repair.** A rebuilt cell is useful only if it equals the committed cell and carries a proof that verifies. [[Erasure Code Commitments]] traces how KZG has this property and hash-based schemes (FRIDA, ZODA) do not; in 1D Reed-Solomon, rebuilding one lost cell can mean downloading about a whole blob ([Grundei, ethresear.ch, Jan 2026](https://ethresear.ch/t/using-rateless-coding-for-das/23839)).

Gossip has a parallel problem. Pushing a whole block to each peer wastes bandwidth on duplicates; pushing pieces of a fixed code means each relay can forward only pieces it already has. If relays could mint new pieces, every transmission would be useful to almost every receiver. The price is that a relay-made piece was never signed by the publisher, so a malicious relay can inject garbage (a *pollution attack*) that spreads as honest nodes mix it into their own combinations.

So the question this note follows: can a node check a coded piece that *nobody it trusts produced*, cheaply, before it forwards it or counts it as a sample?

## ***Foundations***

---

*Four ideas: coding at intermediate nodes beats routing, random linear coefficients are enough, a random combination is almost always useful in a large field, and linear commitments let anyone check a combination against the originals.*

### Coding Inside the Network

Classical networks *route*: intermediate nodes store and forward packets unchanged. Ahlswede, Cai, Li and Yeung showed that for multicast from one source this is generally not optimal. The multicast rate is achievable exactly when the max-flow from the source to *each* sink is at least that rate, a max-flow min-cut theorem for information flow, and reaching it can require intermediate nodes to *combine* packets. Their example network delivers 4 bits instead of 3 by coding at one node ([IEEE Trans. IT 46(4), 2000](https://web.stanford.edu/class/ee388/REFS/ahlswede2000network.pdf)).

*In plain English:* when two streams must share one bottleneck link to reach two receivers that each already hold one stream, sending their XOR down the link serves both receivers at once.

### Random Linear Codes and Recoding

Treat the data as $k$ vectors $v_1, \dots, v_k$ of length $m$ over a finite field $\mathbb{F}_q$. A coded share is

$$
y = \sum_{i=1}^{k} c_i\, v_i, \qquad \text{sent together with } c = (c_1, \dots, c_k) \in \mathbb{F}_q^{k}
$$

A node that holds shares $y^{(1)}, \dots, y^{(L)}$ with coefficient vectors $c^{(1)}, \dots, c^{(L)}$ *recodes* by picking fresh random $a_j$:

$$
y' = \sum_{j=1}^{L} a_j\, y^{(j)}, \qquad c' = \sum_{j=1}^{L} a_j\, c^{(j)}
$$

*In words:* a combination of combinations is still a combination of the originals, and its coefficients are just the same mix of the old coefficients. A receiver with $k$ linearly independent coefficient vectors solves the $k \times k$ system by Gaussian elimination and gets $v_1, \dots, v_k$ back.

Ho, Médard, Koetter, Karger, Effros, Shi and Leong proved that letting every node pick its coefficients *independently at random* reaches multicast capacity with probability approaching 1 exponentially in code length, with no central planning, no routing state and robustness to link failures and changing topology ([IEEE Trans. IT 52(10), 2006](https://authors.library.caltech.edu/5107)). Their bound on success probability improves as the field grows (Theorem 2, by a Schwartz-Zippel argument; [paper](https://www.comp.nus.edu.sg/~bleong/publications/itrandom-final.pdf)). Chou, Wu and Jain made it practical: carry the global encoding (coefficient) vector in each packet and tag packets that mix the same source vectors with one *generation* number, so receivers need no knowledge of the topology or the code, and loss, delay and churn are tolerated ([Allerton 2003](https://www.microsoft.com/en-us/research/?p=156310), [paper](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ChouWJ03.pdf)).

*Worked example* (toy field $\mathbb{F}_{11}$, $k = 2$, $m = 2$): $v_1 = (2, 5)$, $v_2 = (7, 1)$.

| Step | Coefficients | Data | Check |
|---|---|---|---|
| Publisher sends $y_a = 3v_1 + 4v_2$ | $(3, 4)$ | $(34, 19) \bmod 11 = (1, 8)$ | |
| Publisher sends $y_b = v_1 + 2v_2$ | $(1, 2)$ | $(16, 7) \bmod 11 = (5, 7)$ | |
| Relay recodes $2y_a + y_b$ | $(7, 10)$ | $(7, 23) \bmod 11 = (7, 1)$ | $7v_1 + 10v_2 = (84, 45) \bmod 11 = (7, 1)$ ✓ |

The relay never decoded, yet its share is a valid combination of the originals with known coefficients.

### When Is a Coded Share Useful

A share helps only if its coefficient vector is not in the span of what the receiver already has. If the receiver holds a subspace of dimension $d < k$, a uniformly random vector lands inside it with probability $q^{d-k} \le 1/q$. Collecting exactly $k$ random vectors, the chance they are all independent is

$$
P_{\text{full rank}} = \prod_{i=1}^{k} \left(1 - q^{-i}\right)
$$

*In words:* the $i$-th-from-last vector has to avoid a subspace of relative size $q^{-i}$; in a big field that almost never fails.

*Worked example* ($k = 10$, this note's arithmetic): over $\mathbb{F}_2$ it is about 0.289, so a receiver usually needs a couple of extra packets; over $\mathbb{F}_{2^8}$ it is about 0.9961; over $\mathbb{F}_{2^{16}}$ about 0.99998. Cryptographic variants work over ~255-bit prime fields, where the failure probability is negligible but each coefficient costs 32 bytes.

### Verifying Shares Nobody Signed

A hash or ordinary signature authenticates one fixed byte string; a recoded share is a new string. What survives recoding is a *linear* fingerprint $\mathsf{Com}$ with

$$
\mathsf{Com}\Big(\sum_i c_i v_i\Big) = \sum_i c_i\, \mathsf{Com}(v_i)
$$

The publisher commits to each original vector, $C_i = \mathsf{Com}(v_i)$, and signs the list once. A receiver of $(y, c)$ computes $\mathsf{Com}(y)$ and checks it equals $\sum_i c_i C_i$. A Pedersen vector commitment has this form: $\mathsf{Com}(v) = \sum_j v_j G_j$ for elliptic-curve generators $G_j$ whose discrete logs nobody knows, so producing a different vector with the same commitment means solving discrete log ([potuz](https://ethresear.ch/t/faster-block-blob-propagation-in-ethereum/21370)).

*Worked example* (continuing the $\mathbb{F}_{11}$ toy, with an insecure stand-in $\mathsf{Com}(x) = 3x_1 + 5x_2 \bmod 11$):

- Publisher: $C_1 = \mathsf{Com}(2,5) = 31 \bmod 11 = 9$; $C_2 = \mathsf{Com}(7,1) = 26 \bmod 11 = 4$.
- Recoded share $y' = (7, 1)$ with $c' = (7, 10)$: $\mathsf{Com}(y') = 21 + 5 = 26 \equiv 4$, and $7 \cdot 9 + 10 \cdot 4 = 103 \equiv 4$. Accept.
- Polluted share $(7, 2)$ claiming the same $c'$: $\mathsf{Com} = 31 \equiv 9 \ne 4$. Reject before forwarding.

In this toy anyone can find collisions; real schemes need a group where that is infeasible. Krohn, Freedman and Mazières' homomorphic hash, $h(b) = \prod_i g_i^{b_i} \bmod p$, is the same idea in multiplicative notation ([IEEE S&P 2004](https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf)).

## ***How We Got Here***

---

*Network coding came from information theory, became practical for content distribution in the mid-2000s, picked up cryptographic integrity checks against polluters, and then sat mostly unused until blockchains needed fast, verifiable dissemination of large blobs.*

```mermaid
timeline
    title Network coding, from theory to data availability
    2000 : Network information flow (Ahlswede, Cai, Li, Yeung)
    2003 : Practical network coding, coefficients in headers (Chou, Wu, Jain)
    2004 : Homomorphic hashes for rateless codes (Krohn, Freedman, Mazieres)
    2005 : Avalanche, network-coded file distribution (Gkantsidis, Rodriguez)
    2006 : Random linear network coding (Ho et al.)
    2009 : Signing a linear subspace (Boneh, Freeman, Katz, Waters)
    2025 : RLNC block propagation, RLNC-DAS sketches, sampling by coding (Grundei et al.)
    2026 : Homomorphic signatures for RLNC on ethresear.ch; mump2p on Ethereum mainnet
```

- **2000, the theorem.** Coding at nodes can beat routing for multicast ([Ahlswede et al.](https://web.stanford.edu/class/ee388/REFS/ahlswede2000network.pdf)).
- **2003 to 2006, making it practical.** Coefficient vectors travel in packet headers ([Chou, Wu, Jain](https://www.microsoft.com/en-us/research/?p=156310)); random coefficients chosen locally suffice ([Ho et al.](https://authors.library.caltech.edu/5107)). The same theory reached storage repair through regenerating codes (Dimakis et al., covered in [[Erasure Coding]]).
- **2004 to 2005, content distribution meets attackers.** Krohn et al. verified rateless-code blocks on the fly with homomorphic hashes: about 2.05 ms per 16 KB block with batched verification on a 3.0 GHz Pentium 4, versus 0.28 ms for SHA-1, but the per-file hash list must come from a trusted source ([paper](https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf)). Microsoft's Avalanche simulations showed network coding cutting expected download time by more than 20 to 30% versus coding only at the server, and by more than 2 to 3x versus unencoded blocks ([Gkantsidis and Rodriguez, INFOCOM 2005](https://www.microsoft.com/en-us/research/publication/network-coding-for-large-scale-content-distribution/)).
- **2008 to 2009, signatures for subspaces.** Boneh, Freeman, Katz and Waters gave signatures where a signature on a subspace authenticates exactly its vectors, with constant public key and per-packet overhead, and proved a lower bound showing that is essentially optimal ([ePrint 2008/316, PKC 2009](https://eprint.iacr.org/2008/316)).
- **2018 to 2025, DAS on fixed codes.** Data availability sampling grew up on Reed-Solomon with Merkle roots, then KZG; see [[Data Availability Sampling]] and [[Erasure Code Commitments]].
- **2025, RLNC returns.** In January potuz proposed RLNC with Pedersen commitments for Ethereum block and blob propagation. In May fradamt proposed cell-level propagation with vertical coding, including an RLNC + KZG variant where recoded cells verify by KZG linearity. In June Nashatyrev sketched a full DAS design on RLNC. In September Optimum published OptimumP2P and the "sampling by coding" paper ([OptimumP2P](https://arxiv.org/html/2508.04833v3); [arXiv 2509.21586](https://arxiv.org/abs/2509.21586), revised April 29, 2026).
- **2026, integrity and deployment.** In February Boneh, Wagner and Zapico, then Herold, wrote up homomorphic signatures and coefficient-overhead reductions for RLNC on ethresear.ch. On October 20, Optimum's mump2p went live on mainnet for block delivery.

## ***How It Works***

---

*Two uses share one toolkit: sampling (prove the data exists by answering random combinations) and dissemination (spread the data by forwarding fresh combinations). Both stand or fall on how a receiver authenticates a combination.*

### Sampling by Coding, RLNC-DAS

Grundei et al. arrange the data as a matrix $V \in \mathbb{F}^{m \times n}$ and publish a Pedersen vector commitment to each row. A sample is interactive ([arXiv 2509.21586](https://arxiv.org/html/2509.21586v1)):

```mermaid
sequenceDiagram
    participant P as Producer
    participant C as Claimer (holds V)
    participant L as Light node (verifier)
    P->>L: row commitments C_1..C_m (Pedersen)
    L->>C: random coefficient vector c in F^n
    C->>L: omega = V c (one coded column, m symbols)
    L->>C: p random projection vectors
    C->>L: inner product arguments for p_i^T V c
    L->>L: check arguments against homomorphic row commitments and p_i^T omega
    Note over L: any failure means unavailable
```

- **No redundancy stored.** The claimer keeps only the uncoded $V$ and computes $Vc$ per request; their Table 2 shows 0.0 B storage overhead against 96 MB for the rate-1/4 schemes.
- **Proof size.** Inner product arguments make download grow with $\log N$, traded for more verifier computation ([Grundei, Jan 2026](https://ethresear.ch/t/using-rateless-coding-for-das/23839)).
- **Assumptions.** The claimer cannot link requests from the same verifier (anonymity) and commits to which shares it will answer before sampling starts (non-adaptivity). Soundness relies on enough other verifiers sampling the same data. Adaptive or scheduling adversaries are left to future work, and the authors list the concrete protocol as assuming the claimer holds all of $V$.

This is the same shape as a compact proof of retrievability: a random linear challenge answered with one combination and checked against homomorphic per-block authenticators (see [[Proofs of Storage and Retrievability]]). The difference is that here the authenticators are public commitments from the producer, and many anonymous verifiers sample in parallel.

### Why One Coded Sample Is Worth Many Indexed Ones

$$
\Pr[\text{miss}]_{\text{indexed, rate } r} \approx r^{\,s}\ \text{(1D)}, \qquad \Pr[\text{miss}]_{\text{RLNC}} \le q^{-s}
$$

*In words:* with a fixed code, a withholder can hide just enough that each indexed sample has about an $r$ chance of landing on something still served; with on-demand coding, a claimer missing even one dimension of the data can answer a random combination correctly only by guessing a field element ([Grundei, Jan 2026](https://ethresear.ch/t/using-rateless-coding-for-das/23839); Theorem 4.1 in [the paper](https://arxiv.org/html/2509.21586v1) gives $1/q^s$ under its assumptions).

*Worked example* (this note's arithmetic, target about $10^{-9}$):

| Scheme | Per-sample miss | Samples needed |
|---|---|---|
| 1D rate 1/2 (PeerDAS-like) | 1/2 | 30 ($2^{-30} \approx 9.3 \times 10^{-10}$) |
| 2D rate 1/4, withholder hides ~1/4 | ~3/4 | 73 ($0.75^{73} \approx 7.6 \times 10^{-10}$) |
| RLNC over $\mathbb{F}_{2^{16}}$ | $2^{-16}$ | 2 ($2^{-32} \approx 2.3 \times 10^{-10}$) |

The 73 matches the paper's headline ("one RLNC sample vs about 73 2D-RS samples at $r = 0.25$"); the paper's Section 3.2.2 gives 33 RS and 70 LDPC samples at a looser $10^{-4}$ target. Its "undecodability" figures say the same thing from the other side: with 1-byte coefficients a malicious claimer must withhold 99.6% of samples, with 2-byte coefficients 99.998%.

Table 2 of the paper, 32 MB of data at $P_f \le 10^{-9}$:

| Scheme | Sampling cost | Commitment | Storage overhead | Trusted setup |
|---|---|---|---|---|
| 2D-RS + Merkle | 57 kB | 32.0 kB | 96.0 MB | No (needs fraud-proof auditor) |
| 2D-RS + KZG | 38.8 kB | 8.0 kB | 96.0 MB | Yes |
| LDPC + CMT | 736.1 kB | 8.0 kB | 96.0 MB | No (needs auditor) |
| RLNC ($m = 16$), Pedersen | 4.9 kB | 0.5 kB | 0.0 B | No |

The text quotes 5.4 kB for RLNC (about 9x less than 2D-RS + KZG, 140x less than LDPC + CMT) while the table says 4.9 kB; these are simulated download costs, not a deployed implementation (v1 figures).

### Collective Custody With Recoded Vectors

On-demand sampling still needs claimers that hold everything. Nashatyrev's sketch spreads custody instead ([ethresear.ch, Jun 2025](https://ethresear.ch/t/alternative-das-concept-based-on-rlnc/22651)):

- Split the data into $N = S^2$ vectors and put a Pedersen commitment of $32N$ bytes in the block (2 KB at $S = 8$, 8 KB at $S = 16$, 32 KB at $S = 32$, 128 KB at $S = 64$).
- A node receives pseudo-random combinations from peers, with coefficients derived from its node ID and a sequence number, plus the sender's basis in reduced row echelon form so possession can be checked. It keeps sampling until its basis spans all $N$ dimensions and it holds at least $S$ custody vectors, then recodes custody vectors for peers that have not yet sent it anything.
- Each node stores about $1/S$ of the data; any $S$ honest nodes that completed sampling can rebuild it; the total disseminated, custodied and sampled is about 1x the data plus coefficients, versus 2x for PeerDAS and 4x for FullDAS (author's estimates).

The catch is coefficients. With 256-bit coefficients, message overhead on 32 MB is 3.13% at $S = 8$ but 100% at $S = 16$; only 1-bit or 8-bit coefficients keep larger $S$ affordable, and whether an elliptic curve over a field with such a small subfield is secure is doubtful: the author notes recent discussions suggesting it is not. He calls $S \ge 64$ infeasible and $S = 8$ the practical limit without small coefficients. In the replies, Médard pointed to Ho et al.'s Schwartz-Zippel proof for the "enough honest nodes can recover" statement.

**Repair is the point.** A node that lost custody vectors does not need *those* vectors back. Any fresh combinations that bring its basis back to the right dimension will do, and they verify against the same block commitment. This is the property [[Erasure Code Commitments]] calls repairability, obtained here by linearity rather than by rebuilding exact cells.

### RLNC Block Propagation

Potuz's proposal for Ethereum blocks ([ethresear.ch, Jan 2025](https://ethresear.ch/t/faster-block-blob-propagation-in-ethereum/21370)):

1. Split a ~110 KB block into $N = 10$ chunks of about 352 elements of the Ristretto scalar field.
2. Commit to each chunk with Pedersen; sign the hash of the $N$ commitments once with BLS. Every message carries the commitments, the signature and its coefficients, about $64N$ = 640 bytes, roughly 6% of an 11 KB chunk (this note's arithmetic).
3. The proposer sends one random combination to each of about 40 peers instead of the full block to about 8.
4. A relay verifies a chunk *before* forwarding it, recodes from what it holds, and forwards. Receivers cache the first good signature, so it is one BLS check per block.
5. Decode after $N$ independent chunks.

Measured single-threaded on an Apple M4 Pro: proposer commitments 25.6 ms, per-chunk verification 2.7 ms, recoding 0.25 ms, full decode 2.5 ms (an Intel i7-8550U roughly doubles each). In a 10,000-node simulation, [[Gossipsub and Its Successors|gossipsub]] with degree 6 takes 7 hops and RLNC with degree 80 takes 3, using about 5% of the bandwidth and 57% of the hops. Potuz models time as $T_{\text{gossip}} = 7(L + B/X)$ and $T_{\text{RLNC}} = 3(L + B/10X)$ for per-hop latency $L$, block size $B$ and bandwidth $X$.

*Worked example* (illustrative inputs in that model): $L = 50$ ms, $B = 110$ KB, $X = 25$ MB/s gives $7 \times 54.4 = 381$ ms for gossipsub and $3 \times 50.4 = 151$ ms for RLNC. With small blocks, hop count dominates; for blobs, bandwidth does.

```mermaid
flowchart LR
    P["Proposer: chunks v1..vN, Pedersen C1..CN, BLS sig"] -->|"c.v to ~40 peers"| A[Relay A]
    P --> B[Relay B]
    A -->|"verify vs sum c_i C_i, then recode"| D[Node D]
    B -->|"verify, recode"| D
    A --> E[Node E]
    D -->|"rank N reached"| X["Decode block"]
```

Optimum's OptimumP2P ("Galois Gossip") builds the same pattern into libp2p as a gossipsub replacement: the publisher splits a message into $k$ pieces and emits $k \cdot p$ coded shards, relays forward fresh combinations after a threshold, any $k$ shards decode; messages are signed and pollution is handled by a separate "Rugby" protocol ([arXiv 2508.04833](https://arxiv.org/html/2508.04833v3)). Its production form is mump2p (see Where It Is Now). Non-RLNC coded propagation (RaptorCast, Turbine) is in [[Erasure-Coded Block Propagation]].

### Three Ways to Authenticate a Recoded Share

| Approach | Per-packet overhead | Receiver cost | Recoding by relays | Post-quantum | Source |
|---|---|---|---|---|---|
| Per-vector Pedersen commitments + one signature | $N$ commitments + $N$ coefficients | ~$2M$ group operations | Yes | No | [potuz](https://ethresear.ch/t/faster-block-blob-propagation-in-ethereum/21370), [BWZ](https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072) |
| Linearly homomorphic signature (BFKW) | 1 G2 element + $N$ coefficients | $M$ G1 operations + 2 pairings | Yes, relays combine signatures | No (co-CDH) | [Boneh, Wagner, Zapico](https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072) |
| KZG cell proofs (RLNC + KZG) | Combined proof + scalar vector | Pairing check vs combined commitment | Yes, by KZG linearity | No | [fradamt](https://ethresear.ch/t/improving-column-propagation-with-cell-centric-erasure-network-coding/22298) |
| Merkle roots of fixed cells | Path per cell | Hashes | No: only committed cells verify | Hashes only | [fradamt](https://ethresear.ch/t/improving-column-propagation-with-cell-centric-erasure-network-coding/22298) |

Notes on the table:

- **BFKW** signs vectors much like BLS signs messages: signing costs $M$ hashes to G2 for an $M$-dimensional vector, and each signature carries a per-slot identifier so signatures from different blocks cannot be combined. It needs a large prime field, while fast RLNC libraries often use extension fields like $\mathbb{F}_{2^8}$.
- **Batch vs packet checks.** Grundei argued in the same thread that generation-level checks can be cheaper when fewer than about 3% of packets are poisoned, while packet-level verification catches bad packets immediately and makes it easy to blame the sender.
- **Coefficient overhead is the other half.** Herold shows the coefficient vector costs about as much as the signature overhead, so removing coefficients alone saves under half; his best trick, sparse coefficient sets that exploit what the receiver already holds, cuts it to about $N - k$ field elements plus some bits, but does not compound across hops ([ethresear.ch, Feb 2026](https://ethresear.ch/t/rlnc-optimizations/24149)).
- **Krohn-style homomorphic hashes** verify too, but need a trusted per-file hash list and are discrete-log based ([paper](https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf)). Post-quantum candidates for this table are compared in [[Post-Quantum Homomorphic Authentication]].

### Fixed-Rate Codes vs RLNC Side by Side

| | Fixed-rate RS + KZG (PeerDAS) | RLNC on demand (Grundei et al.) | RLNC collective custody (Nashatyrev) |
|---|---|---|---|
| What is committed | Extended codeword cells | Uncoded rows | Uncoded vectors ($N = S^2$) |
| Sample | Fixed cell + proof | Fresh combination + IPA | Fresh combination from peers |
| Miss probability per sample | ~$r$ | $\le 1/q$ | Not analyzed as a sample |
| Stored redundancy | $1/r$ times | None | ~1x total, $1/S$ per node |
| Repair | Rebuild exact cell, recompute proof | Not needed (claimer holds all) | Any fresh combination |
| Trusted setup | Yes | No | No |
| Post-quantum | No | No | No |
| Status | Ethereum mainnet since Dec 2025 | Paper (v2 Apr 2026) | ethresear.ch sketch |

## ***Where It Is Now***

---

*As of December 12, 2026: RLNC runs in production for Ethereum block delivery through an opt-in sidecar, the data-availability designs remain papers and forum sketches, and the open blocker for any protocol adoption is a post-quantum way to verify recoded shares.*

- **mump2p on mainnet.** Optimum's sidecar went live October 20, 2026, alongside Prysm, Lighthouse, Teku, Nimbus and Lodestar, with gossipsub as fallback. At launch, 16 node operators with about 22,000 validator keys (over 1.4 million ETH, about 3.2% of stake) used it; Optimum reported 7.8% of staked ETH by November 3 ([crypto.news, Nov 10, 2026](https://crypto.news/ethereum-p2p-protocol-mump2p-faster-block-delivery/); [KuCoin](https://www.kucoin.com/news/flash/optimum-s-mump2p-protocol-speeds-up-ethereum-block-propagation-by-2-42x)).
- **Its numbers are contested.** Company-reported figures range from 2.42x to "two to four times" faster delivery and 7.88x lower arrival variance; an analysis of 50,292 slots found a 335 ms average lead; Lido's testnet evaluation measured arrivals 407 ms sooner over 180,327 slots. An independent StereumLabs test on 36 mainnet nodes found no statistically significant improvement, which Optimum attributed to its acceleration helping untreated nodes too (same sources). Reporting describes RLNC on blocks only, not blobs or data columns; the RLNC library's source is visible but not reusable, and access needs an Optimum API key ([KuCoin](https://www.kucoin.com/news/flash/optimum-s-mump2p-protocol-speeds-up-ethereum-block-propagation-by-2-42x)).
- **Not in the protocol.** Ethereum's data availability is still PeerDAS (Reed-Solomon cells, KZG proofs), and its Hegota headliner is frame transactions (FOCIL was declined on December 10, 2026, per [ethereum.org](https://ethereum.org/roadmap/hegota/)), not a new DAS code (see [[Erasure Code Commitments]] and [[Data Availability Sampling]]).
- **Research state.** Sampling by coding: arXiv v2, April 29, 2026, no venue listed ([arXiv](https://arxiv.org/abs/2509.21586)). Integrity: BFKW signatures and coefficient optimizations written up February 2026, both explicitly not post-quantum. Collective custody: a June 2025 sketch with five open problems, including whether small-subfield curves are secure.

## ***Trade-offs & Open Problems***

---

*RLNC buys stronger samples, no stored redundancy and painless repair. It pays in large coefficients, commitments that grow with the number of pieces, interactive proofs, and cryptography a quantum computer would break.*

- **Post-quantum verification of recoded shares.** Pedersen, KZG and BFKW all rest on discrete-log or pairing assumptions; the BFKW authors call an efficient post-quantum linearly homomorphic signature for RLNC an open question. Meanwhile the hash-based code commitments, the usual post-quantum candidates (FRIDA, ZODA, Merkle cells), do not let relays mint verifiable shares ([[Erasure Code Commitments]]). This is the central tension: the property that makes RLNC useful is linearity, and hashes destroy it. Lattice schemes keep linearity only for short vectors, so they work over $\mathbb{F}_2$ with a bounded number of combinations; homomorphic MACs and delayed checksums are the other post-quantum routes (see [[Post-Quantum Homomorphic Authentication]]).
- **Field size mismatch.** Security wants ~255-bit prime fields, so each coefficient is 32 bytes; fast RLNC wants $\mathbb{F}_{2^8}$. Small coefficients cut overhead but weaken analysis or, for small-subfield curves, may be insecure ([Nashatyrev](https://ethresear.ch/t/alternative-das-concept-based-on-rlnc/22651), [Herold](https://ethresear.ch/t/rlnc-optimizations/24149)).
- **Commitments grow with pieces.** Per-vector commitments cost $32N$ bytes; with $N = S^2$ that is quadratic in the sharding factor, capping practical $S$ near 8 to 32.
- **Who holds the data.** On-demand sampling proves the *queried claimer* can answer; it assumes claimers hold everything and pushes computation onto them per sample. Spreading custody brings back the questions fixed codes answer structurally: do basis vectors spread evenly across honest nodes under Byzantine behavior?
- **Adversary model.** Grundei et al. assume anonymous, non-adaptive claimers; adaptive or delaying claimers are future work. Fixed-code DAS has the same anonymity dependence (see [[Data Availability Sampling]]), but its analysis is older and more tested.
- **Latency vs. verification.** Every relay must verify before forwarding or pollution spreads; at 2.7 ms per chunk that is small next to network hops, but nodes that forward only after finishing their own sampling add latency (Nashatyrev). Batched checks are cheaper but let a node accept a whole bad batch first.
- **Privacy.** Coefficients chosen from a small set could reveal which node a chunk came from; field-wide random coefficients avoid it at a bandwidth cost (potuz thread).
- **Measurement.** Production gains are mostly company-reported, and the one independent mainnet test disagreed. Load-tested, client-diverse measurements are missing.

## ***Resources***

---

*Theory first, then the integrity papers, then the 2025 to 2026 proposals and deployment reports.*

**Theory**
- [Network Information Flow](https://web.stanford.edu/class/ee388/REFS/ahlswede2000network.pdf): Ahlswede, Cai, Li, Yeung, IEEE Trans. IT 46(4), 2000.
- [A Random Linear Network Coding Approach to Multicast](https://www.comp.nus.edu.sg/~bleong/publications/itrandom-final.pdf): Ho, Médard, Koetter, Karger, Effros, Shi, Leong, IEEE Trans. IT 52(10), 2006 ([abstract](https://authors.library.caltech.edu/5107)).
- [Practical Network Coding](https://www.microsoft.com/en-us/research/?p=156310): Chou, Wu, Jain, Allerton 2003.
- [Network Coding for Large Scale Content Distribution](https://www.microsoft.com/en-us/research/publication/network-coding-for-large-scale-content-distribution/): Gkantsidis, Rodriguez, INFOCOM 2005 (Avalanche).

**Integrity**
- [On-the-Fly Verification of Rateless Erasure Codes](https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf): Krohn, Freedman, Mazières, IEEE S&P 2004 ([page](https://www.cs.princeton.edu/~mfreed/research/authcodes-ieee04.html)).
- [Signing a Linear Subspace](https://eprint.iacr.org/2008/316): Boneh, Freeman, Katz, Waters, PKC 2009.
- [Linearly-homomorphic signatures for RLNC](https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072): Boneh, Wagner, Zapico, ethresear.ch, Feb 2026.
- [RLNC Optimizations](https://ethresear.ch/t/rlnc-optimizations/24149): Herold, ethresear.ch, Feb 2026.

**Data availability and propagation**
- [From Indexing to Coding: A New Paradigm for Data Availability Sampling](https://arxiv.org/html/2509.21586v1): Grundei, Rajasekaran, Konwar, Médard, 2025, v2 Apr 2026 ([abstract](https://arxiv.org/abs/2509.21586)).
- [Using Rateless Coding for DAS](https://ethresear.ch/t/using-rateless-coding-for-das/23839): Grundei, ethresear.ch, Jan 2026, with Nashatyrev's replies.
- [Alternative DAS concept based on RLNC](https://ethresear.ch/t/alternative-das-concept-based-on-rlnc/22651): Nashatyrev, ethresear.ch, Jun 2025.
- [Faster block/blob propagation in Ethereum](https://ethresear.ch/t/faster-block-blob-propagation-in-ethereum/21370): potuz, ethresear.ch, Jan 2025.
- [Improving column propagation with cell-centric erasure/network coding](https://ethresear.ch/t/improving-column-propagation-with-cell-centric-erasure-network-coding/22298): fradamt, ethresear.ch, May 2025.
- [OptimumP2P: Fast and Reliable Gossiping in P2P Networks](https://arxiv.org/html/2508.04833v3): Nicolaou et al., 2025.

**Deployment reporting (company figures, read with care)**
- [crypto.news, Nov 10, 2026](https://crypto.news/ethereum-p2p-protocol-mump2p-faster-block-delivery/): mump2p launch, adoption, and the StereumLabs test.
- [KuCoin news flash](https://www.kucoin.com/news/flash/optimum-s-mump2p-protocol-speeds-up-ethereum-block-propagation-by-2-42x): launch figures and caveats.

## ***Related Notes***

---

*The code side is in the storage notes, the commitment side in the commitment note, and the dissemination side in the gossip and broadcast notes.*

- [[Erasure Coding]]: fixed-rate codes, MDS codes, and regenerating codes, network coding's storage branch.
- [[Erasure Code Commitments]]: code binding and repairability; RLNC is one of the repair routes compared there.
- [[Data Availability Sampling]]: PeerDAS, Celestia and Walrus, the fixed-code designs RLNC-DAS competes with.
- [[Proofs of Storage and Retrievability]]: random linear challenges with homomorphic tags, the same check pointed at one server.
- [[Post-Quantum Homomorphic Authentication]]: lattice signatures, homomorphic MACs and delayed checksums for recoded shares without discrete logs or pairings.
- [[Gossipsub and Its Successors]]: the gossipsub layer that RLNC propagation replaces or supplements; [[Gossip and Membership]] has the epidemic basics.
- [[Reliable Broadcast]] and [[Erasure-Coded Consensus]]: coded dissemination with agreement on top.
- [[Set Reconciliation]]: rateless IBLTs, the same "stream coded symbols until the receiver can decode" idea for set differences.
- [[Anti-Entropy and Repair]]: repairing missing pieces, which recoding makes position-free.
- [[Byzantine Fault Tolerance]] and [[Proof-of-Stake Consensus]]: the adversary and the chains that need this.
- [[Authenticated Data Structures]]: Merkle paths, sparse trees and accumulators, the general form of the per-piece proofs used here.
- Planned: [[Erasure-Coded Block Propagation]], [[Verifiable Information Dispersal]].
- [[Network Simulation for Protocol Design]]: how coded broadcast is compared with gossipsub in Shadow and in-process harnesses.
- [[Broadcast Authentication and Delayed Key Disclosure]] — TESLA-style delayed disclosure, the timing idea behind DART's delayed checksums against pollution.
