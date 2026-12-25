---
aliases:
  - ADS
  - Authenticated Dictionary
  - Merkle Tree Proofs
  - Sparse Merkle Tree
  - Cryptographic Accumulator
  - Verifiable Key-Value Store
tags:
  - distributed-systems
  - data-and-storage
  - storage
  - byzantine
  - cryptography
  - blockchain
status: complete
sources:
  - https://worm-blossom.github.io/bab/assets/references/tamassia2003authenticated.pdf
  - https://www.doi.org/10.1007/3-540-48184-2_32
  - https://eprint.iacr.org/2009/625.pdf
  - https://www.cs.yale.edu/homes/cpap/published/dpdpjournal.pdf
  - https://cs.umd.edu/~mwh/papers/gpads.pdf
  - https://eprint.iacr.org/2016/683
  - https://www.rfc-editor.org/rfc/rfc9162.html
  - https://bitcoinops.org/en/topics/merkle-tree-vulnerabilities/
  - https://bip-54.com/
  - https://eprint.iacr.org/2018/1188
  - https://eprint.iacr.org/2019/611
  - https://www.usenix.org/conference/osdi23/presentation/li-chenxing
  - https://arxiv.org/html/2501.05262v3
  - https://eips.ethereum.org/EIPS/eip-8297
  - https://ethereum.org/roadmap/verkle-trees/
  - https://github.com/igor53627/ubt-rs/issues/12
  - https://www.infoq.com/news/2024/07/aws-kill-qldb
  - https://www.usenix.org/conference/usenixsecurity09/technical-sessions/presentation/efficient-data-structures-tamper-evident
created: 2026-12-12
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Parties, One Digest|Three Parties, One Digest]]
    - [[#Merkle Trees and Audit Paths|Merkle Trees and Audit Paths]]
    - [[#Proving Absence|Proving Absence]]
    - [[#Domain Separation|Domain Separation]]
    - [[#Accumulators, Constant-Size Proofs|Accumulators, Constant-Size Proofs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Updates Ride on the Proof|Updates Ride on the Proof]]
    - [[#Freshness and Rollback|Freshness and Rollback]]
    - [[#Positions Instead of Keys, Dynamic PDP|Positions Instead of Keys, Dynamic PDP]]
    - [[#Sparse Merkle Trees and Tries|Sparse Merkle Trees and Tries]]
    - [[#Making It Fast on Disk, LVMT and QMDB|Making It Fast on Disk, LVMT and QMDB]]
    - [[#Writing It Once, Generic ADS|Writing It Once, Generic ADS]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*An authenticated data structure lets an untrusted server answer queries about a set or map, with a short proof that the answer matches a small digest the client already trusts. It is how you get correct reads from a machine you don't trust.*

- **The core move:** hash the data into a tree and publish (or keep) only the root. Any answer comes with the sibling hashes on its path, about $\lceil \log_2 n \rceil$ of them, and the client recomputes the root. A billion entries need about 30 hashes, under 1 kB with 32-byte hashes ([Tamassia, ESA 2003](https://worm-blossom.github.io/bab/assets/references/tamassia2003authenticated.pdf)).
- **Absence and ranges** need order: a sorted tree proves "no such key" by showing the two neighbours it would sit between; a sparse Merkle tree has a slot for every possible key, so an empty slot is the proof ([Dahlberg et al., 2016](https://eprint.iacr.org/2016/683)).
- **Mutable data is the hard part.** An update changes every hash on one path, so the same proof that verified the old value lets the client compute the new root itself; that is how dynamic PDP keeps a client at $O(1)$ state ([Erway et al.](https://www.cs.yale.edu/homes/cpap/published/dpdpjournal.pdf)). The client must also refuse old roots, or a server can serve a stale version that verifies perfectly.
- **Accumulators** trade hashes for number theory: RSA or pairing accumulators give constant-size proofs at the cost of slower updates and number-theoretic assumptions ([Papamanthou et al.](https://eprint.iacr.org/2009/625.pdf); [Boneh, Bünz, Fisch](https://eprint.iacr.org/2018/1188)).
- **Dec 2026:** the biggest deployment change in flight is Ethereum's plan to replace its hexary Merkle Patricia tries with a single hash-only binary tree (EIP-8297, Draft, not yet scheduled), for smaller proofs, cheaper ZK proving and quantum safety ([EIP-8297](https://eips.ethereum.org/EIPS/eip-8297)). Storage engines like QMDB show the authenticated part can cost one SSD read per access ([QMDB](https://arxiv.org/html/2501.05262v3)).

## ***The Problem***

---

*You want to read data from a server, cache, mirror or peer you don't trust, and know the answer is right, complete and current, without holding the data yourself.*

A data owner hands a key-value map, a file or a set to someone else, then asks questions about it: "what is the balance of account A?", "is certificate C revoked?", "give me block 7 of my file", "which records have keys between 100 and 200?". The server might be buggy, compromised or paid to lie. There are three ways it can cheat:

| Cheat | Example | What the client needs |
|---|---|---|
| Wrong value | Returns balance 900 when it is 100 | Proof the value is the one committed to |
| False absence or dropped items | Says "not revoked", or leaves one row out of a range | Proof of absence, proof a range is complete |
| Stale version | Returns last week's balance, which was correct then | A way to know which digest is current |

Signing every record doesn't solve this. Signatures stop forged values but not omissions (a range answer that drops a row is made only of valid signed rows) or replays of old signed records. And one signature per record means re-signing on every write.

The setting shows up across distributed systems:

- **Replicated directories and CDNs**, where a trusted source pushes data to many untrusted responders close to users ([Tamassia](https://worm-blossom.github.io/bab/assets/references/tamassia2003authenticated.pdf)).
- **Outsourced storage**, where a client keeps a tiny digest and the cloud keeps the data, as in [[Proofs of Storage and Retrievability]].
- **Blockchains and [[Succinct Light Clients|light clients]]**, where a node that doesn't store the state checks a single account against a state root agreed on by [[Byzantine Fault Tolerance|Byzantine consensus]].
- **Transparency logs**, where everyone must see the same append-only history; the log-specific side is in the planned [[Tamper-Evident Logs and Auditing]].

## ***Foundations***

---

*Five ideas carry the field: who trusts whom, the Merkle path, proving something is not there, keeping leaves and nodes apart, and accumulators as the non-tree alternative.*

### Three Parties, One Digest

Tamassia's survey gives the standard model ([ESA 2003](https://worm-blossom.github.io/bab/assets/references/tamassia2003authenticated.pdf)):

- **Source:** holds the real data. After each update it signs a time-stamped statement about the current version (the digest).
- **Responder:** an untrusted copy that answers queries. Because it is untrusted it needs no physical security, so you can run many of them near users.
- **User:** trusts the source, not the responder. Each answer comes with the latest signed digest and a proof, and the user checks both.

The **two-party** variant drops the source: the client is both owner and reader, outsources everything to one server, and keeps only a constant-size digest that it must update itself after every write ([Papamanthou, Tamassia, Triandopoulos](https://eprint.iacr.org/2009/625.pdf)).

```mermaid
sequenceDiagram
    participant S as Source (trusted)
    participant R as Responder (untrusted)
    participant U as User
    S->>R: update + signed (root, time)
    U->>R: query "value of key k?"
    R->>U: answer + Merkle path + signed (root, time)
    Note over U: check signature and time,<br/>recompute root from answer + path,<br/>accept only if roots match
```

Costs are measured five ways: proof size, query time, update time, verification time and space.

### Merkle Trees and Audit Paths

Hash each record to make a leaf, then hash pairs of hashes until one root remains ([Merkle, CRYPTO 1987](https://www.doi.org/10.1007/3-540-48184-2_32)). To prove a record, send the record and the sibling hash at every level.

$$
|\pi| \;=\; \lceil \log_2 n \rceil \cdot |h|
$$

*In plain English:* the proof holds one hash per level, and a binary tree over $n$ records has $\lceil \log_2 n \rceil$ levels. With 32-byte hashes, $n = 2^{30}$ (about a billion records) gives $30 \times 32 = 960$ bytes.

*Worked example*, 8 records $d_0 \dots d_7$, proving $d_5$:

```mermaid
flowchart TD
    R["root = H(h0123, h4567)"] --> A["h0123"]
    R --> B["h4567 = H(h45, h67)"]
    B --> C["h45 = H(h4, h5)"]
    B --> D["h67"]
    C --> E["h4"]
    C --> F["h5 = H(d5)"]
    style A fill:#f9d77e
    style D fill:#f9d77e
    style E fill:#f9d77e
    style F fill:#9fd89f
```

1. Server sends $d_5$ and the three yellow siblings: $h_4$, $h_{67}$, $h_{0123}$.
2. Client computes $h_5 = H(d_5)$, then $h_{45} = H(h_4, h_5)$, then $h_{4567} = H(h_{45}, h_{67})$, then $H(h_{0123}, h_{4567})$.
3. If that equals the trusted root, $d_5$ is genuine. Forging a different $d_5'$ that still matches needs a hash collision.

Three hashes for 8 records, 30 for a billion: proof size grows with the log of the data, and verification is the same number of hash calls.

### Proving Absence

A plain Merkle tree proves membership only. To prove "key $k$ is not there", the leaves must be in a known order:

- **Sorted leaves:** prove the two adjacent leaves $a < k < b$, and that they are adjacent (consecutive positions). If $a$ and $b$ are next to each other, nothing can sit between them. A range query is proved the same way: every leaf in the range plus the two just outside it, so a dropped row breaks adjacency.
- **Sparse Merkle trees:** give every possible key its own leaf position, $2^{256}$ of them for a 256-bit hash. Almost all are empty, and an empty subtree at each height has a fixed, precomputable hash. "Absent" means "the leaf at position $H(k)$ holds the empty value", proved with an ordinary path ([Dahlberg, Pulls, Peeters](https://eprint.iacr.org/2016/683)).
- **Positional records:** QMDB stores with each entry the next key in sorted order, so an exclusion proof is an inclusion proof of the entry whose range (key, next key) covers the missing key ([QMDB](https://arxiv.org/html/2501.05262v3)).

### Domain Separation

If a leaf and an interior node are hashed the same way, an attacker can present an interior node's two child hashes as if they were a 64-byte leaf, or the reverse. Certificate Transparency prefixes leaves with `0x00` and interior nodes with `0x01`, and RFC 9162 says this "domain separation is required to give second preimage resistance" ([RFC 9162 §2.1.1](https://www.rfc-editor.org/rfc/rfc9162.html)).

Bitcoin's block Merkle tree has no such prefix, and it shows. A 64-byte transaction can be read as two 32-byte hashes, which lets a fake branch be hidden inside a transaction and fool SPV light clients (CVE-2017-12842). Separately, duplicating the odd last node gives an invalid block the same root as a valid one (CVE-2012-2459), which could make nodes cache the wrong block as invalid ([Bitcoin Optech](https://bitcoinops.org/en/topics/merkle-tree-vulnerabilities/)). The proposed fix, BIP54, makes witness-stripped 64-byte transactions invalid; as of mid-November 2026 it has no activation parameters and no signaling ([bip-54.com](https://bip-54.com/)).

### Accumulators, Constant-Size Proofs

A cryptographic accumulator compresses a whole set into one group element, with a constant-size witness per member.

- **RSA accumulator:** the set $\{x_1, \dots, x_n\}$ (as primes) becomes $A = g^{x_1 x_2 \cdots x_n} \bmod N$. The witness for $x_i$ is $g$ raised to the product of all the *other* elements; the verifier checks $w^{x_i} = A$. Proof and verification are constant size, but updating every witness after a change is expensive.
- **Nested accumulators:** Papamanthou, Tamassia and Triandopoulos stack accumulators over a constant-depth tree and get constant proof size and query time with $O(n^{\varepsilon}\log n)$ updates (RSA) or $O(n^{\varepsilon})$ (bilinear maps), first shown at CCS 2008 ([ePrint 2009/625](https://eprint.iacr.org/2009/625.pdf)).
- **Batching:** Boneh, Bünz and Fisch aggregate many membership proofs into one, give a constant-size batch non-membership proof, and use groups of unknown order so no trusted accumulator manager is needed; their target is a stateless blockchain where nodes keep constant storage ([ePrint 2018/1188](https://eprint.iacr.org/2018/1188)).
- **Hash-based accumulators** keep the Merkle approach but drop the tree's fixed shape. Utreexo represents Bitcoin's unspent-output set in space logarithmic in the set's size; in simulations up to early 2019, the proofs added about 25% to download size with 500 MB of cache ([Dryja, ePrint 2019/611](https://eprint.iacr.org/2019/611)).

Vector commitments (KZG and friends) sit in the same family; the vault covers them in [[Erasure Code Commitments]].

## ***How We Got Here***

---

*Hash trees came first, for signatures. The 1990s and 2000s turned them into authenticated dictionaries for certificate revocation and outsourced databases; blockchains made them a production storage engine; now the pressure is proof size for stateless clients and ZK provers.*

```mermaid
timeline
    title Authenticated data structures
    1987 : Merkle hash trees (CRYPTO)
    2003 : Tamassia survey, hash trees, authenticated skip lists and accumulators in one model
    2008-2009 : Accumulator-based hash tables (CCS 2008), dynamic PDP over rank-based skip lists (CCS 2009)
    2009 : History trees for tamper-evident logs (USENIX Security)
    2013-2021 : Certificate Transparency, RFC 6962 then RFC 9162
    2016 : Sparse Merkle trees with caching
    2014 : Generic ADS from one program (POPL)
    2019 : Batched RSA accumulators, Utreexo
    2023 : LVMT authenticated storage (OSDI)
    2025 : QMDB, QLDB retired (July 31)
    2026 : EIP-8297 partitioned binary tree drafted (June), geth adds it (November)
```

- **1987, Merkle trees.** Introduced to build signatures from a one-way function ([Merkle](https://www.doi.org/10.1007/3-540-48184-2_32)). The same tree later ran inside Dynamo-style [[Anti-Entropy and Repair|anti-entropy]], ZFS and Btrfs block pointers ([[End-to-End Data Integrity]]) and dm-verity/fs-verity ([[Integrity Measurement and IPE]]), all of which use it for *integrity* rather than query proofs.
- **2000s, authenticated dictionaries.** Tamassia's 2003 survey collects hash trees, skip lists with hierarchical hashing ($O(\log n)$ for everything, including updates), RSA accumulators (constant proofs, $O(\sqrt{n})$ query and update), persistent dictionaries for "was $e$ in $S$ at time $t$", and range and graph queries ([Tamassia](https://worm-blossom.github.io/bab/assets/references/tamassia2003authenticated.pdf)).
- **2009, mutable outsourced files.** Dynamic PDP made storage proofs work for files that change, at $O(\log n)$ cost instead of $O(1)$ ([Erway et al.](https://www.cs.yale.edu/homes/cpap/published/dpdpjournal.pdf)). The same year, Crosby and Wallach's history trees gave append-only logs logarithmic proofs that any two versions are consistent ([USENIX Security 2009](https://www.usenix.org/conference/usenixsecurity09/technical-sessions/presentation/efficient-data-structures-tamper-evident)).
- **2013 to 2021, transparency.** Certificate Transparency standardized Merkle inclusion and consistency proofs (RFC 6962, then [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162.html)). Its successor for post-quantum web certificates, [[Merkle Tree Certificates]], makes the log the issuance mechanism itself: a certificate is a log entry plus an inclusion proof.
- **2014, generically.** Miller, Hicks, Katz and Shi showed any functional data structure can be made authenticated by marking its recursive references, compiling a prover and a verifier from one program ([POPL 2014](https://cs.umd.edu/~mwh/papers/gpads.pdf)).
- **State roots.** Blockchains made the ADS the database: every block header commits to a root of the whole state, and light clients check single accounts against it. The cost of doing this on disk drove LVMT (2023) and QMDB (2025), and the cost of proofs led Ethereum to set aside Verkle trees for a binary tree.
- **2024 to 2025, a managed ledger database bows out.** AWS stopped new sign-ups for QLDB, its "cryptographically verifiable" journal database, in July 2024 and ended support on July 31, 2025, pointing customers to Aurora PostgreSQL with audit logging ([InfoQ](https://www.infoq.com/news/2024/07/aws-kill-qldb)).

## ***How It Works***

---

*Read proofs are the easy half. The rest is about writes: recomputing the digest, telling the client which digest is current, handling inserts that shift positions, and making the hashing cheap enough to sit inside a database.*

### Updates Ride on the Proof

In the two-party model the client must update its own digest after every write, without the data. The trick: the proof that verifies the *old* value at a position contains every sibling hash on the path, and those siblings don't change when that leaf changes. So the client recomputes the root with the new value in place of the old one.

*Worked example*, continuing the 8-record tree: the client wants to change $d_5$ to $d_5'$.

1. Server sends $d_5$, $h_4$, $h_{67}$, $h_{0123}$ (the read proof).
2. Client checks the old root as before.
3. Client computes $h_5' = H(d_5')$, $h_{45}' = H(h_4, h_5')$, $h_{4567}' = H(h_{45}', h_{67})$, $\text{root}' = H(h_{0123}, h_{4567}')$ and stores $\text{root}'$.
4. Server applies the same change. Both now hold the same digest, and the client never saw the other seven records.

Each write costs $\lceil \log_2 n \rceil$ hashes at both ends, plus one round trip for the proof. In the three-party model the source does this and signs the new root.

### Freshness and Rollback

A proof says "this answer matches root $r$". It doesn't say $r$ is the latest root. An old root with an old answer verifies perfectly. The defences:

| Setting | Defence | Residual risk |
|---|---|---|
| Two-party | Client keeps its own latest digest and rejects others ([Papamanthou et al.](https://eprint.iacr.org/2009/625.pdf)) | Losing the digest (crash, second device) means trusting the server again |
| Three-party | Source signs (root, time); user rejects digests older than a window ([Tamassia](https://worm-blossom.github.io/bab/assets/references/tamassia2003authenticated.pdf)) | Stale by up to the window; needs [[Time and Clocks|clocks]] |
| Consensus | Root is in the latest finalized block header | Trust in consensus and finality ([[Proof-of-Stake Consensus]]) |
| Logs | Consistency proofs between any two versions, gossip of signed tree heads | A split view if clients never compare notes (see [[Tamper-Evident Logs and Auditing]]) |

*Worked example:* a source re-signs (root, $t$) every 60 seconds and users reject signatures more than 120 seconds old. A responder that stopped applying updates at 12:00:00 can still fool users until 12:02:00, then every answer fails the age check. The window is the price of not contacting the source on each read.

### Positions Instead of Keys, Dynamic PDP

A file is a sequence of blocks addressed by position. Inserting a block in the middle would renumber everything after it, and if positions were baked into leaf hashes, every later hash would change.

Dynamic PDP solves this with a **rank-based authenticated skip list**. Each node stores its *rank*, the number of bottom-level blocks reachable from it, and a hash label over its children. To find block $i$, the server walks from the start node and uses ranks to decide right or down; the client keeps only the start node's label ([Erway, Küpçü, Papamanthou, Tamassia](https://www.cs.yale.edu/homes/cpap/published/dpdpjournal.pdf)). Insert, delete and modify each touch one search path, so updates and proofs are $O(\log n)$ with high probability.

The paper's numbers for a 1 GB file, challenging 460 blocks for 99% confidence of catching 1% corruption:

| Setting | Proof size | Server time |
|---|---|---|
| 16 KB blocks (best) | ~415 KB | ~30 ms |
| One million 1 KB blocks | not given here | under 40 ms |
| A single commit in a CVS repository | 9 to 15 KB | ~1 ms |

The cost of going dynamic is the move from constant to logarithmic proofs, which is why the static schemes in [[Proofs of Storage and Retrievability]] stay constant-size.

### Sparse Merkle Trees and Tries

For a key-value map keyed by arbitrary strings, two layouts dominate:

- **Sparse Merkle tree (SMT):** a perfect binary tree of depth 256 indexed by $H(\text{key})$. Because empty subtrees have known hashes, the tree is simulated with storage proportional to the non-empty leaves. A path has 256 siblings in principle, but most are default hashes the verifier already knows, so they need not be sent. Shape doesn't depend on insertion order, so two parties inserting the same keys agree on the root. Dahlberg, Pulls and Peeters report (non-)membership proofs in under 4 ms with SHA-512/256 and a cache smaller than the tree ([ePrint 2016/683](https://eprint.iacr.org/2016/683)).
- **Merkle Patricia trie (MPT):** Ethereum's hexary trie, where each branch node has 16 children. Fewer levels, but each level of a proof must carry 15 siblings. EIP-8297's motivation puts the account trie at depth about 12, so one branch is $15 \times 32 \times 12 = 5{,}760$ bytes ([EIP-8297](https://eips.ethereum.org/EIPS/eip-8297)).

Arity trades depth for width. EIP-8297's own comparison, for $N = 2^{24}$ leaves and 32-byte hashes:

| Arity | Sibling hashes in a proof | Bytes |
|---|---|---|
| 2 | 24 | 768 |
| 4 | 36 | 1,152 |
| 8 | 56 | 1,792 |
| 16 | 90 | 2,880 |

*In plain English:* a node with $k$ children puts $k-1$ siblings into the proof, but the tree is only $\log_k N$ deep, so the total is $(k-1)\log_k N$. That is smallest at $k = 2$.

EIP-8297 (Draft, created June 11, 2026) merges accounts, storage and code into one binary tree with no extension nodes, hashes leaves as `0x00 || key || value` and branches as `0x01 || prefix || left || right` (domain separation again), and splits keys into zones: account headers, code chunks and storage. Code is keyed by its hash, so identical contracts share leaves. The hash is not final: the reference implementation uses BLAKE3, with Keccak and Poseidon2 as candidates. Migration would convert state at a finalized anchor block, catch up by replaying block-level access lists, and switch at one hard fork; contracts that verify MPT proofs would break ([EIP-8297](https://eips.ethereum.org/EIPS/eip-8297)).

### Making It Fast on Disk, LVMT and QMDB

The structure that makes proofs short also makes storage slow. In a key-value store, every update rewrites a path of nodes scattered across the disk.

- **The cost:** QMDB's authors argue that updating one entry in an MPT on a general-purpose key-value store can take $O((\log N)^2)$ SSD I/Os, with heavy random-write amplification, so the trie has to live in DRAM ([QMDB](https://arxiv.org/html/2501.05262v3)). Compare [[LSM Trees]], whose whole design is to turn random writes into sequential ones.
- **LVMT (OSDI 2023)** uses an authenticated multipoint evaluation tree, a vector commitment that updates proofs in constant time, stores version numbers instead of value hashes to avoid elliptic-curve multiplications, and layers trees for unbounded size. On Ethereum traces, reads and writes run about 6x faster than the MPT and execution throughput rises up to 2.7x ([Li et al.](https://www.usenix.org/conference/osdi23/presentation/li-chenxing)).
- **QMDB (LayerZero Labs, 2025)** goes the other way: plain hashes, but append-only. Entries are immutable and grouped into "twigs" of 2,048; a full twig is flushed to SSD in one sequential write, and each twig keeps only a 32-byte root and a 256-byte bitmap of which entries are still live. Merkleization happens entirely in memory. A read is one SSD read; an update is one read and one amortized write. Reported peak: 2.28 million updates per second with 14 billion entries on one AWS machine, about 6x RocksDB (which did no Merkleization at all), with about 2.3 bytes of DRAM per entry using its hybrid index ([QMDB v3](https://arxiv.org/html/2501.05262v3)).

The pattern is the same one [[Write-Ahead Logging]] and log-structured storage use: never update in place, append and garbage-collect. Here it also keeps old versions around, which QMDB uses for historical proofs at past block heights.

### Writing It Once, Generic ADS

Hand-writing a prover and verifier for every structure is error-prone. Miller, Hicks, Katz and Shi's λ● language lets a programmer write an ordinary functional data structure and mark its recursive references as authenticated. The compiler emits two programs ([POPL 2014](https://cs.umd.edu/~mwh/papers/gpads.pdf)):

- **Prover:** each time it opens an authenticated value, it appends that value's *shallow projection* (the node with its children replaced by their digests) to a proof stream.
- **Verifier:** holds only the root digest; each time it opens a value, it reads the next item from the stream, hashes it and checks the digest.

They prove that if a cheating prover makes the verifier accept a wrong answer, it has found a hash collision. The OCaml prototype's Merkle-tree verifier ran about 2x slower than hand-optimized C; authenticated red-black trees ran about 100x slower than unauthenticated ones on the prover. It is the clearest statement of the idea that *any* pointer-based structure becomes an ADS when pointers become hashes, the same idea behind [[Content-Addressed Storage]].

### The Designs Side by Side

| Design | Proof size | Update cost | Absence proofs | Trust assumption | Used in |
|---|---|---|---|---|---|
| Binary Merkle tree (sorted) | $O(\log n)$ hashes | $O(\log n)$ hashes | Neighbours | Hash collision resistance | CT logs, fs-verity |
| Rank-based skip list | $O(\log n)$ | $O(\log n)$ w.h.p. | By rank | Hash | Dynamic PDP |
| Sparse Merkle tree | 256 levels, defaults omitted | $O(\log n)$ with caching | Empty leaf | Hash | Research libraries; EIP-8297 avoids full depth |
| Hexary MPT | ~5.8 kB per account branch | Path rewrite, random I/O | Path ends | Hash | Ethereum today |
| Binary tree (EIP-8297) | ~768 B for $2^{24}$ leaves | Path rewrite | Path ends | Hash only, quantum-safe | Ethereum, proposed |
| RSA accumulator | Constant | Slow witness updates | Yes, batchable | Groups of unknown order | Research, stateless designs |
| Vector commitment (KZG, AMT, Verkle) | Constant or near-constant | Constant in LVMT's AMT | Depends | Elliptic curves or pairings; not quantum-safe | LVMT, Verkle (set aside) |
| Append-only twigs (QMDB) | $O(\log n)$ | 1 SSD read + amortized write | Next-key link | Hash | QMDB |

## ***Where It Is Now***

---

*As of December 12, 2026: hash-only trees are winning again over elliptic-curve commitments, mostly because of quantum risk and ZK proving, and authenticated storage engines have closed most of the gap to plain key-value stores.*

- **Ethereum's state tree is changing on paper.** Verkle trees (EIP-6800) are "stagnant" and set aside; ethereum.org gives the reasons as quantum safety (Verkle uses elliptic curves), better proof systems reducing Verkle's advantage, and binary proofs being much smaller than hexary ones; its roadmap page, updated November 20, 2026, says no network upgrade is scheduled for the binary tree ([ethereum.org](https://ethereum.org/roadmap/verkle-trees/)). That page still names EIP-7864; the newer EIP-8297 (partitioned binary tree, Draft, June 11, 2026) is the current design ([EIP-8297](https://eips.ethereum.org/EIPS/eip-8297)). A third-party implementer's tracker reports that go-ethereum added an EIP-8297 tree on November 9, 2026 and removed its EIP-7864 code a day later ([ubt-rs issue](https://github.com/igor53627/ubt-rs/issues/12)).
- **Fast authenticated storage** is a research and startup topic: QMDB's preprint (v3, February 2025) reports 2.28M updates per second; LVMT (OSDI 2023) reports 6x over the MPT. No source found here shows either running Ethereum mainnet state.
- **Bitcoin's Merkle tree fix is still pending.** BIP54 was marked Complete on May 22, 2026, but as of November 16, 2026 had no activation bit or parameters; one developer suggested activation might be considered in the second half of 2027 ([bip-54.com](https://bip-54.com/)).
- **Managed verifiable databases** have shrunk: Amazon QLDB ended on July 31, 2025 ([InfoQ](https://www.infoq.com/news/2024/07/aws-kill-qldb)). Verifiable history now mostly lives in transparency logs (see [[Tamper-Evident Logs and Auditing]]) and in blockchain state roots.

## ***Trade-offs & Open Problems***

---

*Every ADS picks two of short proofs, cheap updates and weak assumptions. The open problems are about freshness, privacy of what proofs reveal, and making the authenticated layer cost nothing on disk.*

| Choice | Buys | Costs |
|---|---|---|
| Binary vs wide trees | Smallest proofs | More levels, more node writes per update |
| Hashes vs accumulators/commitments | Simple, quantum-safe, no setup | Logarithmic, not constant, proofs |
| Sorted vs sparse (hashed) keys | Range queries | Shape depends on history unless carefully balanced |
| Sparse keys | History independence, easy absence proofs | No range queries; deep paths |
| Update in place vs append-only | Simple; one version | Random I/O vs garbage collection and extra space |
| Two-party vs three-party | No signing source | Client must never lose its digest |

Open problems:

- **Freshness without a clock or a chain.** Every defence against rollback needs either client state, a time window or a consensus protocol. A client that loses its digest is back to trusting the server.
- **Proofs leak.** A Merkle path reveals sibling hashes and, in sorted trees, the neighbouring keys. Zero-knowledge variants exist in the literature but were not covered by the sources read for this note.
- **Concurrency.** Every write changes the root, so writes serialize on it. Blockchains batch a whole block per root; a general-purpose database that wants per-transaction proofs has a hot spot at the top of the tree.
- **Migration.** Changing the tree format means recomputing every hash and breaking every verifier, which is why Ethereum plans a single coordinated hard fork and has gone through two designs (Verkle, then binary) without shipping either.
- **Domain separation mistakes** still happen in deployed systems; Bitcoin's leaf/node ambiguity has been known since 2017 and its consensus fix is not yet activated.

## ***Resources***

---

*Start with Tamassia's four-page survey for the model, RFC 9162 for exact Merkle definitions and a worked tree, the DPDP journal paper for mutable data, and QMDB for what a modern authenticated storage engine looks like.*

**Papers**

- [Authenticated Data Structures](https://worm-blossom.github.io/bab/assets/references/tamassia2003authenticated.pdf): Roberto Tamassia, ESA 2003, LNCS 2832.
- [A Digital Signature Based on a Conventional Encryption Function](https://www.doi.org/10.1007/3-540-48184-2_32): Ralph Merkle, CRYPTO 1987.
- [Cryptographic Accumulators for Authenticated Hash Tables](https://eprint.iacr.org/2009/625.pdf): Papamanthou, Tamassia, Triandopoulos; CCS 2008, full version 2009.
- [Dynamic Provable Data Possession](https://www.cs.yale.edu/homes/cpap/published/dpdpjournal.pdf): Erway, Küpçü, Papamanthou, Tamassia; CCS 2009, ACM TISSEC 2014.
- [Efficient Data Structures for Tamper-Evident Logging](https://www.usenix.org/conference/usenixsecurity09/technical-sessions/presentation/efficient-data-structures-tamper-evident): Crosby, Wallach; USENIX Security 2009.
- [Authenticated Data Structures, Generically](https://cs.umd.edu/~mwh/papers/gpads.pdf): Miller, Hicks, Katz, Shi; POPL 2014.
- [Efficient Sparse Merkle Trees](https://eprint.iacr.org/2016/683): Dahlberg, Pulls, Peeters; NordSec 2016.
- [Batching Techniques for Accumulators](https://eprint.iacr.org/2018/1188): Boneh, Bünz, Fisch; CRYPTO 2019.
- [Utreexo](https://eprint.iacr.org/2019/611): Thaddeus Dryja, 2019.
- [LVMT: An Efficient Authenticated Storage for Blockchain](https://www.usenix.org/conference/osdi23/presentation/li-chenxing): Li et al., OSDI 2023.
- [QMDB: Quick Merkle Database](https://arxiv.org/html/2501.05262v3): Zhang et al. (LayerZero Labs), arXiv v3, February 2025.

**Specs**

- [RFC 9162: Certificate Transparency 2.0](https://www.rfc-editor.org/rfc/rfc9162.html), §2.1: Merkle Tree Hash, inclusion and consistency proofs, 7-leaf example.
- [EIP-8297: Partitioned Binary Tree](https://eips.ethereum.org/EIPS/eip-8297) (Draft, 2026); [ethereum.org on Verkle vs binary trees](https://ethereum.org/roadmap/verkle-trees/).
- [BIP54 dashboard](https://bip-54.com/) and [Bitcoin Optech: Merkle tree vulnerabilities](https://bitcoinops.org/en/topics/merkle-tree-vulnerabilities/).

**News**

- [AWS retires QLDB](https://www.infoq.com/news/2024/07/aws-kill-qldb), InfoQ, July 2024.

## ***Related Notes***

---

*ADS are the read-side proof layer; the related notes cover what is stored, how it is checked over time, and who agrees on the root.*

- [[Proofs of Storage and Retrievability]]: proving data is still held; dynamic PDP above is the mutable version of its schemes.
- [[Erasure Code Commitments]]: KZG and vector commitments, the constant-size alternative to Merkle paths.
- [[Data Availability Sampling]]: Merkle and KZG proofs on sampled pieces of a block.
- [[Anti-Entropy and Repair]] and [[Set Reconciliation]]: Merkle trees used to *find differences* between replicas rather than to prove answers.
- [[End-to-End Data Integrity]]: checksums in parent pointers, the same tree used against faulty disks rather than lying servers.
- [[Accountability and BFT Forensics]]: signed, hash-linked evidence when replicas misbehave.
- [[Byzantine Fault Tolerance]] and [[Proof-of-Stake Consensus]]: how the root itself gets agreed.
- [[Post-Quantum Homomorphic Authentication]]: why hash-only constructions matter as elliptic-curve schemes age.
- [[Hash-Based One-Time and Few-Time Signatures]]: Merkle trees of one-time keys as signatures (LMS, XMSS, SLH-DSA).
- [[Merkle Tree Certificates]]: inclusion proofs in place of certificate-chain signatures for post-quantum TLS.
- [[LSM Trees]] and [[Write-Ahead Logging]]: the append-only storage ideas QMDB borrows.
- [[Time and Clocks]]: the clocks a three-party freshness window relies on.
- [[Integrity Measurement and IPE]] (Operating Systems): dm-verity and fs-verity, Merkle trees over disk blocks.
- [[Copy-on-Write File Systems]] (Operating Systems): ZFS and Btrfs block pointers as a Merkle tree.
- [[Build Systems]] (Compilers): Merkle roots of input trees as cache keys.
- [[Succinct Light Clients]]: how a light client comes to trust the header whose state root these proofs check.
- [[Offchain Resolution and CCIP-Read Gateways]]: storage proofs served by untrusted web gateways and checked by a contract, with a freshness limit.
- Planned: [[Content-Addressed Storage]] (prolly trees, chunking, merging data), [[Tamper-Evident Logs and Auditing]] (append-only logs, consistency proofs, witnesses).
