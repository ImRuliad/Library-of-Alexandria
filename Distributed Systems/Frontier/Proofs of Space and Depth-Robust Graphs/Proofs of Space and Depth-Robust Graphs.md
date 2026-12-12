---
aliases:
  - Proofs of Space
  - Proof of Space
  - PoSpace
  - Depth-Robust Graphs
  - Graph Pebbling
  - Proofs of Space and Time
tags:
  - distributed-systems
  - frontier
  - cryptography
  - blockchain
  - consensus
  - storage
status: complete
sources:
  - https://eprint.iacr.org/2013/796
  - https://www.iacr.org/archive/crypto2015/92160192/92160192.pdf
  - https://eprint.iacr.org/2016/333
  - https://eprint.iacr.org/2018/702/20180816:192219
  - https://eprint.iacr.org/2017/893
  - https://research-explorer.ista.ac.at/record/559
  - https://eprint.iacr.org/2016/875
  - https://eprint.iacr.org/2016/115/20160308:192215
  - https://arxiv.org/pdf/2110.04190
  - https://crypto.stanford.edu/~dabo/abstracts/VDF.html
  - https://spec.filecoin.io/algorithms/sdr/
  - https://docs.chia.net/chia-blockchain/consensus/proof-of-space-1.0/
  - https://docs.chia.net/green-paper-introduction
  - https://docs.chia.net/green-paper-appendix
  - https://github.com/Chia-Network/chips/blob/95b9c2a4098e3fb80eb7f08bff2218c5f73d6e92/CHIPs/chip-0048.md
  - https://www.chia.net/blog/changes-coming-to-3-0/
  - https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-timeline/
  - https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-faq/
  - https://github.com/Chia-Network/chia-docs/pull/1160
  - https://github.com/Chia-Network/chia-blockchain/releases
  - https://eprint.iacr.org/2025/942
  - https://arxiv.org/abs/2505.14891
  - https://docs.spacemesh.io/docs/learn/post
  - https://spacemesh.io/blog/notes-on-relaunch
  - https://rettig.substack.com/p/spacemesh-postmortem
  - https://bravenewcoin.com/insights/the-peoples-coin-spacemesh-launches-following-five-years-of-research
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Labels and the Pebbling Game|Labels and the Pebbling Game]]
    - [[#Depth-Robust Graphs|Depth-Robust Graphs]]
    - [[#Stacking Layers to Close the Gap|Stacking Layers to Close the Gap]]
    - [[#Function Inversion and Hellman's Trade-Off|Function Inversion and Hellman's Trade-Off]]
    - [[#Why Space Alone Can't Run a Chain|Why Space Alone Can't Run a Chain]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The DFKP Protocol, Commit Then Challenge|The DFKP Protocol, Commit Then Challenge]]
    - [[#Filecoin SDR, a Proof of Space Holding Real Data|Filecoin SDR, a Proof of Space Holding Real Data]]
    - [[#Chia Plots, Nested Tables Instead of Graphs|Chia Plots, Nested Tables Instead of Graphs]]
    - [[#Chia Proof of Space and Time, Adding a Clock|Chia Proof of Space and Time, Adding a Clock]]
    - [[#Chia Proof of Space 2, Fighting Compression|Chia Proof of Space 2, Fighting Compression]]
    - [[#Spacemesh, Space Plus Elapsed Time|Spacemesh, Space Plus Elapsed Time]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A proof of space shows that someone has set aside a large amount of disk, so disk can stand in for burned energy or locked money as the cost of a vote. The hard part is making sure a cheater can't keep a small file and recompute the rest on demand.*

- **The idea:** the prover fills $N$ bytes with values that are slow to recompute, commits to them with a Merkle root, then answers random spot checks. Honest answers are a few disk reads; a cheater who deleted data must recompute it ([Dziembowski, Faust, Kolmogorov, Pietrzak, CRYPTO 2015](https://eprint.iacr.org/2013/796)).
- **Graphs make recomputation slow.** Each stored value is a hash of its parents' values in a directed graph. If the graph is **depth-robust**, deleting any small fraction of values still leaves a long chain of hashes that must be redone one after another ([Alwen, Blocki, Pietrzak](https://eprint.iacr.org/2016/875); [definition](https://arxiv.org/pdf/2110.04190)).
- **Layers make the bound tight.** Stacking depth-robust graphs and expanders forces a cheater to keep at least $(1-\varepsilon)N$ of the space, with only $O(\log(1/\varepsilon))$ layers ([Fisch, Tight Proofs of Space and Replication](https://eprint.iacr.org/2018/702/20180816:192219)). Filecoin's sealing (SDR) is this idea, applied to real data.
- **Chia skips graphs.** Its plots are tables built on a function with no good time-memory trade-off, $S^k \cdot T \in \Omega(N^k)$ ([Abusalah et al., ASIACRYPT 2017](https://research-explorer.ista.ac.at/record/559)).
- **Space alone can't order a chain.** Under changing participation, no longest-chain rule built only on proofs of space is secure ([Baig and Pietrzak, 2025](https://eprint.iacr.org/2025/942)). Chia adds **verifiable delay functions** (a sequential "proof of time"); Spacemesh adds a two-week proof of elapsed time.
- **Dec 2026:** Chia's Proof of Space 2 (a new plot format meant to end plot compression) is written and documented, but its hard fork has no activation height yet ([Chia FAQ, updated Dec 2, 2026](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-faq/)).

## ***The Problem***

---

*Open networks need a scarce resource to stop one person from posing as thousands. Disk is cheap to hold once filled and uses little power afterward, but only if "filled" can be checked.*

An open blockchain has no list of members. Anyone can start a thousand nodes, so "one node, one vote" fails (a Sybil attack). [[Proof-of-Stake Consensus]] lists the usual answers: burned energy (proof of work), locked money (proof of stake), or chosen trust. A **proof of space** offers a fourth: allocated disk.

The appeal is that the cost is paid mostly up front. Proof of work burns energy on every attempt. A proof of space spends computation once to fill the disk, and afterward each check is a handful of reads ([DFKP](https://eprint.iacr.org/2013/796)).

The difficulty is the gap between *holding* data and *being able to produce* it. A naive design asks the prover to store hashes $H(\text{id}, i)$ for $i = 1, \dots, N$ and answer "what is entry $i$?" The cheater simply stores nothing and computes $H(\text{id}, i)$ when asked, which takes one hash. Any useful design must make missing data **expensive to regenerate**, and the cost must hold up against two cheaper strategies:

| Cheater's strategy | What it does | What must stop it |
|---|---|---|
| Recompute on demand | Stores little, rebuilds each challenged value | Values that need long *sequential* work to rebuild |
| Time-memory trade-off | Stores a small table of hints that speeds up rebuilding | A function or graph with no good trade-off |
| Compression | Stores a smaller encoding, decodes when challenged | Encodings close to incompressible, or decoding slower than the deadline |
| Rental | Rents GPUs briefly to simulate disk it doesn't own | Simulation too costly per challenge |
| Grinding | Re-rolls plots or challenges until one wins | Unique proofs and unpredictable challenges |

This is the same problem the [[Proofs of Storage and Retrievability|storage proofs]] note meets with Filecoin's *generation attack*, where a provider deletes data it can rebuild. There the data is the client's; here the "data" is random-looking filler whose only job is to occupy disk.

## ***Foundations***

---

*Five ideas: labels computed along a graph, depth-robustness so deletions leave long chains, stacked layers for a tight bound, inversion-hard functions as an alternative, and an extra clock because space can be re-rolled.*

### Labels and the Pebbling Game

Take a directed acyclic graph on $N$ nodes. Each node $v$ gets a **label**

$$
\ell(v) = H\big(\text{id},\ v,\ \ell(p_1), \dots, \ell(p_d)\big)
$$

where $p_1, \dots, p_d$ are $v$'s parents and $\text{id}$ is the prover's identity ([DFKP](https://www.iacr.org/archive/crypto2015/92160192/92160192.pdf)). *In plain English:* a node's value depends on its parents' values, so you can't compute a label until you've computed everything above it. Putting $\text{id}$ in every hash means two identities can't share one file.

Cryptographers reason about this with a **pebbling game**: a pebble on a node means "this label is in memory." You may place a pebble on a node only if all its parents have pebbles, and you may remove pebbles at will ([DFKP](https://eprint.iacr.org/2013/796)). Placing a pebble costs one hash; keeping pebbles costs memory. The game turns "how much space and time does a cheater need?" into a question about the graph.

*Worked example* (a 5-node line $v_1 \to v_2 \to v_3 \to v_4 \to v_5$):

| Labels the cheater kept | Space used | Worst challenge | Hashes to answer |
|---|---|---|---|
| All five | 100% | any | 0 |
| $\ell_1$ only | 20% | $\ell_5$ | 4, one after another |
| $\ell_1, \ell_3$ | 40% | $\ell_5$ | 2 ($\ell_4$, then $\ell_5$) |

A line is a bad graph. Keep every tenth label and any label is at most nine hashes away, so a cheater stores 10% and pays almost nothing. The graph needs a property that survives *any* choice of what to keep.

### Depth-Robust Graphs

A DAG is **$(e, d)$-depth-robust** if "for any subset $S \subseteq V$ of at most $e$ nodes the graph $G - S$ contains a directed path of length $d$" ([Blocki et al., arXiv 2110.04190](https://arxiv.org/pdf/2110.04190)).

*In plain English:* whichever $e$ labels the cheater keeps (or, equivalently, whichever nodes it removes from the "already known" set), there remains a path of $d$ unknown labels, and those $d$ hashes must be computed in order. Parallel hardware doesn't help with a chain.

Key facts:

- **They exist with linear parameters.** Erdős, Graham and Szemerédi (1975) gave a randomized construction with $e, d = \Omega(N)$ and maximum in-degree $O(\log N)$ (same source).
- **Low degree has a price.** Any DAG is $(N \cdot i \cdot \text{indeg}(G)/\log N,\ N/2^i)$-reducible for every $i \ge 1$, so with in-degree $o(\log N)$ it can't be depth-robust with both $e$ and $d$ linear in $N$ (same source, citing Valiant 1977 and Alwen–Blocki 2016).
- **Depth-robustness is what makes memory hardness.** The cumulative pebbling cost of a graph is at least $e \cdot d$ (same source), and high depth-robustness is both sufficient and necessary for high parallel cumulative cost ([Alwen, Blocki, Pietrzak, EUROCRYPT 2017](https://eprint.iacr.org/2016/875)).

The same graphs sit under data-independent memory-hard password hashes like Argon2i, used for disk encryption keys in [[Disk and File Encryption]]. Attacks there show what happens when the graph isn't robust enough: Argon2i's cost can be cut to $O(n^{7/4} \log n)$ ([Alwen and Blocki, 2016](https://eprint.iacr.org/2016/115/20160308:192215)), later $O(n^{1.71})$ ([Alwen, Blocki, Pietrzak](https://eprint.iacr.org/2016/875)), well below the $n^2$ its designers hoped for.

*Worked example* (why depth-robust beats a line): a 1,000-node line is $(100, 9)$-reducible, since removing every tenth node leaves only 9-node paths. If a 1,000-node graph were $(250, 250)$-depth-robust, a cheater who deleted any 250 labels would still face a 250-hash chain on some challenge, and the cumulative pebbling cost of the graph would be at least $250 \times 250 = 62{,}500$ hash-memory units.

### Stacking Layers to Close the Gap

One depth-robust graph gives only a loose bound. DFKP's main construction guarantees a cheater must keep $c \cdot N$ for some constant $c < 1$, or else spend $\Omega(N)$ hashes per challenge ([CRYPTO 2015](https://www.iacr.org/archive/crypto2015/92160192/92160192.pdf)). A cheater might store half and still pass.

Two lines of work tighten this by **stacking layers**, where each layer's labels depend on the layer below through an expander graph, so missing labels in one layer spread to many in the next:

- **Stacked bipartite expanders** ([Ren and Devadas, TCC 2016](https://eprint.iacr.org/2016/333)): simpler and more efficient than superconcentrator-based constructions, with tighter space bounds, and the analysis also tightened Balloon hashing.
- **Stacked depth-robust graphs** ([Fisch, ePrint 2018/702, EUROCRYPT 2019](https://eprint.iacr.org/2018/702/20180816:192219)): the honest prover uses exactly $N$; for any $\varepsilon > 0$ no adversary passes with less than $(1-\varepsilon)N$; the number of layers is only $O(\log(1/\varepsilon))$, the degree doesn't depend on $\varepsilon$, proofs are $O(d/\varepsilon)$, and the bound holds against parallel attacks.

$$
\text{space a cheater must keep} \;\ge\; (1 - \varepsilon)\,N \quad\text{with}\quad L = O\!\left(\log \tfrac{1}{\varepsilon}\right) \text{ layers}
$$

*In plain English:* each extra layer shrinks the slack a cheater can get away with by a constant factor. *Worked example:* moving from $\varepsilon = 10\%$ to $\varepsilon = 1\%$ multiplies $\log(1/\varepsilon)$ by $\log 100 / \log 10 = 2$, so roughly twice the layers buys a tenfold tighter bound. Fisch's construction also gives a proof of replication; a variant, ZigZag, makes extracting the stored data fast and parallel at the cost of about twice the levels (same source). That is the family Filecoin's SDR comes from.

### Function Inversion and Hellman's Trade-Off

A different approach avoids graphs. The prover stores a table that lets it **invert** a function: given challenge $y$, find $x$ with $f(x) = y$. Honest provers sort the table by output and look $y$ up.

The danger is Hellman's 1980 time-memory trade-off: with $S$ bits of hints, a cheater can invert a random function in time $T$ with $S^2 \cdot T \approx N^2$, for example $S = T \approx N^{2/3}$; the best known lower bound for random functions is only $S \cdot T \in \Omega(N)$ ([Abusalah, Alwen, Cohen, Khilko, Pietrzak, Reyzin, ASIACRYPT 2017](https://research-explorer.ista.ac.at/record/559)).

*Worked example:* a plot with $N = 2^{32}$ entries. Hellman's attack with $S = T \approx N^{2/3} \approx 2.6$ million: the cheater stores hints for 2.6 million of 4.3 billion entries (0.06%) and answers with about 2.6 million hash evaluations, cheap on a GPU. A plain function-inversion proof of space is useless.

Abusalah et al. build functions that resist this. The simplest is $h(x) = g(x, x')$ where $f(x) = \pi(f(x'))$, with $g$ a random function, $f$ a random permutation and $\pi$ a fixed-point-free involution such as flipping all bits; inverting it on an $\varepsilon$ fraction of outputs needs $S^2 \cdot T \in \Omega(\varepsilon^2 N^2)$. Nesting the idea gives, for any constant $k$, a function that can't be inverted unless

$$
S^k \cdot T \in \Omega(N^k)
$$

([same source](https://research-explorer.ista.ac.at/record/559)). *In plain English:* storing a fraction $1/r$ of the table forces about $r^k$ work per challenge. *Illustration, ignoring constants:* keeping one sixteenth of the table costs about $16^2 = 256$ evaluations at $k = 2$, but $16^6 \approx 16.8$ million at $k = 6$. The function can't be evaluated forward efficiently, but its whole table can be built in quasilinear time, which is all a proof of space needs. Chia's plots nest this construction six times, giving seven tables ([Chia docs](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-1.0/)).

### Why Space Alone Can't Run a Chain

Stake can't be copied, but space can be **re-rolled**: a farmer can make fresh plots and compute several proofs for one challenge ([Chia green paper](https://docs.chia.net/green-paper-introduction)). Combined with the "nothing at stake" problem that proof-of-stake also has, this makes a pure proof-of-space longest chain fragile.

Baig and Pietrzak made it precise ([ePrint 2025/942](https://eprint.iacr.org/2025/942); [arXiv 2505.14891](https://arxiv.org/abs/2505.14891)). Let honest space exceed the adversary's by a factor $\varphi > 1$, let honest space change by a factor $1 \pm \varepsilon$ per block (dynamic availability), and let replotting take $\rho$ blocks. Then:

$$
\text{for any chain-selection rule, the adversary can win with a fork of length } \frac{\varphi^2 \rho}{\varepsilon}
$$

and a (deliberately strange) rule exists that needs forks of at least $\varphi \rho / \varepsilon$. *In plain English:* finality depth can't be bounded by space alone; the authors conclude an extra primitive such as a VDF seems necessary.

A **verifiable delay function** "requires a specified number of sequential steps to evaluate, yet produces a unique output that can be efficiently and publicly verified" ([Boneh, Bonneau, Bünz, Fisch, CRYPTO 2018](https://crypto.stanford.edu/~dabo/abstracts/VDF.html)). The canonical form is $t$ repeated squarings, $y = x^{2^t}$, in a group of unknown order; parallel hardware can't skip squarings without the group's order ([Chia green paper appendix](https://docs.chia.net/green-paper-appendix)). It is a clock nobody can run faster by spending more, which is what a space-based chain is missing. The proofs, the choice of group and the hardware race are in [[Verifiable Delay Functions and Randomness Beacons]].

## ***How We Got Here***

---

*Graph pebbling and time-memory trade-offs are 1970s ideas. They met blockchains in 2013, were tightened in 2016 to 2019, and the 2025 to 2026 work is about attacks that come from cheap compute.*

```mermaid
timeline
    title Proofs of space
    1975 : Depth-robust graphs exist (Erdős, Graham, Szemerédi)
    1980 : Hellman time-memory trade-off
    1992 : Proofs of work (Dwork, Naor)
    2013 : Proofs of space posted (ePrint 2013/796)
    2015 : DFKP at CRYPTO, Spacecoin sketch
    2016 : Stacked expanders (TCC), Argon2i attacks
    2017 : Depth-robustness and memory hardness (EUROCRYPT)
         : Beyond Hellman (ASIACRYPT)
    2018 : VDFs (CRYPTO), tight stacked DRGs (ePrint)
    2023 : Spacemesh mainnet (July)
    2024 : Chia plot filter 1 in 256 (June)
    2025 : CHIP-48 draft (May), no-go result for space-only chains
    2026 : Chia announces 3.0 fork (Feb 27), height made TBD (Oct)
```

- **1975 to 1992, ingredients.** Erdős, Graham and Szemerédi showed sparse depth-robust graphs exist ([cited in arXiv 2110.04190](https://arxiv.org/pdf/2110.04190)). Hellman's trade-off showed why plain inversion tables leak ([cited in Abusalah et al.](https://research-explorer.ista.ac.at/record/559)). Dwork and Naor proposed proofs of work against spam in 1992 ([cited in DFKP](https://eprint.iacr.org/2013/796)).
- **2013 to 2015, proofs of space.** DFKP defined the two-phase protocol, built one scheme from Paul–Tarjan–Celoni graphs (a cheater needs about $N/\log N$) and a stronger one from graphs of in-degree $O(\log\log N)$ (a cheater needs $\Omega(N)$ space or $\Omega(N)$ hashes per check), and sketched Spacecoin as a currency without energy-intensive mining ([CRYPTO 2015](https://www.iacr.org/archive/crypto2015/92160192/92160192.pdf)).
- **2016 to 2019, tightness and alternatives.** Ren and Devadas stacked expanders ([TCC 2016](https://eprint.iacr.org/2016/333)); Alwen, Blocki and Pietrzak tied depth-robustness to memory hardness ([EUROCRYPT 2017](https://eprint.iacr.org/2016/875)); Abusalah et al. gave inversion-hard functions that became Chia's plots ([ASIACRYPT 2017](https://research-explorer.ista.ac.at/record/559)); Boneh et al. formalized VDFs and listed leader election and proofs of replication among the uses ([CRYPTO 2018](https://crypto.stanford.edu/~dabo/abstracts/VDF.html)); Fisch made the bound tight with stacked DRGs ([ePrint 2018/702](https://eprint.iacr.org/2018/702/20180816:192219)).
- **2020s, production and its pressures.** Chia pairs proofs of space with class-group VDFs ([green paper](https://docs.chia.net/green-paper-introduction)); Filecoin seals sectors with SDR ([spec](https://spec.filecoin.io/algorithms/sdr/)); Spacemesh pairs proofs of space with a proof of elapsed time ([docs](https://docs.spacemesh.io/docs/learn/post)). Then cheap GPUs made time-space trade-offs profitable, leading to Chia's new plot format ([CHIP-48](https://github.com/Chia-Network/chips/blob/95b9c2a4098e3fb80eb7f08bff2218c5f73d6e92/CHIPs/chip-0048.md)).

## ***How It Works***

---

*Every deployed design has the same skeleton: fill disk slowly, commit, answer cheap random checks. They differ in what fills the disk (graph labels, inversion tables, real data) and in what supplies time.*

### The DFKP Protocol, Commit Then Challenge

From the CRYPTO 2015 paper ([DFKP](https://www.iacr.org/archive/crypto2015/92160192/92160192.pdf)):

1. **Initialization.** The prover computes every label of the graph, builds a Merkle tree over them and sends only the root $\varphi$. The verifier challenges random nodes; the prover opens each with its parents' labels and Merkle paths, and the verifier checks that each label was hashed correctly. If all checks pass, the verifier keeps $\varphi$ and nothing else. The prover keeps the whole tree.
2. **Execution** (repeated later). The verifier sends a random set of $\Theta(\gamma)$ nodes; the prover opens those labels against $\varphi$. Honest provers do no hashing beyond reading.

Security is stated as an $(N_0, N_1, T)$ adversary: $N_0$ is what it stores between the phases, $N_1$ its total space during execution, $T$ the random-oracle queries it makes then. A cheater outside the bounds is accepted with probability at most $2^{-\Theta(\gamma)}$ (same source).

```mermaid
sequenceDiagram
    participant P as Prover
    participant V as Verifier
    Note over P: Initialization (slow, once)
    P->>P: label all N nodes along the graph
    P->>V: Merkle root φ
    V->>P: check a few random nodes
    P->>V: labels, parent labels, Merkle paths
    V->>V: recompute those labels, keep φ only
    Note over P,V: Execution (cheap, repeated)
    V->>P: random challenge set
    P->>V: opened labels and paths
    V->>V: verify against φ
```

### Filecoin SDR, a Proof of Space Holding Real Data

Filecoin's sealing is a stacked-DRG proof of space whose last layer is used as a key to encode the client's data, so the disk holds useful bytes rather than filler. The full pipeline is in [[Proofs of Storage and Retrievability#Filecoin PoRep, Sealing a Unique Replica|Proofs of Storage and Retrievability]]; the graph parts are ([spec](https://spec.filecoin.io/algorithms/sdr/)):

- **Within a layer:** each node has depth-robust-graph parents chosen by *bucket sampling*, seeded from the PoRep ID and node index, and node $v$ always includes $v-1$. Labeling a layer is therefore strictly sequential.
- **Between layers:** expander parents from the previous layer, chosen through a Feistel-network pseudorandom permutation over the expander edges.
- **Label:** $\ell(v, l) = \text{Sha254}(\text{ReplicaID} \,\|\, l \,\|\, v \,\|\, \text{parent labels})$, with 37 parent labels in each hash input.
- **Goal, in the spec's words:** "a sequential and regeneration resistant encoding scheme."

*Worked example* (deriving the expander degree): a 32 GiB sector is $2^{35}$ bytes in 32-byte nodes, so $2^{30}$ nodes per layer. The spec gives the expander-edge count per layer as $d_{\exp} \cdot N_{\text{nodes}} = 2^{33}$, so $d_{\exp} = 2^{33} / 2^{30} = 8$ expander parents per node. With 11 layers, the docs put sequential labeling at about 3 hours per 32 GiB (see the storage-proofs note), which is why a provider can't regenerate a deleted replica inside a 30-minute proof deadline.

### Chia Plots, Nested Tables Instead of Graphs

Chia's original format (v1) is the Abusalah et al. construction "nested six times (thereby creating seven tables)" plus engineering heuristics ([Chia docs](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-1.0/)):

- Each of the seven tables has $2^k$ entries; an entry in table $i$ points to two entries in table $i-1$, and table 1 entries hold pairs of $k$-bit $x$-values. The minimum is $k = 32$, a 101.4 GiB plot.
- A proof is 64 $x$-values with the required relationship, 256 bytes at $k = 32$.
- To save disk reads, the farmer first follows one branch to get two $x$-values and hashes them into a 256-bit **quality string**, about 7 to 9 disk seeks. Only if that quality, with difficulty and plot size, gives a low enough iteration count does it fetch the full proof.
- A **plot filter** decides which plots may answer: since block 5,496,000 (June 2024), only plots whose hash of plot ID, challenge and signage point starts with 8 zero bits, 1 in 256.

The green paper's simpler version shows the shape: with $f(x) = H(\text{id}, x)$ and $g(x, x') = H(\text{id}, x, x')$ truncated to $\ell$ bits, a proof for challenge $y$ is a pair $x \ne x'$ with $f(x) = f(x')$ and $g(x, x') = y$. About $1 - 1/e \approx 63\%$ of challenges have a proof, the expected number is 1, and $\ell = 40$ is about 10 TB ([green paper appendix](https://docs.chia.net/green-paper-appendix)).

### Chia Proof of Space and Time, Adding a Clock

Chia orders blocks with VDFs run by **timelords** ([green paper](https://docs.chia.net/green-paper-introduction)):

- The chain is split into a challenge chain, a reward chain, an infused challenge chain and a foliage chain that carries transactions. A block's *trunk* holds the proof of space and a unique signature; its *foliage* holds the payload.
- Timelords gossip a **signage point**, a new proof-of-space challenge, every 9.375 seconds, 64 per 10-minute slot. A farmer whose plot wins is **infused** 28.125 to 37.5 seconds of VDF time later.
- Target block time is 18.75 seconds, 32 blocks per slot; about 36% are transaction blocks, roughly one every 51.2 seconds. Difficulty is recalibrated every 4,608 blocks, about a day.
- The VDF is repeated squaring in class groups of imaginary quadratic fields, sampled fresh from each challenge, so no trusted setup is needed ([appendix](https://docs.chia.net/green-paper-appendix)). Timelords get no reward. Only one honest timelord needs to be fastest.

The security condition weighs space against VDF speed:

$$
\text{space}_h \cdot \text{vdf}_h \;>\; 1.47 \cdot \text{space}_a \cdot \text{vdf}_a
$$

The 1.47 comes from a "double dipping" attack (reusing one challenge across several blocks), and can be pushed toward $1 + \varepsilon$ by letting more blocks share a challenge ([green paper](https://docs.chia.net/green-paper-introduction)).

*Worked example:* honest farmers hold 100 units of space and the fastest honest timelord runs at speed 1.0. An attacker with 50 units and a VDF 1.3 times faster scores $1.47 \times 50 \times 1.3 \approx 95.6 < 100$: safe. With a VDF 1.4 times faster, $1.47 \times 50 \times 1.4 \approx 102.9 > 100$: the attacker can outrun the chain. A faster VDF is worth as much as more disk, which is why VDF hardware speed matters to Chia's security.

### Chia Proof of Space 2, Fighting Compression

The v1 format was secure in the asymptotic sense, but GPUs made trade-offs profitable. Chia's own summary: some farmers gained "an unfair advantage" through time-space trade-offs, and the team feared a rental attack ([Chia, Feb 27, 2026](https://www.chia.net/blog/changes-coming-to-3-0/)). The draft spec gives the numbers ([CHIP-48, created May 19, 2025](https://github.com/Chia-Network/chips/blob/95b9c2a4098e3fb80eb7f08bff2218c5f73d6e92/CHIPs/chip-0048.md)):

- **Compression:** DrPlotter produced 22.1 GiB plots, about 22% of the 101.4 GiB original, by trading disk for ongoing GPU work and energy.
- **Rental:** the threat model assumes a discounted netspace of 10 EiB and an attacker with at least 5,000,000 H100-equivalent GPUs.

The new format, in the draft and FAQ:

| Property | v1 | Proof of Space 2 |
|---|---|---|
| Plot size | $k \ge 32$, 101.4 GiB | $k = 28$ only, about 1 GiB ([Chia](https://www.chia.net/blog/changes-coming-to-3-0/); the draft estimated 1.6 GiB) |
| Proof | 64 $x$-values | 32 $x$-values grouped into proof fragments, chained into a "quality chain" ([CHIP-48](https://github.com/Chia-Network/chips/blob/95b9c2a4098e3fb80eb7f08bff2218c5f73d6e92/CHIPs/chip-0048.md)) |
| Hardening knob | none | **Plot strength**: minimum 2, not raised before 2036; raises plotting cost and can expire weak plots ([FAQ](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-faq/)) |
| Compression | profitable with GPUs | "effectively eliminates economically viable plot compression" (FAQ) |

The FAQ's own estimates: an RTX 5090 plots a minimum-strength plot in about 2 seconds (40 TiB per day), while grinding it could mimic only about 5 to 6 TiB of space at roughly 60 W per TB ([FAQ](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-faq/)).

**Transition.** After activation, old plots keep full odds for one epoch of 4,608 blocks (about a day), then lose 1/256 of their win probability per epoch, reaching zero after 256 epochs, 1,179,648 blocks ([timeline](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-timeline/)). Every farmer must replot.

### Spacemesh, Space Plus Elapsed Time

Spacemesh's **Proof of Space-Time** sandwiches a proof of elapsed time between two proofs of space ([Spacemesh docs](https://docs.spacemesh.io/docs/learn/post)):

1. **Initialize.** Fill the allocation with labels: scrypt over the label index, the smesher's public key and other data, keeping the first 16 bytes of each output. Minimum allocation is 256 GiB (four 64 GiB space units, over 17 billion labels), taking about 48 hours to several days on a GPU.
2. **PoET.** A server runs sequential SHA-256 over a Merkle tree for two weeks minus a 12-hour gap, starting from the initial proof; its output is the next challenge.
3. **Prove.** Feed stored labels through AES with the PoET value as challenge; the target is 37 outputs below a threshold, with about 26 expected per nonce and 288 nonces tried in parallel. The verifier regenerates the claimed labels and checks.

The PoET plays the role of Chia's VDF: it proves time passed, so a smesher must have kept the space for the whole epoch, not just at the end.

### The Designs Side by Side

| | DFKP (theory) | Filecoin SDR | Chia v1 | Chia PoS2 | Spacemesh PoST |
|---|---|---|---|---|---|
| What fills disk | Graph labels | Labels used to encode client data | Nested inversion tables | Reworked tables, $k = 28$ | scrypt labels |
| Hardness source | Depth-robust graph | Stacked DRG plus expanders | $S^k T \in \Omega(N^k)$ | Same family, plot strength | Label cost plus nonce work |
| Unit | $N$ labels | 32 or 64 GiB sector | 101.4 GiB plot | about 1 GiB plot | 64 GiB space unit |
| Time source | none | Chain deadlines | Class-group VDF | Class-group VDF | Two-week PoET |
| Used for | Sybil resistance | Paid storage | Consensus | Consensus | Consensus |

## ***Where It Is Now***

---

*As of December 12, 2026: the theory is settled, Filecoin's sealing is the main proof of space holding real data, and Chia's replacement plot format is waiting on a fork date.*

- **Chia.** Chia announced on Feb 27, 2026 that 3.0 would bring Proof of Space 2 and remove plot compression, with activation proposed at block 9,562,000, about six months after 3.0's release ([Chia blog](https://www.chia.net/blog/changes-coming-to-3-0/)). On Oct 27, 2026, the docs replaced that height with "TBD", following CHIP-49 ([chia-docs PR 1160](https://github.com/Chia-Network/chia-docs/pull/1160)). The FAQ, updated Dec 2, 2026, still says the activation height "is still to be determined" ([FAQ](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-faq/)). In late October the releases page listed 2.7.5 (Oct 14) as latest, with no 3.0 release ([GitHub](https://github.com/Chia-Network/chia-blockchain/releases)); 2.7.4 added "V2 predictable plot filter primitives."
- **Filecoin.** Sealing still runs SDR, now also in non-interactive form (NI-PoRep since Aug 2024); details and the 2026 hot-storage tier are in [[Proofs of Storage and Retrievability#Where It Is Now|Proofs of Storage and Retrievability]].
- **Spacemesh.** The network launched on July 14, 2023 ([Brave New Coin](https://bravenewcoin.com/insights/the-peoples-coin-spacemesh-launches-following-five-years-of-research)). A former core engineer wrote in May 2025 that the operating company had just declared bankruptcy, that the chain continues while the community runs nodes, and blamed in part slow hash functions and PoST design flaws ([Rettig, May 18, 2025](https://rettig.substack.com/p/spacemesh-postmortem)). A relaunch plan introduced PoST v2 to discourage identity splitting ([Spacemesh](https://spacemesh.io/blog/notes-on-relaunch)). No source found shows the network's late-2026 state.
- **Research.** The 2025 no-go result ([Baig and Pietrzak](https://eprint.iacr.org/2025/942)) settles that a space-only longest chain needs an extra assumption, which justifies the VDF in Chia's design rather than just describing it. Work on explicit depth-robust graphs continues partly because randomized constructions let a dishonest designer hide a small depth-reducing set ([arXiv 2110.04190](https://arxiv.org/pdf/2110.04190)).

## ***Trade-offs & Open Problems***

---

*Proofs of space trade energy for disk but inherit three weak spots: asymptotic bounds that cheap compute can undercut, re-rollable space, and a need for a separate clock.*

| Choice | Buys | Costs |
|---|---|---|
| Graph labels (DFKP, SDR) | Provable bounds, tight with stacking | Slow initialization; proofs need Merkle openings of parents |
| Inversion tables (Chia) | Fast plotting, tiny proofs | Only weakly unique proofs; trade-offs are asymptotic, constants decide profitability |
| Useful data (SDR) | Disk isn't wasted | Hours of sealing per sector; reads need unsealing |
| Tighter $\varepsilon$ | Cheaters keep almost all space | More layers, more initialization time |
| VDF clock (Chia) | Defeats the space-only no-go result | Security depends on the fastest honest VDF hardware |
| PoET clock (Spacemesh) | Proves space held across an epoch | Long epochs, extra servers, more moving parts |

Open problems:

- **Constants, not asymptotics, decide attacks.** v1 Chia met its proof's bounds and still lost to GPU compression ([CHIP-48](https://github.com/Chia-Network/chips/blob/95b9c2a4098e3fb80eb7f08bff2218c5f73d6e92/CHIPs/chip-0048.md)). Plot strength is a knob to raise over time, which means the format's security is now a forecast about hardware prices.
- **Rental attacks.** A proof of space measures space *at challenge time*. Simulating space with rented compute is rare but possible, and the defense is purely economic.
- **Re-rolling and grinding.** Because space can be replotted, proofs-of-space chains need unique proofs, unpredictable challenges and, per Baig and Pietrzak, another primitive. Finality depth under changing participation is bounded only through that extra primitive.
- **Explicit graphs.** The best depth-robust graphs are random; explicit ones with linear parameters and low degree are still being found ([arXiv 2110.04190](https://arxiv.org/pdf/2110.04190)).
- **Space that holds something useful.** SDR shows a proof of space can encode real data, but at a heavy sealing cost; Fisch shows that redundancy proofs need either rational or timing assumptions ([[Proofs of Storage and Retrievability#Possession, Retrievability, Replication, Time|storage proofs note]]).

## ***Resources***

---

*Read DFKP for the definitions, Fisch for the tight stacked construction, Abusalah et al. for Chia's tables, then the Chia green paper for how space and time combine in a live chain.*

**Papers**

- [Proofs of Space](https://eprint.iacr.org/2013/796): Dziembowski, Faust, Kolmogorov, Pietrzak, CRYPTO 2015 ([conference PDF](https://www.iacr.org/archive/crypto2015/92160192/92160192.pdf)).
- [Proof of Space from Stacked Expanders](https://eprint.iacr.org/2016/333): Ren, Devadas, TCC 2016.
- [Tight Proofs of Space and Replication](https://eprint.iacr.org/2018/702/20180816:192219): Fisch, ePrint 2018/702, EUROCRYPT 2019.
- [Beyond Hellman's Time-Memory Trade-Offs with Applications to Proofs of Space](https://eprint.iacr.org/2017/893): Abusalah, Alwen, Cohen, Khilko, Pietrzak, Reyzin, ASIACRYPT 2017 ([abstract with formulas](https://research-explorer.ista.ac.at/record/559)).
- [Depth-Robust Graphs and Their Cumulative Memory Complexity](https://eprint.iacr.org/2016/875): Alwen, Blocki, Pietrzak, EUROCRYPT 2017.
- [Efficiently Computing Data-Independent Memory-Hard Functions](https://eprint.iacr.org/2016/115/20160308:192215): Alwen, Blocki, CRYPTO 2016.
- [On Explicit Constructions of Extremely Depth Robust Graphs](https://arxiv.org/pdf/2110.04190): Blocki, Cinkoske, Lee, Son (definitions and history of depth-robust graphs).
- [Verifiable Delay Functions](https://crypto.stanford.edu/~dabo/abstracts/VDF.html): Boneh, Bonneau, Bünz, Fisch, CRYPTO 2018.
- [On the (in)security of Proofs-of-Space based Longest-Chain Blockchains](https://eprint.iacr.org/2025/942): Baig, Pietrzak, 2025 ([arXiv](https://arxiv.org/abs/2505.14891)).

**Specs and docs**

- [Chia green paper](https://docs.chia.net/green-paper-introduction) and [appendix on PoSpace, VDFs and signatures](https://docs.chia.net/green-paper-appendix).
- [Chia Proof of Space v1](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-1.0/); [CHIP-48 New Proof of Space](https://github.com/Chia-Network/chips/blob/95b9c2a4098e3fb80eb7f08bff2218c5f73d6e92/CHIPs/chip-0048.md); [PoS2 timeline](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-timeline/) and [FAQ](https://docs.chia.net/chia-blockchain/consensus/proof-of-space-2.0/new-proof-faq/).
- [Filecoin spec: Stacked DRG](https://spec.filecoin.io/algorithms/sdr/).
- [Spacemesh PoST](https://docs.spacemesh.io/docs/learn/post).

**Status and analysis**

- [Changes Coming to 3.0](https://www.chia.net/blog/changes-coming-to-3-0/), Chia, Feb 27, 2026; [chia-docs PR 1160](https://github.com/Chia-Network/chia-docs/pull/1160), Oct 27, 2026.
- [Spacemesh postmortem](https://rettig.substack.com/p/spacemesh-postmortem), Lane Rettig, May 2025; [Spacemesh relaunch notes](https://spacemesh.io/blog/notes-on-relaunch).

## ***Related Notes***

---

*Proofs of space sit between the Sybil-resistance notes (what a vote costs), the storage-proof notes (proving bytes are held) and the timing notes (why a clock is still needed).*

- [[Proofs of Storage and Retrievability]]: proving *useful* data is held; Filecoin's PoRep and PoSt build on the stacked graphs here.
- [[Proof-of-Stake Consensus]]: the other non-energy Sybil defense, and the "nothing at stake" problem space shares.
- [[Byzantine Fault Tolerance]]: the threat model once membership is open.
- [[Failure Models]] and [[Time and Clocks]]: why a protocol needs a notion of elapsed time, which VDFs and PoET provide.
- [[Verifiable Delay Functions and Randomness Beacons]]: the clock half of proof of space and time; Pietrzak and Wesolowski proofs, RSA vs class groups, and VDF-free beacons.
- [[Erasure Code Commitments]] and [[Data Availability Sampling]]: the other half of blockchain storage, proving data was published rather than that disk was spent.
- [[Disk and File Encryption]]: Argon2, a memory-hard function built on the same pebbling ideas.
