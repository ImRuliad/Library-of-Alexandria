---
aliases:
  - EIP-7702 Phishing
  - Delegation Phishing
  - Sweeper Contracts
  - CrimeEnjoyor
  - Ether Redirection Attacks
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - security
  - authentication
  - capabilities
status: complete
sources:
  - https://eips.ethereum.org/EIPS/eip-7702
  - https://eips.ethereum.org/EIPS/eip-7851
  - https://arxiv.org/abs/2610.41153
  - https://arxiv.org/pdf/2610.41153
  - https://arxiv.org/abs/2512.12174
  - https://arxiv.org/pdf/2512.12174v1
  - https://www.usenix.org/conference/usenixsecurity26/presentation/huang-mingyuan
  - https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_huang-mingyuan.pdf
  - https://eprint.iacr.org/2026/2060.pdf
  - https://ethereum.org/roadmap/pectra/7702/
  - https://ethereum.org/guides/how-to-check-and-remove-eip-7702-delegation/
  - https://www.theblock.co/news/ecosystems/2025-06-01-wintermute-warns-pectra-upgrade-leaves-ethereum-users-at-risk-of-automated-attacks-356481
  - https://defihacklabs.substack.com/p/top-7702-delegator-revealed-as-phishing
  - https://goplussecurity.medium.com/understanding-eip-7702-phishing-attacks-a-comprehensive-guide-to-protection-strategies-for-wallets-8e8372e3d5ea
  - https://support.metamask.com/configure/accounts/switch-to-or-revert-from-a-smart-account
  - https://www.cryptopolitan.com/eip-7702-user-loses-1-54m-phishing-attack/
created: 2026-12-19
updated: 2026-12-25
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Delegation Is a Replicated Register Written by a Capability|Delegation Is a Replicated Register Written by a Capability]]
    - [[#When a Tuple Applies|When a Tuple Applies]]
    - [[#Two Ways In, a Phished Signature or a Leaked Key|Two Ways In, a Phished Signature or a Leaked Key]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Anatomy of a Sweeper|Anatomy of a Sweeper]]
    - [[#The Economics, Worked|The Economics, Worked]]
    - [[#Three Ways the Delegated Code Gets Run|Three Ways the Delegated Code Gets Run]]
    - [[#Chain ID 0, a Capability With No Audience|Chain ID 0, a Capability With No Audience]]
    - [[#Breaking the EOA-Only Check|Breaking the EOA-Only Check]]
    - [[#Revocation Is a Race|Revocation Is a Race]]
    - [[#Defences by Layer|Defences by Layer]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*EIP-7702 turned "which code runs on my account" into a piece of persistent, per-chain state that anyone can write if they hold one signature from the account's key. Most of what got written in the first ten months was malicious, but most of it was written with keys that had already leaked, so the theft per victim was small; the defences that matter live in wallets, not in the protocol.*

- **The mechanism.** An EIP-7702 authorization is a signed tuple `[chain_id, address, nonce]`. Once any sender includes it in a type-4 transaction, the account's code becomes a pointer to `address`, and every later call to the account runs that contract against the account's own balance ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). See [[Account Abstraction and Smart Accounts]] for the feature side.
- **The scale.** On Ethereum mainnet from May 1, 2025 to March 1, 2026, 4,668,209 of 6,680,498 valid delegations (69.88%) pointed at **sweeper** contracts that forward incoming ETH to an attacker; 607,694 accounts were delegated to one ([Li et al., Nov 2026](https://arxiv.org/abs/2610.41153)). A seven-chain study to July 15, 2025 put 63% of authorization transactions in malicious EOA-targeted activity and found 924 malicious contracts ([Huang et al., USENIX Security 2026](https://www.usenix.org/conference/usenixsecurity26/presentation/huang-mingyuan)).
- **The haul was small.** Those sweepers took 122.98 ETH from 5,745 victims in 20,443 attack transactions, against 48.14 ETH spent on delegation fees. The paper names leaked private keys, not phished signatures, as the primary vector ([Li et al.](https://arxiv.org/pdf/2610.41153)).
- **The real risk is the tail.** Phished authorizations do happen, and when they hit a funded account they are large: one victim in Qi et al.'s data lost over 3,300 ETH ([Qi et al., Dec 2025](https://arxiv.org/pdf/2512.12174v1)). Chain ID 0, ERC-4337 remote triggering and the broken `tx.origin == msg.sender` idiom widen the blast radius.
- **Defences, December 19, 2026.** The protocol is unchanged and EIP-7702 is Final. Wallets carry the load: no dapp-facing API to request an authorization, allowlists of delegate contracts, visible delegation status and one-step reset. Proposals to scope or expire authorizations, ban chain ID 0, or retire the old key ([EIP-7851](https://eips.ethereum.org/EIPS/eip-7851), Draft) have not shipped.

## ***The Problem***

---

*A signature used to authorize one action. An EIP-7702 authorization authorizes a standing change to what the account is, on every chain where it applies, until someone writes over it. Users and wallet UIs were built for the first kind of signature.*

Before May 2025 an Ethereum key-controlled account (an EOA) had no code. Signing a phishing transaction could lose you what that transaction moved, and signing a token approval could lose you that token ([[Approval and Permit Phishing]]). Bad, but bounded by what you signed.

EIP-7702 adds a third kind of signature. Its effect is not a transfer; it is a write to the account's code slot. From then on, **any** call to the account runs the delegate's code with the account's own balance and storage, including plain ETH transfers from strangers. The spec is blunt about what a bad delegate means: "A poorly implemented delegate can *allow a malicious actor to take near complete control over a signer's EOA*" ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). Qi et al. describe one signature handing over "persistent control" of the account ([Qi et al.](https://arxiv.org/abs/2512.12174)).

Three properties make this a distributed-systems problem rather than just a UX one:

- **It is state, not an action.** The delegation persists across blocks and outlives the browser session that produced it.
- **It is per chain, but the signature can be chain-agnostic.** Each EVM chain keeps its own copy of the account's code and nonce, and a tuple with `chain_id = 0` can be applied to any of them.
- **The writer is not the signer.** Anyone holding a valid tuple can submit it and pay the gas. The key holder is not in the loop at write time, and a leaked key lets an attacker sign tuples without the owner ever seeing a prompt.

## ***Foundations***

---

*Three ideas carry the rest of the note: the delegation is a register that a capability writes, a tuple applies only under a nonce and chain check, and there are two very different ways an attacker gets a valid tuple.*

### Delegation Is a Replicated Register Written by a Capability

Think of each account's code slot as a register, with one copy per chain. EIP-7702 says a write to it is a tuple signed by the account's key over `keccak(0x05 || rlp([chain_id, address, nonce]))`; applying it writes the 23-byte **delegation indicator** `0xef0100 || address`, and writing the zero address clears it back to empty code ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)).

The signed tuple behaves like a **bearer capability**: whoever holds it can exercise it. The spec lets any sender carry tuples ("The transaction sender will pay for all authorization tuples, regardless of validity or duplication") and does not require `tx.origin` to be the authority ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). That is what makes gas sponsorship possible, and it is also what lets an attacker pack hundreds of victims' tuples into one transaction.

### When a Tuple Applies

For each tuple on chain $C$, the client recovers the authority and checks, among other things, that the chain ID is 0 or $C$, that the authority's code is empty or already a delegation, and that its nonce matches. If a check fails, it skips the tuple and moves on; the rest of the transaction still runs. If all pass, it writes the indicator and increments the authority's nonce ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)).

$$
\text{applies}_C(t) \iff \text{chain\_id}_t \in \{0,\, C\} \;\wedge\; \text{nonce}_t = n_C(\text{authority}) \;\wedge\; \text{code}_C(\text{authority}) \in \{\varnothing,\ \texttt{0xef0100}\|\ast\}
$$

In plain English: a tuple is a conditional write, fenced by the account's per-chain nonce the way a [[Idempotency and Exactly-Once Effects|sequence number]] fences a stale request. The chain ID check is the only thing tying it to one replica, and `0` turns that check off.

*Worked example.* Bob's key has nonce 12 on Ethereum mainnet and has never been used on Base, Arbitrum or Gnosis, so its nonce there is 0. A phishing page gets Bob to sign `[0, 0xSWEEP, 0]`:

| Chain | Bob's nonce | Tuple chain_id | Applies? |
|---|---|---|---|
| Ethereum | 12 | 0 | No, nonce mismatch, tuple skipped |
| Base | 0 | 0 | Yes, Bob's Base address now runs `0xSWEEP` |
| Arbitrum | 0 | 0 | Yes |
| Gnosis | 0 | 0 | Yes |

Bob thinks he is safe because his main chain didn't change. Any ETH later sent to his address on the other three chains is swept. (This table applies the spec's rules; Qi et al. showed the same chain-agnostic tuple accepted on three test networks sharing one key set.)

### Two Ways In, a Phished Signature or a Leaked Key

| | Phished authorization | Leaked private key |
|---|---|---|
| How the tuple is obtained | Victim signs it in a wallet prompt on a malicious site | Attacker signs it themselves |
| Victim involvement | One signature | None |
| Typical account | Live, funded, in daily use | Already drained or abandoned |
| What the attacker wants | Everything in the account now | Whatever anyone sends later |
| Defence that helps | Wallet refuses or explains the prompt | Nothing short of abandoning the key |

Li et al. call private key leakage the primary vector in their mainnet data and do not quantify phishing ([Li et al.](https://arxiv.org/pdf/2610.41153)). Huang et al. name phishing and fake "airdrop" or "bonus" lures as the observed entry point for EOA-targeted attacks ([Huang et al.](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_huang-mingyuan.pdf)). The two studies are measuring different slices: one counts sweeper delegations by volume, the other follows the money and the contracts.

## ***How We Got Here***

---

*Within weeks of Pectra, delegation counts were dominated by copy-pasted sweepers. Through 2025 and 2026 the story moved from alarm, to measurement that showed small average losses, to formal models and wallet-side rules.*

```mermaid
timeline
    title EIP-7702 abuse and defences
    2025 : Pectra activates EIP-7702 (May 7)
         : GoPlus decompiles a top delegator, finds a sweeper (May 26)
         : Wintermute flags CrimeEnjoyor, over 80% of delegations (Jun 1)
         : $1.54M batch-signature phishing loss reported (Aug 24)
         : Leaked-key spike, 250,520 delegations (Oct)
         : Qi et al. EIP-7702 Phishing Attack (Dec 13)
    2026 : One account runs 462 of 500 attacks in a day (Feb 14)
         : Huang et al. at USENIX Security, 7 chains
         : DelegProof machine-checks 10 attack patterns
         : Li et al. Who Swept My ETH? (Nov 2)
```

- **May 7, 2025.** EIP-7702 goes live with Pectra (see [[Account Abstraction and Smart Accounts]]).
- **May 26, 2025.** GoPlus, monitoring BundleBear's list of top authorized contracts, decompiles a highly ranked delegator and finds it redirects any ETH sent to an authorizing account to one attacker address ([DeFiHackLabs](https://defihacklabs.substack.com/p/top-7702-delegator-revealed-as-phishing)).
- **June 1, 2025.** Wintermute reports that over 80% of delegations target copy-pasted versions of one contract it nicknamed **CrimeEnjoyor**, which sweeps wallets whose keys have leaked. The same report notes a user who lost nearly \$150,000 in a malicious batched transaction linked to the Inferno Drainer service ([The Block](https://www.theblock.co/news/ecosystems/2025-06-01-wintermute-warns-pectra-upgrade-leaves-ethereum-users-at-risk-of-automated-attacks-356481)).
- **June 3, 2025.** GoPlus publishes wallet guidance: allowlist delegators, decode authorization prompts, warn on chain ID 0 ([GoPlus](https://goplussecurity.medium.com/understanding-eip-7702-phishing-attacks-a-comprehensive-guide-to-protection-strategies-for-wallets-8e8372e3d5ea)).
- **August 2025.** A victim loses \$1.54 million by signing a batch of token transfers and NFT approvals presented by a fake Uniswap-style interface, per Scam Sniffer as reported August 24 ([Cryptopolitan](https://www.cryptopolitan.com/eip-7702-user-loses-1-54m-phishing-attack/)). This case abused an account's new **batching** ability rather than a malicious delegation, which shows the second risk 7702 added: one signature now covers many actions.
- **October 2025.** 4,050 of 4,189 addresses from one key leak are targeted, producing 250,520 malicious delegations ([Li et al.](https://arxiv.org/pdf/2610.41153)).
- **December 13, 2025.** Qi et al. systematize the attack: three trigger pathways, ERC-4337 remote triggering and chain-agnostic replay, with protocol and bundler defences ([arXiv 2512.12174](https://arxiv.org/abs/2512.12174)).
- **2026.** Huang et al. publish a seven-chain measurement at USENIX Security 2026 ([USENIX](https://www.usenix.org/conference/usenixsecurity26/presentation/huang-mingyuan)); DelegProof models delegation plus the EntryPoint in Tamarin ([ePrint 2026/2060](https://eprint.iacr.org/2026/2060.pdf)); Li et al. release SweeperHunter and the first sweeper dataset on November 2 ([arXiv 2610.41153](https://arxiv.org/abs/2610.41153)).

## ***How It Works***

---

*A sweeper is a few dozen bytes that fire on incoming ETH. The interesting parts are how it gets triggered, why chain ID 0 and `tx.origin` widen the damage, why revoking it is a race the owner usually loses, and which layer can stop which attack.*

### Anatomy of a Sweeper

Li et al. found 508 sweeper contracts from 330 deployers. They are deliberately tiny to save gas, and run from `receive` or `fallback`, or from a branch taken on empty calldata, so a plain ETH transfer triggers them. Two variants dominate: 271 forward only `msg.value`, and 236 forward `this.balance`, which also takes whatever was already there. Some include a setter so the attacker can change the destination without a new authorization, which sidesteps address blocklists ([Li et al.](https://arxiv.org/pdf/2610.41153)).

```mermaid
sequenceDiagram
    participant A as Attacker (holds leaked key)
    participant R as Relayer tx (any sender)
    participant V as Victim address
    participant S as Sweeper contract
    participant X as Friend / exchange
    A->>A: sign [chain_id, SWEEP, nonce] for 100s of leaked keys
    A->>R: pack tuples into one type-4 tx
    R->>V: code := 0xef0100 || SWEEP
    Note over V: delegation persists
    X->>V: send 0.05 ETH (gas money)
    V->>S: receive() runs SWEEP's code in V's context
    S->>A: forward 0.05 ETH
```

Two signatures of industrial operation show up in the data. Malicious delegation transactions carry 7.28 tuples on average against 1.35 for everything else, and 17,090 transactions delegated at least 50 accounts at once, some up to 1,000. And only 81 of 4,668,209 malicious delegations were submitted by the account itself: almost all were carried by a third party, exactly the bearer-capability property above ([Li et al.](https://arxiv.org/pdf/2610.41153)).

### The Economics, Worked

From Li et al.'s mainnet window (May 2025 to March 2026):

| | Value |
|---|---|
| Gross take | 122.98 ETH over 20,443 attack transactions |
| Victims swept | 5,745 accounts |
| Delegation fees | 48.14 ETH over 641,379 delegation transactions |
| Deployment fees | 0.47 ETH |

*Worked numbers.* Net is about $122.98 - 48.14 - 0.47 = 74.37$ ETH. Per victim, the take averages $122.98 / 5{,}745 \approx 0.021$ ETH, about the size of a gas top-up. That fits the leaked-key story: sweepers sit on dead accounts and catch the small amounts people send to pay gas for a rescue. The paper treats the fees as an upper bound on cost and the losses as a lower bound, and it excludes ERC-20 sweeping ([Li et al.](https://arxiv.org/pdf/2610.41153)).

The tail is different. Qi et al.'s cross-chain sample (150k+ events, 26k+ addresses) has one victim losing over 3,300 ETH, the next few 600 to 700 ETH each, and losses in tokens and NFTs as well as ETH; crime-linked contract families account for nearly half of all authorizations they saw ([Qi et al.](https://arxiv.org/pdf/2512.12174v1)). Huang et al. confirm \$2,362,848.76 in losses across seven chains to mid-July 2025 ([Huang et al.](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_huang-mingyuan.pdf)).

### Three Ways the Delegated Code Gets Run

Qi et al. classify how a malicious delegate fires once installed ([Qi et al.](https://arxiv.org/html/2512.12174)):

| Pathway | What triggers it | Victim online? |
|---|---|---|
| **User-driven** | The victim's own routine transaction, or any call targeting the address | Yes |
| **Attacker-driven** | The attacker calls the victim's address directly | No |
| **Ambient (protocol-triggered)** | Token callbacks, settlement routines and other contracts that call the address as part of their own logic | No |

The ambient pathway is the distributed-systems surprise: other protocols that push value to the account become unwitting triggers.

On top of these, **ERC-4337 remote triggering**: a crafted UserOperation can make the EntryPoint call into a delegated EOA during validation or execution, and a paymaster can cover the gas so repeated triggers cost the attacker little. Qi et al. present this mostly as a conceptual surface and cite one observed `handleOps` transaction routed into a delegated EOA ([Qi et al.](https://arxiv.org/pdf/2512.12174v1)). See [[Account Abstraction and Smart Accounts]] for the EntryPoint pipeline and [[Bundler and Paymaster Markets]] for who runs it.

### Chain ID 0, a Capability With No Audience

The spec allows `chain_id = 0` on purpose, for "universal deployment" of a wallet at the same address everywhere ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). In capability terms it is a token without an audience claim: valid at every relying party that shares the key. ethereum.org warns that "When using `chain_id=0` the delegation is applied to all chain ids" and that a bad one "puts your account at risk on all other EVM chains" ([ethereum.org](https://ethereum.org/roadmap/pectra/7702/)).

Qi et al. demonstrated it on three local networks (chain IDs 1337, 2337 and 3337) sharing one key set: one chain-agnostic tuple was accepted on all three and drained each ([Qi et al.](https://arxiv.org/pdf/2512.12174v1)). DelegProof's Tamarin model makes cross-chain replay of chain-ID-0 authorizations one of its ten machine-checked attack patterns, and shows that banning chain ID 0 makes it unprovable while scoped authorizations stay confined to their chain ([DelegProof](https://eprint.iacr.org/2026/2060.pdf)).

### Breaking the EOA-Only Check

Many contracts used `require(tx.origin == msg.sender)` to mean "the caller is a person, not a contract", as a cheap guard against flash loans and reentrancy. The EIP-7702 spec lists breaking such guards as a known consequence of letting the transaction sender also have code ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)). Huang et al. measured the fallout: 8,254 of 15,020 contracts with that check use it as a flash-loan defence, and they put about \$10.14 million at risk across 967 still-active vulnerable contracts. Deployed contracts can't be patched ([Huang et al.](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_huang-mingyuan.pdf)).

The lesson generalizes beyond Ethereum: an invariant that other components quietly relied on ("an EOA never has code") was a property of the old protocol, not a guarantee, and a protocol upgrade withdrew it. It is the same class of bug as clients relying on undocumented [[Consistency Models|consistency]] behaviour of a store.

### Revocation Is a Race

To undo a delegation, the owner signs a tuple pointing at the zero address, and someone pays gas to include it ([ethereum.org guide](https://ethereum.org/guides/how-to-check-and-remove-eip-7702-delegation/)). With a phished signature and a safe key, this works. With a leaked key it cannot:

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Sweeper: attacker tuple (nonce n)
    Sweeper --> Empty: owner revoke (nonce n+1)
    Empty --> Sweeper: attacker re-delegates (nonce n+2)
    Sweeper --> Sweeper2: rival attacker (nonce n+3)
    note right of Sweeper
        Two parties hold the same write credential.
        Last write in block order wins.
    end note
```

The register has two writers with the same credential, so there is no stable state, only whoever was ordered last. Li et al. see exactly that: 83.50% of malicious delegations were followed by another malicious delegation, often by rival attackers fighting over the same account; only 0.20% were followed by a reset to zero; 12.90% (603,487 accounts) never changed again ([Li et al.](https://arxiv.org/pdf/2610.41153)).

*Worked example.* Carol's key leaks; her nonce is 40. The attacker's tuple with nonce 40 lands first, so her nonce becomes 41. Carol signs a revoke with nonce 41, but she has no ETH and the sweeper takes any ETH a friend sends to pay for it. Even if a sponsor includes her revoke, the attacker simply signs nonce 42 and re-delegates in the next block. ethereum.org's advice matches: "Removing the delegation won't help while an attacker still has your key", and "Don't top up a compromised account to pay the fee" ([ethereum.org guide](https://ethereum.org/guides/how-to-check-and-remove-eip-7702-delegation/)). DelegProof models this as a revocation race and recommends revoking at a nonce the attacker can't consume ([DelegProof](https://eprint.iacr.org/2026/2060.pdf)), which in practice means the owner must also control ordering, a [[Fair Ordering|transaction ordering]] problem rather than a signature problem.

### Defences by Layer

| Layer | Defence | Source | Stops | Doesn't stop |
|---|---|---|---|---|
| Wallet | No dapp-facing method to request an authorization; "it is the duty of the wallet to not provide an interface to do so" | [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702), [ethereum.org](https://ethereum.org/roadmap/pectra/7702/) | Website-initiated delegation phishing | Leaked keys; malicious batch calls through a legitimate delegate |
| Wallet | Allowlist of audited delegate contracts; hardware wallets "shouldn't expose arbitrary delegation" | [ethereum.org](https://ethereum.org/roadmap/pectra/7702/) | Delegation to unknown code | A bug in an allowlisted delegate |
| Wallet | Delegation only from inside the wallet, to its own contract, per network, with a toggle to revert | [MetaMask](https://support.metamask.com/configure/accounts/switch-to-or-revert-from-a-smart-account) | Same as above; makes reset one step | Imported accounts already delegated elsewhere |
| Wallet | Show the target contract, decode batched calls, warn on chain ID 0 or a chain mismatch | [GoPlus](https://goplussecurity.medium.com/understanding-eip-7702-phishing-attacks-a-comprehensive-guide-to-protection-strategies-for-wallets-8e8372e3d5ea), [Qi et al.](https://arxiv.org/pdf/2512.12174v1) | Cross-chain surprise, opaque batches | Users who click through |
| Wallet | Show delegation status, check targets against blocklists, one-click "Reset to EOA" | [Li et al.](https://arxiv.org/pdf/2610.41153) | Silent long-lived delegations | The revocation race above |
| Delegate code | Signed `initWithSig` or EntryPoint-only init; namespaced storage (ERC-7201) | [ethereum.org](https://ethereum.org/roadmap/pectra/7702/), [DelegProof](https://eprint.iacr.org/2026/2060.pdf) | Front-run initialization; storage confusion after re-delegation | Malicious delegates |
| Bundler / EntryPoint / paymaster | Simulate under delegation and reject ops that route into a delegated EOA; refuse to sponsor them | [Qi et al.](https://arxiv.org/pdf/2512.12174v1) | Cheap remote triggering via ERC-4337 | Direct attacker calls |
| Protocol (proposed) | Scoped, expiring or single-use authorizations; "foreground-only" delegation; ban chain ID 0 | [Qi et al.](https://arxiv.org/pdf/2512.12174v1), [DelegProof](https://eprint.iacr.org/2026/2060.pdf) | Persistent and cross-chain abuse | Leaked keys |
| Protocol (Draft) | EIP-7851: delegated code can permanently disable the ECDSA key (`0xef0101` indicator, `SETSELFDELEGATE` opcode) | [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851) | Old-key bypass of the wallet's rules | Accounts whose key leaked before migrating |
| Ecosystem | Detection (SweeperHunter rules over traces), shared sweeper databases, explorer labels (see [[Onchain Threat Monitoring and Shared Blocklists]]) | [Li et al.](https://arxiv.org/pdf/2610.41153), [ethereum.org guide](https://ethereum.org/guides/how-to-check-and-remove-eip-7702-delegation/) | Slow discovery | Setter-based destination changes |

## ***Where It Is Now***

---

*As of December 19, 2026: EIP-7702 is Final and unchanged; malicious delegations are well measured and mostly target leaked keys; the defences in use are wallet policies; protocol fixes remain proposals.*

- **Spec.** EIP-7702 is Final (Standards Track: Core) and still accepts chain ID 0 ([EIP-7702](https://eips.ethereum.org/EIPS/eip-7702)).
- **Measurement.** Li et al. count over 1.85 million EOAs executing more than 6.68 million delegations by late February 2026, with sweepers at 69.88% of valid delegations; their SweeperHunter uses five trace rules and reported no false positives on expert review of all 508 contracts ([Li et al.](https://arxiv.org/pdf/2610.41153)). Huang et al. cover seven chains (Ethereum, BNB Chain, Polygon, Optimism, Arbitrum, Base, Gnosis) with code and data published ([Huang et al.](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_huang-mingyuan.pdf)).
- **Formal analysis.** DelegProof (Tamarin 1.12.0) reports ten attack patterns, including chain-ID-0 replay, unauthenticated EntryPoint initialization, a revocation race and an ERC-1271 substitution, plus three verified invariants; its authors accept that delegating to malicious code cannot be fully blocked at the protocol level ([DelegProof](https://eprint.iacr.org/2026/2060.pdf)). See [[Formal Methods in Practice]].
- **Wallets.** ethereum.org's guidance tells hardware wallets to allowlist delegates and companion apps to detect and offer removal of unknown ones ([ethereum.org](https://ethereum.org/roadmap/pectra/7702/)); MetaMask allows switching only inside the wallet and only to its own contract ([MetaMask](https://support.metamask.com/configure/accounts/switch-to-or-revert-from-a-smart-account)). ethereum.org now carries a user guide for checking and removing delegations network by network; Revoke.cash lists delegations across networks but can't remove them ([ethereum.org guide](https://ethereum.org/guides/how-to-check-and-remove-eip-7702-delegation/)).
- **Protocol.** EIP-7851 (key deactivation) is a Draft with no fork named ([EIP-7851](https://eips.ethereum.org/EIPS/eip-7851)). Native account abstraction (EIP-8141) is the planned path to accounts with no legacy key; see [[Account Abstraction and Smart Accounts]] for its Hegotá status.

## ***Trade-offs & Open Problems***

---

*Every fix trades convenience for containment, and none helps an account whose key is already gone.*

- **Universal deployment vs replay.** Chain ID 0 is why a wallet can live at one address on every chain; it is also why one bad signature spreads. Banning it costs one signature per chain.
- **Openness vs safety in wallets.** Allowlisting delegates stops phishing but makes wallet vendors gatekeepers of which smart-account code users may run, and a bug in a popular allowlisted delegate becomes a single point of failure.
- **Persistence vs scope.** Expiring or single-use authorizations would bound damage but break the "upgrade once" model that 7702 was built for.
- **The old key never retires.** "The private key of the EOA retains full control over the account after the delegation" ([ethereum.org](https://ethereum.org/roadmap/pectra/7702/)). Until something like EIP-7851 ships, every 7702 account's security is the minimum of its delegate's rules and its key.
- **Dead accounts stay dangerous.** 603,487 accounts never changed their malicious delegation ([Li et al.](https://arxiv.org/pdf/2610.41153)). Anyone who sends them ETH, including protocols paying out to them automatically, feeds a sweeper.
- **Measurement gaps.** The studies disagree on scope and method (sweeper volume vs malicious contracts vs losses), exclude or only partly cover ERC-20 sweeping, and report internal inconsistencies (Li et al. give both 4,959 and 8,757 for revocations; Huang et al. give 3,664,166 and 3,664,116 authorization transactions).
- **Batching cuts both ways.** The \$1.54 million case needed no malicious delegate, only a batch a user didn't read. Decoding batches in the signing UI is still an unsolved UX problem; a signed authorization previews as no balance change at all (see [[Transaction Simulation for Wallet Security]]).

## ***Resources***

---

*Primary specs and the three measurement and analysis papers first; wallet guidance and incident reports after.*

- [EIP-7702: Set Code for EOAs](https://eips.ethereum.org/EIPS/eip-7702) (Final)
- [EIP-7851: Code-Controlled EOA Delegation](https://eips.ethereum.org/EIPS/eip-7851) (Draft, created Dec 27, 2024)
- [Li, Chen, Wu, Jiang, Nan, Huang, Song and Zheng, Who Swept My ETH? Uncovering EIP-7702-Based Ether Redirection Attacks on Ethereum](https://arxiv.org/abs/2610.41153) (arXiv, Nov 2, 2026; [PDF](https://arxiv.org/pdf/2610.41153))
- [Qi, Wang, Li, Zhu and Chen, EIP-7702 Phishing Attack](https://arxiv.org/abs/2512.12174) (arXiv, Dec 13, 2025; [PDF](https://arxiv.org/pdf/2512.12174v1))
- [Huang, Liu, Yang, Wu and Wang, Revealing the Dark Side of Smart Accounts: An Empirical Study of EIP-7702 Incurred Risks in Blockchain Ecosystem](https://www.usenix.org/conference/usenixsecurity26/presentation/huang-mingyuan) (USENIX Security 2026, pp. 1887 to 1905; [PDF](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_huang-mingyuan.pdf))
- [Qian, Cheng, Gao, Zhang and Guo, DelegProof: A Machine-Checked Security Analysis of EIP-7702 Delegation](https://eprint.iacr.org/2026/2060.pdf) (IACR ePrint 2026/2060)
- [ethereum.org, Pectra 7702 guidelines](https://ethereum.org/roadmap/pectra/7702/)
- [ethereum.org, How to check and remove an EIP-7702 delegation](https://ethereum.org/guides/how-to-check-and-remove-eip-7702-delegation/)
- [MetaMask, Switch to or revert from a smart account](https://support.metamask.com/configure/accounts/switch-to-or-revert-from-a-smart-account)
- [GoPlus, Understanding EIP-7702 phishing attacks](https://goplussecurity.medium.com/understanding-eip-7702-phishing-attacks-a-comprehensive-guide-to-protection-strategies-for-wallets-8e8372e3d5ea) (Jun 3, 2025)
- [DeFiHackLabs, Top 7702 delegator revealed as phishing scam](https://defihacklabs.substack.com/p/top-7702-delegator-revealed-as-phishing) (May 26, 2025)
- [The Block, Wintermute warns Pectra upgrade leaves Ethereum users at risk](https://www.theblock.co/news/ecosystems/2025-06-01-wintermute-warns-pectra-upgrade-leaves-ethereum-users-at-risk-of-automated-attacks-356481) (Jun 1, 2025)
- [Cryptopolitan, User loses \$1.54M in EIP-7702 phishing attack](https://www.cryptopolitan.com/eip-7702-user-loses-1-54m-phishing-attack/) (Aug 24, 2025; secondary report of Scam Sniffer's finding)

## ***Related Notes***

---

*Where the feature comes from, the systems that run the delegated code, and the general ideas (fencing, ordering, broken invariants) this case illustrates.*

- [[Account Abstraction and Smart Accounts]] — EIP-7702's mechanics, ERC-4337 and native AA; this note is its security deep dive.
- [[Approval and Permit Phishing]] — the token-level version: signatures that grant spending rights instead of control of the account.
- [[Upgradeable Contracts and Admin Keys]] — the contract-side version: proxies, open initializers and storage collisions, the bugs delegate code inherits.
- [[Address Poisoning and Lookalike Addresses]] — the other large wallet-phishing class, which tricks a send rather than a signature.
- [[Onchain Threat Monitoring and Shared Blocklists]] — how sweeper detections, labels and shared blocklists are produced and reach wallets.
- [[Transaction Simulation for Wallet Security]] — pre-sign previews, why they miss delegations and approvals, and MetaMask's enforced previews that run through a 7702 smart account.
- [[Bundler and Paymaster Markets]] — who runs the EntryPoint pipeline that enables remote triggering.
- [[Synchronous Composability Across Rollups]] — uses 7702 delegation for cross-chain calls, so inherits its trust model.
- [[Intent-Based Interop and Solvers]] — cross-chain flows that rely on smart accounts and one signature for many chains.
- [[Idempotency and Exactly-Once Effects]] — nonces as fencing tokens, as in tuple validation.
- [[Fair Ordering]] — the revocation race is decided by transaction order.
- [[Enshrined Proposer-Builder Separation]] — the builders who decide that order.
- [[Formal Methods in Practice]] — DelegProof's Tamarin model.
- [[Consistency Models]] — clients relying on undocumented guarantees, the `tx.origin` lesson.
- [[Hash-Based One-Time and Few-Time Signatures]] and [[Post-Quantum Signature Aggregation]] — why retiring the legacy ECDSA key matters beyond phishing.
