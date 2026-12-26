---
aliases:
  - Hash-Based Signatures
  - Lamport Signatures
  - Winternitz Signatures
  - HORS
  - FORS
  - SLH-DSA
  - LMS and XMSS
  - Stateful Hash-Based Signatures
tags:
  - distributed-systems
  - frontier
  - cryptography
  - post-quantum
  - broadcast
  - signatures
status: complete
sources:
  - https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/
  - https://link.springer.com/chapter/10.1007/0-387-34805-0_21
  - https://www.cs.bu.edu/~reyzin/papers/one-time-sigs.pdf
  - https://users.ece.cmu.edu/~adrian/projects/biba/biba.html
  - https://users.ece.cmu.edu/~adrian/projects/biba/node6.html
  - https://eprint.iacr.org/2017/965
  - https://par.nsf.gov/servlets/purl/10174944
  - https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf
  - https://csrc.nist.gov/pubs/sp/800/230/ipd
  - https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-230.ipd.pdf
  - https://www.rfc-editor.org/rfc/rfc8554
  - https://rfc-editor.org/rfc/rfc8391.html
  - https://csrc.nist.gov/Projects/stateful-hash-based-signatures
  - https://www.rfc-editor.org/rfc/rfc10033
  - https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF
  - https://blog.blockstream.com/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/
  - https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md
  - https://www.coindesk.com/tech/2026/08/27/bitcoin-researchers-propose-quantum-fix-that-would-not-crowd-out-transactions
  - https://www.tftc.io/shrincs-bip-post-quantum-bitcoin-signature-tradeoffs
  - https://github.com/leanEthereum/leanSig
  - https://eips.ethereum.org/EIPS/eip-8558
  - https://eips.ethereum.org/EIPS/eip-8483
created: 2026-12-13
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One-Way Functions Are Enough|One-Way Functions Are Enough]]
    - [[#One-Time, Few-Time, Many-Time|One-Time, Few-Time, Many-Time]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Lamport: Reveal One Secret Per Bit|Lamport: Reveal One Secret Per Bit]]
    - [[#Winternitz: Hash Chains and the Checksum|Winternitz: Hash Chains and the Checksum]]
    - [[#BiBa and HORS: Few-Time Signatures for Broadcast|BiBa and HORS: Few-Time Signatures for Broadcast]]
    - [[#Merkle Trees: From One Key to Many (LMS and XMSS)|Merkle Trees: From One Key to Many (LMS and XMSS)]]
    - [[#Going Stateless: FORS and the SPHINCS+ Hypertree|Going Stateless: FORS and the SPHINCS+ Hypertree]]
    - [[#State Is a Distributed Systems Problem|State Is a Distributed Systems Problem]]
    - [[#Hybrids: Stateful With a Stateless Fallback|Hybrids: Stateful With a Stateless Fallback]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Hash-based signatures are signatures built from nothing but a hash function: sign by revealing secrets whose hashes you published. They are the most conservative post-quantum option, and the price is size and, for the compact kinds, a counter that must never repeat.*

- **One-time signatures (Lamport, Winternitz).** Publish hashes of secrets; to sign, reveal the secrets the message selects. Signing a second message with the same key leaks enough to forge.
- **Few-time signatures (BiBa, HORS, FORS).** The message picks a small random subset of many secrets. Each signature leaks a little, and security falls off smoothly with each use instead of collapsing; that is why they suited [[Broadcast Authentication and Delayed Key Disclosure|broadcast authentication]] and why they sit at the bottom of SPHINCS+.
- **Many-time by Merkle tree.** Put many one-time public keys under a Merkle tree and publish the root ([[Authenticated Data Structures]]). Using leaves in order (LMS, XMSS) gives small signatures but makes the signer *stateful*; picking leaves pseudorandomly from a huge tree (SPHINCS+, standardized as SLH-DSA in FIPS 205) removes the state at about 8 to 50 KB per signature.
- **The state is the hard part, and it is a [[Replication|replication]] problem.** A counter of used leaves must never go backwards across backups, clones, failovers and multiple signers. RFC 10033 (Sep 2026) is a catalogue of ways to manage it, and it says plainly that stateful schemes "are not general-purpose".
- **Late 2026.** NSA's CNSA 2.0 approves only LMS and XMSS (single-tree) for signing national-security software and firmware. NIST's draft SP 800-230 (Apr 2026) adds SLH-DSA sets capped at $2^{24}$ signatures per key that halve signature size. Bitcoin's SHRINCS draft (Aug 2026) and Ethereum's leanSig ([[Post-Quantum Signature Aggregation]]) both pick stateful hash-based keys, with very different answers to the state problem.

## ***The Problem***

---

*Almost every signature deployed today rests on factoring or discrete logarithms, which a large quantum computer would break. Hash-based signatures need only that a hash function is hard to invert, which quantum computers weaken but do not break.*

Signatures hold distributed systems together: firmware updates and secure boot across a fleet, certificates (where the web plans to cut the count with [[Merkle Tree Certificates]]), signed log entries in [[Authenticated Data Structures|transparency logs]], votes in [[Byzantine Fault Tolerance|BFT]] and [[Proof-of-Stake Consensus|proof-of-stake]] protocols, and the trust anchors behind [[Broadcast Authentication and Delayed Key Disclosure|broadcast]] and [[Signal-Level GNSS Authentication|navigation-signal]] authentication. RSA, ECDSA, Ed25519 and BLS would all fall to Shor's algorithm. The signatures that will outlive a quantum computer have to be chosen now, because firmware keys and root keys are burned into devices that ship for a decade or more.

There are two broad families of replacements: lattice signatures (ML-DSA, Falcon), which are small and fast but rest on newer mathematical assumptions, and hash-based signatures, which rest only on properties of a hash function everyone already uses. The catch for hash-based schemes is structural: each secret can only safely be revealed a bounded number of times. Turning a one-time trick into a key that signs millions of messages costs either kilobytes per signature or a piece of state that must be managed as carefully as a [[Leases and Fencing|fencing token]].

## ***Foundations***

---

*Two ideas carry the whole family: a hash is easy to compute forwards and infeasible to reverse, so revealing a preimage proves you knew it; and every scheme in this note is a different trade between how many secrets one signature reveals and how many signatures a key can survive.*

### One-Way Functions Are Enough

A *one-way function* $f$ is easy to compute and hard to invert: given $y = f(x)$ for a random $x$, finding any $x'$ with $f(x') = y$ is infeasible. If you publish $y$ and later reveal $x$, anyone can check $f(x) = y$, and nobody else could have produced $x$. That is already a signature on one bit: "I reveal $x$" means yes.

Quantum computers help less here than against RSA. Grover's algorithm searches for preimages in roughly the square root of the classical time, which is why FIPS 205 rates its 16-byte ($n = 16$) parameters at NIST category 1 and SHRINCS describes its 16-byte hash outputs as "128 bits of classical and 64 bits of quantum security" ([SHRINCS BIP](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md)). Later schemes also lean on second-preimage resistance rather than collision resistance, which lets them use shorter hashes for the same security: Hülsing's W-OTS+ claims "shorter signatures than previous proposals without lowering the security", over 50% shorter for XMSS+ at 80-bit security ([eprint 2017/965](https://eprint.iacr.org/2017/965)).

### One-Time, Few-Time, Many-Time

| Kind | What one signature reveals | What happens on reuse | Examples |
|---|---|---|---|
| One-time (OTS) | Secrets selected by every bit or digit of the digest | Second signature can let anyone forge | Lamport, Winternitz, WOTS+, LM-OTS |
| Few-time (FTS) | A small random subset of a large pool | Security drops a little with each use | BiBa, HORS, HORST, FORS |
| Many-time, stateful | One OTS plus a Merkle path, leaves used in order | Fine until the leaves run out; reusing a leaf is fatal | XMSS, LMS, HSS, XMSS^MT |
| Many-time, stateless | A few-time signature at a pseudorandom leaf, plus a chain of OTS up a hypertree | Bounded by a total budget ($2^{64}$ in FIPS 205) | SPHINCS+ / SLH-DSA |

The [[Post-Quantum Signature Aggregation]] note has a short version of the Winternitz and XMSS basics in its own Foundations, written for the validator case; this note goes through the whole family and the operational side.

## ***How We Got Here***

---

*The first digital signature ever proposed was hash-based. It took forty years of shrinking signatures and removing state before hash-based signatures were standardized, and their adoption is now driven by the post-quantum deadline.*

```mermaid
timeline
    title Hash-based signatures
    1979 : Lamport, one-time signatures from a one-way function (SRI CSL-98)
         : Merkle, hash trees
    1989 : Merkle, A Certified Digital Signature (CRYPTO)
    2001 : BiBa few-time signatures for broadcast (Perrig)
    2002 : HORS, Better than BiBa (Reyzin and Reyzin)
    2011 : XMSS
    2013 : W-OTS+, shorter Winternitz signatures
    2015 : SPHINCS, first practical stateless scheme
    2018 : RFC 8391, XMSS
    2019 : RFC 8554, LMS and HSS
         : SPHINCS+ with FORS
    2020 : NIST SP 800-208 approves LMS and XMSS
    2022 : CNSA 2.0 names LMS and XMSS for firmware signing
    2024 : FIPS 205, SLH-DSA (Aug)
    2026 : SP 800-230 draft, 2^24-signature SLH-DSA sets (Apr)
         : SHRINCS BIP draft for Bitcoin (Aug)
         : RFC 10033, state and backup management (Sep)
```

- **1979: the first signature.** Lamport's SRI report CSL-98 (October 1979) built signatures from a one-way function. He later called it "Not very practical", since it "required perhaps 64 bits of published key to sign a single bit", while noting it was the first digital signature algorithm ([Lamport](https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/)). Merkle's hash trees, from the same period, are what later let one public key cover many one-time keys; his CRYPTO '89 paper "A Certified Digital Signature" built a practical system from a conventional encryption function and cites Lamport ([Merkle, CRYPTO '89](https://link.springer.com/chapter/10.1007/0-387-34805-0_21)). The hash-chain trick that shrinks one-time signatures is usually credited to Robert Winternitz through Merkle's work.
- **2001 to 2002: broadcast.** Sensor networks and multicast wanted signatures that were fast to verify on tiny devices. Perrig's BiBa ("Bins and Balls") and the Reyzins' HORS gave few-time signatures with verification costing a handful of hashes ([HORS paper](https://www.cs.bu.edu/~reyzin/papers/one-time-sigs.pdf)). In practice [[Broadcast Authentication and Delayed Key Disclosure|TESLA's delayed key disclosure]] won most broadcast deployments, because it uses MACs and is smaller still.
- **2011 to 2019: making it usable.** XMSS, W-OTS+, and LMS (from Leighton and Micali's work, specified by Cisco authors as RFC 8554 in April 2019) made stateful schemes compact and standardizable. SPHINCS (2015) and SPHINCS+ (2019) removed the state altogether ([SPHINCS+ paper](https://par.nsf.gov/servlets/purl/10174944)).
- **2020 to 2024: standards.** NIST SP 800-208 (October 30, 2020) approved LMS and XMSS, but only with key generation and signing inside hardware modules that never let the secret key out ([NIST HBS project](https://csrc.nist.gov/Projects/stateful-hash-based-signatures)). FIPS 205 standardized SPHINCS+ as SLH-DSA on August 13, 2024 ([FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf)).
- **2025 to 2026: tuning for real deployments.** Smaller stateless sets for low-volume signers (SP 800-230 draft), operational guidance for state (RFC 10033), and blockchain designs that bend the trade-offs for their own workloads (SHRINCS, leanSig). See [[#Where It Is Now|Where It Is Now]].

## ***How It Works***

---

*Each subsection adds one idea: Lamport reveals a secret per bit, Winternitz compresses with hash chains, HORS and FORS reveal a random subset so keys survive a few uses, Merkle trees turn one-time keys into a long-lived public key, and the hypertree makes leaf choice random so no state is needed.*

### Lamport: Reveal One Secret Per Bit

**Key generation.** For a $b$-bit digest, pick $2b$ random secrets $s_{i,0}, s_{i,1}$ for $i = 1..b$. The public key is all $2b$ hashes $H(s_{i,j})$.

**Signing.** Hash the message to $d = d_1 d_2 \dots d_b$. For each bit, reveal $s_{i, d_i}$.

**Verifying.** Hash each revealed secret and compare with the published $H(s_{i, d_i})$.

*Worked example: sizes* (this note's arithmetic). With SHA-256 ($b = 256$, 32-byte secrets): the secret key and public key are each $512 \times 32 = 16$ KiB, and a signature is $256 \times 32 = 8$ KiB. Lamport's own estimate of "64 bits of published key to sign a single bit" ([Lamport](https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/)) is the same shape at 1979 sizes.

*Worked example: why reuse is fatal* (this note's arithmetic). Sign $m_1$ with digest bits `...0...` at position 7 and $m_2$ with `...1...` at position 7. Both secrets for position 7 are now public. If the two digests differ in $\delta$ positions, the attacker holds both secrets at all $\delta$ of them and can sign any digest that matches the two signatures everywhere else: $2^{\delta}$ digests. Two random 256-bit digests differ in about 128 positions, so $2^{128}$ forgeable digests, and finding a message whose hash lands in that set is easy.

### Winternitz: Hash Chains and the Checksum

Winternitz trades signature size for hashing. Group the digest into base-$w$ digits $x_1..x_\ell$. For each digit keep one secret $s_i$ and publish the end of a hash chain of length $w - 1$:

$$pk_i = H^{\,w-1}(s_i), \qquad \sigma_i = H^{\,x_i}(s_i), \qquad \text{verify: } H^{\,w-1-x_i}(\sigma_i) \stackrel{?}{=} pk_i.$$

*In plain English:* each digit is a position on a chain; the signer reveals the value at that position, and the verifier walks the rest of the chain to the published end.

The flaw is that anyone can walk *forwards*: from $\sigma_i$ at position $x_i$ they can compute every later position, so they can sign any digit $\ge x_i$. The fix is a **checksum** appended as extra digits:

$$C = \sum_{i=1}^{\ell} (w - 1 - x_i).$$

Raising any message digit lowers $C$, and lowering a checksum digit would mean walking a chain *backwards*, which is inverting the hash. FIPS 205 uses $w = 16$ (`lg_w = 4`) with 3 checksum digits in every parameter set ([FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf)). The target-sum variant in leanSig replaces the checksum with a fixed digit sum, which makes verification cost constant ([[Post-Quantum Signature Aggregation#leanXMSS: Target-Sum Winternitz Plus a Merkle Tree|leanXMSS]]).

*Worked example: the checksum stops a forgery* (this note's arithmetic, toy sizes). Take $w = 4$ (digits 0 to 3, chains of 3 hashes) and a 3-digit digest. The checksum is at most $3 \times 3 = 9$, which needs 2 base-4 digits.
- Signer signs digest $(2, 0, 3)$: $C = 1 + 3 + 0 = 4 = (1, 0)_4$. The signature reveals chain positions $2, 0, 3$ and checksum positions $1, 0$.
- Forger wants $(3, 0, 3)$, which only needs walking chain 1 forward from 2 to 3. But then $C = 0 + 3 + 0 = 3 = (0, 3)_4$: the first checksum digit must go from 1 down to 0, which means inverting $H$. Forgery blocked.

LM-OTS (RFC 8554) shows the size-versus-hashing trade directly for SHA-256 with $n = 32$ ([RFC 8554](https://www.rfc-editor.org/rfc/rfc8554)):

| Winternitz parameter $w$ (bits per digit) | Chains $p$ | Signature (bytes) |
|---|---|---|
| 1 | 265 | 8,516 |
| 2 | 133 | 4,292 |
| 4 | 67 | 2,180 |
| 8 | 34 | 1,124 |

Each step halves the signature and squares the chain length ($2^w - 1$ hashes per chain), so signing and verifying get slower.

### BiBa and HORS: Few-Time Signatures for Broadcast

A one-time key is wasteful for a broadcaster that signs a packet every few milliseconds. Few-time signatures make each signature reveal only a few secrets out of a large pool, chosen by the message.

**BiBa** ("Bins and Balls", Perrig, 2001). The signer holds $t$ self-authenticating values (SEALs). A message-dependent hash $G_h$ throws each SEAL into a bin; "the bins correspond to the range of the hash function $G_h$, and the balls correspond to the SEALs" ([BiBa, signing](https://users.ece.cmu.edu/~adrian/projects/biba/node6.html)). The signature is two SEALs that collide in the same bin. The signer, holding all $t$ SEALs, finds a collision easily; an attacker who has only seen the few disclosed SEALs rarely can. BiBa verifies fast but needs a large public key and about $2t$ hash calls to sign, and its broadcast protocol "requires loose time synchronization between the sender and receivers" ([BiBa](https://users.ece.cmu.edu/~adrian/projects/biba/biba.html)).

**HORS** ("Hash to Obtain Random Subset", Reyzin and Reyzin, 2002). Simpler and faster ([HORS paper](https://www.cs.bu.edu/~reyzin/papers/one-time-sigs.pdf)):
1. Key: $t$ random secrets $s_1..s_t$; public key $v_i = f(s_i)$.
2. Sign: hash the message and split the hash into $k$ pieces of $\log_2 t$ bits; each piece is an index; reveal those $k$ secrets.
3. Verify: one hash of the message plus $k$ evaluations of $f$ (17 hashes for $k = 16$).

After $r$ signatures, at most $rk$ of the $t$ secrets are public, and a forgery needs all $k$ indices of a new message to land on public ones. The paper's bound per hash attempt is

$$\Pr[\text{forge}] \le \left(\frac{rk}{t}\right)^{k}, \quad\text{i.e. } k(\log t - \log k - \log r) \text{ bits of security.}$$

*In plain English:* every signature uncovers $k$ more secrets, so security drops by about $k \log_2$ of the growth in $r$, smoothly rather than all at once.

*Worked example* (paper's parameters, this note's arithmetic for sizes). $t = 1024$, $k = 16$: one use gives $(16/1024)^{16} = 2^{-96}$; four uses give $(64/1024)^{16} = 2^{-64}$, the paper's figures. With the paper's 80-bit secrets, a signature is $16 \times 80$ bits = 160 bytes, but the public key is $1024 \times 80$ bits, about 10 KB, and HORS signs by revealing raw secrets, so it is quick: one hash to sign versus about $2t$ for BiBa.

The weakness for broadcast is the public key: 10 KB has to reach every receiver and be refreshed every few signatures. That is why most broadcast systems took the [[Broadcast Authentication and Delayed Key Disclosure|TESLA route]] (symmetric MACs plus delayed key disclosure) and why HORS survives mainly inside bigger structures that compress its public key into a Merkle root (HORST in SPHINCS, FORS in SPHINCS+).

### Merkle Trees: From One Key to Many (LMS and XMSS)

Generate $2^h$ one-time key pairs, hash each public key into a leaf, build a Merkle tree, and publish only the root. A signature is (leaf index $q$, the one-time signature, the authentication path from leaf $q$ to the root), the same proof shape as in [[Authenticated Data Structures]].

- **LMS** (RFC 8554): LM-OTS leaves, tree heights 5, 10, 15, 20 or 25; **HSS** stacks LMS trees in levels so a top tree signs the roots of lower trees, cutting key-generation time ([RFC 8554](https://www.rfc-editor.org/rfc/rfc8554)).
- **XMSS** (RFC 8391): WOTS+ leaves and bitmasked tree hashing; **XMSS^MT** is the multi-tree version ([RFC 8391](https://rfc-editor.org/rfc/rfc8391.html)).
- Signature size is one OTS plus $h$ hashes. For LMS with $w = 8$ and $h = 20$ that is about $1{,}124 + 20 \times 32 \approx 1.8$ KB (this note's arithmetic, ignoring a few type and index bytes).

The signer must use leaf $q$, then $q+1$, then $q+2$, and never go back. RFC 8554 is blunt: "If a secret key state is used twice, no cryptographic security guarantees remain", and "Developers should not use the schemes described here except in systems that prevent the reuse of secret key states" ([RFC 8554](https://www.rfc-editor.org/rfc/rfc8554)).

### Going Stateless: FORS and the SPHINCS+ Hypertree

SPHINCS+ removes the counter. Instead of "use the next leaf", it picks a leaf by hashing the message, from a tree so large that two signatures almost never pick the same one, and puts a few-time scheme at that leaf so the rare repeat does little harm.

```mermaid
flowchart TB
    PK["public key: root of top XMSS tree (32-64 bytes)"]
    L1["layer d-1: XMSS tree of WOTS+ keys"]
    L2["... d layers in all, each WOTS+ signs the root below ..."]
    L3["layer 0: XMSS tree; its leaf WOTS+ signs a FORS public key"]
    F["FORS: k trees of height a; reveal one leaf per tree"]
    M["message digest + leaf index idx = H_msg(R, PK.seed, PK.root, M)"]
    PK --> L1 --> L2 --> L3 --> F
    M --> F
    M -. "idx picks the path" .-> L3
```

- **FORS** (Forest Of Random Subsets) is HORS with its public key compressed: $k$ binary trees of height $a$ ($t = 2^a$ leaves each); the digest picks one leaf per tree; the signature reveals those $k$ leaves and their paths; the $k$ roots hash to the FORS public key. The paper calls FORS "an improvement of HORST", and a FORS signature "is never verified on its own": its public key is checked implicitly by the WOTS+ signature above it ([SPHINCS+ paper](https://par.nsf.gov/servlets/purl/10174944)).
- **The hypertree** is $d$ layers of XMSS trees, total height $h$, each of height $h' = h/d$. Only the top root is published; everything else is regenerated from a seed, so the structure is "purely virtual" and the signer can "pick a signing key at random each time and reasonably assume it has not been used before" ([SPHINCS+ paper](https://par.nsf.gov/servlets/purl/10174944)).
- **The index is derived, not chosen.** $R = \text{PRF}(SK.prf, \text{OptRand}, M)$ and $MD \,\|\, idx = H_{msg}(R, PK.seed, PK.root, M)$, so the verifier recomputes it and an attacker cannot steer signatures onto a chosen leaf.
- **Tweakable hashes.** Every hash call is keyed by its address in the virtual structure, which blocks multi-target attacks ("compute a preimage to one out of many hashes").

FIPS 205 fixes the parameters. A signature is $(1 + k(1 + a) + h + d \cdot len) \cdot n$ bytes, and every set is designed for at most $2^{64}$ signatures per key ([FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf)):

| Set (SHA2 or SHAKE) | $n$ | $h$ | $d$ | $h'$ | $a$ | $k$ | Category | Signature (bytes) |
|---|---|---|---|---|---|---|---|---|
| SLH-DSA-128s | 16 | 63 | 7 | 9 | 12 | 14 | 1 | 7,856 |
| SLH-DSA-128f | 16 | 66 | 22 | 3 | 6 | 33 | 1 | 17,088 |
| SLH-DSA-192s | 24 | 63 | 7 | 9 | 14 | 17 | 3 | 16,224 |
| SLH-DSA-192f | 24 | 66 | 22 | 3 | 8 | 33 | 3 | 35,664 |
| SLH-DSA-256s | 32 | 64 | 8 | 8 | 14 | 22 | 5 | 29,792 |
| SLH-DSA-256f | 32 | 68 | 17 | 4 | 9 | 35 | 5 | 49,856 |

"s" sets are small and slow to sign (few, tall layers); "f" sets are fast and large (many short layers).

*Worked example: where 7,856 bytes go* (this note's arithmetic). For 128s, $n = 16$ and $len = 32 + 3 = 35$ WOTS+ chains: randomizer $R$ is 1 value; FORS is $14 \times (1 + 12) = 182$ values; the hypertree auth paths are $h = 63$ values; 7 WOTS+ signatures are $7 \times 35 = 245$ values. Total $1 + 182 + 63 + 245 = 491$ values of 16 bytes = 7,856 bytes, matching the table. Almost 40% is FORS, which is why the limited-use sets below shrink FORS first.

### State Is a Distributed Systems Problem

A stateful key is a counter that must be strictly monotonic over the key's whole life, across every machine that has ever held it. That is the same invariant as a [[Leases and Fencing|fencing token]] or a [[Global ID Generation|unique ID allocator]], and it breaks in the same ways:

- **Backups and restores.** Restoring a key from last week's [[Backup and Point-in-Time Recovery|backup]] rewinds the counter. The next signature reuses a leaf.
- **Clones and snapshots.** RFC 10033 warns that "process forking or VM backup and live cloning" can cause reuse ([RFC 10033](https://www.rfc-editor.org/rfc/rfc10033)); see [[Database Branching and Zero-Copy Clones]] and [[Time in Virtual Machines]] for how often this happens to ordinary state.
- **Failover and multiple signers.** Two active signers with one key need disjoint index ranges, the same partitioning problem as ID generation.
- **Clocks.** Tying leaves to dates or release numbers needs a clock that never steps back; RFC 10033 says "Time on signing devices must not be allowed to ever move backwards, as this can cause double-signing" (compare [[Securing Time]]).

RFC 10033 (IETF PQUIP, Informational, Sep 2026; Wiggers, Bashiri, Kölbl, Goodman, Kousidis) catalogues the patterns rather than picking one ([RFC 10033](https://www.rfc-editor.org/rfc/rfc10033)):

| Pattern | Idea | Cost |
|---|---|---|
| Multiple public keys (SP 800-208) | Keep spare key pairs in reserve | More public keys to distribute and store, bad for keys in immutable ROM |
| Distributed multi-tree (SP 800-208) | A root module signs subtree roots held by other modules | Larger signatures; the root module is a single point of failure |
| Sectorization | Split one tree's leaves into sectors with their own seeds, one per device | Needs planning of sector sizes up front |
| Key/state transfer | Move the key, delete the source | Partial transfers risk overlap or loss |
| Interval reservation | Write "leaves $q..q+N$ reserved" to non-volatile memory before using them | Unused reserved leaves are lost on power failure; the RFC puts the over-provisioning at roughly 2% to 12% longer signatures |
| Time-based or pre-assigned | Leaf index = date or version number | Depends on monotonic clocks or disciplined releases |
| Backup extension | Extra bottom trees from fresh seeds, exported with a signed root, used only after disaster | Planning and storage |

Its overall advice: "Stateful HBS are not general-purpose signature schemes"; most applications should use SLH-DSA or ML-DSA; use dedicated hardware because rollback-resistant counters are hard in software; and plan for keys that live 10 to 20 years on devices that live 5 to 10 ([RFC 10033](https://www.rfc-editor.org/rfc/rfc10033)).

*Worked example: interval reservation across a crash* (this note's arithmetic; the reservation idea is RFC 10033's). An HSM holds an LMS key with $h = 20$ ($2^{20} \approx 1$ million leaves). It persists "next = 5,000" and works from an in-memory counter at 4,900. It signs leaves 4,900 to 4,947, then loses power. On restart it reads 5,000 and resumes there: leaves 4,948 to 4,999 are wasted, but none is reused. Now imagine the opposite order (sign first, persist after): a crash after signing leaf 4,948 but before persisting it restarts at 4,948 and signs it again. The rule is the [[Write-Ahead Logging|write-ahead]] rule: make the reservation durable before using it.

*Worked example: two signing sites by sectorization* (this note's arithmetic). Split the same $2^{20}$ leaves into 4 sectors of $2^{18} = 262{,}144$; give sector 0 to the primary HSM and sector 1 to the disaster-recovery HSM, keep 2 and 3 offline. Neither site needs to coordinate with the other per signature, the same reasoning as handing each node its own range in [[Global ID Generation]]. At one firmware signature per hour a sector lasts about 30 years.

### Hybrids: Stateful With a Stateless Fallback

If the danger of state is losing it, one answer is to keep a stateless scheme in reserve under the same public key. Blockstream's SHRINCS (Jonas Nick and Mikhail Kudinov; blog post December 20, 2025) does exactly this for Bitcoin: the public key is a hash of a stateful key and a stateless key; while the wallet's state is intact it signs with "unbalanced XMSS"; if the state is lost it signs with a SPHINCS+-style scheme ([Blockstream](https://blog.blockstream.com/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/)).

```mermaid
stateDiagram-v2
    [*] --> Intact: key generation
    Intact --> Intact: stateful sign (leaf q, then q+1)
    Intact --> Lost: state lost, corrupted or uncertain
    [*] --> Restored: restore from seed backup
    Restored --> Lost: state set to LOST on restore
    Lost --> Lost: stateless sign only (larger, slower)
    Intact --> Exhausted: stateful budget used up
    Exhausted --> Lost: fall back to stateless path
```

- **Why unbalanced.** In a deliberately lopsided tree, the first leaf is one step from the root, the second two steps, and so on, so early signatures are tiny. The blog gives the size as $\min(292 + 16q,\ sl) + 16$ bytes for the $q$-th signature, which is 324 bytes for $q = 1$, "more than 11x smaller than the smallest NIST-standardized scheme (ML-DSA)", and 3 to 8 KB for the stateless fallback ([Blockstream](https://blog.blockstream.com/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/)). Bitcoin addresses are mostly spent a few times, so small $q$ is the common case.
- **Static backups.** A seed backup is safe because restoring it recomputes the key with state LOST, so the restored wallet can only use the stateless path.
- **The BIP draft** (August 27, 2026; authors conduition, Ethan Heilman, Mikhail Kudinov, Oleksandr Kurbatov, Jonas Nick, remix7531) pins down WOTS+C leaves (4-bit chains, 32 chains), a flexible XMSS tree, SHA-256 truncated to 16 bytes, a 48-byte public key, 548 to 4,619-byte stateful signatures and a 5,777-byte stateless signature using SLH-DSA with a non-standard set ($d = 5$, $h' = 9$, $a = 13$, $k = 10$) whose budget is cut from $2^{64}$ to $2^{40}$ signatures. If the counter is "lost, corrupted, or uncertain", the implementation "MUST refuse stateful signing" ([SHRINCS BIP](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md)). (The blog's 324-byte figure and the BIP's 548-byte minimum come from different parameter choices; the BIP is the later, concrete one.)

leanSig, Ethereum's validator scheme, started from the other route: validators already must never sign twice per slot, so the slot number could *be* the leaf index and the slashing rule would double as state management ([[Post-Quantum Signature Aggregation#Synchronized Signatures and Why Statefulness Fits Validators|synchronized signatures]]). In December 2026 the consensus specs dropped that: verifiers accept any leaf and the signer takes leaves from a counter, so validators now have the ordinary state problem too ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558); [[Stateful Signature Key Management for Validators]]).

## ***Where It Is Now***

---

*As of December 2026: the stateless standard exists, a smaller limited-use version is in draft, stateful schemes are mandated for U.S. national-security firmware signing, and both major blockchains are designing hash-based keys around their own state models.*

| Where | Status (Dec 2026) | Source |
|---|---|---|
| FIPS 205 (SLH-DSA) | Final since Aug 13, 2024; 12 sets, $2^{64}$-signature budget | [FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) |
| NIST SP 800-230 | Initial public draft Apr 13, 2026; comments closed Jun 12, 2026; still shown as a draft on NIST's page | [NIST](https://csrc.nist.gov/pubs/sp/800/230/ipd) |
| NIST SP 800-208 | Oct 30, 2020; LMS and XMSS only in hardware modules that never export the secret key | [NIST HBS](https://csrc.nist.gov/Projects/stateful-hash-based-signatures) |
| RFC 10033 | Sep 2026, Informational; state and backup patterns | [RFC 10033](https://www.rfc-editor.org/rfc/rfc10033) |
| CNSA 2.0 (NSA FAQ v2.1, Dec 2024) | LMS and XMSS approved; HSS, XMSS^MT and SLH-DSA not allowed for national-security systems; LMS with SHA-256/192 preferred | [NSA](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF) |
| Bitcoin (SHRINCS) | BIP draft Aug 27, 2026; Liquid sidechain demo in March 2026; security analysis published Nov 2026; activation would need a soft fork, 2028 at the earliest by one estimate | [CoinDesk](https://www.coindesk.com/tech/2026/08/27/bitcoin-researchers-propose-quantum-fix-that-would-not-crowd-out-transactions), [TFTC](https://www.tftc.io/shrincs-bip-post-quantum-bitcoin-signature-tradeoffs) |
| Ethereum (leanSig, leanSPHINCS) | On lean consensus devnets; see [[Post-Quantum Signature Aggregation]] and [[Recursive Proof Aggregation]] | [leanSig](https://github.com/leanEthereum/leanSig) |

**SP 800-230: shrinking FORS for low-volume signers.** The draft adds six sets (SHA2 and SHAKE at categories 1, 3 and 5) with a hard cap of $2^{24}$ signatures per key, "tailored for use cases that require fast verification and reduced signature sizes" such as software, firmware and certificate signing, and "not approved for general-purpose use"; if the limit "cannot be guaranteed", they "must not be used" ([NIST](https://csrc.nist.gov/pubs/sp/800/230/ipd); [SP 800-230 ipd](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-230.ipd.pdf)):

| Set | $n$ | $h$ | $d$ | $a$ | $k$ | $w$ | Signature | FIPS 205 "s" equivalent |
|---|---|---|---|---|---|---|---|---|
| SLH-DSA-128-24 | 16 | 22 | 1 | 24 | 6 | 4 | 3,856 B | 7,856 B |
| SLH-DSA-192-24 | 24 | 21 | 1 | 25 | 9 | 8 | 7,752 B | 16,224 B |
| SLH-DSA-256-24 | 32 | 21 | 1 | 25 | 12 | 4 | 14,944 B | 29,792 B |

The design moves weight from the hypertree to FORS: one XMSS layer ($d = 1$) instead of 7 or 8, and a few very tall FORS trees instead of many short ones. With $2^{22}$ leaves and up to $2^{24}$ signatures, each FORS key is expected to be hit about 4 times, which is exactly the few-time regime HORS was designed for (this note's reasoning from the parameters). The cap is still a counter of sorts, but a loose one: overshooting it degrades security rather than collapsing it, and "how many firmware images will we ever sign" is far easier to bound than "which leaf did we use last".

*Worked example: the arithmetic still checks* (this note's arithmetic). For 128-24, $w = 4$ gives $len_1 = 128/2 = 64$ digits plus $len_2 = 4$ checksum digits, so $len = 68$. Then $(1 + 6 \times 25 + 22 + 68) \times 16 = 241 \times 16 = 3{,}856$ bytes, matching the draft.

**CNSA 2.0 timeline.** NSA "prefers to see this transition begin now (using LMS and XMSS)" and expected it "for some long-lived signatures in 2025"; signers must use CMVP-validated hardware ("Waivers will not be granted for this"); equipment that cannot support CNSA 2.0 is to be phased out by December 31, 2030, and CNSA 2.0 algorithms are mandated by December 31, 2031 unless noted otherwise ([NSA](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF)). Firmware signing fits stateful schemes well: few signatures, a small number of controlled signers, and verifiers (boot ROMs) that want small code and fast checks.

**SHRINCS, late 2026.** Coverage of the BIP notes about 3 transactions per second with SHRINCS versus about 6.5 with today's Schnorr signatures and about 0.36 with SLH-DSA (Blockstream's estimates), activation in 2028 at the earliest, and a November 20, 2026 security analysis estimating 121.4 to 122.7 bits of classical security resting on three unproven conjectures, with no independent audit yet ([CoinDesk](https://www.coindesk.com/tech/2026/08/27/bitcoin-researchers-propose-quantum-fix-that-would-not-crowd-out-transactions); [TFTC](https://www.tftc.io/shrincs-bip-post-quantum-bitcoin-signature-tradeoffs)). Nick says it is not meant to be Bitcoin's "final" signature scheme.

## ***Trade-offs & Open Problems***

---

*Hash-based schemes trade bytes and operational care for the most conservative security assumption on offer. The open questions are mostly about how to hold state safely, how far to cut signature budgets, and how they fit protocols designed around 64-byte signatures.*

| Scheme | Signature size (category 1-ish) | State | Main risk |
|---|---|---|---|
| Lamport (SHA-256) | 8 KiB | One use | Reuse forges |
| LM-OTS, $w = 8$ | 1,124 B | One use | Reuse forges |
| HORS ($t = 1024$, $k = 16$, 80-bit secrets) | 160 B, but ~10 KB public key | Few uses | Public key size; slow decay with use |
| LMS / XMSS, $h = 20$ | ~1.8 KB | Strict counter | Rollback, clone, failover |
| leanXMSS (Dec 2026 parameters) | 2,264 B | Counter kept by the signer | Reuse through restores, copies or a second signer; slashing protection covers only votes and blocks |
| SHRINCS (BIP) | 548 to 4,619 B; 5,777 B fallback | Counter with fallback | Unfinished proof; fallback cost |
| SLH-DSA-128-24 (draft) | 3,856 B | Budget of $2^{24}$ | Exceeding the budget |
| SLH-DSA-128s | 7,856 B | None | Size and signing time |
| SLH-DSA-128f | 17,088 B | None | Size |

(Sizes from the sources above; the LMS figure is this note's arithmetic from them; leanXMSS is from [EIP-8483](https://eips.ethereum.org/EIPS/eip-8483).)

- **Size versus assumption.** Even the smallest stateless hash-based signature is tens of times larger than Ed25519's 64 bytes. Lattice signatures are smaller but rest on newer assumptions; many designs hedge by using both (a hash-based root or firmware key, lattice keys for high-volume signing).
- **State is unforgiving and silent.** A reused leaf gives no error at signing time; the damage appears only when someone notices two signatures with the same index. Defences (hardware counters, reservation, sectorization, checking new signatures against old indices as the SHRINCS BIP suggests) all add operational surface.
- **Budgets are a middle path.** SP 800-230 and SHRINCS's $2^{40}$ fallback both cut the $2^{64}$ budget to shrink signatures. Whether operators can really bound signature counts over a decade-long key life, and how security degrades just past the cap, are left to the deployer; the SP 800-230 draft only says the sets must not be used if the limit cannot be guaranteed.
- **Key generation for tall trees.** A single XMSS layer of height 21 or 22 (the SP 800-230 sets) means building about two to four million one-time keys to compute the public key (this note's arithmetic); leanSig likewise notes that keys covering $2^{32}$ epochs are expensive and prepared incrementally ([leanSig](https://github.com/leanEthereum/leanSig)).
- **Aggregation.** Hash-based signatures do not combine like BLS; protocols that need many signatures per block prove them in a STARK instead ([[Recursive Proof Aggregation]]).
- **Broadcast.** For per-packet authentication on constrained links, few-time signatures lost to [[Broadcast Authentication and Delayed Key Disclosure|TESLA-style MACs]], but the trust anchors that bootstrap TESLA chains (such as Galileo OSNMA's ECDSA keys) still need a post-quantum signature, which is where LMS, XMSS or SLH-DSA would come in ([[Signal-Level GNSS Authentication]]).

## ***Resources***

---

*Start with RFC 8554 for a readable end-to-end stateful scheme, FIPS 205 for the stateless standard, and RFC 10033 for the operational side; the SHRINCS BIP is the most concrete recent design that mixes both.*

- [Constructing Digital Signatures from a One Way Function](https://www.microsoft.com/en-us/research/publication/constructing-digital-signatures-one-way-function/): Lamport, SRI CSL-98, Oct 1979, with his later comments.
- [A Certified Digital Signature](https://link.springer.com/chapter/10.1007/0-387-34805-0_21): Merkle, CRYPTO '89.
- [Better than BiBa: Short One-Time Signatures with Fast Signing and Verifying](https://www.cs.bu.edu/~reyzin/papers/one-time-sigs.pdf): Reyzin and Reyzin, ACISP 2002 (HORS).
- [BiBa](https://users.ece.cmu.edu/~adrian/projects/biba/biba.html): Perrig, 2001.
- [W-OTS+: Shorter Signatures for Hash-Based Signature Schemes](https://eprint.iacr.org/2017/965): Hülsing, AFRICACRYPT 2013.
- [The SPHINCS+ Signature Framework](https://par.nsf.gov/servlets/purl/10174944): Bernstein, Hülsing, Kölbl, Niederhagen, Rijneveld, Schwabe, 2019.
- [RFC 8391: XMSS](https://rfc-editor.org/rfc/rfc8391.html), May 2018.
- [RFC 8554: Leighton-Micali Hash-Based Signatures](https://www.rfc-editor.org/rfc/rfc8554), Apr 2019.
- [NIST Stateful Hash-Based Signatures project and SP 800-208](https://csrc.nist.gov/Projects/stateful-hash-based-signatures), Oct 2020.
- [FIPS 205: SLH-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf), Aug 2024.
- [SP 800-230 (initial public draft)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-230.ipd.pdf) and [its NIST page](https://csrc.nist.gov/pubs/sp/800/230/ipd), Apr 2026.
- [RFC 10033: Hash-Based Signatures: State and Backup Management](https://www.rfc-editor.org/rfc/rfc10033), Sep 2026.
- [NSA CNSA 2.0 FAQ v2.1](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF), Dec 2024.
- [SHRINCS: 324-byte stateful post-quantum signatures with static backups](https://blog.blockstream.com/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/): Blockstream, Dec 2025.
- [SHRINCS BIP draft](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md), Aug 2026.
- [CoinDesk on SHRINCS](https://www.coindesk.com/tech/2026/08/27/bitcoin-researchers-propose-quantum-fix-that-would-not-crowd-out-transactions), Aug 27, 2026; [TFTC on SHRINCS trade-offs](https://www.tftc.io/shrincs-bip-post-quantum-bitcoin-signature-tradeoffs), updated Nov 20, 2026.
- [leanSig](https://github.com/leanEthereum/leanSig): Ethereum's synchronized XMSS implementation.

## ***Related Notes***

---

*The neighbours: where these signatures are aggregated, where broadcast authentication went instead, the tree structures they are built from, and the distributed-state problems their counters share.*

- [[Post-Quantum Signature Aggregation]]: leanXMSS for validators, synchronized signatures, and the lattice alternatives.
- [[Stateful Signature Key Management for Validators]]: keeping leanXMSS leaf records safe through restores, client switches, failover and distributed validators.
- [[Recursive Proof Aggregation]]: proving many hash-based signatures in one STARK.
- [[Broadcast Authentication and Delayed Key Disclosure]]: TESLA, where BiBa and HORS were first aimed.
- [[Signal-Level GNSS Authentication]]: a trust anchor that needs a post-quantum replacement.
- [[Authenticated Data Structures]]: Merkle trees and authentication paths.
- [[Merkle Tree Certificates]]: how the web avoids carrying many large post-quantum signatures per TLS handshake.
- [[Post-Quantum Homomorphic Authentication]]: post-quantum authentication for coded data.
- [[Proof-of-Stake Consensus]] and [[Byzantine Fault Tolerance]]: where signature size and count dominate.
- [[Leases and Fencing]] and [[Global ID Generation]]: the monotonic-counter and range-partitioning problems a stateful key shares.
- [[Backup and Point-in-Time Recovery]], [[Database Branching and Zero-Copy Clones]], [[Time in Virtual Machines]]: how state gets rewound or duplicated in practice.
- [[Write-Ahead Logging]]: persist the reservation before using it.
- [[Securing Time]]: why time-indexed state needs a clock that never steps back.
