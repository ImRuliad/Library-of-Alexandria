---
aliases:
  - Human-Readable Names
  - Homoglyph Attacks
  - Homograph Attacks
  - ENS Security
  - ENS Normalization
  - Name Dropcatching
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - naming
  - security
  - phishing
  - wallets
status: complete
sources:
  - https://www.cs.princeton.edu/courses/archive/spr17/cos518/papers/zooko-triangle.pdf
  - https://eips.ethereum.org/EIPS/eip-137
  - https://docs.ens.domains/ensip/15
  - https://docs.ens.domains/ensip/10
  - https://docs.ens.domains/ensip/19
  - https://eips.ethereum.org/EIPS/eip-3668
  - https://eips.ethereum.org/EIPS/eip-7828
  - https://ens.domains/blog/post/on-eth-chain-registry
  - https://ens.domains/blog/post/ens-staying-on-ethereum
  - https://ens.domains/blog/post/ensv2-architecture
  - https://ens.domains/blog/post/how-ens-normalization-works
  - https://docs.ens.domains/dao/proposals/6.43/
  - https://docs.ens.domains/registry/eth
  - https://support.ens.domains/en/articles/7901658-what-are-homoglyphs-and-lookalike-ens-names
  - https://support.ens.domains/en/articles/7900404-the-story-of-ens
  - https://ensdomains.substack.com/p/ens-token-allocation-claiming-opens
  - https://crypto.news/ensv2-ethereum-mainnet-nft-name-upgrades/
  - https://ens.tools/blog/ensv2-what-changes-for-name-holders
  - https://www.securitee.org/files/ens_domains_imc2024.pdf
  - https://par.nsf.gov//servlets/purl/10611821
  - https://muhammad-muzammil.github.io/eurosec26.pdf
  - https://arxiv.org/abs/2104.05185v1
  - https://www.researchgate.net/publication/391044741_Beyond_Visual_Confusion_Understanding_How_Inconsistencies_in_ENS_Normalization_Facilitate_Homoglyph_Attacks
  - https://www.gabrilovich.com/publications/papers/homograph.html
  - https://www.xudongz.com/blog/2017/idn-phishing/
  - https://chromium.googlesource.com/chromium/src/+/main/docs/idn.md
  - https://cointelegraph.com/news/wallet-impersonation-scam-ens-uniswap
  - https://discuss.ens.domains/t/eth-limo-dns-hijack-post-mortem/22079
  - https://reports.immunefi.com/ens-or-audit-competition/92925-w-a-critical-the-manager-profile-page-normalizes-the-name-for-the-owner-query-but-not-for-the
created: 2026-12-20
updated: 2026-12-25
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Zooko's Triangle and Petnames|Zooko's Triangle and Petnames]]
    - [[#Code Points, Glyphs and Normal Forms|Code Points, Glyphs and Normal Forms]]
    - [[#Names Are Pointers With an Owner and an Expiry|Names Are Pointers With an Owner and an Expiry]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Resolution End to End|Resolution End to End]]
    - [[#ENSIP-15 Normalisation|ENSIP-15 Normalisation]]
    - [[#What Normalisation Cannot Stop|What Normalisation Cannot Stop]]
    - [[#Wildcard and Offchain Resolvers|Wildcard and Offchain Resolvers]]
    - [[#Primary Names and Forward Verification|Primary Names and Forward Verification]]
    - [[#Expiry, Grace and Dropcatching|Expiry, Grace and Dropcatching]]
    - [[#Interoperable Names (ERC-7828)|Interoperable Names (ERC-7828)]]
    - [[#What Wallets Should Check|What Wallets Should Check]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Human-readable names such as `alice.eth` replace copying 40 hex characters, which kills [[Address Poisoning and Lookalike Addresses|address poisoning]] at its root. But a name is a mutable pointer with an owner, a resolver and an expiry date, written in Unicode, so it brings three new attacks: lookalike spellings, records that change under you, and names that lapse and get re-registered by someone else.*

- **What ENS is.** The Ethereum Name Service maps names to records (addresses on many chains, text, content hashes) through a registry that says who owns a name and which resolver answers for it ([EIP-137](https://eips.ethereum.org/EIPS/eip-137)). It launched in May 2017 and since October 27, 2026 runs as ENSv2 on Ethereum mainnet ([crypto.news](https://crypto.news/ensv2-ethereum-mainnet-nft-name-upgrades/)).
- **Homoglyphs.** Cyrillic `е` draws like Latin `e`, so `ens.eth` and `еns.eth` are separate names with separate owners ([ENS support](https://support.ens.domains/en/articles/7901658-what-are-homoglyphs-and-lookalike-ens-names)). ENSIP-15 (final, 2023) rejects mixed-script and single-character whole-script confusables, but says itself that "Not all normalized names are visually unambiguous" ([ENSIP-15](https://docs.ens.domains/ensip/15)).
- **Typos, not glyphs, are the bulk.** A 2024 study found tens of thousands of squatting names across ENS, Unstoppable Domains and ADA Handles, targeting up to 37% of benign names, and every wallet tested let payments to typo names through without a warning ([Muzammil et al., eCrime 2024](https://par.nsf.gov//servlets/purl/10611821)).
- **Expiry.** 241,283 ENS names went through expiry and re-registration by a new owner from 2020 to 2023; 1,617 transactions from non-custodial senders went to new owners and seemed meant for the old ones, and none of seven wallets warned that a name had changed hands ([Muzammil et al., IMC 2024](https://www.securitee.org/files/ens_domains_imc2024.pdf)).
- **Resolvers.** Wildcard (ENSIP-10) and offchain (CCIP-Read, ERC-3668) resolvers let one contract answer for millions of names from a server, which scales names but means a name's answer is only as trustworthy as that resolver's verification ([ERC-3668](https://eips.ethereum.org/EIPS/eip-3668)).
- **Where it stands, December 20, 2026.** ENSv2 is live with per-name registries and roles; upgraded names get a 28-day grace period instead of 90 ([EP 6.43](https://docs.ens.domains/dao/proposals/6.43/)). ERC-7828 interoperable names (`alice.eth@base`) are in Review, with chain labels served from `on.eth` ([ERC-7828](https://eips.ethereum.org/EIPS/eip-7828)). Researchers have shown that context-aware wallet checks for typos and dropcatching cost tens of milliseconds ([EuroSec 2026](https://muhammad-muzammil.github.io/eurosec26.pdf)).

## ***The Problem***

---

*People can't compare 160-bit hashes, so they need names; names that anyone can register, spelled in a script with thousands of lookalike characters, owned for a fixed term and resolved through code someone else controls, give attackers new places to stand between the reader and the address.*

[[Address Poisoning and Lookalike Addresses]] shows the failure of raw addresses: people check only a few characters at each end, and anyone can write a lookalike into their history. The standard answer is to stop showing hex and show a name. That moves the trust problem rather than removing it:

- **The name is text, and text lies.** Unicode has many characters that render the same or nearly the same in common fonts. A name the user "reads correctly" can be a different string from the one they meant. This is the old web [[DNS]] *homograph* problem, now attached to irreversible payments.
- **The name is a pointer, and pointers move.** A name resolves to whatever its resolver returns now. Its owner can change the resolver or the address record; a parent can control its subnames; an offchain resolver answers from a server. The binding a user checked last month may not hold today.
- **The name is leased, not owned.** `.eth` names are registered for a term. When the term ends, after a grace period, anyone can register the name, and payments to it go to the new owner, while contacts, invoices and old posts still say the old name means the old person.
- **Every client resolves for itself.** There is no single "ENS server". Wallets, explorers, dapps and libraries each normalise, resolve and display names. If two of them normalise differently, or one normalises the owner lookup but not the record lookup, the same string can mean two different names in one screen.

So the systems question is end-to-end: a name is only safe if the whole chain (spelling → normal form → namehash → registry → resolver → record → display) gives the same answer to the sender, at send time, that the recipient intended.

## ***Foundations***

---

*Three ideas carry the topic: you can't have a name that is global, secure and memorable all at once without a trade-off; text equality is defined on code points, not on what people see; and a blockchain name is an owned, expiring pointer, not a fact.*

### Zooko's Triangle and Petnames

In 2001 Zooko Wilcox-O'Hearn argued that a namespace cannot be distributed (no central authority), secure (an attacker can't force a wrong answer) and human-usable all at once. [[DNS]] is human-usable and secure only by trusting registries such as VeriSign; self-certifying names such as hashes and public keys are distributed and secure but unreadable. His proposed fourth option was a *local* agent that maps self-authenticating names to names the user chose, the petname idea ([Zooko, 2001](https://www.cs.princeton.edu/courses/archive/spr17/cos518/papers/zooko-triangle.pdf)).

ENS's claim is to get all three by using a blockchain as the shared registry: global consensus replaces the central registrar. But the attacks in this note live in the corners the triangle predicts. A global, readable namespace has to let strangers register names that look like yours (homoglyphs, typos), and has to reclaim names nobody pays for (expiry). Petnames, a wallet address book, avoid both because only you can write them. That is why the defences in this note keep coming back to *your own history and contacts* as the trusted reference, exactly as for address poisoning.

### Code Points, Glyphs and Normal Forms

A *code point* is a number Unicode assigns to a character; a *glyph* is the picture a font draws. Equality in software is on code points, perception is on glyphs.

| Kind of trouble | Example | Why it fools people |
|---|---|---|
| Cross-script confusable | Latin `e` (U+0065) vs Cyrillic `е` (U+0435) | Identical glyphs in most fonts |
| Whole-script lookalike | `аррӏе` written entirely in Cyrillic | No script mixing to flag |
| Invisible characters | zero-width joiner U+200D, variation selectors | Draw nothing, change the string |
| Same-script lookalikes | `vita1ik` vs `vitalik`, `rn` vs `m` | Every character is ordinary ASCII |
| Canonical equivalents | `é` as one code point or `e` + combining accent | Different bytes, same text |

*Normalisation* chooses one canonical string for each name so that equal-looking spellings that *should* be the same name hash the same (case, composed accents, stray variation selectors), and rejects spellings that are too dangerous to allow. Unicode's Technical Standard #39 defines *confusables* and *skeletons* for spotting lookalikes; browsers use it to decide when to show `xn--` punycode instead of Unicode ([Chromium IDN policy](https://chromium.googlesource.com/chromium/src/+/main/docs/idn.md)).

Normalisation can only merge or reject; it cannot make two *distinct allowed* names look different. That gap is the whole homoglyph problem.

### Names Are Pointers With an Owner and an Expiry

ENS splits naming into a **registry** and **resolvers** ([EIP-137](https://eips.ethereum.org/EIPS/eip-137)):

- The registry maps each name's hash (its *node*) to an owner and a resolver contract. Owners can create subnames.
- The resolver answers questions such as "what is the ETH address of this node?" Resolvers are ordinary contracts and can return anything their code says.
- Names are hashed with `namehash`, a recursive hash over labels:

$$
\text{namehash}(\varepsilon) = 0^{256}, \qquad \text{namehash}(\ell.\,r) = \text{keccak256}\big(\text{namehash}(r) \,\|\, \text{keccak256}(\ell)\big)
$$

*In plain English:* hash the parent's node together with the hash of the leftmost label. The registry never sees the readable name, only 32-byte nodes. So **any** change in the bytes of a label, an invisible character, a Cyrillic letter, gives an unrelated node with its own owner and records, and the contract layer cannot tell that two nodes "look alike".

*Worked example (illustrative).* For `pay.alice.eth`: compute $n_0 = 0^{256}$, then $n_1 = \text{keccak}(n_0 \| \text{keccak}(\texttt{eth}))$, $n_2 = \text{keccak}(n_1 \| \text{keccak}(\texttt{alice}))$, $n_3 = \text{keccak}(n_2 \| \text{keccak}(\texttt{pay}))$. If `alice` is typed with a Cyrillic `а`, the label hash at step 2 differs, so $n_2$ and $n_3$ are unrelated to the real ones: a different registry entry the real Alice never touched.

## ***How We Got Here***

---

*The homograph attack was demonstrated on the web in 2002, browsers spent fifteen years tightening display rules, ENS arrived in 2017 with a loose normalisation rule, and since 2023 ENS has had its own strict standard, offchain resolvers and, from October 2026, a rebuilt registry.*

```mermaid
timeline
    title Readable names and lookalikes, 2001 to 2026
    2001 : Zooko's triangle (Oct)
    2002 : Homograph attack paper, Cyrillic microsoft.com registered (CACM, Feb)
    2016 : ENS specification, EIP-137 (Apr 4)
    2017 : First .eth names (May)
         : apple.com punycode demo, fixed in Chrome 58 (Apr)
    2020 : Wildcard resolution ENSIP-10 (Feb 28) and CCIP-Read ERC-3668 (Jul 19) drafted
    2021 : ENS DAO and token, claims open Nov 8
    2023 : ENSIP-15 normalisation standard (Apr 3, later final)
    2024 : Fake ENS name matching Uniswap founder's address (Feb)
         : Typosquatting and dropcatching measurements (eCrime, IMC)
         : ERC-7828 created (Nov 27)
    2025 : Normalisation inconsistency paper at WWW (Apr)
    2026 : Namechain L2 dropped, ENSv2 to stay on L1 (Feb 6)
         : on.eth chain registry (Mar 11)
         : eth.limo gateway domain hijacked for about 5.5 hours (Apr 18)
         : Context-aware wallet defences at EuroSec (Apr)
         : ENSv2 live on Ethereum mainnet (Oct 27)
```

- **2001 to 2002, the theory and the first demo.** Zooko's triangle framed the trade-off ([Zooko](https://www.cs.princeton.edu/courses/archive/spr17/cos518/papers/zooko-triangle.pdf)). Gabrilovich and Gontmakher legally registered a Cyrillic lookalike of `microsoft.com` to show the homograph attack ([CACM 45(2), Feb 2002](https://www.gabrilovich.com/publications/papers/homograph.html)).
- **2017, whole-script homographs in browsers.** Xudong Zheng registered `xn--80ak6aa92e.com`, which Chrome, Firefox and Opera displayed as `аррӏе.com`. Browsers only hid labels that *mixed* scripts, and this one was all Cyrillic. Chrome fixed it in version 58; Mozilla replied that its threat model "specifically excludes whole-script homographs, because they can't be detected programmatically" ([Zheng, Apr 14, 2017](https://www.xudongz.com/blog/2017/idn-phishing/)). Chrome's policy today runs about a dozen checks, including a whole-script-confusable rule and a skeleton comparison against top domains ([Chromium](https://chromium.googlesource.com/chromium/src/+/main/docs/idn.md)).
- **2016 to 2017, ENS.** Nick Johnson's EIP-137 (created April 4, 2016) said each label "must be a valid normalised label as described in UTS46" and defined namehash ([EIP-137](https://eips.ethereum.org/EIPS/eip-137)). The first names were minted in May 2017 and ENS left the Ethereum Foundation in 2018 ([ENS support](https://support.ens.domains/en/articles/7900404-the-story-of-ens)). EIP-137 named no Unicode version and no exact IDNA flavour, so implementations drifted.
- **2020 to 2021, scaling and governance.** ENSIP-10 wildcard resolution (nick.eth and 0age, February 28, 2020) and ERC-3668 CCIP-Read (July 19, 2020) let names resolve through one parent resolver and offchain data ([ENSIP-10](https://docs.ens.domains/ensip/10); [ERC-3668](https://eips.ethereum.org/EIPS/eip-3668)). The ENS DAO's token claims opened November 8, 2021, with 25% airdropped to `.eth` holders ([ENS](https://ensdomains.substack.com/p/ens-token-allocation-claiming-opens)). An April 2021 study already counted "thousands of squatting ENS names" ([Xia et al.](https://arxiv.org/abs/2104.05185v1)).
- **2023, ENSIP-15.** raffy.eth's standard (created April 3, 2023) fixed the Unicode version, handled emoji, and added script groups and confusable checks, noting that UTS-46 "is insufficient to normalize emoji sequences" ([ENSIP-15](https://docs.ens.domains/ensip/15)).
- **2024, measurements.** In February, scammers registered an ENS name made from the Uniswap founder's address so some interfaces autocompleted it; Nick Johnson called autocomplete "far too dangerous" ([Cointelegraph, Feb 14, 2024](https://cointelegraph.com/news/wallet-impersonation-scam-ens-uniswap)). Stony Brook researchers measured typosquatting ([eCrime 2024](https://par.nsf.gov//servlets/purl/10611821)) and dropcatching ([IMC 2024](https://www.securitee.org/files/ens_domains_imc2024.pdf)).
- **2025.** Huang, Chintapalli, Wang and Gu presented "Beyond Visual Confusion: Understanding How Inconsistencies in ENS Normalization Facilitate Homoglyph Attacks" at WWW 2025 ([listing](https://www.researchgate.net/publication/391044741_Beyond_Visual_Confusion_Understanding_How_Inconsistencies_in_ENS_Normalization_Facilitate_Homoglyph_Attacks)); I could not read the paper itself, only its title and venue.
- **2026, ENSv2.** On February 6 ENS dropped its planned Namechain L2, citing a 99% fall in registration gas costs, and kept ENSv2 on L1 ([ENS blog](https://ens.domains/blog/post/ens-staying-on-ethereum)). ENSv2 went live on mainnet on October 27 ([crypto.news](https://crypto.news/ensv2-ethereum-mainnet-nft-name-upgrades/)).

## ***How It Works***

---

*A name is safe only if every hop from what the user typed to the address in the transaction is checked: normalise once, resolve through the right resolver, verify what offchain data claims, check reverse names forwards, and notice when the name or its answer has changed since the user last trusted it.*

### Resolution End to End

```mermaid
sequenceDiagram
    participant U as User
    participant W as Wallet
    participant UR as Universal Resolver (L1)
    participant R as Name's resolver
    participant G as Offchain gateway
    U->>W: types or pastes "alice.eth"
    W->>W: ENSIP-15 normalise (or reject)
    W->>UR: resolve(dnsEncode(name), addr(node, coinType))
    UR->>UR: find resolver: name, else parent (ENSIP-10)
    UR->>R: resolve(name, data)
    alt onchain records
        R-->>UR: address
    else offchain (CCIP-Read)
        R-->>UR: revert OffchainLookup(urls, callData, callback, extraData)
        UR->>G: fetch(callData)
        G-->>UR: signed or proven response
        UR->>R: callback(response, extraData)
        R-->>UR: address, if proof checks
    end
    UR-->>W: 0xAbc…
    W->>U: show name, address, and what changed since last send
```

ENSv2 keeps the same read interfaces: forward resolution, text records, avatars and primary names work as before, and clients go through the Universal Resolver, which orchestrates CCIP-Read lookups internally ([ENSv2 architecture](https://ens.domains/blog/post/ensv2-architecture); [ens.tools](https://ens.tools/blog/ensv2-what-changes-for-name-holders)).

### ENSIP-15 Normalisation

ENSIP-15 is the agreed algorithm every client must run before hashing ([ENSIP-15](https://docs.ens.domains/ensip/15)):

1. Trim surrounding whitespace; apply no other transformation (no extra case-folding). The process is idempotent.
2. Split on `.` only.
3. Per label: tokenize into emoji and text (longest emoji sequence wins); each text code point is Valid, Mapped (replaced, such as `A` → `a` or dash-likes → `-`) or Ignored; anything else makes the label invalid. Apply NFC to text, strip FE0F from emoji.
4. Validate: underscores only at the start; no `--` at positions 3 and 4 (so no `xn--` labels); "fenced" characters can't be first, last or doubled; combining marks limited; the label must fit one script **group**, with shared characters allowed only for Latin, Greek, Cyrillic, Han, Japanese and Korean, and "Restricted" groups single-script.
5. Reject whole-script confusables last: a label is rejected if a lookalike could be built from characters of a different group, using precomputed confusable data. `0х` (Cyrillic х) is rejected as confusable with Latin `0x`; `bahrainمصر` is rejected as "Illegal mixture: Latin + Arabic".

The spec tracks Unicode 17.0.0 and calls itself "a living specification" ([ENSIP-15](https://docs.ens.domains/ensip/15)). ENS Labs says it returns "either one normalized name or a rejection" ([ENS blog, Aug 6, 2026](https://ens.domains/blog/post/how-ens-normalization-works)).

### What Normalisation Cannot Stop

ENSIP-15 is explicit about its limits: it "only addresses single-character confusables", leaves multi-character confusables and confusable emoji (such as 🚴 vs 🚴🏻) alone, and notes that "Unicode text is ultimately subject to font-styling and display context" and that bidirectional names are not fully prevented ([ENSIP-15](https://docs.ens.domains/ensip/15)). ENS's own support page adds that the app's checks "cannot stop someone else registering a lookalike directly through a contract or a third party" ([ENS support](https://support.ens.domains/en/articles/7901658-what-are-homoglyphs-and-lookalike-ens-names)). What remains:

| Attack | Example | Stopped by ENSIP-15? | What does stop it |
|---|---|---|---|
| Mixed-script confusable | `vitаlik` with one Cyrillic `а` | Yes, rejected | — |
| Whole-script, single-char confusables | `аррӏе` in Cyrillic | Yes, rejected | — |
| Same-script typo | `vitqlik`, `vita1ik` | No, valid ASCII | Compare with names the user already used |
| Multi-character confusable | `rn` vs `m` | No | Skeleton checks, history comparison |
| Invisible characters in pasted text | U+200B inside a label | Normalised away or rejected, *if* the client normalises every lookup | Normalise once, use the result everywhere |
| Address-shaped names | a `.eth` name spelled like someone's `0x…` address | No | Never autocomplete names from address input |
| Same name, new owner | an expired name re-registered | Not a spelling issue | Expiry and change warnings |

**Consistency is the systems bug.** If one part of an app normalises a name and another passes the raw string, the two halves resolve different nodes. A September 2026 submission to the ENS audit competition on Immunefi claimed exactly this in the ENS Manager app: the owner query normalised the URL name but the records query passed it raw, so a label with a zero-width space showed the real owner beside an impostor's address records; the page shows it as submitted with no triage verdict ([Immunefi report 92925](https://reports.immunefi.com/ens-or-audit-competition/92925-w-a-critical-the-manager-profile-page-normalizes-the-name-for-the-owner-query-but-not-for-the)). The WWW 2025 paper's title points at the same class of problem across implementations.

*Worked example (illustrative arithmetic, not from a source).* How many single-edit typos does a 7-character label such as `vitalik` have over the 36 characters `a–z0–9`? Deletions: 7. Adjacent swaps: 6. Substitutions: $7 \times 35 = 245$. Insertions: $8 \times 36 = 288$. Total at most about 546 (a few coincide). At the ENSv2 price of \$8 a year for 5+ character names ([EP 6.43](https://docs.ens.domains/dao/proposals/6.43/)), squatting every one of them costs under \$4,400 a year before gas, which is why squatters pick popular names and why the eCrime study saw squatting grow year on year while defensive registrations were "nearly absent" ([eCrime 2024](https://par.nsf.gov//servlets/purl/10611821)). Defence by registration doesn't scale; defence by comparison (is this a name the user has paid before, or one edit away from one?) does.

### Wildcard and Offchain Resolvers

**Wildcards (ENSIP-10).** A client that finds no resolver for `pay.alice.eth` strips the leftmost label and tries `alice.eth`, then `eth`, and calls `resolve(bytes name, bytes data)` on the first resolver it finds with the *original* name. The spec warns that wildcard resolvers that answer any subdomain make it more likely that "funds go to an unintended recipient because of a typo" ([ENSIP-10](https://docs.ens.domains/ensip/10)): with a wildcard, every misspelled *subname* resolves to something.

**Offchain data (CCIP-Read, ERC-3668).** A resolver can revert with `OffchainLookup(sender, urls, callData, callbackFunction, extraData)`; the client fetches from a gateway URL and passes the answer to the callback, which returns the result as if the call had answered directly. The gateway "is not trusted by default": the contract must validate the answer, for example with signatures from a trusted signer or [[Authenticated Data Structures|Merkle proofs]], and must bind it to the question through `extraData`. Clients must check that `sender` is the contract they called and cap lookups per call at no fewer than 4; CCIP-Read also lets a contract make the client call a URL of its choosing, which leaks privacy, so the spec suggests allowlists and turning it off for transactions by default ([ERC-3668](https://eips.ethereum.org/EIPS/eip-3668)).

The trust model therefore depends on the resolver ([[Offchain Resolution and CCIP-Read Gateways]] covers signing, proofs, delays and key rotation in depth):

| Resolver type | Who can change your answer | What the client must verify |
|---|---|---|
| Onchain records on the name | Name owner or role holder | Nothing beyond the chain itself |
| Parent wildcard, onchain | Parent's owner | That the parent is who you think |
| Offchain, signed | Whoever holds the signing key, plus the gateway's uptime | Signature, in the contract callback |
| Offchain, proven against L2 state | The L2's state (see [[Succinct Light Clients]]) | Storage proof against a state root the L1 contract trusts |

ERC-7828 repeats the point: "Resolvers may change over time, and wildcard resolvers (ENSIP-10) may return dynamic data" ([ERC-7828](https://eips.ethereum.org/EIPS/eip-7828)).

Names also live partly in the web world. The eth.limo gateway, which serves ENS websites over normal DNS, had its domain hijacked through social engineering of its registrar EasyDNS on April 17 to 18, 2026; the nameservers were changed for about 5.5 hours, and DNSSEC made validating resolvers return SERVFAIL instead of the forged answers, with no user impact known by April 22 ([ENS forum post-mortem](https://discuss.ens.domains/t/eth-limo-dns-hijack-post-mortem/22079)).

### Primary Names and Forward Verification

A *primary name* is the reverse direction: which name should a wallet *show* for `0xAbc…`? Anyone can write a reverse record claiming any name, so ENSIP-19 requires forward verification: "`name` is the primary name if and only if it resolves to the same `addressBytes`"; otherwise "no primary name exists for this address" and the client shows the raw address. Names that are not normalised are rejected too ([ENSIP-19](https://docs.ens.domains/ensip/19)).

*Worked example (illustrative).* An attacker at `0xBad…` sets its reverse record to `vitalik.eth`. A wallet that displays reverse records directly shows "vitalik.eth" as the sender of an incoming transfer: exactly the kind of history entry that address poisoning plants. A wallet that follows ENSIP-19 resolves `vitalik.eth` forward, gets `0xd8dA…`, sees it is not `0xBad…`, and shows the hex. The check costs one extra resolution.

ENSIP-19 extends primary names to every coin type: `coinType 60` for mainnet, EVM chains via ENSIP-11 coin types, and a default (`0x80000000`, `default.reverse`) that applies across chains. It also warns about assuming the same address on every chain, since a smart-contract account's mainnet address may not be controlled by the same party elsewhere ([ENSIP-19](https://docs.ens.domains/ensip/19); see [[Account Abstraction and Smart Accounts]]).

### Expiry, Grace and Dropcatching

```mermaid
stateDiagram-v2
    [*] --> Active: register (commit, wait 60 s, reveal)
    Active --> Active: renew
    Active --> Grace: term ends
    Grace --> Active: owner renews
    Grace --> Premium: grace ends (28 days in v2, 90 in v1)
    Premium --> Active: anyone registers, paying a decaying premium
    Premium --> Available: 21 days, premium reaches 0
    Available --> Active: anyone registers at base price
```

- **Registration** is commit-reveal to stop front-running: commit a hash, wait at least 60 seconds, then register ([ENS docs](https://docs.ens.domains/registry/eth)).
- **Grace.** Legacy `.eth` names had 90 days. EP 6.43 cut it to 28 days for ENSv2 names and gave every v1 name a one-time free 62-day extension when upgraded, so the release date stays the same; during grace names can't be transferred and don't resolve ([EP 6.43](https://docs.ens.domains/dao/proposals/6.43/)).
- **Temporary premium.** After grace, the price starts at about \$100 million and decays exponentially to zero over 21 days, so the name goes to whoever wants it most rather than to the fastest bot ([ENS docs](https://docs.ens.domains/registry/eth)).
- **Subnames.** In ENSv2 an expired name "vanishes from the registry immediately" and its subtree becomes inaccessible; a new owner of the parent starts without the old subnames ([ENSv2 architecture](https://ens.domains/blog/post/ensv2-architecture); [crypto.news](https://crypto.news/ensv2-ethereum-mainnet-nft-name-upgrades/)).

**Dropcatching** is registering a lapsed name to receive what people still send to it. Muzammil, Wu, Balasubramanian and Nikiforakis (IMC 2024) reconstructed 3.1 million ENS names from February 2020 to September 2023 ([IMC 2024](https://www.securitee.org/files/ens_domains_imc2024.pdf)):

- 241,283 names were re-registered by a different owner after expiry; 56,792 soon after the premium ended, 20,014 on the very day.
- 19,763 addresses re-registered more than one name; the top three caught 5,070, 3,165 and 2,421.
- Only 8% of caught names were listed on OpenSea, so resale was not the main motive. Caught names had averaged 69,980 USD of past income against 21,400 USD for a control group: catchers pick names that receive money.
- 2,633 transactions (1,617 from non-custodial senders, 195 addresses) went to new owners but looked meant for previous ones, averaging about 1,944 USD.
- None of seven popular ENS wallets warned that the name had expired or changed owner.

*Worked example (illustrative).* Alice's invoice footer says "pay alice.eth". She forgets to renew. Under ENSv2 the name stops resolving at expiry, so payments during the 28-day grace fail rather than go astray. On day 29 the premium auction starts; a catcher waits until the premium has decayed to a level worth paying for a name that historically received money, registers it, and points it at their address. Bob pays Alice's six-month-old invoice: his wallet resolves `alice.eth`, gets the catcher's address, and sends. A dropcatching check of the kind EuroSec 2026 prototyped, "this name resolved to `0xA11…` when you last paid it; now it resolves to `0xC47…`", catches it; normalisation and homoglyph rules cannot, because the spelling is perfect.

### Interoperable Names (ERC-7828)

ERC-7828 (Review, created November 27, 2024, 20 authors including Vitalik Buterin) writes `<address>@<chain>#<checksum>`, where `<address>` is an ERC-7930 address or an ENS name and `<chain>` is a CAIP-350 identifier such as `eip155:1` or a readable label ([ERC-7828](https://eips.ethereum.org/EIPS/eip-7828)):

- A label without a colon is looked up under `on.eth`; its resolver implements ENSIP-24 and returns the ERC-7930 chain bytes under the key `interoperable-address`. `reverse.on.eth` gives one canonical label per chain, though several labels may alias one chain.
- A name containing a dot is resolved as ENS (ENSIP-9, -10, -11) for the target chain.
- The 8-hex checksum is "OPTIONAL but RECOMMENDED" for raw addresses and "SHOULD NOT be included" when the address part is an ENS name. Implementers "MUST give consideration to" ENSIP-1 and ENSIP-15, which the spec relies on against homoglyphs and spoofing.

`on.eth` launched March 11, 2026: the ENS DAO owns it and can reassign control, a multisig does day-to-day chain registration, and the plan is to hand each chain's record to its operator ([ENS blog](https://ens.domains/blog/post/on-eth-chain-registry)). That makes the chain label itself a name with an owner, so `alice.eth@base` now trusts two resolutions. The checksum math against lookalike raw addresses is in [[Address Poisoning and Lookalike Addresses#Checksums and Fingerprints|Checksums and Fingerprints]]; ERC-7930 underneath is what [[Intent-Based Interop and Solvers|ERC-7683 intents]] use.

### What Wallets Should Check

Combining the specs and the measurements, a wallet's send flow should:

| Check | Catches | Source |
|---|---|---|
| ENSIP-15 normalise once, reuse the normalised string for every lookup and for display | Invisible characters, mixed and whole-script confusables, split-brain lookups | [ENSIP-15](https://docs.ens.domains/ensip/15) |
| Never autocomplete or suggest names from typed hex or partial input | Address-shaped names | [Cointelegraph](https://cointelegraph.com/news/wallet-impersonation-scam-ens-uniswap) |
| Show the resolved address and, where known, the owner | Wrong name entirely | [ENS support](https://support.ens.domains/en/articles/7901658-what-are-homoglyphs-and-lookalike-ens-names) |
| Compare the name with names the user has paid (edit distance, typo models) | Typosquats | [EuroSec 2026](https://muhammad-muzammil.github.io/eurosec26.pdf) |
| Compare the resolved address with the address the user paid last time under that name | Dropcatching, changed records, compromised resolvers | [EuroSec 2026](https://muhammad-muzammil.github.io/eurosec26.pdf) |
| Forward-verify every reverse (primary) name before showing it | Fake sender names in history | [ENSIP-19](https://docs.ens.domains/ensip/19) |
| Treat offchain answers as only as good as the resolver's proof | Gateway compromise | [ERC-3668](https://eips.ethereum.org/EIPS/eip-3668) |
| Let the user save petnames (address book) for regular payees | All of the above, for repeat payments | [Zooko](https://www.cs.princeton.edu/courses/archive/spr17/cos518/papers/zooko-triangle.pdf) |

Muzammil, Shah and Nikiforakis built the history-based checks into MetaMask in 1,356 lines (0.21% of the codebase): dropcatching detection ran in under 10 ms and typosquat detection against 10,000 stored names in about 290 ms, against about 150 ms for an ENS resolution. They tested the ENS detectors only on controlled examples, and suggest a preloaded list of popular names, like HSTS preloading, to cover first contact ([EuroSec 2026](https://muhammad-muzammil.github.io/eurosec26.pdf)). These sit naturally beside [[Transaction Simulation for Wallet Security|transaction simulation]] and the shared lists in [[Onchain Threat Monitoring and Shared Blocklists]].

## ***Where It Is Now***

---

*As of December 20, 2026, ENS runs its rebuilt v2 registry on L1 with a shorter grace period, the normalisation standard is final and tracks Unicode 17, interoperable names are in review, and the research consensus is that typo and expiry attacks matter more than exotic glyphs and that wallets still under-check both.*

- **ENSv2 is live (October 27, 2026).** Each name can have its own registry; roles replace Name Wrapper fuses at resolver, name or record level; upgrading is optional with "no deadline to migrate"; new v1 registrations stopped and unmigrated names renew through a v1 renewer ([crypto.news](https://crypto.news/ensv2-ethereum-mainnet-nft-name-upgrades/); [ENSv2 architecture](https://ens.domains/blog/post/ensv2-architecture); [ENS docs](https://docs.ens.domains/registry/eth)). Per ens.tools, token IDs can change when roles change, so indexers must track names by label hash and registry rather than token ID ([ens.tools](https://ens.tools/blog/ensv2-what-changes-for-name-holders)).
- **Pricing and expiry.** EP 6.43 (passed) raised 5+ character names from \$5 to \$8 a year, added multi-year discounts, and cut grace from 90 to 28 days for v2 names, offset by a free 62-day extension on upgrade; it left the temporary premium unchanged ([EP 6.43](https://docs.ens.domains/dao/proposals/6.43/)).
- **On L1, not an L2.** ENS said registration gas fell from close to \$5 to under 5 cents in a year and that Namechain would have pushed many names through CCIP-Read gateways, a bottleneck and trust point ([ENS blog, Feb 6, 2026](https://ens.domains/blog/post/ens-staying-on-ethereum)).
- **Normalisation.** ENSIP-15 is final and tracks Unicode 17.0.0 (released September 9, 2025) ([ENSIP-15](https://docs.ens.domains/ensip/15)). ENS's August 2026 explainer and support pages still tell users to type rather than paste names and to check owner and address in the app ([ENS blog](https://ens.domains/blog/post/how-ens-normalization-works); [ENS support](https://support.ens.domains/en/articles/7901658-what-are-homoglyphs-and-lookalike-ens-names)).
- **Interop.** ERC-7828 is in Review; `on.eth` resolves chain labels; wallets have to implement the format before users benefit ([ERC-7828](https://eips.ethereum.org/EIPS/eip-7828); [ENS blog](https://ens.domains/blog/post/on-eth-chain-registry)).
- **Research.** The Stony Brook group's 2024 measurements (typosquatting, dropcatching) and 2026 wallet prototype set the agenda: client-side, context-aware checks plus ENS-aware blocklists, which they say are not maintained today ([EuroSec 2026](https://muhammad-muzammil.github.io/eurosec26.pdf)).

## ***Trade-offs & Open Problems***

---

*Readable names trade one attack surface for several: stricter normalisation shuts out real users' scripts, mutability is a feature and a risk, expiry keeps the namespace alive but breaks old references, and offchain resolution scales at the cost of trust.*

- **Strictness vs inclusiveness.** Rejecting confusables protects Latin readers but restricts Cyrillic, Greek and other script users, and confusable data is per-font and per-version. ENSIP-15 being "a living specification" means a name valid today may be judged differently under a later Unicode version, and every client must update in lockstep.
- **Display is not in the protocol.** The chain stores hashes; normalisation is a client convention. A wallet, explorer or library that lags, or normalises one lookup but not another, reopens the hole. There is no onchain way to enforce that every client agrees.
- **Mutable pointers.** Being able to change your address or resolver is why names are useful (rotate keys, move chains) and why a checked name can later mislead. The only robust defence is remembering what the name meant *to this user* and flagging changes, which a first-time payer can't do.
- **Expiry.** Without expiry, abandoned names clog the namespace forever; with it, every old invoice, profile and QR code becomes a future dropcatch target. ENSv2's shorter grace makes failures happen sooner and fail closed (names stop resolving), but a dropcatcher still wins after the premium.
- **Wildcards and offchain data.** One resolver serving millions of subnames is efficient, but a compromised signing key rewrites them all (a compromised gateway server that doesn't hold the key can only withhold or replay answers; see [[Offchain Resolution and CCIP-Read Gateways]]), and wildcard resolution turns typo'd subnames into valid ones.
- **Defensive registration doesn't scale.** Hundreds of typo variants per name at a few dollars each, multiplied by every script, is cheap for one famous name and hopeless for everyone else.
- **Two names in one string.** `alice.eth@base` depends on both `alice.eth` and `base.on.eth` and their governance; it improves cross-chain clarity but adds a resolution that can also change.
- **Evidence gaps.** There is no published count of confusable `.eth` names that pass ENSIP-15, or of losses specifically from homoglyph (rather than typo) names; I couldn't read the WWW 2025 paper that may hold such numbers.

## ***Resources***

---

*Read ENSIP-15 and ERC-3668 for the mechanics, the Stony Brook papers for what actually goes wrong, and the browser IDN history for the lesson that display rules lag attackers.*

- [Zooko, Names: Decentralized, Secure, Human-Meaningful: Choose Two](https://www.cs.princeton.edu/courses/archive/spr17/cos518/papers/zooko-triangle.pdf) (2001)
- [ERC-137, Ethereum Domain Name Service specification](https://eips.ethereum.org/EIPS/eip-137) (Nick Johnson, 2016)
- [ENSIP-15, ENS Name Normalization Standard](https://docs.ens.domains/ensip/15) (raffy.eth, 2023, final)
- [ENSIP-10, Wildcard Resolution](https://docs.ens.domains/ensip/10) and [ERC-3668, CCIP Read](https://eips.ethereum.org/EIPS/eip-3668)
- [ENSIP-19, Multichain Primary Names](https://docs.ens.domains/ensip/19)
- [ERC-7828, Interoperable Names](https://eips.ethereum.org/EIPS/eip-7828) (Review) and [on.eth chain registry](https://ens.domains/blog/post/on-eth-chain-registry) (ENS Labs, Mar 11, 2026)
- [ENS is staying on Ethereum](https://ens.domains/blog/post/ens-staying-on-ethereum) (nick.eth, Feb 6, 2026), [A Deeper Dive into the ENSv2 Architecture](https://ens.domains/blog/post/ensv2-architecture) (ENS Labs, Feb 20, 2026), [How ENS Normalization Works](https://ens.domains/blog/post/how-ens-normalization-works) (Aug 6, 2026)
- [EP 6.43, ENSv2 pricing and grace period](https://docs.ens.domains/dao/proposals/6.43/) and [ENS .eth registrar docs](https://docs.ens.domains/registry/eth)
- [crypto.news, ENSv2 live on mainnet](https://crypto.news/ensv2-ethereum-mainnet-nft-name-upgrades/) (Oct 28, 2026) and [ens.tools, what ENSv2 changes for name holders](https://ens.tools/blog/ensv2-what-changes-for-name-holders) (Oct 27, 2026, third party)
- [Muzammil et al., Panning for gold.eth: ENS Domain Dropcatching](https://www.securitee.org/files/ens_domains_imc2024.pdf) (IMC 2024)
- [Muzammil et al., Typosquatting 3.0: Squatting in Blockchain Naming Systems](https://par.nsf.gov//servlets/purl/10611821) (eCrime 2024)
- [Muzammil, Shah and Nikiforakis, No Wallet for Old Tricks](https://muhammad-muzammil.github.io/eurosec26.pdf) (EuroSec 2026)
- [Xia et al., Ethereum Name Service: the Good, the Bad, and the Ugly](https://arxiv.org/abs/2104.05185v1) (arXiv, 2021)
- [Huang et al., Beyond Visual Confusion](https://www.researchgate.net/publication/391044741_Beyond_Visual_Confusion_Understanding_How_Inconsistencies_in_ENS_Normalization_Facilitate_Homoglyph_Attacks) (WWW 2025; listing only, paper not read)
- [Gabrilovich and Gontmakher, The Homograph Attack](https://www.gabrilovich.com/publications/papers/homograph.html) (CACM, Feb 2002) and [Zheng, Phishing with Unicode Domains](https://www.xudongz.com/blog/2017/idn-phishing/) (Apr 2017)
- [Chromium, IDN display policy](https://chromium.googlesource.com/chromium/src/+/main/docs/idn.md)
- [ENS support, homoglyphs and lookalike names](https://support.ens.domains/en/articles/7901658-what-are-homoglyphs-and-lookalike-ens-names) and [the story of ENS](https://support.ens.domains/en/articles/7900404-the-story-of-ens)
- [ENS forum, eth.limo DNS hijack post-mortem](https://discuss.ens.domains/t/eth-limo-dns-hijack-post-mortem/22079) (Apr 2026)

## ***Related Notes***

---

*The attack names replace, the defences that sit beside name checks, and the systems names borrow from.*

- [[Address Poisoning and Lookalike Addresses]] — the raw-hex attack that names are meant to end, and the ERC-7828 checksum math.
- [[Intent-Based Interop and Solvers]] — ERC-7683 intents built on ERC-7930 interoperable addresses, which ERC-7828 names wrap.
- [[Transaction Simulation for Wallet Security]] — pre-sign checks that complement name and recipient checks.
- [[Onchain Threat Monitoring and Shared Blocklists]] — shared lists, which the EuroSec authors say should cover ENS names too.
- [[Approval and Permit Phishing]] — signature prompts, where a trusted name for the spender is the missing piece.
- [[EIP-7702 Delegation Phishing and Wallet Defenses]] — the signature-side phishing class wallets fight alongside naming tricks.
- [[Account Abstraction and Smart Accounts]] — why the same address on two chains may not mean the same owner.
- [[Succinct Light Clients]] — the proofs that let an L1 resolver verify offchain or L2 records.
- [[Offchain Resolution and CCIP-Read Gateways]] — the resolution plumbing under wildcard and offchain names: signed versus proof-backed gateways and how each fails.
- [[Authenticated Data Structures]] — Merkle proofs used to make CCIP-Read answers verifiable.
- [[Merkle Tree Certificates]] — the web PKI side of binding names to keys.
- [[Service Discovery]] — naming inside a cluster, where the registry is trusted and the problems are freshness, not lookalikes.
- [[DNS]] — the name system ENS imitates and the home of the original homograph attack.
