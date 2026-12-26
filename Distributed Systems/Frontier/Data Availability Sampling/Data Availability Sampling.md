---
aliases:
  - DAS
  - PeerDAS
  - Data Availability
  - Danksharding
tags:
  - distributed-systems
  - frontier
  - data-availability
  - erasure-coding
  - byzantine
  - blockchain
  - sampling
status: complete
sources:
  - https://arxiv.org/abs/1809.09044v5
  - https://ar5iv.arxiv.org/html/1809.09044
  - https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf
  - https://eprint.iacr.org/2023/1079
  - https://eprint.iacr.org/2024/248.pdf
  - https://eprint.iacr.org/2025/034
  - https://eprint.iacr.org/2026/1055
  - https://arxiv.org/pdf/2611.39309v1
  - https://arxiv.org/abs/2507.00824
  - https://arxiv.org/pdf/2504.13757
  - https://ethereum.github.io/consensus-specs/fulu/partial-columns/p2p-interface/
  - https://eips.ethereum.org/EIPS/eip-7594
  - https://eips.ethereum.org/EIPS/eip-8138
  - https://ethereum.github.io/consensus-specs/specs/fulu/validator
  - https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface
  - https://ethereum.org/en/roadmap/fusaka/peerdas/
  - https://ethereum.org/en/roadmap/dencun/
  - https://blog.ethereum.org/2024/01/23/kzg-wrap
  - https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement
  - https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026
  - https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017
  - https://coinranking.com/news/ethereum-targets-january-26-glamsterdam-mainnet-hoodi-test-december
  - https://ethresear.ch/t/revisiting-secure-das-in-one-and-two-dimensions/22762
  - https://ethereum-magicians.org/t/hegota-headliner-partial-reconstruction-and-2d-peerdas/27652
  - https://ethereum.org/en/roadmap/hegota/
  - https://notes.ethereum.org/@ethpandaops/blob-scaling-2026
  - https://www.theblock.co/news/ecosystems/2026-11-27-ethereum-devs-schedule-glamsterdam-upgrade-hoodi-447051
  - https://bex.co/blog/2026/04/29/bpo2-ethereum-blob-parameter-upgrade-l2-economics
  - https://docs.celestia.org/learn/how-celestia-works/data-availability-layer
  - https://forum.celestia.org/t/celestia-das-reconstruction-simulations-and-light-node-requirements/1891
  - https://blog.celestia.org/matcha/
  - https://docs.celestia.org/operate/maintenance/network-upgrades/
  - https://www.eigenlabs.org/blog/eigenda-v2-core-architecture/
  - https://arxiv.org/abs/2505.05370
  - https://arxiv.org/html/2505.05370v2
  - https://arxiv.org/html/2505.05370v4
  - https://blog.celestia.org/introducing-fibre-1tb-s-of-blockspace/
  - https://cryptobriefing.com/celestia-activates-fibre-validator-uploads-rollups/
  - https://ethereum.org/roadmap/glamsterdam/
  - https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Availability Is Not Validity|Availability Is Not Validity]]
    - [[#Why Erasure Coding Makes Sampling Work|Why Erasure Coding Makes Sampling Work]]
    - [[#Binding the Code, Fraud Proofs or Commitments|Binding the Code, Fraud Proofs or Commitments]]
    - [[#KZG in One Page|KZG in One Page]]
    - [[#What Security Means Here|What Security Means Here]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Two-Dimensional Sampling, the Celestia Design|Two-Dimensional Sampling, the Celestia Design]]
    - [[#EIP-4844, Blobs Without Sampling|EIP-4844, Blobs Without Sampling]]
    - [[#PeerDAS, Columns and Custody|PeerDAS, Columns and Custody]]
    - [[#Worked Example, One Slot at 21 Blobs|Worked Example, One Slot at 21 Blobs]]
    - [[#Blob-Parameter-Only Forks|Blob-Parameter-Only Forks]]
    - [[#Walrus, Availability as Storage|Walrus, Availability as Storage]]
    - [[#Storage Challenges Without Synchrony|Storage Challenges Without Synchrony]]
    - [[#Committees Instead of Sampling|Committees Instead of Sampling]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Data availability sampling lets a node convince itself that a large block of data was really published, without downloading it, by fetching a few random pieces of an erasure-coded version. The coding turns "is a little bit missing?" (hard to detect) into "is more than half missing?" (easy to detect with a few samples), and commitments stop the publisher from cheating on the coding itself.*

- **The problem:** a block producer can publish a header and withhold the data behind it. Nobody can then check or rebuild the state, and nobody can prove the withholding happened. Downloading everything is the classic fix; sampling replaces it.
- **The trick:** extend the data with an [[Erasure Coding|erasure code]] so that any half rebuilds the whole. An attacker must then hide more than half of the extended data, and each random sample has a better than even chance of hitting a hole ([Al-Bassam, Sonnino, Buterin, 2018](https://arxiv.org/abs/1809.09044v5)).
- **In production:** Ethereum's PeerDAS (live since December 3, 2025) splits each slot's extended blob data into 128 columns; a node custodies at least 4 and samples at least 8, checks every cell against KZG commitments, and anyone holding 64 columns rebuilds the rest ([ethereum.org](https://ethereum.org/en/roadmap/fusaka/peerdas/)). Celestia samples a two-dimensional code. Walrus uses a two-dimensional code for long-term storage; its whitepaper adds storage challenges that need no timing assumptions ([Danezis et al.](https://arxiv.org/abs/2505.05370)), though the CCS 2026 version of the paper drops them (see [[Proofs of Storage and Retrievability]]).
- **As of December 2026:** Ethereum still runs at a blob target of 14 and a maximum of 21, set by the second blob-parameter fork on January 7, 2026; the next raise (BPO3) is a draft with no values, and Glamsterdam, which the next raises are tied to, reaches the Hoodi testnet on December 15, 2026 with no mainnet date. The research frontier is cell-level dissemination, two-dimensional PeerDAS and hash-based commitments without a trusted setup.

## ***The Problem***

---

*Every replicated system assumes the data it agrees on can be fetched. In an open, Byzantine network that assumption can be broken on purpose, and the break is invisible to anyone who only checks headers.*

In a crash-fault system like [[Raft]], a committed entry is on a majority of servers by construction. In an open network with [[Byzantine Fault Tolerance|Byzantine]] block producers, a producer can sign a header that commits to data (a Merkle root or polynomial commitment) and simply never send the data. Three things break at once:

- **Validity checks:** a [[Succinct Light Clients|light client]] that trusts fraud proofs from full nodes is safe only if full nodes can see the data to find the fraud. Hidden data cannot be proven fraudulent ([Al-Bassam et al.](https://arxiv.org/abs/1809.09044v5)).
- **Liveness of rollups:** a rollup that posts its transactions to a base layer needs them retrievable so that anyone can rebuild its state and exit. Withheld rollup data can freeze funds.
- **Attribution:** withholding is not a provable fault. If node A says "the producer never sent me chunk 7" and the producer then publishes chunk 7, an observer cannot tell who lied. That is why availability has to be checked *before* a block is accepted, not punished afterwards.

The naive fix, every node downloads every block, caps throughput at what the weakest node you care about can download. With 21 blobs of 128 KiB per 12-second slot, that is 2,688 KiB per slot for every node ([bex.co, Apr 2026](https://bex.co/blog/2026/04/29/bpo2-ethereum-blob-parameter-upgrade-l2-economics)). Data availability sampling asks: can each node download a small fixed fraction and still be nearly certain the whole thing was published?

## ***Foundations***

---

*Four ideas carry the field: availability is a different question from validity; erasure coding amplifies any withholding into a large, easy-to-detect gap; something must stop the producer from publishing a bad encoding; and security is a statement about many nodes at once, not one.*

### Availability Is Not Validity

Availability asks "can every byte the header commits to be downloaded by someone who wants it?" Validity asks "is the content correct?" DAS answers only the first. It also answers it only for a window: Ethereum guarantees blob data for about 18 days (4,096 epochs) and then prunes it ([ethereum.org, Dencun](https://ethereum.org/en/roadmap/dencun/)). DAS proves *publication*, not long-term storage. Long-term storage is a different problem with a different tool (storage proofs and challenges, see [[#Walrus, Availability as Storage|Walrus]] and [[Proofs of Storage and Retrievability]]).

### Why Erasure Coding Makes Sampling Work

Without coding, an attacker hides one byte out of a megabyte and a random sample almost never finds it. With a rate-1/2 Reed-Solomon extension, $k$ chunks become $2k$ and any $k$ of the $2k$ rebuild everything ([[Erasure Coding]]). Hiding one chunk now achieves nothing; to make the data unrecoverable the attacker must hide at least $k + 1$ of the $2k$ chunks, more than half. The original paper's strawman makes the point: one random draw then has a 50% chance of hitting a missing chunk, two draws 75%, three draws 87.5% ([Al-Bassam et al., §5](https://ar5iv.arxiv.org/html/1809.09044)).

For $s$ distinct samples out of $2k$ chunks when the attacker hides the minimum $k + 1$:

$$
\Pr[\text{all } s \text{ samples succeed}] \;=\; \frac{\binom{k-1}{s}}{\binom{2k}{s}} \;<\; \left(\tfrac{1}{2}\right)^{s}
$$

*In words:* each sample is a coin flip the attacker loses at least half the time, and independent-ish flips multiply. *Worked example* with PeerDAS's shape, $2k = 128$ columns: hiding 65 leaves 63; a node sampling 8 distinct columns is fooled with probability $\binom{63}{8} / \binom{128}{8} \approx 0.0027$, about 1 in 370. The bound is per node; many nodes sampling independently is what makes it strong (see [[#What Security Means Here|What Security Means Here]]).

### Binding the Code, Fraud Proofs or Commitments

Sampling assumes the extended data really is a codeword. A dishonest producer could publish $2k$ chunks that are *not* a valid extension; then "any $k$ rebuild the whole" fails, and different subsets rebuild different data. Two answers exist:

| Approach | How a bad encoding is caught | Cost | Used by |
|---|---|---|---|
| Merkle roots + fraud proofs | A full node that rebuilds a row or column and finds it doesn't match its root broadcasts a bad-encoding fraud proof | Small headers; needs a waiting period and at least one honest full node; in 2D the proof is one row or column, $O(\sqrt{n})$ of the data instead of all of it ([Al-Bassam et al.](https://ar5iv.arxiv.org/html/1809.09044)) | Celestia ([docs](https://docs.celestia.org/learn/how-celestia-works/data-availability-layer)) |
| Polynomial commitments (KZG) | Each chunk comes with a proof that it is an evaluation of the committed polynomial, so only valid codewords can be opened | No fraud window; needs a trusted setup and pairing cryptography; proving cost on the producer | Ethereum EIP-4844 and PeerDAS, EigenDA |
| Hash-based [[Erasure Code Commitments|code commitments]] (FRI, tensor codes) | Proximity proofs show the committed data is close to a codeword, or sampled rows and columns cross-check each other | No trusted setup, built only from hashes; larger proofs or commitments, and FRIDA and ZODA lack repairability | Research: FRIDA ([eprint 2024/248](https://eprint.iacr.org/2024/248.pdf)); ZODA ([eprint 2025/034](https://eprint.iacr.org/2025/034)) underlies Celestia's Fibre, a validator-signed protocol live since October 2026, not sampling |

### KZG in One Page

KZG ([Kate, Zaverucha, Goldberg, ASIACRYPT 2010](https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf)) commits to a polynomial $p$ of degree below $d$ with a single group element, using powers of a secret $\tau$ that nobody knows:

$$
C = [\,p(\tau)\,]_1, \qquad q(X) = \frac{p(X) - y}{X - z}, \qquad \pi = [\,q(\tau)\,]_1
$$

$$
\text{accept } (z, y, \pi) \iff e\big(C - [y]_1,\; [1]_2\big) = e\big(\pi,\; [\tau - z]_2\big)
$$

*In words:* $p(z) = y$ exactly when $X - z$ divides $p(X) - y$, so the prover can only produce the quotient $q$ if the claimed value is right; the pairing checks that division "at $\tau$" without anyone learning $\tau$.

*Worked example* (plain integers, pretending $\tau = 5$ is visible): $p(X) = X^2 + 2X + 3$, open at $z = 1$, so $y = 6$. Then $q(X) = (X^2 + 2X - 3)/(X - 1) = X + 3$. Check at $\tau = 5$: $p(5) - y = 38 - 6 = 32$ and $q(5)\cdot(5 - 1) = 8 \cdot 4 = 32$. A cheater claiming $y = 7$ would need $q$ with $q(X)(X-1) = X^2 + 2X - 4$, which has no polynomial solution.

Why this fits DAS: a blob is 4,096 field elements, read as the evaluations of a degree-below-4,096 polynomial. Evaluating the same polynomial at 4,096 more points *is* the Reed-Solomon extension ([ethereum.org](https://ethereum.org/en/roadmap/fusaka/peerdas/)). Because every opened point is checked against one commitment, any cell that verifies lies on the same polynomial, so the extension cannot be inconsistent. The secret $\tau$ came from Ethereum's KZG ceremony: 141,416 contributions over 208 days in 2023, secure if any single contributor was honest ([Ethereum Foundation](https://blog.ethereum.org/2024/01/23/kzg-wrap)).

### What Security Means Here

The per-node bound above is not enough, because the attacker chooses whom to answer. Two effects matter:

- **Selective disclosure:** an attacker can answer the first few nodes' queries fully, so those nodes accept, then go silent. If only a handful of nodes sampled, the chunks they collectively saw may be too few to rebuild the block. The original model therefore needs a *minimum number of honest samplers* whose samples together cover at least half the extended data ([Al-Bassam et al., §3.4](https://ar5iv.arxiv.org/html/1809.09044)). Celestia's 2025 simulations found that about 2.5 to 2.8 times fewer light nodes suffice than the whitepaper estimated: 256 light nodes for 2 MB blocks and 16,384 for 128 MB blocks at 40 samples each, for 99% reconstruction ([Celestia forum, Jan 2025](https://forum.celestia.org/t/celestia-das-reconstruction-simulations-and-light-node-requirements/1891)).
- **Subset soundness:** the attacker picks an $\varepsilon$ fraction of nodes and tries to make *all of them* accept unrecoverable data. An ethresear.ch analysis by Benedikt (b-wagn) and Francesco (fradamt) sets the target at $2^{-30}$ and show the $\varepsilon$-subset term costs 1D PeerDAS about 24x in samples at today's cell size ([ethresear.ch, Jul 2025](https://ethresear.ch/t/revisiting-secure-das-in-one-and-two-dimensions/22762)). EIP-7594's own table, for 10,000 nodes, puts the attacker's success bound at $10^{-20}$ when targeting 2% of nodes and $10^{-306}$ at 5% ([EIP-7594](https://eips.ethereum.org/EIPS/eip-7594)).

Hall-Andersen, Simkin and Wagner gave the first formal definition of DAS as a cryptographic primitive, tied it to *[[Erasure Code Commitments|erasure code commitments]]* (a generalization of vector and polynomial commitments), and proved existing constructions secure ([CIC 2024, eprint 2023/1079](https://eprint.iacr.org/2023/1079)).

## ***How We Got Here***

---

*DAS grew out of light-client security for blockchains, moved through sharding designs that were never shipped, and reached production in Ethereum in two steps: first blobs with full download (2024), then sampling (2025).*

```mermaid
timeline
    title Data availability sampling
    2010 : KZG polynomial commitments
    2018 : Fraud and data availability proofs, 2D Reed-Solomon sampling
    2019 : LazyLedger, a ledger that only orders and publishes data (later Celestia)
    2023 : Ethereum KZG ceremony, 141,416 contributions
         : Foundations of DAS formal definitions
    2024 : EIP-4844 blobs on Ethereum (Dencun, March 13)
         : FRIDA, DAS from FRI without trusted setup
    2025 : Walrus in production (March)
         : EigenDA V2 on mainnet (July)
         : Celestia Matcha (November 24)
         : Ethereum PeerDAS (Fusaka, December 3), BPO1 (December 9)
    2026 : BPO2 to 14 and 21 blobs (January 7)
         : 2D PeerDAS proposed for Hegota, partial columns in clients
```

- **2018, the founding paper.** Al-Bassam, Sonnino and Buterin combined fraud proofs with random sampling over a 2D Reed-Solomon code, replacing an honest-majority assumption with "some honest nodes rebroadcast data" ([arXiv 1809.09044](https://arxiv.org/abs/1809.09044v5)).
- **2019, data as the whole job.** LazyLedger proposed a chain that only orders and publishes data and leaves execution to clients ([arXiv 1905.09274](https://arxiv.org/pdf/1905.09274)); Celestia grew from it.
- **March 13, 2024, blobs.** Ethereum's Dencun upgrade added blob-carrying transactions (EIP-4844) with KZG commitments, but every node still downloaded every blob; the point was to get the commitment format and fee market in place first ([ethereum.org](https://ethereum.org/en/roadmap/dencun/)).
- **2025, sampling ships.** Fusaka activated PeerDAS on December 3, 2025 at 21:49:11 UTC ([Ethereum Foundation](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)). Walrus had been in production since March 2025 ([Danezis et al.](https://arxiv.org/abs/2505.05370)), and EigenDA V2 since July 2025 ([Eigen Labs](https://www.eigenlabs.org/blog/eigenda-v2-core-architecture/)).

## ***How It Works***

---

*Every design here does the same four steps: encode, commit, spread pieces, check a random subset. They differ in the shape of the code (1D or 2D), how the encoding is bound (fraud proofs or KZG), who holds which pieces, and whether the goal is a two-week publication guarantee or long-term storage.*

### Two-Dimensional Sampling, the Celestia Design

Block data is split into a $k \times k$ square of shares and extended row-wise and column-wise to $2k \times 2k$. The producer computes $4k$ Merkle roots, one per row and per column, and puts the root of those roots in the header as the data root. Light nodes pick random coordinates, ask for those shares with Merkle proofs, and accept if all arrive ([Celestia docs](https://docs.celestia.org/learn/how-celestia-works/data-availability-layer)).

Why 2D: a bad encoding is now provable with a single row or column, $O(n)$ bytes for an $n \times n$ square instead of the whole block (same source). The cost is a weaker per-sample bound. To make a $2k \times 2k$ square unrecoverable, an attacker must stop at least $k + 1$ rows from being fixable and at least $k+1$ columns too, so the smallest withholding pattern is a $(k+1) \times (k+1)$ block, roughly a quarter of the square:

$$
\Pr[\text{all } s \text{ samples succeed}] \;\le\; \left(1 - \frac{(k+1)^2}{4k^2}\right)^{s} \;\approx\; \left(\tfrac{3}{4}\right)^{s}
$$

*In words:* each sample now catches the attacker only about a quarter of the time, so a 2D sampler needs roughly 2.4 times as many samples as a 1D one for the same per-node confidence. *Worked example*, $k = 64$: 16 samples leave a fooling chance of about 0.85%; 30 samples, about 0.013%. Celestia's implementation uses a fixed 16 samples per light node ([Celestia forum](https://forum.celestia.org/t/celestia-das-reconstruction-simulations-and-light-node-requirements/1891)). (The $(k+1)^2$ minimum is the standard 2D argument; the formula and numbers here are derived, not quoted.)

### EIP-4844, Blobs Without Sampling

A blob is 4,096 field elements of 32 bytes, 128 KiB. A blob transaction carries a KZG commitment per blob; the block carries the commitments; nodes download the full blobs as sidecars and check them against the commitments; blobs are pruned after about 18 days ([ethereum.org](https://ethereum.org/en/roadmap/dencun/), [ethereum.org PeerDAS](https://ethereum.org/en/roadmap/fusaka/peerdas/)). The limit was 6 blobs per block at Dencun (768 KB) and 9 after Pectra's EIP-7691 ([bex.co](https://bex.co/blog/2026/04/29/bpo2-ethereum-blob-parameter-upgrade-l2-economics), [Ethereum Foundation](https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026)). This stage built everything PeerDAS needed except the sampling.

### PeerDAS, Columns and Custody

PeerDAS (EIP-7594, Final) keeps one-dimensional coding but turns the slot's blobs into a matrix ([EIP-7594](https://eips.ethereum.org/EIPS/eip-7594), [ethereum.org](https://ethereum.org/en/roadmap/fusaka/peerdas/)):

- **Rows are blobs.** Each blob's 4,096 values are extended to 8,192 and cut into 128 cells, so a cell is 64 field elements, 2 KiB.
- **Columns are the unit of networking.** Column $j$ holds cell $j$ of every blob in the block and is gossiped on subnet $j$ (128 subnets, column index modulo 128) as a `DataColumnSidecar` with its cells, the blobs' commitments, one KZG proof per cell and a Merkle inclusion proof of the commitments into the signed block header ([Fulu p2p spec](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface)).
- **Custody.** A node's custody columns are a deterministic function of its node ID, so anyone can compute who should hold what. A node with no validators custodies at least 4; a node with validators custodies one per 32 ETH of attached effective balance, at least 8 and at most all 128, and never lowers its advertised count once raised ([Fulu validator spec](https://ethereum.github.io/consensus-specs/specs/fulu/validator)). A node with 4,096 ETH or more attached is therefore a *supernode* holding every column ([ethereum.org](https://ethereum.org/en/roadmap/fusaka/peerdas/)). The count is advertised in the node's ENR under the key `cgc`, which is how peers find custodians through discv5 ([Fulu p2p spec](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface); see [[Peer Discovery and Kademlia DHTs]]). Because the count scales with stake, it also hints at how much stake a node runs (see [[Validator Network Anonymity#Other Leaks|Validator Network Anonymity]]).
- **Sampling.** Each slot a node gets at least 8 columns, its custody columns included, and asks peers for any that did not arrive on gossip. If they all arrive and verify, it treats the block's data as available, and only then may a validator vote for the block (same source).
- **Reconstruction.** Anyone with 64 of the 128 columns rebuilds the rest and republishes them, healing gaps ([ethereum.org](https://ethereum.org/en/roadmap/fusaka/peerdas/)).
- **Cell proofs move to the sender.** Computing 128 proofs per blob is expensive, so since Fusaka the blob transaction's network wrapper (version 1) carries all `CELLS_PER_EXT_BLOB` cell proofs per blob, computed by the sender, and receivers batch-verify them ([EIP-7594](https://eips.ethereum.org/EIPS/eip-7594)).
- **Retention.** Sidecars are kept and served for 4,096 epochs ([Fulu p2p spec](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface)).

```mermaid
sequenceDiagram
    participant S as Rollup (blob sender)
    participant EL as Proposer EL mempool
    participant P as Proposer CL
    participant G as Column subnets 0..127
    participant N as Regular node (custody 4, samples 8)
    participant SN as Supernode (all 128)
    S->>EL: blob tx + commitments + 128 cell proofs per blob
    P->>EL: getPayload (blobs, cells, proofs)
    P->>G: block + 128 DataColumnSidecars (column j on subnet j)
    G-->>N: its custody columns
    N->>G: request remaining sampled columns
    G-->>N: columns (cells + KZG proofs + inclusion proof)
    N->>N: verify proofs, all 8 arrived, mark available, vote
    G-->>SN: all columns it receives (at least 64)
    SN->>SN: rebuild missing columns from any 64
    SN->>G: republish rebuilt columns
```

### Worked Example, One Slot at 21 Blobs

At the current maximum of 21 blobs ([Ethereum Foundation](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)):

| Quantity | Value |
|---|---|
| Raw blob data | 21 × 128 KiB = 2,688 KiB |
| Extended matrix | 21 rows × 128 columns of 2 KiB cells = 5,376 KiB |
| One column | 21 cells × 2 KiB = 42 KiB |
| Regular node (8 columns) | 336 KiB, one eighth of the raw data |
| Validator node with 10 validators (320 ETH) | max(8, 10) = 10 columns, 420 KiB |
| Supernode (128 columns) | 5,376 KiB, twice the raw data |

Now an attacker publishes only 63 columns. No one can rebuild, since 64 are needed. A regular node sampling 8 random columns passes with probability $\binom{63}{8}/\binom{128}{8} \approx 0.27\%$, so almost every node refuses to vote, and the block cannot gather attestations. To fool a targeted 2% of 10,000 nodes at once, EIP-7594's table gives a success bound near $10^{-20}$ ([EIP-7594](https://eips.ethereum.org/EIPS/eip-7594)).

### Blob-Parameter-Only Forks

Raising the blob limit used to require a full named hard fork. EIP-7892 lets clients ship a schedule of blob target and maximum changes in advance, each activating at a set epoch with no new software ([Ethereum Foundation](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)). Fusaka shipped with two:

| Fork | Date (UTC) | Epoch | Target / max |
|---|---|---|---|
| Fusaka | December 3, 2025 | 411392 | 6 / 9 (unchanged) |
| BPO1 | December 9, 2025, 14:21:11 | 412672 | 10 / 15 |
| BPO2 | January 7, 2026, 01:01:11 | 419072 | 14 / 21 |

Fusaka also bounded the blob base fee by execution cost (EIP-7918), so blob fees cannot fall to almost nothing while blocks are under target (same source). The ramp is a safety valve as much as a speed-up: each step is small enough to watch propagation and missed slots before the next.

### Walrus, Availability as Storage

Walrus (Mysten Labs) asks a different question: not "was it published?" but "will it stay retrievable for the epochs I paid for?", with $n = 3f + 1$ storage nodes of which $f$ may be Byzantine. Its code, Red Stuff, arranges a blob as an $(f+1) \times (2f+1)$ matrix of symbols ([Danezis et al., arXiv 2505.05370](https://arxiv.org/html/2505.05370v2)):

- **Primary slivers:** extend each of the $2f+1$ columns to $n$ symbols; row $i$ of the result (length $2f+1$) goes to node $i$.
- **Secondary slivers:** extend each of the $f+1$ rows to $n$ symbols; column $i$ (length $f+1$) goes to node $i$.
- **Overhead:** about 3x from primaries plus 1.5x from secondaries, **about 4.5x** in total, against about 25x for full replication at the same $10^{-12}$ loss target.
- **Write:** the writer registers the blob on the Sui chain, sends each node its sliver pair with commitments, collects $2f+1$ signed acknowledgments into a certificate and posts it on-chain as the *point of availability*.
- **Read:** fetch $2f+1$ verified secondary slivers, decode, re-encode and compare with the on-chain blob ID; output nothing if it doesn't match.
- **Self-healing:** a node that lost its secondary sliver gets $f+1$ symbols from others; a lost primary needs $2f+1$. Each symbol is $O(|B|/n^2)$, so recovery costs $O(|B|/n)$ per node, versus $O(|B|)$ per node for one-dimensional Reed-Solomon, which is what makes churn and committee changes affordable.

*Worked shape,* $f = 1$, $n = 4$: the blob is a $2 \times 3$ matrix; each node holds a primary sliver of 3 symbols and a secondary sliver of 2, 5 symbols each, 20 symbols for a 6-symbol blob, about 3.3x (the 4.5x figure is the large-$n$ limit).

### Storage Challenges Without Synchrony

Proving that a node *still stores* data usually assumes bounded delays: a node that answers too late is treated as a cheater (the timing-based designs, Filecoin's among them, are compared in [[Proofs of Storage and Retrievability]]). Walrus's challenge, as described in arXiv v2 and whitepaper v2.0, works in an asynchronous network ([Danezis et al.](https://arxiv.org/html/2505.05370v2)):

1. A "challenge start" event appears on-chain near the end of an epoch. Nodes stop serving reads and recovery, and post an acknowledgment that reveals a share of a random coin.
2. After $2f+1$ acknowledgments the coin is revealed and seeds the choice of blobs each node must prove.
3. Each node sends its primary slivers for those blobs to the others, who check them against the commitments and sign; $2f+1$ signatures form a certificate of storage posted on-chain.

Why a node that deleted its data cannot fake it, however slow the network: rebuilding a primary sliver takes $2f+1$ symbols, but

$$
\underbrace{f}_{\text{from slowed honest nodes that have not yet stopped serving}} \;+\; \underbrace{(f - 1)}_{\text{from other malicious nodes}} \;=\; 2f - 1 \;<\; 2f + 1
$$

because $2f + 1$ acknowledgments mean at least $f + 1$ honest nodes have already stopped serving. *Worked example,* $f = 1$: the cheater needs 3 symbols, can get at most 1 from the one honest node still serving and 0 from accomplices, so it cannot produce its sliver and no honest node signs its certificate.

Status: the CCS 2026 version of the Walrus paper (arXiv v4) no longer describes this challenge or claims it as the first asynchronous storage proof, and no source found shows it running on mainnet ([arXiv v4](https://arxiv.org/html/2505.05370v4)).

### Committees Instead of Sampling

Not every availability layer samples. EigenDA V2 Reed-Solomon codes each blob into 8,192 chunks, any 1,024 of which rebuild it; operators download their chunks, check them against a KZG commitment, and sign; a blob is confirmed once operators holding 55% of stake (the default) have signed, and chunks are kept for two weeks ([Eigen Labs, Sep 2025](https://www.eigenlabs.org/blog/eigenda-v2-core-architecture/)). That is a committee attestation: a client trusts that enough stake is honest, rather than checking for itself. That stake is restaked through EigenLayer (see [[Restaking and Shared Security]]). Celestia's Fibre (mainnet since October 2026) works the same way: users send ZODA-encoded pieces to validators and post their signatures, and the blob is recoverable from any one third of honest validators ([Celestia blog](https://blog.celestia.org/introducing-fibre-1tb-s-of-blockspace/)). The difference from DAS is who can verify. With DAS, a node outside the committee gets its own probabilistic guarantee.

### The Designs Side by Side

| | Ethereum PeerDAS | Celestia | Walrus | EigenDA V2 |
|---|---|---|---|---|
| Goal | Publication for ~18 days | Publication | Paid long-term storage | Publication for 2 weeks |
| Code | 1D RS per blob, rate 1/2 | 2D RS, $k^2 \to 4k^2$ | 2D Red Stuff, ~4.5x | 1D RS, 8x |
| Encoding bound by | KZG cell proofs | Merkle roots + bad-encoding fraud proofs | Commitments + re-encode check on read | KZG |
| Who checks | Every node samples ≥ 8 of 128 columns | Light nodes sample (16 shares) | Readers; storage challenges each epoch (whitepaper design, not confirmed deployed) | Operators sign; clients trust 55% stake |
| Trust setup | KZG ceremony (1 of 141,416) | None | None | KZG |

## ***Where It Is Now***

---

*As of December 12, 2026: PeerDAS has run on Ethereum for a year without a blob-limit change since January; the next raises wait on Glamsterdam, and the engineering work has moved from columns to cells.*

- **Ethereum parameters.** Target 14, maximum 21 since BPO2 on January 7, 2026 ([Ethereum Foundation](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)). BPO3 (EIP-8138) is a Draft created January 27, 2026 with its activation time and values still blank; its stated rule sets the new target to the old maximum and the new maximum to 1.5 times that ([EIP-8138](https://eips.ethereum.org/EIPS/eip-8138)).
- **Demand lags capacity.** A MigaLabs analysis of 750,000+ slots, as reported by bex.co, found Q1 2026 blob use averaged 20 to 30% of the new ceiling ([bex.co, Apr 2026](https://bex.co/blog/2026/04/29/bpo2-ethereum-blob-parameter-upgrade-l2-economics)).
- **Glamsterdam.** The Ethereum Foundation's 2026 priorities tie "further blob parameter increases" to Glamsterdam and [[Enshrined Proposer-Builder Separation|ePBS]] (EIP-7732) ([Ethereum Foundation, Feb 2026](https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026)). Glamsterdam activated on Sepolia on October 6, 2026 ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/)) and was scheduled for the Hoodi testnet on December 15, 2026 at 19:12 UTC ([The Block, Nov 27, 2026](https://www.theblock.co/news/ecosystems/2026-11-27-ethereum-devs-schedule-glamsterdam-upgrade-hoodi-447051)), where it forked as planned ([The Defiant](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet)); client teams have since set January 26, 2027 as a tentative mainnet date, pending a clean Hoodi fork ([Coinranking, Dec 8, 2026](https://coinranking.com/news/ethereum-targets-january-26-glamsterdam-mainnet-hoodi-test-december)). ethereum.org says ePBS widens the propagation window from 2 seconds to about 9 seconds ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/)); bex.co calls that a precondition for 48- and 72-blob targets (secondary source).
- **Cells, not columns.** A full column is all or nothing: a node that already has 20 of 21 blobs in its mempool must still wait for the whole column. The [[Gossipsub and Its Successors|gossipsub]] *partial messages* extension lets peers exchange just the missing cells, cutting column traffic about 10x in a two-node devnet ([ethresear.ch, Sep 2025](https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017)). The consensus specs now carry a partial-columns networking spec for Fulu, in which peers swap bitmaps of the cells they have and want and send only those cells with their proofs ([spec](https://ethereum.github.io/consensus-specs/fulu/partial-columns/p2p-interface/)); all execution clients have merged their side, and Prysm runs it behind `--partial-data-columns` ([ethpandaops tracker](https://notes.ethereum.org/@ethpandaops/blob-scaling-2026)).
- **2D PeerDAS.** A February 2026 Hegota headliner proposal adds row custody and partial reconstruction on top of columns, building rows locally from mempool blobs (about 90% of blobs, per the post), to cut reliance on supernodes ([Ethereum Magicians](https://ethereum-magicians.org/t/hegota-headliner-partial-reconstruction-and-2d-peerdas/27652)). It is not among the changes scheduled for Hegota on ethereum.org's page as of December 2026, which now leads with frame transactions after FOCIL was declined on December 10 ([ethereum.org](https://ethereum.org/roadmap/hegota/)); how rebuilt cells stay verifiable is in [[Erasure Code Commitments#Repair Inside the Network|Repair Inside the Network]]. The same ethresear.ch analysis: at 10,000 nodes and $\varepsilon = 0.05$, 1D at today's 64-element cells needs about 11.2% of the data per node, 1D with 4-element cells about 1.3%, and 2D about 1.75% ([ethresear.ch](https://ethresear.ch/t/revisiting-secure-das-in-one-and-two-dimensions/22762)).
- **Celestia.** Matcha (v6), activated on mainnet November 24, 2025, includes CIP-38: maximum block size from 8 MB to 128 MB and the data square from 128 to 512, with a new propagation mechanism replacing full replication ([Celestia blog](https://blog.celestia.org/matcha/), [network upgrades](https://docs.celestia.org/operate/maintenance/network-upgrades/)). v8 to v11 followed in 2026, the latest on November 30, 2026. v10 (October 20, 2026) brought Fibre, a separate validator-signed path for large blobs built on a ZODA-based encoding, which does not use sampling ([Celestia blog](https://blog.celestia.org/introducing-fibre-1tb-s-of-blockspace/), [Crypto Briefing](https://cryptobriefing.com/celestia-activates-fibre-validator-uploads-rollups/); see [[Erasure Code Commitments]]).
- **Walrus.** In production since March 2025, holding 686 TB by July 2026 (paper v4, August 10, 2026) ([arXiv 2505.05370](https://arxiv.org/abs/2505.05370)).
- **Theory.** Robust distributed arrays give the networking layer its first security definition: nodes sit in a grid of row and column subnets, robustness needs only enough honest online nodes rather than an honest majority, and in the paper's example 5,000 honest nodes each storing 1% of the data keep 90% of it available at all times ([Feist, Herold, Simkin, Wagner, Apr 2025](https://arxiv.org/pdf/2504.13757)). PANDAS shows peer-to-peer dissemination and sampling finishing inside Ethereum's 4-second deadline on a 1,000-node cluster and in simulation to 20,000 peers ([arXiv 2507.00824](https://arxiv.org/abs/2507.00824)). Mohnblatt and Wagner extend FRIDA's analysis past the unique-decoding radius, giving smaller hash-based commitments ([eprint 2026/1055](https://eprint.iacr.org/2026/1055), May 2026). A November 2026 preprint builds collective DAS from fast-encodable locally testable codes with an $O(\lambda)$-bit commitment and no trusted setup ([arXiv 2611.39309](https://arxiv.org/pdf/2611.39309v1)).

## ***Trade-offs & Open Problems***

---

*Every DAS design trades bandwidth per node against how many nodes must take part, and fast cryptography against trust assumptions. The open problems are the network layer, not the math.*

| Choice | Gains | Costs |
|---|---|---|
| 1D vs 2D code | 1D: half the data must be withheld, fewer samples, simple rows | 1D: no partial reconstruction across blobs, supernodes do the healing. 2D: local repair of rows and columns, but ~2.4x more samples per node and only pays off at very large node counts |
| KZG vs fraud proofs vs hash-based | KZG: instant, no fraud window | KZG: trusted setup, pairings are not post-quantum. Fraud proofs: a waiting period and an honest full node. Hash-based: larger proofs |
| Big cells vs small cells | Fewer messages, less proof overhead | More data per node for the same security, since each sample is coarser |
| Validator-weighted custody | Big stakers carry more data | Pushes the network toward a few supernodes that heal every gap |
| Sampling vs committees | Anyone can check | Needs enough honest, unlinkable samplers; committees are simpler and faster |

Open problems:

- **Supernode dependence.** Reconstruction in 1D PeerDAS rests on nodes that hold at least 64 columns; most such nodes are large stakers. 2D designs and partial reconstruction aim to spread that job.
- **Unlinkable queries and the network layer.** Selective disclosure works if the attacker can tell which queries come from which node. Sampling over ordinary peer connections leaks that. Robust distributed arrays prove security for one grid-shaped network design ([arXiv 2504.13757](https://arxiv.org/pdf/2504.13757)), but PeerDAS's deployed gossip layer has no such proof in the sources read here.
- **The propagation deadline.** Data has to be spread and sampled within seconds of the slot start ([PANDAS](https://arxiv.org/abs/2507.00824)). Blob limits are capped more by this than by sampling math, which is why they wait on [[Enshrined Proposer-Builder Separation|ePBS]].
- **Private blobs.** Cell-level dissemination saves the most when blobs are already in mempools. Blobs that skip the public mempool reach most nodes only through columns.
- **Publication is not storage.** After 18 days Ethereum blobs are gone; long-lived availability needs a storage protocol (Walrus) or an archive, and the two layers have different threat models ([[Proofs of Storage and Retrievability]]).
- **Post-quantum.** KZG would need replacing; FRI- and tensor-code-based commitments exist but cost more bandwidth and lack repairability, so Ethereum's LeanDA design proves the encoding with a SNARK over Merkle-committed rows instead ([[Erasure Code Commitments]]).

## ***Resources***

---

*The founding paper and the formal treatment first, then Ethereum's specs, then the alternative designs and 2026 research.*

- [Fraud and Data Availability Proofs: Maximising Light Client Security and Scaling Blockchains with Dishonest Majorities](https://arxiv.org/abs/1809.09044v5): Al-Bassam, Sonnino, Buterin, 2018 ([HTML](https://ar5iv.arxiv.org/html/1809.09044)).
- [LazyLedger: A Distributed Data Availability Ledger With Client-Side Smart Contracts](https://arxiv.org/pdf/1905.09274): Al-Bassam, 2019.
- [Constant-Size Commitments to Polynomials and Their Applications](https://iacr.org/archive/asiacrypt2010/6477178/6477178.pdf): Kate, Zaverucha, Goldberg, ASIACRYPT 2010.
- [Foundations of Data Availability Sampling](https://eprint.iacr.org/2023/1079): Hall-Andersen, Simkin, Wagner, CIC 2024.
- [FRIDA: Data Availability Sampling from FRI](https://eprint.iacr.org/2024/248.pdf): Hall-Andersen, Simkin, Wagner, CRYPTO 2024.
- [ZODA: Zero-Overhead Data Availability](https://eprint.iacr.org/2025/034): Evans, Mohnblatt, Angeris, 2025.
- [Extending FRIDA Beyond Unique Decoding for Free](https://eprint.iacr.org/2026/1055): Mohnblatt, Wagner, 2026.
- [Fast-Encodable Locally Testable Codes for Collective Data Availability Sampling](https://arxiv.org/pdf/2611.39309v1): Zhang, Huang, Zhang, Hu, arXiv 2026.
- [Robust Distributed Arrays: Provably Secure Networking for Data Availability Sampling](https://arxiv.org/pdf/2504.13757): Feist, Herold, Simkin, Wagner, arXiv 2025.
- [PANDAS: Peer-to-peer, Adaptive Networking for Data Availability Sampling within Ethereum Consensus Timebounds](https://arxiv.org/abs/2507.00824): Pigaglio et al., arXiv 2025.
- [EIP-7594: PeerDAS](https://eips.ethereum.org/EIPS/eip-7594), [EIP-8138: BPO3](https://eips.ethereum.org/EIPS/eip-8138), Fulu specs: [validator](https://ethereum.github.io/consensus-specs/specs/fulu/validator), [p2p interface](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface).
- [PeerDAS](https://ethereum.org/en/roadmap/fusaka/peerdas/) and [Dencun](https://ethereum.org/en/roadmap/dencun/) on ethereum.org; [Fusaka mainnet announcement](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement), [KZG ceremony wrap-up](https://blog.ethereum.org/2024/01/23/kzg-wrap), [Protocol priorities 2026](https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026).
- [Revisiting Secure DAS in One and Two Dimensions](https://ethresear.ch/t/revisiting-secure-das-in-one-and-two-dimensions/22762): Benedikt (b-wagn) and Francesco (fradamt), ethresear.ch, July 2025.
- [Gossipsub's Partial Messages Extension and Cell Level Dissemination](https://ethresear.ch/t/gossipsubs-partial-messages-extension-and-cell-level-dissemination/23017): ethresear.ch 2025.
- [Hegota Headliner: Partial Reconstruction and 2D PeerDAS](https://ethereum-magicians.org/t/hegota-headliner-partial-reconstruction-and-2d-peerdas/27652): Ethereum Magicians, Feb 2026.
- [Celestia data availability layer](https://docs.celestia.org/learn/how-celestia-works/data-availability-layer), [DAS reconstruction simulations](https://forum.celestia.org/t/celestia-das-reconstruction-simulations-and-light-node-requirements/1891), [Matcha](https://blog.celestia.org/matcha/).
- [Walrus: An Efficient Decentralized Storage Network](https://arxiv.org/abs/2505.05370): Danezis et al. (Mysten Labs), 2025, v4 2026.
- [EigenDA V2: Core Architecture](https://www.eigenlabs.org/blog/eigenda-v2-core-architecture/): Eigen Labs, 2025.

## ***Related Notes***

---

*The code comes from the storage notes, the adversary from the Byzantine notes, and the dissemination from the gossip notes.*

- [[Peer Discovery and Kademlia DHTs]]: finding custody peers through discv5 and ENR `cgc` fields.
- [[Validator Network Anonymity]]: what `cgc` and other node metadata reveal about validators.
- [[Erasure Coding]]: Reed-Solomon, MDS codes, repair cost; a short PeerDAS and Walrus summary that points here.
- [[Erasure Code Commitments]]: KZG cells, FRIDA, ZODA and newer schemes that bind samples to one codeword, and why repairability decides which one ships.
- [[Network Coding for Data Availability]]: sampling random combinations of uncoded data instead of fixed codeword positions (RLNC), and RLNC block propagation.
- [[Erasure-Coded Consensus]]: coding inside consensus logs, and eAVID's dispersal under Byzantine faults.
- [[Reliable Broadcast]]: coded broadcast and verifiable information dispersal, the same "any $k$ pieces" idea with agreement on top.
- [[Byzantine Fault Tolerance]] and [[Proof-of-Stake Consensus]]: the threat model and the chains that use DAS.
- [[Accountability and BFT Forensics]]: why withholding, unlike equivocation, cannot be proven after the fact.
- [[Gossipsub and Its Successors]]: the gossip layer PeerDAS's column subnets run on, including partial columns; [[Gossip and Membership]] has the epidemic basics.
- [[Set Reconciliation]]: syncing what peers already have, the same instinct as cell-level dissemination.
- [[Anti-Entropy and Repair]]: healing missing pieces, here done by supernodes republishing columns.
- [[Object Storage]]: the centralized counterpart of Walrus's coded blob store.
- [[Proofs of Storage and Retrievability]]: PDP, PoR, Filecoin PoRep and PoSt, and why storage challenges usually lean on timing.
- [[Fair Ordering]]: mempool design, which decides how many blobs nodes already hold.
- [[Durability Modeling]] — How storage systems turn redundancy and repair into a durability number, the non-adversarial counterpart of availability sampling.
- [[Succinct Light Clients]]: how a light client learns which header is final, the question that comes before sampling its data.
- [[Enshrined Proposer-Builder Separation]]: ePBS moves blob propagation off the attestation deadline, the change blob increases wait on.
- [[Restaking and Shared Security]]: where EigenDA's operator stake comes from, and what happens when that stake also backs other services.
- Planned: [[Verifiable Information Dispersal]], [[Erasure-Coded Block Propagation]].
- [[Consensus-Layer Performance Characterization]]: blob and column propagation tails by blob count and client, measured after PeerDAS.
- [[Verifier's Dilemma and Watcher Incentives]]: proof of custody, which makes signing for data you never downloaded dangerous.
