---
aliases:
  - Light Clients
  - ZK Light Clients
  - Succinct Light Client
  - Sync Committee
  - Simplified Payment Verification
  - SPV
  - Header-Chain Proofs
  - ZK Bridges
  - Ultralight Clients
  - Super-Light Clients
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - cryptography
  - zero-knowledge
  - post-quantum
status: complete
sources:
  - https://bitcoin.org/bitcoin.pdf
  - https://eprint.iacr.org/2017/963
  - https://eprint.iacr.org/2019/226
  - https://arxiv.org/abs/2604.26736
  - https://eprint.iacr.org/2020/352.pdf
  - https://minaprotocol.com/blog/22kb-sized-blockchain-a-technical-reference
  - https://docs.minaprotocol.com/network-upgrades
  - https://docs.minaprotocol.com/network-upgrades/mesa
  - https://eprint.iacr.org/2021/1361
  - https://arxiv.org/abs/2210.00264
  - https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol
  - https://docs.cosmos.network/cometbft/next/spec/light-client/verification
  - https://a16zfrontier.com/posts/article/building-helios-ethereum-light-client/
  - https://succinctlabs.github.io/sp1-helios/components.html
  - https://blog.succinct.xyz/ibc/
  - https://docs.cosmos.network/skip-go/eureka/eureka-tech-overview
  - https://eips.ethereum.org/EIPS/eip-7657
  - https://eips.ethereum.org/EIPS/eip-8390
  - https://ethereum-magicians.org/t/eip-8390-remove-the-sync-committee/29486
  - https://cryptoslate.com/ethereum-proposal-would-cut-33800-eth-issuance-and-break-every-deployed-altair-light-client/
  - https://ethresear.ch/t/zkcasper-a-snark-based-protocol-for-verifying-casper-ffg-consensus/15559
  - https://zkasper.com/
  - https://crosschain.boundless.network/
  - https://github.com/decentrio/icm-services/issues/2
  - https://www.theblock.co/news/ecosystems/2026-04-20-layerzero-kelp-dao-lazarus-398028
  - https://www.theblock.co/post/253876/zerosync-implements-first-stark-based-zk-client-for-bitcoin
  - https://hackmd.io/@goatresearch/H1G2tOCwGx
  - https://ethlabs.org/writings/pq-orbit.html
  - https://theblock.co/news/ecosystems/2026-12-10-ethereum-shelves-non-critical-upgrades-race-quantum-safe-consensus-buterin-says-454252
created: 2026-12-18
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Questions: Which Header, and What It Says|Two Questions: Which Header, and What It Says]]
    - [[#Proof-of-Work Headers: SPV, NIPoPoW and FlyClient|Proof-of-Work Headers: SPV, NIPoPoW and FlyClient]]
    - [[#Proof-of-Stake Headers: Following the Signers|Proof-of-Stake Headers: Following the Signers]]
    - [[#Sampling the Signers: Ethereum's Sync Committee|Sampling the Signers: Ethereum's Sync Committee]]
    - [[#Replacing the Checks With One Proof|Replacing the Checks With One Proof]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Ethereum's Altair Light Client Protocol|Ethereum's Altair Light Client Protocol]]
    - [[#Reading State Through the Verified Root: Helios|Reading State Through the Verified Root: Helios]]
    - [[#Proving the Light Client: ZK Bridges|Proving the Light Client: ZK Bridges]]
    - [[#Proving Finality Over the Whole Validator Set|Proving Finality Over the Whole Validator Set]]
    - [[#A Chain That Is Its Own Proof: Mina|A Chain That Is Its Own Proof: Mina]]
    - [[#Epoch Proofs: Plumo|Epoch Proofs: Plumo]]
    - [[#Header-Chain Proofs for Proof of Work|Header-Chain Proofs for Proof of Work]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A light client is a reader that wants the answers a full node has (which block is final, what an account holds) without replaying the chain. Succinct light clients replace "download every header and check every signature" with one short proof that a full check would have passed. The cryptography is mostly solved; the open questions are what the proof attests to (a sample of signers or all of them), who keeps producing it, and what survives the move to post-quantum signatures.*

- **Two questions.** A light client must learn *which header is canonical* and then *what the state under that header says*. The second half is a Merkle proof against the header's state root (see [[Authenticated Data Structures]]); the first half is the hard, consensus-specific part, and it is what this note is about.
- **The classic answers** are to keep every header and check proof of work (Bitcoin's SPV, about 80 bytes per header, "4.2MB per year" by the whitepaper's own count), to sample headers (NIPoPoW, FlyClient, under 500 KB for Ethereum's proof-of-work chain), or to follow validator-set hand-offs signature by signature (Tendermint and CometBFT skipping verification).
- **Ethereum's answer since 2021** is the *sync committee*: 512 validators, replaced about every 27 hours, whose two-thirds BLS signature a light client accepts with one pairing check. It is cheap, but it trusts a 0.06% sample of validators who face no slashing for lying.
- **Succinct light clients** prove the whole check. Mina makes the chain itself one recursive proof (7,063 bytes for the proof in Mina's own measurement). ZK bridges (zkBridge, SP1 Helios, IBC Eureka's Tendermint client) prove "a light client would accept this header" and verify that proof in a smart contract for a few hundred thousand gas.
- **As of December 18, 2026:** a draft EIP (EIP-8390, August 2026) would delete the sync committee and the Altair light client protocol in favour of off-chain proofs of full-set Casper FFG finality, saving about 33,800 ETH of issuance a year but breaking every deployed Altair light client. Full-set finality provers exist in beta (Boundless Signal, zkasper). Ethereum's post-quantum work, accelerated on December 10, has no written light-client design yet, and the sync committee's BLS signatures are not post-quantum.

## ***The Problem***

---

*Most readers of a chain are not full nodes: phones, browsers, and above all smart contracts on other chains. Each one must decide what is true without the bandwidth, storage or gas to check everything, and the usual shortcut, trusting a few signers, is where bridges have lost the most money.*

**Who needs a light client.**

| Reader | What it can afford | What it needs to know |
|---|---|---|
| Phone or browser wallet | Seconds of sync, little storage | My balance and whether my payment landed |
| Contract on another chain (a bridge) | A few hundred thousand gas per update | That a deposit on the source chain is final |
| Rollup or app-chain | One proof per batch | The parent chain's latest finalized root |
| Constrained or metered VM | Milliseconds of verification | One fact under a trusted root |

The Altair specification names the target directly: "resource-constrained devices" and "metered VMs" ([Altair sync protocol](https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol)).

**Why naive verification fails.** Replaying a chain means downloading every block and re-executing every transaction. Even checking only consensus is heavy: in proof of stake, finality rests on signatures from hundreds of thousands of validators (EIP-8390 counts 901,505 active validators holding 42,328,615 ETH ([EIP-8390](https://eips.ethereum.org/EIPS/eip-8390))). A contract cannot afford to check those signatures, and a phone should not have to.

**What goes wrong when you shortcut.** Most cross-chain systems replace the light client with a set of attesters: a multisig, a committee, or a "decentralized verifier network". On April 18, 2026, attackers took 116,500 rsETH (about $292 million) from Kelp DAO's LayerZero bridge. By LayerZero's account they poisoned two of the RPC nodes its verifier read from and flooded the clean ones, and because Kelp used a single verifier, "there was no independent verifier to catch and reject a forged message" ([The Block](https://www.theblock.co/news/ecosystems/2026-04-20-layerzero-kelp-dao-lazarus-398028)). What the forged tokens then did to lenders is in [[Liquid Staking and Stake Concentration#Two Oracles, Two Ways to Fail|Liquid Staking and Stake Concentration]]. A real light client checks consensus signatures, not an RPC's word, so a poisoned RPC can stall it but cannot make it accept a forged block. That gap between "someone said so" and "consensus said so" is the whole point of light clients.

**The distributed-systems shape.** A light client is a reader of a replicated state machine that cannot be a replica. It is the same question as a client of [[Byzantine Fault Tolerance|BFT]] replication asking "how many matching replies make this answer safe?", except that the replicas are a changing, permissionless set, the client may be offline for weeks, and it may be running inside another chain's gas budget.

## ***Foundations***

---

*Every light client design answers "which header is canonical?" with some mix of three tools: check the work, follow the signers, or check a proof that someone else did one of those. The answers differ in what they trust, how much data they move, and how they behave after a long time offline.*

### Two Questions: Which Header, and What It Says

Every block header commits to a state root (or a transactions root). Once a client trusts a header, it can verify any single fact under it with a Merkle branch, and an untrusted server can at worst withhold the branch, not fake it ([[Authenticated Data Structures]] covers those proofs, and why Bitcoin's tree has a forgery bug for SPV clients). So the whole difficulty is the header. The rest of this note is about trusting headers.

| Question | Tool | Cost to the client |
|---|---|---|
| Is this header on the canonical, final chain? | Consensus check (work, signatures, or a proof of either) | The hard part; depends on the chain |
| Is this account, receipt or transaction under that header? | Merkle (or other ADS) proof against the header's root | Logarithmic in state size |
| Is the data behind the header even published? | [[Data Availability Sampling]] | Some random samples |

The third row matters because a light client that relies on fraud proofs from full nodes is only safe if full nodes can see the data to find the fraud ([Al-Bassam et al.](https://arxiv.org/abs/1809.09044v5), discussed in [[Data Availability Sampling]]).

### Proof-of-Work Headers: SPV, NIPoPoW and FlyClient

**SPV.** Section 8 of the Bitcoin paper describes *simplified payment verification*: keep only the headers of the longest proof-of-work chain and get the Merkle branch for your transaction. It works while honest nodes control the network, but "the simplified method can be fooled by an attacker's fabricated transactions" if they do not. Headers are "about 80 bytes", so "80 bytes * 6 * 24 * 365 = 4.2MB per year" ([Nakamoto](https://bitcoin.org/bitcoin.pdf)). Linear growth was fine for Bitcoin, but FlyClient's authors counted more than 3.6 GB for an Ethereum SPV client ([FlyClient](https://eprint.iacr.org/2019/226)).

**NIPoPoW** (Kiayias, Miller and Zindros) gives a *non-interactive proof of proof-of-work* whose size grows only logarithmically with the chain, in one message from prover to verifier, aimed at cross-chain transfers and light clients ([ePrint 2017/963](https://eprint.iacr.org/2017/963)). Its limits, as FlyClient's authors put it: the proofs stay compact only when no adversary influences the honest chain, and they only work for fixed difficulty, which neither Bitcoin nor Ethereum has ([FlyClient](https://eprint.iacr.org/2019/226)).

**FlyClient** (Bünz, Kiayias, Leonardos, Zindros, IEEE S&P 2020) commits all earlier headers into a *Merkle Mountain Range* inside each header, then has the client check a logarithmic number of randomly sampled headers against it. It handles variable difficulty, keeps one header between runs, and for Ethereum's proof-of-work chain the proof was "less than 500 KB" ([FlyClient](https://eprint.iacr.org/2019/226)).

*Why sampling works, in plain words:* a fake chain that branches off and claims as much work as the real one must contain mostly fake headers, each of which needed real work. Because every header commits to all the headers before it, the attacker cannot swap headers in after seeing which ones the client samples, so a few random samples land on a header the attacker could not afford to mine with overwhelming probability.

### Proof-of-Stake Headers: Following the Signers

In proof of stake a header is valid if enough stake signed it, so a light client must know *who* the validators are at each height. The chain announces the next validator set ahead of time (see the delayed-validator-set example in [[Proof-of-Stake Consensus]]), and the client follows the hand-offs. This is [[Reconfiguration]] seen from outside.

**CometBFT (Tendermint) skipping verification.** Starting from a trusted header, the client accepts a later header when two checks pass ([CometBFT spec](https://docs.cosmos.network/cometbft/next/spec/light-client/verification)):

$$
\underbrace{\text{power}(\text{signers} \cap V_{\text{new}}) > \tfrac{2}{3}\,\text{power}(V_{\text{new}})}_{\text{the new set committed it}}
\quad\text{and}\quad
\underbrace{\text{power}(\text{signers} \cap V_{\text{trusted}}) > \max\!\left(\tfrac{1}{3}, \text{trustLevel}\right)\text{power}(V_{\text{trusted}})}_{\text{at least one signer is someone I already trust to be honest}}
$$

*Plain reading:* if more than a third of the validator set I already trust signed the new header, at least one of them is honest (because at most a third are faulty), and an honest validator only signs a header the protocol really committed. If the overlap is too small, the client *bisects*: it fetches the header halfway between and tries each half.

*Worked example.* Four validators A, B, C, D, each with 25% of the power, are trusted at height 100. At height 1,000 the set is A, B, E, F. A header at 1,000 signed by A, B, E and F passes the first check (100% of the new set). The overlap with the trusted set is A and B, 50% of the old power, which is more than a third, so the client jumps from 100 to 1,000 in one step. If only A of the old set had stayed, the overlap would be 25%, not enough, and the client would try height 550 first.

**The catch is time.** The check relies on the old validators still being bonded, so they can be punished if they lie. The spec requires a `TRUSTED_PERIOD` shorter than the unbonding period (for example half of it); a client that was offline longer has no safe starting point and must get a fresh trusted header from outside ([CometBFT spec](https://docs.cosmos.network/cometbft/next/spec/light-client/verification)). Ethereum's version of the same problem is *weak subjectivity*: new or long-offline nodes need a recent checkpoint, because validators who have withdrawn can sign an alternative history for free (see [[Proof-of-Stake Consensus]] on long-range attacks).

### Sampling the Signers: Ethereum's Sync Committee

Ethereum has far too many validators to follow this way, so Altair (2021) added a *sync committee*: 512 validators sampled for 256 epochs, about 27.3 hours, who sign every block header. A light client accepts a header when at least two thirds of the committee signed, using one aggregated BLS signature and one pairing check ([EIP-8390](https://eips.ethereum.org/EIPS/eip-8390); [Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol)). Each committee's header carries a Merkle commitment to the *next* committee, so a client walks forward one period (about a day) per update.

**How safe is a sample?** If an attacker controls a fraction $f$ of stake and committee seats are drawn independently in proportion to stake, the chance that the attacker gets a two-thirds majority of the 512 seats is roughly a binomial tail:

$$
P_{\text{capture}} \approx \sum_{k=342}^{512} \binom{512}{k} f^{k} (1-f)^{512-k},
\qquad 342 = \left\lceil \tfrac{2}{3}\cdot 512 \right\rceil
$$

*Plain reading:* the attacker needs 342 of 512 seats, and with less than two thirds of stake that is very unlikely to happen by chance.

*Worked example* (computed for this note): with $f = 1/3$, $P \approx 8 \times 10^{-54}$; with $f = 0.5$, about $1.2 \times 10^{-14}$; with $f = 0.6$, about $9 \times 10^{-4}$. So random sampling is not the weak point.

**The weak point is incentives.** "Altair defines no slashing condition for sync committee messages" ([EIP-8390](https://eips.ethereum.org/EIPS/eip-8390)). An attacker does not need stake; it needs to *bribe* 342 particular validators for one day, and they lose nothing provable by signing a fake header. EIP-7657 (Etan Kissling, March 2024, now Stagnant) would add slashing for signing conflicting headers or conflicting next committees, and notes that securing more than "512 × 32 ETH (16,384 ETH on mainnet)" otherwise needs extra measures such as multisigs or collateral ([EIP-7657](https://eips.ethereum.org/EIPS/eip-7657)). Contrast this with finality itself, where reverting a checkpoint costs a third of all stake through slashing (see [[Accountability and BFT Forensics]]).

### Replacing the Checks With One Proof

A *succinct* light client gets a short proof that the expensive check passes. There are two ways to set this up:

1. **Prove the light client.** Keep the chain as it is, and prove in a SNARK that "an Altair (or Tendermint) light client starting from state $S$ would accept header $H$". The proof is constant-size and cheap to verify, so a contract can run it. This keeps whatever the underlying light client trusts: a proof of the sync-committee check still trusts the sync committee.
2. **Make the chain a proof.** Design the chain so that every block carries a recursive proof of the whole history up to it. This is [[Recursive Proof Aggregation|proof-carrying data]] applied to a chain, and it is what Mina does. The client checks one proof and the protocol state, with no headers at all.

Either way, safety comes from the proof (anyone can check it) and liveness from whoever produces it (someone has to). That split, cheap to check and costly to make, is the theme of [[Proving Markets and Prover Incentives]], where light clients are the natural buyers.

## ***How We Got Here***

---

*Light clients began as a paragraph in the Bitcoin paper, became a research line on sampling proof-of-work headers, turned into committee signatures when proof of stake arrived, and are now turning into proofs. 2026 is the year the sampled committee started to look replaceable.*

```mermaid
timeline
    title Light clients, from SPV to proofs
    2008 : SPV in the Bitcoin paper
    2017 : NIPoPoW, logarithmic PoW proofs
    2019 to 2020 : FlyClient, Zcash adopts its MMR
         : Coda paper, a chain as one recursive proof
    2021 : Mina mainnet
         : Altair sync committee on Ethereum
         : Plumo for Celo
    2022 : zkBridge
         : Helios light client
    2023 : zkCasper proposal
         : ZeroSync header-chain proof for Bitcoin
    2024 : EIP-7657 sync committee slashing (stalls)
    2025 : IBC Eureka with an SP1 Tendermint client
    2026 : Kelp DAO bridge loss (April)
         : EIP-8390 to remove the sync committee (August)
         : Mina Mesa fork (September)
         : Full-set FFG provers in beta
```

- **2008 to 2017, counting work.** SPV keeps all headers ([Nakamoto](https://bitcoin.org/bitcoin.pdf)); NIPoPoW makes a logarithmic proof for fixed-difficulty chains ([ePrint 2017/963](https://eprint.iacr.org/2017/963)).
- **2019 to 2020, sampling.** FlyClient adds variable difficulty and an MMR commitment ([ePrint 2019/226](https://eprint.iacr.org/2019/226)). Zcash put the MMR into its headers with ZIP 221 in the Heartwood hard fork (July 2020), although, per a 2026 study, "no FlyClient prover for Zcash has been developed yet" before that study built one ([Perazzo and Capecchi](https://arxiv.org/abs/2604.26736)).
- **2020 to 2021, chains as proofs.** The Coda paper (Bonneau, Meckler, Rao, Shapiro) describes a chain where each block's SNARK validates "not only the new blocks, but also the existing SNARK proof itself" ([Coda](https://eprint.iacr.org/2020/352.pdf)); Mina launched it in 2021. Plumo (Vesely et al., FC 2022) compiled a SNARK light client for Celo where "each transition proof covers four months of blockchain history" ([Plumo](https://eprint.iacr.org/2021/1361)).
- **2021 to 2022, committees and proofs of committees.** Altair shipped the sync committee. zkBridge (Xie et al.) proved a Cosmos light client's signature checks and verified them on Ethereum for under 230K gas ([zkBridge](https://arxiv.org/abs/2210.00264)). a16z's Helios turned an untrusted RPC into a verified one using the sync committee, syncing in "around two seconds" ([a16z](https://a16zfrontier.com/posts/article/building-helios-ethereum-light-client/)).
- **2023 to 2025, toward full-set proofs.** zkCasper proposed proving Casper FFG itself from attestations ([ethresear.ch, May 2023](https://ethresear.ch/t/zkcasper-a-snark-based-protocol-for-verifying-casper-ffg-consensus/15559)); ZeroSync shipped a STARK header-chain proof for Bitcoin ([The Block, Oct 2023](https://www.theblock.co/post/253876/zerosync-implements-first-stark-based-zk-client-for-bitcoin)); EIP-7657 proposed slashing the sync committee and stalled ([EIP-7657](https://eips.ethereum.org/EIPS/eip-7657)); IBC Eureka connected Cosmos and Ethereum with an SP1-proven Tendermint client in April 2025 ([Succinct](https://blog.succinct.xyz/ibc/)).
- **2026, the committee looks replaceable.** After the Kelp DAO loss, EIP-8390 argued that "proving Casper FFG finality over the full active validator set now fits within one epoch on a single GPU" and proposed deleting the sync committee ([EIP-8390](https://eips.ethereum.org/EIPS/eip-8390)).

## ***How It Works***

---

*The working systems fall into four groups: the sync-committee protocol that most Ethereum light clients and bridges still use, ZK proofs of that protocol (and of Tendermint's), proofs of full finality, and chains built so the proof is the chain. Each subsection gives the mechanism and its real numbers.*

### Ethereum's Altair Light Client Protocol

The protocol has a small set of messages, all served by full nodes over the p2p network and the Beacon API ([Altair sync protocol](https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol)):

| Message | Contents | Used for |
|---|---|---|
| `LightClientBootstrap` | A header, the current sync committee, and a Merkle branch to it | Starting from a trusted checkpoint |
| `LightClientUpdate` | Attested header, next committee and branch, finalized header and branch, the sync aggregate, the signature slot | Moving forward one period |
| `LightClientFinalityUpdate` | The same without the next committee | Tracking the latest finalized header |
| `LightClientOptimisticUpdate` | Attested header and sync aggregate only | Tracking the head, with less safety |

The client keeps a `LightClientStore`: its finalized header, the current and next committees, an optimistic head, and the best update seen so far.

**Validating an update** (`validate_light_client_update`) checks, in order: at least one participant; slot order (`current_slot >= signature_slot > attested slot >= finalized slot`); that the signature period is the current or next one; that the update is new; the finality branch against the attested state root; the next-committee branch; and finally one `FastAggregateVerify` of the BLS aggregate over the participants' keys ([Altair sync protocol](https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol)). The two-thirds rule is applied when the update is *processed*: it is applied only if `set_bits * 3 >= committee_size * 2`.

**When finality stalls.** If nothing finalizes for a whole period (`UPDATE_TIMEOUT`, one sync committee period), the client may force-apply the best update it has and treat its attested header as finalized "in extended periods of non-finality". The spec says this "MAY be called based on use case dependent heuristics if light client sync appears stuck" ([Altair sync protocol](https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol)). It trades safety for liveness exactly when the chain is in trouble.

```mermaid
sequenceDiagram
    participant LC as Light client
    participant FN as Full node (untrusted)
    LC->>FN: Bootstrap for checkpoint root R
    FN-->>LC: Header R, committee C_k, branch
    Note over LC: Check branch against R (trusted from outside)
    LC->>FN: Updates for periods k, k+1, ...
    FN-->>LC: Update with C_k+1, finalized header, sync aggregate
    Note over LC: Check branches, then one BLS check of C_k's signatures
    Note over LC: Apply if at least 342 of 512 signed
    loop Each slot
        FN-->>LC: Finality or optimistic update
    end
```

*Worked example.* A wallet last synced in period 1,000 and is opened two days later, in period 1,002. It asks for updates for periods 1,000 and 1,001. The first is signed by committee 1,000 (which it knows) and carries committee 1,001 with a Merkle branch; the second is signed by 1,001 and carries 1,002. Two BLS checks later it trusts the current committee and can follow finality updates slot by slot. If it had been away for months it would walk forward one period per update, one per 27 hours of absence; if it had been away longer than the weak-subjectivity window it should get a fresh checkpoint instead.

### Reading State Through the Verified Root: Helios

Helios (a16z, 2022) is the clearest example of the two-question split. It syncs the consensus side with the protocol above, starting from a hardcoded but overridable weak-subjectivity checkpoint and fast-forwarding a committee period at a time. Then it answers ordinary RPC calls by asking an *untrusted* execution RPC for Merkle proofs against the state root the consensus side authenticated: "the RPC can withhold data but cannot serve incorrect results", per a16z's summary ([a16z](https://a16zfrontier.com/posts/article/building-helios-ethereum-light-client/)). It runs on phones and in browser extensions through WebAssembly, and can stand in as MetaMask's RPC endpoint.

### Proving the Light Client: ZK Bridges

A contract on chain B cannot afford to run chain A's light client: zkBridge estimated about 78 million gas to verify a Cosmos header's signatures directly, more than the 30 million block limit it cites ([zkBridge](https://arxiv.org/abs/2210.00264)). The fix is to prove the light client off chain and verify one proof on chain.

**zkBridge's design** has three parts ([zkBridge](https://arxiv.org/abs/2210.00264)):
- a *relay network* that fetches each new source header and proves that a light client would accept it, trusted only for liveness;
- an *updater contract* that verifies the proof and stores accepted headers;
- application contracts that read verified headers and check their own Merkle proofs against them.

It proves the signature checks with deVirgo, a distributed prover that scales almost linearly with machines, then wraps that in a Groth16 proof so the chain sees a tiny proof: for 128 signatures, 13.28 s plus 5.49 s to prove (18.77 s) and 227K gas to verify. Its security theorem needs at least one honest relayer, a consistent and live source chain, a correct light-client verifier, and a sound proof system.

**Ethereum as the source chain.** SP1 Helios runs the Helios library inside Succinct's SP1 zkVM; an operator picks the next block, gets a proof, and submits it to an `SP1Helios` contract that stores headers, execution state roots and sync committees ([SP1 Helios docs](https://succinctlabs.github.io/sp1-helios/components.html)). A design posted in October 2026 for Avalanche's ICM splits the work into two Groth16 proofs: *Rotate*, about once a day, registers the next committee (about 35 s to prove, about 1.56M gas), and *Step*, per update, shows that two thirds of the committee signed a new finalized checkpoint (about 8.5 s, about 0.46M gas) ([Trustless, ICM issue](https://github.com/decentrio/icm-services/issues/2)). The circuits read Ethereum's state layout from a fork schedule, so a fork such as Gloas (on Sepolia since October 6, 2026) needs a configuration entry, not new circuits.

```mermaid
sequenceDiagram
    participant A as Source chain (Ethereum)
    participant P as Relayer and prover
    participant C as Light-client contract on chain B
    participant U as App contract on chain B
    A-->>P: Sync committee update, finality update
    Note over P: Run the light client in a zkVM, prove "accepted"
    P->>C: New finalized header and proof (Step)
    Note over C: Verify one proof, store state root
    U->>C: Read state root for slot s
    Note over U: Check deposit receipt Merkle proof against it
```

**Cosmos as the source chain.** IBC Eureka (April 2025) has each side run a light client of the other. On Ethereum, a Rust Tendermint light client built from the production `tendermint-rs` crate runs in SP1, with Ed25519 precompiles bringing proving to "tens of seconds"; one proof costs about 200K gas instead of up to 500K gas *per* Ed25519 signature ([Succinct](https://blog.succinct.xyz/ibc/)). The rollout uses permissioned relayers, so "liveness is dependent on the permissioned relay set" while safety does not depend on them ([IBC Eureka docs](https://docs.cosmos.network/skip-go/eureka/eureka-tech-overview)).

*The important limit:* a proof of the sync-committee light client is exactly as trustworthy as the sync committee. It moves the check from expensive to cheap without changing what is trusted.

### Proving Finality Over the Whole Validator Set

The stronger target is to prove Casper FFG finality itself: that two thirds of all stake attested to a justified checkpoint that finalized the one before. Then reversing an accepted header requires slashable behaviour by a third of stake, the same guarantee a full node gets (see [[Proof-of-Stake Consensus]] and [[Accountability and BFT Forensics]]).

- **zkCasper** (Polytope, 2023) proposed building such proofs incrementally as attestations arrive from each committee, so proving runs alongside finality instead of after it ([ethresear.ch](https://ethresear.ch/t/zkcasper-a-snark-based-protocol-for-verifying-casper-ffg-consensus/15559)).
- **Boundless Signal** proves FFG finality over the full validator set and is offered, in beta, as a verifier for LayerZero routes. Boundless quotes about 37 billion zkVM cycles (about $0.37) per finality proof against about 1.19 billion cycles (about $0.04) for a Helios sync-committee proof, and "extra minutes" of latency against under a minute ([Boundless](https://crosschain.boundless.network/)). These are vendor benchmark ranges.
- **zkasper** claims a full-set FFG proof over 901,832 validators in under 21 s per epoch on one rented RTX 5090 (about $0.02 an epoch), with a 15 ms verifier ([zkasper](https://zkasper.com/)). The page is undated and lists light-client integration and an EVM verifier as next steps.
- A Gloas-ready sync-committee client was proposed in October 2026 precisely because Signal "does not support Gloas yet" and each update is a heavy proof bought on a market, which adds latency and fees ([ICM issue](https://github.com/decentrio/icm-services/issues/2)). Full-set proofs are stronger but heavier, and someone must keep producing them through every fork.

### A Chain That Is Its Own Proof: Mina

Mina (designed as Coda) makes each block carry a recursive SNARK that checks the block's state transition *and* the previous block's proof, so the newest proof attests to the whole history ([Coda](https://eprint.iacr.org/2020/352.pdf)). The paper builds this on a cycle of elliptic curves, with two SNARKs ("Tick" and "Tock") that verify each other's proofs ([Coda](https://eprint.iacr.org/2020/352.pdf); see [[Recursive Proof Aggregation]] for the recursion and Mina's scan state).

**What a reader checks.** Mina's own measurement lists a proof of 7,063 bytes, a protocol state of 822 bytes, and a verification key of 2,039 bytes; with one account (181 bytes) and its Merkle path (741 bytes), about 11 kB in all, down from the earlier "22kB" headline ([Mina](https://minaprotocol.com/blog/22kb-sized-blockchain-a-technical-reference)). The Coda paper puts verification at about 200 ms ([Coda](https://eprint.iacr.org/2020/352.pdf)).

**Two subtleties.**
- The SNARK proves the *snarked ledger*, which lags the newest (staged) ledger by a few blocks; block producers check the newest part directly ([Mina](https://minaprotocol.com/blog/22kb-sized-blockchain-a-technical-reference)). Proof lag is the price of letting a paid market produce the proofs (see [[Proving Markets and Prover Incentives]]).
- Fork choice must work without history. Ouroboros Samasika, built on Ouroboros Genesis, replaces Genesis's need for arbitrary old blocks with a moving window that keeps only summary density data ("only store the minimum of all the densities observed so far in that window"), and short-range forks need about two checkpoints per epoch ([Coda](https://eprint.iacr.org/2020/352.pdf)). That is what lets Mina claim to resolve long-range forks "without relying on third parties to provide history", unlike weak subjectivity.

Mina describes such a reader as a *non-consensus node*, not a light client, because it gets full-node security; the client software for that role was on its post-mainnet roadmap when Mina wrote this ([Mina](https://minaprotocol.com/blog/22kb-sized-blockchain-a-technical-reference)). The Mesa fork went live on mainnet on September 3, 2026, halving slot time to 90 s and raising zkApp limits; its documentation lists no change to the chain proof ([Mina upgrades](https://docs.minaprotocol.com/network-upgrades); [Mesa](https://docs.minaprotocol.com/network-upgrades/mesa)).

### Epoch Proofs: Plumo

Plumo sits between the two designs. Celo keeps its BFT chain, but a SNARK summarises each four months of validator-set changes (signed with SNARK-friendly BLS aggregation and a hash built for circuits), so a phone verifies a handful of proofs instead of every epoch's hand-off. Each proof "can be produced for just $25 USD of compute", and sync takes "just a few seconds even on a low-end mobile phone" ([Plumo](https://eprint.iacr.org/2021/1361)). It is the "prove the light client" approach applied to the validator-set walk only, which is the part that grows with time away.

### Header-Chain Proofs for Proof of Work

For Bitcoin the light-client check is "these headers link up and carry enough work". ZeroSync built a STARK proof of the header chain in Cairo, so a client stores one proof instead of all headers, with full-chain validation as the stated next goal ([The Block](https://www.theblock.co/post/253876/zerosync-implements-first-stark-based-zk-client-for-bitcoin)). This is the same recursive idea as Mina, retrofitted to a chain that was not designed for it.

FlyClient shows what retrofitting costs in practice. Zcash's MMR "reboots from scratch at each network upgrade", so verifiers must handle separate branches; Equihash solutions of 1,344 bytes dominate the proof; and at about 3 million blocks a zipped proof is about 1.2 MiB, or about 320 KiB with a consensus change to slim the headers. Posting 1.2 MiB to a contract would cost about $13 in gas ([Perazzo and Capecchi](https://arxiv.org/abs/2604.26736)).

### The Designs Side by Side

| Design | Client trusts | Client checks | Fresh to | Post-quantum today |
|---|---|---|---|---|
| SPV (Bitcoin) | Honest majority of work | Every header, 80 B each | The tip | Hash-based, yes |
| FlyClient / NIPoPoW | Honest majority of work | Log-many sampled headers | The tip | Hash-based, yes |
| CometBFT skipping | Over a third of an old set still bonded | Signatures per jump, bisect if needed | Latest commit | Ed25519, no |
| Ethereum sync committee | Two thirds of a 512-seat sample, unslashable | One BLS aggregate per update | Each slot | BLS, no |
| ZK proof of sync committee | Same as above, plus the proof system | One SNARK | Minutes | Groth16 wrap, no |
| ZK proof of full FFG | Two thirds of all stake, slashable | One SNARK | Minutes after finality | Depends on proof system and on BLS |
| Recursive chain (Mina) | The protocol and proof system | One proof plus state | A few blocks behind | Elliptic-curve SNARKs, no |

Sources as in the subsections above. The post-quantum column is the signatures and proof systems each design depends on, not a claim about plans.

## ***Where It Is Now***

---

*As of December 18, 2026: the sync committee still runs and still carries Ethereum's light clients and many bridges; a draft EIP would delete it in favour of full-finality proofs that exist only in beta; and Ethereum's sudden push toward post-quantum consensus has said nothing yet about light clients.*

- **EIP-8390 (draft, created August 22, 2026, by Lion "dapplion").** Removes the sync committee, its rewards (about 33,800 ETH of the roughly 1,082,000 ETH yearly consensus issuance), its gossip topics and Beacon API endpoints, and the Altair light client protocol. It "breaks every deployed Altair light client", adds no in-protocol incentive to produce finality proofs, says "public proving infrastructure must exist" before activation, and has no fork epoch ([EIP-8390](https://eips.ethereum.org/EIPS/eip-8390)). The Magicians thread had no replies at the time read ([thread](https://ethereum-magicians.org/t/eip-8390-remove-the-sync-committee/29486)). CryptoSlate lists Helios, Lodestar's and Nimbus's light-client packages and Datachain's Ethereum IBC client among the users, and notes the draft "cites no reproducible implementation, circuit, hardware profile, or benchmark" for its one-GPU claim ([CryptoSlate, Aug 25](https://cryptoslate.com/ethereum-proposal-would-cut-33800-eth-issuance-and-break-every-deployed-altair-light-client/)).
- **Full-finality provers.** Boundless Signal is in beta on Sepolia to Base Sepolia LayerZero routes and says it is "not ready for production use yet" ([Boundless](https://crosschain.boundless.network/)); zkasper reports continuous mainnet proving but no light-client integration yet ([zkasper](https://zkasper.com/)).
- **Sync-committee ZK clients keep shipping.** The October 2026 Avalanche ICM proposal chose the sync committee over Signal for latency, fees and Gloas support, while acknowledging its trust model is weaker than full FFG ([ICM issue](https://github.com/decentrio/icm-services/issues/2)). IBC Eureka still runs with permissioned relayers, which affects liveness only ([IBC Eureka docs](https://docs.cosmos.network/skip-go/eureka/eureka-tech-overview)).
- **Post-quantum.** An August 2026 survey of Ethereum's post-quantum consensus notes that forging historical validator signatures could "deceive light clients and bridges", that the block-level aggregation proof "could in principle serve light clients directly" at 128 to 377 KiB plus a STARK verifier instead of 96 bytes and one pairing, and that "no written lean-route design for light clients / the sync committee was retrieved" ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)). The December 10 pq-orbit proposal and the reported decision to clear Hegotá of non-critical upgrades for post-quantum consensus do not mention the sync committee or light clients ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html); [The Block](https://theblock.co/news/ecosystems/2026-12-10-ethereum-shelves-non-critical-upgrades-race-quantum-safe-consensus-buterin-says-454252)). See [[Post-Quantum Signature Aggregation]] and [[Recursive Proof Aggregation]].
- **Mina** runs Mesa since September 3, 2026 ([Mina upgrades](https://docs.minaprotocol.com/network-upgrades)).
- **Bridges.** After Kelp DAO, LayerZero said it will no longer sign messages for apps on 1-of-1 verifier setups ([The Block](https://www.theblock.co/news/ecosystems/2026-04-20-layerzero-kelp-dao-lazarus-398028)). Light-client verification is now sold as an add-on tier to such networks, as Boundless's LayerZero integration shows.

## ***Trade-offs & Open Problems***

---

*The axes are what you trust (a sample, the full set, a proof system), how fresh the answer is, and who keeps the proofs coming. The open problems are post-quantum signatures, prover liveness without payment, and data the client never sees.*

| Choice | Gets | Gives up |
|---|---|---|
| Sampled committee (sync committee) | One pairing per update, every slot | Trust in 512 unslashable signers |
| Full-set finality proof | Slashable, full-node-grade finality | Proving cost, minutes of delay, a prover to keep alive |
| Prove the light client in a SNARK | Cheap on-chain verification | Same trust as the light client; a trusted setup if Groth16 |
| Recursive chain | Constant-size sync, no history needed | A chain designed around the prover; proofs lag the tip |
| Skipping verification (CometBFT) | Few checks for slowly changing sets | Bounded offline time; bisection when sets churn |
| Header sampling (FlyClient) | Small proofs for proof of work | Consensus changes; upgrades reset the MMR |

- **Post-quantum light clients.** The sync committee is BLS, and both the Groth16 wraps and Mina's elliptic-curve SNARKs rest on assumptions a quantum computer breaks. Hash-based signatures cannot be aggregated the way BLS can, so the cheap "one aggregate, one pairing" check has no direct replacement; the candidate is a STARK proof hundreds of KiB long (see [[Post-Quantum Signature Aggregation]] and [[Hash-Based One-Time and Few-Time Signatures]]). The survey also flags that forged *historical* signatures threaten light clients and bridges from the day a quantum attacker appears ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)).
- **Who keeps proving.** EIP-8390 removes a paid in-protocol duty and adds no incentive for the replacement proofs ([EIP-8390](https://eips.ethereum.org/EIPS/eip-8390)). Safety does not depend on the prover, but every bridge's liveness does. This is the "nobody pays" row of [[Proving Markets and Prover Incentives]].
- **Freshness versus strength.** Full FFG finality takes two epochs or more on Ethereum, plus proving. Sync-committee proofs and optimistic updates are fresher and weaker. Bridges pick per route, as Boundless's tiered offer shows ([Boundless](https://crosschain.boundless.network/)).
- **Upgrades.** Every fork that moves a field in the state breaks circuits that hardcode it; the ICM design reads layouts from a fork schedule for this reason ([ICM issue](https://github.com/decentrio/icm-services/issues/2)). Zcash's MMR resets at each upgrade ([Perazzo and Capecchi](https://arxiv.org/abs/2604.26736)). Light clients are long-lived readers of a moving spec.
- **Time away.** CometBFT clients must return within the trusting period and Ethereum clients within the weak-subjectivity window, or trust a new checkpoint from outside ([CometBFT spec](https://docs.cosmos.network/cometbft/next/spec/light-client/verification); [[Proof-of-Stake Consensus]]). Mina's density rule avoids that at the cost of a consensus protocol designed for it ([Coda](https://eprint.iacr.org/2020/352.pdf)).
- **What the proof cannot see.** A valid header can still sit on withheld data, which needs [[Data Availability Sampling]], and a light client fed by a few peers can be stalled or shown a stale view (see the eclipse section of [[Peer Discovery and Kademlia DHTs]]). The force-update path in Altair turns a long stall into a safety risk.
- **State, not just consensus.** Proving which header is final is not proving what the block did. Replacing re-execution with proofs for validators is the separate topic of [[Execution Proofs and Stateless Validation]].

## ***Resources***

---

*Primary specs and papers first, then the 2026 sources for the current state. Vendor pages are marked as such; their numbers are claims, not independent measurements.*

**Specs and protocol documents**
- [Altair light client sync protocol](https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol): Ethereum consensus specs.
- [CometBFT light client verification](https://docs.cosmos.network/cometbft/next/spec/light-client/verification): skipping verification, trust level, bisection.
- [EIP-8390: Remove the Sync Committee](https://eips.ethereum.org/EIPS/eip-8390) and its [Magicians thread](https://ethereum-magicians.org/t/eip-8390-remove-the-sync-committee/29486).
- [EIP-7657: Sync Committee Slashings](https://eips.ethereum.org/EIPS/eip-7657).

**Papers**
- [Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf), section 8: SPV.
- [Non-Interactive Proofs of Proof-of-Work](https://eprint.iacr.org/2017/963): Kiayias, Miller, Zindros.
- [FlyClient: Super-Light Clients for Cryptocurrencies](https://eprint.iacr.org/2019/226): Bünz, Kiayias, Leonardos, Zindros, IEEE S&P 2020.
- [Catching the Fly: Practical Challenges in Making Blockchain FlyClient Real](https://arxiv.org/abs/2604.26736): Perazzo and Capecchi, 2026.
- [Coda: Decentralized Cryptocurrency at Scale](https://eprint.iacr.org/2020/352.pdf): Bonneau, Meckler, Rao, Shapiro.
- [Plumo: An Ultralight Blockchain Client](https://eprint.iacr.org/2021/1361): Vesely et al., FC 2022.
- [zkBridge: Trustless Cross-chain Bridges Made Practical](https://arxiv.org/abs/2210.00264): Xie et al., 2022.
- [Fraud and Data Availability Proofs](https://arxiv.org/abs/1809.09044v5): Al-Bassam, Sonnino, Buterin.

**Systems and teams**
- [Mina: 22kB-sized blockchain, a technical reference](https://minaprotocol.com/blog/22kb-sized-blockchain-a-technical-reference), [network upgrades](https://docs.minaprotocol.com/network-upgrades) and [Mesa](https://docs.minaprotocol.com/network-upgrades/mesa).
- [Building Helios](https://a16zfrontier.com/posts/article/building-helios-ethereum-light-client/): a16z.
- [SP1 Helios components](https://succinctlabs.github.io/sp1-helios/components.html) and [Succinct on IBC Eureka](https://blog.succinct.xyz/ibc/).
- [IBC Eureka technical overview](https://docs.cosmos.network/skip-go/eureka/eureka-tech-overview).
- [zkCasper](https://ethresear.ch/t/zkcasper-a-snark-based-protocol-for-verifying-casper-ffg-consensus/15559): Polytope, 2023.
- [Boundless cross-chain verification](https://crosschain.boundless.network/) and [zkasper](https://zkasper.com/): vendor pages.
- [Gloas-ready ZK light client for Avalanche ICM](https://github.com/decentrio/icm-services/issues/2): Trustless, October 2026.
- [ZeroSync header-chain proof](https://www.theblock.co/post/253876/zerosync-implements-first-stark-based-zk-client-for-bitcoin): The Block, 2023.

**2026 context**
- [From Aggregate Signatures to Aggregate Proofs](https://hackmd.io/@goatresearch/H1G2tOCwGx): survey of Ethereum's post-quantum consensus, August 2026.
- [pq-orbit](https://ethlabs.org/writings/pq-orbit.html): Ethlabs, December 10, 2026; [The Block on the Hegotá re-scope](https://theblock.co/news/ecosystems/2026-12-10-ethereum-shelves-non-critical-upgrades-race-quantum-safe-consensus-buterin-says-454252).
- [CryptoSlate on EIP-8390](https://cryptoslate.com/ethereum-proposal-would-cut-33800-eth-issuance-and-break-every-deployed-altair-light-client/).
- [The Block on the Kelp DAO exploit](https://www.theblock.co/news/ecosystems/2026-04-20-layerzero-kelp-dao-lazarus-398028).

## ***Related Notes***

---

*The proof notes explain how the succinct proofs are built and paid for; the consensus notes explain what a light client is trying to learn; the storage notes explain the second half of every query, the Merkle proof under a trusted root.*

- [[Recursive Proof Aggregation]]: proof-carrying data, Mina's scan state, and the block-level proof that might one day serve light clients.
- [[Proving Markets and Prover Incentives]]: who produces the proofs light clients consume, and what happens when nobody is paid.
- [[Authenticated Data Structures]]: Merkle proofs against a trusted state root, and the SPV forgery bug.
- [[Validator Reward Design and Anti-Correlation Penalties]] — the reward split that pays the sync committee 2 parts in 64.
- [[Proof-of-Stake Consensus]]: sync committees, finality, weak subjectivity and long-range attacks.
- [[Liquid Staking and Stake Concentration]]: the lending half of the Kelp DAO loss, and why a supply check has to live somewhere.
- [[Accountability and BFT Forensics]]: why full-set finality is slashable and a sampled committee is not.
- [[Byzantine Fault Tolerance]] and [[Reconfiguration]]: quorum intersection and validator-set hand-offs, the logic behind skipping verification.
- [[Post-Quantum Signature Aggregation]] and [[Hash-Based One-Time and Few-Time Signatures]]: what replaces BLS and why it does not aggregate.
- [[Data Availability Sampling]]: the third question a light client must ask.
- [[Peer Discovery and Kademlia DHTs]]: eclipse attacks on clients that see few peers.
- [[Bloom and Range Filters]]: compact block filters, the privacy side of Bitcoin light clients.
- [[Merkle Tree Certificates]] and [[Tamper-Evident Logs and Auditing]] (planned): the same "trust one signed root, check a path" pattern outside blockchains.
- [[Execution Proofs and Stateless Validation]] (planned): validators checking execution proofs instead of re-executing.
- [[Synchronous Composability Across Rollups]]: the synchronous alternative to verifying another chain's header after the fact.
- [[Offchain Resolution and CCIP-Read Gateways]]: L1 contracts that read L2 records through storage proofs, trusting the rollup's posted root instead of a light client.
- [[Intent-Based Interop and Solvers]]: solvers repaid once an oracle proves the fill, where a light-client proof is the trust-minimized oracle.
- [[Rational Fault Tolerance]] — why clients that only trust certificates are the weak point when validators are rational.
