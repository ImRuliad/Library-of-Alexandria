---
tags:
  - distributed-systems
  - set-reconciliation
  - anti-entropy
  - iblt
  - merkle-trees
  - sync
  - frontier
status: complete
sources:
  - https://ipsit.bu.edu/documents/ieee-it3-web.pdf
  - https://ics.uci.edu/~eppstein/pubs/EppGooUye-SIGCOMM-11.pdf
  - https://research.google/pubs/whats-the-difference-efficient-set-reconciliation-without-prior-context/
  - https://github.com/sipa/minisketch
  - https://people.cs.umass.edu/~gbiss/graphene.pdf
  - https://arxiv.org/abs/1905.10518v1
  - https://bitcoinops.org/en/topics/erlay/
  - https://mirror.b10c.me/bitcoin-bitcoin/34542/
  - https://arxiv.org/abs/2212.13567
  - https://github.com/hoytech/negentropy
  - https://nips.4rs.nl/nips/77
  - https://arxiv.org/pdf/2603.19820
  - https://docs.iroh.computer/protocols/documents
  - https://www.ietf.org/archive/id/draft-holmgren-at-repository-03.html
  - https://arxiv.org/abs/2402.02668
  - https://arxiv.org/html/2402.02668v3
  - https://arxiv.org/pdf/2609.14442
  - https://arxiv.org/pdf/2608.26537
  - https://arxiv.org/html/2510.27614v1
  - https://ipsit.bu.edu/documents/icbc26.pdf
  - https://delvingbitcoin.org/t/gossip-observer-new-project-to-monitor-the-lightning-p2p-network/2105/4
  - https://martin.kleppmann.com/2020/12/02/bloom-filter-hash-graph-sync.html
  - https://mohakchugh.is-a.dev/blog/rateless-iblt-set-reconciliation-without-knowing-difference-size
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Is Being Compared|What Is Being Compared]]
    - [[#The Lower Bound|The Lower Bound]]
    - [[#Three Families|Three Families]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Merkle Trees, the Baseline|Merkle Trees, the Baseline]]
    - [[#Characteristic Polynomials|Characteristic Polynomials]]
    - [[#Invertible Bloom Lookup Tables|Invertible Bloom Lookup Tables]]
    - [[#Estimating the Difference First|Estimating the Difference First]]
    - [[#BCH Sketches and Minisketch|BCH Sketches and Minisketch]]
    - [[#Rateless IBLTs|Rateless IBLTs]]
    - [[#Range-Based Set Reconciliation|Range-Based Set Reconciliation]]
    - [[#Fingerprints That Compose|Fingerprints That Compose]]
    - [[#Hybrids with Bloom Filters|Hybrids with Bloom Filters]]
    - [[#Choosing One|Choosing One]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Set reconciliation answers "what do you have that I don't, and vice versa?" with communication that grows with the size of the difference, not the size of the sets. It is the core of anti-entropy repair, blockchain transaction relay and peer-to-peer sync, and the old default (Merkle trees) now has serious rivals.*

- **The goal.** Two replicas hold sets $A$ and $B$ that mostly overlap. Find $A \setminus B$ and $B \setminus A$ while sending close to the bare minimum: roughly the bits needed to name the $d$ differing items ([Minsky, Trachtenberg and Zippel, IEEE TIT 2003](https://ipsit.bu.edu/documents/ieee-it3-web.pdf)).
- **Merkle trees** (Dynamo, Cassandra) compare hashes level by level. They need one round trip per level and do badly when differences are scattered across many leaves ([[Anti-Entropy and Repair]]).
- **Algebraic sketches** (characteristic polynomials, BCH/PinSketch, the **minisketch** library) send almost exactly $d$ items' worth of data in one message, but decoding costs grow quadratically or worse in $d$ ([minisketch](https://github.com/sipa/minisketch)).
- **Invertible Bloom lookup tables (IBLTs)** send a table of XOR sums. Subtracting the two tables cancels shared items, and "peeling" recovers the rest in linear time, at about 1.2 to 2 times the minimum size ([Eppstein et al., SIGCOMM 2011](https://ics.uci.edu/~eppstein/pubs/EppGooUye-SIGCOMM-11.pdf)).
- **Rateless IBLTs** (SIGCOMM 2024) stream coded symbols until the receiver can decode, so nobody has to guess $d$ in advance. They settle at about $1.35d$ symbols and beat Ethereum's production Merkle-trie state sync by 5.6x in completion time ([Yang, Gilad, Alizadeh](https://arxiv.org/abs/2402.02668)).
- **Range-based reconciliation** (Meyer 2022; the **negentropy** protocol) recursively splits a sorted key range and compares fingerprints of each half. It takes $O(\log n)$ rounds but needs no precomputed sketch, works on any ordered store, and is how Nostr relays (NIP-77) and iroh documents sync in 2026 ([Meyer](https://arxiv.org/abs/2212.13567), [NIP-77](https://nips.4rs.nl/nips/77)).
- **Where it is now (Nov 2026).** Bitcoin's Erlay is still not merged after seven years and has been reframed around partition resistance; a 2026 paper shows IBLTs verifying replica consistency between Oracle and MySQL in production; and theory has pushed IBLT-style sketches to $(1+\varepsilon)d$ words with constant-time updates.

## ***The Problem***
---
*Replicas drift. Finding exactly where they drifted is the expensive part of repair, and the cost of naive approaches scales with the data, not with the drift.*

Every replicated system eventually has two copies that should be equal and are not: a replica that was down, a dropped write, a lagging peer, a relay that missed some events ([[Replication]], [[Failure Models]]). Fixing it is easy once you know *which* items differ. Finding them is the problem.

| Naive approach | Cost | Why it fails |
|---|---|---|
| Send every item | $O(n)$ data | Billions of rows to find a handful of differences |
| Send every item's hash | $O(n)$ hashes | Still linear; 32 bytes per item adds up |
| Compare one hash of everything | 1 hash | Tells you *whether* they differ, not *where* |
| Keep a log of changes since last sync | $O(d)$ | Needs shared history; breaks if the log was truncated, the peer is new, or the copies diverged in ways the log didn't record |

Set reconciliation is the name for the middle ground: protocols whose communication is close to $O(d)$ for $d$ differences, **without prior context**, meaning neither side knows what the other has or what happened before ([Eppstein et al.](https://ics.uci.edu/~eppstein/pubs/EppGooUye-SIGCOMM-11.pdf)).

It matters in four places:

- **Database repair.** [[Anti-Entropy and Repair|Anti-entropy]] in Dynamo-style stores walks Merkle trees between replicas; most runs find nothing, and the scan to build trees is a big part of the cost.
- **Blockchain relay.** Nodes announce every transaction to every peer; most announcements are redundant. Erlay and Graphene use reconciliation to cut that ([[Proof-of-Stake Consensus]], [[Gossip and Membership]]).
- **Peer-to-peer and local-first sync.** Nostr relays, iroh, Willow and Automerge-style apps sync after being offline ([[CRDTs]]).
- **Cross-system verification.** Checking that a replication pipeline from one database to another actually delivered every row ([[Change Data Capture]], [[End-to-End Data Integrity]]).

## ***Foundations***
---
*Three ideas carry the whole topic: what exactly is being compared, the information-theoretic floor on communication, and the three broad strategies for approaching it.*

### What Is Being Compared

*Set reconciliation works on fixed-size identifiers, not on the data itself.*

Most systems reconcile **IDs**: a content hash of each event, a transaction ID, or a hash of (key, version) for each row. Once both sides know which IDs are missing, they fetch the items in a second step. NIP-77 is explicit that the sync "reveals which IDs each side has or needs, but does not transfer events" ([NIP-77](https://nips.4rs.nl/nips/77)).

That has two consequences:

- **An update is a delete plus an insert.** If a row changes, its (key, version) hash changes, so it shows up as one item only in $A$ and one only in $B$. One logical change counts as two differences.
- **Variable-sized items are hashed first.** Gomes and Baquero note the usual pattern of reconciling fixed-size digests and transferring elements separately, which is why "the elements are big" usually doesn't change the protocol ([Rateless Bloom Filters, 2025](https://arxiv.org/html/2510.27614v1)).

### The Lower Bound

*You cannot do better than naming the missing items, and the best protocols come within a small fraction of that.*

If each ID is $b$ bits and there are $d$ differences in a sparse universe, Minsky, Trachtenberg and Zippel show any protocol must send about

$$C_{\min} \approx d\,b - d \log_2 d \quad\text{bits.}$$

**In plain English:** you must at least spell out the $d$ differing IDs; the $d \log_2 d$ term is a small discount because the order you list them in doesn't matter. Their characteristic-polynomial protocol sends $(d+1)(b+1) - 1$ bits, essentially optimal ([IEEE TIT 2003](https://ipsit.bu.edu/documents/ieee-it3-web.pdf)).

**Worked example.** Two Nostr relays with 32-byte (256-bit) event IDs differ by $d = 100$ events. The floor is about $100 \times 256 - 100 \times 6.6 \approx 24{,}900$ bits, about 3.1 KB. Sending all 10 million IDs would be 320 MB. Every protocol in this note lives somewhere between those two numbers, and the question is how close to the 3.1 KB it gets, in how many round trips, and at what CPU cost.

A related limit: without a bound on $d$, "there is no deterministic algorithm for set reconciliation that has better than linear communication complexity", so practical protocols are either probabilistic, interactive, or both ([Minsky et al.](https://ipsit.bu.edu/documents/ieee-it3-web.pdf)).

### Three Families

*Every protocol is a variation on hashing a structure, encoding the difference algebraically, or splitting the key space.*

| Family | Idea | Rounds | Data sent | Main cost |
|---|---|---|---|---|
| **Tree of hashes** (Merkle trees, Merkle search trees) | Compare hashes top-down, descend where they differ | One per tree level | Grows with how scattered the differences are | Building and maintaining the tree |
| **Sketches** (CPI, IBLT, BCH/minisketch, Rateless IBLT) | Each side sends a fixed-size summary; combining two summaries cancels shared items and leaves the difference | One (if sized right) | Close to $d$ items | Sizing the sketch; decoding CPU |
| **Range partitioning** (range-based set reconciliation, negentropy) | Compare a fingerprint of a key range; if different, split and recurse; send small ranges as plain ID lists | $O(\log n)$ | $O(d \log n)$ at worst | Round trips; fingerprinting ranges fast |

## ***How We Got Here***
---
*The theory came from coding and communication complexity around 2000; networking researchers made it practical in 2011; blockchains and peer-to-peer sync made it popular; 2024 to 2026 removed the need to guess the difference size.*

```mermaid
timeline
    title Set reconciliation
    2001 : Characteristic polynomial reconciliation (ISIT, then IEEE TIT 2003)
    2002 : Partition reconciliation, recursive CPI
    2007 : Dynamo uses Merkle trees for anti-entropy
    2011 : Difference digests, IBLT plus strata estimator
    2018 : Graphene ships in Bitcoin Unlimited
    2019 : Erlay paper and BIP 330, built on minisketch
         : Merkle search trees
         : Graphene at SIGCOMM
    2022 : Range-based set reconciliation paper
         : negentropy
    2024 : Rateless IBLT at SIGCOMM
    2026 : Erlay RFC and new PR
         : IBLTs verify Oracle to MySQL replication in production
         : AELMDB, XYZ-Sketch, Lightning gossip reconciliation
```

**Polynomials (2001 to 2003).** Minsky, Trachtenberg and Zippel encoded each set as the polynomial whose roots are its elements, so shared elements cancel in a ratio, and showed near-optimal communication ([IEEE TIT 2003](https://ipsit.bu.edu/documents/ieee-it3-web.pdf)). Minsky and Trachtenberg's *partition reconciliation* (2002) added recursion over smaller subsets for when the difference is larger than expected ([cited in Meyer](https://arxiv.org/abs/2212.13567)). The catch was cubic decoding time.

**Hash trees in databases (2007).** Dynamo used Merkle trees per key range for anti-entropy, and Cassandra, Riak and ScyllaDB followed; that lineage is covered in [[Anti-Entropy and Repair]].

**Difference digests (2011).** Eppstein, Goodrich, Uyeda and Varghese combined the invertible Bloom filter (from the authors' earlier straggler-detection work) with a *strata estimator* that guesses $d$ first. With precomputation, decoding a 1-million-key comparison with 100 differences took 0.022 ms versus 34 seconds for CPISync ([SIGCOMM 2011, Table 1](https://ics.uci.edu/~eppstein/pubs/EppGooUye-SIGCOMM-11.pdf)).

**Blockchains (2018 to 2019).** Graphene sent a block as a deliberately leaky [[Bloom and Range Filters|Bloom filter]] plus an IBLT to fix the leaks; it became the default in Bitcoin Unlimited's Bitcoin Cash client in November 2018 ([Graphene, SIGCOMM 2019](https://people.cs.umass.edu/~gbiss/graphene.pdf)). Erlay proposed reconciliation for Bitcoin transaction relay using BCH sketches, claiming 40% bandwidth savings ([Naumenko et al., 2019](https://arxiv.org/abs/1905.10518v1)); its reconciliation is built on the libminisketch library ([Optech](https://bitcoinops.org/en/topics/erlay/), [minisketch](https://github.com/sipa/minisketch)). Auvolat and Taïani's Merkle search trees made hash trees history-independent ([cited in Meyer](https://arxiv.org/abs/2212.13567)), the idea Bluesky's AT Protocol later built on.

**Ranges (2022).** Aljoscha Meyer gave range-based reconciliation a general treatment, separating the protocol from the fingerprint and surveying secure fingerprint choices ([arXiv 2212.13567](https://arxiv.org/abs/2212.13567)). Doug Hoyte's negentropy turned it into a wire protocol, later specified for Nostr as the draft, optional NIP-77.

**No more guessing (2024 to 2026).** Rateless IBLTs removed the need to size the sketch ([SIGCOMM 2024](https://arxiv.org/abs/2402.02668)). In 2026 a self-sizing IBLT went into production for database consistency checks ([Wu et al.](https://arxiv.org/pdf/2608.26537)), and theory closed in on the optimal space ([XYZ-Sketch](https://arxiv.org/pdf/2609.14442)).

## ***How It Works***
---
*Each technique trades three things: how much data crosses the wire, how many round trips it takes, and how much CPU and stored state each side needs. Here is each one, with the arithmetic.*

### Merkle Trees, the Baseline

*A Merkle tree is a fixed hierarchy of hashes over key ranges. It is simple and incremental, but its rounds and data grow with how spread out the differences are.*

Each leaf holds a hash of the rows in a slice of the key space; each inner node hashes its children. Two replicas exchange root hashes, then descend only into subtrees whose hashes differ.

- **Rounds:** one per level, so a tree of depth 15 is up to 15 round trips (fewer if both sides ship several levels at once).
- **Data:** if $d$ differences land in $d$ different leaves, every leaf on those paths is compared and every differing leaf's whole slice is streamed. Wu et al. put it bluntly: "clustered differences are cheap; scattered ones can degrade to shipping the whole table" ([2026](https://arxiv.org/pdf/2608.26537)).
- **State:** the tree must be built (a full scan in Cassandra's classic repair) or maintained on every write (Riak's TicTac AAE), see [[Anti-Entropy and Repair]].
- **Shape matters.** Hashing concatenated children is not associative, so "different tree representations of the same set thus lead to different fingerprints" ([Meyer](https://arxiv.org/abs/2212.13567)). Dynamo-style trees avoid this by fixing the ranges up front; Merkle search trees and treaps derive the shape from the keys themselves.

**Merkle search trees in AT Protocol.** Each record key's layer comes from its SHA-256 hash, counting leading zero bits two at a time for an average fanout of 4, so "any given set of keys and values will always produce the same tree structure and root hash regardless of insertion order" ([AT repo draft-03, Sep 2026](https://www.ietf.org/archive/id/draft-holmgren-at-repository-03.html)). AT Protocol then mostly syncs by shipping *diffs between commits* (new MST nodes and records), falling back to a full snapshot when continuity breaks, so the tree is used more for verification than for blind reconciliation. Planned note: [[Content-Addressed Storage]].

### Characteristic Polynomials

*Represent a set as a polynomial whose roots are its elements. Shared elements cancel in a ratio, leaving a small rational function you can recover from a few sample points.*

$$\chi_S(z) = \prod_{x \in S} (z - x), \qquad \frac{\chi_A(z)}{\chi_B(z)} = \frac{\chi_{A\setminus B}(z)}{\chi_{B\setminus A}(z)}$$

**In plain English:** multiply $(z - x)$ for every element. Dividing Alice's polynomial by Bob's cancels the factor for every element they share, so the quotient only depends on the differences. If Alice sends her polynomial's value at $m$ agreed points, Bob can divide by his own values and interpolate the small rational function, then factor it to read off the differences ([Minsky et al.](https://ipsit.bu.edu/documents/ieee-it3-web.pdf)).

**Worked example** (over ordinary numbers for readability; real implementations use a finite field). Alice has $\{1, 2, 4\}$, Bob has $\{1, 2, 5\}$, so one difference each way.

| Point $z$ | $\chi_A(z)$ | $\chi_B(z)$ | Ratio |
|---|---|---|---|
| 0 | $(-1)(-2)(-4) = -8$ | $(-1)(-2)(-5) = -10$ | 0.8 |
| 3 | $(2)(1)(-1) = -2$ | $(2)(1)(-2) = -4$ | 0.5 |

Bob knows the ratio has the form $(z-a)/(z-b)$. From $z=0$: $a = 0.8b$. From $z=3$: $(3-a)/(3-b) = 0.5$, so $3 - 0.8b = 1.5 - 0.5b$, giving $b = 5$, $a = 4$. Alice has 4 that Bob lacks; Bob has 5 that Alice lacks. Two numbers crossed the wire, regardless of how many shared elements there were.

- **Communication:** $(m+1)(b+1) - 1$ bits for a bound $m$ on the difference: optimal.
- **Computation:** interpolation and root finding cost $O(m^3)$ field operations; the version that doesn't know $m$ costs up to $O(m^4)$ ([Minsky et al.](https://ipsit.bu.edu/documents/ieee-it3-web.pdf)).
- **Updates:** a node can keep its evaluations up to date at $O(m)$ per insert or delete.

### Invertible Bloom Lookup Tables

*An IBLT is a Bloom filter whose cells store XOR sums and counts instead of bits. Subtracting two IBLTs cancels shared items; "peeling" pure cells recovers the rest.*

Each cell has three fields: `idSum` (XOR of the IDs mapped there), `hashSum` (XOR of a check hash of those IDs) and `count`. Each ID is added to $k$ cells chosen by $k$ hash functions ([Eppstein et al.](https://ics.uci.edu/~eppstein/pubs/EppGooUye-SIGCOMM-11.pdf)).

1. Alice sends her table. Bob subtracts his cell by cell: XOR the `idSum` and `hashSum` fields, subtract `count`. Every shared ID cancels.
2. A cell is **pure** when `count` is $\pm1$ and `hashSum` equals the check hash of `idSum`. The sign says which side has it.
3. Remove a recovered ID from its other $k-1$ cells, which may make them pure. Repeat. Success when every cell is zero.

**Worked example.** Four cells, $k = 2$. Shared IDs 3 and 7; Alice also has 5, Bob also has 9. Hash positions: 3 → {0,1}, 7 → {1,3}, 5 → {0,2}, 9 → {2,3}.

| Cell | Alice `idSum` | Bob `idSum` | Difference `idSum` | Difference `count` |
|---|---|---|---|---|
| 0 | 3 ⊕ 5 | 3 | 5 | +1 |
| 1 | 3 ⊕ 7 | 3 ⊕ 7 | 0 | 0 |
| 2 | 5 | 9 | 5 ⊕ 9 = 12 | 0 |
| 3 | 7 | 7 ⊕ 9 | 9 | −1 |

Cell 0 is pure with count +1: **5 is Alice-only**. Remove 5 from cell 2: `idSum` becomes 12 ⊕ 5 = 9, `count` becomes −1, now pure: **9 is Bob-only**. Remove 9 from cells 2 and 3: everything is zero. Done in one message of four cells, though the sets could have had a million shared IDs.

**Sizing.** Peeling fails if too many IDs collide in cells that never become pure, so the table must be bigger than $d$. Eppstein et al. used $n = \alpha d$ cells and found "an overhead that is somewhat less than 2 suffices"; small differences (under 200) needed at least 50% extra, 4 hash functions worked best for small $d$ and 3 for large, and their rule of thumb was a table twice the estimated difference. In bytes, an IBLT cost about 24 bytes per difference versus about 10 for CPISync ([SIGCOMM 2011, §6](https://ics.uci.edu/~eppstein/pubs/EppGooUye-SIGCOMM-11.pdf)). The asymptotic minimum for standard hashing-based IBLTs is typically about $1.23d$ cells ([XYZ-Sketch, Table 1](https://arxiv.org/pdf/2609.14442)).

**Why it won adoption:** inserts are $O(k)$, decoding is linear in $d$, and tables are linear (you can add and subtract them), so a node can precompute one and keep it updated.

### Estimating the Difference First

*A fixed-size IBLT is useless if it's too small and wasteful if it's too big, so the classic recipe is to estimate $d$ first, which costs a round trip and some bytes.*

The **strata estimator** sorts IDs into strata by the number of trailing zeros in their hash (stratum $i$ gets about $2^{-(i+1)}$ of IDs), with a small IBLT per stratum. The receiver decodes from the sparsest stratum downward, then scales the count it recovered by $2^{i+1}$ ([Eppstein et al., Alg. 5](https://ics.uci.edu/~eppstein/pubs/EppGooUye-SIGCOMM-11.pdf)).

- 16 strata of 80 cells took about 15.3 KB for differences up to 100K.
- To be at least $d$ 99% of the time, estimates needed a correction factor of 1.39.
- Min-wise hashing was worse for small differences: its 1st-percentile estimate was 0 for every $d$ below 200.

**Self-sizing (2026).** Wu et al. observe that the IBLT's own `count` array already measures $d$: the centered energy $T$ of the counts gives $\hat d = T/\gamma$ with $\gamma = k(1 - k/M)$ for $M$ cells. If the first IBLT fails to peel, the receiver reads $\hat d$ from it and asks for a properly sized second one, so the protocol needs at most two rounds and no separate estimator ([Wu et al., 2026](https://arxiv.org/pdf/2608.26537)). Their strata-first baseline carried a fixed 40 KB summary; their fast path is a single 16 KB sketch.

### BCH Sketches and Minisketch

*BCH (PinSketch) sketches encode a set as a short syndrome. They hit the information-theoretic size almost exactly and merge by XOR, but decoding is quadratic in the capacity.*

A sketch of $b$-bit elements with capacity $c$ is exactly $b \times c$ bits (four 12-bit elements fit in 6 bytes). XORing two sketches gives a sketch of the symmetric difference, which decodes as long as the difference is at most $c$ ([minisketch](https://github.com/sipa/minisketch)).

- **Pros:** optimal size, one message, size independent of the set sizes, updates and merges are cheap.
- **Cons:** decoding is $O(c^2)$; you must still choose $c$; and the result is the symmetric difference without saying which side had which element, which needs extra structure ([XYZ-Sketch](https://arxiv.org/pdf/2609.14442)).
- **Speed:** with capacity 4096 and 1024 differences, minisketch is about 49x faster than the original PinSketch code and over 8,000x faster than CPISync on one laptop core ([minisketch](https://github.com/sipa/minisketch)).

That quadratic decode is why Erlay only reconciles the *small* leftover after a limited flood, and why Lightning developers have looked for alternatives: a 2025 Delving Bitcoin post quoting Gregory Maxwell notes minisketch's "superlinear decoding costs" and suggests Rateless IBLTs for frequent syncs ([Delving Bitcoin, Nov 2025](https://delvingbitcoin.org/t/gossip-observer-new-project-to-monitor-the-lightning-p2p-network/2105/4)).

### Rateless IBLTs

*Instead of a fixed table, the sender produces an endless stream of coded symbols. The receiver keeps reading until it can decode, so nobody has to know $d$ in advance.*

Each coded symbol has the same three fields as an IBLT cell (XOR sum, XOR of check hashes, count). An item maps to coded symbol $i$ with probability $\rho(i) = 1/(1+\alpha i)$, so every item is in symbol 0 and density falls off roughly as $1/i$; any prefix of the stream then behaves like a well-sized IBLT for some range of $d$. Implementations jump straight to the next index with a seeded random gap instead of flipping a coin per symbol ($\alpha = 0.5$ in one write-up, which reports the paper's optimum as about 0.64; [Chugh](https://mohakchugh.is-a.dev/blog/rateless-iblt-set-reconciliation-without-knowing-difference-size)). The receiver peels as symbols arrive and tells the sender to stop once everything decodes ([Yang, Gilad and Alizadeh, SIGCOMM 2024](https://arxiv.org/html/2402.02668v3)).

$$\text{symbols needed} \approx 1.35\,d \quad (d \gtrsim 100), \qquad \le 1.72\,d \text{ at worst (peak at } d = 4)$$

**In plain English:** you pay about 35% over the minimum once the difference is in the hundreds, and never more than about 72% extra, without ever estimating the difference.

**Worked example.** Two Ethereum nodes differ in 10,000 accounts. A fixed IBLT sized from an estimator that guessed 6,000 fails to peel and costs a retry; one sized at a safe 4x margin sends 40,000 cells. A Rateless IBLT sender streams symbols; the receiver stops after about 13,500. Because the stream is universal, the *same* symbols can serve every peer, whatever its difference.

- **Costs:** encoding $O(\ell \log d)$ per item and decoding $O(\ell \log d)$ per difference for $\ell$-byte items; about 3.4 million items per second per core at $d = 1000$.
- **Versus others:** 3 to 4x less communication than fixed IBLTs at similar CPU, and 2 to 2000x less CPU than PinSketch at similar communication.
- **Ethereum:** synchronizing account state, 5.6x lower completion time and 4.4x lower communication than the production Merkle trie, on historic traces ([arXiv 2402.02668](https://arxiv.org/abs/2402.02668)).

### Range-Based Set Reconciliation

*Sort the IDs. Compare one fingerprint for the whole range; where fingerprints differ, split the range and recurse; when a range is small, just send its IDs. No precomputed sketch, any ordered store will do.*

The protocol, following Meyer ([arXiv 2212.13567](https://arxiv.org/abs/2212.13567)):

1. Alice sends the fingerprint of her whole set.
2. For each range fingerprint received, Bob computes his fingerprint of the same range. **Match:** done with that range. **Small** (at most $t$ items, or the peer's range is empty): send the IDs. **Otherwise:** split into up to $b$ subranges and send a fingerprint (or ID list) for each.
3. Repeat until a side has nothing to send.

$$\text{rounds} \le 2 + 2\lceil \log_b n_{\min} \rceil - \lfloor \log_b t \rfloor, \qquad \text{bits} = O\!\left(\min(d \log n,\ n)\right)$$

**In plain English:** the number of round trips grows with the logarithm of the set size, even for a single missing item, because that item might be at the bottom of the recursion. Data sent grows with $d$ times the depth, and can never exceed sending everything.

**Worked example.** Alice has IDs {1, 3, 5, 7, 9, 11, 13, 15}; Bob has the same minus 9. Split factor $b = 2$, send IDs when a range has at most $t = 2$.

```mermaid
sequenceDiagram
    participant A as Alice (8 IDs)
    participant B as Bob (7 IDs, missing 9)
    A->>B: fp[0,16) of {1..15}
    Note over B: Bob's fp[0,16) differs
    B->>A: fp[0,8) and fp[8,16)
    Note over A: [0,8) matches. [8,16) differs
    A->>B: fp[8,12) and fp[12,16)
    Note over B: [12,16) matches. [8,12) differs, Bob has 1 ID there
    B->>A: IDs in [8,12): {11}
    Note over A: Alice has {9, 11}, so Bob lacks 9
    A->>B: IDs in [8,12): {9, 11}
    Note over B: Bob adds 9. Nothing left to send
```

Five messages for one missing item among eight; for ten million items with $b = 16$ the depth is about 6, so roughly a dozen messages. Negentropy cuts round trips by sending many buckets per message (the split factor is left to implementations) and supports a frame-size limit so messages stay small, at the cost of extra rounds ([negentropy](https://github.com/hoytech/negentropy)).

**Why people choose it despite the rounds:**

- **No sizing.** Nothing to estimate; the recursion adapts to $d$.
- **Works on live data.** Any ordered index with cheap range fingerprints is enough: a B-tree, an LSM, a sorted array.
- **Cheap when equal.** iroh's docs note that peers already in sync need only one fingerprint exchange ([iroh](https://docs.iroh.computer/protocols/documents)).
- **Natural filters.** Reconcile "events since Tuesday from these authors" by restricting the range. NIP-77 sorts by (timestamp, ID), so recent events cluster at the end ([NIP-77](https://nips.4rs.nl/nips/77)).

### Fingerprints That Compose

*Range fingerprints are only fast if the fingerprint of a range can be assembled from cached fingerprints of its pieces. That forces an associative combine, and associativity is exactly what makes some fingerprints easy to attack.*

Meyer's requirement is that the fingerprint of a set is $f(x_1) \oplus f(x_2) \oplus \dots$ for some associative $\oplus$ (a monoid). Then a balanced search tree can cache each subtree's combined value and answer any range in $O(\log n)$ ([Meyer, Prop. 2](https://arxiv.org/abs/2212.13567)).

| Combine | Speed | Security note (Meyer) |
|---|---|---|
| XOR | Fastest | Insecure: collisions found by solving a linear system over GF(2) |
| Addition mod $2^k$ | Fast | Weakened by Wagner's generalized birthday attack unless digests are long |
| Multiplication mod $n$ | Much slower (about 100x versus addition) | Rests on discrete log |
| Elliptic-curve or lattice multiset hashes | Slower | Designed to be collision resistant |

**Negentropy's choice.** Add the 32-byte IDs mod $2^{256}$, append the item count as a varint, SHA-256 the result and keep the first 16 bytes ([NIP-77](https://nips.4rs.nl/nips/77)). Addition makes range fingerprints composable; the count and final hash guard against simple mix-ups. Our reading: since the sum itself is what must not collide, its 256-bit width is what carries the security against Wagner-style attacks.

**Storage backends matter as much as the protocol.** Amparore (2026) argues that what range-based reconciliation needs from storage is a *range-summarizable order-statistics store*: a B+-tree whose branch pages carry subtree counts and composable aggregates. His AELMDB fork of LMDB stores those aggregates in LMDB's branch pages, replacing the "B-tree inside a B-tree" cache used by earlier LMDB negentropy backends, and reconciles 4.69x to 13.98x faster with lower memory ([arXiv 2603.19820](https://arxiv.org/pdf/2603.19820)).

### Hybrids with Bloom Filters

*When the difference is large relative to the set, a Bloom filter is the cheapest way to say "here is roughly what I have", and a sketch cleans up its mistakes.*

- **Graphene** (block propagation): the sender ships a Bloom filter of the block's transaction IDs with a high false-positive rate (so it's tiny) plus an IBLT; the receiver filters its mempool and uses the IBLT to discard the false positives. For larger blocks it used 12% of the bandwidth of deployed systems; Compact Blocks costs about 6 bytes per transaction ([SIGCOMM 2019](https://people.cs.umass.edu/~gbiss/graphene.pdf)).
- **Hash-graph sync** (local-first): send your heads plus a Bloom filter of hashes you've seen since the last sync, about 10 bits per item; roughly 1% of syncs need a second round trip, and nothing the peer already has is resent ([Kleppmann, 2020](https://martin.kleppmann.com/2020/12/02/bloom-filter-hash-graph-sync.html)).
- **Rateless Bloom filters** (Gomes and Baquero): stream Bloom-filter slices until another slice would cost more than it saves, then finish with a Rateless IBLT. Below 85% Jaccard similarity they send over 20% less than PinSketch and over 30% less than PBS or Rateless IBLT; at identical sets they pay about 50 KB of metadata where sketches pay a few bytes ([arXiv 2510.27614](https://arxiv.org/html/2510.27614v1)).

### Choosing One

*Pick by how big the difference usually is, how many round trips you can afford, and whether you can keep a sketch or tree updated on every write.*

| Situation | Good fit | Why |
|---|---|---|
| Differences tiny and frequent, high-latency links | minisketch / PinSketch | One message at the optimal size; quadratic decode is fine for small $d$ |
| Difference size unknown, many peers | Rateless IBLT | No estimator; one universal stream serves every peer |
| Must finish in at most two rounds, $d$ varies by orders of magnitude | Self-sizing IBLT | Reads $\hat d$ from the failed first attempt |
| Live, ordered store; want filters by time or author; low latency links | Range-based (negentropy) | No sketch to maintain; adapts to $d$; works on a B-tree |
| Need verifiable history and signatures, not just sync | Merkle search tree | Deterministic root hash that can be signed |
| Differences clustered in key ranges, tree already maintained | Merkle tree | Cheap when drift is localized |
| Large fraction differs | Bloom filter plus sketch, or just send everything | Sketch costs approach set size anyway |

## ***Where It Is Now***
---
*As of November 2026, range-based reconciliation is the workhorse of peer-to-peer sync, IBLTs have reached database consistency checking, Bitcoin's Erlay is still in review, and theory is closing the last gap to optimal.*

**Peer-to-peer sync.**
- **Nostr:** negentropy via NIP-77 is implemented in strfry, nostria-relay and the NDK sync package ([Amparore, Mar 2026](https://arxiv.org/pdf/2603.19820); [NIP-77](https://nips.4rs.nl/nips/77)). Negentropy is also used in Waku Sync ([negentropy](https://github.com/hoytech/negentropy)).
- **iroh documents:** entry metadata syncs with range-based set reconciliation, citing Meyer; blobs move separately and gossip carries live updates ([iroh](https://docs.iroh.computer/protocols/documents)).
- **Willow:** specifies a three-dimensional range-based reconciliation (cited as related work by [Amparore](https://arxiv.org/pdf/2603.19820)).
- **AT Protocol:** repositories are Merkle search trees with commit diffs; the IETF draft reached revision 03 on September 23, 2026 ([draft-holmgren-at-repository-03](https://www.ietf.org/archive/id/draft-holmgren-at-repository-03.html)).

**Bitcoin and Lightning.**
- **Erlay is still not merged.** BIP 330 dates from 2019 ([Optech](https://bitcoinops.org/en/topics/erlay/)). In February 2026 Bitcoin Core opened an RFC asking whether to continue. Simulations of 110K nodes showed unoptimized full reconciliation took 25.07 s to reach 90% of nodes versus 8.68 s for flooding; optimizations got to roughly 25% bandwidth savings for about 67% more latency. Pieter Wuille restated the goal as "increasing partition-resistance of the network." A new design (reconciliation-only extra connections) was opened as PR #35591 on June 23, 2026; July Warnet tests found 4 extra reconciliation connections cost about 2% more bandwidth versus about 43% more INV traffic for 4 extra flooding connections, and an isolated node got all 20 test transactions in 18.7 s versus 2.4 s for flooding links. As of the August 20 update, no decision ([RFC #34542](https://mirror.b10c.me/bitcoin-bitcoin/34542/)). Rust Bitcoin added `sendtxrcncl` encoding in May 2026 ([Optech](https://bitcoinops.org/en/topics/erlay/)).
- **Lightning gossip:** an ICBC 2026 paper measured that about 70% of gossip traffic was overhead, integrated several reconciliation protocols into Core Lightning, and proposed AdaptiveIBLT, which resizes from decoding feedback. CPI-based protocols sent the least data; plain CPISync was the slowest at about 40 minutes on real snapshots, while the IBLT variants and interactive CPI finished in under 19 ([Chen et al., 2026](https://ipsit.bu.edu/documents/icbc26.pdf)).

**Databases.**
- **IBLTs in production verification.** NineData's reconciliation service compares replicas across systems (Oracle to MySQL, PolarDB, Redis/Pika) with a self-sizing IBLT. Over 90 days and 41,603 table-level runs, $d$ was zero in 56.4% of runs, 91.7% finished in one round trip with a single 16 KB sketch, and every completed run on the production Oracle–MySQL link finished within two rounds; communication was 1.29 to 1.47x the oracle minimum. They report that a Rateless IBLT endpoint on a 609-million-row snapshot ran about 48x slower and peaked at about 93 GiB of memory ([Wu et al., Oct 2026](https://arxiv.org/pdf/2608.26537)).
- **Dynamo descendants** still use Merkle trees, and Cassandra's next step (CEP-45 mutation tracking) goes the log route rather than to sketches; see [[Anti-Entropy and Repair]].

**Theory.**
- **XYZ-Sketch** (arXiv, Sep 2026) reaches $(1+\varepsilon)d$ words with $O(\log 1/\varepsilon)$ update time by putting several elements per cell and decoding cells with rational function reconstruction; at $d = 10^5$ it used 57.4% less communication than spatially coupled IBLTs, and it proves a matching lower bound in its model ([arXiv 2609.14442](https://arxiv.org/pdf/2609.14442)).

## ***Trade-offs & Open Problems***
---
*No method wins on all three of communication, rounds and CPU, and the hard practical problems are about storage, adversaries and what happens when the difference is not small.*

- **Communication vs CPU.** CPI and BCH sit at the information-theoretic minimum but decode in $O(d^2)$ to $O(d^3)$; IBLTs decode in linear time but send 1.2 to 2x more; XYZ-Sketch claims to close most of that gap, not yet tested in a deployed system.
- **Rounds vs state.** Range-based methods need $O(\log n)$ round trips but no sketch; sketches need one round trip but must be kept updated or rebuilt by scanning. Over a wide-area link (a few hundred ms per round trip) the rounds dominate; inside a datacenter they barely matter.
- **Memory at scale.** NineData's report that a Rateless IBLT endpoint needed about 93 GiB on 609 million rows is a warning that "communication-optimal" and "fits on one server" are different properties.
- **Adversaries.** Composable fingerprints like XOR are breakable and addition needs wide digests ([Meyer](https://arxiv.org/abs/2212.13567)). In open networks (Nostr, Bitcoin) an attacker can choose IDs; how much grinding a 16-byte truncated negentropy fingerprint resists is not analyzed in the spec (our reading). IBLT peeling can likewise be made to fail by inputs crafted against known hash functions, which is why keyed or per-connection hashing matters (our reading).
- **Large differences.** Every method degrades toward "send everything" as $d$ approaches $n$; picking the crossover automatically is what Rateless Bloom filters and self-sizing IBLTs attempt. Eppstein et al. found sending the full list was faster once differences exceeded about 2% on a 1.2 Gbps link.
- **Updates and tombstones.** Reconciling (key, version) hashes turns an update into two differences and a delete into a tombstone that must be kept until every replica has seen it; how sketch-based repair should interact with LSM compaction and tombstone GC in databases is still mostly unexplored (our reading; see [[Anti-Entropy and Repair]], [[LSM Trees]]).
- **Latency vs bandwidth in relay.** Erlay shows the cost: reconciliation saves bandwidth but adds propagation delay, and in 2026 the case for it rests on partition resistance rather than bandwidth ([RFC #34542](https://mirror.b10c.me/bitcoin-bitcoin/34542/)).
- **Multi-party.** Most protocols are pairwise; reconciling many peers at once is a separate literature, and Rateless IBLT's universal stream is the most practical step so far toward serving many peers with one encoding.

## ***Resources***
---
*Read Minsky et al. for the bound, Eppstein et al. for IBLTs, Meyer for range-based reconciliation and Yang et al. for rateless sketches. The 2026 papers show where it is going.*

**Papers**
- [Set Reconciliation with Nearly Optimal Communication Complexity](https://ipsit.bu.edu/documents/ieee-it3-web.pdf): Minsky, Trachtenberg, Zippel. IEEE Transactions on Information Theory 49(9), 2003.
- [What's the Difference? Efficient Set Reconciliation without Prior Context](https://ics.uci.edu/~eppstein/pubs/EppGooUye-SIGCOMM-11.pdf): Eppstein, Goodrich, Uyeda, Varghese. SIGCOMM 2011. ([Google Research page](https://research.google/pubs/whats-the-difference-efficient-set-reconciliation-without-prior-context/))
- [Graphene: Efficient Interactive Set Reconciliation Applied to Blockchain Propagation](https://people.cs.umass.edu/~gbiss/graphene.pdf): Ozisik, Levine, Bissias, Andresen, Tapp, Katkuri. SIGCOMM 2019.
- [Bandwidth-Efficient Transaction Relay for Bitcoin (Erlay)](https://arxiv.org/abs/1905.10518v1): Naumenko, Maxwell, Wuille, Fedorova, Beschastnikh, 2019.
- [Range-Based Set Reconciliation](https://arxiv.org/abs/2212.13567): Aljoscha Meyer, 2022 (v2 Feb 2023).
- [Practical Rateless Set Reconciliation](https://arxiv.org/abs/2402.02668): Lei Yang, Yossi Gilad, Mohammad Alizadeh. SIGCOMM 2024.
- [Rateless Bloom Filters](https://arxiv.org/html/2510.27614v1): Pedro Gomes, Carlos Baquero, 2025.
- [Range-Based Set Reconciliation via Range-Summarizable Order-Statistics Stores](https://arxiv.org/pdf/2603.19820): Elvio G. Amparore, Mar 2026.
- [Scaling the Lightning Network with Practical Set Reconciliation](https://ipsit.bu.edu/documents/icbc26.pdf): Chen, Sinha, Starobinski, Trachtenberg. IEEE ICBC 2026.
- [IBLTs Measure Before They Decode](https://arxiv.org/pdf/2608.26537): Wu et al., Oct 2026.
- [Toward Optimal Time-Space Tradeoffs for Set Reconciliation (XYZ-Sketch)](https://arxiv.org/pdf/2609.14442): Xu et al., Sep 2026.

**Specs, code and practitioners**
- [negentropy](https://github.com/hoytech/negentropy): Doug Hoyte's protocol, spec and implementations.
- [NIP-77: Negentropy Syncing](https://nips.4rs.nl/nips/77): the Nostr wire format and fingerprint definition.
- [minisketch](https://github.com/sipa/minisketch): Pieter Wuille's BCH sketch library.
- [Bitcoin Optech: Erlay](https://bitcoinops.org/en/topics/erlay/) and [Bitcoin Core RFC #34542](https://mirror.b10c.me/bitcoin-bitcoin/34542/): Erlay's history and 2026 status.
- [iroh documents](https://docs.iroh.computer/protocols/documents): range-based reconciliation in a shipping sync library.
- [AT Protocol repository draft-03](https://www.ietf.org/archive/id/draft-holmgren-at-repository-03.html): Merkle search trees and commit diffs.
- [Using Bloom filters to efficiently synchronise hash graphs](https://martin.kleppmann.com/2020/12/02/bloom-filter-hash-graph-sync.html): Martin Kleppmann, Dec 2020.
- [Rateless IBLT: set reconciliation without knowing the difference size](https://mohakchugh.is-a.dev/blog/rateless-iblt-set-reconciliation-without-knowing-difference-size): Mohak Chugh, implementation walk-through with the mapping formula.
- [Gossip Observer thread](https://delvingbitcoin.org/t/gossip-observer-new-project-to-monitor-the-lightning-p2p-network/2105/4): minisketch vs Rateless IBLT for Lightning gossip, Nov 2025.

## ***Related Notes***
---
*Where reconciliation is used, and the structures it borrows from.*

- [[Anti-Entropy and Repair]] — Merkle-tree repair in Dynamo descendants, the main place these techniques could replace trees.
- [[Bloom and Range Filters]] — The Bloom filter that IBLTs extend, and filters used in hybrids.
- [[Gossip and Membership]] — Epidemic dissemination; reconciliation is the anti-entropy half of gossip.
- [[CRDTs]] — Local-first sync of change graphs that need efficient "what am I missing?" exchanges.
- [[Replication]] — Why replicas drift in the first place.
- [[Erasure Coding]] — Another coding-theory tool; rateless sketches borrow from rateless codes.
- [[Proof-of-Stake Consensus]] — Blockchain networks where transaction and block relay use reconciliation.
- [[Reliable Broadcast]] — Dissemination guarantees that relay protocols trade against bandwidth.
- [[End-to-End Data Integrity]] — Verifying that what arrived matches what was sent.
- [[Change Data Capture]] — Replication pipelines whose end-to-end consistency IBLT verification checks.
- [[LSM Trees]] — Storage where tombstones and compaction complicate sketch-based repair.
- [[Byzantine Fault Tolerance]] — Adversarial peers, the setting where fingerprint security matters.
- [[Content-Addressed Storage]] — Planned: prolly trees and Merkle search trees.
- [[Probabilistic Sketches]] — Other mergeable summaries shipped between nodes: HyperLogLog, theta, Count-Min, KLL, DDSketch.
- [[Erasure-Coded Block Propagation]] — Planned: the other approach to fast block dissemination.
- [[Tamper-Evident Logs and Auditing]] — Planned: Merkle logs used for verification rather than sync.
- [[Authenticated Data Structures]] — Merkle trees used to prove answers to an untrusted reader rather than to find differences.
