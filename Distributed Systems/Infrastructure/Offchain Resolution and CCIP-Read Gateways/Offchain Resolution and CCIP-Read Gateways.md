---
aliases:
  - CCIP-Read
  - CCIP Read
  - ERC-3668
  - Offchain Resolution
  - OffchainLookup
  - ENS Gateways
tags:
  - distributed-systems
  - infrastructure
  - blockchain
  - ethereum
  - naming
  - verification
  - security
status: complete
sources:
  - https://eips.ethereum.org/EIPS/eip-3668
  - https://docs.ens.domains/ensip/10
  - https://docs.ens.domains/ensip/21
  - https://docs.ens.domains/resolvers/ccip-read
  - https://docs.ens.domains/resolvers/universal
  - https://docs.ens.domains/web/ensv2-readiness
  - https://ens.domains/blog/post/ens-staying-on-ethereum
  - https://ens.domains/blog/post/ensv2-architecture
  - https://ens.domains/blog/post/coinbase-strategic-integration-of-ens
  - https://ens.domains/ecosystem/uniswap
  - https://ens.domains/ecosystem/base
  - https://support.ens.domains/en/articles/11549910-cb-id-subnames-from-coinbase
  - https://support.ens.domains/en/articles/11739517-set-primary-name-on-l2-networks
  - https://discuss.ens.domains/t/could-someone-briefly-explain-how-the-uni-names-work/18830
  - https://discuss.ens.domains/t/expanding-beyond-mainnet/18502?page=2
  - https://discuss.ens.domains/t/evm-gateway-user-experience/19214
  - https://discuss.ens.domains/t/op-fault-proof-upgrade-break-op-verifier-and-op-gateway-implementation-in-the-evm-gateway/18973
  - https://discuss.ens.domains/t/erc-3668-edge-case-for-clientside-http-ssl-errors/19617
  - https://discuss.ens.domains/t/executable-enable-l2-reverse-registrars-and-new-eth-registrar-controller/20969
  - https://discuss.ens.domains/t/ens-research-namechain-ensip-19-multichain-interop/21392
  - https://discuss.ens.domains/t/namespace-quarterly-reports/19057/10
  - https://ethereum-magicians.org/t/durin-secure-offchain-data-retrieval/6728
  - https://yoginth.bearblog.dev/ens-offchain/
  - https://goto.etherscan.com/address/0x6d7e57a214945a1be3edf4fb3493c52afaeed6ed
  - https://unpkg.com/@unruggable/gateways@1.2.5/README.md
  - https://code4rena.com/reports/2024-12-unruggable-invitational
  - https://diligence.security/audits/2024/06/linea-ens/
  - https://docs.optimism.io/op-stack/fault-proofs/reference
  - https://docs.base.org/upgrades/azul/proofs.md
  - https://docs.base.org/upgrades/beryl/reducing-canonical-withdrawal-delay.md
  - https://coinmarketcap.com/academy/article/base-azul-upgrade-mainnet
  - https://osv.dev/vulnerability/GHSA-5hr4-253g-cpx2
  - https://www.vulncheck.com/advisories/web3-py-7.15.0-through-7.16.0-and-8.0-0b2-through-8.0.0-ccip-read-ssrf-bypass
  - https://www.vulncheck.com/advisories/web3-py-7.15.0-through-7.16.0-and-8.0-0b2-through-8.0.0-ccip-read-ssrf
  - https://www.sentinelone.com/vulnerability-database/cve-2026-111171/
  - https://eips.ethereum.org/EIPS/eip-8309
  - https://eips.ethereum.org/EIPS/eip-8446
created: 2026-12-25
updated: 2026-12-26
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Questions to Ask of Any Answer|Three Questions to Ask of Any Answer]]
    - [[#Two Things Called a Gateway|Two Things Called a Gateway]]
    - [[#State Roots and Storage Proofs|State Roots and Storage Proofs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The OffchainLookup Loop|The OffchainLookup Loop]]
    - [[#Binding the Answer to the Question|Binding the Answer to the Question]]
    - [[#Signed Gateways|Signed Gateways]]
    - [[#Proof-Backed Gateways|Proof-Backed Gateways]]
    - [[#How Old Must a State Root Be|How Old Must a State Root Be]]
    - [[#Wildcard Subname Issuers|Wildcard Subname Issuers]]
    - [[#Batch Gateways and Failover|Batch Gateways and Failover]]
    - [[#When the Contract Chooses the URL|When the Contract Chooses the URL]]
    - [[#Compromise and Rotation|Compromise and Rotation]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*CCIP-Read lets a smart contract say "I don't have that, ask this web server, then bring me the answer so I can check it". The server is only a courier; what matters is what the contract checks, and that ranges from one company's signature to a storage proof against another chain's state.*

- **The mechanism.** A contract reverts with `OffchainLookup`, the client fetches from a gateway URL, and a callback on the same contract verifies the response ([ERC-3668](https://eips.ethereum.org/EIPS/eip-3668)). Any contract can use it; ENS (see [[Human-Readable Names and Homoglyph Attacks]]) is the biggest user.
- **Two trust models.** A *signed* gateway is as honest as whoever holds the signing key. A *proof-backed* gateway can refuse to answer but can't lie, provided the verifier contract and the state root it trusts are sound ([ENS docs](https://docs.ens.domains/resolvers/ccip-read)).
- **Scale comes from the signed kind.** Coinbase's `cb.id` passed 13 million names and Uniswap's `uni.eth` 2 million, issued with no onchain transaction ([ENS support](https://support.ens.domains/en/articles/11549910-cb-id-subnames-from-coinbase); [ENS](https://ens.domains/ecosystem/uniswap)).
- **Proofs cost freshness.** ENS's verifiers for Base, OP Mainnet and Arbitrum wait about 6 hours before using a state root ([ENS forum](https://discuss.ens.domains/t/executable-enable-l2-reverse-registrars-and-new-eth-registrar-controller/20969)). That is a bet that a bad root would be noticed within 6 hours, not full rollup finality.
- **The client is an attack surface.** The contract picks the URL your machine fetches. In 2026 the Python library web3.py had three published flaws where a malicious contract could aim that fetch at internal networks ([OSV](https://osv.dev/vulnerability/GHSA-5hr4-253g-cpx2); [VulnCheck](https://www.vulncheck.com/advisories/web3-py-7.15.0-through-7.16.0-and-8.0-0b2-through-8.0.0-ccip-read-ssrf-bypass)).
- **Where it stands, December 25, 2026.** ENS dropped its own L2 in February partly because nearly every name would have gone through a gateway ([ENS blog](https://ens.domains/blog/post/ens-staying-on-ethereum)). CCIP-Read stays essential for offchain and L2 names, and every ENSv2 client has to support it ([ENS docs](https://docs.ens.domains/web/ensv2-readiness)).

## ***The Problem***

---

*Contracts can't make web requests, and onchain storage is too expensive for millions of small records. The hard part isn't fetching the data from elsewhere, it is letting a contract use it without quietly making the server the new authority.*

A smart contract is deterministic: every node re-runs it and must get the same result, so it can't call an API. That leaves an awkward gap for data that belongs somewhere cheaper:

- **A company database.** Giving a free username to every app user can't mean one mainnet transaction each.
- **Another chain.** A name registered on Base has its records in Base's state, which an L1 contract can't read directly.
- **A big static list.** An airdrop of a million entries fits in one 32-byte Merkle root onchain, but someone has to hand the claimer a proof.

The obvious fix is to have each app call the right server itself. That breaks in two ways. Every wallet would need custom code for every data source, and the app would believe whatever the server said. The goal is one generic client flow, with the *contract* deciding both where data comes from and what counts as a valid answer.

This is the same shape as asking an untrusted replica or cache for data and checking it against something you do trust, which is the subject of [[Authenticated Data Structures]].

## ***Foundations***

---

*Separate three properties that people blur into "trustless": whether an answer can be forged, whether it can be old, and whether it can be withheld. A gateway design is a choice of who can do each.*

### Three Questions to Ask of Any Answer

| Property | Question | Signed gateway | Proof-backed gateway |
|---|---|---|---|
| **Integrity** | Can someone make me accept a false value? | Yes, the key holder | Only by breaking the verifier, or the other chain's state root |
| **Freshness** | Can someone give me a true but old value? | Yes, until the signature expires | Yes, up to the age limit the verifier allows |
| **Availability** | Can someone leave me with no answer? | Yes, the operator | Yes, unless another gateway serves the same data |

ENS's docs put the two ends plainly. In the trusted case an attacker who controls the gateway "can return false information"; in the trustless case an attacker "can take a gateway offline, but it can never return false data" ([ENS docs](https://docs.ens.domains/resolvers/ccip-read)). Freshness is the property most often left out.

### Two Things Called a Gateway

- A **CCIP-Read gateway** returns bytes that a contract then checks. This note is about these.
- An **HTTP gateway** such as eth.limo serves ENS websites to ordinary browsers over normal [[DNS]]. Nothing checks its output against the chain, so a DNS hijack there can show users a fake site. The April 2026 eth.limo incident is covered in [[Human-Readable Names and Homoglyph Attacks]].

A hijacked CCIP-Read domain is less serious if the contract verifies properly: the attacker gets denial of service and a view of who is asking, but no forgeries.

### State Roots and Storage Proofs

A blockchain commits to its whole state with one hash, the *state root*. A *storage proof* is the path of hashes showing that a given contract slot holds a given value under that root. Rollups post their roots to a contract on L1, so an L1 contract can check a claim about L2 storage with nothing but hashing. [[Authenticated Data Structures]] covers the proofs, and [[Succinct Light Clients]] covers how a chain comes to trust another chain's root.

## ***How We Got Here***

---

*The idea started as an ENS scaling plan in 2020, reached production through company usernames in 2022, gained a proof-backed form that rollup upgrades kept breaking, and by 2026 was important enough that ENS redesigned its roadmap to depend on it less.*

```mermaid
timeline
    title Offchain resolution, 2020 to 2026
    2020 : ENSIP-10 wildcard resolution (Feb 28)
         : ERC-3668 created (Jul 19)
    2021 : Public discussion under the codename Durin (Jul 27)
    2022 : web3.py adds support (Jul 13)
         : Coinbase starts cb.id (Sep)
    2024 : uni.eth usernames launch (Feb 22)
         : OP Sepolia fault-proof upgrade breaks ENS's gateway (Mar 19)
         : Linea ENS audit (Jun), Unruggable Gateways audit (Dec)
    2025 : ENSIP-21 batch gateways drafted (Mar 15)
         : L2 primary names go live over proof-backed gateways (Aug 1)
    2026 : ENS cancels Namechain (Feb 6)
         : web3.py hardens its CCIP-Read defaults (Apr 2)
         : ERC-8309 gateway mesh (Jun 13) and ERC-8446 client-side reads (Oct 16) drafted
         : ENSv2 live on L1 (Oct 27)
```

- **2020 to 2022, the standard.** Nick Johnson of ENS wrote ERC-3668, codenamed Durin, and worked on it with the Chainlink team ([Ethereum Magicians](https://ethereum-magicians.org/t/durin-secure-offchain-data-retrieval/6728)). Early reviewers worried that developers would skip verification and simply trust the response. That is still the main way to get it wrong.
- **2022 to 2024, usernames.** Pairing CCIP-Read with wildcard resolution let one contract answer for every `*.cb.id` name out of Coinbase's database ([ENS blog](https://ens.domains/blog/post/coinbase-strategic-integration-of-ens)). Uniswap did the same for `uni.eth` in February 2024 ([ENS](https://ens.domains/ecosystem/uniswap)).
- **2024, the proof-backed kind hits upgrades.** On March 19, 2024 Optimism's Sepolia testnet replaced its output oracle contract with dispute games, and ENS's verifier stopped working ([ENS forum](https://discuss.ens.domains/t/op-fault-proof-upgrade-break-op-verifier-and-op-gateway-implementation-in-the-evm-gateway/18973)). A verifier is coupled to another team's internals.
- **2025, production use of proofs.** The ENS DAO executed L2 primary names on August 1, 2025, with one verifier per chain for Arbitrum, Base, Linea, OP Mainnet and Scroll ([ENS forum](https://discuss.ens.domains/t/executable-enable-l2-reverse-registrars-and-new-eth-registrar-controller/20969)).
- **2026, stepping back.** ENS cancelled Namechain, an L2 that would have made gateways the default path for most names ([ENS blog](https://ens.domains/blog/post/ens-staying-on-ethereum)).

## ***How It Works***

---

*Follow the loop once, then look at what the callback checks. Everything about safety lives in the callback; everything about speed, privacy and outages lives in the fetch.*

### The OffchainLookup Loop

The contract signals with a revert that carries five fields ([ERC-3668](https://eips.ethereum.org/EIPS/eip-3668)):

```solidity
error OffchainLookup(address sender, string[] urls, bytes callData,
                     bytes4 callbackFunction, bytes extraData);
```

| Field | What it is for |
|---|---|
| `sender` | The contract that raised the error. The client must stop if it isn't the contract it called |
| `urls` | Gateway templates with `{sender}` and `{data}`, most important first |
| `callData` | The question, as opaque bytes for the gateway |
| `callbackFunction` | Where to bring the answer |
| `extraData` | Context the client hands back unchanged, because the contract keeps no memory between calls |

```mermaid
sequenceDiagram
    participant C as Client (wallet, library)
    participant K as Contract on L1
    participant G as Gateway (HTTPS)
    participant S as Source (database or L2 node)
    C->>K: resolve(name, addr)
    K-->>C: revert OffchainLookup(sender, urls, callData, callback, extraData)
    C->>C: is sender the contract I called?
    C->>G: GET url with sender and callData
    G->>S: look up record
    S-->>G: value (plus proof, if L2)
    G-->>C: {"data": "0x..."}
    C->>K: callback(response, extraData)
    K->>K: verify signature or proof, and that it answers this question
    K-->>C: address, or revert
```

Details that matter in practice:

- **Why a revert?** Any existing function can gain offchain support without changing its signature or return type.
- **GET or POST.** A template with `{data}` means GET, which works with static files and caches. Without it the client POSTs JSON, because URLs have a practical limit of about 2 KB.
- **Status codes steer failover.** On 5xx the client tries the next URL; on 4xx it stops.
- **Lookups can chain.** The callback may itself raise `OffchainLookup`. Clients must cap this, and the spec recommends allowing at least 4.
- **Why check `sender`?** If contract A calls B, and B's lookup error bubbles up through A, the client would call back into the wrong place and finish only part of the operation. The spec tells CCIP-aware contracts to catch such errors rather than pass them up.

### Binding the Answer to the Question

A valid signature or proof isn't enough: it must be valid *for this query*. The contract has to put enough in `extraData` to check that, and then has to distrust `extraData` too, since the client can alter it. Any permission check done in the first call must be repeated in the callback ([ERC-3668](https://eips.ethereum.org/EIPS/eip-3668)).

The callback should accept a response $r$ to query $q$ only if

$$
\text{authentic}(r) \;\wedge\; \text{answers}(r, q) \;\wedge\; \text{age}(r) \le \Delta
$$

*In plain English:* the right party vouches for it, it is about the thing I asked, and it is recent enough. Drop any one and there is an attack: forged data, a real record for somebody else's name, or yesterday's address replayed today.

*Worked example (illustrative).* A resolver checks only that the gateway's key signed the 20 bytes of an address. Mallory asks for `mallory.example.eth` and keeps the signed reply. A malicious middlebox then answers a query for `bob.example.eth` with Mallory's reply. The signature is real, so the payment meant for Bob goes to Mallory. Including the request in the signed message closes the hole.

### Signed Gateways

The common pattern signs a digest over four things ([Yoginth, Oct 2025](https://yoginth.bearblog.dev/ens-offchain/)); the same formula appears in a verified mainnet resolver ([Etherscan](https://goto.etherscan.com/address/0x6d7e57a214945a1be3edf4fb3493c52afaeed6ed)):

$$
h = \text{keccak256}\big(\texttt{0x1900} \,\|\, \text{resolver} \,\|\, \text{expires} \,\|\, \text{keccak256}(\text{request}) \,\|\, \text{keccak256}(\text{result})\big)
$$

*In plain English:* the key holder says "for this resolver, until this time, the answer to exactly this request is exactly this result". Each field blocks one replay:

| Field | Replay it stops |
|---|---|
| Resolver address | Using the reply against a different resolver that trusts the same key |
| `expires` | Using it forever |
| Request hash | Using it for another name or record type |
| Result hash | Changing the value |

The digest has no chain ID. If the same resolver address and key were used on two chains, a reply from one would verify on the other. That is my reading of the formula, not a reported bug, and using one key per deployment avoids it.

**Expiry is a freshness dial.** Yoginth suggests 5 to 15 minutes and uses 1,000 seconds in the sample code. *Worked example (illustrative):* Bob changes his address at 12:00:00 because his old key leaked. A reply signed at 11:59:50 with a 1,000-second life still verifies until 12:16:30. Anyone holding it can direct payments to the old address for about 16 and a half minutes. A shorter life narrows that window but means more signing and a lower cache hit rate, the usual staleness trade in [[Caching and Invalidation]].

### Proof-Backed Gateways

Here the gateway holds no secret. It fetches L2 storage slots with Merkle proofs, and the L1 verifier checks them against a root the rollup has already posted.

**Unruggable Gateways** is the toolkit ENS recommends for this ([ENS docs](https://docs.ens.domains/resolvers/ccip-read)). It has four moving parts ([README](https://unpkg.com/@unruggable/gateways@1.2.5/README.md)):

1. **Request:** a small program, written in Solidity or TypeScript, saying which slots to read on which contracts.
2. **Commit:** the rollup's root as posted on the parent chain.
3. **Gateway VM:** runs the request offchain, recording each proof it needs; the Solidity version replays the same steps and checks the proofs in the same order.
4. **Verifier and hooks:** chain-specific code that proves the commit is real and understands that chain's tree. Ethereum and OP Stack chains use Merkle-Patricia tries, Linea a sparse Merkle tree with the MiMC hash, ZKsync one with Blake2s.

The program form matters because records are nested: a text record means "read the resolver's mapping, then a dynamic string that spans several slots". One request can follow those hops in one round trip.

"Can't lie" depends on the verifier being right, and audits show where that fails:

| Finding | What a gateway could have done | Source |
|---|---|---|
| Linea ENS 4.1 (Major, fixed): proof not checked against the intended L2 resolver address | Substitute data from a different L2 contract | [Consensys Diligence, Jun 2024](https://diligence.security/audits/2024/06/linea-ens/) |
| Linea ENS 4.2 (Major, fixed): returned L2 block number not checked against the latest | Serve old state. The fix accepts a 24-hour range, since a strict check failed during a roughly 15-minute sync gap | same |
| Linea ENS 4.3 (Major, fixed): different inputs could give the same MiMC hash | Undermine the hash that every proof rests on | same |
| Unruggable M-02 (Medium, mitigated): dispute games blacklisted by Optimism's Guardian were still accepted | Prove against a root already judged wrong | [Code4rena, Feb 2025](https://code4rena.com/reports/2024-12-unruggable-invitational) |

The first two are the `answers` and `age` checks from the formula above, missed in real code.

### How Old Must a State Root Be

An optimistic rollup's root is only a *claim* until its challenge period ends (see [[Optimistic Oracles and Challenge Windows]]). OP Stack's standard settings give each side 3.5 days on the clock and add a 3.5-day delay after a game resolves ([Optimism docs](https://docs.optimism.io/op-stack/fault-proofs/reference)). Waiting a week to see a changed name is unusable, so ENS's verifiers accept younger roots:

| Chain | Setting in the DAO proposal | Sync time users are told |
|---|---|---|
| Base | 21,600 seconds | About 6 hours |
| OP Mainnet | 21,600 seconds | About 6 hours |
| Arbitrum (BoLD) | 1,800 blocks minimum age | About 6 hours |
| Linea | Proof system, no such window listed | 8 to 24 hours |
| Scroll | Proof system, no such window listed | About 1 hour |

Sources: [ENS forum, Jun to Aug 2025](https://discuss.ens.domains/t/executable-enable-l2-reverse-registrars-and-new-eth-registrar-controller/20969); [ENS support](https://support.ens.domains/en/articles/11739517-set-primary-name-on-l2-networks). The two units agree: 1,800 blocks at 12 seconds each is 21,600 seconds, or 6 hours.

raffy, who builds these verifiers, calls the state "delayed-but-prefinalized" and names the main risk: an invalid root that nobody catches within the 6 hours ([ENS forum, Oct 2025](https://discuss.ens.domains/t/ens-research-namechain-ensip-19-multichain-interop/21392)). So "trustless" here means trusting that at least one watcher is awake and that the rollup's proposers don't post a bad root in the meantime.

The visible delay is roughly

$$
T_{\text{visible}} \approx T_{\text{post}} + T_{\text{age}} + T_{\text{cache}}
$$

*In plain English:* wait for the rollup to post a root that includes your change, wait for that root to be old enough, then wait out any caches. *Worked example (illustrative):* if roots go up hourly and a change lands just after one, $T_{\text{post}}$ is about 1 hour and $T_{\text{age}}$ is 6, so the change shows up after about 7 hours.

### Wildcard Subname Issuers

ENSIP-10 makes mass issuance possible: if `alice.uni.eth` has no resolver, the client strips a label, finds the one on `uni.eth`, and passes it the full, unhashed name ([ENSIP-10](https://docs.ens.domains/ensip/10)). One resolver plus one gateway then covers every subname.

| Issuer | Size | Where records live | Who can change your record |
|---|---|---|---|
| `cb.id` (Coinbase) | Over 13 million names | Coinbase's database, signed replies | Coinbase |
| `uni.eth` (Uniswap Labs) | Over 2 million by Sep 2025 | Offchain, custom resolver | Uniswap Labs |
| `base.eth` (Basenames) | Over 750,000 | Base L2 state, read by a gateway Base operates | The holder on Base, subject to how the L1 resolver verifies |
| Namespace (service provider) | 862,000 subnames, 19 million resolutions | Service platform | Depends on the issuer's setup |

Sources: [ENS support](https://support.ens.domains/en/articles/11549910-cb-id-subnames-from-coinbase), [ENS on Coinbase](https://ens.domains/blog/post/coinbase-strategic-integration-of-ens), [ENS on Uniswap](https://ens.domains/ecosystem/uniswap), [ENS on Base](https://ens.domains/ecosystem/base), [Namespace report, Jul 2026](https://discuss.ens.domains/t/namespace-quarterly-reports/19057/10).

An offchain subname looks the same as an owned `.eth` name in a wallet, but it is closer to an account on someone's website. As one ENS community member put it, these names "are not unruggable, as they are not NFTs, and not onchain at all" ([ENS forum, Feb 2024](https://discuss.ens.domains/t/could-someone-briefly-explain-how-the-uni-names-work/18830)).

For Basenames, two ENS pages describe the L1 check differently. The 2024 article says proofs are verified against mainnet; the case study says only that Base operates the gateway. I couldn't confirm which applies to the current resolver.

### Batch Gateways and Failover

ERC-3668 handles one lookup at a time. ENS's Universal Resolver often needs several (address, avatar, reverse check), so **ENSIP-21** defines a batch request that works like "`Promise.allSettled()` for `OffchainLookup` reverts" ([ENSIP-21](https://docs.ens.domains/ensip/21)):

- An **external** batch gateway (`ccip-v3.ens.xyz`, run by ENS Labs) makes the fetches for clients that don't know the standard. It isn't trusted for integrity, since each inner lookup still checks its own answer, but it sees every query.
- A **local** batch gateway, signalled by the special URL `x-batch-gateway:true`, has the client do the fetches itself. The spec calls this "always preferable", because it leaks less and saves a hop. Only viem supports it so far ([ENS docs](https://docs.ens.domains/resolvers/universal)).

**Failover has sharp edges.** Proof-backed gateways are interchangeable, so several independent operators can serve one resolver. *Worked example (illustrative):* three independent gateways that are each up 99% of the time are all down together $0.01^3$, or one time in a million. Clients can waste that redundancy:

- Before v6.13.3 (October 2024), ethers.js aborted on a network or TLS error instead of trying the next URL, while viem fell through correctly ([ENS forum](https://discuss.ens.domains/t/erc-3668-edge-case-for-clientside-http-ssl-errors/19617)).
- The standard's rule to stop on 4xx lets one misbehaving gateway end the whole lookup by returning 404.
- A 200 reply with junk fails in the callback, after the client has stopped looking. raffy's workarounds let the contract say "not acceptable, try the next one".

These are the partial-failure cases that [[Reliability Patterns]] covers in general: a fallback only helps if every kind of failure reaches it.

### When the Contract Chooses the URL

CCIP-Read makes the user's machine fetch an address that a contract picked, and anyone can deploy a contract. Two problems follow.

**Privacy.** The gateway sees your IP address and what you asked. If the call carries your wallet address, a hostile contract can link the two. The spec rates this low risk for name lookups and potentially high for transactions such as NFT transfers. It suggests a hook to rewrite, proxy or block URLs, turning CCIP-Read off for transactions by default, and not sending `from` in calls to untrusted code ([ERC-3668](https://eips.ethereum.org/EIPS/eip-3668)).

**Server-side request forgery (SSRF).** If the client is a backend service, the URL can point at that company's internal network. web3.py turned CCIP-Read on by default and, until April 2026, did not check where URLs led:

| Advisory | Hole | Affected versions |
|---|---|---|
| CVE-2026-40072 | No check on destination, and redirects followed. A contract could aim requests at loopback, private hosts or cloud metadata at `169.254.169.254` | 6.0.0b3 to 7.14.1, and 8.0.0b1 ([OSV](https://osv.dev/vulnerability/GHSA-5hr4-253g-cpx2)) |
| CVE-2026-111171 (Oct 15, 2026) | The new block list didn't unwrap IPv4-mapped IPv6 addresses such as `::ffff:a.b.c.d` | 7.15.0 to 7.16.0, and 8.0.0b2 to 8.0.0 ([VulnCheck](https://www.vulncheck.com/advisories/web3-py-7.15.0-through-7.16.0-and-8.0-0b2-through-8.0.0-ccip-read-ssrf-bypass)) |
| CVE-2026-144567 (Dec 4, 2026) | The block list missed other non-public ranges, such as `100.64.0.0/10` and NAT64 | Same ranges ([VulnCheck](https://www.vulncheck.com/advisories/web3-py-7.15.0-through-7.16.0-and-8.0-0b2-through-8.0.0-ccip-read-ssrf)) |

The pattern is familiar: lists of bad addresses leak. For a server that indexes or simulates untrusted contracts (see [[Transaction Simulation for Wallet Security]]), the sturdier fix is structural. Turn CCIP-Read off where it isn't needed, or send it through an egress proxy that can't reach the internal network. SentinelOne reports no known exploitation of the October flaw ([SentinelOne](https://www.sentinelone.com/vulnerability-database/cve-2026-111171/)).

### Compromise and Rotation

| What is compromised | Signed gateway | Proof-backed gateway |
|---|---|---|
| The gateway's domain or web server, without the key | Outage, stale replies until they expire, query logging | Outage, stale proofs within the age limit, query logging |
| The signing key | Every name under the resolver can be redirected | There is no such key |
| The resolver's admin role | Attacker sets a new signer or URL | Attacker swaps the verifier or URL, if the contract allows it |
| The rollup | Not involved | A false root that outlives the age window forges any record |

Practical consequences:

- **Keep the key off the web server.** A signing key in the gateway process collapses the first two rows into one. A separate signer or hardware module that sees each request limits the damage.
- **Rotation needs overlap.** Add the new signer onchain, switch the gateway, wait for one expiry period, then remove the old one. In an emergency, remove the old key at once and accept the outage.
- **Look at who can rotate.** In one verified mainnet resolver, any single signer can add signers, revoke the others and change the URL, with no owner or threshold ([Etherscan](https://goto.etherscan.com/address/0x6d7e57a214945a1be3edf4fb3493c52afaeed6ed)). There, one stolen hot key takes the whole contract. A cold or multisig admin over hot signers is safer.
- **Verifiers rotate slowly.** ENS's L2 reverse resolvers change only by DAO vote and redeployment, with no fast path in ENSv1 ([ENS forum](https://discuss.ens.domains/t/ens-research-namechain-ensip-19-multichain-interop/21392)). That resists capture but hurts when a rollup upgrades. nick.eth and others argued over this in 2024: immutable resolvers that users move themselves, against upgradeable ones behind a timelock ([ENS forum](https://discuss.ens.domains/t/op-fault-proof-upgrade-break-op-verifier-and-op-gateway-implementation-in-the-evm-gateway/18973)). [[Upgradeable Contracts and Admin Keys]] is the general form of that argument.

## ***Where It Is Now***

---

*As of December 25, 2026, CCIP-Read is required plumbing for ENS clients, ENS has kept its own core names off it, and new drafts try to remove the single gateway, either by copying records between gateways or by having the client read the other chain itself.*

- **ENS chose L1.** Under the Namechain plan nearly all names would have resolved through CCIP-Read gateways at launch, "introducing a fundamental bottleneck into the resolution process for millions of names", with gateways that had to be highly reliable from day one. L1 registration gas had fallen from close to \$5 to under 5 cents, so the reason to pay that price was gone ([nick.eth, Feb 6, 2026](https://ens.domains/blog/post/ens-staying-on-ethereum)).
- **Clients must still support it.** ENS's ENSv2 checklist requires HTTP requests during resolution and gives `test.offchaindemo.eth` as a test name ([ENS docs](https://docs.ens.domains/web/ensv2-readiness)). The Universal Resolver coordinates the lookups ([ENSv2 architecture](https://ens.domains/blog/post/ensv2-architecture)).
- **Watch the web3.py version.** That checklist asks for 7.16.0 or later, and 7.16.0 itself is in the affected range of both later advisories. Use a release newer than 7.16.0. The advisories I read point to the fix (PR #3875 for the October one) but name no fixed release number.
- **Base's proofs changed under the verifiers.** Base's Azul upgrade ([reported live on May 29, 2026](https://coinmarketcap.com/academy/article/base-azul-upgrade-mainnet)) moved to combined TEE and zero-knowledge proofs, with a 1-day window when both agree. The single-proof window was 7 days and is 5 after Beryl ([Base on Azul](https://docs.base.org/upgrades/azul/proofs.md); [Base on Beryl](https://docs.base.org/upgrades/beryl/reducing-canonical-withdrawal-delay.md)). I found no public record of how ENS's Base verifier was adapted.
- **Gateways that copy each other.** ERC-8309 (Draft, June 13, 2026) lets signed-record gateways pull each other's records, so data survives one operator going away. It pairs a cold identity key with a replaceable hot signing key, but defines no recovery if the identity key is stolen ([ERC-8309](https://eips.ethereum.org/EIPS/eip-8309)).
- **No gateway at all.** ERC-8446 (Draft, October 16, 2026) adds an `x-chain:` URL that tells the client to read the other chain through its own RPC endpoint. That removes the third party and the 6-hour wait, but the contract can't verify the result, so the draft warns against using it to authorize a state change without a proof ([ERC-8446](https://eips.ethereum.org/EIPS/eip-8446)).

## ***Trade-offs & Open Problems***

---

*No design wins on integrity, freshness, availability and privacy together. Signed gateways are fast and need trust, proofs are honest and slow, and client-side reads are fast and private but convince only the client.*

| Design | Forgery needs | Freshness | Privacy | Good for |
|---|---|---|---|---|
| Onchain on L1 | Breaking Ethereum | One block | Your RPC provider sees the query | Valuable names |
| Signed gateway | One key | Seconds | Issuer sees the query | Free usernames at scale |
| Proof-backed gateway | A bad root unnoticed for the age window, or a verifier bug | About 1 to 24 hours | Gateway sees the query, but you can run your own | L2 names and records |
| Client-side read (ERC-8446 draft) | Your own RPC endpoint lying | Seconds | Your RPC provider sees the query | Display, not authorization |

- **Trust is invisible to users.** A wallet shows `alice.eth` and `alice.cb.id` the same way, though one has an onchain owner and the other a company database behind it. I found no standard for telling users which verification a name relies on.
- **RPC or proof?** nick.eth's argument for proofs is that a user already trusts an RPC node that could lie, while "a gateway cannot lie" ([ENS forum, Jan 2024](https://discuss.ens.domains/t/expanding-beyond-mainnet/18502?page=2)). The flip side is that the callback also runs through that RPC node. End-to-end verification needs a client that checks L1 itself, as in [[Succinct Light Clients]].
- **Freshness against safety.** Six hours is a compromise nobody loves. Zero-knowledge rollups that finalize quickly would shrink it. Hybrid designs that use a signed answer until a proof exists bring the signer's trust back exactly when the name is newest ([ENS forum, 2024](https://discuss.ens.domains/t/evm-gateway-user-experience/19214)).
- **Coupling to rollup internals.** Each rollup design needs its own verifier, and rollups upgrade on their own schedule. An immutable verifier breaks, and an upgradeable one adds an admin. The 2025 ENS rollout even had to replace a Scroll verifier built with the wrong proof hooks.
- **Who pays for gateways?** Running one means paying for uptime and for reliable L2 nodes that can produce proofs, which operators name as the main weak point, with no fee from the reader ([ENS forum](https://discuss.ens.domains/t/ens-research-namechain-ensip-19-multichain-interop/21392)). Quorums, rewards and a published service level have been proposed on the ENS forum, but none is standard.
- **Deletion and lock-in.** If an issuer shuts its gateway, every signed subname stops resolving and the holder has nothing onchain to move elsewhere. ERC-8309 helps only if others already hold copies.

## ***Resources***

---

*Read ERC-3668 with its security section first, then the ENS forum threads for what operating gateways is really like, then the audits for how verifiers fail.*

- [ERC-3668, CCIP Read](https://eips.ethereum.org/EIPS/eip-3668) (Nick Johnson, 2020, Final) and [its discussion thread](https://ethereum-magicians.org/t/durin-secure-offchain-data-retrieval/6728)
- [ENSIP-10, Wildcard Resolution](https://docs.ens.domains/ensip/10) and [ENSIP-21, Batch Gateway](https://docs.ens.domains/ensip/21) (Draft, 2025)
- [ENS docs, Offchain and L2 resolvers](https://docs.ens.domains/resolvers/ccip-read), [Universal Resolver](https://docs.ens.domains/resolvers/universal) and [Preparing for ENSv2](https://docs.ens.domains/web/ensv2-readiness)
- [ENS is staying on Ethereum](https://ens.domains/blog/post/ens-staying-on-ethereum) (nick.eth, Feb 6, 2026)
- ENS forum: [L2 primary names proposal and verifier settings](https://discuss.ens.domains/t/executable-enable-l2-reverse-registrars-and-new-eth-registrar-controller/20969) (2025), [multichain interop research](https://discuss.ens.domains/t/ens-research-namechain-ensip-19-multichain-interop/21392) (2025), [gateway user experience](https://discuss.ens.domains/t/evm-gateway-user-experience/19214) (2024), [the OP fault-proof breakage](https://discuss.ens.domains/t/op-fault-proof-upgrade-break-op-verifier-and-op-gateway-implementation-in-the-evm-gateway/18973) (2024), [client error handling](https://discuss.ens.domains/t/erc-3668-edge-case-for-clientside-http-ssl-errors/19617) (2024)
- [Design Patterns for ENS Offchain Resolution](https://yoginth.bearblog.dev/ens-offchain/) (Yoginth, Oct 2025), a practical signed-gateway walkthrough
- [Unruggable Gateways README](https://unpkg.com/@unruggable/gateways@1.2.5/README.md) and [Code4rena audit](https://code4rena.com/reports/2024-12-unruggable-invitational) (Feb 2025)
- [Linea ENS audit](https://diligence.security/audits/2024/06/linea-ens/) (Consensys Diligence, Jun 2024)
- [OP Stack fault proof parameters](https://docs.optimism.io/op-stack/fault-proofs/reference), [Base Azul proofs](https://docs.base.org/upgrades/azul/proofs.md) and [the Azul mainnet report](https://coinmarketcap.com/academy/article/base-azul-upgrade-mainnet) (May 29, 2026)
- web3.py advisories: [GHSA-5hr4-253g-cpx2](https://osv.dev/vulnerability/GHSA-5hr4-253g-cpx2), [CVE-2026-111171](https://www.sentinelone.com/vulnerability-database/cve-2026-111171/), [CVE-2026-144567](https://www.vulncheck.com/advisories/web3-py-7.15.0-through-7.16.0-and-8.0-0b2-through-8.0.0-ccip-read-ssrf)
- [ERC-8309, Gateway Mesh Sync](https://eips.ethereum.org/EIPS/eip-8309) and [ERC-8446, Cross-Chain Client Gateway](https://eips.ethereum.org/EIPS/eip-8446) (both Draft, 2026)

## ***Related Notes***

---

*The names that ride on gateways, the proofs that make them honest, and the general systems ideas they reuse.*

- [[Human-Readable Names and Homoglyph Attacks]] — what ENS names are and how they mislead; this note is the resolution plumbing underneath.
- [[Authenticated Data Structures]] — Merkle and storage proofs, with the same integrity and freshness split.
- [[Succinct Light Clients]] — how a contract or client comes to trust another chain's state root.
- [[Optimistic Oracles and Challenge Windows]] — why a young optimistic root is only a claim, and who must be watching.
- [[Synchronous Composability Across Rollups]] — reading another chain in the same slot instead of hours later.
- [[Intent-Based Interop and Solvers]] — the other way to hide rollup finality from users, by paying someone to carry the risk.
- [[Transaction Simulation for Wallet Security]] — servers that run untrusted contracts, where contract-chosen URLs are most dangerous.
- [[Caching and Invalidation]] — expiry as a freshness bound.
- [[Reliability Patterns]] — failover, retries and why partial failures defeat them.
- [[Service Discovery]] and [[DNS]] — name lookup where the server is trusted and the hard part is staleness.
- [[Address Poisoning and Lookalike Addresses]] — the raw-address problem that made cheap names worth issuing by the million.
- [[Upgradeable Contracts and Admin Keys]] — immutable versus upgradeable contracts, timelocks, and who can move the pointer.
- [[Rollup Escape Hatches and Forced Inclusion]] — who can still post the state roots these gateways prove against when a rollup's operator stops.
- Planned: [[Cross-Chain Bridge Security]].
