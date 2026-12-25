---
aliases:
  - Transaction Simulation
  - Pre-Sign Simulation
  - Red Pill Attack
  - Simulation Spoofing
  - Enforced Simulations
tags:
  - distributed-systems
  - infrastructure
  - blockchain
  - ethereum
  - security
  - wallets
  - concurrency
status: complete
sources:
  - https://zengo.com/?p=32399
  - https://tenderly.co/blog/how-to-protect-wallet-users-from-the-red-pill-attack
  - https://www.bleepingcomputer.com/news/security/new-web3-attack-exploits-transaction-simulations-to-steal-crypto/
  - https://defihacklabs.substack.com/p/transaction-simulation-spoofing-a
  - https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/
  - https://arxiv.org/abs/2607.28747
  - https://support.metamask.com/manage-crypto/transactions/simulations
  - https://support.metamask.com/configure/wallet/security-alerts
  - https://docs.metamask.com/smart-accounts-kit/reference/delegation/caveats/
  - https://decrypt.co/378117/metamask-adds-wallet-protections
  - https://en.cryptonomist.ch/2026/09/18/metamask-transaction-security/
  - https://www.theblock.co/news/regulation/2024-02-20-metamask-blockaid-security-alerts-278156
  - https://phantom.com/learn/blog/phantom-acquires-blowfish
  - https://ethereum.github.io/execution-apis/api/methods/eth_simulateV1
  - https://docs.tenderly.co/node-rpc/guides/eth-simulatev1
  - https://eips.ethereum.org/EIPS/eip-5792
  - https://eips.ethereum.org/EIPS/eip-7730
  - https://eips.ethereum.org/EIPS/eip-7562
  - https://www.ledger.com/academy/series/n3xt/research-transaction-simulation-privacy-tradeoff
  - https://arxiv.org/abs/2510.18438v2
created: 2026-12-20
updated: 2026-12-25
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Preview Is a Read on a Snapshot|A Preview Is a Read on a Snapshot]]
    - [[#Three Ways the Preview Can Diverge|Three Ways the Preview Can Diverge]]
    - [[#What a Balance Diff Cannot Show|What a Balance Diff Cannot Show]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Simulation Pipeline|The Simulation Pipeline]]
    - [[#Red Pills, Detecting the Sandbox|Red Pills, Detecting the Sandbox]]
    - [[#Simulation Spoofing, Racing the Signature|Simulation Spoofing, Racing the Signature]]
    - [[#Enforced Simulation, Turning the Preview Into a Condition|Enforced Simulation, Turning the Preview Into a Condition]]
    - [[#Batches and EIP-7702|Batches and EIP-7702]]
    - [[#What Leaves the Wallet|What Leaves the Wallet]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A wallet's "this is what will happen" preview is a read of chain state taken before the user signs; the transaction runs later, on different state, in a real block. Every attack on simulation lives in that gap, and the fix that works is to make the preview a condition the transaction must meet on chain, not a promise.*

- **What it is.** Before you sign, the wallet (usually via a vendor's server) runs your transaction against recent chain state and shows the predicted balance changes and risk warnings. It is a behaviour-based detector: it can flag a drain nobody has reported yet, which a blocklist can't ([[Onchain Threat Monitoring and Shared Blocklists]]).
- **Red pill (2023).** Contracts can tell they are being simulated when the simulator fills block fields with fake values, such as a zero `COINBASE`, then act honestly in simulation and steal on chain. ZenGo found "almost every simulation implementation that we had inspected was vulnerable" ([ZenGo, Mar 20, 2023](https://zengo.com/?p=32399)).
- **Simulation spoofing (2025).** The attacker changes contract state *after* the preview and before the signed transaction lands. One victim lost about 143 ETH signing roughly 30 seconds after the switch ([BleepingComputer, Jan 10, 2025](https://www.bleepingcomputer.com/news/security/new-web3-attack-exploits-transaction-simulations-to-steal-crypto/)). A July 2026 preprint counted 4,224 such contracts on four chains ([CryptoSlate on arXiv 2607.28747](https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/)).
- **The fix in production (Dec 2026).** MetaMask's "Added protection" wraps the transaction so that the previewed balance changes are checked on chain and the transaction reverts if they don't hold; the user then loses only gas ([MetaMask](https://support.metamask.com/manage-crypto/transactions/simulations)). It runs through an EIP-7702 smart account, so the feature that created [[EIP-7702 Delegation Phishing and Wallet Defenses|a new phishing class]] also carries the defence.
- **Still open.** Previews of signatures that change *rights* (approvals, permits, delegations) show no balance change at all; every server-side check sees what you are about to sign; and a preview is only as honest as the code that renders it.

## ***The Problem***

---

*A user cannot read calldata, so the wallet shows them an outcome instead. That outcome is computed on yesterday's world and enforced on tomorrow's, by code the attacker wrote.*

A transaction is an instruction to run someone else's program with your money. The raw bytes say "call function `0x4e71d92d` on contract `0xABC…` with 1 ETH"; nobody can judge that by eye. So wallets started executing the transaction in a sandbox first and showing the result: "You send 1 ETH, you receive 2,400 USDC." MetaMask calls this "a test run of your transaction" ([MetaMask](https://support.metamask.com/manage-crypto/transactions/simulations)).

That turns a security decision into a prediction problem, and the prediction has three inputs the attacker can touch:

- **The state** the simulation reads. Contract storage can change between preview and inclusion, and the attacker often owns the contract.
- **The environment.** Block number, timestamp, the block producer's address, base fee and gas are not known until a block exists, so the simulator has to invent them.
- **The program.** The contract decides what to do, and it can decide based on the two inputs above.

MetaMask's own page puts the assumption plainly: standard simulations "rely on the assumption that contracts behave the same way in simulation and onchain execution," which is "not always the case" ([MetaMask](https://support.metamask.com/manage-crypto/transactions/simulations)). The systems problem is a classic one: a check made at one time on one copy of state, acted on later against another.

## ***Foundations***

---

*Three ideas carry the note: a preview is a snapshot read that the signed transaction may not see again, the snapshot can differ from reality in state, environment or code path, and a balance diff is the wrong lens for signatures that grant rights.*

### A Preview Is a Read on a Snapshot

Think of the preview as a read-only transaction on a snapshot $S_{\text{sim}}$ (the chain at some block, plus an invented block header $E_{\text{sim}}$). The user approves the effect they saw. The signed transaction then executes on $S_{\text{exec}}$ with real header $E_{\text{exec}}$. Whether that is safe is the same question as in [[MVCC and Version Garbage Collection|snapshot isolation]]: does the write still make sense when the data it was based on has moved?

$$
\text{consent holds} \iff \Delta_{\text{user}}\big(\tau,\ S_{\text{exec}},\ E_{\text{exec}}\big) \;\in\; \text{Allowed}\Big(\Delta_{\text{user}}\big(\tau,\ S_{\text{sim}},\ E_{\text{sim}}\big)\Big)
$$

In plain English: what the transaction $\tau$ actually does to the user's balances must fall inside what the user agreed to after seeing the simulated effect. A standard preview checks the right-hand side and never checks the left. An enforced preview makes the chain check the left-hand side and abort if it fails, which is [[Distributed Transactions|optimistic concurrency control]]'s validation step applied to a wallet.

*Worked example (illustrative numbers).* Alice holds 10 ETH. A "claim" page asks her to send 1 ETH to contract C, which at block 100 returns 1.05 ETH.

| Step | Block | State of C | What Alice sees or gets |
|---|---|---|---|
| Wallet simulates on block 100 | 100 | `mode = pay` | Preview: −1 ETH, +1.05 ETH |
| Attacker flips C | 101 | `mode = keep` | Nothing; her preview is unchanged |
| Alice signs, tx included | 103 | `mode = keep` | −1 ETH, +0 (standard preview) |
| Same, with enforced preview "my ETH must not drop by more than 0.01" | 103 | `mode = keep` | Transaction reverts; Alice pays only gas |

The read was correct when taken. The problem is that nothing tied the write to it.

### Three Ways the Preview Can Diverge

| Divergence | What differs | Who controls it | Example |
|---|---|---|---|
| **State drift** | Storage, balances, prices between $S_{\text{sim}}$ and $S_{\text{exec}}$ | Anyone who can send a transaction first, often the attacker | Simulation spoofing ([BleepingComputer](https://www.bleepingcomputer.com/news/security/new-web3-attack-exploits-transaction-simulations-to-steal-crypto/)) |
| **Environment drift** | `COINBASE`, `TIMESTAMP`, `NUMBER`, gas limit or price | The simulator's defaults vs the real block | Red pill ([ZenGo](https://zengo.com/?p=32399)) |
| **Path drift** | Which branch the contract takes | The contract author, using either of the above | Timestamp and gas-limit branches in the SimGuard set ([CryptoSlate](https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/)) |

Ethereum's account-abstraction designers hit the same wall from the other side. A bundler simulates user operations before paying gas for them, so ERC-7562 bans opcodes like `ORIGIN`, `TIMESTAMP`, `NUMBER` and `COINBASE` during validation because "simulation must give the same answer at inclusion time" (see [[Account Abstraction and Smart Accounts]] and [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562)). A wallet can't impose such rules on arbitrary dapp contracts; it can only make the environment realistic or verify the outcome.

### What a Balance Diff Cannot Show

MetaMask's previews show balance changes in ETH, ERC-20, ERC-721 and ERC-1155 tokens ([MetaMask](https://support.metamask.com/manage-crypto/transactions/simulations)). Many dangerous signatures move nothing at signing time:

| Signature | Balance change at signing | What it grants |
|---|---|---|
| ERC-20 `approve` / NFT `setApprovalForAll` | None | A spender can move tokens later ([[Approval and Permit Phishing]]) |
| Off-chain permit (EIP-712 typed data) | None, and no transaction to simulate | Same, redeemed by someone else |
| EIP-7702 authorization tuple | None | All future calls run the delegate's code ([[EIP-7702 Delegation Phishing and Wallet Defenses]]) |

This is reasoning from the definitions, not a measured result: a detector that compares "before" and "after" balances is blind to writes of *permissions*. Those need decoding and policy (who is the spender, is the delegate allowlisted), which is why risk vendors pair simulation with lists and rules. ZenGo noted in 2023 that simulation does not cover offline signatures at all ([ZenGo](https://zengo.com/?p=32399)). MetaMask's alerts now send signature requests as well as transactions for a risk check ([MetaMask](https://support.metamask.com/configure/wallet/security-alerts)), which returns a warning level rather than a preview of what the signature permits. What each kind of permission grants, how to preview its worst case and how to cancel it are in [[Approval and Permit Phishing]].

## ***How We Got Here***

---

*Simulation went from a power-user tool to a default wallet feature between 2022 and 2024; attackers answered with sandbox detection, then with timing; by late 2026 the leading wallet had moved from showing the preview to enforcing it.*

```mermaid
timeline
    title Wallet transaction simulation
    2023 : Mar 20, ZenGo discloses Red Pill
         : Aug 10, Tenderly says it never uses default header values
    2024 : Jan to Feb, MetaMask security alerts with Blockaid on by default
         : Nov 19, Phantom acquires Blowfish
    2025 : Jan 10, simulation spoofing case, about 143 ETH lost
         : May 7, EIP-7702 live with Pectra
    2026 : Jul 30, SimGuard preprint, 4,224 contracts
         : Sep 14, MetaMask announces Added protection
         : Sep 28, Ledger N3XT study on simulation privacy
```

- **Red pill (Mar 2023).** ZenGo tested simulation from "many leading vendors" and showed a contract that returned 0.016 WETH in simulation for 0.1 MATIC and kept the MATIC on chain. Coinbase Wallet paid bounties; most vendors fixed quickly ([ZenGo](https://zengo.com/?p=32399)).
- **Realistic headers (Aug 2023).** Tenderly's answer: "Tenderly's simulations always initialize special variables. Default values are never used," filling them from live chain data, with block overrides for callers who want control ([Tenderly](https://tenderly.co/blog/how-to-protect-wallet-users-from-the-red-pill-attack)).
- **Default-on scanning (2024).** MetaMask turned on Blockaid-powered security alerts, which "simulates transactions before execution," for Ethereum in January and six more chains on February 20, 2024 ([The Block](https://www.theblock.co/news/regulation/2024-02-20-metamask-blockaid-security-alerts-278156)). Phantom bought Blowfish, whose previews it says scanned 1.3 billion transactions and stopped 2.8 million scams ([Phantom, Nov 19, 2024](https://phantom.com/learn/blog/phantom-acquires-blowfish); Phantom's own figures).
- **Simulation spoofing (Jan 2025).** ScamSniffer reported a phishing "Claim" page whose backend changed contract state after the preview; the victim signed about 30 seconds later and lost 143.45 ETH (BleepingComputer's body text says 143.35) ([BleepingComputer](https://www.bleepingcomputer.com/news/security/new-web3-attack-exploits-transaction-simulations-to-steal-crypto/); [ScamSniffer via DeFiHackLabs](https://defihacklabs.substack.com/p/transaction-simulation-spoofing-a)).
- **Measurement (2026).** The SimGuard preprint (arXiv 2607.28747, Jul 30, 2026) is the first count found of simulation-evading phishing contracts at scale ([CryptoSlate, Aug 3, 2026](https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/)).
- **Enforcement (Sep 2026).** MetaMask announced "Added Protection automatically reverts transactions that don't match their previews" ([Decrypt, Sep 14, 2026](https://decrypt.co/378117/metamask-adds-wallet-protections)).

## ***How It Works***

---

*The pipeline is: decode, simulate against a recent block, compare effects with lists and rules, render. Attacks target the simulate step's environment and its timing; the enforced variant adds an on-chain check after execution.*

### The Simulation Pipeline

```mermaid
sequenceDiagram
    participant D as Dapp page
    participant W as Wallet
    participant S as Simulation / risk server
    participant N as Node (block B)
    participant C as Chain (block B+k)
    D->>W: eth_sendTransaction(tx) or wallet_sendCalls(batch)
    W->>S: from, tx data, chain ID, dapp URL
    S->>N: execute tx on state of block B with a filled-in header
    N-->>S: logs, traces, balance changes
    S-->>W: predicted changes + verdict (benign, warning, malicious)
    W->>W: render preview, user signs
    W->>C: broadcast signed tx
    Note over C: executes on state of block B+k, real header
```

The execution engine is ordinary node code. The standard JSON-RPC method for it is `eth_simulateV1`, which "executes a sequence of message calls building on each other's state without creating transactions on the block chain, optionally overriding block and state data," on top of a block you name (`latest`, `safe`, `finalized` or a number) ([execution-apis](https://ethereum.github.io/execution-apis/api/methods/eth_simulateV1)). Calls see the effects of earlier calls, and each simulated block can override `number`, `time`, `coinbase`, `gasLimit` and `baseFee` ([Tenderly docs](https://docs.tenderly.co/node-rpc/guides/eth-simulatev1)). Those overrides are exactly the knobs a red pill tests.

What the server returns is a verdict as well as a diff: MetaMask's security alerts send the dapp URL, method, chain ID and transaction data to MetaMask's server (or Blockaid's for non-EVM chains), which simulates and answers; the wallet warns but "does not prevent you from proceeding" ([MetaMask](https://support.metamask.com/configure/wallet/security-alerts); detail in [[Onchain Threat Monitoring and Shared Blocklists]]).

### Red Pills, Detecting the Sandbox

A red pill is the blockchain version of malware that checks for a virtual machine. Solidity exposes "special variables" for block and transaction context; with no real block, some simulators "just set it to the null address (all zeros address)" for `COINBASE`, so a contract can branch on `block.coinbase == address(0)` ([ZenGo](https://zengo.com/?p=32399)).

| Field a contract can read | Lazy simulator value | Realistic value |
|---|---|---|
| `COINBASE` | `0x000…0` | Recent block producer ([ZenGo](https://zengo.com/?p=32399)) |
| `GASPRICE` | 0 or a constant | The fee the user picked ([ZenGo](https://zengo.com/?p=32399)) |
| `TIMESTAMP`, `NUMBER` | Base block's values, or left unset | Values derived from live chain state; Tenderly says "Default values are never used" ([Tenderly](https://tenderly.co/blog/how-to-protect-wallet-users-from-the-red-pill-attack)) |
| Gas limit | Large default | The limit the wallet will actually send ([CryptoSlate on SimGuard](https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/)) |

Realistic values close the obvious tells but not the class: a contract can branch on `block.number > N` or `block.timestamp > T` for some threshold just past the simulated block. The SimGuard authors' advice is to test both current and future block numbers and timestamps and to use the real gas limit and price ([CryptoSlate](https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/)). That is [[Differential Testing of Consensus Clients|differential testing]] in miniature: run the same input under several environments and distrust any divergence.

### Simulation Spoofing, Racing the Signature

Spoofing needs no sandbox detection. The contract reads a storage flag the attacker controls:

1. The page asks for a "Claim" that sends a small amount; the preview shows a small gain ([BleepingComputer](https://www.bleepingcomputer.com/news/security/new-web3-attack-exploits-transaction-simulations-to-steal-crypto/)).
2. The attacker's backend sends a transaction that flips the flag, for instance blacklisting the victim's address so the payout branch is skipped ([CryptoSlate on SimGuard](https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/)).
3. The victim, looking at a stale preview, signs; the drain branch runs.

The window is human reaction time. At 12-second Ethereum slots, the 30 seconds in the reported case is about two to three blocks (illustrative arithmetic). ScamSniffer's recommendations were wallet-side freshness: refresh simulations at block cadence, force a refresh before critical actions, and show when a result has gone stale ([BleepingComputer](https://www.bleepingcomputer.com/news/security/new-web3-attack-exploits-transaction-simulations-to-steal-crypto/); [DeFiHackLabs](https://defihacklabs.substack.com/p/transaction-simulation-spoofing-a)). Refreshing shrinks the window but cannot close it: the attacker can always flip the flag in the same block as, and just ahead of, the victim's transaction if it can order transactions (see [[Fair Ordering]]).

Re-simulating against a *more final* block does not help either. Under the [[Fast Confirmation Rules|Fast Confirmation Rule]], `safe` sits one to two blocks behind the head ([[Fast Confirmation Rules]]); a simulation there is more stable against reorgs but strictly older, so the gap to execution gets longer, not shorter. Finality protects history, not the future state a pending transaction will meet.

### Enforced Simulation, Turning the Preview Into a Condition

The robust fix is to stop treating the preview as a forecast and make it a postcondition. MetaMask describes two tiers ([MetaMask](https://support.metamask.com/manage-crypto/transactions/simulations)):

| | Standard (offchain) | Enforced, "Added protection" (onchain) |
|---|---|---|
| Where checked | MetaMask server, before signing | Before signing and again on chain |
| If reality differs | Transaction does whatever the contract does | Transaction reverts; user pays the network fee |
| Red pill / spoofing | Vulnerable, "not guaranteed to match what happens onchain" | Preview "guaranteed to match what happens onchain" |
| Cost | No extra gas | Extra gas for the checks; MetaMask "does not collect any fee" |
| On by default for | Everyone with Basic Functionality on | MetaMask smart accounts on the extension, and interactions with non-trusted contracts |

**How the check is built.** MetaMask's extension source (code search, Dec 20, 2026) has an "enforced simulations" transaction container that builds a list of caveats from the simulation result, including a native-balance caveat whose recipient's native balance "must not decrease" beyond the simulated amount and ERC-20 balance-change caveats, with a configurable slippage ([metamask-extension, `app/scripts/lib/transaction/containers/enforced-simulations.ts`](https://github.com/MetaMask/metamask-extension)). Those caveats are the Delegation Framework's balance-change enforcers, each of which "ensures that the recipient's [token] balance has changed within the allowed bounds," either increased by at least or decreased by at most an amount ([MetaMask Smart Accounts Kit](https://docs.metamask.com/smart-accounts-kit/reference/delegation/caveats/)). The transaction is executed through the user's smart account under those caveats, so a mismatch reverts the whole thing. Reports describe the feature as covering EVM networks where MetaMask's EIP-7702 smart account is available, shipped by default in extension 13.45 ([Cryptonomist, Sep 18, 2026](https://en.cryptonomist.ch/2026/09/18/metamask-transaction-security/)).

This is the same move as a [[Leases and Fencing|fencing token]] or a compare-and-swap: don't trust that the world is still as you saw it, carry the expectation with the write and let the storage layer reject it. What it enforces is only what it measures: balance deltas in the listed assets. A change of rights with no balance delta, such as a new approval, passes through untouched, as in the table above (see [[Approval and Permit Phishing]]).

### Batches and EIP-7702

Smart accounts make batches normal. EIP-5792 (Final) gives dapps `wallet_sendCalls`, a list of `{to, data, value}` calls that the wallet may run atomically; a wallet "MAY reject the request if one or more calls in the batch is expected to fail, when simulated sequentially" ([EIP-5792](https://eips.ethereum.org/EIPS/eip-5792)). The spec does not require the wallet to show every call.

For simulation this means:

- **Simulate the batch, not the calls.** Call 2's effect depends on call 1's state, so per-call previews mislead; `eth_simulateV1` chains calls for this reason ([execution-apis](https://ethereum.github.io/execution-apis/api/methods/eth_simulateV1)).
- **Net effects hide rights.** An "approve then swap" batch can net to a fair trade while leaving an unlimited approval behind. The \$1.54 million EIP-7702 case needed no malicious delegate, only a batch the user didn't read (see [[EIP-7702 Delegation Phishing and Wallet Defenses]]).
- **The authorization itself previews as nothing.** Signing a delegation tuple changes no balance; the sweep happens on later incoming transfers, which no pre-sign simulation of this transaction can see.

Clear-signing metadata attacks the decoding half. ERC-7730 (Draft) is a JSON format, written by app developers, that tells wallets how to render calldata and typed messages (how descriptors are bound, attested and shipped: [[Approval and Permit Phishing#Clear Signing With ERC-7730|clear signing]]) and can be "parsed programmatically for transaction simulation"; a wallet must check the file's context constraints match what it is signing before trusting it ([ERC-7730](https://eips.ethereum.org/EIPS/eip-7730)).

### What Leaves the Wallet

Simulation is a privacy trade. A September 2026 study published through Ledger's research programme found Ledger's public software sends the initiating account, the encoded transaction and the network to the simulator, and that the destination and function selector alone can reveal intent ([Ledger N3XT, Sep 28, 2026](https://www.ledger.com/academy/series/n3xt/research-transaction-simulation-privacy-tradeoff)). On its 60-scenario test set (23 preset warnings):

| Strategy | Transactions sent out | Outcomes predicted | Warnings found |
|---|---|---|---|
| Local rules only | 0 | 0 of 60 | 11 of 23 |
| Full external simulation | 60 | 60 of 60 | 22 of 23 |
| Hybrid (send only when rules say so) | 39 | 39 of 60 | 23 of 23 |

The author stresses the set was synthetic and balanced, and the hybrid rule "not ready for real users" ([Ledger N3XT](https://www.ledger.com/academy/series/n3xt/research-transaction-simulation-privacy-tradeoff)). Light clients and state proofs can verify that a simulator used real state ([[Succinct Light Clients]], [[Authenticated Data Structures]]) but the provider still sees the request.

## ***Where It Is Now***

---

*As of December 20, 2026: simulation is a default wallet feature, the main wallet now enforces it on chain for smart accounts, the RPC method is standard, and the evasion problem is measured but only partly solved.*

- **MetaMask.** Standard previews on by default; enforced previews on 15 networks (Ethereum, Optimism, BNB, Polygon, Monad, HyperEVM, Sei, Tempo, MegaETH, Robinhood, Arc, Base, Arbitrum, Avalanche, Linea), on by default for smart accounts on the extension and for non-trusted contracts; all via "a centralized MetaMask server" and gated on Basic Functionality ([MetaMask](https://support.metamask.com/manage-crypto/transactions/simulations)). The September coverage said 13 networks at launch ([Cryptonomist](https://en.cryptonomist.ch/2026/09/18/metamask-transaction-security/)).
- **Vendors.** Blockaid powers MetaMask's alerts ([The Block](https://www.theblock.co/news/regulation/2024-02-20-metamask-blockaid-security-alerts-278156)); Blowfish is inside Phantom ([Phantom](https://phantom.com/learn/blog/phantom-acquires-blowfish)); Tenderly sells simulation APIs with realistic headers ([Tenderly](https://tenderly.co/blog/how-to-protect-wallet-users-from-the-red-pill-attack)).
- **Standards.** `eth_simulateV1` is in the execution-apis spec and offered by hosted providers ([execution-apis](https://ethereum.github.io/execution-apis/api/methods/eth_simulateV1); [Tenderly docs](https://docs.tenderly.co/node-rpc/guides/eth-simulatev1)). EIP-5792 is Final; ERC-7730 is Draft with an active 2.1.0 line ([EIP-5792](https://eips.ethereum.org/EIPS/eip-5792); [ERC-7730](https://eips.ethereum.org/EIPS/eip-7730)).
- **Measurement.** SimGuard found 4,224 transaction-simulation phishing contracts on Ethereum, BNB Smart Chain, Avalanche and Polygon, linked to 5,742 victim addresses and about \$3.48 million in losses (an upper bound); in a controlled test, "several tested previews displayed a positive estimate" for a transfer of a whole balance that returned 1 wei ([CryptoSlate on arXiv 2607.28747](https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/)). Not peer reviewed; the arXiv page itself was not read for this note.
- **Research detectors.** LLM-assisted pre-sign analysis (DeepTx, Oct 2025) simulates pending transactions and reasons over behavioural and UI features, reporting "high precision and recall" without public numbers in the abstract ([arXiv 2510.18438](https://arxiv.org/abs/2510.18438v2)).

## ***Trade-offs & Open Problems***

---

*Enforcement fixes balance outcomes, not rights; freshness shrinks races without ending them; every server-side check is also a disclosure.*

- **Postconditions vs coverage.** Enforced previews bound balance deltas in the assets the simulator saw. Approvals, permits, delegations and changes to positions in protocols (debt, collateral) are not balances, so they need decoding and policy instead.
- **Slippage vs false reverts.** Honest transactions drift too (prices, MEV). Tight bounds revert good swaps and waste gas; loose bounds leave room to steal. The slippage parameter in MetaMask's code is that trade made explicit.
- **Smart account required.** Enforcement rides on an EIP-7702 delegation to MetaMask's account. Users who won't upgrade, and chains without the account deployed, get only standard previews.
- **Freshness is a race.** Re-simulating every block narrows the spoofing window to one block; an attacker who can order transactions can still flip state just ahead of the victim ([[Fair Ordering]], [[Enshrined Proposer-Builder Separation]]).
- **Environment realism is unbounded.** Every block field, gas value, caller and future time is a possible tell. Multi-environment simulation multiplies cost; ERC-7562-style opcode bans are not available for arbitrary dapp contracts.
- **Privacy vs accuracy.** Full simulation sees everything; local rules miss half the warnings on the Ledger test set. Private simulation (in a TEE, or with hidden requests) is not deployed in any wallet found for this note.
- **Who renders the preview.** Simulation trusts the wallet's own UI and the vendor's verdict. WalletProbe found all 39 browser wallet extensions it tested could be abused to steal assets through component-level attacks ([arXiv 2504.11735](https://arxiv.org/abs/2504.11735)); a compromised renderer can show any preview it likes.

## ***Resources***

---

*Primary write-ups of the two attack classes and the wallet's own documentation first; measurement and standards after.*

- [ZenGo, Security vulnerability in popular web3 transaction simulation solutions: the red pill attack](https://zengo.com/?p=32399) (Mar 20, 2023)
- [Tenderly, How to protect wallet users from the Red Pill attack](https://tenderly.co/blog/how-to-protect-wallet-users-from-the-red-pill-attack) (Aug 10, 2023)
- [ScamSniffer write-up, Transaction Simulation Spoofing: A New Threat in Web3](https://defihacklabs.substack.com/p/transaction-simulation-spoofing-a) (republished by DeFiHackLabs) and [BleepingComputer coverage](https://www.bleepingcomputer.com/news/security/new-web3-attack-exploits-transaction-simulations-to-steal-crypto/) (Jan 10, 2025)
- [MetaMask, Transaction simulations](https://support.metamask.com/manage-crypto/transactions/simulations) and [Security alerts](https://support.metamask.com/configure/wallet/security-alerts)
- [MetaMask Smart Accounts Kit, Caveats reference](https://docs.metamask.com/smart-accounts-kit/reference/delegation/caveats/) (balance-change enforcers)
- [Decrypt, MetaMask adds wallet protections](https://decrypt.co/378117/metamask-adds-wallet-protections) (Sep 14, 2026) and [Cryptonomist](https://en.cryptonomist.ch/2026/09/18/metamask-transaction-security/) (Sep 18, 2026)
- [SimGuard preprint, arXiv 2607.28747](https://arxiv.org/abs/2607.28747) (Jul 30, 2026), via [CryptoSlate's summary](https://cryptoslate.com/researchers-just-uncovered-4200-malicious-smart-contracts-that-successfully-tricked-5700-victims-into-signing-away-their-crypto/) (Aug 3, 2026)
- [Ledger N3XT, Before the Signature: What Wallets Reveal When They Check a Transaction](https://www.ledger.com/academy/series/n3xt/research-transaction-simulation-privacy-tradeoff) (Sep 28, 2026; student research, Ledger does not vouch for conclusions)
- [Ethereum execution-apis, eth_simulateV1](https://ethereum.github.io/execution-apis/api/methods/eth_simulateV1) and [Tenderly's eth_simulateV1 guide](https://docs.tenderly.co/node-rpc/guides/eth-simulatev1)
- [EIP-5792: Wallet Call API](https://eips.ethereum.org/EIPS/eip-5792) (Final), [ERC-7730: Clear signing format](https://eips.ethereum.org/EIPS/eip-7730) (Draft), [ERC-7562: Validation scope rules](https://eips.ethereum.org/EIPS/eip-7562)
- [The Block, MetaMask integrates Blockaid security alerts](https://www.theblock.co/news/regulation/2024-02-20-metamask-blockaid-security-alerts-278156) (Feb 20, 2024); [Phantom acquires Blowfish](https://phantom.com/learn/blog/phantom-acquires-blowfish) (Nov 19, 2024)
- [Liu, Li and Li, DeepTx](https://arxiv.org/abs/2510.18438v2) (arXiv, Oct 2025); [Hu, He and Wang, WalletProbe](https://arxiv.org/abs/2504.11735) (arXiv, Apr 2025)

## ***Related Notes***

---

*The attacks simulation is meant to catch, the shared-list side of wallet defence, and the concurrency ideas (snapshots, validation, fencing) behind the fix.*

- [[Onchain Threat Monitoring and Shared Blocklists]] — identity-based detection and how verdicts reach wallets; this note is the behaviour-based, per-transaction side.
- [[EIP-7702 Delegation Phishing and Wallet Defenses]] — the delegation signature that previews as nothing, and the batch case.
- [[Approval and Permit Phishing]] — the permissions a balance preview can't show: allowances, permits, Permit2, clear signing and revocation.
- [[Address Poisoning and Lookalike Addresses]] — a send to the wrong address simulates perfectly; history checks catch it instead.
- [[Stablecoin Freezes and Issuer Blacklists]] — issuer blacklists as state that can change between preview and execution.
- [[Account Abstraction and Smart Accounts]] — ERC-7562's banned opcodes, the bundler's version of the red-pill problem.
- [[Upgradeable Contracts and Admin Keys]] — contracts whose code can change between preview and execution, and admin signers who approve what they can't read.
- [[DAO Governance Attacks]] — the same preview problem for a whole DAO: voters read a title, and encoded calls execute.
- [[Bundler and Paymaster Markets]] — operators who must simulate untrusted code before paying for it.
- [[Fast Confirmation Rules]] — what `safe` means, and why simulating there doesn't close the gap.
- [[Fair Ordering]] and [[Enshrined Proposer-Builder Separation]] — who decides whether the attacker's state flip lands first.
- [[MVCC and Version Garbage Collection]] and [[Distributed Transactions]] — snapshot reads and optimistic validation, the model for preview vs enforcement.
- [[Leases and Fencing]] and [[Idempotency and Exactly-Once Effects]] — carrying an expectation with a write so stale actors get rejected.
- [[Differential Testing of Consensus Clients]] — running one input under several implementations or environments to expose divergence.
- [[Succinct Light Clients]] and [[Authenticated Data Structures]] — verifying the state a remote simulator used.
- [[Deterministic Simulation Testing]] — the other meaning of simulation in this vault: testing whole systems under controlled time and faults.
- [[Offchain Resolution and CCIP-Read Gateways]] — contracts that choose a URL for the caller to fetch, an SSRF risk for servers that simulate untrusted code.
- [[Human-Readable Names and Homoglyph Attacks]] — recipient checks for ENS names (typosquats, changed records, dropcaught names) that simulation can't see.
