---
aliases:
  - Post-Quantum Homomorphic Signatures
  - Lattice Homomorphic Signatures
  - Linearly Homomorphic Signatures from Lattices
  - Homomorphic MACs
  - Pollution Attacks
tags:
  - distributed-systems
  - frontier
  - cryptography
  - post-quantum
  - network-coding
  - data-availability
  - blockchain
status: complete
sources:
  - https://eprint.iacr.org/2010/453
  - https://www.iacr.org/archive/pkc2011/65710001/65710001.pdf
  - https://eprint.iacr.org/2014/897
  - https://arxiv.org/html/2412.01641
  - https://www.mdpi.com/1099-4300/28/6/706
  - https://eprint.iacr.org/2008/316
  - https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072
  - https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003
  - https://eprint.iacr.org/2024/1964.pdf
  - https://eprint.iacr.org/2024/257
  - https://eprint.iacr.org/2024/281
  - https://crypto.stanford.edu/~dabo/abstracts/hommac.html
  - https://www.cse.iitm.ac.in/~shwetaag/papers/hommac.pdf
  - https://nds2.ccs.neu.edu/papers/wisec2009.pdf
  - https://cseweb.ucsd.edu/~daniele/papers/SWIFFT.html
  - https://en.wikipedia.org/wiki/SWIFFT
  - https://eprint.iacr.org/2019/227
  - https://engineering.fb.com/2019/03/01/security/homomorphic-hashing/
  - https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Homomorphic Authentication Means|What Homomorphic Authentication Means]]
    - [[#Why Hashes Cannot Do It|Why Hashes Cannot Do It]]
    - [[#Lattices, SIS and the Shortness Rule|Lattices, SIS and the Shortness Rule]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Ajtai Commitments and Why Random Coefficients Break Them|Ajtai Commitments and Why Random Coefficients Break Them]]
    - [[#Boneh-Freeman Signatures Over the Binary Field|Boneh-Freeman Signatures Over the Binary Field]]
    - [[#Norm Growth Across Recoding Hops|Norm Growth Across Recoding Hops]]
    - [[#Homomorphic MACs|Homomorphic MACs]]
    - [[#Delayed Random Checksums|Delayed Random Checksums]]
    - [[#Proofs That Fold Along the Path|Proofs That Fold Along the Path]]
    - [[#The Options Side by Side|The Options Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Random linear network coding needs a way to check a share that a relay mixed together, against something the original publisher signed. Every efficient way to do that today (Pedersen, KZG, BFKW signatures) would fall to a quantum computer, and hashes cannot do it at all because they are not linear. Lattices are linear, but only for short vectors, and that one fact explains almost everything about where post-quantum homomorphic authentication stands.*

- **The job:** a relay receives coded shares $v_1, v_2, \dots$, sends out $y = \sum c_i v_i$, and the next node must confirm that $y$ really is a combination of the publisher's data, without the publisher's help (see [[Network Coding for Data Availability]]). That needs an authenticator $\tau$ with $\tau(\sum c_i v_i) = \sum c_i \tau(v_i)$.
- **Why hashes fail:** a hash scrambles its input on purpose, so the hash of a combination tells you nothing about the combination of the hashes. That is why the hash-based post-quantum code commitments (FRIDA, ZODA, Merkle cells) cannot verify a recoded share ([[Erasure Code Commitments]]).
- **Why lattices only half work:** the lattice commitment $\mathsf{Com}(x) = Ax \bmod q$ is perfectly linear, but it is binding only when $x$ is short. RLNC multiplies data by random field elements, which makes vectors long after one hop. So lattice linearly homomorphic signatures sign vectors over $\mathbb{F}_2$ (or small $\mathbb{F}_p$) and accept only a bounded number of combinations ([Boneh and Freeman, PKC 2011](https://eprint.iacr.org/2010/453)).
- **The other post-quantum routes:** homomorphic MACs (fast, small, but each verifier needs a secret key), delayed random checksums (keys revealed after the packets arrive, plus one ordinary signature), and proofs that fold along the path (lattice folding schemes, still far too slow per packet).
- **As of December 12, 2026:** no deployed system verifies recoded shares post-quantumly. The authors of the BFKW proposal for Ethereum RLNC call a post-quantum version an "open question" ([ethresear.ch, Feb 2026](https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072)), and Ethereum's post-quantum data availability draft sidesteps the problem with Merkle commitments and STARK proofs instead of linearity.

## ***The Problem***

---

*Network coding lets any relay create new coded pieces, which is its whole advantage. It also lets any relay create garbage that looks like a coded piece, and one bad piece mixed into others contaminates everything downstream. Stopping that "pollution" needs an authenticator that survives mixing.*

**Pollution.** In a fixed-code system a corrupted piece is caught by checking its proof against the commitment, and it hurts only itself. In RLNC a relay that accepts one bad share and mixes it into its outputs produces outputs that are all bad, and their receivers mix those again. Agrawal and Boneh put it as "a single malicious node can flood the network with bad packets" that stop receivers from decoding ([ACNS 2009](https://crypto.stanford.edu/~dabo/abstracts/hommac.html)). Checking only after decoding (at the "generation" level) is possible, but by then a node has spent bandwidth and time on a whole batch and cannot easily tell which peer was lying.

**What a per-packet check needs.** The publisher authenticates the original vectors $v_1, \dots, v_N$ once. A relay with no keys forms $y = \sum_i c_i v_i$. A receiver holding only public information must accept $y$ if and only if $y$ lies in the span of the $v_i$. Written as a property of the authenticator $\tau$:

$$\tau\Big(\sum_i c_i v_i\Big) = \sum_i c_i\, \tau(v_i), \qquad \text{and nobody can produce } \tau(y) \text{ for } y \notin \mathrm{span}(v_1,\dots,v_N).$$

*In plain English:* the tag of a mixture must be the same mixture of the tags, and it must be impossible to tag anything outside what the publisher released.

**Why "post-quantum" is the sticking point.** Every scheme that does this cheaply with public verification rests on discrete logarithms or pairings:

| Scheme | Assumption | Falls to Shor's algorithm |
|---|---|---|
| Krohn-Freedman-Mazières homomorphic hash | Discrete log | Yes ([IEEE S&P 2004](https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf)) |
| Per-vector Pedersen commitments | Discrete log | Yes |
| KZG cell proofs combined by linearity | Pairings | Yes |
| BFKW linearly homomorphic signatures | co-CDH in bilinear groups | Yes ([BWZ](https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072)) |

Blockchains that plan to live for decades are already moving to post-quantum signatures and commitments ([[Erasure Code Commitments]]), so any RLNC design that wants to be part of a protocol, not a sidecar, inherits this gap.

## ***Foundations***

---

*Three ideas carry the rest of the note: what it means for an authenticator to be homomorphic, why collision-resistant hashing rules it out, and why lattice problems allow linearity but only inside a "shortness" budget.*

### What Homomorphic Authentication Means

Three flavors appear in the literature, differing in who can verify:

| Flavor | Who can tag | Who can verify | Combining | Example |
|---|---|---|---|---|
| Linearly homomorphic signature | Publisher (secret key) | Anyone (public key) | Anyone, from signed inputs | BFKW, Boneh-Freeman lattice |
| Homomorphic commitment + one signature | Publisher | Anyone | Anyone: commitments combine like data | Pedersen, KZG, Ajtai |
| Homomorphic MAC | Holder of the key | Only key holders | Anyone, from tagged inputs | Agrawal-Boneh |

The signature flavor was formalized by Boneh, Freeman, Katz and Waters as "signing a linear subspace": the publisher signs basis vectors, and any vector in their span gets a valid signature derived without the secret key ([PKC 2009](https://eprint.iacr.org/2008/316)). Each signature is bound to an identifier (a file or slot id) so vectors from different files cannot be mixed. The general version, where any function (not just linear ones) can be evaluated on signed data, is a homomorphic signature for that function class; [Gorbunov, Vaikuntanathan and Wichs](https://eprint.iacr.org/2014/897) built "leveled fully homomorphic" ones from lattices, covering any circuit up to a depth fixed at setup.

### Why Hashes Cannot Do It

A collision-resistant hash is designed so that related inputs give unrelated outputs. If $H(x + y)$ could be computed from $H(x)$ and $H(y)$, an attacker would have a handle on the structure that the hash is supposed to hide. So:

- A Merkle root over fixed cells can authenticate exactly the cells it was built over and nothing else. A recoded cell is a new string, not a leaf.
- Hash-based polynomial commitments (FRI, FRIDA) commit to a specific codeword. A fresh combination computed by a relay is a different vector, and checking it means a new proximity proof that only someone with the whole data can produce.
- The "homomorphic hashes" in the literature that *are* linear are not ordinary hashes. Krohn et al.'s $h(b) = \prod_i g_i^{b_i} \bmod p$ is discrete-log based. SWIFFT and LtHash are lattice based, which is the subject of the next subsection.

This is the "central tension" named in [[Network Coding for Data Availability]]: the property that makes RLNC useful is linearity, and hashes destroy linearity by design.

### Lattices, SIS and the Shortness Rule

The **Short Integer Solution** problem (SIS): given a random matrix $A \in \mathbb{Z}_q^{n \times m}$ with $m > n$, find a nonzero integer vector $z$ with

$$A z \equiv 0 \pmod q \quad\text{and}\quad \|z\| \le \beta.$$

*In plain English:* find a small nonzero combination of $A$'s columns that adds up to zero modulo $q$. Without the size limit it is easy (Gaussian elimination gives $q^{m-n}$ solutions). With the limit, and $\beta$ well below $q$, it is believed hard even for quantum computers, and random instances are as hard as worst-case lattice problems (Ajtai, STOC 1996), the "worst-case security guarantees" Boneh and Freeman cite for their scheme ([eprint 2010/453](https://eprint.iacr.org/2010/453)).

Everything lattice-based in this note inherits SIS's two-sided nature. The map $x \mapsto Ax \bmod q$ is linear, which is exactly what homomorphic authentication wants. But its collision resistance only covers short inputs, because a collision $Ax = Ax'$ gives the SIS solution $z = x - x'$, and that is only hard to find when $z$ is short. SWIFFT makes the same trade explicitly: its inputs are binary, it is linear ($f(x) + f(y) = f(x + y)$ whenever $x + y$ is still a valid input), and for that reason it is "not pseudorandom" ([Wikipedia](https://en.wikipedia.org/wiki/SWIFFT); [FSE 2008](https://cseweb.ucsd.edu/~daniele/papers/SWIFFT.html)).

## ***How We Got Here***

---

*Network coding security started in the 2000s with discrete-log hashes and signatures, picked up lattice constructions around 2011 that never left small fields, and returned to the spotlight in 2025 to 2026 when Ethereum researchers looked at RLNC and asked for something post-quantum.*

```mermaid
timeline
    title Homomorphic authentication for coded data
    2004 : Krohn, Freedman, Mazieres homomorphic hashes (discrete log)
    2008 : SWIFFT, a linear lattice hash
    2009 : BFKW, signing a linear subspace (pairings)
         : Agrawal-Boneh homomorphic MACs
         : DART delayed random checksums for wireless network coding
    2011 : Boneh-Freeman lattice signatures over F2
    2015 : Gorbunov-Vaikuntanathan-Wichs leveled fully homomorphic signatures
    2019 : Facebook deploys LtHash for update propagation
    2024 : Lattice folding (LatticeFold, Lova); tight-security lattice LHS over F2
    2026 : BFKW proposed for Ethereum RLNC, post-quantum version open
         : Standard-model forward-secure lattice LHS
```

- **2004 to 2009, the classical toolbox.** Krohn, Freedman and Mazières verified rateless-code blocks with discrete-log homomorphic hashes ([IEEE S&P 2004](https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf)). Boneh, Freeman, Katz and Waters defined signatures on linear subspaces from pairings ([PKC 2009](https://eprint.iacr.org/2008/316)). Agrawal and Boneh proposed homomorphic MACs as a fast, symmetric alternative ([ACNS 2009](https://crypto.stanford.edu/~dabo/abstracts/hommac.html)). Dong, Curtmola and Nita-Rotaru's DART and EDART avoided per-packet cryptography altogether with time-delayed random checksums ([WiSec 2009](https://nds2.ccs.neu.edu/papers/wisec2009.pdf)).
- **2011, lattices arrive.** Boneh and Freeman gave the first linearly homomorphic signature over binary fields and the first based on lattice problems; earlier schemes needed large or growing coefficients and rested on discrete log or RSA ([eprint 2010/453](https://eprint.iacr.org/2010/453), PKC 2011). The same year they extended it to polynomial functions.
- **2015, full generality.** Gorbunov, Vaikuntanathan and Wichs evaluated arbitrary circuits on signed data under SIS, with signature size polynomial in the circuit depth and verification costing at least as much as running the circuit ([eprint 2014/897](https://eprint.iacr.org/2014/897), STOC 2015).
- **2019, lattice homomorphic hashing in production.** Facebook's LtHash, from Bellare and Micciancio's construction, gives a 2 KB hash in 16-bit lanes with $\mathrm{LtHash}(S) + \mathrm{LtHash}(T) = \mathrm{LtHash}(S \cup T)$ for disjoint sets, used in the update propagation step of its Location Aware Distribution configuration system ([Facebook Engineering](https://engineering.fb.com/2019/03/01/security/homomorphic-hashing/); [Lewi et al., eprint 2019/227](https://eprint.iacr.org/2019/227), parameters for "at least 200 bits of security").
- **2024 to 2026, refinement but not escape.** Guo, Liu, Tian and Zheng proved a lattice LHS tightly secure in the standard model, still over $\mathbb{F}_2$, and list larger fields as open ([arXiv 2412.01641](https://arxiv.org/html/2412.01641)). Wang and Chang published a standard-model forward-secure lattice LHS in June 2026, applied to smart-grid data collection rather than networking ([Entropy 28(6):706](https://www.mdpi.com/1099-4300/28/6/706)). Meanwhile lattice folding (LatticeFold, Lova) solved the same norm-growth problem for recursive proofs.

## ***How It Works***

---

*Each subsection is one way to authenticate mixed data without discrete logs or pairings. They differ in what they give up: lattice schemes give up the field size and the number of hops, MACs give up public verification, delayed checksums give up immediacy, and folded proofs give up speed.*

### Ajtai Commitments and Why Random Coefficients Break Them

The Ajtai commitment to a short vector $s$ is $t = As \bmod q$. It is "additively homomorphic" and compressing, and it is "binding only with respect to short message and randomness vectors", because two short openings of the same $t$ give a short SIS solution ([Lova, eprint 2024/1964](https://eprint.iacr.org/2024/1964.pdf)).

Now run RLNC on top of it. The publisher commits to each data vector $v_i$ (short, say bits or bytes). A relay sends $y = \sum_i c_i v_i$ with random coefficients $c_i \in \mathbb{Z}_q$, and the receiver checks $Ay \equiv \sum_i c_i t_i$. The check passes, but $y$ now has entries anywhere in $[0, q)$, so the verifier must accept long vectors, and for long vectors the commitment binds nothing.

*Worked toy example* (one row, numbers chosen to be checked by hand, far too small to be secure). Let $q = 17$ and $A = [3, 5, 7, 11]$.

1. Publisher's data, both short (entries 0 or 1): $x_1 = (1,0,1,0)$, $t_1 = 3 + 7 = 10$; $x_2 = (0,1,0,1)$, $t_2 = 5 + 11 = 16$.
2. Honest relay picks $c_1 = c_2 = 9$: $y = (9,9,9,9)$. Receiver checks $A y = 26 \cdot 9 = 234 \equiv 13$ and $9 t_1 + 9 t_2 = 234 \equiv 13$. Accept.
3. To accept $y$ at all, the receiver had to allow entries up to 9. Gaussian elimination gives the kernel vector $z = (1,0,0,9)$, since $3 + 99 = 102 = 6 \cdot 17$.
4. A polluter sends $y' = y - z = (8,9,9,0)$, which also has entries at most 9: $A y' = 24 + 45 + 63 = 132 \equiv 13$. Accept, and the receiver now holds a vector outside the span of $x_1, x_2$.

In real parameters the kernel vectors are not found by hand, but the principle is the same: once honest combinations are as long as the vectors an attacker can find with linear algebra, binding is gone. The two ways out are to keep coefficients small (binary or small fields) or to prove shortness separately at every step, which is what folding schemes do with "decompose-and-fold", ternary challenges and explicit norm proofs (same source).

### Boneh-Freeman Signatures Over the Binary Field

Boneh and Freeman take the first way out ([PKC 2011 paper](https://www.iacr.org/archive/pkc2011/65710001/65710001.pdf)):

- **Keys.** A matrix $A \in \mathbb{Z}_{2q}^{n \times m}$ with a short trapdoor basis (secret), and a random oracle $H$ mapping identifiers to matrices.
- **Sign** $v \in \mathbb{F}_2^n$ under identifier id: form $B = A \,\|\, H(\mathrm{id})$ and sample a short Gaussian vector $e$ with

$$B e \equiv q \cdot v \pmod{2q}.$$

*In plain English:* because $q$ is odd, this splits into two conditions, $Be \equiv v \pmod 2$ (the signature encodes the message) and $Be \equiv 0 \pmod q$ (the signature is a short vector in a hard lattice, which is what makes forging hard). The paper stresses the two halves cannot be attacked separately.

- **Combine** with $\alpha_i \in \mathbb{F}_2$: output the ordinary integer sum $e = \sum \alpha_i e_i$. It satisfies both congruences for $\sum \alpha_i v_i$ over $\mathbb{F}_2$.
- **Verify:** check the congruences and that $\|e\| \le L\sigma\sqrt{2m}$. The scheme is "$L$-limited": any combination of at most $L$ signatures verifies; beyond that the norm check may fail.
- **Security** rests on a new problem, $k$-SIS (find a short vector outside the span of $k$ given ones), in the random oracle model. Its reduction to plain SIS degrades exponentially in $k$, so $k$ must be a constant for the parameters to stay polynomial; a tighter reduction is listed as open.
- **Bigger fields.** For a small prime $p$ the scheme becomes $L/(p-1)$-limited, because coefficients up to $p - 1$ inflate norms; over $\mathbb{F}_{2^d}$ it supports $L/d$ combinations. Large prime fields, the ones Pedersen and BFKW use, are not claimed.

**How big?** The paper gives parameter formulas, not byte counts: $m = \lceil 6n \lg 2q \rceil$, $\sigma = 30\sqrt{n} \lg 2q \cdot \log n$, signature in $\mathbb{Z}^{2m}$. Plugging in $n = 512$ and $q \approx 2^{20}$ (this note's choice, not a recommendation from the paper) gives $m \approx 64{,}500$, a signature of about 129,000 integers of roughly 19 bits each, or around **300 KB**. A BFKW signature is one G2 element, 96 bytes compressed if the curve is BLS12-381 (this note's assumption; the proposal does not name a curve). Even allowing for later schemes with shorter signatures (Wang et al. use $\mathbb{Z}^n$ instead of $\mathbb{Z}^{2n}$, per the comparison in [arXiv 2412.01641](https://arxiv.org/html/2412.01641)), the generic lattice LHS family is several orders of magnitude larger per packet. For scale, the standardized lattice signature ML-DSA-44, which is not homomorphic, is 2,420 bytes ([Toolabi, ethresear.ch, Sep 2026](https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003)).

### Norm Growth Across Recoding Hops

The $L$ in "$L$-limited" counts integer weight, not field operations, and RLNC recodes recursively. A relay that combines shares which are already combinations adds their integer signature vectors. Over $\mathbb{F}_2$, $1 + 1 = 0$, but over the integers the signature vector for that combination carries weight 2 on the original. So weight compounds:

$$\text{weight after } d \text{ hops} \;\le\; k^{d}, \qquad k = \text{inputs combined per hop}.$$

*In plain English:* if every relay mixes up to $k$ shares, the worst-case integer weight on an original signature multiplies by $k$ at each hop, and the verifier's norm bound has to cover that.

*Worked example* (this note's arithmetic). Gossip with $k = 4$ inputs per recode and $d = 3$ hops gives weight up to $4^3 = 64$, so the publisher must set $L \ge 64$. Since the norm bound $L\sigma\sqrt{2m}$ grows linearly in $L$, and the modulus must stay well above the bound for SIS to remain hard, a larger $L$ forces a larger $q$ and therefore a longer signature. A network with $d = 6$ hops would need $L = 4{,}096$. Fixed-rate codes avoid this entirely because relays forward cells they did not compute.

```mermaid
flowchart LR
    P["Publisher: signs v1..vN (weight 1 each)"] --> R1["Hop 1: mixes 4 -> weight <= 4"]
    R1 --> R2["Hop 2: mixes 4 -> weight <= 16"]
    R2 --> R3["Hop 3: mixes 4 -> weight <= 64"]
    R3 --> V{"norm <= L sigma sqrt(2m)?"}
    V -->|"L >= 64"| OK["accept"]
    V -->|"L < 64"| NO["reject an honest share"]
```

A practical design could cap the hop count (recode only near the publisher and forward unchanged after that) or recode with sparse coefficient vectors, which also helps the coefficient overhead problem Herold studied ([[Network Coding for Data Availability]]). Neither has been analyzed for lattice signatures in the sources found for this note.

### Homomorphic MACs

Agrawal and Boneh's HomMac replaces the signature with a keyed tag ([paper](https://www.cse.iitm.ac.in/~shwetaag/papers/hommac.pdf)):

$$t = u \cdot v + b, \qquad u = G(k_1), \quad b = F(k_2, (\mathrm{id}, i)),$$

and combining is just $t = \sum \alpha_j t_j$.

*In plain English:* the tag is a secret random inner product with the data plus a secret per-vector offset. Linear combinations of tags are tags of linear combinations, and without the key a forger succeeds with probability about $1/q$.

- **Cost.** One field element per tag; with $q = 2^8$ that is one byte, and eight tags give $1/q^8$ security in eight bytes. It works over the small fields RLNC prefers, where signature schemes need $q \approx 2^{160}$ and 20 bytes per coefficient.
- **Assumptions.** A secure PRG and PRF, nothing algebraic, so it is plausibly post-quantum (the paper does not discuss quantum attacks).
- **The catch: keys.** Only key holders verify. For many verifiers the broadcast variant gives each verifier a subset of keys from a cover-free family, so that no coalition of up to $c$ verifiers can fool another; tag count grows quadratically in $c$. The paper measured 49 tags at $(1/2)^8$ security and 121 tags at $(1/2)^{40}$, with sign times of 430 and 1,329 µs and combine-and-verify of 89 and 162 µs on a 3 GHz Xeon.

For a permissionless network the collusion bound is the problem: anyone can join, so "no more than $c$ colluding verifiers" is not an assumption a public chain can make.

### Delayed Random Checksums

DART trades immediacy for keys that become public later ([WiSec 2009](https://nds2.ccs.neu.edu/papers/wisec2009.pdf)):

```mermaid
sequenceDiagram
    participant S as Source (trusted)
    participant R as Relay
    participant N as Next node
    S->>R: coded packets (c, e), time t0
    R->>R: buffer as unverified
    S->>R: signed checksum packet (seed, timestamp t1 > t0 + skew)
    R->>R: for packets received before t1 - skew: check H_seed(c) = R_seed(e)
    R->>N: forward only verified packets, recoded
```

- The checksum is a random linear map applied to the generation; a packet $(c, e)$ passes if the checksum applied to its coefficients matches the seed-derived matrix applied to its payload.
- Security comes from timing, "close in spirit with TESLA" (see [[Broadcast Authentication and Delayed Key Disclosure]]): a node checks only packets that arrived before the checksum's timestamp minus the clock skew bound, so an attacker who learns the checksum cannot go back and forge packets that already arrived.
- Costs in the paper: about 64 bytes per checksum, under 0.1% of data; about 18 kbps per forwarder; about 5 signatures per second at the source; median 9% throughput loss with no attacker. A polluted packet passes a first-hop neighbor with probability 1 in 65,536 and a second-hop neighbor 1 in over 4 billion. EDART forwards optimistically and only verifies near detected attackers, bounding pollution to $\delta + 1$ hops.

Nothing in DART is algebraic except linear algebra over the coding field; the one signature per checksum packet can be any signature, including a post-quantum one. *This note's observation:* that makes delayed checksums the only construction in this note that is post-quantum, publicly checkable (eventually), small per packet and fast today. The price is that every node holds packets for at least the clock skew plus checksum interval before forwarding, which assumes loose clock synchronization (see [[Clock Synchronization]] and [[Securing Time]]) and adds latency that block propagation measured in hundreds of milliseconds cannot easily absorb. DART's simulations used a skew bound of 100 ms.

### Proofs That Fold Along the Path

The most general route attaches a proof to each share saying "this is a valid combination of shares I verified", and lets each relay fold the incoming proofs into its outgoing one (proof-carrying data; see [[Recursive Proof Aggregation]]). Discrete-log folding schemes (Nova, HyperNova) are not post-quantum and need 256-bit fields. LatticeFold is "the first lattice-based folding protocol based on the Module SIS problem", works over a 64-bit field with Ajtai commitments, uses sumcheck to keep extracted witnesses low-norm however many rounds run, and reports performance about on par with HyperNova ([Boneh and Chen, eprint 2024/257](https://eprint.iacr.org/2024/257), revised December 2025). Lattice polynomial commitments have also become competitive: Cini, Malavolta, Nguyen and Wee report proofs about 2x smaller than FRI's at $2^{20}$ coefficients ([eprint 2024/281](https://eprint.iacr.org/2024/281)).

These are the right shape (the norm problem is handled once, inside the proof system) but the wrong speed for per-packet relaying: folding means running a prover at every hop for every share. *This note's assessment:* they fit a design where only a few aggregation points prove, not one where every gossip relay does. Gorbunov-Vaikuntanathan-Wichs fully homomorphic signatures sit in the same spot from the signature side: general, SIS-based, but with verification at least as costly as the computation itself.

### The Options Side by Side

| Approach | Post-quantum | Public verification | Field | Per-packet overhead | Multi-hop recoding | Maturity |
|---|---|---|---|---|---|---|
| Pedersen / KZG / BFKW | No | Yes | Large prime | 32 to 96 B tag + coefficients | Unlimited | ethresear.ch designs, 2025 to 2026 |
| Ajtai commitments, plain | Yes (SIS) | Yes | Short inputs only | $N$ commitments | Breaks after one random combination | Building block |
| Boneh-Freeman-style lattice LHS | Yes (k-SIS, SIS) | Yes | $\mathbb{F}_2$ or small $\mathbb{F}_p$ | Roughly hundreds of KB (this note's estimate) | Bounded by $L$, weight compounds per hop | Papers only |
| Homomorphic MAC (HomMac) | Plausibly (PRF/PRG) | Key holders only | Small, e.g. $\mathbb{F}_{2^8}$ | 1 B per tag, 49 to 121 tags broadcast | Unlimited | Paper, benchmarks |
| Delayed checksums (DART) | Yes, with a PQ signature on checksums | Yes, after a delay | Coding field | ~64 B per checksum, amortized | Unlimited | Wireless mesh simulations |
| Lattice folding / PCD | Plausibly (Module-SIS) | Yes | 64-bit | A folded proof per share | Unlimited, norm handled in-proof | Proof-system research |
| Generation-level hash check | Yes | Yes | Any | A Merkle root | Unlimited, but checks after decoding | Standard |

## ***Where It Is Now***

---

*As of December 12, 2026: there is no deployed post-quantum way to verify recoded shares, the Ethereum work that wants one has called it open, and Ethereum's post-quantum roadmap is choosing hashes over lattices for reasons that make the gap harder to close.*

- **Ethereum RLNC.** Boneh, Wagner and Zapico's February 2026 proposal uses BFKW, says it "relies on the hardness of the co-CDH problem in bilinear groups, which is susceptible to attacks by large-scale quantum computers", lists post-quantum LHS as future work, and replies to a question that a post-quantum version is an "open question" for them. In the same thread Moritz Grundei argues generation-level schemes built on hashes are easier to make post-quantum, which may shift the overhead trade-off toward them ([ethresear.ch](https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072)). Production RLNC (Optimum's mump2p, live since October 20, 2026) signs messages and handles pollution with a separate protocol rather than homomorphic tags ([[Network Coding for Data Availability]]).
- **Ethereum's post-quantum direction is hashes.** Pardis Toolabi's September 2026 survey sums up the split: the wider internet moves toward lattices (ML-DSA, FN-DSA), while Ethereum moves toward hash-based schemes because signatures are aggregated inside STARK proofs, where hashing is cheap and lattice arithmetic is costly to prove; Ethereum's consensus plan uses leanXMSS with proof-based aggregation (see [[Post-Quantum Signature Aggregation]]) ([ethresear.ch](https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003)). The post-quantum PeerDAS draft (EIP-8479, reported via a secondary source) replaces KZG with Merkle commitments and STARK proofs, which do not support recoding ([[Erasure Code Commitments]]).
- **Lattice LHS research continues, on small fields.** The 2024 tight-security scheme still signs over $\mathbb{F}_2$ and calls larger fields open ([arXiv 2412.01641](https://arxiv.org/html/2412.01641)). A June 2026 standard-model forward-secure scheme targets smart-grid data collection ([Entropy](https://www.mdpi.com/1099-4300/28/6/706)). None of the papers found for this note report a network-coding implementation with concrete packet sizes.
- **Lattice homomorphic hashing is deployed, for a different job.** LtHash has run in Facebook's configuration distribution since 2019. Its homomorphism is over adding and removing whole elements of a set, which suits update propagation and set digests (compare [[Set Reconciliation]]), not over scaling and mixing the contents of vectors, which RLNC needs.
- **Folding is moving fast.** LatticeFold (revised December 2025) and Lova show the norm problem can be managed inside proof systems, the most likely source of a future general answer.

## ***Trade-offs & Open Problems***

---

*Every post-quantum option gives up one of the four things BFKW provides at once: public verification, large-field coefficients, unlimited recoding, and tiny tags. Which one a protocol can afford to lose decides which option fits.*

- **Large-field lattice LHS.** No known lattice LHS supports random coefficients from a large prime field with unbounded combinations at practical size; Boneh-Freeman and its successors restrict to $\mathbb{F}_2$ or small $p$, and the 2024 work lists larger fields as open. Binary RLNC works but needs more received packets to reach full rank than large-field RLNC, so the coding efficiency that motivated RLNC partly leaks away.
- **Hop budgets.** Integer weight compounds per hop, so a lattice design has to fix the maximum hops and fan-in at signing time. Gossip topologies with variable path lengths fit badly.
- **Size.** Generic lattice LHS signatures land around hundreds of KB per packet under the paper's formulas (this note's estimate), against about 96 bytes for BFKW and 2.4 KB for a non-homomorphic ML-DSA signature. Structured (ring or module) lattice versions with concrete parameters for network coding were not found.
- **Public vs keyed verification.** Homomorphic MACs are tiny and fast but assume bounded collusion among verifiers, which a permissionless network cannot promise.
- **Latency vs immediacy.** Delayed checksums are cheap and post-quantum but make every relay hold packets until the next checksum, which works against the reason to use RLNC for block propagation.
- **Prover cost.** Folding handles norms cleanly but puts a prover on every relay; per-packet use needs orders of magnitude more speed.
- **Ecosystem mismatch.** Ethereum's choice to build post-quantum security around hashes and STARKs (for aggregation inside proofs) means a lattice LHS would be a second post-quantum assumption family in the protocol, a real cost in review and audit.
- **Security proofs.** The Boneh-Freeman reduction degrades exponentially in $k$ and is non-tight; the tight standard-model schemes are recent and less studied.

## ***Resources***

---

*The lattice signature papers first, then the non-signature alternatives, then the 2026 context.*

**Lattice homomorphic signatures**
- [Linearly Homomorphic Signatures over Binary Fields and New Tools for Lattice-Based Signatures](https://eprint.iacr.org/2010/453): Boneh, Freeman, PKC 2011 ([PKC version](https://www.iacr.org/archive/pkc2011/65710001/65710001.pdf)).
- [Leveled Fully Homomorphic Signatures from Standard Lattices](https://eprint.iacr.org/2014/897): Gorbunov, Vaikuntanathan, Wichs, STOC 2015.
- [Linearly Homomorphic Signature with Tight Security on Lattice](https://arxiv.org/html/2412.01641): Guo, Liu, Tian, Zheng, 2024 (comparison table of lattice LHS schemes).
- [Forward-Secure Linearly Homomorphic Signature Scheme in the Standard Model and Its Application](https://www.mdpi.com/1099-4300/28/6/706): Wang, Chang, Entropy 28(6):706, June 2026.

**Classical baselines**
- [Signing a Linear Subspace](https://eprint.iacr.org/2008/316): Boneh, Freeman, Katz, Waters, PKC 2009 (BFKW).
- [On-the-Fly Verification of Rateless Erasure Codes](https://www.cs.princeton.edu/~mfreed/docs/authcodes-sp04.pdf): Krohn, Freedman, Mazières, IEEE S&P 2004.
- [Linearly-homomorphic signatures for RLNC](https://ethresear.ch/t/linearly-homomorphic-signatures-for-rlnc/24072): Boneh, Wagner, Zapico, ethresear.ch, Feb 2026.

**Lattice building blocks**
- [SWIFFT: A Modest Proposal for FFT Hashing](https://cseweb.ucsd.edu/~daniele/papers/SWIFFT.html): Lyubashevsky, Micciancio, Peikert, Rosen, FSE 2008 ([summary](https://en.wikipedia.org/wiki/SWIFFT)).
- [Securing Update Propagation with Homomorphic Hashing](https://eprint.iacr.org/2019/227): Lewi, Kim, Maykov, Weis, 2019 ([Facebook Engineering post](https://engineering.fb.com/2019/03/01/security/homomorphic-hashing/)).
- [Lova: Lattice-Based Folding Scheme from Unstructured Lattices](https://eprint.iacr.org/2024/1964.pdf): Fenzi, Knabenhans, Nguyen, Pham (clear explanation of Ajtai binding and norm growth).
- [LatticeFold](https://eprint.iacr.org/2024/257): Boneh, Chen, 2024, revised Dec 2025.
- [Polynomial Commitments from Lattices](https://eprint.iacr.org/2024/281): Cini, Malavolta, Nguyen, Wee, 2024.

**Non-signature alternatives**
- [Homomorphic MACs: MAC-Based Integrity for Network Coding](https://www.cse.iitm.ac.in/~shwetaag/papers/hommac.pdf): Agrawal, Boneh, ACNS 2009 ([abstract](https://crypto.stanford.edu/~dabo/abstracts/hommac.html)).
- [Practical Defenses Against Pollution Attacks in Intra-Flow Network Coding for Wireless Mesh Networks](https://nds2.ccs.neu.edu/papers/wisec2009.pdf): Dong, Curtmola, Nita-Rotaru, WiSec 2009 (DART, EDART).

**2026 context**
- [Post-Quantum Lattice or Hash-Based: One Question, Two Right Answers](https://ethresear.ch/t/post-quantum-lattice-or-hash-based-one-question-two-right-answers/26003): Toolabi, ethresear.ch, Sep 2026.

## ***Related Notes***

---

*This note is the post-quantum branch of the RLNC and code-commitment notes; the time and gossip notes cover what delayed checksums would depend on.*

- [[Network Coding for Data Availability]]: why recoded shares need homomorphic authentication, and the classical schemes compared there.
- [[Erasure Code Commitments]]: the hash-based post-quantum commitments that cannot verify recoded shares, and repair without recoding.
- [[Data Availability Sampling]]: the fixed-code designs that avoid the problem by never recoding.
- [[Proofs of Storage and Retrievability]]: homomorphic tags pointed at one storage server, the same linearity used for audits.
- [[Set Reconciliation]]: set digests, where homomorphism over whole elements (as in LtHash) is the useful kind.
- [[Gossipsub and Its Successors]] and [[Gossip and Membership]]: the relay networks where pollution spreads.
- [[Clock Synchronization]] and [[Securing Time]]: the loose time bound delayed-checksum schemes need.
- [[Byzantine Fault Tolerance]] and [[Proof-of-Stake Consensus]]: the adversary model and the chains asking for this.
- [[Cryptography]]: general background in the networking area.
- [[Authenticated Data Structures]]: Merkle proofs and accumulators for single records, the hash-only, quantum-safe way to authenticate stored data.
- [[Post-Quantum Signature Aggregation]]: leanXMSS votes aggregated in leanVM, the consensus side of Ethereum's hash-based choice.
- [[Broadcast Authentication and Delayed Key Disclosure]] — TESLA and μTESLA, the delayed-key-disclosure family DART belongs to, and its use in Galileo OSNMA and aviation SBAS.
- [[Verifiable Delay Functions and Randomness Beacons]] — another place where every practical construction (repeated squaring, BLS beacons) is quantum-broken and the lattice replacements are slow.
