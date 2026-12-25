---
aliases:
  - Account Abstraction
  - Smart Accounts
  - Smart Contract Wallets
  - ERC-4337
  - UserOperation
  - Bundlers
  - Paymasters
  - ERC-7562
  - EIP-7702
  - EIP-7701
  - EIP-8141
  - Frame Transactions
  - Native Account Abstraction
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - mempool
  - admission-control
  - denial-of-service
  - authentication
status: complete
sources:
  - https://eips.ethereum.org/EIPS/eip-4337
  - https://eips.ethereum.org/EIPS/eip-7562
  - https://eips.ethereum.org/EIPS/eip-7702
  - https://eips.ethereum.org/EIPS/eip-7701
  - https://eips.ethereum.org/EIPS/eip-8141
  - https://eips.ethereum.org/EIPS/eip-8130
  - https://ethereum-magicians.org/t/eip-8141-frame-transaction/27617?page=5
  - https://notes.ethereum.org/@ethpandaops/frames-devnet-0
  - https://ethereum.org/roadmap/hegota/
  - https://cryptobriefing.com/ethereum-eip-8141-hegota-upgrade/
  - https://theblock.co/news/ecosystems/2026-09-15-ethereum-base-account-abstraction-proposals-414775
  - https://blog.ethereum.org/2025/04/23/pectra-mainnet
  - https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement
  - https://www.theblock.co/news/ecosystems/2025-12-31-how-ethereums-protocol-changed-2025-383451
  - https://etherspot.io/blog/erc-4337-shared-mempool-official-launch-on-ethereum-mainnet-arbitrum-and-optimism/
  - https://docs.candide.dev/blog/entrypoint-v09-support/
  - https://osec.io/blog/paymasters-evm
  - https://www.zerodev.app/blogs/erc-4337-final-not-finished
  - https://dune.com/blog/wallet-report-v2
  - https://arxiv.org/html/2512.12174
  - https://arxiv.org/pdf/2610.41153
  - https://arxiv.org/html/2607.05914v1
  - https://ethresear.ch/t/eil-trust-minimized-cross-l2-interop/23437/1
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an Account Is, and What Abstracting It Means|What an Account Is, and What Abstracting It Means]]
    - [[#The Core Tension, Programmable Validation vs a Cheap Mempool|The Core Tension, Programmable Validation vs a Cheap Mempool]]
    - [[#Validate, Then Execute|Validate, Then Execute]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#ERC-4337, the Out-of-Protocol Pipeline|ERC-4337, the Out-of-Protocol Pipeline]]
    - [[#Nonces as Parallel Lanes|Nonces as Parallel Lanes]]
    - [[#ERC-7562, Admission Control for an Alt Mempool|ERC-7562, Admission Control for an Alt Mempool]]
    - [[#Reputation and Stake, Worked|Reputation and Stake, Worked]]
    - [[#Paymasters, Someone Else Pays|Paymasters, Someone Else Pays]]
    - [[#EIP-7702, Code on an Existing Key|EIP-7702, Code on an Existing Key]]
    - [[#Native Account Abstraction, EIP-7701 to EIP-8141|Native Account Abstraction, EIP-7701 to EIP-8141]]
    - [[#One Signature for Many Chains|One Signature for Many Chains]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Account abstraction lets an account's own code decide what a valid transaction is (which signature, who pays gas, what can be batched) instead of the protocol hard-coding "one secp256k1 key, pays in ETH". The hard part is not the wallet; it is keeping a public mempool safe when every node must run untrusted code to decide whether a transaction is even worth relaying.*

- **The distributed-systems problem:** a node that admits a transaction to its mempool is betting it will pay. If validity depends on arbitrary code and shared state, one cheap state change can invalidate thousands of pending transactions after every node has spent CPU simulating them (ERC-7562's "mass invalidation attack"). Every design here is an answer to that.
- **ERC-4337** (Final; created 2021) does it without a fork: users send **UserOperations** to an alternative mempool, **bundlers** pack them into ordinary transactions to a singleton **EntryPoint** contract, which runs a validation loop and then an execution loop. **ERC-7562** restricts what validation code may touch and adds stake plus reputation so bundlers can throttle and ban misbehaving factories and paymasters.
- **EIP-7702** (live since Pectra, May 7, 2025) lets an existing key-controlled account point its code at a contract. It brought smart-account features to existing addresses, and also a new phishing primitive: one study counted 69.88% of 6.68 million valid mainnet delegations (May 2025 to March 2026) as going to "sweeper" contracts ([Li et al.](https://arxiv.org/pdf/2610.41153)); see [[EIP-7702 Delegation Phishing and Wallet Defenses]].
- **Native AA** moves the pipeline into the protocol. EIP-7701 was withdrawn as "Superseded by EIP-8141"; **EIP-8141 Frame Transactions** (type `0x06`, up to 64 frames, a new `APPROVE` opcode) is scheduled for the Hegotá fork and is its headliner.
- **As of December 19, 2026:** ERC-4337 counts about 1.22 billion UserOperations and about 62.9 million accounts by mid-2026, with roughly 90 to 99% of monthly volume gas-sponsored ([ZeroDev, Aug 2026](https://www.zerodev.app/blogs/erc-4337-final-not-finished)); Hegotá is "In planning", with the EF favouring Q1 2027 and ethereum.org's status box saying Q2 2027 ([ethereum.org](https://ethereum.org/roadmap/hegota/)); Base's competing EIP-8130 means wallets may face two native formats.

## ***The Problem***

---

*On Ethereum before account abstraction, the rules for "who may spend from this account" were fixed in the protocol. Changing them is easy for a wallet; the cost lands on the peer-to-peer network that has to decide, cheaply and before inclusion, which transactions are valid and will pay.*

A plain Ethereum account (an EOA, externally owned account) is a secp256k1 key. Every transaction must be signed by that key, carry a sequential nonce, and pay gas in ETH from the same account. That's simple for nodes: checking validity is one signature recovery, one nonce comparison and one balance read. It is rigid for users: no passkeys, no multisig or social recovery at the protocol level, no paying gas in a stablecoin, no batching "approve then swap", and no way to move to a [[Hash-Based One-Time and Few-Time Signatures|post-quantum signature]] without a hard fork.

A smart-contract wallet fixes the rigidity, but on its own it can't start a transaction: some EOA has to send one into it and pay gas. Before ERC-4337, wallets ran their own relayers, which are centralized, can censor, and each speak a different API.

Making validation programmable runs straight into a mempool problem. An Ethereum node relays a pending transaction only if it is likely to be included and pay. With a fixed validity rule that check is cheap and its result changes only when that one account's nonce or balance changes. With programmable validity:

1. **Validation costs real work,** and if it later fails, nobody pays for it. A node that runs 500,000 gas of someone's verification code for free is a [[Rate Limiting|rate-limiting]] and [[Database Admission Control|admission-control]] problem.
2. **Validity can depend on shared state.** If 1,000 pending operations all check the same oracle slot, one write to that slot invalidates all 1,000 at once. The network did the simulation work and no one pays.
3. **Validity can depend on the environment** (block number, timestamp, coinbase), so a node's simulation can pass and the real inclusion fail.

The engineering question is how much programmability you can allow while every node's admission check stays cheap, local and stable until inclusion.

## ***Foundations***

---

*Three ideas carry everything that follows: an account is a validity rule plus storage, programmable validity has to be fenced off from shared mutable state, and validation must be separated from execution so a node knows a transaction will pay before running the expensive part.*

### What an Account Is, and What Abstracting It Means

| Concern | EOA (fixed) | Abstracted account |
|---|---|---|
| Who may authorize | One secp256k1 key | Any check the account's code runs: multisig, passkey (P-256), session keys, post-quantum signatures |
| Replay protection | One sequential nonce | Code-defined; ERC-4337 uses a 2-D nonce (key, sequence) |
| Who pays gas | The sender, in ETH | The sender, or a **paymaster** that agrees to pay |
| What one transaction can do | One call | A batch of calls, possibly atomic |
| Upgrading the rule | Impossible without a new address | Change the account's code or configuration |

"Abstraction" means the protocol stops knowing what a valid signature is and asks the account. In database terms, the account becomes a stored procedure that both authorizes and executes its own writes.

### The Core Tension, Programmable Validation vs a Cheap Mempool

ERC-7562 states the goal plainly: the rules exist to "protect Account Abstraction nodes from denial-of-service attacks through unpaid computation", and so that "a single storage modification cannot invalidate a large number of mempool" UserOps ([ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)). The fix has the same shape as a lock-free index's read set or a cache key's dependency set: each pending operation's validity may depend only on state that is **associated with that operation's own sender**, so that a write can invalidate at most the operations of the writer.

$$\text{deps}(op_i) \subseteq \text{state}(\text{sender}_i) \;\Rightarrow\; \bigl|\{\, j : \text{write}(s) \text{ invalidates } op_j \,\}\bigr| \le |\text{ops pending for the owner of } s|$$

In plain English: if each operation's validation only reads its own account's storage, then any single write can only knock out operations from that same account, and ERC-7562 caps that at `SAME_SENDER_MEMPOOL_COUNT` = 4 pending per sender.

*Worked example.* 1,000 UserOps from 1,000 accounts each check a shared price feed `P` in validation. Without the rule, the feed's owner writes `P` once, in one cheap transaction, and all 1,000 fail; each node that simulated them wasted up to 1,000 × `MAX_VERIFICATION_GAS` (500,000) = 500 million gas of computation. With the rule, reading `P` is forbidden unless the entity reading it is **staked**, so the 1,000 ops are rejected at admission, or the staked entity that caused the invalidation loses reputation and is throttled (below).

The exception is staked entities. Stake doesn't prevent the attack; it makes the attacker identifiable and expensive to recycle, the same move as [[Restaking and Shared Security|stake backing a service]].

### Validate, Then Execute

ERC-4337's rationale is DoS protection: a block builder "must know fees will be paid" without executing the whole operation, or an attacker could submit operations that revert late after long execution ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)). So every design here splits a transaction into:

- **Validation**, short, gas-capped, restricted in what it may read, and ending with an explicit "I authorize this and someone will pay".
- **Execution**, unrestricted, paid for by whoever validation committed.

This is optimistic admission with a bounded pre-check, the pattern behind [[Database Admission Control]]: bound the work you do before you know the request will pay, and push the open-ended work after the commitment. EIP-8141 keeps the split and even names it: a `VERIFY` frame "identifies as transaction validation" and runs as a static call ([EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)).

## ***How We Got Here***

---

*Account abstraction was tried as a protocol change for years, shipped instead as an out-of-protocol contract and mempool in 2023, was patched onto existing accounts by EIP-7702 in 2025, and in 2026 came back as a protocol change, EIP-8141, now scheduled for Hegotá.*

```mermaid
timeline
    title Ethereum account abstraction
    2021 : ERC-4337 created (Sep 29)
    2024 : EIP-7701 native AA created (May 1)
         : EIP-7702 created (May 7)
         : ERC-4337 shared mempool on mainnet, Arbitrum, Optimism (Nov 12)
    2025 : Pectra activates EIP-7702 (May 7)
         : Base's EIP-8130 Keystore created (Oct 14)
         : Fusaka adds the P-256 precompile, EIP-7951 (Dec 3)
    2026 : EIP-8141 Frame Transaction created (Jan 29)
         : EntryPoint v0.9 support (Feb)
         : EIP-8141 scheduled for Hegota (Aug 27)
         : Ethereum and Base AA alignment ends (Sep)
         : frames-devnet-0 (Sep 24)
         : EIP-8141 leads Hegota scope (by Dec)
```

- **2021, ERC-4337.** Created 2021-09-29 by Vitalik Buterin, Yoav Weiss, Dror Tirosh and others as "account abstraction without consensus-layer protocol changes, instead relying on higher-layer infrastructure" ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)). It is now marked Final.
- **2024, two protocol designs.** EIP-7701 (May 1) proposed a native AA transaction with validation, execution and post-op "roles" and an `ACCEPT_ROLE` opcode ([EIP-7701](https://eips.ethereum.org/EIPS/eip-7701)); EIP-7702 (May 7) took the smaller step of letting an EOA set code ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). On November 12, 2024 the ERC-4337 **shared mempool** went live on Ethereum, Arbitrum and Optimism, so a UserOp validated by one bundler is shared with peers and "if one bundler can't process the operation, another bundler on the network can take it over", launched with "training wheels" ([Etherspot](https://etherspot.io/blog/erc-4337-shared-mempool-official-launch-on-ethereum-mainnet-arbitrum-and-optimism/)).
- **May 7, 2025, Pectra.** Activated at epoch 364032 (10:05:11 UTC) with EIP-7702, which the EF called "a major step toward widespread account abstraction" ([EF blog](https://blog.ethereum.org/2025/04/23/pectra-mainnet)). More than 11,000 authorizations were created in the first week ([The Block](https://www.theblock.co/news/ecosystems/2025-12-31-how-ethereums-protocol-changed-2025-383451)).
- **Dec 3, 2025, Fusaka.** Added EIP-7951, a secp256r1 (P-256) precompile, for Secure Enclave, Android Keystore and FIDO2/WebAuthn signers ([EF blog](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)). ERC-7562 lets validation call it (`P256VERIFY`), which makes passkey wallets cheap.
- **2026, native AA returns.** EIP-8141 (created January 29, 2026) generalizes EIP-7701 into frames; EIP-7701 is now withdrawn, "Superseded by EIP-8141". Core developers moved it from Considered to Scheduled for Inclusion on the ACDE call of August 27, 2026 ([Crypto Briefing](https://cryptobriefing.com/ethereum-eip-8141-hegota-upgrade/)). Ethereum and Base stopped trying to align EIP-8141 with Base's EIP-8130 in September; Derek Chiang said the split puts "the burden on wallets to deal with the fragmentation that ensues" ([The Block](https://theblock.co/news/ecosystems/2026-09-15-ethereum-base-account-abstraction-proposals-414775)). The first frames devnet launched September 24, 2026 with geth, Nethermind and reth ([ethPandaOps](https://notes.ethereum.org/@ethpandaops/frames-devnet-0)).

## ***How It Works***

---

*ERC-4337 is the reference design, so most of the mechanics are its; ERC-7562 is its admission policy; paymasters and EIP-7702 are the two features that changed the threat model; EIP-8141 moves the same split into the protocol.*

### ERC-4337, the Out-of-Protocol Pipeline

```mermaid
sequenceDiagram
    participant W as Wallet
    participant B1 as Bundler 1
    participant B2 as Bundler 2 (peer)
    participant EP as EntryPoint (singleton)
    participant A as Account contract
    participant P as Paymaster
    W->>B1: eth_sendUserOperation(UserOp)
    B1->>B1: simulate validation only, check ERC-7562 rules
    B1-->>B2: gossip UserOp (shared mempool)
    B1->>EP: handleOps([op1..opN], beneficiary) as a normal tx
    loop verification loop, every op
        EP->>A: deploy via factory if initCode, then validateUserOp
        EP->>P: validatePaymasterUserOp (if paymaster)
    end
    loop execution loop, every op
        EP->>A: call with callData
        EP->>P: postOp (if context returned)
    end
    EP->>B1: pay collected fees to beneficiary
```

A **UserOperation** carries `sender`, `nonce`, `initCode`, `callData`, packed gas limits (`verificationGasLimit` and `callGasLimit`), `preVerificationGas`, packed fees, `paymasterAndData` and `signature` ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)). The pieces:

- **EntryPoint.** One audited contract per version that every bundler calls. `handleOps` first runs the **verification loop** over every op (deploy if needed, compute the maximum fee, call `validateUserOp`, check the deposit covers it), then the **execution loop**. Because all validations run before any execution, one op's execution can't invalidate a later op's already-checked validation inside the same bundle. The spec: "only after validation is successful and the `UserOperation` can pay, the execution is done and only done once."
- **validationData.** `validateUserOp` returns a packed value: 0 for valid, 1 for signature failure, or an aggregator address; plus `validUntil` and `validAfter`. Accounts return a time window instead of reading `TIMESTAMP`, which is banned in validation; the bundler checks the window itself. Since v0.9, setting the high bit switches the window to block numbers ([Candide](https://docs.candide.dev/blog/entrypoint-v09-support/)).
- **Factories.** `initCode` is a factory address plus calldata; factories should use CREATE2 so the account address is known before deployment, and a factory that touches global state must be staked.
- **Aggregators** let many ops share one signature check (for example BLS), relevant to [[Post-Quantum Signature Aggregation]]; the spec leaves their design out of scope.
- **Unused gas penalty.** 10% of unused `callGasLimit` (and paymaster post-op limit) is charged when the unused amount is at least 40,000 gas, so users can't reserve block space they don't use. *Example:* `callGasLimit` 500,000, used 120,000: unused 380,000 ≥ 40,000, so the op pays for an extra 38,000 gas.
- **Bundlers** simulate validation with tracing, enforce ERC-7562, and before submitting "should also simulate the whole bundle", because a malicious staked entity can detect simulation and behave differently on chain ([ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)).

### Nonces as Parallel Lanes

The 256-bit nonce is a 192-bit **key** and a 64-bit **sequence**; each key has its own monotonically increasing sequence, and a new key starts at 0 ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)).

$$\text{nonce} = (\text{key} \ll 64)\;|\;\text{seq}, \qquad \text{accept}(op) \iff \text{seq} = \text{next}[\text{sender}][\text{key}]$$

In plain English: each key is an independent ordered lane. *Example:* a wallet has a session key for a game on lane 7 (next seq 41) and the owner's admin actions on lane 0 (next seq 3). Op (7, 41) and op (0, 3) can both be pending and included in either order; a second op (7, 41) is a replay and fails. This is per-stream sequence numbering, the same trick used for [[Idempotency and Exactly-Once Effects|exactly-once delivery]] over independent streams, and it is what lets EIP-7702 accounts and cross-chain flows run several operations in flight without a global order. v0.9 also ignores `initCode` once the account exists, which makes these lanes usable from the first op ([Candide](https://docs.candide.dev/blog/entrypoint-v09-support/)).

### ERC-7562, Admission Control for an Alt Mempool

ERC-7562's rules apply only to validation, and a violation means the op is dropped and excluded from bundles ([ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)):

| Rule family | What it says | Why |
|---|---|---|
| **Banned opcodes** | `ORIGIN`, `GASPRICE`, `BLOCKHASH`, `COINBASE`, `TIMESTAMP`, `NUMBER`, `PREVRANDAO`, `GASLIMIT`, `BASEFEE`, blob opcodes, `SELFDESTRUCT`, `INVALID`; `CREATE` only for sender creation; `GAS` only right before a `*CALL`; `BALANCE` only for staked entities | Simulation must give the same answer at inclusion time |
| **Storage** | The account's own storage, plus slots "associated" with the sender in other contracts; staked factories and paymasters get more | One write invalidates only its writer's ops |
| **Calls** | No value transfer except to the EntryPoint, no calls to code-less addresses, only listed precompiles (`0x1` to `0x11` and `P256VERIFY`) | Keep the read set bounded and known |
| **Gas and size** | `MAX_VERIFICATION_GAS` 500,000; `MAX_USEROP_SIZE` 8,192 bytes; out-of-gas reverts forbidden | Bound per-op admission cost |
| **Pending limits** | 4 ops per sender, 10 per unstaked entity | Bound how many ops one write can invalidate |
| **Revalidation** | Validate on mempool entry and again before bundling | Catch ops invalidated in between |
| **EIP-7702** | One authorization tuple per op; a delegated account may only be the sender; multiple pending ops from one sender must share one delegate | Stop one re-delegation from invalidating others' ops |

**Alt mempools** are opt-in relaxed rule sets identified by a "topic", conventionally the IPFS hash of a YAML document describing the rules; an op is checked against them only if it breaks a canonical rule, and each alt mempool keeps its own reputation counters. This is how the network can trial a new paymaster pattern without everyone accepting its risk.

The shared mempool itself is peer-to-peer relay among bundlers, a [[Gossip and Membership|gossip]] problem (compare [[Gossipsub and Its Successors]], the pub/sub layer Ethereum's own network uses); its trade-offs are those of any transaction relay, covered in the planned [[Transaction Relay and Mempool Sync]].

### Reputation and Stake, Worked

Each bundler keeps two counters per entity (factory, paymaster, aggregator): `opsSeen`, valid unique ops referencing it that it received, and `opsIncluded`, those that actually landed on chain. Both decay hourly by a factor of 23/24 ([ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)).

$$\text{max\_seen} = \left\lfloor \frac{\text{opsSeen}}{10} \right\rfloor, \quad \text{THROTTLED if max\_seen} > \text{opsIncluded} + 10, \quad \text{BANNED if max\_seen} > \text{opsIncluded} + 50$$

In plain English: an entity is expected to get at least about one in ten of its ops included. Fall below that by a slack of 10 and you are throttled (at most 4 ops in the mempool, 4 per bundle, 10 blocks of residency); by 50 and you are banned, with `opsSeen` set to 10,000 so the ban sticks.

*Worked example (one bundler, one paymaster):*

| Hour | opsSeen | opsIncluded | max_seen | State |
|---|---|---|---|---|
| 1 | 200 | 25 | 20 | OK (20 ≤ 35) |
| 2 | 600 | 30 | 60 | THROTTLED (60 > 40; a ban needs more than 80) |
| 3 | 1,000 | 35 | 100 | BANNED (100 > 85) |

What happened in hour 2: the paymaster's validation started reading a slot it later flipped, so many ops it had approved failed revalidation and never landed. The bundler noticed purely from local counters, with no global coordination, the way a client-side circuit breaker trips on its own error rate. After a ban, decay alone takes a long time: (23/24)^96 ≈ 0.017, so four days of decay leaves under 2% of a count (my arithmetic).

**Stake** (`MIN_STAKE_VALUE`, recommended about \$1,000 in the native token; `MIN_UNSTAKE_DELAY` one day) is locked, and the rules here never slash it. It buys the right to touch more state and makes each banned identity cost a locked deposit, so an attacker can't rotate through fresh paymasters for free. Bundlers attribute a failure to "the last entity the EntryPoint called before the revert", and ban that factory or paymaster, or the sender if the sender is staked ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)).

### Paymasters, Someone Else Pays

A paymaster is a contract with an EntryPoint deposit that agrees, in `validatePaymasterUserOp`, to pay for an op, and may run `postOp` afterwards with the actual cost ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)). This is how apps sponsor gas and how users pay in ERC-20 tokens. It is also a [[Distributed Transactions|two-phase commitment]] where only the first phase is guarded:

- **The paymaster commits in validation and collects later at its peril.** If `postOp` fails, the EntryPoint still pays the bundler from the paymaster's deposit. OtterSec showed that a token paymaster that charges in `postOp` can be drained: a bundler approves the token during simulation and revokes the allowance before submission, so every charge fails. Their rule: "Always collect full payment during validation, not after execution" ([OtterSec, Dec 2025](https://osec.io/blog/paymasters-evm)).
- **The unused gas penalty is charged to the paymaster.** OtterSec's second finding: a paymaster that prefunds only the requested gas limit, without the 10% penalty, can be bled by users who inflate limits.
- **Signatures and timing.** EntryPoint v0.9 (supported by Candide from February 26, 2026) added a `paymasterSignature` field that can be attached after the user signs, so the wallet doesn't wait on the paymaster service before showing the confirmation ([Candide](https://docs.candide.dev/blog/entrypoint-v09-support/)). Before that, paymaster data was inside what the user signed, which is the mismatch a 2026 EIL prototype hit ("paymaster-related data can differ after signing") and worked around by stripping a trailer before hashing ([Lee, Huang and Tsai](https://arxiv.org/html/2607.05914v1)).

Who runs paymasters, how they price sponsorship and how they get drained in practice is in [[Bundler and Paymaster Markets]]. Paymasters are central to [[Intent-Based Interop and Solvers#EIL, Atomic Swaps Inside the Wallet|EIL]], where the `CrossChainPaymaster` is where liquidity providers deposit funds and vouchers are checked.

### EIP-7702, Code on an Existing Key

EIP-7702 adds transaction type `0x04` with an **authorization list**; each tuple `[chain_id, address, nonce, y_parity, r, s]` is the EOA's signature over `keccak(0x05 || rlp([chain_id, address, nonce]))`, and processing it writes the **delegation indicator** `0xef0100 || address` into the EOA's code ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). From then on, calls to the EOA run the delegate's code against the EOA's own storage and balance. Points that matter for a distributed system:

- **The key still exists.** Unlike a smart account deployed fresh, a 7702 account can still sign ordinary transactions, so any rule the delegate enforces (spending limits, recovery) can be bypassed by the original key. 7702 adds features; it doesn't remove the old trust root.
- **Chain ID 0 means every chain.** "When universal deployment is preferred, simply set chain ID to 0." One signature then delegates the same address on every EVM chain, which is convenient and is also a cross-chain replay vector ([Qi et al.](https://arxiv.org/html/2512.12174)).
- **Mempool invalidation returns.** Once delegated, anyone can call the account's code, so "it becomes possible to cause transactions from other accounts to become stale", and a nonce can rise more than once per transaction. The EIP recommends clients not accept "more than one pending transaction" for a delegated EOA ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). This is the same invalidation fence as ERC-7562, applied to the base mempool.
- **No initcode.** Delegation sets code but not storage, so an account's setup call can be front-run unless it verifies the EOA's signature; and re-delegating to a different contract can collide with old storage, which is why the EIP suggests ERC-7201 namespaced storage.
- **ERC-4337 integration.** A UserOp can carry an `eip7702Auth` tuple and mark `initCode` with the factory value `0x7702`; the bundler puts the tuple in a type-4 transaction ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)).

**The phishing record.** One signature now hands over "unconditional and persistent execution control over the account", and ERC-4337 lets an attacker trigger the delegated code remotely and repeatedly ([Qi et al., Dec 2025](https://arxiv.org/html/2512.12174)). Li et al. measured May 1, 2025 to March 1, 2026: 6,922,781 delegations detected, 6,680,498 of them valid, of which 4,668,209 (69.88% of valid) went to sweeper contracts that forward any incoming ETH to an attacker; 607,694 accounts delegated to sweepers. Yet the measured haul was small: 20,443 attack transactions from 508 sweepers against 5,745 victims netted 122.98 ETH, against 48.14 ETH spent on delegation fees ([Li et al.](https://arxiv.org/pdf/2610.41153)). The paper names leaked private keys as the primary vector: sweepers are pointed mostly at keys that were already compromised, waiting for anyone to send them ETH. The attack, its economics and the wallet-side defences are in [[EIP-7702 Delegation Phishing and Wallet Defenses]].

### Native Account Abstraction, EIP-7701 to EIP-8141

EIP-8141 makes a transaction (type `0x06`) a list of up to `MAX_FRAMES` = 64 **frames**, each `[mode, flags, target, limits, value, data]` ([EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)):

| Mode | Runs as | Purpose |
|---|---|---|
| `DEFAULT` (0) | The protocol `ENTRY_POINT` | Deploy an account, other system steps |
| `VERIFY` (1) | A static call | Validation; may call `APPROVE` |
| `SENDER` (2) | `tx.sender` | The user's actions; require `sender_approved` |
| `PROOF` (3) | A verifier at `target` | Prove a claim |

The new `APPROVE` opcode (`0xaa`) ends a `VERIFY` frame and sets scopes: `APPROVE_EXECUTION` ("the sender contract approves future frames calling on its behalf", only when the target is the sender), `APPROVE_PAYMENT` ("the contract approves paying the total gas cost"), or both. The transaction is invalid if no frame ever sets a payer.

```mermaid
flowchart LR
    F1["VERIFY frame<br/>target = sender<br/>checks passkey sig<br/>APPROVE(EXECUTION)"] --> F2["VERIFY frame<br/>target = paymaster<br/>APPROVE(PAYMENT)"]
    F2 --> F3["SENDER frame<br/>approve USDC"]
    F3 --> F4["SENDER frame<br/>swap<br/>(atomic batch with F3)"]
```

In this example the user's account validates itself, a paymaster agrees to pay, and two user calls run as an atomic batch (`ATOMIC_BATCH_FLAG`: "All frames in a batch must succeed, or all of them revert"). What ERC-4337 did with a contract, a bundler and a side mempool, the protocol now does with a transaction format and an opcode.

The mempool problem doesn't go away; it moves into the client. The public mempool accepts only four recognized **validation prefixes** (self relay, deploy plus self-verify, canonical paymaster, canonical paymaster with deploy); validation may read the sender's nonce, code and storage and a **canonical** paymaster's tracked balance, and "Any dependency on third-party mutable state outside these categories must result in rejection by the public mempool". `MAX_VERIFY_GAS` is 100,000, a fifth of ERC-7562's 500,000, and a non-canonical paymaster may back at most one pending transaction ([EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)). Canonical paymasters (matching published bytecode templates) are what make balance tracking possible: the node knows exactly which writes can lower the balance. The motivation also names a "native off-ramp" from elliptic-curve keys to post-quantum signatures, with a provisional `leanSPHINCS` verifier for the devnet; see [[Hash-Based One-Time and Few-Time Signatures]].

**Base's alternative.** EIP-8130 (Chris Hunter, created October 14, 2025) avoids running wallet code in mempool validation altogether: an onchain **Keystore** records each account's actors, each bound to an authenticator and a scope bitmask (`OPERATOR`, `SELF_PAYER`, `SPONSOR_PAYER`, ...), and nodes accept a **canonical authenticator set** (secp256k1, P-256, passkey, delegate) at fixed cost. For canonical authenticators a validated transaction is invalidated only by actor changes, nonce use or payer balance changes ([EIP-8130](https://eips.ethereum.org/EIPS/eip-8130)). It is the declarative end of the same trade-off: less programmable, easier to bound.

### One Signature for Many Chains

A multichain action needs one UserOp per chain, but users shouldn't sign N times. EIL's answer is to sign a Merkle root over all of them; "each chain checks its UserOp, a Merkle branch and the root signature" ([EIL proposal](https://ethresear.ch/t/eil-trust-minimized-cross-l2-interop/23437/1); mechanics in [[Intent-Based Interop and Solvers#EIL, Atomic Swaps Inside the Wallet|Intent-Based Interop]]). This is an [[Authenticated Data Structures|authenticated data structure]] used as a batch signature:

$$r = \text{MerkleRoot}(h_1,\dots,h_n), \quad h_c = H(op_c), \qquad \text{valid on chain } c \iff \text{Verify}(pk, r, \sigma) \;\wedge\; \text{MerkleVerify}(r, h_c, \pi_c)$$

In plain English: the user signs one 32-byte root; each chain gets its own op plus a short proof that the op is a leaf under that root.

*Worked example, three chains.* Ops for Arbitrum, Base and OP hash to $h_A, h_B, h_O$; pad to four leaves with a zero leaf. Then $r = H(H(h_A \| h_B) \,\|\, H(h_O \| 0))$. The Base op ships with branch $\pi_B = [h_A,\; H(h_O \| 0)]$: Base recomputes $H(h_A \| h_B)$, then $H(\cdot \| H(h_O\|0))$, compares to $r$, and checks $\sigma$ over $r$ once. Two hashes and one signature check per chain, whatever $n$ is up to 4; $\lceil \log_2 n \rceil$ hashes in general. Each chain still applies its own nonce lane, so replaying Base's op on Base fails, and the Arbitrum leaf is useless on Base because its hash covers its own chain's fields.

What one signature does not give is atomicity: each chain includes or rejects its op independently, which is why EIL needs vouchers and an L1 dispute path. The 2026 EIL prototype "intentionally skipped" this aggregation path and signed per chain, listing one-signature authorization as remaining work ([Lee, Huang and Tsai](https://arxiv.org/html/2607.05914v1)).

### The Designs Side by Side

| | ERC-4337 | EIP-7702 | EIP-8141 | EIP-8130 |
|---|---|---|---|---|
| Layer | Contract plus side mempool | Protocol, on existing EOAs | Protocol, new tx type | Protocol, Keystore plus tx type |
| Status (Dec 2026) | Final, in production | Live since May 2025 | Scheduled for Hegotá; devnets | Draft (Base) |
| Validation logic | Arbitrary, fenced by ERC-7562 | Old key or delegate code | Arbitrary in `VERIFY` frames, fenced by mempool prefixes | Declarative actors and canonical authenticators |
| Who relays | Bundlers | Normal tx relay | Normal tx relay | Normal tx relay |
| Gas sponsorship | Paymaster contracts | Via 4337 or relayers | `APPROVE_PAYMENT` frames | `SPONSOR_PAYER` actors |
| Extra trust | EntryPoint code, bundler set | The old key, the delegate | Client mempool policy | Keystore and authenticator set |
| Old key retired? | Yes (new address) | No | Possible (key rotation) | Yes (actor set) |

## ***Where It Is Now***

---

*As of December 19, 2026: ERC-4337 is final and heavily used but concentrated and mostly sponsored; EIP-7702 is live and widely abused for sweeping; native AA (EIP-8141) leads the Hegotá fork expected in 2027; Base is pursuing its own native design.*

- **ERC-4337 usage.** By mid-2026, about 1.22 billion UserOperations and about 62.9 million accounts that executed at least one (not necessarily distinct people). Sponsored ops made up roughly 90 to 99% of monthly volume over the prior year; the paymaster share of sponsored volume fell from about 97% toward one-third, with ops carrying zero gas-price fields over half of sponsored volume. World Chain had about two-thirds of observed UserOps and Base about a fifth ([ZeroDev, Aug 12, 2026](https://www.zerodev.app/blogs/erc-4337-final-not-finished)). ZeroDev calls the permissionless infrastructure result "mixed", with traffic "concentrated around a relatively small number of operators and deployments", and finds little evidence that established EOA users moved their main wallets.
- **Account creation peaked in 2024.** Weekly ERC-4337 deployments topped 1 million in July 2024 and were about 120,000 by Dune's 2025 wallet report; Base then had about 66% of UserOps ([Dune](https://dune.com/blog/wallet-report-v2)).
- **EntryPoint versions.** v0.8 already served EIP-7702 accounts (Candide's `Simple7702Account`); v0.9 (2026) added `paymasterSignature`, block-number validity windows and ignoring `initCode` for existing accounts, and is backward compatible with v0.8 ([Candide](https://docs.candide.dev/blog/entrypoint-v09-support/)).
- **EIP-7702.** About 1.85 million EOAs had executed delegations by late February 2026, and most delegations by count went to sweepers ([Li et al.](https://arxiv.org/pdf/2610.41153)).
- **EIP-8141.** Scheduled for inclusion since August 27, 2026, and listed by ethereum.org (updated December 17, 2026) as the first of four changes scheduled for Hegotá, which is "In planning". The EF said on December 8 it "favors targeting the first quarter of 2027" for mainnet, while the page's status box shows "Q2 2027 · Date not yet confirmed"; the consensus-layer headliner FOCIL was declined on December 10 ([ethereum.org](https://ethereum.org/roadmap/hegota/)). frames-devnet-0 started September 24, 2026; at that time JSON-RPC support for type `0x06` and the canonical paymaster bytecode PR were still open ([ethPandaOps](https://notes.ethereum.org/@ethpandaops/frames-devnet-0)). EIP-7701 is withdrawn.
- **Two native designs.** Ethereum and Base ended their alignment effort in September 2026, describing Ethereum's priorities as censorship resistance, privacy and security and Base's as scale, customization and compliance ([The Block](https://theblock.co/news/ecosystems/2026-09-15-ethereum-base-account-abstraction-proposals-414775)). I found no Base mainnet date for EIP-8130.
- **Cross-chain.** EIL builds on ERC-4337, and yoavw said (November 2025) it would move to EIP-7701 native AA, which has since been superseded by EIP-8141; it had no mainnet launch I could find (see [[Intent-Based Interop and Solvers]]).

## ***Trade-offs & Open Problems***

---

*Every design trades programmability against the cost and stability of mempool admission, and moving AA into the protocol shifts the policy problem into clients rather than solving it. The other open problems are concentration, the persistent old key, and fragmentation across chains and standards.*

- **Programmability vs admission cost.** ERC-7562 allows 500,000 gas of fenced validation; EIP-8141's public mempool allows 100,000 and four fixed prefixes; EIP-8130 allows only canonical authenticators. Anything outside goes to private or alt mempools, which recentralizes inclusion. A March 2026 comment on EIP-8141: "Pushing complexity to the mempool is one of the most off-putting things about the spec as it stands"; frangio replied that mempool rules can change without a hard fork ([Magicians](https://ethereum-magicians.org/t/eip-8141-frame-transaction/27617?page=5)). That flexibility is also the risk: safety depends on every client implementing the same policy.
- **Validation vs reality.** Bundlers simulate, then submit; a staked entity can detect simulation and act differently on chain, so ERC-7562 needs whole-bundle simulation and reputation as a backstop. This is the classic time-of-check vs time-of-use gap, bounded rather than closed. Wallets face the same gap with dapp contracts and no opcode rules to lean on (see [[Transaction Simulation for Wallet Security]]).
- **Sponsorship is a trust and DoS surface.** Paymasters that settle after execution can be drained; ERC-20 paymasters need prices and atomic token transfers (an EIP-8141 thread asks for "atomic frame groups" for this). With 90%+ of volume sponsored, the paymaster set is effectively an admission gate.
- **Concentration.** A permissionless bundler market with a shared mempool exists, but production traffic sits with few operators and chains (measured in [[Bundler and Paymaster Markets#Who Actually Bundles, Measured|Bundler and Paymaster Markets]]). Whether bundler-run liquidity providers concentrate cross-chain fills is an open EIL question too.
- **7702's persistent key and persistent delegation.** Users can't retire the old key, and a single malicious signature persists until revoked; chain-ID-0 authorizations spread it across chains. Wallet UIs, not the protocol, carry the defence ([[EIP-7702 Delegation Phishing and Wallet Defenses]]).
- **Fragmentation.** Four live or planned formats (ERC-4337 versions, 7702, 8141, 8130) mean wallets and bundlers support several validation paths. shemnon warned in March 2026 that 8141 is becoming a "kitchen sink" EIP.
- **Atomicity across chains.** One signature can authorize N chains, but inclusion is per chain. Cross-chain atomic execution needs [[Synchronous Composability Across Rollups]] or an escrow design like [[Intent-Based Interop and Solvers|intents]].
- **Post-quantum migration** is the long-term reason for native AA: frames let an account change its signature scheme without a new address, but hash-based signatures are large and slow to verify, which presses directly on `MAX_VERIFY_GAS` (see [[Post-Quantum Signature Aggregation]]).

## ***Resources***

---

*Specs first, then the dated status pages, then the security and measurement work.*

**Specifications**
- [ERC-4337: Account Abstraction Using Alt Mempool](https://eips.ethereum.org/EIPS/eip-4337)
- [ERC-7562: Account Abstraction Validation Scope Rules](https://eips.ethereum.org/EIPS/eip-7562)
- [EIP-7702: Set Code for EOAs](https://eips.ethereum.org/EIPS/eip-7702)
- [EIP-7701: Native Account Abstraction (withdrawn)](https://eips.ethereum.org/EIPS/eip-7701)
- [EIP-8141: Frame Transaction](https://eips.ethereum.org/EIPS/eip-8141) and its [Magicians thread](https://ethereum-magicians.org/t/eip-8141-frame-transaction/27617?page=5)
- [EIP-8130: Keystore Accounts](https://eips.ethereum.org/EIPS/eip-8130)

**Status and history**
- [ethereum.org, Hegotá roadmap page](https://ethereum.org/roadmap/hegota/) (updated Dec 17, 2026)
- [ethPandaOps, frames-devnet-0](https://notes.ethereum.org/@ethpandaops/frames-devnet-0)
- [Crypto Briefing, EIP-8141 scheduled for Hegotá](https://cryptobriefing.com/ethereum-eip-8141-hegota-upgrade/) (Aug 29, 2026)
- [The Block, Ethereum and Base end AA alignment](https://theblock.co/news/ecosystems/2026-09-15-ethereum-base-account-abstraction-proposals-414775) (Sep 15, 2026)
- [EF, Pectra mainnet announcement](https://blog.ethereum.org/2025/04/23/pectra-mainnet); [EF, Fusaka mainnet announcement](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement)
- [The Block, How Ethereum's protocol changed in 2025](https://www.theblock.co/news/ecosystems/2025-12-31-how-ethereums-protocol-changed-2025-383451)
- [Etherspot, ERC-4337 shared mempool launch](https://etherspot.io/blog/erc-4337-shared-mempool-official-launch-on-ethereum-mainnet-arbitrum-and-optimism/) (Nov 12, 2024)
- [Candide, EntryPoint v0.9 support](https://docs.candide.dev/blog/entrypoint-v09-support/) (Feb 26, 2026)

**Security and measurement**
- [OtterSec, ERC-4337 paymasters: better UX, hidden risks](https://osec.io/blog/paymasters-evm) (Dec 2, 2025)
- [Qi, Wang, Li, Zhu and Chen, EIP-7702 Phishing Attack](https://arxiv.org/html/2512.12174) (Dec 2025)
- [Li et al., Who Swept My ETH? EIP-7702-Based Ether Redirection Attacks](https://arxiv.org/pdf/2610.41153) (data May 2025 to Mar 2026)
- [ZeroDev, ERC-4337: Final, Not Finished](https://www.zerodev.app/blogs/erc-4337-final-not-finished) (Aug 12, 2026; BundleBear data)
- [Dune, Wallet Report v2](https://dune.com/blog/wallet-report-v2) (2025)
- [Lee, Huang and Tsai, Reproducible Validation of Voucher-Based L2 Interoperability](https://arxiv.org/html/2607.05914v1) (2026)
- [EIL proposal, ethresear.ch](https://ethresear.ch/t/eil-trust-minimized-cross-l2-interop/23437/1)

## ***Related Notes***

---

*The cross-chain notes that build on smart accounts, the admission-control and gossip notes behind the mempool rules, and the signature notes behind passkeys and post-quantum migration.*

- [[Intent-Based Interop and Solvers]] — EIL's vouchers and CrossChainPaymaster run on ERC-4337 accounts.
- [[Synchronous Composability Across Rollups]] — uses EIP-7702 delegation for L2-to-L1 calls; the atomic alternative to multichain signatures.
- [[Approval and Permit Phishing]] — the standing token approvals that atomic approve-and-spend batches can replace.
- [[EIP-7702 Delegation Phishing and Wallet Defenses]] — sweeper contracts, chain-ID-0 replay, the revocation race and wallet-side defences.
- [[Upgradeable Contracts and Admin Keys]] — many smart accounts sit behind a proxy or a beacon; how that pointer moves, and how Bybit's wallet lost its own.
- [[Database Admission Control]] — bounding work before you know a request will pay, the problem ERC-7562 solves for mempools.
- [[Rate Limiting]] — throttling and banning by observed behaviour, as the reputation system does.
- [[Gossip and Membership]] and [[Gossipsub and Its Successors]] — how the shared mempool spreads operations.
- [[Idempotency and Exactly-Once Effects]] — nonce lanes as per-stream sequence numbers.
- [[Distributed Transactions]] — validate-then-execute and paymaster commit-then-settle.
- [[Authenticated Data Structures]] — Merkle roots as batch signatures.
- [[Hash-Based One-Time and Few-Time Signatures]] and [[Post-Quantum Signature Aggregation]] — the signatures native AA is meant to let accounts adopt.
- [[Restaking and Shared Security]] — stake as an identity cost, as ERC-7562 uses it.
- [[Enshrined Proposer-Builder Separation]] — the block builders who ultimately include bundles.
- [[Proof-of-Stake Consensus]] — the fork process and slots these upgrades ship through.
- [[Bundler and Paymaster Markets]] — who actually bundles and sponsors, pricing, frontrunning, drains, and how EIP-8141 canonical paymasters change the market.
- [[Onchain Threat Monitoring and Shared Blocklists]] — detecting sweepers and drainers and sharing verdicts with wallets.
- [[Transaction Simulation for Wallet Security]] — the wallet-side version of simulate-then-submit, and enforced previews built on smart-account caveats.
- Planned: [[Transaction Relay and Mempool Sync]], [[Encrypted Mempools and Threshold Decryption]], [[Cross-Chain Bridge Security]].
