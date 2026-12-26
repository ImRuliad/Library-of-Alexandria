---
aliases:
  - XMSS Leaf Management
  - Leaf Reuse
  - leanXMSS Signing State
  - EIP-8310
  - EIP-8559
  - Validator Leaf Record
tags:
  - distributed-systems
  - frontier
  - cryptography
  - post-quantum
  - ethereum
  - proof-of-stake
  - key-management
  - operations
status: complete
sources:
  - https://github.com/leanEthereum/leanVM/issues/787
  - https://github.com/ethereum/consensus-specs/issues/5840
  - https://github.com/ethereum/consensus-specs/pull/5964
  - https://eips.ethereum.org/EIPS/eip-8310
  - https://github.com/ethereum/EIPs/pull/12836
  - https://github.com/ethereum/EIPs/pull/12825
  - https://eips.ethereum.org/EIPS/eip-8559
  - https://eips.ethereum.org/EIPS/eip-8519
  - https://eips.ethereum.org/EIPS/eip-8517
  - https://eips.ethereum.org/EIPS/eip-8483
  - https://eips.ethereum.org/EIPS/eip-8530
  - https://eips.ethereum.org/EIPS/eip-8558
  - https://eips.ethereum.org/EIPS/eip-3076
  - https://eips.ethereum.org/EIPS/eip-8499
  - https://github.com/leanEthereum/leanSig
  - https://github.com/ethstaker/ethstaker-deposit-cli/issues/831
  - https://github.com/ethpandaops/pq-devnets/issues/95
  - https://github.com/Consensys-Incorporated/teku/issues/12004
  - https://github.com/ethereum/lean-xmss-specs
  - https://ethresear.ch/t/distributed-validator-middlewares-and-post-quantum-signatures/26391
  - https://eprint.iacr.org/2026/2142
  - https://eprint.iacr.org/2026/2194
  - https://csrc.nist.gov/pubs/journal/2025/07/turning-hash-based-signatures-into-distributed-sig/final
  - https://eprint.iacr.org/2016/1042
  - https://eprint.iacr.org/2023/1905
  - https://www.rfc-editor.org/rfc/rfc10033
  - https://lighthouse-book.sigmaprime.io/validator_slashing_protection.html
  - https://ssv.network/blog/slashing-post-mortem-september-2025
  - https://discovery.ucl.ac.uk/10182345/1/sec17-matetic.pdf
  - https://docs.cosmos.network/sdk/latest/kms/remote-signing.md
  - https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718
  - https://pq.ethereum.org/updates/
  - https://pq.ethereum.org/plan/
created: 2026-12-25
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Seed Is Safe to Copy, the Record Is Not|The Seed Is Safe to Copy, the Record Is Not]]
    - [[#What Slashing Protection Already Does|What Slashing Protection Already Does]]
    - [[#How Bad Is One Reused Leaf|How Bad Is One Reused Leaf]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Two Ways to Pick a Leaf|Two Ways to Pick a Leaf]]
    - [[#Commit Before You Sign|Commit Before You Sign]]
    - [[#Why Slashing Protection Alone Is Not Enough|Why Slashing Protection Alone Is Not Enough]]
    - [[#Restores, Migrations and Refusing to Sign|Restores, Migrations and Refusing to Sign]]
    - [[#Starting Again Without a Record|Starting Again Without a Record]]
    - [[#Failover and Two Signers|Failover and Two Signers]]
    - [[#Distributed Validators|Distributed Validators]]
    - [[#Generating a Key With Four Billion Leaves|Generating a Key With Four Billion Leaves]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Ethereum's planned post-quantum validator keys are made of one-time keys, so the signer must remember forever which ones it has used. Losing or rewinding that memory can let someone else sign as the validator, which makes a small counter file as important as the key itself.*

- **The rule.** A leanXMSS key is a tree of $2^{32}$ one-time keys ("leaves"). Each leaf may sign one message, ever. Two different messages at one leaf leak enough of its secret to make forgery feasible ([[Hash-Based One-Time and Few-Time Signatures]]).
- **What changed in December 2026.** Early designs tied the leaf to the slot or epoch, so "never double-sign" and "never reuse a leaf" were nearly the same rule. The specs then dropped that check: verifiers accept a signature at any leaf and the signer picks leaves from a counter. The signer's own record is now the main protection ([EIPs PR 12825](https://github.com/ethereum/EIPs/pull/12825); [EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)).
- **Slashing protection is not enough.** It remembers blocks and attestations. Other duties use leaves too. A test on a local 8-node devnet found 26 pairs of different messages signed at one leaf, all on a duty that isn't slashable ([leanVM #787](https://github.com/leanEthereum/leanVM/issues/787)).
- **The safe recipe.** Write the leaf down durably before releasing the signature, move the record with the key, allow one live signer per leaf range, and refuse to sign when you can't show the record is current. If the record is lost, either skip far past anything it could have used or replace the key.
- **It's a storage and failover problem.** The cryptography is settled; the failures come from [[Backup and Point-in-Time Recovery|restores]], copied files, a second instance and a record that wasn't flushed. These are the same bugs as a rewound [[Leases and Fencing|fencing token]].
- **As of December 25, 2026** the formats are drafts. EIP-8559 (moving the record between clients) and ERC-8519 (the keystore) are the live ones; EIP-8310, the first proposal, is described as obsolete by the Ethereum Foundation's tracker.

## ***The Problem***

---

*A BLS validator key can be copied, backed up and restored freely; the only danger is two copies voting differently. A hash-based key adds a second danger that doesn't need a conflicting vote, and it breaks habits that operators have built up since 2020.*

EIP-8310 lists three assumptions about ordinary keystores that stop being true ([EIP-8310](https://eips.ethereum.org/EIPS/eip-8310)):

| Habit with BLS keys | Why it was fine | What happens with a stateful key |
|---|---|---|
| The key file never changes | A BLS key has no memory | The key's state advances with every signature |
| Copy the file wherever you need it | Copies are identical | Two copies signing on their own will use the same leaves |
| Restoring a backup is always safe | Nothing in it goes stale | An old backup rewinds the counter and the next signature reuses a leaf |

The failure is also quieter. If two BLS copies sign conflicting votes, the chain sees it and slashes the validator. A reused leaf causes no error and no penalty by itself. EIP-8310 describes it as potentially silent and catastrophic, with nothing to alert the operator.

And the damage reaches further. A leaf broken by two harmless messages can be used to sign a harmful one. Because verifiers no longer tie leaves to duties, a leaf spent twice on a routine announcement can carry a forged attestation, and a forged attestation that conflicts with a real one gets the validator slashed. That was the worry raised on December 4: that two different messages at one leaf could let an attacker forge slashings ([leanVM #787](https://github.com/leanEthereum/leanVM/issues/787)).

**This isn't hypothetical behaviour.** Operators already run keys twice by accident. On September 10, 2025, 39 validators in one SSV cluster were slashed after their owner, Ankr, left the same keys active in a second setup during maintenance ([SSV post-mortem](https://ssv.network/blog/slashing-post-mortem-september-2025)). With stateful keys the same mistake would also have put two signers on one counter.

## ***Foundations***

---

*Three ideas are needed: which part of a stateful key can be backed up, what today's slashing-protection database records, and how much security is actually lost when a leaf is used twice.*

### The Seed Is Safe to Copy, the Record Is Not

A stateful validator key has two parts with opposite rules.

| | Seed | Leaf record |
|---|---|---|
| What it is | 32 secret bytes that regenerate the whole tree | Which leaves have been used |
| Size | Fixed | A counter, or a list of ranges |
| Secret? | Yes | No, but it must not be altered |
| Changes? | Never | With every signature |
| Old copy | As good as new | Dangerous |
| Lost | Key is gone, unless derived from a mnemonic | Key exists but can't safely sign |

EIP-8310 names the two operations this creates. **Recover** means rebuilding the key from its seed: always safe, needs only the file. **Resume signing** needs the latest record and is unsafe from the file alone ([EIP-8310](https://eips.ethereum.org/EIPS/eip-8310)). ERC-8517, which derives validator seeds from a mnemonic, makes the same point: restoring the key is safe, but the seed doesn't record which leaves have signed ([ERC-8517](https://eips.ethereum.org/EIPS/eip-8517)).

The invariant fits on one line. For a key with leaves $0 \dots 2^{32}-1$, let $R_i$ be the set of distinct messages for which a signature at leaf $i$ has ever left the signer, on any machine:

$$\forall i:\; |R_i| \le 1$$

*In plain English:* each leaf is tied to at most one message for the life of the key, counted across every copy of it.

*Worked example.* Signing message $m$ at leaf 7 and sending it twice is fine: $R_7 = \{m\}$. leanXMSS signing in the current tools is deterministic, so the same message at the same leaf gives the same bytes ([deposit-cli #831](https://github.com/ethstaker/ethstaker-deposit-cli/issues/831)). Signing $m'$ at leaf 7 on a second machine makes $R_7 = \{m, m'\}$, and the leaf is burned, even though each machine used it only once.

### What Slashing Protection Already Does

Validator clients keep a small database of what they've signed. [EIP-3076](https://eips.ethereum.org/EIPS/eip-3076) (October 2020) defines a JSON file for moving it between clients. For each key it lists signed blocks (by slot) and signed attestations (by source and target epoch), and it sets rules for the importer: refuse any block at or below the lowest imported slot, and any attestation at or below the lowest imported target, unless it repeats the same message.

It comes in two strengths. A *complete* database keeps every message. A *minimal* one keeps only the newest block and attestation, a high-water mark: anything at or below it is refused. Leaf records borrow both ideas.

Two of its operating rules carry straight over:

- **A missing database stops the client.** Lighthouse "will refuse to start if it finds validator keys that are not registered". Its docs call the flag that recreates an empty database "incredibly dangerous" ([Lighthouse](https://lighthouse-book.sigmaprime.io/validator_slashing_protection.html)).
- **It only protects one machine.** If the key runs in two places, "the slashing protection database cannot protect you in this case" ([Lighthouse](https://lighthouse-book.sigmaprime.io/validator_slashing_protection.html)).

Cosmos-style chains do the same thing one level lower: the remote signer keeps a last-signed file per chain and refuses anything at or below that height, round and step. Their docs also advise "never to run two signers for the same key" ([Cosmos KMS](https://docs.cosmos.network/sdk/latest/kms/remote-signing.md)).

### How Bad Is One Reused Leaf

A leaf is a Winternitz one-time key: a row of hash chains. A signature reveals each chain at the position the message picks, and anyone can walk a chain *forward*. See [[Hash-Based One-Time and Few-Time Signatures#Winternitz: Hash Chains and the Checksum|Winternitz chains]] for the mechanics.

With one signature, a forger is stuck, because leanXMSS only accepts messages whose digits add up to a fixed target. Raising one digit means lowering another, and lowering means walking a chain backwards. With two signatures, the forger holds the *lower* of the two positions on every chain, and has slack. It can now search for a third message whose digits are all at or above those minimums:

$$z_j \ge \min(x_j, y_j)\ \text{for every chain } j, \qquad \sum_j z_j = T$$

*In plain English:* two signatures give the attacker a lower floor on every chain, and any message above the floor on all chains can be signed.

*Worked example* (this note's simulation, 300 random draws per row, not a published figure). The December 2026 parameters are 80 chains, base 4 and target sum 160 ([lean-xmss-specs](https://github.com/ethereum/lean-xmss-specs)). I drew random valid messages, took the lowest position on each chain and counted exactly what share of random digests a forger could sign. (The spec lists the parameters as `v=80, w=4, T=160` without defining them. Reading them this way gives a verifier $240 - 160 = 80$ chain hashes, plus 32 tree hashes and 2 more, which matches the 114 Keccak calls it reports.)

| Signatures at one leaf | Median digests a forger must try | Middle 90% of cases |
|---|---|---|
| 1 | $2^{160}$ | same |
| 2 | about $2^{72}$ | $2^{66}$ to $2^{79}$ |
| 3 | about $2^{49}$ | $2^{44}$ to $2^{55}$ |
| 4 | about $2^{38}$ | $2^{35}$ to $2^{42}$ |

At $10^{12}$ hashes per second, $2^{72}$ takes about 150 years, $2^{49}$ about 9 minutes, and $2^{38}$ a fraction of a second. So a second signature removes most of the safety margin, and a third or fourth removes all that's left. Restoring the same old backup twice is an easy way to get to three.

Published work agrees on the shape:

- **Devnet measurement.** For the 26 reused pairs in leanVM #787, under an earlier parameter set, the estimated work to forge a chosen message ran from about $2^{50.7}$ to $2^{68.4}$ Keccak calls, with a median near $2^{59}$. At $10^{12}$ hashes per second that is about half an hour for the cheapest and a week for the median. It was arithmetic; nobody built a forger ([leanVM #787](https://github.com/leanEthereum/leanVM/issues/787)).
- **Classic Winternitz.** Groot Bruinderink and Hülsing found that typical parameters give no reasonable security after two messages ([2016/1042](https://eprint.iacr.org/2016/1042)). Fluhrer corrected their probabilities in 2023: the average case is somewhat better than they said and the unlucky tail is worse, and reuse still has to be avoided ([2023/1905](https://eprint.iacr.org/2023/1905)).

## ***How We Got Here***

---

*For nearly two years the plan was that slashing rules would look after the leaves. In a few weeks of late 2026, once real clients ran the scheme, the design moved to signer-chosen leaves and the state problem became an operations problem.*

```mermaid
timeline
    title From slot-tied leaves to a signer-kept record
    2020 : EIP-3076, slashing protection interchange (Oct)
    2025 : Hash-based multi-signatures for Ethereum, one signature per epoch (Jan)
         : 39 validators slashed after keys ran twice (Sep)
    2026 : EIP-8310, keystore for stateful keys (Jun)
         : RFC 10033, state and backup management (Sep)
         : PRAWNS threshold signing, and an impossibility result (Sep)
         : leanVM 787, proofs don't bind the leaf (Nov 18)
         : ERC-8517 and ERC-8519, seeds and keystores (Nov)
         : Specs accept any leaf, signers use a counter (Dec 4 to 6)
         : Devnet test finds 26 reused leaves (Dec 6)
         : EIP-8559, signing history with leaf ranges (Dec 14)
         : PQ Orbit chosen as the lead change for Izar (Dec 22)
```

- **2025: the slot does the work.** The research design indexed keys by epoch and treated signing twice in an epoch as punishable misbehaviour, so the consensus rule covered the signature scheme too ([[Post-Quantum Signature Aggregation#Synchronized Signatures and Why Statefulness Fits Validators|synchronized signatures]]).
- **June 2026: the first keystore.** EIP-8310 separated two modes: *synchronized* (the leaf follows from the slot or epoch, and the slashing database is the authority) and *counter* (a free-running counter in its own store, meant for duties with no slot, such as builder bids).
- **November 18: the check turns out not to exist.** The consensus spec expected aggregate proofs to confirm which leaf each signature used. leanVM's proofs only cover the public key and message ([consensus-specs #5840](https://github.com/ethereum/consensus-specs/issues/5840); [leanVM #787](https://github.com/leanEthereum/leanVM/issues/787)).
- **December 4 to 6: the spec changes instead.** A consensus-layer call agreed to stop enforcing the leaf. The `pq` spec branch dropped the check, then replaced slot-derived leaves with a counter that only goes up, kept alongside slashing-protection data ([EIPs PR 12825](https://github.com/ethereum/EIPs/pull/12825)). One argument for it: signer-chosen leaves make distributed validators "much more practical" ([leanVM #787](https://github.com/leanEthereum/leanVM/issues/787)).
- **December 6: the bill arrives.** The devnet test showed leaves being reused through ordinary operations. Its author pointed out that with any leaf able to sign any message, leaf management in the validator client is the only protection left against forged votes.

## ***How It Works***

---

*The parts below are the pieces of a safe signer: how it picks a leaf, when it writes that down, what else has to be covered besides votes, and what to do when the record is stale, missing or shared.*

### Two Ways to Pick a Leaf

| | Slot-derived ("synchronized") | Counter |
|---|---|---|
| Leaf | A fixed function of slot or epoch, plus duty type | Next unused number |
| Where safety comes from | Not signing two messages for one duty | The counter never going back |
| Verifier can check it | Yes | No, any leaf is accepted |
| Lost record | Partly recoverable: old slots are never signed again | Not recoverable from the key |
| Duties with no slot (exits, registrations, builder bids) | Need reserved ranges | Handled the same way |
| Pruned keys | Leaves are scattered, so pruning is hard | Leaves start at 0, so a short range works |
| Clock | Must be right | Not needed |

The pruning row was a practical driver. The old layout placed attestations from leaf $2^{15}$ and other duties above $2^{15} + 2^{29} + 2^{30}$, which no single short range covers ([pq-devnets #95](https://github.com/ethpandaops/pq-devnets/issues/95)).

Signers can still *choose* to use the epoch when picking a leaf, and there's a good reason to: see [[#Starting Again Without a Record|starting again without a record]].

### Commit Before You Sign

EIP-8310's ordering, which matches [RFC 10033](https://www.rfc-editor.org/rfc/rfc10033)'s rule that a system "must not release a signature without irrevocably and correctly updating the state":

```mermaid
sequenceDiagram
    participant BN as Beacon node
    participant S as Signer
    participant D as Disk (record)
    BN->>S: sign this message
    S->>S: slashing check, then pick leaf 5001
    S->>D: next leaf = 5002, message root
    D-->>S: flushed to stable storage
    S->>S: compute signature at leaf 5001
    S-->>BN: release signature
    Note over S,D: crash before the flush: nothing was released, leaf 5001 is still free
    Note over S,D: crash after the flush: leaf 5001 is wasted, never reused
```

This is [[Write-Ahead Logging|write-ahead logging]] with one record. The flush has to be real: a write that sits in the operating system's cache can vanish on power loss, which is the subject of [[Crash Consistency]]. Lost leaves cost nothing here because there are four billion of them.

*Worked example: batching the flush* (this note's arithmetic). A host with 1,000 validators, each using about 8 leaves per epoch (the devnet planning figure from [pq-devnets #95](https://github.com/ethpandaops/pq-devnets/issues/95)), makes 8,000 signatures per 384 seconds, about 21 flushes per second if each is separate. Reserving 64 leaves at a time per key cuts that to about 1 flush every 3 seconds. A crash then wastes up to 64 leaves per key: at one crash a day, about 23,000 leaves a year out of $2^{32}$. RFC 10033 calls this interval reservation.

### Why Slashing Protection Alone Is Not Enough

A commenter on the PQ Orbit thread put it directly: "conventional slashing protection alone is insufficient: leaf reuse can originate from non-slashable duties" ([Magicians, Dec 11](https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718)). The slashing database holds two kinds of message. Every kind uses leaves:

| Message | In the slashing database? | Uses a leaf? |
|---|---|---|
| Block proposal | Yes | Yes |
| Attestation | Yes | Yes |
| Proposer preferences | No | Yes |
| Payload timeliness vote | No | Yes |
| Aggregation duty, where the design has one | No | Yes |
| Voluntary exit | No | Yes |
| Key registration proof ([EIP-8483](https://eips.ethereum.org/EIPS/eip-8483)) | No, often signed by another tool | Yes |
| Builder bid (separate builder key) | No | Yes |

The devnet test shows how this fails. All 26 reused pairs were on proposer preferences, and the causes were ([leanVM #787](https://github.com/leanEthereum/leanVM/issues/787)):

1. A key was imported while the client was running, and its record wasn't saved before a restart.
2. A second instance ran with the same key, including with doppelganger protection on.
3. Two instances shared one data directory.

Plain crash-and-restart cycles never reused a leaf, so the basic write-ahead path worked. The gaps were around it.

**Doppelganger protection needs widening.** The feature makes a starting client listen for a few epochs to see whether its key is already active elsewhere. Clients held back only slashable messages in that window, so preferences still went out, each on a leaf the other copy might use. A proposed spec change (December 6) asked for four rules: make the record durable before release, stop two processes using one key (a lock was only a SHOULD), create a record for keys imported at runtime, and hold back *every* message while listening. Its author closed it the next day as too much text ([consensus-specs #5964](https://github.com/ethereum/consensus-specs/pull/5964)).

**The reverse also holds.** A perfect leaf record doesn't replace slashing protection. A counter signer can sign two conflicting votes on two fresh leaves with no cryptographic harm at all, and still be slashed. [EIP-8559](https://eips.ethereum.org/EIPS/eip-8559) keeps both sets of rules for that reason.

### Restores, Migrations and Refusing to Sign

The general rule is to stop when you can't tell. From the same thread: "Where freshness cannot be established, signing must stop until safe continuation is established." EIP-8310 turned that into requirements: importing a stateful key with an empty record must be a hard error, and an implementation must detect a counter that has gone backwards and refuse to sign until it's reconciled.

Being offline is cheap by comparison. A missed attestation costs roughly what a correct one would have earned ([[Validator Reward Design and Anti-Correlation Penalties]]). A forged slashable vote can cost the validator its place.

**Moving between clients: EIP-8559** (Manu Nalepa, draft, created December 14). It extends the EIP-3076 file, as version 6, with a list of used leaf ranges per key:

```json
{
  "pubkey": "0x…",
  "used_leaf_ranges": [
    { "first": "0", "last": "0" },
    { "first": "32768", "last": "35776" }
  ],
  "signed_blocks": [ { "slot": "96250" } ],
  "signed_attestations": [ { "source_epoch": "3007", "target_epoch": "3008" } ]
}
```

(Shortened from the EIP's own example.) Its rules ([EIP-8559](https://eips.ethereum.org/EIPS/eip-8559)):

- Ranges must cover every leaf the key *may* have used, including ones reserved for a signature that might have gone out. Over-reporting is safe; under-reporting isn't.
- Export and import only while the signer is stopped.
- A client that exported a key's history must not sign with it again unless it first imports the history back. The right to sign moves with the file, like a [[Leases and Fencing|lease]] being handed over.
- A tool that signs a registration proof must output a file that includes the leaf it used.
- The version number is 6 so that an old client rejects the file instead of misreading it.

What it leaves out matters too. The file isn't authenticated, so anyone who can edit it can shrink a range. It defines no merge rule for combining a file with existing local history. And records for duties such as proposer preferences aren't transferred, only the leaves they used.

**Two files for one key.** A bug report against the ethstaker deposit tool (December 18) shows a failure that no lock can catch. Creating a key writes an *empty* history file. Registering the key signs a proof at leaf 0 and writes an *updated* file. If the operator imports the first file, the client's first vote also uses leaf 0. The report calls this the most likely case. The issue was closed on December 23 with a linked commit that signs the proof at a leaf near the top of the tree, far from where a counter starts ([deposit-cli #831](https://github.com/ethstaker/ethstaker-deposit-cli/issues/831)). That's a neat fix: when you can't guarantee that everyone reads the right file, arrange the numbers so that reading the wrong one does no harm.

**Backups.** Back up the seed or mnemonic once. Don't schedule backups of the record in the hope of restoring them: a nightly copy is up to a day of signatures behind by the time it's needed. VM snapshots and live clones carry the same risk, which RFC 10033 calls out by name; compare [[Database Branching and Zero-Copy Clones]] and [[Time in Virtual Machines]].

### Starting Again Without a Record

Sometimes the record is simply gone. A pure counter can't be rebuilt from the key, so there are three options.

1. **Replace the key.** Clean, but the current PQ Orbit draft has "no way for a validator or builder to change its key after the fork" ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)). Before the fork, a new registration can replace it.
2. **Rebuild the record from public data.** Signatures carry their leaf index, so the chain shows many of the used leaves. It isn't complete: messages that were signed but never included, or only gossiped, are missing. *This is this note's reasoning; no source read proposes it.*
3. **Jump ahead by the clock.** If leaves were laid out by *signing epoch* from the start, everything below "two epochs from now" is the only region the lost record could have touched.

Option 3 is the interesting one, and an old trick: after its 2017 restore GitLab bumped every database sequence by 100,000 to clear anything the lost data might have used ([[Global ID Generation]]). Obol's reviewer proposed it for EIP-8310 and its author accepted it as optional: a signer with no record may set each range's floor to the leaf for `current_epoch + 2`, under four conditions. Two that the discussion names are that leaves are indexed by the epoch in which they're *signed*, not the epoch the duty is for, and that no earlier clock ran an epoch or more fast ([EIPs PR 12836](https://github.com/ethereum/EIPs/pull/12836)).

$$\text{leaf} = e \cdot K + c, \qquad 0 \le c < K$$

where $e$ is the signing epoch, $K$ the leaves set aside per epoch and $c$ a counter that restarts each epoch.

*In plain English:* time picks the block of leaves and a small counter picks the one inside it, so a signer that has lost everything only has to wait for a block nobody can have touched.

*Worked example* (this note's numbers, illustrative). Let $K = 1{,}024$. The tree then lasts $2^{32} / 1{,}024 = 4{,}194{,}304$ epochs, about 51 years at 6.4 minutes each. A signer dies in epoch 500,000 having used leaves 512,000,000 to 512,000,006, and its disk is lost. The replacement starts in the same epoch, sets its floor at epoch 500,002, leaf 512,002,048, and waits. It's back within about 13 minutes with no reuse. If the *old* machine's clock had been three epochs fast, it would already have signed in that block, which is why the clock condition is there ([[Securing Time]], [[Clock Synchronization]]).

*Why not index by duty epoch?* Some duties are signed ahead of time. A message about epoch 500,003 signed in epoch 500,001 would sit in a block the replacement thinks is untouched. The EIP author gave a counterexample along these lines.

### Failover and Two Signers

An ordinary high-availability pair is the worst setup for this key: two machines, one key, and a network fault that makes each think the other is dead. There are four ways out.

| Approach | How it stays safe | Cost |
|---|---|---|
| Cold standby | Stop the old signer, export, import, start | Minutes offline; needs proof that the old one is stopped |
| Split ranges | Each signer owns separate leaves; a range is never lent to two signers | Protects leaves only, so both can still cast conflicting votes |
| Shared record | One strongly consistent store grants leaves and duties | The store becomes a dependency of every signature |
| Threshold signing | No single machine can sign | See [[#Distributed Validators\|below]] |

Split ranges deserve the warning. EIP-8310 allows them so that several signers avoid a global lock, and says an exhausted range must cause refusal, never borrowing. They solve $|R_i| \le 1$ exactly as [[Global ID Generation|handing out ID blocks]] does. But an active-active pair can still sign two different votes for one epoch, on two perfectly fresh leaves, and be slashed. Leaves can be partitioned; the *duty* can't.

**Can hardware hold the counter?** A record on disk can be rolled back by whoever controls the disk. RFC 10033 recommends dedicated hardware because rollback-resistant counters are hard to build in software. The usual counters are weak, though. The ROTE paper measured SGX counters at 80 to 250 ms per increment and wearing out after about a million writes, and reported TPM counters limited to one increment every 5 seconds or so ([Matetic et al., USENIX Security 2017](https://discovery.ucl.ac.uk/10182345/1/sec17-matetic.pdf)). ROTE's answer is a [[Replication|replicated]] counter kept in the memory of several enclaves, with updates around 2 ms on a local network. Its quorum sizes follow $n = f + 2u + 1$ for $f$ compromised and $u$ unresponsive machines, fewer than Byzantine agreement needs because the enclave being protected is trusted ([[Hybrid Fault Models]], [[Confidential Computing]]).

*Worked example* (this note's arithmetic). One validator at 8 leaves per epoch makes about 657,000 signatures a year. At about a million writes, an SGX counter bumped once per signature lasts about a year and a half. Bumping it once per 64-leaf reservation stretches that to about a century.

### Distributed Validators

Distributed validators split one key among several operators so that, say, any 3 of 4 can sign. BLS makes that easy because partial signatures add up. Hash-based signatures don't add, and a stateful key now has a record on every operator.

**Signing is hard in principle.** Kondi and Kumar showed that for standard schemes such as XMSS and SLH-DSA, threshold signing beyond a certain number of signers can't treat the hash as a black box; for Winternitz even two parties can't ([2026/2194](https://eprint.iacr.org/2026/2194)). Two ways around it move the work to key generation:

- **Kelsey, Lang and Lucks (2025).** A trusted dealer splits an LMS or XMSS key among trustees and publishes a large reference value; an untrusted aggregator gathers shares in two round trips. A useful side effect: accidental leaf reuse needs several trustees to fail the same way ([CiC 2025](https://csrc.nist.gov/pubs/journal/2025/07/turning-hash-based-signatures-into-distributed-sig/final)).
- **PRAWNS (Boneh, Bünz and others, September 2026).** Uses threshold pseudorandom functions. The result is an ordinary signature, and operators can be added or removed without changing the public key. The abstract says it has no efficient distributed key generation ([2026/2142](https://eprint.iacr.org/2026/2142)).

**Obol's design (December 10 to 15, 2026)** builds on PRAWNS ([ethresear.ch](https://ethresear.ch/t/distributed-validator-middlewares-and-post-quantum-signatures/26391)):

- The leaf follows deterministically from the epoch, so operators needn't agree on a counter. Rarer duties get their own regions.
- The operators run consensus on what to sign first. Only then do they reveal the shared randomness that fixes chain positions, and each validator client writes the decided message to its record before releasing its share.
- A retry of the same message at the same leaf is allowed with a different set of operators. Anything else is refused.
- An operator that restores from backup opens in recovery mode: it waits out the current and next epoch before attesting, and takes rarer duties' counters from a cursor signed by the cluster.
- Key generation without a dealer is heavy. At 3-of-4, a three-year key was extrapolated to about 400 GB of traffic per operator with 144-bit parameters. A dealer avoids that, but the dealer has held the whole key.

**How many records can be wrong?** Two groups of $t$ out of $n$ share at least $2t - n$ members. If at least one shared member has an honest, current record, it refuses the second message. So reuse is prevented while fewer than $2t - n$ operators are corrupt or rolled back ([EIPs PR 12836](https://github.com/ethereum/EIPs/pull/12836)). This is the [[Byzantine Fault Tolerance|quorum intersection]] argument from consensus, applied to a counter.

*Worked example* (this note's arithmetic).

| Cluster | $2t - n$ | Stale or corrupt records it survives |
|---|---|---|
| 3 of 4 | 2 | 1 |
| 5 of 7 | 3 | 2 |
| 7 of 10 | 4 | 3 |
| 2 of 4 | 0 | none: two separate pairs can sign different messages at one leaf |

In a 3-of-4 cluster, one operator restoring an old backup is harmless. Two operators hosted on the same platform and rolled back by the same snapshot restore are not, so failure independence matters as much here as in [[Failure Models|any replicated system]].

### Generating a Key With Four Billion Leaves

The public key is the root of a tree over all $2^{32}$ leaves, and computing it means generating all of them. The devnet planning issue puts a full key at $237 \times 2^{32}$ hash permutations: hours on one core per validator, and months for 65,536 validators even on a GPU ([pq-devnets #95](https://github.com/ethpandaops/pq-devnets/issues/95)). Three responses:

- **Tree cache.** ERC-8519 lets a signer keep one level of the tree in a separate file. The nodes are public, and the signer checks that they hash up to the public key. A cache at level 16 is $2 + 20 \times 2^{16} = 1{,}310{,}722$ bytes, after which signing only needs to rebuild a small part of the tree ([ERC-8519](https://eips.ethereum.org/EIPS/eip-8519)).
- **Background preparation.** The research library leanSig keeps a prepared window of epochs and asks callers to advance it once half has passed ([leanSig](https://github.com/leanEthereum/leanSig)).
- **Pruned keys.** Generate only leaves 0 to $2^b - 1$. For $b = 18$ that takes about 4 seconds on one core. Verification is unchanged. This suits devnets, because the key runs out.

*Worked example: how long a pruned key lasts* (this note's arithmetic). At 8 leaves per epoch, $2^{18}$ leaves last 32,768 epochs, about 146 days. If a client instead uses one leaf per *slot*, $2^{16}$ leaves last 9 days, the figure that made orb-devnet-0 move to $2^{20}$ (about 146 days). Teku briefly still expected the old range and refused to load the new keys ([Teku #12004](https://github.com/Consensys-Incorporated/teku/issues/12004)). A full key at 8 per epoch lasts over 6,000 years, so running out isn't the concern; the size buys room to waste leaves and leave gaps.

Pruning adds its own trap. The spec says one key per seed, never two keys from one seed with different ranges ([lean-xmss-specs](https://github.com/ethereum/lean-xmss-specs)). The likely reason (this note's reading) is that both trees would contain the same leaf secrets, so leaf 5 of one key is leaf 5 of the other.

## ***Where It Is Now***

---

*As of December 25, 2026: the counter design is in the development specs and running on devnets, the file formats are drafts that don't fully agree with each other, and mainnet use is at least months away.*

| Piece | Status (Dec 25, 2026) | Source |
|---|---|---|
| PQ Orbit ([[Orbit and Validator Set Rotation\|EIP-8558]]) | Named lead change for the Izar fork on December 22; activation date open, plan says Q1/Q2 2027 | [updates](https://pq.ethereum.org/updates/), [plan](https://pq.ethereum.org/plan/) |
| Any-leaf rule | In EIP-8558. In the `pq` spec branch since early December. The published EIP-8530 page still describes slot-derived leaves; the update was still an open pull request when last seen (December 7 copy) | [EIP-8530](https://eips.ethereum.org/EIPS/eip-8530), [PR 12825](https://github.com/ethereum/EIPs/pull/12825) |
| EIP-8559, signing history | Draft | [EIP-8559](https://eips.ethereum.org/EIPS/eip-8559) |
| ERC-8519 keystore, ERC-8517 seeds | Drafts, used by the devnet tools. The keystore holds no signing state, and a tool that restores one must not sign without the key's history | [ERC-8519](https://eips.ethereum.org/EIPS/eip-8519) |
| EIP-8310 keystore | Still marked Draft. The EF tracker calls the design obsolete, and the author of its last update said the same | [updates](https://pq.ethereum.org/updates/), [PR 12836](https://github.com/ethereum/EIPs/pull/12836) |
| Key registration ([EIP-8483](https://eips.ethereum.org/EIPS/eip-8483)) | Draft. Proof accepted at any leaf since December 13 | [updates](https://pq.ethereum.org/updates/) |
| orb-devnet-0 | Live since December 17 | [updates](https://pq.ethereum.org/updates/) |
| Signature format | 2,264 bytes, starting with the 4-byte leaf index; 40-byte public key | [EIP-8483](https://eips.ethereum.org/EIPS/eip-8483) |

- **The drafts disagree on leaf 0.** EIP-8558 says a registered key "has signed its proof of possession at leaf 0", so its signer starts at leaf 1. EIP-8483 now accepts any leaf, and the main deposit tool appears to have moved to a high one. A signer that assumes leaf 1 is the first free leaf is right only if the tool used leaf 0 and nothing else.
- **Registration raises the stakes early.** Validators must register before Izar, months before the keys vote. EIP-8483 lists ways a leaf can be spent twice in that period: one key registered for two validators, the same key used on a testnet and mainnet, or a stuck transaction signed again with fresh randomness.
- **Outside Ethereum.** Bitcoin's SHRINCS draft takes the opposite approach: if the state is in doubt, fall back to a larger stateless signature under the same key ([[Hash-Based One-Time and Few-Time Signatures#Hybrids: Stateful With a Stateless Fallback|SHRINCS]]). ERC-8499, for Ethereum *accounts*, forbids signing with any stateful key that can be rebuilt from a recovery phrase alone ([ERC-8499](https://eips.ethereum.org/EIPS/eip-8499)).

## ***Trade-offs & Open Problems***

---

*Letting the signer choose leaves made the protocol simpler and distributed validators workable, and moved the whole burden onto operators and client code. Most open questions are about who notices when that goes wrong.*

| Choice | Gains | Costs |
|---|---|---|
| Any leaf valid | Simple verifier; short pruned keys; distributed validators | Nothing on chain limits what a broken leaf can sign |
| Leaf tied to slot and duty | A forgery is confined to one duty; the slashing record nearly covers it | Reserved ranges for odd duties; proofs must bind the leaf |
| Pure counter | Dense, easy to count | A lost record can't be recovered |
| Epoch block plus counter | Restart without a record after a short wait | Trusts the clock; needs a longer key |
| Refuse when unsure | No forgery | Missed duties, and pressure to override |

- **No recovery path after the fork.** Whether a validator can rotate its key after Izar is listed as undecided in EIP-8558. Without rotation, one confirmed reuse leaves the operator with a weakened key and only an exit to choose.
- **Detection could be public.** Every signature carries its leaf index, so anyone could index (public key, leaf) pairs and flag a repeat, as [[Authenticated Data Structures|transparency logs]] do for certificates. A local signer could check itself the same way. *This is this note's suggestion; I didn't find a deployed monitor.*
- **The override flag.** Lighthouse's "incredibly dangerous" reset flag exists because operators sometimes need it. The leaf version of that flag is worse, since the harm is delayed and silent. The jump-ahead rule may be the best answer because it gives stuck operators a safe thing to do.
- **Correlated rollback.** Quorum arguments assume records fail separately. A cloud snapshot restored across a fleet, or a client bug that skips a flush, breaks many at once. The devnet causes were software paths shared by every user of that client.
- **Hardware signers.** A counter in a remote signer or HSM protects against a compromised host but makes failover harder, since the state can't be exported freely.
- **Testing.** The failures found so far sit at the edges (runtime import, shared directories, the wrong file), which is the territory of [[Fault Injection and Chaos Engineering]] and [[Deterministic Simulation Testing]]. A useful test asserts $|R_i| \le 1$ across all signers while instances are killed, cloned and restored.

**An operator's checklist, from the sources above:**

1. Back up the seed or mnemonic. Treat the leaf record as live state, not as a backup item.
2. Import the history file that the registration tool wrote *last*.
3. Run one signer per key. Before starting a second, make sure the first is stopped, not merely unreachable.
4. Never snapshot, clone or restore a machine that signs.
5. Use a separate key for each validator, builder and network.
6. If you can't show the record is current, stay offline and find out.

## ***Resources***

---

*Start with leanVM issue 787 for what actually went wrong, then EIP-8559 for the current format and RFC 10033 for the general patterns. The Obol post is the best account of the threshold case.*

**What went wrong**
- [leanVM issue #787](https://github.com/leanEthereum/leanVM/issues/787) and [consensus-specs #5840](https://github.com/ethereum/consensus-specs/issues/5840): the missing leaf check, the devnet reuse test and the forgery estimate (Nov to Dec 2026). The test comments are marked as drafted by an AI assistant.
- [ethstaker-deposit-cli #831](https://github.com/ethstaker/ethstaker-deposit-cli/issues/831): two history files for one key (Dec 2026).
- [SSV's September 2025 slashing post-mortem](https://ssv.network/blog/slashing-post-mortem-september-2025): keys active in two setups.

**Specifications**
- [EIP-8559](https://eips.ethereum.org/EIPS/eip-8559), [ERC-8519](https://eips.ethereum.org/EIPS/eip-8519) and [ERC-8517](https://eips.ethereum.org/EIPS/eip-8517): signing history, keystore and seed derivation (Nalepa, Nov to Dec 2026).
- [EIP-8310](https://eips.ethereum.org/EIPS/eip-8310) and its [last update](https://github.com/ethereum/EIPs/pull/12836): the clearest statement of the principles, though superseded in practice.
- [EIP-8558](https://eips.ethereum.org/EIPS/eip-8558), [EIP-8530](https://eips.ethereum.org/EIPS/eip-8530), [EIP-8483](https://eips.ethereum.org/EIPS/eip-8483): the consensus and registration side.
- [EIP-3076](https://eips.ethereum.org/EIPS/eip-3076): slashing protection interchange, 2020.
- [consensus-specs #5964](https://github.com/ethereum/consensus-specs/pull/5964): the closed attempt to make leaf protection mandatory.
- [lean-xmss-specs](https://github.com/ethereum/lean-xmss-specs): current parameters.

**State management and one-time key reuse**
- [RFC 10033](https://www.rfc-editor.org/rfc/rfc10033): State and Backup Management for Stateful Hash-Based Signatures, Sep 2026.
- [Oops, I Did It Again](https://eprint.iacr.org/2016/1042) (Groot Bruinderink and Hülsing, 2016) and [the revisit](https://eprint.iacr.org/2023/1905) (Fluhrer, 2023).
- [ROTE: Rollback Protection for Trusted Execution](https://discovery.ucl.ac.uk/10182345/1/sec17-matetic.pdf): Matetic et al., USENIX Security 2017.

**Distributed validators**
- [Distributed validator middlewares and post-quantum signatures](https://ethresear.ch/t/distributed-validator-middlewares-and-post-quantum-signatures/26391): Obol, Dec 2026.
- [PRAWNS](https://eprint.iacr.org/2026/2142), the [black-box impossibility result](https://eprint.iacr.org/2026/2194), and [Kelsey, Lang and Lucks](https://csrc.nist.gov/pubs/journal/2025/07/turning-hash-based-signatures-into-distributed-sig/final).

**Operations**
- [Lighthouse: slashing protection](https://lighthouse-book.sigmaprime.io/validator_slashing_protection.html) and [Cosmos KMS: remote signing](https://docs.cosmos.network/sdk/latest/kms/remote-signing.md).
- [pq-devnets #95](https://github.com/ethpandaops/pq-devnets/issues/95): key ranges, leaf use per epoch and generation times.
- [Post-quantum Ethereum updates](https://pq.ethereum.org/updates/) and [plan](https://pq.ethereum.org/plan/): dated decisions.

## ***Related Notes***

---

*The first group explains the signatures and the protocol that uses them; the second covers the older systems problems that this one repeats.*

- [[Hash-Based One-Time and Few-Time Signatures]]: how the one-time keys work, and RFC 10033's patterns for firmware and HSMs.
- [[Post-Quantum Signature Aggregation]]: leanXMSS sizes, leanVM and why votes need aggregating.
- [[Orbit and Validator Set Rotation]]: PQ Orbit, the first fork that would use these keys.
- [[Proof-of-Stake Consensus]]: attestations, slashing and what a double vote is.
- [[Validator Reward Design and Anti-Correlation Penalties]]: what going offline costs compared with being slashed.
- [[Accountability and BFT Forensics]]: slashing assumes only the key holder can sign, which a forged vote breaks.
- [[Validator Network Anonymity]]: distributed validators as a defence against targeted attacks.
- [[Leases and Fencing]], [[Global ID Generation]]: monotonic tokens and handing out ranges.
- [[Write-Ahead Logging]], [[Crash Consistency]]: making the record durable before acting on it.
- [[Backup and Point-in-Time Recovery]], [[Database Branching and Zero-Copy Clones]], [[Time in Virtual Machines]]: how state gets rewound or copied.
- [[Hybrid Fault Models]], [[Confidential Computing]]: trusted counters and rollback protection.
- [[Securing Time]], [[Clock Synchronization]]: the clock that the jump-ahead rule trusts.
- Planned: [[Distributed Validator Technology]], [[Threshold Cryptography for Consensus]].
