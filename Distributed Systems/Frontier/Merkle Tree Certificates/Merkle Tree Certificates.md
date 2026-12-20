---
aliases:
  - MTC
  - MTCs
  - Merkle Tree Certs
  - Landmark Certificates
  - PLANTS
tags:
  - distributed-systems
  - frontier
  - cryptography
  - post-quantum
  - transparency
  - pki
  - tls
status: complete
sources:
  - https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/
  - https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html
  - https://datatracker.ietf.org/doc/html/draft-davidben-tls-merkle-tree-certs-00
  - https://groups.google.com/a/chromium.org/g/ct-policy/c/47gNi0rlClg
  - https://datatracker.ietf.org/wg/plants/about/
  - https://go.mail-archive.com/ietf-announce@ietf.org/msg26317.html
  - https://datatracker.ietf.org/doc/html/draft-ietf-tls-trust-anchor-ids-06
  - https://blog.cloudflare.com/bootstrap-mtc/
  - https://blog.cloudflare.com/pq-ca-with-mtcs/
  - https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/
  - https://letsencrypt.org/2026/06/03/pq-certs
  - https://community.letsencrypt.org/t/merkle-tree-certificates-in-staging/254759
  - https://www.infoq.com/news/2026/11/cloudflare-merkle-certificates/
  - https://www.ietf.org/archive/id/draft-gray-plants-mtc-deploy-use-cases-01.html
  - https://downloads.bouncycastle.org/java/docs/bcpkix-jdk18on-javadoc/org/bouncycastle/cert/plants/package-summary.html
  - https://www.rfc-editor.org/rfc/rfc9162.html
created: 2026-12-18
updated: 2026-12-18
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Certificate Chain Carries Today|What a Certificate Chain Carries Today]]
    - [[#Merkle Inclusion Proofs|Merkle Inclusion Proofs]]
    - [[#Transparency Logs, Witnesses and Mirrors|Transparency Logs, Witnesses and Mirrors]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Roles|Roles]]
    - [[#Issue by Logging|Issue by Logging]]
    - [[#Subtrees: Short Proofs for a Growing Log|Subtrees: Short Proofs for a Growing Log]]
    - [[#Cosignatures and Split Views|Cosignatures and Split Views]]
    - [[#Standalone Certificates|Standalone Certificates]]
    - [[#Landmarks and Signatureless Certificates|Landmarks and Signatureless Certificates]]
    - [[#Picking a Certificate in the TLS Handshake|Picking a Certificate in the TLS Handshake]]
    - [[#How a Browser Verifies One|How a Browser Verifies One]]
    - [[#Revocation by Serial Ranges|Revocation by Serial Ranges]]
    - [[#Size Arithmetic|Size Arithmetic]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Merkle Tree Certificates (MTCs) replace "a chain of signatures per certificate" with "one signature per batch of millions of certificates, plus a short proof that yours is in the batch". They are the web's chosen route to post-quantum HTTPS because post-quantum signatures are about 40 times larger than today's.*

- **The idea.** A certificate authority (CA) appends what it certifies (domain name, a hash of the server's public key, validity dates) to its own append-only Merkle log, then signs the log's state once. A server's certificate is its log entry plus a Merkle inclusion proof ([[Authenticated Data Structures]]).
- **Transparency is built in.** In [[#Transparency Logs, Witnesses and Mirrors|Certificate Transparency]] (CT), a CA issues first and logs afterwards. With MTCs a certificate *is* a log entry, so it can't exist outside the public log. Cloudflare's phrase: "don't log what you issue, issue by logging" ([Cloudflare, Sep 2026](https://blog.cloudflare.com/pq-ca-with-mtcs/)).
- **Two shapes.** A *standalone* certificate carries an inclusion proof plus cosignatures from the CA and at least one independent mirror. A *landmark-relative* certificate carries only the proof, because the browser already holds the signed tree state (a *landmark*) delivered out of band. The common-case handshake is then one public key, one signature and a proof under 1 KB.
- **Status, Dec 18, 2026.** The IETF draft (draft-ietf-plants-merkle-tree-certs-09, Dec 2) is in working group last call. Chrome and Cloudflare ran an experiment on Chrome Beta 146 that served billions of MTCs and measured a 9% median speedup (with classical signatures); Let's Encrypt opened MTC staging on Dec 16; Chrome plans an MTC-only "Quantum-resistant Root Store" for Q3 2027.

## ***The Problem***

---

*Post-quantum signatures are big, and a TLS handshake carries several of them for every connection. Swapping them in naively would push handshakes past the size where real networks start failing.*

A typical public-web TLS handshake today authenticates the server with **five signatures and two public keys** ([Cloudflare, Oct 2025](https://blog.cloudflare.com/bootstrap-mtc/); [Let's Encrypt, Jun 2026](https://letsencrypt.org/2026/06/03/pq-certs)). Counting them in the usual setup:

| Item | Why it is there |
|---|---|
| Server's handshake signature (CertificateVerify) | Proves the server holds the private key right now |
| Signature on the leaf certificate | The intermediate CA vouches for the server key |
| Signature on the intermediate certificate | The root vouches for the intermediate |
| Two signed certificate timestamps (SCTs) | Two CT logs promise the certificate is logged |
| Leaf public key, intermediate public key | Needed to check the signatures above |

With classical algorithms this is cheap: ECDSA-P256 signatures and keys are 64 bytes. The NIST post-quantum signature ML-DSA-44 has **2,420-byte signatures and 1,312-byte public keys** ([Let's Encrypt](https://letsencrypt.org/2026/06/03/pq-certs)). A drop-in swap therefore costs:

$$
5 \times 2420 + 2 \times 1312 = 14{,}724 \text{ bytes}
$$

*In words: just the signatures and keys of a post-quantum chain add about 14.7 KB to every handshake, versus about 450 bytes for ECDSA.* Let's Encrypt cites Cloudflare measurements that at this size "a meaningful share of connections fail on real networks, and the rest slow down", and since the cost lands on every connection it judges it too expensive to enable by default. The draft itself notes that the two SCTs plus the leaf signature alone add 7,260 bytes with ML-DSA-44 ([draft-09 §1](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)).

Logs suffer too: Cloudflare estimates post-quantum signatures would grow CT log storage about **40x** ([Cloudflare, Sep 2026](https://blog.cloudflare.com/pq-ca-with-mtcs/)), at the same time as certificate lifetimes shrink and issuance volume rises.

So the question is distributed-systems shaped: *how do many parties (CAs, logs, browsers, monitors) agree that a key belongs to a name, with as few signatures on the wire as possible, without giving up the public auditability CT bought?* The [[Post-Quantum Signature Aggregation]] note asks the same question for blockchain validators; MTCs answer it with a Merkle tree instead of aggregation.

## ***Foundations***

---

*Three ideas carry the whole design: what a certificate chain actually proves, how a Merkle proof shows membership with a few hashes, and how transparency logs stay honest when nobody trusts the operator.*

### What a Certificate Chain Carries Today

A certificate binds a public key to a name. A browser trusts a fixed set of root keys; each certificate in the chain is signed by the one above it, so the browser can walk from the server's key up to a root ([[Cryptography]] covers certificates, OCSP and CRLs). The chain costs one signature per hop because each hop is signed *individually*, one certificate at a time. MTCs break that rule: the CA signs a *set*.

### Merkle Inclusion Proofs

A Merkle tree hashes items pairwise up to one root hash ([[Authenticated Data Structures]] has the full treatment). To show an item is in the tree you give the sibling hashes on its path to the root; the verifier recomputes the root. Leaves and interior nodes are hashed with different prefixes so one can't be passed off as the other (RFC 9162 uses 0x00 for leaves and 0x01 for nodes, [RFC 9162 §2.1](https://www.rfc-editor.org/rfc/rfc9162.html)).

$$
|\text{proof}| = 32 \cdot \lceil \log_2 N \rceil \text{ bytes (SHA-256)}
$$

*In words: proof size grows with the logarithm of how many certificates the signed tree covers.* Worked example: one landmark covering about 5.4 million certificates needs $\lceil \log_2 5{,}400{,}000 \rceil = 23$ hashes, or **736 bytes**; 32 hashes (1,024 bytes) covers 2^32 certificates ([draft-09 §6.5](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)). One ML-DSA-44 signature is 2,420 bytes, so a proof over five million certificates is under a third of one signature.

### Transparency Logs, Witnesses and Mirrors

**Certificate Transparency** (RFC 6962, then [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162.html)) makes CAs publish every certificate to public append-only Merkle logs, so domain owners and monitors can spot misissuance. The log proves two things: an entry is *included*, and today's tree *extends* yesterday's (a *consistency proof*). The planned [[Tamper-Evident Logs and Auditing]] note covers these logs in general.

The weak spot of any log is the **split view**: the operator shows one tree to the victim's browser and a different, clean tree to monitors. Each tree is internally valid; only comparing them reveals the lie. Two roles from the transparency-log ecosystem fix this ([draft-09 §5.3](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)):

| Role | Checks | Stores | Signs |
|---|---|---|---|
| **Witness** (C2SP tlog-witness) | New tree is consistent with the last one it saw | Only the latest tree head | A cosignature on the tree head |
| **Mirror** (C2SP tlog-mirror) | Same consistency check | A full copy of the log's entries | A cosignature, and keeps entries available if the log dies |

A relying party that demands a cosignature from an independent witness or mirror knows the tree it sees is the same tree everyone else can see, because an honest cosigner never signs two inconsistent trees. This is the same "honest parties won't sign conflicting statements" argument as [[Byzantine Fault Tolerance|BFT]] quorums and the equivocation evidence in [[Accountability and BFT Forensics]].

## ***How We Got Here***

---

*MTCs started in 2023 as an hourly-batch design for short-lived certificates, then merged with the transparency-log ecosystem's witnesses and mirrors into one growing log with landmarks. 2026 took it from draft to experiment to staging CAs.*

```mermaid
timeline
    title From CT to Merkle Tree Certificates
    2013 : Certificate Transparency, RFC 6962
    2021 : RFC 9162, CT 2.0
    2023 : draft-davidben-tls-merkle-tree-certs-00, hourly batches, 14-day lifetime
    2025 : Jun, redesign with one log per CA, cosigners, landmarks
         : Oct, Chrome and Cloudflare announce the bootstrap experiment
         : Nov, PLANTS session at IETF 124
    2026 : Jan, PLANTS working group formed
         : Feb, Chrome names MTCs its path to quantum-safe HTTPS
         : Aug, experiment winds down, 9 percent median speedup
         : Sep, Cloudflare announces an MTC CA
         : Dec, draft-09 in last call, Let's Encrypt staging
```

- **March 2023, batches.** David Benjamin and Devon O'Brien (Google) and Bas Westerbaan (Cloudflare) published the first draft. A CA issued certificates in fixed batches, recommending a `batch_duration` of one hour and a `lifetime` of 14 days; a relying party held a signed "window" of the 336 unexpired batch roots (10,752 bytes of SHA-256 hashes) fetched from a *Transparency Service*. It authenticated a key "using under 1,000 bytes", against 15,124 bytes for four Dilithium3 signatures plus an intermediate key ([draft-00](https://datatracker.ietf.org/doc/html/draft-davidben-tls-merkle-tree-certs-00)). The catch: certificates were only usable after the next batch and only by clients with a fresh window.
- **June 2025, the redesign.** Benjamin, on behalf of himself, O'Brien, Westerbaan, Luke Valenta and Filippo Valsorda, announced the current shape on Chrome's CT policy list: each CA keeps its own log of what it issued, signing a checkpoint is how the CA vouches for everything in it, *cosigners and witnesses* replace a quorum of CT logs, and roughly hourly *landmark checkpoints* are pre-distributed so certificates can drop signatures. Logging a hash of the public key means log sizes "do not increase from post-quantum at all" ([ct-policy, Jun 30 2025](https://groups.google.com/a/chromium.org/g/ct-policy/c/47gNi0rlClg)).
- **October 2025, the experiment.** Cloudflare and Chrome announced a feasibility test. Cloudflare ran a mock "bootstrap CA" on Workers that re-encoded existing certificates from trusted CAs as MTCs; Chrome's infrastructure checked the two agreed before pushing landmarks to browsers ([Cloudflare, Oct 28 2025](https://blog.cloudflare.com/bootstrap-mtc/)).
- **2026, standardization.** The IETF announced the PKI, Logs, And Tree Signatures (PLANTS) working group on Jan 8, 2026 ([ietf-announce](https://go.mail-archive.com/ietf-announce@ietf.org/msg26317.html)), after a session at IETF 124 in November 2025. Its charter requires two interoperable implementations before submission and that "misbehavior by a single party cannot compromise transparency" ([PLANTS charter](https://datatracker.ietf.org/wg/plants/about/)). On Feb 27, 2026, Chrome said it has no immediate plan to admit traditional post-quantum X.509 certificates to its root store and will build on MTCs instead ([Chrome](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/)).

## ***How It Works***

---

*A CA appends entries to one log, signs aligned subtrees, gets independent cosignatures, and hands the server two certificates: a self-contained one and a tiny one that leans on landmarks the browser already has. The section follows the IETF draft (version 09, Dec 2026).*

### Roles

| Role | Job ([draft-09 §2, §3](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)) |
|---|---|
| **CA** | Validates requests (e.g. over ACME) and certifies them by appending entries to its issuance log. The log has no public submission interface: only the CA adds entries. |
| **CA cosigner** | Run by the CA; signs checkpoints and subtrees, and is responsible for every entry under them. |
| **Other cosigners** | Witnesses or mirrors that check the log is append-only before cosigning. |
| **Authenticating party** | The TLS server; requests certificates and presents them. |
| **Relying party** | The browser; configured with trusted cosigners, a cosigner policy and, optionally, landmark hashes. |
| **Monitors** | Read the log (or a mirror) to catch misissuance, e.g. a certificate for your domain you didn't ask for. |

### Issue by Logging

Each log entry is an `MTCLogEntry`: either a `null_entry` (a placeholder the CA vouches nothing for) or a `tbs_cert_entry` holding a `TBSCertificateLogEntry` with the usual X.509 fields (issuer, validity, subject, extensions) **except** that the key is stored as `subjectPublicKeyInfoHash`, a hash of the server's public key, and no signatures are stored. Entries are capped at 65,535 bytes ([draft-09 §5.2.1](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)). Because only a key hash goes in the log, a 1,312-byte ML-DSA key costs the log 32 bytes, which is why log size doesn't grow with post-quantum keys.

```mermaid
sequenceDiagram
    participant S as Server (ACME client)
    participant CA as CA (ACME + issuance log)
    participant M as Mirroring cosigner
    participant B as Browser update service
    S->>CA: Order certificate for example.com, ML-DSA-44 key
    CA->>CA: Validate domain control
    CA->>CA: Append entry (name, key hash, validity) at index i
    CA->>CA: Sign new checkpoint and covering subtrees
    CA->>M: Checkpoint, subtrees, new entries
    M->>M: Check consistency with last tree it saw, store entries
    M-->>CA: Cosignature
    CA-->>S: Standalone certificate (entry, proof, CA + mirror cosignatures)
    Note over CA,B: Later, at the next landmark (e.g. hourly)
    CA-->>B: Landmark subtrees, checked and shipped to browsers
    CA-->>S: Landmark-relative certificate (entry, proof, no signatures)
```

Chrome's draft policy requires at least two cosignatures on a subtree: one from the issuing CA and one from a Chrome-recognized mirroring cosigner run by a different organization ([Cloudflare, Sep 2026](https://blog.cloudflare.com/pq-ca-with-mtcs/)).

### Subtrees: Short Proofs for a Growing Log

The log grows forever, so proving inclusion in the whole tree would make proofs grow too. Instead the CA signs **subtrees** covering only recent entries. A subtree $[\text{start}, \text{end})$ is the Merkle tree hash of entries start to end−1, and it is *valid* only when it is aligned ([draft-09 §4.1](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)):

$$
0 \le \text{start} \le \text{end} \le n \quad\text{and}\quad \text{start} \equiv 0 \pmod{\operatorname{BIT\_CEIL}(\text{end} - \text{start})}
$$

*In words: a subtree must start on a boundary that is a multiple of its size rounded up to a power of two, so it lines up with nodes that already exist inside the big tree.* That alignment is what lets one inclusion proof work against both the subtree and, with a consistency proof, the full log.

Any range of new entries can be covered by **two** valid subtrees. Worked example from the draft (§4.5.1): the CA has a 13-entry log and the entries added since its last checkpoint are $[5, 13)$.

- $[5, 13)$ itself is not valid: its size 8 rounds to 8, and 5 is not a multiple of 8.
- Cover it with $[4, 8)$ (size 4, starts at 4, a multiple of 4) and $[8, 13)$ (size 5 rounds to 8, starts at 8). Entry 4 was already covered last time; covering it again costs nothing.
- A certificate at index 6 proves inclusion in $[4, 8)$ with **2 hashes**: the hash of entry 7 (its sibling), then the hash of node $[4, 6)$. A certificate at index 10 proves inclusion in $[8, 13)$ with at most $\lceil\log_2 5\rceil = 3$ hashes.

A subtree inclusion proof has at most $\lceil \log_2 n \rceil$ hashes ([draft-09 §4.3](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)).

### Cosignatures and Split Views

Every cosigner signs a `CosignedSubtree`: a fixed label ("subtree/v1"), the cosigner's name, a timestamp, the log's origin, `start`, `end` and the subtree hash. A cosigner that puts a nonzero timestamp on a signature is also asserting `start = 0` and that `end` is the largest consistent tree it has seen, i.e. it is cosigning a checkpoint. **All subtrees a cosigner signs must be consistent with each other**, and a cosigner is responsible for inconsistent subtrees it signs ([draft-09 §5.3](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)). The signature format is compatible with the ML-DSA-44 construction in the C2SP tlog-cosignature spec.

How that defeats a split view, with a CA, an honest mirror M and a browser that requires CA + M:

1. The CA shows M a 1,000-entry tree $T$ and M cosigns it.
2. The CA builds a different tree $T'$ with a rogue certificate for bank.example at index 950 and asks M to cosign it.
3. M asks for a consistency proof from $T$ to $T'$. None exists (they differ at index 950), so M refuses.
4. The rogue certificate never gets M's signature, so the browser rejects it. If the CA instead adds the rogue certificate *after* index 1,000, M cosigns, keeps a copy, and bank.example's monitor finds it in M's mirror even if the CA's own log goes offline.

### Standalone Certificates

A standalone MTC is a normal-looking X.509 certificate whose fields match the log entry and whose signature field uses the algorithm identifier `id-alg-mtcProof`. The "signature" is an `MTCProof`: the subtree's start and end, the inclusion proof, and the cosignatures. The serial number encodes the log number and the entry's index (at most 2^64−1). Because the format is standard X.509 with an unusual signature algorithm, existing software can still parse it ([draft-09 §6.2-6.3](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/); [Cloudflare](https://blog.cloudflare.com/pq-ca-with-mtcs/)).

Standalone certificates work for any client that trusts the cosigners, right after issuance. Their cost is the cosignatures: with two ML-DSA-44 cosignatures that is 4,840 bytes on top of the proof.

### Landmarks and Signatureless Certificates

A **landmark** is a tree size the CA designates infrequently (hourly in the draft's example). Each landmark defines two subtrees covering everything appended since the previous landmark. Browsers get the landmark subtrees, already cosigned and checked, through their own update channel. A **landmark-relative** certificate then carries an inclusion proof to a landmark subtree and **no signatures at all**: the browser already trusts that subtree's hash ([draft-09 §6.4](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)).

```mermaid
flowchart LR
    subgraph Log["CA issuance log (append-only)"]
        L1["Landmark 41<br/>entries up to 9.1M"] --> L2["Landmark 42<br/>2 subtrees covering<br/>9.1M to 14.5M"] --> L3["Entries since<br/>landmark 42"]
    end
    L2 -- "cosigned, shipped hourly" --> B["Browser landmark store"]
    L3 -- "only standalone certs<br/>until the next landmark" --> S["Server"]
```

The browser's state is bounded. A landmark must not expire before any certificate below it, so the number of live landmarks per CA is at most

$$
\left\lceil \frac{\text{max certificate lifetime}}{\text{time between landmarks}} \right\rceil + 1
$$

*In words: you only keep landmarks young enough to contain unexpired certificates.* Worked example from the draft: a 7-day lifetime and hourly landmarks give $\lceil 168/1 \rceil + 1 = 169$ landmarks, 338 subtrees, and $338 \times 32 = 10{,}816$ bytes of state per CA. "Mistakes in landmark sequence allocation only impact availability, not security" ([draft-09 §6.4.1](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)).

A newly issued certificate can't be landmark-relative until the next landmark ships, and a browser that is offline, newly installed or behind on updates lacks recent landmarks. So servers **should deploy a standalone certificate alongside** every landmark-relative one.

### Picking a Certificate in the TLS Handshake

The browser needs a way to say which landmarks it has. That is **TLS Trust Anchor Identifiers** ([draft-ietf-tls-trust-anchor-ids-06, Sep 2026](https://datatracker.ietf.org/doc/html/draft-ietf-tls-trust-anchor-ids-06)): the client lists short OID-based trust anchor IDs in a `trust_anchors` ClientHello extension, and the server sends a certification path whose anchor matches. IDs can name *groups*, and the draft gives "a range of Merkle Tree Certificate landmarks" as its example, so one short ID covers a CA's recent landmarks. MTC landmark identifiers are designed to be used this way ([draft-09 §5.1, §7](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)).

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: ClientHello, trust_anchors = [CA X landmarks up to 42]
    alt Server's landmark cert is under landmark 42 or older
        S->>B: Landmark-relative cert (entry + 736-byte proof)
    else Browser is behind, or cert is newer than its landmarks
        S->>B: Standalone cert (entry + proof + cosignatures)
    end
    S->>B: CertificateVerify (one ML-DSA-44 signature)
    B->>B: Recompute subtree hash, check expiry, revoked ranges
```

If the server picks wrongly and the client rejects the certificate, the server can list the anchors it has in EncryptedExtensions and the client can retry once asking for one it trusts ([trust anchor IDs](https://datatracker.ietf.org/doc/html/draft-ietf-tls-trust-anchor-ids-06)).

### How a Browser Verifies One

From [draft-09 §7.2](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html):

1. Check the signature algorithm is `id-alg-mtcProof` and decode the `MTCProof`.
2. Reject serials outside $[0, 2^{64})$ and serials in a revoked range.
3. Rebuild the log entry from the certificate fields, hash it, and walk the inclusion proof to an expected subtree hash.
4. If the log number, start and end match a **trusted (landmark) subtree**, compare against its stored hash. Otherwise require "a sufficient set of valid signatures from cosigners to satisfy the relying party's cosigner requirements."
5. Carry on with the rest of normal X.509 checks; the procedure replaces only the signature check. "The relying party MUST continue to perform other checks, such as checking expiry."

The handshake's CertificateVerify then proves the server holds the private key matching the key hash in the entry.

### Revocation by Serial Ranges

Because a serial number is a position in the log, revocation can name **ranges**. A relying party is configured with revoked serial ranges, always including everything below the CA's `minSerial` and above its `maxSerial`, and on first setup should revoke every serial before the first unexpired certificate. As entries expire, the cut-off moves up, so "long-expired entries can be revoked from relying parties in bulk" ([draft-09 §1, §7](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html)). Chrome's proposed root program adds a revocation framework that replaces legacy CRLs and is limited to key-compromise events ([Chrome](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/)).

### Size Arithmetic

Authentication bytes per handshake (signatures, keys and proofs only; names and other certificate fields excluded), ML-DSA-44 throughout:

| Scheme | What is sent | Bytes |
|---|---|---|
| Classical chain today (ECDSA-P256) | 5 signatures, 2 keys at 64 bytes | ~450 |
| Post-quantum chain, drop-in | 5 × 2,420 + 2 × 1,312 | 14,724 |
| MTC, standalone | key 1,312 + handshake signature 2,420 + proof 384 + 2 cosignatures 4,840 | ~8,956 |
| MTC, landmark-relative | key 1,312 + handshake signature 2,420 + proof 736 | ~4,468 |

The proof sizes come from the draft's estimates (§6.5): a checkpoint every 2 seconds puts about 3,000 certificates in a standalone subtree (12 hashes, 384 bytes), and hourly landmarks put about 5.4 million certificates under a landmark subtree (23 hashes, 736 bytes). The common case, landmark-relative, removes about 70% of a drop-in post-quantum chain's authentication bytes; Cloudflare and Let's Encrypt describe it as smaller than today's handshake even with post-quantum algorithms, counting certificate overhead that this table leaves out. The issuance rates behind those estimates: about 591,000 certificates per hour across all CAs in Cloudflare Radar data as of Sep 18, 2026, and a projected 5.4 million per hour per CA and 23 million per hour across all CAs if certificates last 7 days.

## ***Where It Is Now***

---

*As of December 18, 2026: the spec is in last call, the field experiment is done, and the first real CAs are standing up staging and pilot issuance ahead of Chrome's 2027 root store.*

| Who | Status (date) |
|---|---|
| **IETF PLANTS** | draft-ietf-plants-merkle-tree-certs-09 posted Dec 2, 2026; "In WG Last Call"; authors Benjamin (Google), O'Brien (Apple), Westerbaan and Valenta (Cloudflare), Valsorda (Geomys) ([datatracker](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)). The charter's milestone for the standards document was Nov 30, 2026 ([PLANTS](https://datatracker.ietf.org/wg/plants/about/)). |
| **Chrome** | Phase 1, the Cloudflare feasibility study, is underway (as of Feb 27). Phase 2 (Q1 2027): existing CT log operators help bootstrap public MTCs, and CA onboarding rules are finalized. Phase 3 (Q3 2027): launch of the Chrome Quantum-resistant Root Store, MTC-only, alongside the current root program ([Chrome](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/)). |
| **Chrome + Cloudflare experiment** | Served billions of MTCs to 50% of Chrome Beta 146 for selected free-plan domains; landmark MTCs were 9% faster at the median than classical chains, mostly from dropping intermediates; classical signatures were used, so the post-quantum gain should be larger; wound down from August 2026 ([Cloudflare, Sep 29 2026](https://blog.cloudflare.com/pq-ca-with-mtcs/); [InfoQ, Nov 2026](https://www.infoq.com/news/2026/11/cloudflare-merkle-certificates/)). |
| **Cloudflare** | Becoming a public CA that issues MTCs, free for standard issuance, targeting Chrome's quantum-resistant root store in early 2027; ACME server forked from Boulder; mirroring cosigner built into Azul, its Rust transparency log, implementing C2SP tlog-mirror ([Cloudflare](https://blog.cloudflare.com/pq-ca-with-mtcs/)). |
| **Let's Encrypt** | Chose MTCs as its post-quantum path (Jun 3, 2026). Opened **MTC staging on Dec 16, 2026**: ACME profile `mtcshortlived`, ML-DSA-44 end-entity keys only; landmark-relative certificates, revocation and ARI not implemented yet; on Dec 18 its staging issuers joined Chrome's *testing* root store (Canary, never mainline Chrome). No production date ([LE community](https://community.letsencrypt.org/t/merkle-tree-certificates-in-staging/254759)). |
| **Libraries** | Bouncy Castle's Java PKIX 1.87 has an `org.bouncycastle.cert.plants` package implementing draft-08 types: validator, landmark manager, cosigner interfaces, revoked ranges ([Bouncy Castle](https://downloads.bouncycastle.org/java/docs/bcpkix-jdk18on-javadoc/org/bouncycastle/cert/plants/package-summary.html)). |
| **Beyond the web** | draft-gray-plants-mtc-deploy-use-cases-01 (Sep 2026; Entrust, Bundesdruckerei, UK NCSC, AppViewX) explores code signing, private PKI and constrained or offline devices, and says standalone MTCs should be used for code-signing artifacts ([draft](https://www.ietf.org/archive/id/draft-gray-plants-mtc-deploy-use-cases-01.html)). |

Chrome's proposed root program also changes how CAs are trusted: ACME-only issuance, "reproducible" domain validation with public proofs that independent *DCV Monitors* can re-check, a path for new CAs that first prove themselves as mirroring cosigners and DCV monitors, and continuous external monitoring that could replace annual audits ([Chrome](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/)).

## ***Trade-offs & Open Problems***

---

*MTCs buy small handshakes by assuming the client keeps fresh state and that an ecosystem of independent cosigners and monitors exists. Both assumptions are still being proven.*

| Trade-off | What you gain | What you pay |
|---|---|---|
| Landmark-relative certificates | No signatures on the wire, under 1 KB of proof | Only for clients with fresh landmarks; new certificates wait for the next landmark; servers must keep two certificates |
| One log per CA, signed by subtree | Logs don't grow with post-quantum key or signature size; transparency can't be skipped | The CA's log becomes critical infrastructure; mirrors must be independent and keep up |
| Cosigner quorum instead of SCTs | Split views need a cosigner to lie | Trust shifts to who the browser recognizes as a cosigner, and to cosigner availability |
| Short lifetimes and range revocation | Expiry does most of revocation's work, compactly | Heavy, frequent issuance; automation (ACME) is mandatory |
| Browser-shipped state | Tiny handshakes for the common case | Non-browser clients (IoT, code signing, air-gapped verifiers) lack an update channel and fall back to standalone or need their own landmark distribution |

Open problems named by the people building it:

- **Monitoring at scale.** Whether independent monitors can consume and verify MTC logs at production volume, and whether enough CAs and cosigners appear for resilience ([Cloudflare](https://blog.cloudflare.com/pq-ca-with-mtcs/)). At 23 million certificates per hour across CAs, a monitor reads thousands of entries a second.
- **Fallback balance.** How browsers should trade landmark efficiency against fallback paths for clients without fresh landmarks (same source). This is an availability problem, a cousin of cache staleness in [[Caching and Invalidation]].
- **Revocation.** SSL.com's Alicja Tendaj noted that with short validity, OCSP and CRL practice turns into how quickly a certificate can be dropped from inclusion ([InfoQ](https://www.infoq.com/news/2026/11/cloudflare-merkle-certificates/)). Let's Encrypt staging has no revocation yet.
- **Offline and constrained clients.** Devices that validate for years without updates need persistent, rollback-protected landmark state and consistency proofs before discarding old landmarks; the use-cases draft leaves its security considerations as a TODO ([draft-gray](https://www.ietf.org/archive/id/draft-gray-plants-mtc-deploy-use-cases-01.html)).
- **Clock dependence.** Expiry and landmark windows assume the client's clock is roughly right; see [[Securing Time]].
- **Coexistence.** Chrome's quantum-resistant root store runs alongside the existing one until sites opt in to quantum-only certificates, so downgrade to classical chains stays possible during the transition ([Chrome](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/)).

## ***Resources***

---

*The spec and the two deployment write-ups are the primary sources; the Chrome post is the policy plan.*

- [draft-ietf-plants-merkle-tree-certs](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) (version 09, Dec 2, 2026) and the [HTML of -09](https://www.ietf.org/archive/id/draft-ietf-plants-merkle-tree-certs-09.html): log entries, subtrees, cosignatures, landmarks, verification, size estimates.
- [draft-davidben-tls-merkle-tree-certs-00](https://datatracker.ietf.org/doc/html/draft-davidben-tls-merkle-tree-certs-00) (Mar 2023): the original batch design.
- [Merkle Tree Certificates (ct-policy, Jun 30 2025)](https://groups.google.com/a/chromium.org/g/ct-policy/c/47gNi0rlClg): the redesign around per-CA logs, cosigners and landmarks.
- [PLANTS working group](https://datatracker.ietf.org/wg/plants/about/): charter and milestones.
- [TLS Trust Anchor Identifiers, draft-06](https://datatracker.ietf.org/doc/html/draft-ietf-tls-trust-anchor-ids-06): how a client names the landmarks it holds.
- Cloudflare: [Keeping the Internet fast and secure: introducing Merkle Tree Certificates](https://blog.cloudflare.com/bootstrap-mtc/) (Oct 28, 2025) and [Building a post-quantum certificate authority with Merkle Tree Certificates](https://blog.cloudflare.com/pq-ca-with-mtcs/) (Sep 29, 2026).
- Chrome: [Cultivating a robust and efficient quantum-safe HTTPS](https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/) (Feb 27, 2026).
- Let's Encrypt: [A Post-Quantum Future for Let's Encrypt](https://letsencrypt.org/2026/06/03/pq-certs) (Jun 3, 2026) and [Merkle Tree Certificates in Staging](https://community.letsencrypt.org/t/merkle-tree-certificates-in-staging/254759) (Dec 16, 2026).
- [InfoQ: Cloudflare Develops Public CA for Post-Quantum Web Security](https://www.infoq.com/news/2026/11/cloudflare-merkle-certificates/) (Nov 2026): experiment summary and the revocation critique.
- [MTC Deployment Use Cases, draft-gray-01](https://www.ietf.org/archive/id/draft-gray-plants-mtc-deploy-use-cases-01.html): non-browser deployments.
- [RFC 9162: Certificate Transparency 2.0](https://www.rfc-editor.org/rfc/rfc9162.html): the Merkle log construction MTCs inherit.

## ***Related Notes***

---

*Where the pieces come from (Merkle proofs, transparency logs, hash-based and aggregated post-quantum signatures) and the distributed-systems ideas the design leans on.*

- [[Authenticated Data Structures]]: Merkle trees, inclusion proofs, domain separation.
- [[Tamper-Evident Logs and Auditing]] (planned): append-only logs, consistency proofs, witnesses, the general home of Certificate Transparency.
- [[Hash-Based One-Time and Few-Time Signatures]]: the other way to build post-quantum signatures from Merkle trees, and why they are large.
- [[Post-Quantum Signature Aggregation]]: the same "too many big signatures" problem for validators, solved by aggregation.
- [[Accountability and BFT Forensics]]: catching equivocation, the split-view problem in consensus form.
- [[Byzantine Fault Tolerance]] and [[Gossip and Membership]]: honest-signer quorums and comparing views.
- [[Securing Time]]: expiry and landmark windows need trustworthy clocks.
- [[Caching and Invalidation]]: landmarks are a pushed cache whose staleness costs availability, not safety.
- [[Cryptography]]: certificates, OCSP and CRLs as they work today.
- [[Onchain Threat Monitoring and Shared Blocklists]]: phishing crawlers mine CT logs for new look-alike domains, and shared blocklists lack the auditable log that CT gives certificates.
