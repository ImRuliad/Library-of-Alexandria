---
aliases:
  - Upgradeable Contracts
  - Proxy Contracts
  - Admin Keys
  - UUPS
  - Transparent Proxy
  - Beacon Proxy
  - Contract Timelocks
  - Storage Collision
tags:
  - distributed-systems
  - infrastructure
  - blockchain
  - ethereum
  - security
  - upgrades
  - governance
  - access-control
status: complete
sources:
  - https://eips.ethereum.org/EIPS/eip-1967
  - https://eips.ethereum.org/EIPS/eip-1822
  - https://eips.ethereum.org/EIPS/eip-1167
  - https://eips.ethereum.org/EIPS/eip-2535
  - https://eips.ethereum.org/EIPS/eip-6780
  - https://eips.ethereum.org/EIPS/eip-7201
  - https://eips.ethereum.org/EIPS/eip-7512
  - https://blog.ethereum.org/2024/02/27/dencun-mainnet-announcement
  - https://docs.openzeppelin.com/upgrades-plugins/proxies
  - https://docs.openzeppelin.com/upgrades-plugins/faq
  - https://docs.openzeppelin.com/contracts/api/proxy
  - https://docs.openzeppelin.com/contracts/upgradeable
  - https://docs.openzeppelin.com/contracts/4.x/api/governance
  - https://www.openzeppelin.com/news/validate-smart-contract-storage-gaps-with-openzeppelin-upgrades-plugins
  - https://forum.openzeppelin.com/t/uupsupgradeable-vulnerability-post-mortem/15680
  - https://solana.com/docs/core/programs/program-deployment
  - https://app.uniswap.org/whitepaper-v4.pdf
  - https://mainarke.github.io/assets/papers/icse25_zhang.pdf
  - https://seclab.cs.ucsb.edu/files/publications/ruaro24crush.pdf
  - https://www.usenix.org/conference/usenixsecurity23/presentation/bodell
  - https://arxiv.org/html/2508.02145v1
  - https://pith.science/paper/2501.00965
  - https://medium.com/paritytech/a-postmortem-on-the-parity-multi-sig-library-self-destruct-63daca3a4cf7
  - https://blog.audius.co/posts/audius-governance-takeover-post-mortem-7-23-22
  - https://medium.com/nomad-xyz-blog/nomad-bridge-hack-root-cause-analysis-875ad2e5aacd
  - https://cloud.google.com/blog/topics/threat-intelligence/dissecting-nomad-bridge-hack
  - https://immunefi.com/blog/bug-fix-reviews/wormhole-uninitialized-proxy-bugfix-review/
  - https://www.nccgroup.com/research/in-depth-technical-analysis-of-the-bybit-hack/
  - https://www.certik.com/blog/pike-finance-incident-analysis
  - https://cointelegraph.com/news/ronin-bridge-hack-upgrade-script-verichains
  - https://www.theblock.co/post/249413/euler-finance-whitehat-unknowingly-caused-200-million-hack
  - https://cointelegraph.com/news/compounding-problems-65m-more-comp-at-risk-as-devs-wait-for-time-locked-bug-fix
  - https://cointelegraph.com/news/compound-ceth-market-bricked-by-update-7-day-wait-on-vote-to-fix-it
  - https://cointelegraph.com/news/bug-in-aave-v2-polygon-causes-some-assets-to-become-stuck-in-contracts
  - https://docs.compound.xyz/v2/governance/
  - https://www.coinbase.com/blog/exploiting-governance-with-metamorphic-proposals
  - https://dedaub.com/blog/the-cpimp-attack-an-insanely-far-reaching-vulnerability-successfully-mitigated/
  - https://www.nethermind.io/blog/cpimp-attack-how-uninitialized-proxies-are-exploited-during-deployment
  - https://rekt.news/uspd-rekt
  - https://scs.owasp.org/sctop10/SC10-ProxyAndUpgradeabilityVulnerabilities/
  - https://blocksec.com/blog/drift-protocol-incident-multisig-governance-compromise-via-durable-nonce-exploitation
  - https://www.halborn.com/blog/post/explained-the-wasabi-protocol-hack-april-2026
  - https://www.quillaudits.com/blog/hack-analysis/humanity-protocol-admin-key-compromise
  - https://thedefiant.io/news/hacks/humanity-protocol-post-mortem-malware-developer-machine-seven-keys
  - https://www.blockaid.io/blog/compromised-private-keys-remain-the-biggest-source-of-defi-losses
  - https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of
  - https://theindustryspread.com/unlock-protocol-base-vote-transferred-proxy-admins/
  - https://dev.to/pandasecurity/unlock-dao-vote-handed-its-timelock-keys-to-an-attacker-59a1
  - https://finance.yahoo.com/markets/crypto/articles/unlock-dao-attacker-pulled-usdc-084751970.html
  - https://dev.to/pandasecurity/dexfi-exploit-safe-signed-beacon-upgrades-drain-lp-vaults-5f4c
  - https://www.coingabbar.com/en/dex-finance-hack-1-2m-lp-funds-drained-three-chains
  - https://ethbeat.org/stages
  - https://ethbeat.org/layer2s/summary
  - https://ethbeat.org/layer2s/projects/arbitrum
  - https://forum.ethbeat.org/t/stage-1-requirements-update-security-council-walkaway-test/412
  - https://docs.lido.fi/guides/dg-guide
  - https://blog.lido.fi/dual-governance-101-explainer/
  - https://research.lido.fi/t/lip-28-dual-governance/10032
  - https://www.github.com/circlefin/stablecoin-evm/blob/master/doc/tokendesign.md
  - https://rya-sge.github.io/access-denied/2025/07/06/tether-stablecoin-overview
created: 2026-12-25
updated: 2026-12-26
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One Address, Two Contracts|One Address, Two Contracts]]
    - [[#Storage Has Positions, Not Names|Storage Has Positions, Not Names]]
    - [[#What a User Is Really Trusting|What a User Is Really Trusting]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Proxy Patterns Side by Side|The Proxy Patterns Side by Side]]
    - [[#USDT and USDC, Two Ways to Replace a Token|USDT and USDC, Two Ways to Replace a Token]]
    - [[#Storage Collisions, With the Audius Bytes|Storage Collisions, With the Audius Bytes]]
    - [[#Initialization, the Constructor That Never Ran|Initialization, the Constructor That Never Ran]]
    - [[#Every Path to the Code Pointer|Every Path to the Code Pointer]]
    - [[#Timelocks and the Exit Inequality|Timelocks and the Exit Inequality]]
    - [[#What an Audit of Today's Code Covers|What an Audit of Today's Code Covers]]
    - [[#A Safer Upgrade, Step by Step|A Safer Upgrade, Step by Step]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A smart contract's code can't be edited, so teams put a pointer in front of it and change the pointer. Whoever can move that pointer can change every rule the contract enforces, so its real security is that of its upgrade path and not of the code you can read today.*

- **The mechanism.** Users call a small **proxy** that holds the money and the data. It borrows its logic from a second contract through `delegatecall`. An upgrade overwrites one storage slot, and every user gets the new code at the same block.
- **Two families of failure.** *Mistakes:* the new code misreads the old data, or its setup step was skipped or left open. *Authority:* someone gets the admin key, the multisig or the vote, and installs code that takes the money. A 2025 study of 37 upgrade incidents (2017 to 2024, over \$400 million) counts malicious code injection as the largest group, with 14 ([The Dark Side of Upgrades](https://arxiv.org/html/2508.02145v1)).
- **The main defence is delay.** A timelock helps only if users can notice, decide and leave before it runs out. The same delay holds back urgent fixes: Compound knew its 2021 bug for days and had to wait ([Cointelegraph](https://cointelegraph.com/news/compounding-problems-65m-more-comp-at-risk-as-devs-wait-for-time-locked-bug-fix)).
- **An audit is a statement about one version.** Audius, Nomad and Compound's oracle upgrade were all audited, and each audit missed the fault that mattered.
- **Where it stands, December 25, 2026.** The year's admin-path thefts include Drift (\$285 million, timelock set to zero) and Humanity Protocol (about \$36 million, seven keys on one machine). In December alone, a DAO vote handed Unlock's proxy admins to an attacker, and two of three signers' approvals swapped DexFi's shared vault code.

## ***The Problem***

---

*Immutable code is a promise to users and a trap for developers. Upgradeability gives developers a way out, and in doing so turns "trust the code" back into "trust whoever controls the code".*

Ethereum contracts are deployed once. If there is a bug, the code stays wrong forever, along with the money inside it. So most serious teams want a way to fix it. They have three choices:

| Choice | What users get | What it costs |
|---|---|---|
| **Never upgrade** | Rules that can't change. Uniswap v4 describes itself as "non-custodial, non-upgradeable, and permissionless" ([whitepaper](https://app.uniswap.org/whitepaper-v4.pdf)) | A bug can't be fixed in place |
| **Ship a new version, let users move** | Consent: nobody is moved without acting | Balances and integrations are split across versions |
| **Upgrade in place** | Fixes arrive with no action from users | Someone holds the power to change everything |

This note is about the third. In ordinary operations terms, it is a deployment system with unusual properties:

- **There is no canary.** The pointer changes in one transaction, and the next call from anyone runs the new code. The staged exposure in [[Safe Configuration Rollout]] isn't available, so all testing has to happen before the switch.
- **There are no mixed versions.** Unlike a rolling deploy, no two users see different code at the same block. That removes the problem [[Online Schema Change]] works hardest on. The old *data* is still there, though, and so are old callers.
- **The state is money.** A bad deploy usually can't be rolled back, because the assets have already left.
- **The deploy key is a target.** On a server, a stolen deploy key is an incident. Here it is direct control over the balance.

How common is it? Measurements differ because "proxy" is defined differently. Zhang et al. found 2,031,422 proxies among 62.6 million Ethereum contracts (3.25%) as of September 10, 2023, 1,634,396 of them upgradeable, and **98.24% of the upgradeable ones had never been upgraded** ([ICSE 2025](https://mainarke.github.io/assets/papers/icse25_zhang.pdf)). An earlier study put proxies at 14.2% of deployed contracts as of September 2022 ([summary of arXiv 2501.00965](https://pith.science/paper/2501.00965)). A third, covering Ethereum and BSC with its own definition, found about 10% of upgradeable contracts had been upgraded ([arXiv 2508.02145](https://arxiv.org/html/2508.02145v1)). On all of these counts the power to upgrade is rarely used. It exists the whole time.

## ***Foundations***

---

*Three ideas carry the note: `delegatecall` separates code from data, contract storage is addressed by position and has no type information, and the thing a user trusts is the set of all code the admin could install.*

### One Address, Two Contracts

A normal call runs the target's code against the target's own data. `delegatecall` runs the target's code against the **caller's** data: it "executes the callee's code in the context of the caller's state" ([OpenZeppelin](https://docs.openzeppelin.com/upgrades-plugins/proxies)). A proxy uses it to forward everything:

```mermaid
sequenceDiagram
    participant U as User
    participant P as Proxy (address, balance, data)
    participant A as Logic v1
    participant B as Logic v2
    participant O as Admin
    U->>P: withdraw(100)
    P->>A: delegatecall withdraw(100)
    A-->>P: reads and writes the PROXY's storage
    P-->>U: done
    O->>P: upgrade: implementation slot = v2
    U->>P: withdraw(100)
    P->>B: delegatecall withdraw(100)
    Note over P,B: Same address, same balance, new rules
```

It is the usual systems trick of one more level of indirection: a stable name (the proxy's address) and a pointer that can be moved. The logic contract's own storage "is meaningless" in this arrangement. All that matters is what its code does to the proxy's storage.

### Storage Has Positions, Not Names

A contract's storage is a giant array of 32-byte slots. The compiler assigns variables to slots in the order they are declared, starting at 0, and packs small ones together. Names and types exist only in the source code. The chain stores bytes at positions.

So two pieces of code sharing one storage must agree on what each position means. When they don't, that is a **storage collision**. Ruaro et al. define it as the case where two contracts "do not agree about the type (or interpretation)" of a slot ([CRUSH, NDSS 2024](https://seclab.cs.ucsb.edu/files/publications/ruaro24crush.pdf)). It can happen in two places:

1. **Proxy against logic.** The proxy keeps its own variables, such as the admin address, in a slot the logic also uses.
2. **Old logic against new logic.** Version 2 inserts a variable in the middle, and everything after it shifts by one.

This is the same hazard as changing a binary record format without a version field. Nothing fails loudly. The bytes just get read as something else.

### What a User Is Really Trusting

Let $C_0$ be the code installed now, and let $\mathcal{U}$ be the set of all code that whoever controls the upgrade path could install. The behaviour a user is exposed to over time is

$$
\text{Exposure} \;=\; \{C_0\} \;\cup\; \mathcal{U}
$$

In plain English: reading today's code tells you about one member of a set. For an ordinary proxy with no restriction on the new code, $\mathcal{U}$ is **every possible program**, including "send all balances to me". So the useful questions are who can pick from $\mathcal{U}$, how much warning they must give, and whether anyone can stop them.

*Worked example (illustrative).* Two vaults run byte-for-byte the same audited code and hold \$50 million each.

| | Vault A | Vault B |
|---|---|---|
| Upgrade path | None | One key, no delay |
| What must fail for users to lose everything | The code has a bug | The code has a bug, **or** one laptop is compromised |
| Warning before it happens | None | None |

The audit report is identical. The risk isn't. This also changes what an [[Approval and Permit Phishing|ERC-20 approval]] means: approving an upgradeable spender approves every contract that spender might become.

## ***How We Got Here***

---

*Shared libraries came first and failed in public in 2017. Standards then fixed where the proxy keeps its data, tools began checking layouts, and the remaining losses moved from the code to the people and processes holding the keys.*

```mermaid
timeline
    title Upgradeable contracts and their failures
    2017 : Parity's shared wallet library is destroyed, 513,774 ETH frozen (Nov 6)
    2018 : ERC-1167 minimal clones proposed, deliberately not upgradeable (Jun)
    2019 : ERC-1822, upgrade logic inside the implementation (Mar)
         : ERC-1967 fixes the proxy's storage slots (Apr)
    2020 : ERC-2535 Diamonds, many logic contracts behind one proxy (Feb)
    2021 : OpenZeppelin hotfix for uninitialized UUPS logic (Sep)
         : Compound waits out its own timelock (Sep 30)
    2022 : Wormhole pays $10M for an uninitialized-proxy report (Feb)
         : Audius storage collision (Jul 23)
         : Nomad drained after an upgrade (Aug)
    2023 : ERC-7201 namespaced storage proposed (Jun)
    2024 : Dencun limits SELFDESTRUCT (Mar 13)
    2025 : Bybit, a wallet's code pointer overwritten (Feb)
         : Hidden middleman proxies found on many chains (Jul)
    2026 : Drift, Wasabi, Humanity, Unlock and DexFi lose through admin paths
```

- **Parity, November 6, 2017.** Hundreds of multisig wallets borrowed their logic from one shared library. Nobody had initialized the library itself, so an anonymous user claimed ownership and called its leftover self-destruct function. 587 wallets lost their code and 513,774.16 ETH was frozen. A contributor had suggested initializing it that August, and the team had filed the idea as a convenience improvement ([Parity](https://medium.com/paritytech/a-postmortem-on-the-parity-multi-sig-library-self-destruct-63daca3a4cf7)).
- **The slot standard, 2019.** ERC-1967 fixed three storage positions for the logic address, the beacon and the admin, so that explorers could find them and logic code would not land on them ([ERC-1967](https://eips.ethereum.org/EIPS/eip-1967)).
- **The same bug again, 2021 and 2022.** In UUPS the upgrade function lives in the logic contract. If that contract was left uninitialized, an attacker could take it over, make it delegate to self-destructing code and brick every proxy using it. OpenZeppelin released a hotfix and sent transactions to initialize more than 150 exposed contracts across five networks ([post-mortem](https://forum.openzeppelin.com/t/uupsupgradeable-vulnerability-post-mortem/15680)). In February 2022 Wormhole's bridge turned out to have the same hole, reopened by an earlier bug fix, and paid a \$10 million bounty ([Immunefi](https://immunefi.com/blog/bug-fix-reviews/wormhole-uninitialized-proxy-bugfix-review/)).
- **Dencun, March 13, 2024.** EIP-6780 made `SELFDESTRUCT` stop deleting code, except for a contract created in the same transaction ([EIP-6780](https://eips.ethereum.org/EIPS/eip-6780); [activation](https://blog.ethereum.org/2024/02/27/dencun-mainnet-announcement)). My reading is that this closes the "destroy the shared logic" ending on Ethereum for contracts already deployed. It doesn't stop someone taking over an uninitialized *proxy*.
- **Metamorphic contracts, May 2023.** Before Dencun, a contract could be destroyed and a different one created at the same address. A Tornado Cash governance attacker used that to win a vote with harmless code and then swap it before execution, taking 483,000 governance tokens ([Coinbase](https://www.coinbase.com/blog/exploiting-governance-with-metamorphic-proposals), which describes the protocol without naming it). EIP-6780 says this redeploy pattern "is not supported anymore" and points to proxies instead.

## ***How It Works***

---

*Start with where each pattern keeps its pointer and who may move it. Then look at the two technical traps (layout and initialization), the full list of ways the pointer can move, and what delays and audits do and don't buy.*

### The Proxy Patterns Side by Side

| Pattern | Where the code pointer lives | Where the upgrade function lives | Typical use | Watch for |
|---|---|---|---|---|
| **Minimal clone** ([ERC-1167](https://eips.ethereum.org/EIPS/eip-1167)) | Baked into the bytecode | Nowhere; "not designed to handle upgradability" | Cheap copies of one contract | Its target may itself be a proxy |
| **Transparent** | ERC-1967 slot in the proxy | In the proxy, for the admin only | Tokens, older protocols | Whoever owns the `ProxyAdmin` contract |
| **UUPS** ([ERC-1822](https://eips.ethereum.org/EIPS/eip-1822) lineage) | ERC-1967 slot in the proxy | In the logic contract | Newer protocols; cheaper to deploy | A missing or weak `_authorizeUpgrade` check |
| **Beacon** | In a separate beacon contract | In the beacon | Many identical vaults or accounts | One switch changes **all** of them |
| **Diamond** ([ERC-2535](https://eips.ethereum.org/EIPS/eip-2535)) | A table from function to logic contract | `diamondCut`, which adds, replaces or removes functions | Very large systems | Many contracts sharing one storage |
| **Forwarding** (USDT) | An address variable in the old contract | `deprecate` in the old contract | Legacy tokens | A plain call, so data does not carry over |

Two details explain most of the design differences.

**Selector clashes.** Solidity identifies a function by the first 4 bytes of a hash. The proxy's `upgradeTo` and some unrelated function in the logic contract can share those bytes, and the compiler checks for this inside one contract "but not when the collision happens across different ones". The transparent pattern avoids the ambiguity by looking at the caller: the admin only ever reaches the proxy's own functions, and everyone else is always forwarded ([OpenZeppelin](https://docs.openzeppelin.com/upgrades-plugins/proxies)). UUPS avoids it by having no upgrade function in the proxy at all.

**Losing the ability to upgrade.** Since UUPS upgrade logic lives in the implementation, installing a version without it would freeze the contract for good. OpenZeppelin's version checks that a new implementation identifies itself as UUPS-compatible. It also means upgradeability "can eventually be removed" on purpose ([OpenZeppelin](https://docs.openzeppelin.com/contracts/api/proxy)).

Solana builds the same idea into the platform. A program account holds a fixed pointer to a data account with the bytecode and an **upgrade authority**. An upgrade takes effect in the next slot, and setting the authority to `None` "makes the program immutable and permanently prevents further updates" ([Solana docs](https://solana.com/docs/core/programs/program-deployment)). There is no storage collision with a proxy, but the authority question is the same.

### USDT and USDC, Two Ways to Replace a Token

The two largest dollar tokens show two generations of the idea ([[Stablecoin Freezes and Issuer Blacklists]] covers their other powers).

- **USDC is a proxy.** Calls go to `FiatToken` by `delegatecall`, using the unstructured-storage pattern. "Only the `admin` role may call `upgradeTo` or `upgradeToAndCall`" ([Circle](https://www.github.com/circlefin/stablecoin-evm/blob/master/doc/tokendesign.md)). Balances stay where they are and the rules change around them.
- **USDT has a forwarding switch.** The owner calls `deprecate(newAddress)`, and from then on `transfer`, `transferFrom`, `approve`, `balanceOf`, `allowance` and `totalSupply` are passed to the new contract. These are ordinary calls, so the new contract works on **its own** storage and must be told who the original sender was. That is why it needs special entry points such as `transferByLegacy(msg.sender, ...)` ([code walkthrough](https://rya-sge.github.io/access-denied/2025/07/06/tether-stablecoin-overview)). My reading of the same code: the new contract would have to import or look up every old balance, and it must trust the old address to report senders honestly.

For a holder the result is the same. In both cases the issuer can change what the token does without asking.

### Storage Collisions, With the Audius Bytes

On July 23, 2022 an attacker took 18,564,497 AUDIO tokens from Audius's treasury. The proxy stored its admin's address in slot 0. The logic contract used an OpenZeppelin base whose first two variables, the booleans `initialized` and `initializing`, were also in slot 0 ([Audius](https://blog.audius.co/posts/audius-governance-takeover-post-mortem-7-23-22)).

Small variables are packed from the low end of the slot. So the two pieces of code read the same bytes like this:

| Bytes of slot 0 | Upper bytes of the address | Second-lowest byte | Lowest byte |
|---|---|---|---|
| **Stored value** | the rest of the admin's address | `0xab` | `0xac` |
| **Proxy reads** | admin address | admin address | admin address |
| **Logic reads** | nothing | `initializing` = true (any nonzero byte) | `initialized` = true |

The guard on `initialize()` lets the call through while `initializing` is true, because that normally means setup is under way. Here it was always true, so **anyone could run the setup functions again, at any time**. The attacker did, gave themselves voting power, and passed a proposal to send the treasury to their wallet. The contracts had been live with this fault since October 2020 and had passed two audits.

Three fixes are now standard:

1. **Put the proxy's variables somewhere no compiler will.** ERC-1967 derives the slot from a hash:

$$
\text{slot}_{\text{impl}} = \text{keccak256}(\texttt{"eip1967.proxy.implementation"}) - 1
$$

   In plain English: take a hash of a fixed name as the position, so ordinary variables counting up from 0 will never reach it. The $-1$ is there "so the preimage of the hash cannot be known", which stops someone arranging a mapping entry that lands on the same slot ([ERC-1967](https://eips.ethereum.org/EIPS/eip-1967)).

2. **Only append.** A new version may add variables after the old ones and never reorder, retype or remove them. Base contracts used to reserve a **gap**, for example 50 empty slots, and shrink it by one for every variable added ([OpenZeppelin](https://www.openzeppelin.com/news/validate-smart-contract-storage-gaps-with-openzeppelin-upgrades-plugins)).
3. **Give each module its own region.** ERC-7201 hashes a module's name to a starting slot: $\text{keccak256}(\text{keccak256}(id) - 1)\ \&\ \sim\!\texttt{0xff}$. The result is a location away from the default layout and from other modules, aligned to a block of 256 slots ([ERC-7201](https://eips.ethereum.org/EIPS/eip-7201)). OpenZeppelin's 5.x upgradeable contracts use it, which "allows us to freely add new state variables in the future" ([docs](https://docs.openzeppelin.com/contracts/upgradeable)).

*Worked example of a version collision (illustrative).*

| Slot | v1 declares | Stored | v2 declares | v2 reads |
|---|---|---|---|---|
| 0 | `address owner` | `0x5a…91` | `uint256 withdrawCap` (**inserted**) | an enormous number: the owner's address read as an integer |
| 1 | `uint256 totalSupply` | 1,000,000 | `address owner` | address `0x…0f4240` (1,000,000 in hex) |
| 2 | *(unused)* | 0 | `uint256 totalSupply` | 0 |

The contract now has no effective withdrawal cap, is owned by an address nobody controls, and reports no supply. Appending `withdrawCap` in slot 2 would have been safe.

It happens in practice. Pike Finance added pause functions in 2024; the new flags landed on the slot holding its "already initialized" marker and reset it, so `initialize()` opened up again, and about \$1.68 million left on April 30 ([CertiK](https://www.certik.com/blog/pike-finance-incident-analysis)). At scale, CRUSH scanned contracts from 2015 to April 2023, flagged 14,891 as potentially vulnerable and built working exploits for 956 ([NDSS 2024](https://seclab.cs.ucsb.edu/files/publications/ruaro24crush.pdf)). Zhang et al. were stricter about proxy-against-logic conflicts and version-against-version ones, and confirmed 1 and 15 real cases ([ICSE 2025](https://mainarke.github.io/assets/papers/icse25_zhang.pdf)). Collisions are common, and ones that cost money are rare.

### Initialization, the Constructor That Never Ran

A constructor runs once, at deployment, against the new contract's own storage. The proxy's storage never sees it. So upgradeable contracts replace it with an ordinary function, usually `initialize()`, which must run exactly once. That turns a guarantee the platform used to give into something each team must get right. It fails in four ways:

| Failure | What goes wrong | Example |
|---|---|---|
| **Logic contract left open** | Someone else initializes the shared code and becomes its owner | Parity 2017; Wormhole 2022 (caught) |
| **Proxy left open** | Deploy and initialize are two transactions, and an attacker gets in between | USPD, 2025 |
| **Runs twice** | The "done" flag is lost or misread | Audius 2022; Pike 2024 |
| **A step is skipped** | New variables stay at zero | Ronin 2024 |

**Ronin, August 6, 2024.** The bridge's upgrade defined several numbered setup functions. The script called version 4 and skipped version 3, which would have set the total validator weight. That left it at zero, so the required number of votes was zero too, and withdrawals needed no approval. A bot front-ran the attacker and most of the money, over \$10 million, was returned ([Cointelegraph on Verichains](https://cointelegraph.com/news/ronin-bridge-hack-upgrade-script-verichains)). **Zero is a dangerous default**: it often means "no limit" or "already satisfied". Nomad fell the same way. A new check treated the zero root as proven, unproven messages carry a zero root, and over \$190 million was taken in August 2022 ([Nomad](https://medium.com/nomad-xyz-blog/nomad-bridge-hack-root-cause-analysis-875ad2e5aacd); [Mandiant](https://cloud.google.com/blog/topics/threat-intelligence/dissecting-nomad-bridge-hack)).

**The hidden middleman.** In July 2025 researchers found an attacker racing teams between those two transactions. Instead of keeping the contract, they inserted their own proxy between the real one and the real logic, and **let the team's setup succeed**. Everything looked normal. The middle layer wrote a decoy address into an old-standard slot, so Etherscan showed the legitimate code, and it put itself back after every transaction, so an ordinary upgrade didn't remove it. Dedaub counted "tens of contracts" on several chains ([Dedaub](https://dedaub.com/blog/the-cpimp-attack-an-insanely-far-reaching-vulnerability-successfully-mitigated/)). One went unnoticed: USPD's proxy was captured on September 16, 2025 and used eleven weeks later, on December 4, to take about \$1 million ([Rekt](https://rekt.news/uspd-rekt)).

The fix is to make the two steps one. Pass the encoded `initialize` call to the proxy's constructor, so it is created already initialized or not at all ([Nethermind](https://www.nethermind.io/blog/cpimp-attack-how-uninitialized-proxies-are-exploited-during-deployment)). It is the same lesson as [[Distributed Transactions]]: a gap between two steps that must go together is where someone else gets in.

### Every Path to the Code Pointer

People check who can call `upgradeTo`. The pointer can move in other ways, and the attacker needs only one.

```mermaid
flowchart TB
    K[Signers' keys and laptops] --> S[Multisig]
    V[Token votes] --> G[Governor]
    G --> T[Timelock]
    S --> PA[ProxyAdmin or UUPS role]
    T --> PA
    PA --> P[(Implementation slot)]
    PA2[ProxyAdmin of the timelock itself] -. can replace .-> T
    B[Beacon owner] --> P
    D[Any delegatecall to attacker code] -. writes the slot directly .-> P
    I[Open initialize function] -. becomes owner .-> PA
```

| Path | How it is abused | Case |
|---|---|---|
| One admin key | Steal it, grant a role, upgrade | **Wasabi**, April 2026: one externally owned account held admin; its timelock value "was set to zero"; about \$5 million on four chains ([Halborn](https://www.halborn.com/blog/post/explained-the-wasabi-protocol-hack-april-2026)) |
| Multisig, keys stored together | Meet the threshold from one device | **Humanity Protocol**, June 2026: seven keys, including three of six and three of five Safe owners, were backed up to one machine; no timelock on either `ProxyAdmin` ([QuillAudits](https://www.quillaudits.com/blog/hack-analysis/humanity-protocol-admin-key-compromise)) |
| Multisig, signers misled | Get real signatures on the wrong thing | **Bybit**, February 2025: signers approved what looked like a transfer. It was a `delegatecall` that overwrote slot 0, where the wallet keeps its own code pointer ([NCC Group](https://www.nccgroup.com/research/in-depth-technical-analysis-of-the-bybit-hack/)) |
| Beacon owner | One transaction changes every vault | **DexFi**, December 20, 2026: a 2-of-3 Safe signed new code for the shared beacon ([Panda Security](https://dev.to/pandasecurity/dexfi-exploit-safe-signed-beacon-upgrades-drain-lp-vaults-5f4c)) |
| Governance vote | Win or buy the vote; describe it as something else ([[DAO Governance Attacks]]) | **Unlock DAO**, December 1, 2026 ([Unlock](https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of)) |
| The guard's own upgrade path | Replace the timelock | **Unlock** again: the timelock was itself behind a proxy ([The Industry Spread](https://theindustryspread.com/unlock-protocol-base-vote-transferred-proxy-admins/)) |

Bybit is the sharpest lesson. Its wallet had **no upgrade function being used**. Any contract that can `delegatecall` to an address chosen at call time is upgradeable, whether or not anyone calls it that. The attackers took more than \$1.4 billion.

So the strength of an upgradeable system is that of its weakest path:

$$
\text{Cost to take over} \;=\; \min_{p \,\in\, \text{paths}} \text{cost}(p)
$$

In plain English: adding a careful 5-of-9 multisig with a week's delay achieves nothing while one forgotten deployer key still holds an admin role. *Example (illustrative):* paths are (a) five of nine separate hardware keys plus seven days, (b) one hot deployer key, (c) a vote needing 3% of tokens. The answer is (b).

Two features of [[Failure Models|failure independence]] matter for the multisig itself. Its threshold counts *keys*, while an attacker counts *devices and people*. And the same team often holds the same role on every chain, so one compromise spreads to all of them at once, as in Humanity (two chains), DexFi (three) and Wasabi (four).

### Timelocks and the Exit Inequality

A **timelock** sits between a decision and its effect. In OpenZeppelin's version, a *proposer* schedules an operation, it waits at least the *minimum delay*, and then an *executor* can run it. Changing the delay must go through the timelock too, and for self-governance the admin role "should only be given to the timelock itself" ([docs](https://docs.openzeppelin.com/contracts/4.x/api/governance)).

The delay protects a user only if they can be out before it ends:

$$
T_{\text{notice}} + T_{\text{decide}} + T_{\text{exit}} \;<\; D
$$

In plain English: the time for someone to spot the change and tell you, plus the time you need to react, plus the time the protocol takes to let you withdraw, must be shorter than the delay.

*Worked example (illustrative numbers).* A protocol has a 2-day timelock. A monitoring team flags a bad upgrade after 6 hours, and a user reads the alert 20 hours later.

| Withdrawal time | Total | Against $D$ = 48 h | Protected? |
|---|---|---|---|
| Instant | 26 h | 22 h to spare | Yes |
| 7-day unstaking queue | 194 h | 146 h too late | **No** |
| Instant, but 30% of the pool is free and everyone runs | 26 h for the first in line | Depends on the queue | Some |

This is the counterpart of the [[Optimistic Oracles and Challenge Windows|challenge window]] rule: a window is worth its length minus everything that must happen inside it.

A delay cuts both ways. If a bug is being exploited, the fix waits $D$ as well:

- **Compound, September 30, 2021.** An upgrade gave out too many COMP rewards. A fix was ready within a day, but "the update won't take effect until a seven-day time-lock on code updates has passed". More tokens became claimable while everyone watched ([Cointelegraph](https://cointelegraph.com/news/compounding-problems-65m-more-comp-at-risk-as-devs-wait-for-time-locked-bug-fix)). Those seven days are the whole process: a 2-day review, a 3-day vote and 2 days queued ([Compound docs](https://docs.compound.xyz/v2/governance/)).
- **Compound again, August 30, 2022.** An oracle upgrade, audited by three firms, made every cETH call fail. The fix was proposed within an hour and took a week ([Cointelegraph](https://cointelegraph.com/news/compound-ceth-market-bricked-by-update-7-day-wait-on-vote-to-fix-it)).

Designers get around this by giving different powers different speeds:

| Power | Speed | Why it can be safe |
|---|---|---|
| **Pause** | Instant, small committee | Compound's guardian can only stop Mint, Borrow, Transfer and Liquidate. It can't block Redeem or Repay ([docs](https://docs.compound.xyz/v2/governance/)) |
| **Cancel** a queued change | Instant, separate party | It can only keep things as they are |
| **Upgrade** | Slow | It can do anything |
| **Emergency upgrade** | Instant, high threshold | Rollup security councils; the threshold and independence of members carry all the weight |

**Notice without a veto isn't enough.** Unlock's team saw the malicious proposal, submitted on November 18, 2026, and warned users in public. The vote passed with 60.79%, and the timelock's two days ran out. There was no canceller role, so nobody could stop it ([Unlock](https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of); [Panda Security](https://dev.to/pandasecurity/unlock-dao-vote-handed-its-timelock-keys-to-an-attacker-59a1)). [[DAO Governance Attacks#Who Can Say Stop|DAO Governance Attacks]] compares who can hold that power. A canceller has its own risk, though. OpenZeppelin warns that several proposers who can cancel may block their own removal.

**A delay that grows with objections.** Lido's stakers can take days or weeks to leave ([[Liquid Staking and Stake Concentration#The Exit Queue Is a Shared Resource|the exit queue]]), so a fixed delay doesn't fit. Its Dual Governance starts from a 3-day timelock. Once holders lock 1% of Lido's staked ETH in protest, the delay grows, from 5 days up to 45, and at 10% execution is blocked until those who objected have withdrawn ([guide](https://docs.lido.fi/guides/dg-guide); [explainer](https://blog.lido.fi/dual-governance-101-explainer/)). In terms of the inequality, $D$ stretches as more people need $T_{\text{exit}}$.

### What an Audit of Today's Code Covers

An audit examines a particular set of source files at a particular commit. For an upgradeable system, that leaves four gaps:

| Gap | What the auditor didn't see | Case |
|---|---|---|
| **Next version** | Code installed later | Euler, 2023: a function added while fixing an earlier reported bug was exploited for nearly \$200 million. That change had itself been audited ([The Block](https://www.theblock.co/post/249413/euler-finance-whitehat-unknowingly-caused-200-million-hack)) |
| **The combination** | Proxy and logic, or old data and new code, together | Audius: two audits, and the fault was between two contracts |
| **The deployment** | Scripts, parameters, initialization | Ronin's skipped step. USPD was audited by two firms, and the malicious part was added at deployment, outside the code they reviewed |
| **The authority** | Who holds the keys, and how | Humanity: "This was not a smart contract vulnerability" ([QuillAudits](https://www.quillaudits.com/blog/hack-analysis/humanity-protocol-admin-key-compromise)) |

Audits of an upgrade also miss things in the ordinary way. Nomad's fatal line was added on May 26, 2022 while tidying up audit findings. It was in the commit covered by the re-audit, went live on June 21, and was exploited in August ([Nomad](https://medium.com/nomad-xyz-blog/nomad-bridge-hack-root-cause-analysis-875ad2e5aacd)).

An audit result is therefore more like a cached value than a property. It is valid for one key, roughly (code, storage layout, configuration, admin), and any upgrade makes it stale. The proposed standard for publishing audits on chain doesn't solve this. ERC-7512, still a draft, identifies the audited contract by chain and address, says it "explicitly does **not** mention polymorphic contracts and proxies", and leaves handling them to auditors and implementers ([ERC-7512](https://eips.ethereum.org/EIPS/eip-7512)). For a proxy, the address stays the same while the code changes.

Before relying on "it's audited", ask:

1. Does the address hold a proxy? Read the ERC-1967 slots directly, since explorer pages can be fooled.
2. Is the code now in that slot the code in the report?
3. Who can change it? Follow the chain of owners until you reach people, not contracts.
4. How long is the delay, does it cover **every** path, and can someone cancel?
5. Can you withdraw inside that delay?

### A Safer Upgrade, Step by Step

Since nothing can be tried on 1% of users, the checks all come first.

1. **Compare layouts automatically.** OpenZeppelin's tools reject reordered, retyped and, by default, renamed variables, and flag constructors, `delegatecall` and `selfdestruct` ([FAQ](https://docs.openzeppelin.com/upgrades-plugins/faq)).
2. **Rehearse on a copy of the live chain.** Run the exact transaction, script included, against current state. Then test old balances, old approvals and withdrawals. It is a private version of the [[Testnet Lifecycle and Shadow Forks|shadow forks]] used for Ethereum itself.
3. **Check your callers.** In May 2023 an Aave v2 change that worked on Ethereum froze about \$110 million on Polygon, because the contracts there used a different interface ([Cointelegraph](https://cointelegraph.com/news/bug-in-aave-v2-polygon-causes-some-assets-to-become-stuck-in-contracts)). The 2025 study found 3,923 upgrades that removed a public function ([arXiv 2508.02145](https://arxiv.org/html/2508.02145v1)).
4. **Upgrade and initialize in one transaction** with `upgradeToAndCall`, then assert that key values, such as thresholds, are not zero.
5. **Queue it in public, with the source verified,** and have someone other than the author decode what the queued bytes do. Unlock's proposal was titled as an AI integration.
6. **Keep a pause ready** that can stop deposits without trapping withdrawals.
7. **Watch the pointers.** Alert on any change to the implementation, admin or beacon slot, and on role grants and timelock settings ([[Onchain Threat Monitoring and Shared Blocklists]]).

## ***Where It Is Now***

---

*As of December 25, 2026. The coding mistakes now have standard fixes, and the big losses come through valid signatures and valid votes. Rollups show how far the largest systems still are from giving users real notice.*

**A year of admin-path losses.** The first row isn't a proxy upgrade. It is here because the same missing delay did the damage.

| Date (2026) | System | What failed | Loss |
|---|---|---|---|
| Apr 1 | Drift (Solana) | A 2-of-5 multisig with a zero timelock; two pre-signed transactions handed over admin | \$285.3 million ([BlockSec](https://blocksec.com/blog/drift-protocol-incident-multisig-governance-compromise-via-durable-nonce-exploitation)) |
| Apr 23 | Conduit USDC gateway (Arbitrum) | Malicious proxy upgrade | About \$6.59 million ([Blockaid](https://www.blockaid.io/blog/compromised-private-keys-remain-the-biggest-source-of-defi-losses)) |
| Apr 30 | Wasabi | One deployer key | About \$5 million |
| Jun 8 to 9 | Humanity Protocol | Seven keys on one machine | About \$36 million; the attacker still held the BNB Chain token's admin when the report came out ([The Defiant](https://thedefiant.io/news/hacks/humanity-protocol-post-mortem-malware-developer-machine-seven-keys)) |
| Dec 1 | Unlock DAO (Base) | A contested vote; no canceller | 2,697 USDC and about 0.5 WETH from the treasury, then 1,207.65 USDC from eight wallets ([Yahoo Finance](https://finance.yahoo.com/markets/crypto/articles/unlock-dao-attacker-pulled-usdc-084751970.html)) |
| Dec 20 | DexFi (Base, Arbitrum, Robinhood Chain) | Two of three Safe signers, both of which DexFi treats as compromised | \$1.2 million or more, a preliminary figure from Blockaid; DexFi promises a post-mortem ([CoinGabbar](https://www.coingabbar.com/en/dex-finance-hack-1-2m-lp-funds-drained-three-chains)) |

Unlock's loss in dollars was small. Even so, Unlock Labs announced its wind-down on December 12, with hosted services due to end on January 15, 2027 ([Unlock](https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of)).

- **The category has a name.** OWASP's 2026 Smart Contract Top 10 includes "Proxy and Upgradeability Vulnerabilities" as SC10. It recommends timelocks, multi-step upgrades, layout checks and no single-key admins ([OWASP](https://scs.owasp.org/sctop10/SC10-ProxyAndUpgradeabilityVulnerabilities/)).
- **Rollups are upgradeable contracts too.** The bridge holding a rollup's deposits is one. ETHBEAT (formerly L2BEAT) requires, for Stage 1, that upgrades from outside the Security Council give at least a 7-day exit window, and that blocking withdrawals would need at least 75% of the council. Stage 2 asks for 30 days, except for bugs proven on chain ([Stages](https://ethbeat.org/stages)).
- **Most don't get there.** Of the 23 projects in its summary table on December 25, 13 were Stage 0, 6 Stage 1 and 4 Stage 2. **Twelve listed no exit window at all**, including the Stage 1 chains Base, OP Mainnet, Ink and Unichain. Arbitrum One and Starknet listed 10 and 7 days for regular upgrades and none for emergency ones ([ETHBEAT](https://ethbeat.org/layer2s/summary); its Arbitrum page also gives about 17.4 days in another section). See [[Rollup Escape Hatches and Forced Inclusion]] for what users can do then, and for Loopring, whose team used a no-delay upgrade in June 2026 to replace its self-service exit with a team-run payout.
- **Rules are being tightened.** A December 2025 proposal would require Stage 1 guarantees to hold "even if the Security Council is permanently inactive". ETHBEAT's [Arbitrum page](https://ethbeat.org/layer2s/projects/arbitrum) now says it "passes the walkaway test"; I couldn't confirm when the rule formally took effect. ([Proposal thread](https://forum.ethbeat.org/t/stage-1-requirements-update-security-council-walkaway-test/412).)

## ***Trade-offs & Open Problems***

---

*There is no setting that is both quick to fix and slow to abuse. The open questions are about making the delay smarter, limiting what an upgrade may do, and proving who really holds the keys.*

| Choice | You gain | You give up |
|---|---|---|
| Immutable | Nothing to steal but the code's own bugs | Any fix in place |
| Upgradeable, long delay | Users can leave; attacks are visible | Days of exposure during a live bug |
| Upgradeable, no delay | Fast fixes | Any key compromise is total |
| Emergency council | Fast fixes with several people involved | Trust moves to the council |
| Make immutable later | Fixes early on, promises later | The promise depends on actually doing it |

- **Unlimited upgrades.** Normally an upgrade can install anything. Limiting it, for example to code that keeps withdrawals open or passes a proof of some property, would shrink $\mathcal{U}$ instead of only slowing it down. I found no widely used standard for this. [[Formal Methods in Practice]] covers the proof side.
- **Key independence can't be seen on chain.** A 3-of-5 looks the same whether the keys are held by five people or one laptop. Humanity's looked fine until it wasn't.
- **Votes are cheap when few people vote.** Sixteen wallets voted on Unlock's final proposal. [[DAO Governance Attacks]] works out the price of a majority. Its team's conclusion: "The formal validity of a governance decision does not guarantee its legitimacy."
- **Signers can't read what they sign.** Bybit's failure was at the screen. Decoding and simulating admin transactions before signing ([[Transaction Simulation for Wallet Security]]) helps only if the device doing it isn't the compromised one.
- **Shared code is shared risk.** A beacon makes a fix reach every vault, and gives an attacker the same reach. That is the [[Zonal Isolation and Cell-Based Architecture|cell-based]] argument in a new place: split large populations across several beacons with separate owners.
- **Measurement gaps.** I found no recent census of who controls upgradeable contracts by value (single key, multisig, timelock). The studies count contracts, and a few hold most of the money. The prevalence figures here stop in 2023 or earlier.

## ***Resources***

---

*Standards first, then the measurement papers, then post-mortems written by the teams involved, then secondary accounts.*

- [ERC-1967: Proxy Storage Slots](https://eips.ethereum.org/EIPS/eip-1967) (Final), [ERC-1822: UUPS](https://eips.ethereum.org/EIPS/eip-1822) (Stagnant), [ERC-1167: Minimal Proxy](https://eips.ethereum.org/EIPS/eip-1167) (Final), [ERC-2535: Diamonds](https://eips.ethereum.org/EIPS/eip-2535) (Final)
- [ERC-7201: Namespaced Storage Layout](https://eips.ethereum.org/EIPS/eip-7201) (Final), [EIP-6780: SELFDESTRUCT only in same transaction](https://eips.ethereum.org/EIPS/eip-6780) (Final), [ERC-7512: Onchain Representation for Audits](https://eips.ethereum.org/EIPS/eip-7512) (Draft)
- OpenZeppelin: [Proxy Upgrade Pattern](https://docs.openzeppelin.com/upgrades-plugins/proxies), [proxy API](https://docs.openzeppelin.com/contracts/api/proxy), [Upgrades FAQ](https://docs.openzeppelin.com/upgrades-plugins/faq), [TimelockController](https://docs.openzeppelin.com/contracts/4.x/api/governance) (4.x docs)
- [Zhang et al., An Empirical Study of Proxy Contracts at the Ethereum Ecosystem Scale](https://mainarke.github.io/assets/papers/icse25_zhang.pdf) (ICSE 2025)
- [Ruaro et al., Not your Type! Detecting Storage Collision Vulnerabilities in Ethereum Smart Contracts](https://seclab.cs.ucsb.edu/files/publications/ruaro24crush.pdf) (NDSS 2024)
- [Bodell et al., Proxy Hunting](https://www.usenix.org/conference/usenixsecurity23/presentation/bodell) (USENIX Security 2023; eleven design patterns and 2,546 issues)
- [The Dark Side of Upgrades](https://arxiv.org/html/2508.02145v1) (arXiv, Aug 2025; 37 incidents, eight risk types)
- Post-mortems by the teams: [Parity](https://medium.com/paritytech/a-postmortem-on-the-parity-multi-sig-library-self-destruct-63daca3a4cf7), [OpenZeppelin UUPS](https://forum.openzeppelin.com/t/uupsupgradeable-vulnerability-post-mortem/15680), [Audius](https://blog.audius.co/posts/audius-governance-takeover-post-mortem-7-23-22), [Nomad](https://medium.com/nomad-xyz-blog/nomad-bridge-hack-root-cause-analysis-875ad2e5aacd), [Unlock](https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of)
- [Dedaub, The CPIMP attack](https://dedaub.com/blog/the-cpimp-attack-an-insanely-far-reaching-vulnerability-successfully-mitigated/) (Jul 2025) and [Nethermind on preventing it](https://www.nethermind.io/blog/cpimp-attack-how-uninitialized-proxies-are-exploited-during-deployment)
- [NCC Group, In-Depth Technical Analysis of the Bybit Hack](https://www.nccgroup.com/research/in-depth-technical-analysis-of-the-bybit-hack/)
- [ETHBEAT Stages](https://ethbeat.org/stages) and [the Stage 1 walkaway-test thread](https://forum.ethbeat.org/t/stage-1-requirements-update-security-council-walkaway-test/412)
- [Lido LIP-28, Dual Governance](https://research.lido.fi/t/lip-28-dual-governance/10032)

## ***Related Notes***

---

*The deployment ideas this inherits, the permissions it undermines, and the systems that sit behind a proxy.*

- [[Safe Configuration Rollout]] — staged exposure and rollback, the two tools an on-chain upgrade doesn't have.
- [[Online Schema Change]] — changing the meaning of stored data under live traffic; append-only layouts are the same discipline.
- [[Feature Flag Systems]] — the other way to change behaviour without a deploy, with the same question of who may flip the switch.
- [[Reconfiguration]] — changing who is in charge of a running system safely.
- [[DAO Governance Attacks]] — what happens when the upgrade power belongs to a token vote and someone buys it.
- [[Stablecoin Freezes and Issuer Blacklists]] — what USDT's and USDC's owners can do today, before any upgrade.
- [[Approval and Permit Phishing]] — what it means to approve a spender whose code can change.
- [[Account Abstraction and Smart Accounts]] and [[EIP-7702 Delegation Phishing and Wallet Defenses]] — code pointers on personal accounts, and what happens when one is hijacked.
- [[Transaction Simulation for Wallet Security]] — previews go stale if the code changes between the check and the block.
- [[Onchain Threat Monitoring and Shared Blocklists]] — watching for pointer changes and role grants.
- [[Optimistic Oracles and Challenge Windows]] — sizing a window so that honest people can act inside it.
- [[Prediction Market Resolution]] — admin overrides that can set a market's result.
- [[Offchain Resolution and CCIP-Read Gateways]] — immutable verifiers against upgradeable ones, in ENS.
- [[Restaking and Shared Security]] — contracts where slashing rules and withdrawal delays meet upgrade power.
- [[Liquid Staking and Stake Concentration]] — staking pools, where the contract layer reaches more stake than any operator.
- [[Zonal Isolation and Cell-Based Architecture]] — limiting how much one change can touch.
- [[Failure Models]] — why keys that fail together shouldn't be counted separately.
- [[Distributed Transactions]] — the danger in the gap between two steps that belong together.
- [[Formal Methods in Practice]] — proving properties that every version must keep.
- [[Rollup Escape Hatches and Forced Inclusion]] — what an upgrade delay has to cover before it counts as an exit window.
- Planned: [[Cross-Chain Bridge Security]].
