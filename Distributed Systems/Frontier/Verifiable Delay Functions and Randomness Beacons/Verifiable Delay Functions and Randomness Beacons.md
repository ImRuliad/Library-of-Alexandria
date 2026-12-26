---
aliases:
  - VDF
  - VDFs
  - Verifiable Delay Functions
  - Randomness Beacons
  - Proofs of Sequential Work
  - RANDAO
  - drand
tags:
  - distributed-systems
  - frontier
  - cryptography
  - randomness
  - blockchain
  - time
status: complete
sources:
  - https://eprint.iacr.org/2018/601
  - https://eprint.iacr.org/2018/627
  - https://eprint.iacr.org/2018/623
  - https://eprint.iacr.org/2018/712
  - https://cic.iacr.org/p/1/1/7
  - https://blog.trailofbits.com/2018/10/12/introduction-to-verifiable-delay-functions-vdfs/
  - https://dspace.mit.edu/handle/1721.1/149822
  - https://salil.seas.harvard.edu/publications/publicly-verifiable-proofs-sequential-work
  - https://research-explorer.ista.ac.at/record/302
  - https://eprint.iacr.org/2020/1310
  - https://medium.com/zengo/dogbyte-attack-playing-red-team-for-eth2-0-vdf-ea2b9b2152af
  - https://eprint.iacr.org/2024/873
  - https://ethresear.ch/t/statement-regarding-the-public-report-on-the-analysis-of-minroot/16670
  - https://eprint.iacr.org/2025/879
  - https://eprint.iacr.org/2026/2306
  - https://docs.chia.net/green-paper-appendix
  - https://docs.chia.net/timelord-architecture/
  - https://www.chia.net/2023/10/26/were-going-to-ludicrous-speed/
  - https://www.chia.net/2024/06/10/global-expansion-of-chia-network-security-with-successful-asic-timelord-rollout/
  - https://solana.com/news/proof-of-history--a-clock-for-blockchain
  - https://docs.drand.love/docs/cryptography/
  - https://docs.drand.love/blog/2023/10/16/quicknet-is-live
  - https://docs.drand.love/blog/2025/08/26/verifying-bls12-on-ethereum
  - https://eprint.iacr.org/2023/189
  - https://developers.cloudflare.com/randomness-beacon/about/future/
  - https://spec.filecoin.io/libraries/drand/
  - https://eprint.iacr.org/2024/198
  - https://eth2book.info/latest/part2/building_blocks/randomness
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.10
  - https://eprint.iacr.org/2025/037
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.23
  - https://ethresear.ch/t/unpredictable-randao/22666
  - https://eips.ethereum.org/EIPS/eip-7998
  - https://eips.ethereum.org/EIPS/eip-8321
  - https://ethresear.ch/t/randao-breaks-at-l-a-post-quantum-vrf-for-ethereum/24906
  - https://layerzero.network/blog/can-simplex-keep-a-secret
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Beacon Must Guarantee|What a Beacon Must Guarantee]]
    - [[#Commit-Reveal and the Last Revealer|Commit-Reveal and the Last Revealer]]
    - [[#Sequential Work, Delay and Uniqueness|Sequential Work, Delay and Uniqueness]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Repeated Squaring in a Group of Unknown Order|Repeated Squaring in a Group of Unknown Order]]
    - [[#Pietrzak's Halving Proof|Pietrzak's Halving Proof]]
    - [[#Wesolowski's One-Element Proof|Wesolowski's One-Element Proof]]
    - [[#RSA Groups vs Class Groups|RSA Groups vs Class Groups]]
    - [[#Proofs of Sequential Work and Hash Chains|Proofs of Sequential Work and Hash Chains]]
    - [[#Threshold Beacons: drand|Threshold Beacons: drand]]
    - [[#RANDAO and Its Bias|RANDAO and Its Bias]]
    - [[#The Beacon Designs Side by Side|The Beacon Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A distributed system that needs shared randomness (who leads next, which committee, which sector to challenge) has to stop any participant from choosing or peeking at the result. There are three families of answer: make the value cost real time to compute (a verifiable delay function), split the power to produce it across many parties (a threshold beacon), or mix everyone's contributions and accept some bias (RANDAO). Each family trades a different assumption, and in late 2026 the threshold beacons are the ones carrying production traffic.*

- **VDF:** a function that needs $T$ steps that must run one after another, gives one possible output per input, and can be checked in far fewer steps ([Boneh, Bonneau, Bünz, Fisch, CRYPTO 2018](https://eprint.iacr.org/2018/601)). The standard one is $y = x^{2^T}$ in a group whose order nobody knows, with a proof from [Pietrzak](https://eprint.iacr.org/2018/627) ($\log T$ group elements) or [Wesolowski](https://eprint.iacr.org/2018/623) (one element).
- **Why delay fixes bias:** if the final random value comes out of a VDF that takes longer than the window in which anyone can still change their input, nobody can try inputs and keep the one they like.
- **Threshold beacon:** $n$ servers hold shares of one BLS key; any $t$ of them produce the round's signature, and its hash is the random value. It is unbiasable and unpredictable as long as fewer than $t$ collude ([drand](https://docs.drand.love/docs/cryptography/)). drand's quicknet emits a value every 3 seconds with a 12-of-22 threshold at launch ([quicknet post](https://docs.drand.love/blog/2023/10/16/quicknet-is-live)).
- **RANDAO:** Ethereum XORs each proposer's reveal into a running mix. The last proposers of an epoch can withhold a block to choose between outcomes; with optimal play a 20% staker proposes 20.68% of blocks instead of 20% ([Alpturer and Weinberg, AFT 2024](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.10)).
- **As of December 12, 2026:** Chia runs class-group VDFs in production, with ASIC timelords since late 2023. Ethereum's cryptography team said in 2023 that it does "not recommend using VDFs within Ethereum" after its candidate MinRoot was shown to parallelize ([statement](https://ethresear.ch/t/statement-regarding-the-public-report-on-the-analysis-of-minroot/16670)). Ethereum's live drafts instead make RANDAO post-quantum ([EIP-8321](https://eips.ethereum.org/EIPS/eip-8321), July 2026). Every practical VDF falls to a quantum computer, and the first lattice VDF verifies a 6-minute computation in about 7 seconds ([Papercraft](https://eprint.iacr.org/2025/879)).

## ***The Problem***

---

*Shared randomness is only useful if no participant can bias it or learn it early. In a system where some participants are adversaries and messages are public, both are hard: whoever speaks last can see everyone else's input before choosing their own.*

Many distributed protocols need a coin that everyone agrees on and nobody controls:

| Use | What goes wrong if the coin is biased or known early | Vault note |
|---|---|---|
| Leader and committee selection in [[Proof-of-Stake Consensus]] | An attacker grinds the seed to get more slots or to land on a committee it can capture | [[Proof-of-Stake Consensus]] |
| Common coins in [[Asynchronous Consensus]] | FLP says deterministic agreement can stall forever; a coin the adversary can predict reopens the stall | [[Asynchronous Consensus]] |
| Storage challenges in [[Proofs of Storage and Retrievability]] | A provider who knows the next challenge keeps only the challenged data | [[Proofs of Storage and Retrievability]] |
| Proof-of-space chains | A farmer re-rolls plots against a known future challenge | [[Proofs of Space and Depth-Robust Graphs]] |
| Lotteries, auctions, games on-chain | A block producer drops the block whose randomness makes it lose | |
| Sealed bids and fair ordering | Encrypted bids open early, or the orderer reorders after seeing contents | [[Fair Ordering]] |

The naive fix is to have everyone contribute a random number and combine them. That fails because messages arrive in some order: the last contributor sees all the others and can pick its own input, or simply refuse to send it, to steer the result. Fixing this "last revealer" problem is the whole subject. The three families answer it with three different resources:

- **Time** (VDF): the output exists only after a delay longer than the window in which anyone can still act.
- **Honest majority of a fixed committee** (threshold beacon): no small coalition holds enough key shares to compute or block the output.
- **Accepted bias** (RANDAO): every contributor gets at most one bit of choice per slot it controls, and the protocol is designed so that bit is worth little.

## ***Foundations***

---

*Three ideas carry everything else: what properties a beacon must have, why commit-reveal schemes still leak one bit to the last party, and how "sequential work" differs from a VDF.*

### What a Beacon Must Guarantee

A randomness beacon publishes values $R_1, R_2, \dots$ on a schedule. The properties people ask for ([drand cryptography](https://docs.drand.love/docs/cryptography/); [BBBF 2018](https://eprint.iacr.org/2018/601)):

| Property | Meaning | Who breaks it |
|---|---|---|
| Unpredictable | Nobody learns $R_r$ before round $r$ | A party that can compute ahead |
| Unbiasable | Nobody can shift the distribution of $R_r$ | A party that can choose among outcomes |
| Publicly verifiable | Anyone can check $R_r$ was produced correctly | An operator who could otherwise lie |
| Live | A new value appears every round | A party that can withhold |

Unpredictable and unbiasable sound alike but differ. A beacon that leaks $R_r$ ten minutes early to one party is still unbiased, but that party can front-run every lottery. A beacon that is never early but lets the last party choose between two outcomes is predictable to no one in advance and still biased.

### Commit-Reveal and the Last Revealer

The classic protocol has each party $i$ publish $c_i = H(s_i)$, then reveal $s_i$, and output $R = s_1 \oplus s_2 \oplus \dots \oplus s_n$. Commitments stop a party from changing $s_i$ after seeing others. They don't stop a party from **not revealing**.

$$
R = \begin{cases} s_1 \oplus \dots \oplus s_{n-1} \oplus s_n & \text{if party } n \text{ reveals} \\ s_1 \oplus \dots \oplus s_{n-1} & \text{if it withholds (or a fallback)} \end{cases}
$$

*In plain English:* the last party sees both candidate outputs and picks one. That is one bit of influence. A party controlling the last $k$ reveals gets $2^k$ candidates.

*Worked example:* 3 validators, A, B and C, reveal in that order. A reveals $s_A$, B reveals $s_B$. C computes $s_A \oplus s_B \oplus s_C$ and $s_A \oplus s_B$, sees that the first makes C the next leader and the second doesn't, and reveals. If it were the other way round, C would withhold and accept whatever penalty withholding carries. Ethereum's RANDAO is exactly this structure, with a missed block as the "withhold" option ([eth2book](https://eth2book.info/latest/part2/building_blocks/randomness)).

### Sequential Work, Delay and Uniqueness

Two older ideas lead to the VDF.

- **Time-lock puzzles** ([Rivest, Shamir, Wagner, 1996](https://dspace.mit.edu/handle/1721.1/149822)): encrypt a message so that nobody, not even the sender, can open it before a set time. The construction is $T$ squarings modulo an RSA number $N$; the puzzle maker knows the factors and can create the puzzle quickly, while the solver must square $T$ times in a row.
- **Proofs of sequential work** ([Mahmoody, Moran, Vadhan, ITCS 2013](https://salil.seas.harvard.edu/publications/publicly-verifiable-proofs-sequential-work)): prove that $N$ sequential hash evaluations were done since a given input, checkable in $\text{poly}(n) \cdot \text{polylog}(N)$ time, built from depth-robust graphs (the same graphs behind [[Proofs of Space and Depth-Robust Graphs]]).

A **VDF** combines the two: like a proof of sequential work it is publicly checkable with no trapdoor, and like a time-lock puzzle it has a single correct output. Uniqueness is the property a beacon needs. Proofs of sequential work can have many valid proofs for one input; Cohen and Pietrzak's simpler 2018 construction still "does not provide a unique proof," which they note "would be useful for blockchains" ([Cohen and Pietrzak, Eurocrypt 2018](https://research-explorer.ista.ac.at/record/302)). If the output isn't unique, the prover can choose among outputs and the bias is back.

The formal VDF requirements ([BBBF 2018](https://eprint.iacr.org/2018/601)):

- **Sequentiality:** an adversary with polynomially many parallel processors can't compute the output in much less than $T$ sequential steps.
- **Uniqueness (soundness):** for each input there is one output that verifies.
- **Efficient verification:** checking takes time polylogarithmic in $T$ (exponentially faster than evaluating).

## ***How We Got Here***

---

*The pieces existed by 2013; what changed in 2018 was that blockchains made a public, uniquely-verifiable clock worth money, and three papers appeared within weeks of each other. The years since were spent building hardware, finding attacks and, for Ethereum, deciding against.*

```mermaid
timeline
    title From time-lock puzzles to production beacons
    1996 : Rivest, Shamir, Wagner time-lock puzzles
    2013 : Proofs of sequential work (Mahmoody, Moran, Vadhan)
    2018 : VDFs defined (BBBF, CRYPTO)
         : Pietrzak and Wesolowski repeated-squaring proofs
         : Solana proof of history
         : Cohen-Pietrzak simple PoSW
    2020 : DogByte breaks an RSA modulus ceremony
         : Low-order assumption broken for Mersenne-prime class groups
    2023 : drand quicknet (3 s, unchained) and tlock timelock encryption
         : MinRoot shown to parallelize; Ethereum steps back from VDFs
         : Chia ASIC timelords on mainnet
    2024 : Weighted-VUF randomness paper (Aptos)
         : Optimal RANDAO manipulation computed
    2025 : First implemented lattice VDF (Papercraft)
    2026 : Post-quantum RANDAO drafts (EIP-8321)
```

- **1996.** [Rivest, Shamir and Wagner](https://dspace.mit.edu/handle/1721.1/149822) introduce time-lock puzzles from repeated squaring.
- **2013.** [Mahmoody, Moran and Vadhan](https://salil.seas.harvard.edu/publications/publicly-verifiable-proofs-sequential-work) define publicly verifiable proofs of sequential work, aimed at timestamping.
- **2018.** [Boneh, Bonneau, Bünz and Fisch](https://eprint.iacr.org/2018/601) define VDFs and list beacons, leader election and proofs of replication as applications. Within weeks, [Pietrzak](https://eprint.iacr.org/2018/627) (motivated by Chia) and [Wesolowski](https://eprint.iacr.org/2018/623) make the RSW puzzle publicly verifiable. Solana announces [proof of history](https://solana.com/news/proof-of-history--a-clock-for-blockchain), a SHA-256 hash chain used as a clock.
- **2019 to 2020.** The Ethereum Foundation works on an RSA-based VDF for its beacon chain; RSA needs a modulus nobody can factor, so a multiparty ceremony was designed. ZenGo's red-team review found the **DogByte** attack, which let any passive observer of the published transcript recover the primes ([ZenGo, Aug 2020](https://medium.com/zengo/dogbyte-attack-playing-red-team-for-eth2-0-vdf-ea2b9b2152af)). Separately, the low-order assumption in class groups was shown broken for Mersenne-prime discriminants ([Belabas, Kleinjung, Sanso, Wesolowski](https://eprint.iacr.org/2020/1310)).
- **2023.** Ethereum's cryptography team publishes that MinRoot, its field-based VDF candidate, can be parallelized, and says it does "not recommend using VDFs within Ethereum" ([Sep 2023 statement](https://ethresear.ch/t/statement-regarding-the-public-report-on-the-analysis-of-minroot/16670)). The full analysis appears at CRYPTO 2024 ([Biryukov et al.](https://eprint.iacr.org/2024/873)). Chia activates ASIC timelords on mainnet ([timelord docs](https://docs.chia.net/timelord-architecture/)). drand launches quicknet and timelock encryption ([quicknet](https://docs.drand.love/blog/2023/10/16/quicknet-is-live); [tlock](https://eprint.iacr.org/2023/189)).
- **2024 to 2026.** Threshold randomness spreads to stake-weighted chains ([Aptos](https://eprint.iacr.org/2024/198)), RANDAO's bias gets exact numbers ([AFT 2024](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.10), [AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.23)), and the quantum threat pushes work on lattice VDFs and post-quantum RANDAO.

## ***How It Works***

---

*The core VDF is one line of math, $y = x^{2^T}$, and all the engineering is in the proof that $y$ is right and the group where nobody can take a shortcut. Beacons then use either that delay, a threshold signature, or neither.*

### Repeated Squaring in a Group of Unknown Order

Pick a finite group $G$ whose order (number of elements) is unknown. Hash the input to $x \in G$. The output is

$$
y = x^{2^T}
$$

computed as $T$ squarings: $x \to x^2 \to x^4 \to \dots$. Each squaring needs the previous one, so extra processors don't help; faster squaring circuits do ([Pietrzak](https://eprint.iacr.org/2018/627)).

**Why the order must be unknown.** If you know the order $|G|$, you can reduce the exponent first: $x^{2^T} = x^{(2^T \bmod |G|)}$, which takes about $\log |G|$ steps regardless of $T$.

*Worked example (the trapdoor):* let $N = 77 = 7 \times 11$, so the multiplicative group mod 77 has order $\varphi(77) = 60$. Take $x = 2$.

- Honest evaluator, $T = 4$: square 4 times: $2 \to 4 \to 16 \to 256 \bmod 77 = 25 \to 625 \bmod 77 = 9$. So $y = 9$.
- Honest evaluator, $T = 10$: 10 squarings, also giving $9$.
- Someone who knows $\varphi = 60$, $T = 10$: compute $2^{1024} \bmod 60 = 16$, then $2^{16} \bmod 77 = 9$. Same answer in a handful of steps, and the shortcut costs the same for $T = 10^{12}$.

So whoever made $N$ must not know its factors, or the group must come from somewhere with no factors to know.

The output also has to be **checked** without recomputing. Two proofs do this.

### Pietrzak's Halving Proof

Pietrzak's protocol halves the claim repeatedly ([ITCS 2019](https://eprint.iacr.org/2018/627)). To prove $y = x^{2^T}$:

1. Prover sends the midpoint $\mu = x^{2^{T/2}}$.
2. The claim $y = x^{2^T}$ is now two claims: $\mu = x^{2^{T/2}}$ and $y = \mu^{2^{T/2}}$.
3. Verifier sends a random $r$. Both sides fold the two claims into one: $x' = x^r \mu$, $y' = \mu^r y$, and the new claim is $y' = x'^{2^{T/2}}$.
4. Repeat until $T = 1$, then check directly. Fiat-Shamir replaces the verifier's $r$ with a hash.

```mermaid
sequenceDiagram
    participant P as Prover
    participant V as Verifier
    Note over P,V: Claim y = x^(2^T)
    P->>V: mu = x^(2^(T/2))
    V->>P: random r (or hash under Fiat-Shamir)
    Note over P,V: New claim y' = x'^(2^(T/2)) with x' = x^r·mu, y' = mu^r·y
    P->>V: next midpoint ...
    Note over P,V: After log T rounds, T = 1: verifier squares once and checks
```

*Why folding works:* if both halves are true, $x'^{2^{T/2}} = x^{r 2^{T/2}} \mu^{2^{T/2}} = \mu^r y = y'$. If one half is false, a random $r$ makes the folded claim false except with small probability, provided the group has no elements of small order the prover can hide errors in. That proviso is the **low-order assumption**.

*Worked example:* continue $N = 77$, $x = 2$, $T = 4$, $y = 9$. The prover sends $\mu = 2^{2^2} = 16$. With $r = 3$: $x' = 2^3 \cdot 16 = 128 \bmod 77 = 51$ and $y' = 16^3 \cdot 9 \bmod 77 = 58$. The new claim is $58 = 51^{2^2}$: $51^2 \bmod 77 = 60$, $60^2 \bmod 77 = 58$. It holds, with $T$ halved.

Costs: about $\log_2 T$ group elements in the proof and about three RSA-sized exponentiations to verify; for $T \le 2^{40}$ and a 2048-bit modulus the proof is about 10 KB, and producing it is about 8,000 times cheaper than the evaluation itself ([Pietrzak](https://eprint.iacr.org/2018/627)).

### Wesolowski's One-Element Proof

Wesolowski's proof is a single group element ([Eurocrypt 2019](https://eprint.iacr.org/2018/623)):

1. Verifier (or a hash of $x, y, T$) picks a random prime $\ell$.
2. Prover writes $2^T = q \ell + r$ with $0 \le r < \ell$ and sends $\pi = x^q$.
3. Verifier computes $r = 2^T \bmod \ell$ (cheap) and checks

$$
\pi^{\ell} \cdot x^{r} \overset{?}{=} y
$$

*In plain English:* $\pi^\ell x^r = x^{q\ell + r} = x^{2^T}$. A cheating prover would need to produce an $\ell$-th root of something without knowing the group order, for an $\ell$ it didn't choose. The formal assumption is called the adaptive root assumption, which Trail of Bits notes is "not well studied in the mathematical literature" ([Trail of Bits, 2018](https://blog.trailofbits.com/2018/10/12/introduction-to-verifiable-delay-functions-vdfs/); [Boneh, Bünz, Fisch survey](https://cic.iacr.org/p/1/1/7)).

*Worked example:* $N = 77$, $x = 2$, $T = 4$, $y = 9$, $\ell = 3$. Then $2^4 = 16 = 5 \cdot 3 + 1$, so $q = 5$, $r = 1$, $\pi = 2^5 = 32$. Check: $32^3 \cdot 2^1 \bmod 77 = 43 \cdot 2 \bmod 77 = 9$. It matches.

| | Pietrzak | Wesolowski |
|---|---|---|
| Proof size | $\approx \log_2 T$ elements (about 10 KB) | 1 element |
| Verifier work | about three full-size exponentiations' worth | two exponentiations, one by a small prime |
| Prover overhead | small (about 8,000 times cheaper than evaluating) | needs $x^{\lfloor 2^T/\ell \rfloor}$, an extra computation on top of evaluating |
| Assumption | low-order assumption (weaker) | adaptive root (stronger) |

Sources: the two papers above; the assumption row follows [Trail of Bits](https://blog.trailofbits.com/2018/10/12/introduction-to-verifiable-delay-functions-vdfs/) and [Boneh, Bünz, Fisch](https://cic.iacr.org/p/1/1/7), which compares the two. Chia's green paper describes both as its candidate constructions ([appendix](https://docs.chia.net/green-paper-appendix)).

### RSA Groups vs Class Groups

Two kinds of group are believed to have unknown order.

| | RSA group $\mathbb{Z}_N^*$ | Class group of an imaginary quadratic field |
|---|---|---|
| Where the order hides | Factors of $N$ | Class number of a large discriminant, believed hard to compute |
| Setup | Someone must make $N$ and forget its factors: a trusted dealer or a multiparty ceremony | None: a fresh group can be sampled from a public seed |
| Element size, speed | Smaller, faster, decades of study | Larger, slower, less studied |
| Known pitfalls | $-1$ has order 2, so schemes work in the quotient by $\{1,-1\}$ ([Trail of Bits](https://blog.trailofbits.com/2018/10/12/introduction-to-verifiable-delay-functions-vdfs/)); ceremony bugs like DogByte | Low-order assumption fails for some discriminants ([Mersenne primes](https://eprint.iacr.org/2020/1310)) |
| Quantum | Broken by Shor (factoring) | Broken (order-finding) |

Chia picked class groups because they "can be obliviously sampled," so no trusted setup is needed; it samples a fresh group from each challenge ([green paper appendix](https://docs.chia.net/green-paper-appendix)). Ethereum's 2019 to 2020 plan picked RSA and a ceremony, and DogByte showed how fragile that ceremony was: two efficiency optimizations combined to let a passive observer factor the modulus ([ZenGo](https://medium.com/zengo/dogbyte-attack-playing-red-team-for-eth2-0-vdf-ea2b9b2152af)). Ethereum then moved to MinRoot, a VDF built on exponentiation in a prime field, which needed no setup but turned out to parallelize (see [[#Where It Is Now|Where It Is Now]]).

### Proofs of Sequential Work and Hash Chains

A **hash chain** $h_{i+1} = H(h_i)$ is the simplest sequential computation. Solana's proof of history records checkpoints of a SHA-256 chain: generation runs on one core, but each recorded segment can be verified on a separate core, so a GPU with 4,000 cores can verify a second of sequence in about 0.25 ms ([Solana, 2018](https://solana.com/news/proof-of-history--a-clock-for-blockchain)). That is parallel verification, not succinct verification: total verification work is still equal to generation work. It works as a clock for one leader, not as a public VDF.

**Proofs of sequential work** make hash chains succinctly checkable by laying the hashes out on a graph and spot-checking random paths ([MMV 2013](https://salil.seas.harvard.edu/publications/publicly-verifiable-proofs-sequential-work); [Cohen and Pietrzak 2018](https://research-explorer.ista.ac.at/record/302)). They rest only on hash functions, which makes them plausibly post-quantum, but their proofs are not unique, so they are not VDFs. Spacemesh's proof of elapsed time is this kind of object, and it is covered in [[Proofs of Space and Depth-Robust Graphs]].

### Threshold Beacons: drand

drand replaces delay with a committee ([drand cryptography](https://docs.drand.love/docs/cryptography/)):

1. **Setup:** $n$ nodes run a distributed key generation (Pedersen's DKG, built from $n$ parallel Feldman verifiable secret sharings). Each node ends with a share of one private key; everyone learns the group public key; nobody learns the whole key. $t = f + 1$ shares are needed for any operation.
2. **Each round $r$:** every node signs a message with its share and broadcasts the partial signature. Anyone who collects $t$ valid partials combines them by Lagrange interpolation into the full BLS signature $\sigma_r$.
3. **Output:** $R_r = H(\sigma_r)$.

BLS signatures are deterministic, so $\sigma_r$ is the same whichever $t$ nodes contribute. That single fact gives unbiasability: there is nothing to choose. Fewer than $t$ colluders can neither predict nor bias the output; they can only stop it if $n - t + 1$ withhold.

$$
\text{safe and live} \iff \#\text{colluding} < t \;\text{ and }\; \#\text{online honest} \ge t
$$

*Worked example:* quicknet at launch had 22 nodes with threshold 12 ([quicknet](https://docs.drand.love/blog/2023/10/16/quicknet-is-live)). Eleven colluders can't produce or predict a round. Eleven nodes offline stop the beacon (only 11 left, below 12), but can't bias it. Filecoin, which takes its leader-election randomness from drand, writes this down: if the threshold is broken randomness halts, the adversary can't bias it, and miners can't produce blocks during the outage ([Filecoin spec](https://spec.filecoin.io/libraries/drand/)).

**Chained vs unchained.** In chained mode round $r$ signs $H(r \,\|\, \sigma_{r-1})$; in unchained mode it signs $H(r)$ alone. Unchained rounds are independent, which enables **timelock encryption**: encrypt to the identity "round $r$" with Boneh-Franklin identity-based encryption, and the round's signature, published later, is the decryption key ([tlock, Gailly, Melissaris, Romailler](https://eprint.iacr.org/2023/189)). The network doesn't need to know any of this happens.

| drand network | Period | Mode | Signature group |
|---|---|---|---|
| default (mainnet) | 30 s | chained | G2 (96 bytes) |
| quicknet (Aug 2023) | 3 s | unchained | G1 (48 bytes), `bls-unchained-g1-rfc9380` |

Source: [quicknet post](https://docs.drand.love/blog/2023/10/16/quicknet-is-live).

On-chain verification became practical after Ethereum's Pectra upgrade added BLS12-381 precompiles: a proof of concept verified a quicknet round on mainnet for about 140,000 gas with compressed points ([drand, Aug 2025](https://docs.drand.love/blog/2025/08/26/verifying-bls12-on-ethereum)).

**Inside a chain.** Proof-of-stake chains can run the same idea with their own validators, weighting by stake. Aptos uses a weighted verifiable unpredictable function and a publicly verifiable secret sharing DKG; with 112 validators and total weight up to 4,053 it adds 133 ms of latency over the same chain without randomness ([Das, Pinkas, Tomescu, Xiang](https://eprint.iacr.org/2024/198)). The timing of the reveal matters too: in [[Simplex Consensus]] as first published, a leader could hold back its block until the round's random value was out, because late votes were still allowed ([LayerZero and Commonware, Jan 2026](https://layerzero.network/blog/can-simplex-keep-a-secret)). The general toolkit (DKG, threshold signatures, common coins) is planned for [[Threshold Cryptography for Consensus]].

### RANDAO and Its Bias

Ethereum's beacon chain uses a commit-reveal scheme where the "commitment" is the proposer's key ([eth2book](https://eth2book.info/latest/part2/building_blocks/randomness)):

- Each block carries `randao_reveal`, the proposer's BLS signature over the epoch number. It is unique, so the proposer has one value to contribute or none.
- The chain updates `mix = mix XOR hash(randao_reveal)`.
- The mix at the end of epoch $N$ seeds proposer and committee duties for epoch $N+2$. The [[Proof-of-Stake Consensus]] note covers how those duties are used.

**The tail-slot attack.** A proposer that holds the last $k$ slots of an epoch can publish or withhold each block, giving $2^k$ candidate mixes, and picks the one that gives it the most future slots. For stake share $r$, a tail of exactly $k$ slots has probability $(1-r) r^k$ ([eth2book](https://eth2book.info/latest/part2/building_blocks/randomness)).

$$
f(\alpha) = \text{max fraction of slots a strategic } \alpha\text{-staker proposes}
$$

| Stake $\alpha$ | Honest share | Optimal manipulation $f(\alpha)$ |
|---|---|---|
| 5% | 5% | 5.048% |
| 10% | 10% | 10.19% |
| 20% | 20% | 20.68% |

Source: [Alpturer and Weinberg, AFT 2024](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.10).

*Worked example:* a 20% staker gets 0.68 extra percentage points of proposals, about a 3.4% raise on its own block rewards. Small, but free. Later work found it can be worse: an attacker can **fork out** an honest proposer's already-published block rather than only withhold its own ([Nagy et al., 2025](https://eprint.iacr.org/2025/037)), and once MEV that rolls over between blocks or grows with consecutive blocks is counted, manipulation incentives rise further ([Alpturer, Weinberg, Hope, AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.23)). Nagy et al. found "no statistically significant traces of these attacks" on mainnet so far.

**Where a VDF would go.** Run the final mix through a VDF whose delay exceeds the tail window; the last proposers must decide before they can know the result, which "eliminates any opportunistic biasing" ([eth2book](https://eth2book.info/latest/part2/building_blocks/randomness)). This was the original Ethereum plan.

### The Beacon Designs Side by Side

| | VDF beacon | Threshold beacon (drand, Aptos) | RANDAO | PoSW / hash chain |
|---|---|---|---|---|
| Resource assumed | Nobody evaluates much faster than the best honest hardware | Fewer than $t$ of $n$ collude | Bias costs more than it gains | Sequential hashing |
| Unbiasable | Yes, if delay > reveal window | Yes, below threshold | No (1 bit per tail slot) | Not unique, so no |
| Unpredictable | Until delay passes | Until $t$ partials exist | Until last reveal | n/a |
| Liveness depends on | One evaluator | $t$ online nodes | Any proposer | One prover |
| Setup | RSA ceremony or none (class groups) | DKG per committee change | None | None |
| Post-quantum | No (all practical ones) | No (BLS) | No (BLS reveal) | Yes (hashes) |
| Production example | Chia | drand, Filecoin, Aptos | Ethereum | Solana PoH (clock), Spacemesh PoET |

## ***Where It Is Now***

---

*As of December 12, 2026: VDFs have one major production home (Chia), threshold beacons carry most public randomness, Ethereum still runs RANDAO and is making it post-quantum rather than adding a VDF, and post-quantum VDFs are research prototypes.*

**Chia and VDF hardware.**
- Chia's timelords run repeated-squaring VDFs in class groups of unknown order. Only one honest timelord needs to be live; "bluebox" timelords on modest hardware later replace bulky fast proofs in history with compact ones ([timelord architecture](https://docs.chia.net/timelord-architecture/)).
- ASIC timelords were activated on mainnet in October 2023; a cluster of three reaches "upwards of one million" iterations per second, about four times the fastest non-ASIC timelords ([timelord docs](https://docs.chia.net/timelord-architecture/); [Chia, Oct 2023](https://www.chia.net/2023/10/26/were-going-to-ludicrous-speed/)). Units were sold to community members worldwide, at $1,000 each in the 2023 offer, and by June 2024 had spread to a dozen new countries ([Chia, Jun 2024](https://www.chia.net/2024/06/10/global-expansion-of-chia-network-security-with-successful-asic-timelord-rollout/)).
- The point of selling ASICs is the security inequality in [[Proofs of Space and Depth-Robust Graphs]]: an attacker's VDF speed multiplies its space, so the honest side wants the fastest silicon to be in many honest hands.

**Ethereum and VDFs.**
- In September 2023 the Ethereum Foundation's cryptography team reported that MinRoot, Sloth++ and VeeDo round functions can be parallelized: an index-calculus attack computes a root in a 256-bit field faster than one processor, using about $2^{25}$ processors and $2^{40}$ memory. MinRoot had been designed to allow at most a 2x speedup. The team concluded it does "not recommend using VDFs within Ethereum" ([statement](https://ethresear.ch/t/statement-regarding-the-public-report-on-the-analysis-of-minroot/16670); [Biryukov et al., CRYPTO 2024](https://eprint.iacr.org/2024/873)).
- The live 2025 to 2026 proposals change RANDAO instead:
  - [EIP-7998](https://eips.ethereum.org/EIPS/eip-7998) (Draft, Aug 2025): sign the previous epoch's mix and the slot, turning the reveal into a per-slot BLS VRF that can't be computed ahead, which would also enable [[Secret Leader Election|secret leader election]].
  - [Unpredictable RANDAO](https://ethresear.ch/t/unpredictable-randao/22666) (Jun 2025): have a committee produce the reveal as a threshold BLS signature so no proposer can precompute it; the claimed cut from $2^k$ to $k+1$ computable states is disputed in replies.
  - [EIP-8321 Hash-Chain RANDAO](https://eips.ethereum.org/EIPS/eip-8321) (Draft, Jul 2026): replace the BLS reveal with the next preimage of a validator's registered hash chain, checked with BLAKE3, because BLS uniqueness won't survive quantum computers. It is a 32-byte reveal and one hash.
  - A competing [hash-based VRF](https://ethresear.ch/t/randao-breaks-at-l-a-post-quantum-vrf-for-ethereum/24906) (May 2026) proves Poseidon outputs with a WHIR proof of about 116 KB, 81 ms to prove and 19 ms to verify on an Apple M2; its author concedes EIP-8321 is far cheaper.
- Neither post-quantum draft removes the last-revealer bias; they keep RANDAO's bias and remove its quantum weakness. The signature side of the same migration is in [[Post-Quantum Signature Aggregation]].

**Threshold beacons.**
- drand describes itself as "foundational Internet infrastructure," wants more operator partners, and lists post-quantum public randomness (isogeny or lattice) and standardizing the protocol as next steps ([Future of drand, Apr 2026](https://developers.cloudflare.com/randomness-beacon/about/future/)).
- Chains increasingly run their own weighted threshold beacon (Aptos, deployed in production per [Das et al.](https://eprint.iacr.org/2024/198)) rather than import an external one, trading an external trust assumption for the chain's own BFT assumption.

**Post-quantum delay.**
- Papercraft is the first lattice VDF implemented on today's hardware: it verifies a computation of almost 6 minutes in about 7 seconds, and its authors note "all known practical VDF constructions are broken by quantum algorithms" ([Osadnik et al., IEEE S&P 2025](https://eprint.iacr.org/2025/879)). A 7-second check is fine for a once-per-epoch beacon and far too slow for most other uses.
- Isogenies give a conjectured post-quantum time-lock puzzle (not a VDF): a one-hour puzzle takes 2.9 minutes to generate on an Apple M3 ([Agrawal, Basso, Patranabis, Oct 2026](https://eprint.iacr.org/2026/2306)).

## ***Trade-offs & Open Problems***

---

*Every beacon moves trust somewhere: into hardware speed, into a committee, or into economics. None of the practical options is post-quantum and unbiasable at the same time today.*

| Design choice | Gains | Costs |
|---|---|---|
| VDF delay | Unbiasable with any number of colluders; one honest evaluator suffices | Security depends on the gap between attacker and honest hardware; output arrives late; quantum-broken |
| Threshold BLS | Fast (3 s rounds), tiny, unbiasable | Committee assumption; halts if $n-t+1$ go offline; DKG on every membership change; quantum-broken |
| RANDAO | No extra assumption or setup | Measurable bias; worse with MEV and forking |
| Class groups vs RSA | No trusted setup | Slower, larger, younger assumptions |
| Hash-based PoSW | Plausibly post-quantum | Not unique, so not a VDF |

Open problems:

- **How much faster can an attacker go?** A VDF's security parameter is a hardware ratio, not a key length. The MinRoot result shows that assumptions about "sequential" algebra can be wrong by large factors ([Biryukov et al.](https://eprint.iacr.org/2024/873)); repeated squaring has held up longer, but the margin is an engineering bet that ASIC programs like Chia's try to close from the honest side.
- **A practical post-quantum VDF.** Lattice VDFs exist but verify in seconds ([Papercraft](https://eprint.iacr.org/2025/879)); hash-based sequential work isn't unique. No construction yet has the small proofs and millisecond checks of Wesolowski.
- **Post-quantum threshold beacons.** drand's own roadmap names it as research ([drand](https://developers.cloudflare.com/randomness-beacon/about/future/)); a unique, thresholdizable post-quantum signature is the missing piece, and early threshold primitives from isogenies are appearing in nearby areas.
- **Fixing RANDAO's bias without a VDF.** EIP-7998 and committee reveals make the reveal unpredictable to others but still let the last proposer withhold; whether that changes the attacker's real payoff under MEV is unquantified ([Unpredictable RANDAO discussion](https://ethresear.ch/t/unpredictable-randao/22666); [AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.23)).
- **Liveness vs bias.** A threshold beacon that halts stops every protocol that waits on it, as Filecoin's spec states for its own blocks ([Filecoin](https://spec.filecoin.io/libraries/drand/)). Fallbacks (revert to RANDAO, extend the round) reintroduce some bias. Designs that degrade smoothly are still being proposed.

## ***Resources***

---

*Read BBBF for the definition, Pietrzak and Wesolowski for the two proofs, the drand docs for a production threshold beacon, and the Ethereum statement plus AFT papers for why the largest chain lives with RANDAO.*

**Papers**
- [Verifiable Delay Functions](https://eprint.iacr.org/2018/601): Boneh, Bonneau, Bünz, Fisch, CRYPTO 2018.
- [Simple Verifiable Delay Functions](https://eprint.iacr.org/2018/627): Pietrzak, ITCS 2019.
- [Efficient Verifiable Delay Functions](https://eprint.iacr.org/2018/623): Wesolowski, Eurocrypt 2019.
- [A Survey of Two Verifiable Delay Functions Using Proof of Exponentiation](https://cic.iacr.org/p/1/1/7): Boneh, Bünz, Fisch, IACR Communications in Cryptology 2024 (first [ePrint 2018/712](https://eprint.iacr.org/2018/712)); includes an attack on an incorrect implementation of one scheme.
- [Introduction to Verifiable Delay Functions](https://blog.trailofbits.com/2018/10/12/introduction-to-verifiable-delay-functions-vdfs/): Trail of Bits, 2018; readable account of the low-order and adaptive root assumptions.
- [Time-lock Puzzles and Timed-release Crypto](https://dspace.mit.edu/handle/1721.1/149822): Rivest, Shamir, Wagner, MIT LCS TR-684, 1996.
- [Publicly Verifiable Proofs of Sequential Work](https://salil.seas.harvard.edu/publications/publicly-verifiable-proofs-sequential-work): Mahmoody, Moran, Vadhan, ITCS 2013.
- [Simple Proofs of Sequential Work](https://research-explorer.ista.ac.at/record/302): Cohen, Pietrzak, Eurocrypt 2018.
- [A note on the low order assumption in class groups](https://eprint.iacr.org/2020/1310): Belabas, Kleinjung, Sanso, Wesolowski.
- [Cryptanalysis of Algebraic Verifiable Delay Functions](https://eprint.iacr.org/2024/873): Biryukov et al., CRYPTO 2024.
- [Papercraft: Lattice-based Verifiable Delay Function Implemented](https://eprint.iacr.org/2025/879): Osadnik et al., IEEE S&P 2025.
- [Post-Quantum Time-Lock Puzzle from Isogenies](https://eprint.iacr.org/2026/2306): Agrawal, Basso, Patranabis, 2026.
- [tlock: Practical Timelock Encryption from Threshold BLS](https://eprint.iacr.org/2023/189): Gailly, Melissaris, Romailler.
- [Distributed Randomness using Weighted VUFs](https://eprint.iacr.org/2024/198): Das, Pinkas, Tomescu, Xiang (Aptos).
- [Optimal RANDAO Manipulation in Ethereum](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2024.10): Alpturer, Weinberg, AFT 2024.
- [RANDAO Manipulation in the Presence of MEV](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.23): Alpturer, Weinberg, Hope, AFT 2026.
- [Forking the RANDAO](https://eprint.iacr.org/2025/037): Nagy, Tapolcai, Seres, Ladóczki, 2025.

**Systems and specs**
- [drand cryptography](https://docs.drand.love/docs/cryptography/), [quicknet launch](https://docs.drand.love/blog/2023/10/16/quicknet-is-live), [verifying quicknet on Ethereum](https://docs.drand.love/blog/2025/08/26/verifying-bls12-on-ethereum), [Future of drand](https://developers.cloudflare.com/randomness-beacon/about/future/).
- [Filecoin spec: drand](https://spec.filecoin.io/libraries/drand/).
- [Chia green paper appendix](https://docs.chia.net/green-paper-appendix), [timelord architecture](https://docs.chia.net/timelord-architecture/), [ASIC timelords](https://www.chia.net/2023/10/26/were-going-to-ludicrous-speed/).
- [Solana: Proof of History](https://solana.com/news/proof-of-history--a-clock-for-blockchain).
- [Eth2 Book: randomness](https://eth2book.info/latest/part2/building_blocks/randomness) (Ben Edgington's annotated beacon chain).
- [EIP-7998](https://eips.ethereum.org/EIPS/eip-7998), [EIP-8321](https://eips.ethereum.org/EIPS/eip-8321).

**Analysis**
- [Ethereum Foundation statement on MinRoot](https://ethresear.ch/t/statement-regarding-the-public-report-on-the-analysis-of-minroot/16670), Sep 2023.
- [DogByte attack on the Eth2 VDF ceremony](https://medium.com/zengo/dogbyte-attack-playing-red-team-for-eth2-0-vdf-ea2b9b2152af), ZenGo, Aug 2020.
- [Unpredictable RANDAO](https://ethresear.ch/t/unpredictable-randao/22666) and [RANDAO Breaks at L*](https://ethresear.ch/t/randao-breaks-at-l-a-post-quantum-vrf-for-ethereum/24906), ethresear.ch.

## ***Related Notes***

---

*Where randomness and delay are consumed, and the neighbouring cryptography.*

- [[Proofs of Space and Depth-Robust Graphs]] — Chia's VDF clock, the space-times-speed security condition, depth-robust graphs, Spacemesh's PoET.
- [[Proof-of-Stake Consensus]] — how RANDAO-seeded duties pick proposers and committees.
- [[Proofs of Storage and Retrievability]] — challenge randomness for storage proofs (Filecoin draws from drand).
- [[Asynchronous Consensus]] — common coins, the other big consumer of unbiasable randomness.
- [[Simplex Consensus]] — a consensus protocol with a threshold beacon inside its votes, and the late-vote leak that exposed it.
- [[Byzantine Fault Tolerance]] and [[Reliable Broadcast]] — the committee assumptions under threshold beacons and DKG.
- [[Fair Ordering]] — ordering fairness, where randomness and timelock encryption appear.
- [[Time and Clocks]], [[Clock Synchronization]] and [[Securing Time]] — wall-clock time; VDFs measure elapsed computation instead.
- [[Post-Quantum Homomorphic Authentication]] — the same "everything efficient is quantum-broken" pattern for network coding.
- [[Random Number Generation on GPUs]] — local pseudorandom generators, a different problem (no adversary picks the seed).
- [[Post-Quantum Signature Aggregation]]: replacing BLS votes with leanXMSS and proof-based aggregation, the same quantum migration on the signature side.
- [[Secret Leader Election]]: hiding who leads next; Whisk's two RANDAO-seeded selection points are where its bias bites.
- [[Based Preconfirmations and Proposer Lookahead]]: the RANDAO-seeded proposer schedule, fixed two epochs ahead since EIP-7917.
- [[Execution Tickets and Attester-Proposer Separation]]: drawing the next block producer at the last moment would need randomness RANDAO can't give safely.
- [[Hardware-Enabled Compute Governance]]: VDF-style sequential challenges used to tell whether a GPU is already busy.
- Planned: [[Threshold Cryptography for Consensus]], [[Encrypted Mempools and Threshold Decryption]].
- [[Incentive Attacks on Ethereum Consensus]]: a 2025 proposal that uses RANDAO choice plus a staircase-style release as a liveness attack.
- [[Address Poisoning and Lookalike Addresses]]: slow, VDF-style address derivation is one proposed way to make lookalike-address grinding expensive.
- [[Bribery and Commitment Attacks on Consensus]] — PayToBias, a contract that auctions the last proposers' choice to reveal or withhold.
