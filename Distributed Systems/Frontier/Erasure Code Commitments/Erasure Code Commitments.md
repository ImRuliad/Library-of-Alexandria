---
aliases:
  - Erasure Code Commitment
  - Code Commitments
  - FRIDA
  - ZODA
  - Repairable Data Availability
  - DAS with Repair
tags:
  - distributed-systems
  - frontier
  - data-availability
  - erasure-coding
  - cryptography
  - commitments
  - blockchain
status: complete
sources:
  - https://eprint.iacr.org/2023/1079
  - https://eprint.iacr.org/2023/1079.pdf
  - https://cic.iacr.org/p/1/4/34/pdf
  - https://eprint.iacr.org/2024/248
  - https://eprint.iacr.org/2024/248.pdf
  - https://eprint.iacr.org/2025/034
  - https://eprint.iacr.org/2025/034.pdf
  - https://eprint.iacr.org/2026/1055
  - https://arxiv.org/pdf/2611.39309v1
  - https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf
  - https://eprint.iacr.org/2023/033
  - https://eprint.iacr.org/2024/1362
  - https://eprint.iacr.org/2025/1683
  - https://eprint.iacr.org/2025/1414
  - https://eprint.iacr.org/2025/1851
  - https://ethresear.ch/t/revisiting-secure-das-in-one-and-two-dimensions/22762
  - https://ethereum-magicians.org/t/hegota-headliner-partial-reconstruction-and-2d-peerdas/27652
  - https://ethereum.org/en/roadmap/hegota/
  - https://ethresear.ch/t/alternatives-to-2d-reed-solomon-codes-in-das/24639
  - https://arxiv.org/html/2509.21586v1
  - https://eprint.iacr.org/2025/918
  - https://eprint.iacr.org/2025/2292
  - https://ethereum.github.io/consensus-specs/specs/_features/eip7594/polynomial-commitments-sampling
  - https://eips.ethereum.org/EIPS/eip-7594
  - https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978
  - https://ethresear.ch/t/leanda-design-and-benchmark/25642
  - https://www.kucoin.com/blog/ethereum-eip-8479-post-quantum-peerdas-variable-size-blobs
  - https://forum.celestia.org/t/using-zoda-in-celestia/1863
  - https://blog.celestia.org/introducing-fibre-1tb-s-of-blockspace/
  - https://cryptobriefing.com/celestia-activates-fibre-validator-uploads-rollups/
  - https://docs.celestia.org/operate/maintenance/network-upgrades/
  - https://arxiv.org/abs/1809.09044v5
created: 2026-12-12
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Code Commitment Promises|What a Code Commitment Promises]]
    - [[#Why a Merkle Root Is Not Enough|Why a Merkle Root Is Not Enough]]
    - [[#From a Code Commitment to Sampling|From a Code Commitment to Sampling]]
    - [[#Repairability|Repairability]]
    - [[#Proximity Proofs in One Page|Proximity Proofs in One Page]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#KZG Cells, the PeerDAS Construction|KZG Cells, the PeerDAS Construction]]
    - [[#Tensor KZG, the Danksharding Construction|Tensor KZG, the Danksharding Construction]]
    - [[#Hash-Based Interleaved Codes|Hash-Based Interleaved Codes]]
    - [[#FRIDA, Commitments From FRI|FRIDA, Commitments From FRI]]
    - [[#ZODA, Samples That Prove Themselves|ZODA, Samples That Prove Themselves]]
    - [[#Locally Testable Codes and a One-Hash Commitment|Locally Testable Codes and a One-Hash Commitment]]
    - [[#Codes Built for Repair|Codes Built for Repair]]
    - [[#Repair Inside the Network|Repair Inside the Network]]
    - [[#The Schemes Side by Side|The Schemes Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*An erasure code commitment is a short fingerprint of erasure-coded data that lets anyone open one piece at a time and be sure every piece they see belongs to the same codeword. It is the cryptographic core of [[Data Availability Sampling]]: the sampling math only works if the publisher cannot hand different samplers pieces of different data.*

- **What it adds over a hash:** a Merkle root pins each position (position binding) but not the *code*: a publisher can commit to a word that is not a codeword, so different subsets decode to different data. A code commitment adds *code binding*: every set of valid openings agrees with one codeword ([Hall-Andersen, Simkin, Wagner, CIC 2024](https://eprint.iacr.org/2023/1079)).
- **Three families:** pairing-based polynomial commitments (KZG, used by Ethereum's PeerDAS: 48-byte commitments and proofs, a trusted setup, not post-quantum); hash-based commitments with a proximity proof (FRIDA from FRI, the "Hash" interleaved code; no setup, built only from hashes, kilobytes per opening and large commitments); and tensor-code schemes where the samples prove themselves (ZODA; no setup, essentially no extra data).
- **The catch that decides deployment:** *repairability*, whether a symbol someone rebuilt from others still verifies against the original commitment. KZG has it; FRIDA and ZODA do not, which is why Ethereum's post-quantum design, LeanDA, proves the encoding with a SNARK over Merkle-committed rows instead ([ethresear.ch, Aug 2026](https://ethresear.ch/t/leanda-design-and-benchmark/25642)).
- **As of December 2026:** PeerDAS on Ethereum mainnet still runs on KZG; Celestia's Fibre, live on mainnet since the v10 upgrade on October 20, 2026, uses a ZODA-based encoding with validator signatures rather than sampling; post-quantum PeerDAS is a draft EIP.

## ***The Problem***

---

*Sampling turns "is anything missing?" into "is more than half missing?", but only if the pieces really are a codeword. A code commitment is what makes a malicious publisher unable to break that premise.*

[[Data Availability Sampling]] extends data with a rate-1/2 [[Erasure Coding|erasure code]] so that any half of the extended symbols rebuilds the rest; a withholder then has to hide more than half, and a few random samples catch it. That argument has a hidden assumption: the extended symbols form a *valid* codeword. If they do not, three things go wrong:

- **Inconsistent reconstruction.** Two groups of honest nodes holding different halves decode two different messages, and both groups believe the data was available ([Hall-Andersen et al.](https://eprint.iacr.org/2023/1079.pdf)).
- **Wasted samples.** A sampler that checks only "did I get the symbol I asked for, with a valid Merkle path?" learns nothing about whether its symbol is on the same codeword as anyone else's.
- **No local check.** Deciding "is this a codeword?" from scratch means downloading enough to decode, which is exactly the download that sampling was supposed to avoid.

The 2018 answer was fraud proofs: commit with Merkle roots, and let a full node that finds a bad row broadcast a proof of it ([Al-Bassam, Sonnino, Buterin](https://arxiv.org/abs/1809.09044v5)). That needs a waiting period and at least one honest full node who looks. The question this note follows is the other answer: can the *commitment itself* make it impossible to open anything that is not part of one codeword, so a sample is self-certifying?

## ***Foundations***

---

*Five ideas: the two binding properties, why plain hashing fails the second, the compiler that turns any code commitment into a sampling protocol, the repair property that turned out to matter in practice, and the proximity proofs that let hash-based schemes check "close to a codeword" without reading it all.*

### What a Code Commitment Promises

Fix an erasure code $\mathcal{C}$ that maps $k$ message symbols to $n$ codeword symbols and can rebuild the message from any $t$ symbols (for Reed-Solomon, $t = k$). An erasure code commitment has four algorithms: Setup, Com (commit to a message's codeword), Open (produce a proof $\pi_i$ for position $i$) and Ver ([Hall-Andersen et al., §6.1](https://eprint.iacr.org/2023/1079.pdf); the same definition is restated in [FRIDA](https://eprint.iacr.org/2024/248.pdf)).

$$
\textbf{Position binding:}\quad \Pr\big[\mathsf{Ver}(C, i, y, \pi) = \mathsf{Ver}(C, i, y', \pi') = 1 \;\wedge\; y \neq y'\big] \le \mathrm{negl}
$$

$$
\textbf{Code binding:}\quad \text{for any accepted openings } \{(i, y_i)\}_{i \in S}:\;\; \exists\, c \in \mathcal{C} \text{ with } c_i = y_i \;\; \forall i \in S
$$

*In words:* no position can be opened two ways, and whatever the publisher manages to open, however adversarially chosen, fits one codeword. Together they give *reconstruction binding* (Lemma 2 in the paper): any $t$ or more valid openings determine one message, so two groups of nodes cannot rebuild different data.

The definition generalizes two familiar objects ([Hall-Andersen et al.](https://eprint.iacr.org/2023/1079.pdf)):

| Special case | The code | What binding means |
|---|---|---|
| Vector commitment (e.g. a Merkle root) | Identity code, $n = k$ | Code binding is automatic: every vector is a codeword |
| Polynomial commitment (e.g. KZG) | Reed-Solomon: evaluations of a degree-$<k$ polynomial | Every opening is an evaluation of the one committed polynomial |
| Erasure code commitment | Any code with reconstruction threshold $t$ | Openings are consistent with one codeword of *that* code |

### Why a Merkle Root Is Not Enough

*Worked example.* Take the smallest Reed-Solomon code: a message $(a, b)$ is the line $p(x) = a + bx$, and the codeword is $p(1), p(2), p(3), p(4)$; any 2 points rebuild the line ($k = t = 2$, $n = 4$).

- Honest data $p(x) = 1 + x$ gives the codeword $(2, 3, 4, 5)$.
- A malicious publisher builds a Merkle tree over $(2, 3, 4, 9)$ and publishes the root.
- A node sampling positions 1 and 2 gets $2, 3$ with valid Merkle paths and decodes $p(x) = 1 + x$.
- A node sampling positions 3 and 4 gets $4, 9$, also with valid paths, and decodes the line through $(3,4)$ and $(4,9)$: $p(x) = -11 + 5x$.

Both nodes accepted, both can rebuild "the" data, and they disagree. The Merkle root is position binding (nobody can open position 4 as anything but 9) but not code binding. Every construction below is a different way to rule out $(2, 3, 4, 9)$: make it impossible to commit to it (KZG commits to a polynomial, not a list), make it impossible to open it (a proximity proof rejects words far from the code), or make samplers check it jointly (ZODA's row and column cross-checks).

### From a Code Commitment to Sampling

Hall-Andersen, Simkin and Wagner defined data availability sampling as a cryptographic primitive (Setup, Encode, a two-stage verifier, and an extractor Ext) with three properties: *completeness* (honest data is accepted and recovered), *soundness* (if enough clients accept, Ext recovers the data, against a fully adaptive publisher) and *consistency* (Ext never recovers two different messages from one commitment). They then gave a generic compiler ([§6.3](https://eprint.iacr.org/2023/1079.pdf)):

```mermaid
flowchart LR
    D[Data, k symbols] --> E[Encode with code C, n symbols]
    E --> CM[Commit with an erasure code commitment]
    CM --> H[Header carries commitment]
    H --> S1[Client 1 samples indices, checks openings]
    H --> S2[Client 2 samples indices, checks openings]
    H --> S3[Client q ...]
    S1 --> X[Extractor pools accepted openings]
    S2 --> X
    S3 --> X
    X -->|at least t distinct positions| R[Decode: one message, by reconstruction binding]
```

The compiler's analysis depends on how clients pick indices (with replacement, without replacement, or in segments); each choice has a quality that sets how many clients are needed. The point of the framework is modularity: prove a code commitment secure once, and the sampling protocol inherits soundness and consistency. Wagner and Zapico later used it to document PeerDAS's security ([eprint 2024/1362](https://eprint.iacr.org/2024/1362)), and a 2025 paper proved PeerDAS secure in the standard model under the ARSDH assumption, without the algebraic group model ([Wagner and Zapico, eprint 2025/1683](https://eprint.iacr.org/2025/1683)).

### Repairability

Sampling proves the data *can* be rebuilt. Production systems also need the rebuilt pieces to flow back into the network: in PeerDAS, a node holding 64 of 128 columns rebuilds the rest and republishes them, and every other node then verifies those columns exactly as if the proposer had sent them ([[Data Availability Sampling]]). LeanDA's authors define the property as: "reconstructed symbols can be reinserted into the network and verify with respect to the (potentially maliciously generated) commitment", and note that it "ensures that parties will eventually agree on whether data is available or not" ([ethresear.ch, Aug 2026](https://ethresear.ch/t/leanda-design-and-benchmark/25642)).

*Back to the worked example* (this is an illustration, not taken from the sources): a node holding positions 1 and 2 decodes $1 + x$ and re-encodes position 4 as $5$. Under a hash commitment over $(2, 3, 4, 9)$, the rebuilt $5$ cannot be opened against the root, so it cannot be republished with a proof. Code binding still holds (nobody *opened* a bad value), but the healing step fails. Under KZG there is no "leaf 4" to disagree with: the commitment is to the polynomial, any symbol rebuilt from valid openings is an evaluation of it, and anyone can compute its proof from the data and the public setup.

That gap is why repairability became a design criterion. The LeanDA post states plainly that FRIDA and ZODA "do not satisfy" it while KZG does, and that without it "one would have to significantly adapt the surrounding protocol" (same source). Boneh, Neu, Nikolaenko and Partap gave the first definitional framework for local repair in DAS, saying the question of repairing incomplete shares "has not been formally studied" before ([eprint 2025/1414](https://eprint.iacr.org/2025/1414), received August 2025, revised November 30, 2025; its PDF refused this note's fetch, so the formal definitions are not summarized here).

Two things have to be rebuilt, and they are different jobs:

| Job | What it needs | Who can do it |
|---|---|---|
| Rebuild the *values* | Enough valid symbols to decode (any $k$ of $n$ for Reed-Solomon) | Anyone with the symbols: this is ordinary [[Erasure Coding]] |
| Rebuild the *proofs* | A way to make an opening for the new symbol that the original commitment accepts | Depends on the scheme: KZG yes from public parameters, a Merkle root only if the leaf already matches, FRIDA and ZODA no |

The phrase "potentially maliciously generated" is the crux. With an honest publisher almost any scheme can be patched, because the publisher can simply resend. The property earns its keep when the publisher is the attacker: a scheme is repairable only if *the commitment itself* forces every rebuilt symbol to verify, so a publisher cannot create a commitment under which half the network can sample but nobody can heal.

### Proximity Proofs in One Page

Hash-based schemes cannot commit to a polynomial directly; they commit to a list of symbols with a Merkle tree and then *prove* the list is close to a codeword. An *interactive oracle proof of proximity* (IOPP) does this for Reed-Solomon codes. FRI, the IOPP behind most STARKs, works by folding:

$$
f(X) = f_{\text{even}}(X^2) + X \cdot f_{\text{odd}}(X^2) \quad\longrightarrow\quad f'(Y) = f_{\text{even}}(Y) + \alpha \cdot f_{\text{odd}}(Y)
$$

*In words:* split the committed function into its even and odd parts, combine them with a random challenge $\alpha$, and you get a function of half the degree on half the domain. Commit to that with a new Merkle root, fold again, and after $\log$ rounds the function is small enough to send outright. The verifier spot-checks a few positions: at each one it checks that consecutive layers are consistent with the folding rule. If the original list was far from any low-degree polynomial, some check fails with high probability.

*Worked example:* $f(X) = 3 + 2X + 5X^2 + X^3$ (degree 3). Then $f_{\text{even}}(Y) = 3 + 5Y$ and $f_{\text{odd}}(Y) = 2 + Y$. With $\alpha = 4$, $f'(Y) = 3 + 5Y + 4(2 + Y) = 11 + 9Y$, degree 1. One more fold leaves a constant. A list that was not a degree-3 polynomial would not fold into consistent lower-degree layers at the spot-checked points.

FRIDA's observation is that "any IOPP meeting an additional consistency criterion" (the paper's opening-consistency property) can be turned into an erasure code commitment ([FRIDA, CRYPTO 2024](https://eprint.iacr.org/2024/248)). Loosely, and in this note's words rather than the paper's: the symbols a client is shown when it queries a position must agree with the one codeword that the proximity proof vouches for, not just pass the folding checks.

## ***How We Got Here***

---

*Polynomial commitments came first and were adopted because they fit Reed-Solomon codes perfectly. The formal notion of a code commitment arrived in 2023, and since then the field has been searching for something without a trusted setup that is still small, fast and repairable.*

```mermaid
timeline
    title Erasure code commitments
    2010 : KZG constant-size polynomial commitments
    2018 : Merkle roots plus bad-encoding fraud proofs for 2D sampling
    2023 : Fast amortized KZG proofs (FK20) published
         : Foundations of DAS defines erasure code commitments
    2024 : FRIDA, code commitments from FRI (CRYPTO)
         : PeerDAS cryptography documented
    2025 : ZODA, tensor codes with self-proving samples
         : Accidental Computer, DAS doubling as a polynomial commitment
         : DAS with Repair, PeerDAS proven without the AGM
         : Ethereum PeerDAS on mainnet with KZG cells
    2026 : Celestia Fibre on a ZODA-based encoding (mainnet with v10, Oct 20)
         : FRIDA beyond unique decoding, LeanDA, post-quantum PeerDAS draft
         : Locally testable codes with a one-hash commitment
```

- **2010, KZG.** Kate, Zaverucha and Goldberg's commitment opens any evaluation of a polynomial with one group element ([ASIACRYPT 2010](https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf)). Because a Reed-Solomon codeword *is* a list of evaluations, KZG is code binding for free.
- **2018, fraud proofs.** The founding DAS paper used Merkle roots per row and column and let full nodes prove bad encodings after the fact ([Al-Bassam et al.](https://arxiv.org/abs/1809.09044v5)); Celestia's L1 still works this way.
- **2023, fast proofs and a definition.** Feist and Khovratovich published how to compute $n$ KZG proofs for one polynomial in superlinear but near-linear time with FFTs over Toeplitz matrices ([eprint 2023/033](https://eprint.iacr.org/2023/033)); the PeerDAS spec names this "FK20" as the fast path. Hall-Andersen, Simkin and Wagner named the primitive, proved the KZG and tensor constructions secure, and proposed hash-based ones ([eprint 2023/1079](https://eprint.iacr.org/2023/1079)).
- **2024-2025, no trusted setup.** FRIDA ([eprint 2024/248](https://eprint.iacr.org/2024/248)) and ZODA ([eprint 2025/034](https://eprint.iacr.org/2025/034)) removed the setup and pairings. Evans and Angeris then showed the same encoding work can double as a multilinear polynomial commitment over the block's data, for proving computation over it at near-zero extra prover cost ([The Accidental Computer, eprint 2025/918](https://eprint.iacr.org/2025/918)).
- **2026, deployment and repair.** Celestia shipped a ZODA-based protocol; Ethereum researchers concluded FRIDA and ZODA are not repairable and designed LeanDA around SNARK-proved encoding instead ([ethresear.ch](https://ethresear.ch/t/leanda-design-and-benchmark/25642)).

## ***How It Works***

---

*Each construction answers "how does a verifier know this symbol is on the codeword?" differently: by algebra (KZG), by a proximity proof over Merkle-committed layers (FRIDA), by cross-checking rows against columns (ZODA), or by local parity checks of a locally testable code. The costs move between commitment size, bytes per sample, encoding time and trust.*

### KZG Cells, the PeerDAS Construction

PeerDAS treats each blob as 4,096 evaluations of a polynomial $p$ of degree below 4,096, extends it to 8,192 evaluations, and cuts the extension into 128 *cells* of 64 field elements; each cell is the set of evaluations on one coset $H_j$ of a size-64 multiplicative subgroup ([PeerDAS sampling spec](https://ethereum.github.io/consensus-specs/specs/_features/eip7594/polynomial-commitments-sampling), [[Data Availability Sampling]]). One KZG commitment covers the whole blob, and each cell gets one *multi-proof*:

$$
I_j = \text{interpolant of the 64 cell values on } H_j,\qquad Z_j(X) = \prod_{h \in H_j} (X - h),\qquad \pi_j = \Big[\tfrac{p(\tau) - I_j(\tau)}{Z_j(\tau)}\Big]_1
$$

$$
\text{accept cell } j \iff e\big(C - [I_j(\tau)]_1,\; [1]_2\big) = e\big(\pi_j,\; [Z_j(\tau)]_2\big)
$$

*In words:* the 64 claimed values are right exactly when $p - I_j$ vanishes on the whole coset, i.e. is divisible by $Z_j$; the proof is that quotient evaluated at the secret $\tau$, and the pairing checks the division without revealing $\tau$. (This is the standard KZG multi-opening; the spec computes "a multi-proof for each coset".) For a coset $H_j = h_j \langle \omega \rangle$ of size 64, $Z_j(X) = X^{64} - h_j^{64}$, so the verifier's right-hand side is cheap.

*Worked sizes* (derived from the spec's parameters and 48-byte BLS12-381 points, which the spec's verification functions take as `Bytes48`):

| Per blob | Size |
|---|---|
| Raw data | 4,096 × 32 B = 128 KiB |
| Extended data | 8,192 × 32 B = 256 KiB, 128 cells of 2 KiB |
| Commitment | 48 B |
| Cell proofs | 128 × 48 B = 6 KiB, about 2.3% of the extended data |

Three engineering facts shape deployment:

- **Proving cost.** The spec's reference `compute_cells_and_kzg_proofs` is "an inefficient O(n^2) algorithm" and points implementers to FK20's $O(n \log n)$ ([spec](https://ethereum.github.io/consensus-specs/specs/_features/eip7594/polynomial-commitments-sampling)). Since Fusaka the blob's *sender* computes all cell proofs and ships them in the transaction wrapper, because doing it for every blob at block-building time is too slow ([EIP-7594](https://eips.ethereum.org/EIPS/eip-7594)). Measured serially in May 2026, c-kzg-4844 takes 183 ms per blob for cells plus proofs without precomputation (121 ms with a 96 MiB table), and the Constantine library 141 ms (99 ms with a 24 MiB table); batch-verifying 8,192 cells takes 440 ms and 381 ms ([ethresear.ch, May 2026](https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978)).
- **Repair.** `recover_cells_and_kzg_proofs` needs at least half the cells, rebuilds the polynomial with FFTs, checks the rebuilt values match the cells it was given, and *recomputes proofs for the missing cells* ([spec](https://ethereum.github.io/consensus-specs/specs/_features/eip7594/polynomial-commitments-sampling)). That is repairability in one function: no secret and no help from the proposer is needed. It costs 137 ms per blob in c-kzg-4844 and 97 ms in Constantine ([ethresear.ch](https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978)).
- **Trust.** The powers of $\tau$ come from Ethereum's 2023 ceremony; security holds if one contributor destroyed their share ([[Data Availability Sampling#KZG in One Page|KZG in One Page]]). Pairings fall to a quantum computer running Shor's algorithm.

### Tensor KZG, the Danksharding Construction

Ethereum's original full-sharding plan used a two-dimensional code. In Hall-Andersen et al.'s version, the data matrix $M$ is encoded row-wise, $Y = M G_r^{\top}$, and each *column* of $Y$ is committed separately with KZG, so the commitment is one 48-byte point per column. Because KZG is linear, a verifier can check that the column commitments themselves form a codeword of the row code: pick random $a$, set $h = H^{\top} a$ from the row code's parity-check matrix $H$, and check $\sum_j h_j \cdot \mathrm{com}_j$ equals a commitment to zero, which checks every parity constraint at once with high probability. A sample at matrix position $(i, j)$ is a KZG opening of entry $i$ in column $j$. The paper notes this construction "was envisioned by Ethereum" but lacked a security proof, and supplies one ([§8](https://eprint.iacr.org/2023/1079.pdf)). The commitment grows with $\sqrt{\text{data}}$: at 32 MB of data, FRIDA's comparison puts it at 39.22 KB, with 0.10 KB per query ([FRIDA, Table 2](https://eprint.iacr.org/2024/248.pdf)).

### Hash-Based Interleaved Codes

The first hash-only construction in Hall-Andersen et al. ("Hash") works on an interleaved code ([§9.1](https://eprint.iacr.org/2023/1079.pdf)). Write the data as a $k \times k$ matrix $M$, encode every row ($X = MG^{\top}$), and hash every column: $h_j = H(X_j)$. From the hashes derive a random matrix $R$ and publish $W = RX$, a few random linear combinations of the rows, each of which must itself be a codeword; then derive a random set $J$ of $L$ columns from $(h, W)$ and reveal them. The commitment is all of that: the column hashes, $W$ and the revealed columns. A sample *is* a full column $X_j$, checked by hashing it and confirming that $R X_j$ equals column $j$ of $W$, so no separate proof travels with it. Because $R$ and $J$ are fixed only after the columns are hashed, a publisher whose rows are far from codewords cannot make $W$ consistent with them. It needs only collision-resistant hashing and a random oracle, so no trusted setup, but the commitment is $O(\lambda\sqrt{D})$: 1,448 KB at 32 MB of data and 2,896 KB at 128 MB ([FRIDA, Tables 1 and 2](https://eprint.iacr.org/2024/248.pdf)). A homomorphic-hash variant shrinks the commitment at the cost of public-key operations and a large field (§9.2).

### FRIDA, Commitments From FRI

FRIDA (Hall-Andersen, Simkin, Wagner, CRYPTO 2024) applies the "IOPP with opening consistency is a code commitment" compiler to batched FRI ([eprint 2024/248](https://eprint.iacr.org/2024/248.pdf)):

1. **Encode** the data as a Reed-Solomon codeword over a smooth multiplicative subgroup (rate 1/4 in the evaluation).
2. **Commit phase.** Fold the codeword with challenges derived by hashing the transcript; commit to each folded layer with a Merkle root; send the last layer in full. Batching first takes a random linear combination of several polynomials.
3. **Commitment** = all layer roots, the final layer, and precomputed answers for a fixed number of FRI query repetitions.
4. **Open position $j$:** the client's query selects $j$; the response is the symbol plus Merkle paths for that position in every layer.
5. **Verify:** check every path against its root and every fold against the layer below.

The win is asymptotic: commitment $O(\lambda^2 \log^2 D)$ and opening $O(\lambda \log^2 D)$, polylogarithmic in the data instead of $\sqrt{D}$. The price is encoding: about 1 GB of encoding work for 32 MB of data and 4.4 GB for 128 MB, against 128 MB and 512 MB for Hash (same tables, evaluated at 40 bits of statistical security plus 20 bits from grinding, over a $2^{128}$ field):

| 32 MB of data | Commitment | Per query | Total communication to reconstruct |
|---|---|---|---|
| Merkle (identity code) | 0.03 KB | 0.71 KB | 7,089.80 MB |
| Tensor (2D KZG) | 39.22 KB | 0.10 KB | 456.52 MB |
| Hash | 1,448.45 KB | 11.32 KB | 55.32 MB |
| FRIDA | 464.83 KB | 3.94 KB | 444.34 MB |

*How to read it:* "Merkle" with no coding needs every symbol sampled, so total traffic explodes; Hash has a huge commitment but the least total traffic; FRIDA trades a mid-size commitment for small, setup-free openings. At 1 MB, FRIDA's total is 7.60 MB against Hash's 1.76 MB, so FRIDA's polylog advantage only pays off at large data sizes.

In May 2026 Mohnblatt and Wagner extended FRIDA's analysis past the unique-decoding radius of the code, using a new "opening consistency with assign" property and a recent FRI analysis under mutual correlated agreement, which yields smaller commitments "for free", with no change to the compiler ([eprint 2026/1055](https://eprint.iacr.org/2026/1055)). The abstract gives no concrete sizes.

### ZODA, Samples That Prove Themselves

ZODA (Evans, Mohnblatt, Angeris, Bain Capital Crypto, 2025) starts from the 2D tensor code that Celestia already uses and changes it slightly so that the rows and columns a sampler downloads *are* the proof ([eprint 2025/034](https://eprint.iacr.org/2025/034.pdf)):

1. Data is a matrix $\tilde{X}$. Encode its columns with a row code $G$ (Reed-Solomon, rate 1/2): $X = G\tilde{X}$. Commit to the rows of $X$ with a Merkle tree.
2. Derive a random vector $\bar{r}$ from that commitment (Fiat-Shamir) and form the diagonal matrix $D_{\bar r}$.
3. Compute $Y = \tilde{X} D_{\bar r} G'^{\top}$ (scale the columns, then encode the rows with a column code $G'$) and $Z = GY$. Commit to the columns of $Y$ and to $Z$.
4. A sampler picks random rows $S$ and columns $S'$, downloads $X_S$ and the columns $y_j$, and checks

$$
X_S\, D_{\bar r}\, g'_j \;=\; (G\, y_j)_S \quad \forall j \in S', \qquad Z_{ij} = g_i^{\top} y_j \quad \forall i \in S,\, j \in S'
$$

*In words:* each sampled row, scaled by the public random diagonal and pushed through the column code, must agree with the sampled column pushed through the row code, at exactly the sampled positions. A publisher who encoded inconsistently cannot make random rows and random columns agree, because the scaling was fixed only after the rows were committed.

Soundness has two terms: a sparsity error $p \le (1 - q/m)^{|S|}$, which with the paper's parameters is $(3/4)^{|S|}$, and a subspace-check error at most $m/|\mathbb{F}|$, negligible over a $2^{128}$ field. *Worked example:* $\log_2(3/4) \approx -0.415$, so $|S| = 17$ gives $2^{-7.05}$, $|S| = 51$ gives $2^{-21.2}$, and $|S| = 193$ gives $2^{-80.1}$, matching the paper's choices of 17, 51 and 193 samples for $2^{-7}$, $2^{-20}$ and $2^{-80}$.

"Zero overhead" means the encoder does no work beyond the tensor encoding and the samplers download nothing beyond the rows and columns (plus Merkle paths), which are themselves usable for decoding. At 1 TiB of data the paper's comparison puts ZODA at about 1.5 GiB per node and a network-inefficiency factor of 4.0x, against 2.2 GiB and 8.1x for 2D KZG; FRIDA and element-wise KZG need far less per node (1.9 MiB and 13 MiB) but far more nodes, factors of 2,147x and 7,567x. It needs no trusted setup and is "plausibly post-quantum secure" (same source). The paper relies on honest nodes relaying proofs of failed checks to their peers.

### Locally Testable Codes and a One-Hash Commitment

A November 2026 preprint by Zhang, Huang, Zhang and Hu pushes the commitment down to a single Merkle root of $O(\lambda)$ bits ([arXiv 2611.39309](https://arxiv.org/pdf/2611.39309v1)):

- **The code.** A family of *locally testable codes* built from intersecting $D$-symbol "lines" in a left-right tensor geometry (after Dinur et al. and Panteleev and Kalachev), over any fixed field, any rate below 1, positive relative distance; encoding is $O(N \log N)$ and recovery from partial observations $O(N)$.
- **Sampling.** Each client picks one random line, downloads its $D$ symbols with Merkle authentication, and checks the line's own parity equations. A passing local check alone does not show the word is a codeword; the guarantee is *collective*.
- **Extraction.** Pool all authenticated observations and run a checked recovery that outputs a message only if the result is a codeword within budgets of unobserved and disagreeing positions. $O(N/D + \lambda)$ clients suffice, with errors at most $2^{-\lambda}$ in the classical random-oracle model.

| | Hash | FRIDA | LTC (this work) |
|---|---|---|---|
| Commitment (bits) | $\lambda\sqrt{K}$ | $\lambda^2 \log^2 K$ | $\lambda$ |
| Bits per draw | $\sqrt{K}$ | $\lambda \log^2 K$ | $\lambda \log K$ |
| Total draws needed | $\sqrt{K} + \lambda$ | $K + \lambda$ | $K + \lambda$ |

*Worked example* from the paper's illustrative configuration: lines of $D = 8{,}193$ symbols over $\mathbb{F}_{2^{64}}$, a codeword of about 134 million symbols, about 100,000 draws. Each client then receives $8{,}193 \times 8 \text{ B} \approx 64$ KiB plus a Merkle multiproof; the codeword is about 1 GiB, and 100,000 draws move about 6 GiB in total (these two totals are derived here, not quoted). The paper makes no post-quantum claim and does not compare against KZG.

### Codes Built for Repair

Two lines of work design the *code* around repair rather than bolting repair onto the commitment:

- **Multiplicity codes.** Boneh, Neu, Nikolaenko and Partap give a DAS scheme from locally correctable multiplicity codes with a multivariate polynomial commitment that supports partial-derivative openings, batch opening and recomputing opening proofs from a few others. Compared with PeerDAS they report lower storage overhead, repair bandwidth and coordination, at slightly higher dispersal cost and sampling bandwidth ([eprint 2025/1414](https://eprint.iacr.org/2025/1414)). The paper notes the techniques also apply to [[Verifiable Information Dispersal]].
- **Tamo-Barg groups.** LR-DAS commits to the groups of a Tamo-Barg locally recoverable codeword so that any verifier can derive each group's commitment as a public linear combination; a node holding any $r$ values of a group can produce valid openings for the whole group. For a fixed withholding pattern at $1 - 2^{-128}$ detection, the authors report the samples a light client needs falling from 991 to 218 against a product code, with 3.91 times the minimum distance; security is in the algebraic group model ([Cho et al., eprint 2025/1851](https://eprint.iacr.org/2025/1851), latest revision November 2026). The locally repairable codes behind both ideas are covered in [[Erasure Coding]].

### Repair Inside the Network

The cryptography decides *whether* a rebuilt symbol can carry a valid proof; the network design decides *who* rebuilds it and how much they must download first. Ethereum's debate in 2025 and 2026 is the clearest case.

**1D PeerDAS today.** Each blob is a row of 128 cells; nodes custody columns (one cell from every blob). Healing a missing column means rebuilding every row it crosses, and a row needs 64 of its 128 cells, so in practice nodes holding at least 64 columns, mostly large-stake supernodes, do the work ([[Data Availability Sampling]]).

**Partial reconstruction.** Rebuild one row at a time instead. A node gathers cells of row $i$ from a row topic, decodes, recomputes the missing cells' KZG proofs, and pushes each rebuilt cell into the column topic it belongs to. Wagner and D'Amato's July 2025 analysis notes the weakness in 1D: with no vertical redundancy, "we need every row topic to successfully perform its reconstruction duties", so one attacked row topic blocks the whole job; in 2D, a row with enough cells or a column with enough cells can each be rebuilt independently, with "no need for a central supernode" ([ethresear.ch, Jul 2025](https://ethresear.ch/t/revisiting-secure-das-in-one-and-two-dimensions/22762)).

```mermaid
sequenceDiagram
    participant RT as Row topic i
    participant N as Node with custody columns
    participant CT as Column topic j
    participant V as Custodian of column j
    RT->>N: cells (i, *) from peers, at least 64 of 128
    N->>N: decode row i, rebuild missing cells
    N->>N: recompute KZG proof for each rebuilt cell
    N->>CT: cell (i, j) + proof
    CT->>V: cell (i, j) + proof
    V->>V: verify against blob commitment C_i, same check as a proposer's cell
```

*Worked example* (illustrative numbers on PeerDAS parameters): row 7 has 128 cells and 40 nodes each custody 4 columns, so 160 column slots, with overlap. After a withholding attack, 70 distinct cells of row 7 reach the row topic. Any node seeing them decodes the degree-below-4,096 polynomial, evaluates the other 58 cells, computes their 58 multi-proofs from the public setup, and publishes them. A custodian of column 93 that never got cell $(7, 93)$ accepts it with the same pairing check it would apply to the proposer's version. Had there been only 63 cells in the whole network, no node could rebuild the row, and sampling should have caught that: at most 49% of row 7 existed.

$$
\text{row } i \text{ repairable} \iff \big|\{\, j : \text{cell } (i,j) \text{ held by some honest node} \,\}\big| \ge 64
$$

*In words:* in 1D the repair condition is per row, and it must hold for every row at once; 2D adds a second chance through columns.

**The 2D PeerDAS proposal.** A February 2026 Hegota headliner proposal (by leobago) adds row custody, row topics, cell-level messaging and a native 2D design, building rows locally with `getBlobsV3` from the mempool for about 90% of blobs, and extending columns "off the critical path" ([Ethereum Magicians](https://ethereum-magicians.org/t/hegota-headliner-partial-reconstruction-and-2d-peerdas/27652)). In reply, cskiraly argued row-based reconstruction does not need 2D encoding at all: row encoding already exists, and feeding rebuilt rows back into column channels is "already implemented in the FullDAS prototype"; the second dimension mainly buys cheaper sampling and need not be a second Reed-Solomon code (same thread). As of ethereum.org's Hegota page (updated October 16, 2026), the two scheduled headliners are FOCIL and frame transactions; neither partial reconstruction nor 2D PeerDAS is listed ([ethereum.org](https://ethereum.org/en/roadmap/hegota/)).

**Other codes.** Birenjith (ethresear.ch handle), with Emanuele Viterbo and Dankrad Feist, propose block circulant codes whose local codes are stacked 1D Reed-Solomon codes, so they "fit KZG commitments", and report beating 2D Reed-Solomon on tolerable erasures at the same rate, at the cost of much larger local codes ([ethresear.ch, Apr 2026](https://ethresear.ch/t/alternatives-to-2d-reed-solomon-codes-in-das/24639)). Random linear network coding takes another route: commit to the *uncoded* data and let anyone recode fresh coded symbols; its authors cite RLNC's "composability and repairability" but do not analyze whether recoded shares verify against the commitment ([Grundei et al., Optimum](https://arxiv.org/html/2509.21586v1)). Other proposals answer that: with per-vector Pedersen commitments or KZG, a recoded share verifies against the original commitments by linearity, and linearly homomorphic signatures do the same with one group element per packet, none of them post-quantum (see [[Network Coding for Data Availability]]; the post-quantum options and why lattices only partly fit are in [[Post-Quantum Homomorphic Authentication]]).

**Repair path, scheme by scheme.**

| Scheme | How a repairer makes a verifying proof | Source |
|---|---|---|
| KZG cells (PeerDAS) | Recompute the multi-proof from the polynomial and public setup; 97 to 137 ms per blob | Spec, ethresear.ch |
| Merkle root + fraud proofs | Path works only if the rebuilt leaf equals the committed one; a bad encoding is caught by fraud proof instead | [[Data Availability Sampling]] |
| FRIDA, ZODA | No way stated; LeanDA's authors call both not repairable | LeanDA post |
| LeanDA | Rows are SNARK-proved codewords, so a correctly rebuilt cell should hash to its committed digest and pass its column path (this note's inference; the post states the property but not the steps) | LeanDA post |
| Multiplicity codes | Opening proofs at a point are recomputed from a few other proofs | eprint 2025/1414 |
| LR-DAS | Any $r$ values of a group yield openings for the whole group, no auxiliary data | eprint 2025/1851 |
| RLNC | Recompute nothing: a recoded share checks against $\sum_i c_i C_i$ of per-vector Pedersen or KZG commitments, or carries a combined homomorphic signature; not post-quantum | [[Network Coding for Data Availability]] |

### The Schemes Side by Side

| | KZG cells (PeerDAS) | Tensor KZG | Merkle + fraud proofs | Hash | FRIDA | ZODA | LTC one-hash |
|---|---|---|---|---|---|---|---|
| Code binding from | Algebra (pairings) | Algebra + homomorphism | Nobody until a fraud proof | Random row combination | FRI proximity proof | Row-column cross-checks | Pooled local tests |
| Trusted setup | Yes | Yes | No | No | No | No | No |
| Post-quantum | No | No | Hashes only | Hashes only, not analyzed | Hashes only, not claimed in the abstract | "Plausibly" (paper's word) | Not claimed |
| Commitment | 48 B per blob | 48 B per column, $O(\sqrt{D})$ | One root | $O(\lambda\sqrt{D})$, MBs | $O(\lambda^2\log^2 D)$, ~0.5 MB | 3 Merkle roots | $O(\lambda)$ |
| Per sample | Cell + 48 B | ~0.1 KB | Share + path | A full column, ~11 KB | ~4 KB | Rows/columns, no extra proof | Line + multiproof |
| Repairable | Yes | Yes | After fraud window | No (as argued above) | No | No | Not discussed |
| In production | Ethereum (Dec 2025) | No | Celestia L1 | No | No | Celestia Fibre (Oct 2026) | No |

Sizes for Tensor, Hash and FRIDA are FRIDA's figures at 32 MB; "Repairable" for FRIDA and ZODA is the LeanDA authors' statement; for Hash it follows from the same Merkle argument and is not stated in a source.

## ***Where It Is Now***

---

*As of December 12, 2026: KZG still carries Ethereum's sampling, a ZODA-based protocol carries part of Celestia's traffic without sampling, and the post-quantum replacement for KZG is a draft that avoids code commitments altogether by proving the encoding with a SNARK.*

- **Ethereum: KZG cells in production.** PeerDAS has run on mainnet with KZG cell proofs since December 3, 2025 ([[Data Availability Sampling]]). Its security now has a standard-model proof under ARSDH ([eprint 2025/1683](https://eprint.iacr.org/2025/1683)). Library work continues to cut proof costs: Constantine's May 2026 PeerDAS support reports about 30% less time than c-kzg-4844 with 4x smaller precomputation tables ([ethresear.ch](https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978)).
- **Ethereum: LeanDA.** Meng, Wagner, Kadianakis and Risitano's August 2026 design replaces KZG with Reed-Solomon over the KoalaBear quintic extension field at rate 1/2, Poseidon hashes for cell, row and column digests, Merkle roots for rows and columns, and a LeanVM proof that every row is a valid codeword ("encode + prove"). It rejects FRIDA and ZODA for lacking repairability. On one Intel i9-14900 the best profile proves about 907 KiB/s and reaches about 620 KiB/s full DAS throughput under a 50 Mbps model; an AMD EPYC server reaches about 1,183 and 791 KiB/s ([ethresear.ch, Aug 6, 2026](https://ethresear.ch/t/leanda-design-and-benchmark/25642)). That is well under a megabyte per second of proving, so blob throughput, not just security, is the open question.
- **Ethereum: a post-quantum PeerDAS draft.** According to a KuCoin explainer, EIP-8479 (Draft, Core, created October 26, 2026 by Francesco Risitano, Thomas Coratger and Tom Wambsgans) would replace KZG commitments and cell proofs with Keccak-256 Merkle commitments and LeanDA STARK proofs and allow blobs from 2 KiB to 512 KiB in power-of-two steps while keeping 128 columns ([KuCoin, Nov 2026](https://www.kucoin.com/blog/ethereum-eip-8479-post-quantum-peerdas-variable-size-blobs)). The EIP page itself did not load for this note, so these details are unconfirmed at the source.
- **Celestia: ZODA in Fibre, not in sampling.** Celestia's L1 still uses Merkle roots and bad-encoding fraud proofs. A December 2024 forum proposal to use ZODA so light nodes could skip the fraud-proof window remained research, with no CIP ([Celestia forum](https://forum.celestia.org/t/using-zoda-in-celestia/1863)). Instead, Fibre, announced January 13, 2026, runs a ZODA-based encoding beside the L1: users send encoded pieces to validators, collect their signatures, and post the signatures and blob commitment on the L1; the blob is recoverable from any one third of honest validators, and the post claims encoding "up to 881x faster than KZG-based protocols" and 1 Tb/s across 498 machines in a test ([Celestia blog](https://blog.celestia.org/introducing-fibre-1tb-s-of-blockspace/)). Fibre went live with the v10 upgrade, activated October 20, 2026, with blobs up to 128 MiB and up to 200 Fibre submissions per block at launch ([Crypto Briefing](https://cryptobriefing.com/celestia-activates-fibre-validator-uploads-rollups/), [Celestia docs](https://docs.celestia.org/operate/maintenance/network-upgrades/); the docs give the v10 date but do not tie Fibre to it, the Fibre-at-v10 link is the news report's). That makes Fibre a committee attestation like EigenDA's, not sampling ([[Data Availability Sampling#Committees Instead of Sampling|Committees Instead of Sampling]]).
- **Avail: FRI-Binius.** FRIVail builds DAS on the FRI-Binius polynomial commitment, using FRI's built-in Reed-Solomon structure, with three ways to aggregate per-row proofs, one fully post-quantum and one a hybrid with KZG ([eprint 2025/2292](https://eprint.iacr.org/2025/2292), revised March 2026). The abstract gives no numbers.
- **Ethereum: who repairs.** Partial reconstruction and 2D PeerDAS were proposed as a Hegota headliner in February 2026 but are not among the changes scheduled for Hegota on ethereum.org's page as of December 2026, which now leads with frame transactions after FOCIL was declined on December 10; mainnet repair in 1D PeerDAS still leans on supernodes ([Ethereum Magicians](https://ethereum-magicians.org/t/hegota-headliner-partial-reconstruction-and-2d-peerdas/27652), [ethereum.org](https://ethereum.org/roadmap/hegota/)).
- **Theory.** FRIDA beyond unique decoding (May 2026), the one-hash LTC construction (November 2026) and LR-DAS's derived group commitments (revised November 2026) are all preprints.

## ***Trade-offs & Open Problems***

---

*There is no scheme that is small, fast, setup-free, post-quantum and repairable at once. Each production system picked two or three of those and paid for the rest with network design.*

| Choice | Gains | Costs |
|---|---|---|
| KZG | Tiny commitments and proofs, algebraic repair, instant binding | Trusted setup, pairings, not post-quantum, proving cost on the sender |
| Hash + proximity proof (Hash, FRIDA) | No setup, hashes only (no pairings for a quantum computer to break) | Large commitments (Hash) or heavy encoding (FRIDA), no repair |
| Self-proving samples (ZODA) | No setup, no extra data, fast encoding | Bigger samples per node, needs honest relaying of failed checks, no repair |
| SNARK-proved encoding (LeanDA) | Hash-based, and designed to keep the repairability PeerDAS assumes | Proving throughput under 1 MiB/s on one machine today |
| Fraud proofs | Cheapest to produce | A waiting period and an honest full node |
| Committee signatures (Fibre, EigenDA) | Highest throughput | Clients trust a stake threshold instead of checking |

Open problems:

- **Repairable without pairings.** LeanDA buys repairability with a SNARK per row; whether a hash-based code commitment can be repairable directly, or with locally recoverable codes like LR-DAS, without a setup, is open in the sources read here.
- **Repair without supernodes.** Row-level partial reconstruction spreads healing across ordinary nodes, but in 1D every row topic has to succeed; whether Ethereum adds a second dimension, a different code (block circulant, locally recoverable) or only row topics is unsettled as of December 2026.
- **Proving speed.** A post-quantum PeerDAS needs blob senders or builders to prove encodings at network speed; LeanDA's own benchmark is about 0.9 MiB/s at best ([ethresear.ch](https://ethresear.ch/t/leanda-design-and-benchmark/25642)).
- **Concrete security of FRI.** FRIDA's sizes depend on how tightly FRI's soundness is analyzed; the 2026 improvement came from a better FRI analysis rather than a new protocol ([eprint 2026/1055](https://eprint.iacr.org/2026/1055)).
- **Commitments that compute.** The Accidental Computer shows the DA encoding can serve as a polynomial commitment for proofs about the data ([eprint 2025/918](https://eprint.iacr.org/2025/918)); whether chains will run execution proofs over their DA layer this way is untested.
- **Who proves.** Moving KZG proofs to blob senders fixed proposer latency but means every rollup carries the cost; a post-quantum scheme with heavier proving makes that split matter more.

## ***Resources***

---

*The definitions paper first, then each construction's own paper, then Ethereum's specs and the 2026 deployment posts.*

- [Foundations of Data Availability Sampling](https://eprint.iacr.org/2023/1079): Hall-Andersen, Simkin, Wagner, CIC 2024. Defines erasure code commitments and the DAS compiler ([PDF](https://eprint.iacr.org/2023/1079.pdf), [CiC](https://cic.iacr.org/p/1/4/34/pdf)).
- [FRIDA: Data Availability Sampling from FRI](https://eprint.iacr.org/2024/248): Hall-Andersen, Simkin, Wagner, CRYPTO 2024. Tables 1 and 2 are the best cross-scheme comparison.
- [Extending FRIDA Beyond Unique Decoding for Free](https://eprint.iacr.org/2026/1055): Mohnblatt, Wagner, 2026.
- [ZODA: Zero-Overhead Data Availability](https://eprint.iacr.org/2025/034): Evans, Mohnblatt, Angeris, 2025.
- [The Accidental Computer: Polynomial Commitments from Data Availability](https://eprint.iacr.org/2025/918): Evans, Angeris, 2025.
- [Fast-Encodable Locally Testable Codes for Collective Data Availability Sampling](https://arxiv.org/pdf/2611.39309v1): Zhang, Huang, Zhang, Hu, arXiv 2026.
- [Data Availability Sampling with Repair](https://eprint.iacr.org/2025/1414): Boneh, Neu, Nikolaenko, Partap, 2025.
- [Locally Recoverable Data Availability Sampling with Derived Group Commitments](https://eprint.iacr.org/2025/1851): Cho, Seo, Jeong, Kim, 2025-2026.
- [Revisiting Secure DAS in One and Two Dimensions](https://ethresear.ch/t/revisiting-secure-das-in-one-and-two-dimensions/22762): Wagner, D'Amato, ethresear.ch, Jul 2025. Why 1D row repair needs every row topic.
- [Hegota Headliner: Partial Reconstruction and 2D PeerDAS](https://ethereum-magicians.org/t/hegota-headliner-partial-reconstruction-and-2d-peerdas/27652): Ethereum Magicians, Feb 2026, with the FullDAS reply; status from [ethereum.org's Hegota page](https://ethereum.org/en/roadmap/hegota/).
- [Alternatives to 2D Reed-Solomon Codes in DAS](https://ethresear.ch/t/alternatives-to-2d-reed-solomon-codes-in-das/24639): block circulant codes, ethresear.ch, Apr 2026.
- [From Indexing to Coding: A New Paradigm for Data Availability Sampling](https://arxiv.org/html/2509.21586v1): Grundei, Rajasekaran, Konwar, Medard (Optimum), RLNC-based DAS.
- [FRIVail: A Data Availability Scheme based on FRI Binius](https://eprint.iacr.org/2025/2292): Srivastava (Avail), 2025-2026.
- [Constant-Size Commitments to Polynomials and Their Applications](https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf): Kate, Zaverucha, Goldberg, ASIACRYPT 2010.
- [Fast amortized KZG proofs](https://eprint.iacr.org/2023/033): Feist, Khovratovich, 2023.
- [A Documentation of Ethereum's PeerDAS](https://eprint.iacr.org/2024/1362) and [Proving the Security of PeerDAS without the AGM](https://eprint.iacr.org/2025/1683): Wagner, Zapico, 2024 and 2025.
- [EIP-7594: PeerDAS](https://eips.ethereum.org/EIPS/eip-7594) and the [PeerDAS polynomial-commitments-sampling spec](https://ethereum.github.io/consensus-specs/specs/_features/eip7594/polynomial-commitments-sampling).
- [PeerDAS: 30% acceleration for 4x less memory usage](https://ethresear.ch/t/peerdas-30-acceleration-for-4x-less-memory-usage/24978): mratsim (Constantine), ethresear.ch, May 2026.
- [LeanDA: Design and Benchmark](https://ethresear.ch/t/leanda-design-and-benchmark/25642): Meng, Wagner, Kadianakis, Risitano, ethresear.ch, Aug 2026.
- [Ethereum EIP-8479 Explained](https://www.kucoin.com/blog/ethereum-eip-8479-post-quantum-peerdas-variable-size-blobs): KuCoin, Nov 2026 (secondary).
- [Using ZODA in Celestia](https://forum.celestia.org/t/using-zoda-in-celestia/1863), [Introducing Fibre: 1Tb/s of blockspace](https://blog.celestia.org/introducing-fibre-1tb-s-of-blockspace/), [Celestia network upgrades](https://docs.celestia.org/operate/maintenance/network-upgrades/), [Crypto Briefing on Fibre's activation](https://cryptobriefing.com/celestia-activates-fibre-validator-uploads-rollups/).
- [Fraud and Data Availability Proofs](https://arxiv.org/abs/1809.09044v5): Al-Bassam, Sonnino, Buterin, 2018.

## ***Related Notes***

---

*This note is the cryptography under data availability sampling; the coding theory lives in Erasure Coding, and the storage-side cousin is proofs of storage.*

- [[Data Availability Sampling]]: the protocols these commitments make work (PeerDAS, Celestia, Walrus, EigenDA), with the KZG basics.
- [[Erasure Coding]]: Reed-Solomon, MDS and locally repairable codes, the codes being committed to.
- [[Proofs of Storage and Retrievability]]: proving data is *still stored* rather than *was published*, with Merkle and homomorphic tags.
- [[Post-Quantum Homomorphic Authentication]]: why no post-quantum scheme yet verifies recoded shares the way KZG and Pedersen do.
- [[Erasure-Coded Consensus]] and [[Reliable Broadcast]]: coded dispersal inside agreement protocols, where the same "is this a codeword?" question appears.
- [[Byzantine Fault Tolerance]] and [[Proof-of-Stake Consensus]]: the adversary model and the chains that deploy these schemes.
- [[Anti-Entropy and Repair]]: repair in crash-fault systems, where nobody has to prove a rebuilt piece is genuine.
- [[Network Coding for Data Availability]]: RLNC sampling by coding, collective custody and block propagation, where repair is any fresh combination that verifies by linearity.
- [[Authenticated Data Structures]]: Merkle trees, sparse Merkle trees and accumulators for proving reads from an untrusted server, and Ethereum's move to a hash-only binary state tree.
- Planned: [[Verifiable Information Dispersal]].
