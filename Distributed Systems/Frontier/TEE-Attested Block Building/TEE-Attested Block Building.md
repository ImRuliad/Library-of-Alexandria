---
aliases:
  - TEE Block Building
  - Attested Block Building
  - Verifiable Block Building
  - BuilderNet
  - Flashtestations
  - Rollup-Boost
  - Block Assembly Marketplace
  - BAM
  - Proof of Cloud
  - TEE Batcher
tags:
  - distributed-systems
  - frontier
  - blockchain
  - mev
  - rollups
  - attestation
  - trusted-hardware
status: complete
sources:
  - https://buildernet.org/docs/architecture
  - https://buildernet.org/docs/flashbox
  - https://buildernet.org/blog/introducing-buildernet
  - https://github.com/BuilderNet/website/pull/105
  - https://bytenoob.io/2026-02-12-block-builder-buildernet-1.html
  - https://collective.flashbots.net/t/why-tee-fail-is-bullish-for-buildernet-hardening-the-path-to-permissionless-blockbuilding/5349
  - https://collective.flashbots.net/t/questions-about-buildernet-block-building-refund-rule-and-tee-guarantees/4934
  - https://eigenphi.substack.com/p/guest-post-buildernet-infra-monoculture
  - https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/
  - https://blog.stake.fish/mev-boost-relays-2026/
  - https://writings.flashbots.net/block-building-inside-sgx
  - https://collective.flashbots.net/t/first-blocks-built-inside-tdx/3386
  - https://writings.flashbots.net/introducing-rollup-boost
  - https://blog.uniswap.org/rollup-boost-is-live-on-unichain
  - https://collective.flashbots.net/t/the-first-l2-tee-block-builder-is-live-on-unichain-mainnet/4917
  - https://rollup-boost.flashbots.net/modules/flashtestations.html
  - https://github.com/flashbots/flashtestations
  - https://github.com/flashbots/flashtestations/pull/51
  - https://github.com/flashbots/rollup-boost/pull/492
  - https://github.com/flashbots/op-rbuilder/pull/543
  - https://github.com/flashbots/flashbots-images/pull/286
  - https://collective.flashbots.net/t/beyond-flashtestations/5342
  - https://www.openzeppelin.com/news/uniswap-flashtestations-audit-1
  - https://developers.uniswap.org/docs/unichain
  - https://docs.espressosys.com/network/concepts/rollup/integrating-an-optimistic-rollup/nitro/using-tee-with-nitro
  - https://docs.espressosys.com/network/concepts/rollup-developers/integrating-an-optimistic-rollup/op-stack-integration
  - https://docs.espressosys.com/network/concepts/rollup-developers/integrating-an-optimistic-rollup/zk-attestation-verification
  - https://leastauthority.com/espresso-tee-smart-contracts-final-audit-report/
  - https://leastauthority.com/wp-content/uploads/2026/08/Least-Authority-Espresso-Systems-Derivation-Pipeline-Changes-OP-Stack-Final-Audit-Report.pdf
  - https://github.com/celo-org/optimism/issues/537
  - https://github.com/celo-org/optimism/issues/547
  - https://github.com/celo-org/optimism/pull/613
  - https://www.helius.dev/blog/block-assembly-marketplace-bam
  - https://blockworks.com/api/investor-report/jito-token-holder-report-q2-2026/pdf
  - https://solanacompass.com/news/jito-publishes-bam-attestations-design-so-validators-can-verify-solana-transaction-ordering
  - https://solanacompass.com/news/jito-names-triton-one-bitwise-and-sol-strategies-as-first-third-party-bam-node-operators
  - https://solanacompass.com/news/jitos-bam-crosses-40-of-solana-stake-with-1736m-sol-across-380-validators
  - https://solanacompass.com/news/jitos-bam-node-registry-goes-live-on-solana-mainnet-legacy-ports-retire-february-1-2027
  - https://tee.fail/files/paper.pdf
  - https://www.bleepingcomputer.com/news/security/teefail-attack-breaks-confidential-computing-on-intel-amd-nvidia-cpus/amp/
  - https://intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html
  - https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964
  - https://writings.flashbots.net/mind-the-gap-tee-poc
  - https://arxiv.org/html/2511.22317v1
  - https://arxiv.org/html/2602.04007
  - https://arxiv.org/pdf/2607.11240
  - https://docs.base.org/base-chain/specs/protocol/proofs/tee-prover
  - https://eips.ethereum.org/EIPS/eip-7825
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Promises, Secrecy and Obedience|Two Promises, Secrecy and Obedience]]
    - [[#From a Hardware Quote to a Trusted Block|From a Hardware Quote to a Trusted Block]]
    - [[#What an Attestation Does Not Say|What an Attestation Does Not Say]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#BuilderNet, Sharing Secrets Between Rival Builders|BuilderNet, Sharing Secrets Between Rival Builders]]
    - [[#Rollup-Boost, an Outside Builder With a Safety Net|Rollup-Boost, an Outside Builder With a Safety Net]]
    - [[#Flashtestations, Putting the Quote Onchain|Flashtestations, Putting the Quote Onchain]]
    - [[#Espresso's Batcher, a Guard at the Exit|Espresso's Batcher, a Guard at the Exit]]
    - [[#Jito BAM, the Same Idea on Solana|Jito BAM, the Same Idea on Solana]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
    - [[#What a Break Costs|What a Break Costs]]
    - [[#Closing the Where Gap|Closing the Where Gap]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Whoever builds a block sees every pending trade and picks the order, and users have to take their word that they behave. Running the builder inside a trusted execution environment (TEE) replaces that word with a hardware-signed statement of which code is running. It is a real improvement over a bare promise, but it moves trust to chip makers, cloud providers and whoever approves the code, and in September 2026 the best-known example quietly stepped back from it.*

- **What it is.** A TEE is a sealed area of a processor: the machine's owner can't read it, and the chip can sign an **attestation** saying what code was loaded ([[Confidential Computing]] covers the hardware). Put a block builder, sequencer or batch poster inside, and outsiders can check the code before trusting it with their transactions.
- **Two different promises.** *Secrecy*: the operator can't read pending transactions. *Obedience*: the operator can't break the published rules, such as "order by priority fee" or "only post what consensus confirmed". Each system below sells a different mix, and they fail differently.
- **Four designs.** BuilderNet (rival Ethereum builders sharing private flow), Rollup-Boost with Flashtestations (Unichain proves its ordering code onchain), Espresso's batcher (a guard that won't post an unconfirmed batch), and Jito's BAM (transaction scheduling for Solana).
- **What an attestation proves.** That a key lives inside a chip of a given type running code with a given fingerprint. It doesn't say *where* the machine is, who can touch it, whether the code is any good, or what the operator dropped before it reached the enclave.
- **What a break costs.** Leaked secrets leave no trace. Broken ordering rules can sometimes be caught afterwards from public data. Invalid state is still stopped by ordinary validation and rollup proofs, because none of these designs rests chain *validity* on the TEE.
- **As of December 26, 2026.** BuilderNet's docs say its nodes "are not running in TEEs" while it moves to "a new security model"; only its backrunning and routing services still are ([BuilderNet](https://buildernet.org/docs/architecture)). BAM went the other way: over 40% of Solana's stake in November, though its public attestations haven't shipped ([Solana Compass](https://solanacompass.com/news/jitos-bam-crosses-40-of-solana-stake-with-1736m-sol-across-380-validators)).

## ***The Problem***

---

*Ordering is the most valuable and least checkable job on a blockchain. Nodes can verify that every transaction in a block is valid, but nothing in the block shows whether the builder peeked, front-ran, or skipped someone. TEEs are an attempt to make that behaviour checkable.*

Block validity is easy to check: re-execute the transactions and compare the result. Block *building* isn't, because the damage happens before the block exists:

- **Peeking.** A builder sees private transactions in the clear. If it trades on them, the chain shows only an ordinary block. [[Private Order Flow and Protected Transactions]] calls everyone in that position the exposure set.
- **Breaking the ordering rule.** A rollup can announce "highest fee first", but its sequencer is one company's server, and users can't tell a late transaction from a demoted one ([[Shared Sequencers]], [[Fair Ordering]]).
- **Saying one thing and posting another.** A sequencer can confirm block A to users and post block B to Ethereum. That is equivocation, the classic [[Byzantine Fault Tolerance|Byzantine]] fault.
- **Concentration.** Order flow goes to builders with a reputation to lose, so newcomers can't get flow and the market narrows. When BuilderNet was announced, "Two parties build 90% of blocks on Ethereum" ([BuilderNet](https://buildernet.org/blog/introducing-buildernet)).

There are three families of answer. **Economic**: bonds, reputation, and auctions such as [[Enshrined Proposer-Builder Separation]]. **Cryptographic**: threshold encryption that hides transactions until the order is fixed ([[Encrypted Mempools and Threshold Decryption]]). **Hardware**: run the ordinary builder code, at close to ordinary speed, somewhere its operator can't tamper with it. This note is about the third.

## ***Foundations***

---

*Three ideas carry the rest: secrecy and obedience are separate promises, a chain of four links connects a chip's signature to a particular block, and several important things sit outside that chain. The chips themselves (SGX, TDX, SEV-SNP) are covered in [[Confidential Computing]].*

### Two Promises, Secrecy and Obedience

| Promise | In plain words | Who relies on it | If it fails |
|---|---|---|---|
| **Secrecy** | "The operator can't read what you send me" | Traders, searchers, competing builders | Silent: a leak looks like bad luck |
| **Obedience** | "The operator can't make me break the rules I was built with" | Anyone who trusts the order, or a fast confirmation | Often checkable later against public data |

Separating them helps when judging a claim. A builder can be obedient with no secrecy: everyone sees the transactions, but the order follows the rule. It can also be secret but lawless: nobody outside sees anything, and the approved code itself plays favourites. A TEE provides obedience *to whatever code was loaded*, so the code's contents matter as much as the seal.

### From a Hardware Quote to a Trusted Block

*An attestation is about a machine at startup, but users care about a block produced hours later. A key generated inside the enclave connects the two.*

```mermaid
flowchart LR
    S["Public source code"] -->|"reproducible build"| M["Expected fingerprint<br/>(measurement)"]
    C["Chip"] -->|"signs quote"| Q["Quote: fingerprint<br/>+ enclave's public key"]
    M -->|"must match"| P["Policy: list of<br/>approved fingerprints"]
    Q --> P
    P -->|"key accepted"| K["Enclave key"]
    K -->|"signs"| B["Block or batch"]
```

A block $b$ counts as attested when every link holds:

$$
\text{attested}(b) \iff \underbrace{\text{valid}(Q)}_{\text{chip maker's signature}} \wedge \underbrace{\text{fp}(Q) \in P}_{\text{approved code}} \wedge \underbrace{pk = \text{key}(Q)}_{\text{key born inside}} \wedge \underbrace{\text{verify}_{pk}(\sigma, H(b))}_{\text{signed this block}}
$$

*In plain English:* the chip maker vouches for the quote $Q$, the code's fingerprint is on the approved list $P$, the quote names the enclave's own public key, and that key signed the hash of this block. Remove any one link and the claim falls apart.

*Worked example (illustrative values).* A builder starts and creates key `0xA1`, which never leaves the enclave.

1. The chip signs a quote: "code with fingerprint `9f3c`, carrying data `0xA1`".
2. The policy lists `9f3c`, published next to a source commit anyone can rebuild. Key `0xA1` is accepted.
3. Block 500 arrives with a signature from `0xA1`. All four links hold.
4. The operator edits one line so its own trades go first, and restarts. The fingerprint is now `77b0`, which isn't on the list, so the new key is rejected.
5. The operator instead reuses `0xA1` from the edited program. It can't, because that key exists only inside the original enclave.

**Reproducible builds** hold up the first link. If two people compiling the same source get different binaries, a fingerprint tells you nothing about the source you read. Flashbots' 2023 SGX builder already had a reproducible fingerprint, while its base system libraries didn't, so those still had to be trusted ([Flashbots](https://writings.flashbots.net/block-building-inside-sgx)).

### What an Attestation Does Not Say

- **Where the machine is.** "What attestation does not tell you is *where* that code is running" ([Flashbots, Apr 2026](https://writings.flashbots.net/mind-the-gap-tee-poc)). A guarded data centre and a garage can produce identical quotes, which matters because the cheapest attacks need physical access.
- **That the code is good.** A fingerprint identifies a build and says nothing about how that build orders transactions. Someone has to read the source, and the source has to be public.
- **That you're talking to the attested machine.** A dishonest node can pass along a genuine report from an honest one. The fix ties each report to a fresh random number and to that specific encrypted connection. Jito calls this the "relay-attack gap" and is still closing it ([Solana Compass](https://solanacompass.com/news/jito-publishes-bam-attestations-design-so-validators-can-verify-solana-transaction-ordering)).
- **What never reached the enclave.** The operator still controls the network cable and the power switch. A TEE can't prove that nothing was dropped or delayed on the way in, so it is no defence against censorship.
- **That it's still true.** Chip makers revoke trust in old firmware. A quote that was valid in March may not be valid in June, so someone has to re-check.

## ***How We Got Here***

---

*Four years took this from a slow experiment to a large share of two major chains. The hardware got easy to use, the attacks got cheap, and the industry's answer to the attacks was to let fewer people in.*

```mermaid
timeline
    title Block building inside trusted hardware
    2023 : SGX builder on Sepolia (Mar 3), first mainnet block (Mar 14)
    2024 : First block built in TDX (Apr 30)
         : Rollup-Boost announced (Oct 10)
         : BuilderNet (Nov)
    2025 : TEE builder on Unichain (May 2)
         : Beaverbuild moves to BuilderNet (May 6)
         : BAM on Solana mainnet (Sep)
         : TEE.fail (Oct 28)
    2026 : Proof of Cloud write-up (Apr)
         : BuilderNet share falls 22.5% to 12.9% (Jun)
         : BuilderNet nodes no longer in TEEs (Sep 29 docs)
         : BAM passes 40% of Solana stake (Nov)
```

- **2023, it works but it hurts.** Flashbots ran its whole builder inside Intel SGX. The first mainnet block landed on March 14, 2023. Speed was about 150 million gas per second, roughly half a normal builder, and copying the roughly 1 TB database into the enclave took about 4.5 hours ([Flashbots](https://writings.flashbots.net/block-building-inside-sgx)).
- **2024, whole virtual machines.** Intel TDX protects an entire virtual machine, so the builder needs little change. The first TDX-built block (19,767,105) landed on April 30, 2024, and Flashbots said the overhead looked "minimal", without publishing figures ([Flashbots](https://collective.flashbots.net/t/first-blocks-built-inside-tdx/3386)). Rollup-Boost was announced in October and BuilderNet on November 18.
- **2025, production.** On May 2 Unichain announced it was the "first L2 to build blocks inside" a TEE ([Uniswap](https://blog.uniswap.org/rollup-boost-is-live-on-unichain)). On May 6 Beaverbuild, one of Ethereum's two biggest builders, moved onto BuilderNet ([bytenoob](https://bytenoob.io/2026-02-12-block-builder-buildernet-1.html)). BAM reached Solana mainnet in September ([Blockworks](https://blockworks.com/api/investor-report/jito-token-holder-report-q2-2026/pdf)).
- **October 28, 2025, TEE.fail.** Researchers used memory-bus hardware costing under \$1,000 to forge attestations on current Intel and AMD server chips, and used a lab copy of BuilderNet as one of their demonstrations ([paper](https://tee.fail/files/paper.pdf)). [[Confidential Computing]] places it among the other hardware attacks.
- **2026, a split.** By May, one survey of affected networks concluded that "Everyone moved to permissioned. Or was already there" ([ethresear.ch](https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964)). BuilderNet then took its builder nodes out of TEEs, while BAM kept growing.

## ***How It Works***

---

*Each design puts a different component in the box: the builder, the ordering engine, or the program that posts to Ethereum. Ask of each one what it hides, what it enforces, who checks the attestation, and what happens when the box is offline.*

### BuilderNet, Sharing Secrets Between Rival Builders

*This section describes the design as launched in November 2024. It isn't how the nodes run today; see [[#Where It Is Now|Where It Is Now]].*

Competing builders would all do better with everyone's order flow, but none will hand theirs to a rival who might trade on it. BuilderNet's answer was to put every builder in a TEE running the same open-source code, "to prevent operators from leaking data or tampering with their code", so that "Each instance shares the orderflow it receives with other instances" ([BuilderNet](https://buildernet.org/blog/introducing-buildernet)).

```mermaid
sequenceDiagram
    participant U as Wallet or searcher
    participant A as Node A (TEE)
    participant H as BuilderHub
    participant B as Node B (TEE)
    participant R as MEV-Boost relays
    A->>H: attestation
    H->>H: check fingerprint and IP allowlist
    H-->>A: config, relay keys, peer list
    U->>A: check attestation during TLS handshake
    U->>A: private transaction
    A->>B: share over TLS
    A->>R: bid
    B->>R: bid
    Note over U,R: if a BuilderNet block wins, refunds follow the published rule
```

- **Admission.** BuilderHub, run by Flashbots, checks a node's fingerprint and its IP address before releasing keys, configuration and the peer list ([bytenoob](https://bytenoob.io/2026-02-12-block-builder-buildernet-1.html)).
- **Checking a node.** Each node made its TLS key inside the TEE and served the certificate over an attested handshake, so a sender could confirm the code before sending anything ([Flashbots forum](https://collective.flashbots.net/t/questions-about-buildernet-block-building-refund-rule-and-tee-guarantees/4934)).
- **Refunds.** Senders are paid according to how much their flow added to the winning block ([[Private Order Flow and Protected Transactions#Refunds by Example|refunds by example]]).
- **Who still had power.** Flashbots ran admission, and one 2025 critique called the result an "infrastructure monoculture": every node on Microsoft Azure, on Intel TDX, running the same builder ([DeFi Alice](https://eigenphi.substack.com/p/guest-post-buildernet-infra-monoculture)). One flaw in any of the three would hit every node at once, the correlated failure that [[Failure Models|independent-failure]] arguments assume away.

### Rollup-Boost, an Outside Builder With a Safety Net

A rollup sequencer normally builds its own blocks. **Rollup-Boost** is a "lightweight sidecar" that lets an outside builder do it ([Flashbots](https://writings.flashbots.net/introducing-rollup-boost)):

1. The sequencer asks for a block. The sidecar passes the request to both the sequencer's own node and the outside builder, which runs in a TEE.
2. The builder orders transactions by priority fee and streams partial blocks, called Flashblocks, every 200 ms.
3. The sidecar has the local node validate the builder's block. If the block isn't confirmed valid, it uses the locally built one.

Step 3 keeps a broken or hostile builder from stopping the chain, and it means the TEE isn't trusted for *validity*. The detail matters: until a July 2026 fix, the check also let through blocks whose status was still "syncing", meaning never actually validated ([pull request 492](https://github.com/flashbots/rollup-boost/pull/492)).

The fallback also weakens the ordering promise. In Flashbots' words, "Should the TEE degrade, the system simply defaults back to normal case best-effort priority fee" ordering, with no proof. A user who cares has to check *each block* for an attestation, not just whether the chain has the feature. And the boundary is narrow: at launch, transactions still reached the enclave through a centralized RPC and left it into a centralized sequencer.

### Flashtestations, Putting the Quote Onchain

*Checking a quote by hand is a job for specialists. Flashtestations has a contract check it once, then lets a cheap signature stand in for it on every block.*

| Contract | Job |
|---|---|
| **FlashtestationRegistry** | Verifies an Intel TDX quote using Automata's onchain verifier, then records the enclave's address |
| **BlockBuilderPolicy** | Holds the approved **workload IDs** (a hash of the machine's measurements), each linked to a source commit, and checks block proofs |

Sources: [Flashtestations spec](https://rollup-boost.flashbots.net/modules/flashtestations.html); [repository README](https://github.com/flashbots/flashtestations).

```mermaid
sequenceDiagram
    participant T as Builder (TDX)
    participant R as Registry contract
    participant P as Policy contract
    participant V as Anyone
    T->>T: create key at startup
    T->>R: register quote (includes own address)
    R->>R: verify against current Intel data
    loop every block
        T->>T: build block
        T->>P: last transaction: signed hash of this block
        P->>R: is this address registered?
        P->>P: is its workload ID approved?
        P-->>V: event: proof verified
    end
    V->>R: later: Intel data changed, re-check
    R-->>V: address marked invalid
```

The signed hash covers the parent hash, block number, timestamp and the hashes of the block's transactions, so a proof can't be moved to another block ([spec](https://rollup-boost.flashbots.net/modules/flashtestations.html)).

**Three limits worth knowing.** OpenZeppelin's August 2025 audit found no critical or high-severity problems and spelled out the assumptions ([audit](https://www.openzeppelin.com/news/uniswap-flashtestations-audit-1)):

- **The contract can't see the block it's in.** The block hash in the proof is "not validated on-chain due to EVM limitations". A watcher has to recompute it from the finished block, so the onchain event alone isn't proof.
- **Someone has to call for a re-check.** The design relies on "implicit trust in external actors to proactively call" the invalidation function when Intel withdraws trust. This is the [[Optimistic Oracles and Challenge Windows|watcher problem]] again.
- **The owner decides.** Governance picks the approved code, and both contracts can be upgraded ([[Upgradeable Contracts and Admin Keys]]).

**Why register once?** Quote checking is expensive. One academic prototype measured about 12.56 million gas to verify an SGX quote onchain ([Cristiano et al.](https://arxiv.org/html/2511.22317v1)). Ethereum caps a single transaction at 16,777,216 gas ([EIP-7825](https://eips.ethereum.org/EIPS/eip-7825)), so one check takes about 75% of the most a transaction may use. Doing that per block is out of the question; checking a signature is cheap.

### Espresso's Batcher, a Guard at the Exit

Here ordering stays with the rollup's own sequencer, and the TEE enforces one narrow rule: **don't post a batch to Ethereum unless Espresso's consensus confirmed it**. [[Shared Sequencers#From Shared Sequencer to Confirmation Layer|Shared Sequencers]] covers the consensus and works through an equivocating sequencer. What matters for this note is how the box is wired in.

| | Arbitrum Nitro version | OP Stack version |
|---|---|---|
| **Hardware** | Intel SGX | AWS Nitro Enclave |
| **Onchain check** | The Sequencer Inbox contract rejects a batch without a valid enclave signature | An authentication contract records each approved batch; rollup nodes ignore any batch that has no matching record |
| **When it can't run** | The chain chooses: wait, or post without the check | A monitor switches to an ordinary batcher outside the TEE |

Sources: [Espresso on Nitro](https://docs.espressosys.com/network/concepts/rollup/integrating-an-optimistic-rollup/nitro/using-tee-with-nitro); [Espresso on OP Stack](https://docs.espressosys.com/network/concepts/rollup-developers/integrating-an-optimistic-rollup/op-stack-integration); [Least Authority, Aug 2026](https://leastauthority.com/wp-content/uploads/2026/08/Least-Authority-Espresso-Systems-Derivation-Pipeline-Changes-OP-Stack-Final-Audit-Report.pdf).

**Making the check affordable.** Verifying an AWS Nitro attestation directly cost about 63 million gas, far over Ethereum's per-transaction cap. Espresso moved the work into a zero-knowledge proof: about 260,000 gas, or roughly \$0.53 against \$93 at January 2026 prices ([Espresso](https://docs.espressosys.com/network/concepts/rollup-developers/integrating-an-optimistic-rollup/zk-attestation-verification)). It's a neat division of labour, with a proof used to check a hardware signature cheaply.

**The box signs only what it checks.** Celo's team, which is integrating this design, filed two instructive issues in autumn 2026. In one, the batcher signed blocks without checking some of the rules that Ethereum-side derivation applies later, so a signed and confirmed block could still be thrown out ([issue 537](https://github.com/celo-org/optimism/issues/537)). In the other, the switch to the fallback batcher and back could let a different block settle than the one users saw confirmed ([issue 547](https://github.com/celo-org/optimism/issues/547), since closed). Neither involves breaking a chip. Both sit where the attested part meets the unattested part.

### Jito BAM, the Same Idea on Solana

Solana has no separate builder market; the scheduled leader orders transactions itself. **BAM (Block Assembly Marketplace)** moves that scheduling into dedicated nodes running in AMD SEV-SNP enclaves ([Helius](https://www.helius.dev/blog/block-assembly-marketplace-bam)):

- **BAM nodes** receive transactions, keep them encrypted from outsiders and the operator until execution, order them by fee, and send the validator a fixed sequence.
- **Validators** opt in and must run "a predefined transaction sequence that must be scheduled exactly as provided". If the node disappears, they fall back to their own scheduler.
- **Plugins** let an app set its own ordering rule, such as letting market makers cancel stale quotes before anyone trades on them. The first, Maker Priority, arrived in April 2026 ([Blockworks](https://blockworks.com/api/investor-report/jito-token-holder-report-q2-2026/pdf)).
- **After-the-fact checking.** A Verifier compares the promised order with what landed onchain, and a tool called Autobahn bans validators that deviate ([Solana Compass](https://solanacompass.com/news/jito-publishes-bam-attestations-design-so-validators-can-verify-solana-transaction-ordering)).

This covers something the other designs don't: the TEE constrains the *node*, while the Verifier constrains the *validator* who acts after the TEE is done.

### The Designs Side by Side

| | BuilderNet (as launched) | Unichain + Flashtestations | Espresso batcher | Jito BAM |
|---|---|---|---|---|
| **In the box** | Whole block builder | Block builder | Batch poster | Transaction scheduler |
| **Hides transactions** | Yes, from operators and rivals | Yes, once inside | No, not its job | Yes, until execution |
| **Enforces** | Published building and refund code | Priority-fee ordering | Post only confirmed batches | Scheduled order |
| **Who checks the quote** | BuilderHub, and any sender | A contract, once per key | A contract | Planned: each validator |
| **Hardware** | Intel TDX | Intel TDX | SGX or AWS Nitro | AMD SEV-SNP |
| **If it's offline** | Other builders win the slot | Sequencer builds, no proof | Wait, or a batcher outside the TEE | Validator schedules itself |

A related use belongs elsewhere: Base runs enclaves that re-execute blocks and sign the resulting state for its bridge ([Base](https://docs.base.org/base-chain/specs/protocol/proofs/tee-prover)). There the TEE vouches for *validity*, so a break has very different consequences.

### What a Break Costs

*Suppose someone can forge an attestation. What do they get? This comparison is this note's own analysis, except where a source is linked.*

| System | What an attacker gains | What still holds | Would anyone notice? |
|---|---|---|---|
| **BuilderNet (as launched)** | Everyone's private flow, plus node secrets | Blocks are still validated by Ethereum | Probably not |
| **Unichain** | Private flow; valid-looking proofs on unfairly ordered blocks | State validity, through the rollup's fault proofs | Partly: fee order can be checked in the finished block |
| **Espresso batcher** | Posting a batch that differs from the confirmed one | State validity; no theft from this alone | Yes: Espresso's record and Ethereum disagree |
| **BAM** | Private flow and ordering, across a large share of blocks | Solana's own validation | Partly: reordering is visible, peeking isn't |

The pattern is that **leaks are silent and lies leave evidence**. A forged confirmation contradicts a public record, which [[Accountability and BFT Forensics]] can work with. A peek at a pending trade contradicts nothing. Secrecy is therefore the harder promise to rest on hardware, because you won't learn that it failed.

**The argument over TEE.fail and BuilderNet.** The researchers ran BuilderNet's software outside a TEE with a forged attestation and registered it as a node, in a lab setup. They report reaching an Ethereum account key (holding about \$200,000 at the time), a relay signing key and the bidding service, and warn that operators could front-run ([paper](https://tee.fail/files/paper.pdf)). Press coverage described the front-running as undetectable ([BleepingComputer](https://www.bleepingcomputer.com/news/security/teefail-attack-breaks-confidential-computing-on-intel-amd-nvidia-cpus/amp/)). BuilderNet answered that this was "a non-production BuilderNet instance run in a lab", that production operators are approved by hand and restricted to vetted clouds with IP allowlists, and that the attacks "do not enable frontrunning or unbundling" ([Flashbots](https://collective.flashbots.net/t/why-tee-fail-is-bullish-for-buildernet-hardening-the-path-to-permissionless-blockbuilding/5349)).

Both can be right, and the reply shows where the trust really sat. What protected production was the *guest list and the data centre*, with the attestation as a second layer. Intel's position, that physical attacks of this kind stay "out of scope", hasn't changed ([Intel](https://intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html)).

### Closing the Where Gap

If the cheapest attacks need hands on the machine, the missing fact is who has their hands on it. **Proof of Cloud** adds that fact: "a cryptographic proof that a confidential workload runs on hardware within a known infrastructure environment" ([Flashbots](https://writings.flashbots.net/mind-the-gap-tee-poc)).

| Approach | How it works | Weak spot |
|---|---|---|
| **Vouching registry** | People confirm that specific machines sit with a specific provider | Depends on people; no onchain lookup as of May 2026 ([ethresear.ch](https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964)) |
| **Platform Ownership Endorsement (Intel)** | The cloud signs a list of its own machines' IDs | "proves *who* owns the machine, but not *what* software launched it" |
| **Data Center Execution Assurance** | Combines the CPU's quote with the cloud's own security chip | Heavier, and the provider has to support it |

None of these removes trust. They name who is trusted, the cloud operator, and make that checkable. [[Secure Localization and Position Verification]] covers the general problem of proving where a machine is.

## ***Where It Is Now***

---

*As of December 26, 2026, the idea is growing on Solana, partly withdrawn on Ethereum, and hard to verify from outside on Unichain. In all three, the public attestation that was supposed to be the point is missing, paused, or something I couldn't confirm.*

- **BuilderNet has taken its builder nodes out of TEEs.** Its docs say: "BuilderNet is currently transitioning to a new security model. During this period BuilderNet nodes are not running in TEEs, but backrunning and routing services continue to run in TEEs" ([BuilderNet](https://buildernet.org/docs/architecture)). The September 29 change that added this also removed the attestation instructions and the operator guides, "since there are no external operators" ([pull request 105](https://github.com/BuilderNet/website/pull/105)). I found no public explanation of why, what the new model is, or when it arrives.
- **What preceded it.** BuilderNet's share of MEV-Boost blocks fell from 29.8% in October 2025 to 15.0% in October 2026, with most of the drop in June 2026 (22.5% to 12.9%) ([stake.fish](https://blog.stake.fish/mev-boost-relays-2026/)). An August analysis suggested the TEE's extra delay may have let faster rivals pick off the best blocks, which its author offers as a hypothesis, and noted that Beaverbuild had stopped running its instance ([Greenfield](https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/)).
- **What stayed in the box.** Flashbox, where trading bots see private transactions but can't leak them, still runs in TDX. The operator can't read the bot, logs come out five minutes late, and the bot can send bundles only to approved builders ([BuilderNet](https://buildernet.org/docs/flashbox)). It's a smaller job, with less to lose from a few milliseconds of delay.
- **Unichain is hard to check from outside.** Flashtestations contracts were deployed to mainnet in November 2025 ([pull request 51](https://github.com/flashbots/flashtestations/pull/51)), and the builder's proof code was still being maintained in June 2026 ([op-rbuilder](https://github.com/flashbots/op-rbuilder/pull/543)). But Unichain's current overview page describes 200 ms confirmations and says nothing about TEEs or attestations ([Uniswap](https://developers.uniswap.org/docs/unichain)), and Flashbots dropped the L2 builder images from its main image repository on November 26, noting that L2 work lives on separate branches ([pull request 286](https://github.com/flashbots/flashbots-images/pull/286)). I couldn't confirm whether today's Unichain blocks carry proofs.
- **BAM is the biggest deployment.** Jito reported 380 validators with 173.6 million SOL on November 15, over 40% of stake ([Solana Compass](https://solanacompass.com/news/jitos-bam-crosses-40-of-solana-stake-with-1736m-sol-across-380-validators)). Jito ran every node until it named Triton One, Bitwise and SOL Strategies as the first outside operators on November 2, starting on testnet ([Solana Compass](https://solanacompass.com/news/jito-names-triton-one-bitwise-and-sol-strategies-as-first-third-party-bam-node-operators)). A public node registry went live on mainnet on December 17. Connections bound to attestations are the next stage, with no date ([Solana Compass](https://solanacompass.com/news/jitos-bam-node-registry-goes-live-on-solana-mainnet-legacy-ports-retire-february-1-2027)), and as of the September design post the scheduler's source wasn't public either.
- **Espresso's contracts are audited.** Least Authority's April 2026 report found two high-severity issues in the TEE contracts, both fixed ([report](https://leastauthority.com/espresso-tee-smart-contracts-final-audit-report/)). Celo's integration was still in development in December, with code merging and a test network running it ([pull request 613](https://github.com/celo-org/optimism/pull/613)).
- **New hardware attacks keep coming.** DDRop (September 2026) affects TDX, and Mior and Skyfall (November 2026) affect AMD's SEV-SNP, the family BAM uses. [[Confidential Computing#Where It Is Now|Confidential Computing]] has the details. I found no statement on how they bear on BAM.
- **Research still builds on TEEs.** Boost+ separates collecting transactions from ordering them and runs the "entire workflow" in a TEE, while leaving a TEE compromise outside its model ([Zhang et al.](https://arxiv.org/html/2602.04007)). Another 2026 paper simulates an attested helper for Ethereum's coming in-protocol auction and gets 24.54% to 26.94% more proposer revenue than a plain first-price auction ([Liu et al.](https://arxiv.org/pdf/2607.11240)).

## ***Trade-offs & Open Problems***

---

*TEEs offer near-normal speed and a checkable statement about code, at the price of trusting a chip maker, a data centre and an approver. The open question after 2026 is which jobs are worth that price.*

| Choice | You gain | You give up |
|---|---|---|
| TEE instead of a promise | Checkable code; the operator can't casually peek | New trust in chip maker, cloud and approver |
| TEE instead of threshold encryption | Speed, and code can act on private data | Security rests on hardware, not on many independent parties |
| Vetted clouds only | Physical attacks get much harder | Open entry, and a few clouds become chokepoints |
| Fallback outside the TEE | The chain keeps running | The guarantee disappears exactly when something is wrong |
| Secrecy | Protection from front-running | Any way to notice that it failed |

- **Speed against safety, in a race.** Block building is a contest of milliseconds. A security layer that costs even a little time costs market share, and nobody pays extra for a block because it was attested. If the hypothesis about BuilderNet is right, this is a market problem more than a hardware one.
- **Open entry and TEEs pull apart.** The original hope was that attestation would let strangers join safely. Since TEE.fail, the practical advice has been the reverse: use reputable clouds, or accept the risk. That leaves a permissioned set with better auditing.
- **Correlated failure.** Ten nodes on one chip family aren't ten independent parties. Mixing chip vendors and clouds would help, and it multiplies the fingerprints someone has to review. [[Hybrid Fault Models]] covers protocols that use small trusted components more sparingly.
- **The sequencer version is still slow if done naively.** An academic prototype that put an entire OP Stack sequencer in SGX cut throughput from about 25 to 7 or 8 transactions per second and raised latency from about 3 seconds to more than 20 ([Cristiano et al.](https://arxiv.org/html/2511.22317v1)). Small boxes with narrow jobs have done better.
- **Who watches the proofs?** Attestations matter only if someone checks them on every block, notices when they stop, and acts. BuilderNet's change reached the docs without a post that I could find, which suggests few people were checking.
- **Censorship is untouched.** An enclave can order fairly whatever it's given. Dropping a transaction before it arrives is invisible to it, so inclusion guarantees have to come from somewhere else ([[Rollup Escape Hatches and Forced Inclusion]], [[Fair Ordering]]).

**Questions to ask when a chain says "built in a TEE":**

1. Is it running today, and how would I see that for a specific block?
2. Does it promise secrecy, ordering, or both?
3. Is the source public, and does it rebuild to the attested fingerprint?
4. Who approves new code, and who can swap the contract?
5. Who physically holds the machines?
6. What happens when it goes offline, and is that visible?

## ***Resources***

---

*Start with the Flashtestations spec for the mechanism and "Mind the Gap" for its limits. The TEE.fail paper and Flashbots' reply are best read as a pair.*

- **BuilderNet:** [current overview](https://buildernet.org/docs/architecture) (carries the security-model notice), [launch post](https://buildernet.org/blog/introducing-buildernet) (Nov 18, 2024), [docs change of Sep 29, 2026](https://github.com/BuilderNet/website/pull/105), [Flashbox](https://buildernet.org/docs/flashbox), [forum Q&A on TEE guarantees](https://collective.flashbots.net/t/questions-about-buildernet-block-building-refund-rule-and-tee-guarantees/4934), [bytenoob's architecture deep dive](https://bytenoob.io/2026-02-12-block-builder-buildernet-1.html) (Feb 2026, describes the TEE-era network)
- **Rollup-Boost and Flashtestations:** [Rollup-Boost introduction](https://writings.flashbots.net/introducing-rollup-boost) (Oct 2024), [Unichain launch](https://blog.uniswap.org/rollup-boost-is-live-on-unichain) (May 2025) and [forum thread](https://collective.flashbots.net/t/the-first-l2-tee-block-builder-is-live-on-unichain-mainnet/4917), [Flashtestations spec](https://rollup-boost.flashbots.net/modules/flashtestations.html) and [repository](https://github.com/flashbots/flashtestations), [Beyond Flashtestations](https://collective.flashbots.net/t/beyond-flashtestations/5342), [OpenZeppelin audit](https://www.openzeppelin.com/news/uniswap-flashtestations-audit-1)
- **Espresso:** [TEE with Nitro](https://docs.espressosys.com/network/concepts/rollup/integrating-an-optimistic-rollup/nitro/using-tee-with-nitro), [OP Stack integration](https://docs.espressosys.com/network/concepts/rollup-developers/integrating-an-optimistic-rollup/op-stack-integration), [ZK attestation verification](https://docs.espressosys.com/network/concepts/rollup-developers/integrating-an-optimistic-rollup/zk-attestation-verification), Least Authority audits of the [contracts](https://leastauthority.com/espresso-tee-smart-contracts-final-audit-report/) (Apr 2026) and [derivation changes](https://leastauthority.com/wp-content/uploads/2026/08/Least-Authority-Espresso-Systems-Derivation-Pipeline-Changes-OP-Stack-Final-Audit-Report.pdf) (Aug 2026)
- **BAM:** [Helius explainer](https://www.helius.dev/blog/block-assembly-marketplace-bam) (Aug 2025), [attestations design coverage](https://solanacompass.com/news/jito-publishes-bam-attestations-design-so-validators-can-verify-solana-transaction-ordering) (Sep 2026), [Blockworks Q2 2026 report](https://blockworks.com/api/investor-report/jito-token-holder-report-q2-2026/pdf)
- **History:** [Block building inside SGX](https://writings.flashbots.net/block-building-inside-sgx) (Mar 2023), [First blocks built inside TDX](https://collective.flashbots.net/t/first-blocks-built-inside-tdx/3386) (2024)
- **When hardware fails:** [TEE.fail paper](https://tee.fail/files/paper.pdf), [BuilderNet's response](https://collective.flashbots.net/t/why-tee-fail-is-bullish-for-buildernet-hardening-the-path-to-permissionless-blockbuilding/5349), [Intel's statement](https://intel.com/content/www/us/en/security-center/announcement/intel-security-announcement-2025-10-28-001.html), [Physical integrity, attestation, and the state of permissionless TEEs](https://ethresear.ch/t/physical-integrity-attestation-and-the-state-of-permissionless-tees/24964) (May 2026), [Mind the Gap](https://writings.flashbots.net/mind-the-gap-tee-poc) (Apr 2026)
- **Market data and critique:** [stake.fish, MEV-Boost relays in 2026](https://blog.stake.fish/mev-boost-relays-2026/), [Greenfield, the supply side](https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/), [BuilderNet's Infrastructure Monoculture](https://eigenphi.substack.com/p/guest-post-buildernet-infra-monoculture)
- **Papers:** [Cristiano et al., rollup sequencers with decentrally attested TEEs](https://arxiv.org/html/2511.22317v1); [Zhang et al., Boost+](https://arxiv.org/html/2602.04007); [Liu et al., From PBS to ePBS](https://arxiv.org/pdf/2607.11240)

## ***Related Notes***

---

*The hardware underneath, the markets it sits in, and the other ways to solve the same trust problem.*

- [[Confidential Computing]] — how SGX, TDX and SEV-SNP work, and the running list of attacks on them.
- [[Private Order Flow and Protected Transactions]] — whom you trust when you send a transaction privately, and how refunds work.
- [[Shared Sequencers]] — Espresso's consensus, and why rollups keep their own sequencer.
- [[Blockspace Auctions and Builder Markets]] — the auction these builders compete in, and why it concentrates.
- [[Enshrined Proposer-Builder Separation]] — the economic answer, moving the builder auction into Ethereum.
- [[Fair Ordering]] — what a good order is, and protocol-level ways to get one.
- [[Rollup Escape Hatches and Forced Inclusion]] — the remedy for censorship, which a TEE can't provide.
- [[Based Preconfirmations and Proposer Lookahead]] — fast confirmations backed by stake instead of hardware.
- [[Accountability and BFT Forensics]] — why equivocation leaves evidence and leaks don't.
- [[Hybrid Fault Models]] — consensus protocols built around small trusted components.
- [[Failure Models]] — independence between failures, which shared hardware breaks.
- [[Secure Localization and Position Verification]] — proving where a machine is.
- [[Optimistic Oracles and Challenge Windows]] — systems that only work if someone keeps watching.
- [[Upgradeable Contracts and Admin Keys]] — who can change the list of approved code.
- [[Synchronous Composability Across Rollups]] and [[Proving Markets and Prover Incentives]] — TEEs used as fast provers of state, a different job.
- [[Hardware-Enabled Compute Governance]] — attestation turned on the machine's owner, to check how AI chips are used.
- Planned: [[Encrypted Mempools and Threshold Decryption]] (the cryptographic alternative).
