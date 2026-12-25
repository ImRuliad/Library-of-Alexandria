---
aliases:
  - Address Poisoning
  - Lookalike Addresses
  - Address Spoofing
  - Zero-Value Transfer Scam
  - Vanity Address Grinding
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - security
  - phishing
  - wallets
status: complete
sources:
  - https://www.usenix.org/conference/usenixsecurity25/presentation/tsuchiya
  - https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf
  - https://cylab.cmu.edu/news/2026/01/07-blockchain-address-poisoning.html
  - https://par.nsf.gov/servlets/purl/10580433
  - https://arxiv.org/abs/2508.12107v1
  - https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum
  - https://metamask.com/news/address-poisoning-detection
  - https://trustwallet.com/en/blog/announcements/introducing-address-poisoning-protection-on-trust-wallet
  - https://eips.ethereum.org/EIPS/eip-55
  - https://eips.ethereum.org/EIPS/eip-7828
  - https://eips.ethereum.org/EIPS/eip-7930
  - https://www.theblock.co/news/ecosystems/2025-12-20-crypto-trader-loses-50-million-in-address-poisoning-attack-offers-1-million-bounty-for-return-383423
  - https://cointelegraph.com/news/address-poisoning-copy-paste-mistake-50m-usdt-loss
  - https://crypto.news/ethereum-address-poisoning-coas-6-2-m-two-months-2026/
  - https://www.theblock.co/post/292472/victim-loses-over-71-million-worth-of-wbtc-in-purported-address-poisoning-attack
  - https://www.theblock.co/news/ecosystems/2024-05-11-victim-of-71-million-address-poisoning-attack-recovers-funds-following-negotiations-293908
  - https://www.theblock.co/news/business/2022-09-15-1inch-claims-potential-exploit-on-profanity-generated-ethereum-addresses-170359
  - https://www.theblock.co/post/171192/experts-blame-a-vanity-address-bug-for-wintermutes-160-million-hack
  - https://cryptoslate.com/fake-payment-addresses-targeted-4-5-million-solana-wallets-study-finds/
created: 2026-12-20
updated: 2026-12-25
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What People Actually Check|What People Actually Check]]
    - [[#The Cost of a Lookalike|The Cost of a Lookalike]]
    - [[#How a Stranger Writes Into Your History|How a Stranger Writes Into Your History]]
    - [[#A Numbers Game|A Numbers Game]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Attack End to End|The Attack End to End]]
    - [[#Three Ways to Plant a Lookalike|Three Ways to Plant a Lookalike]]
    - [[#Batching, Speed and Competing Groups|Batching, Speed and Competing Groups]]
    - [[#Grinding Lookalikes on GPUs|Grinding Lookalikes on GPUs]]
    - [[#After the Mistake|After the Mistake]]
    - [[#Defences by Layer|Defences by Layer]]
    - [[#Wallet-Side Checks and Why They Work|Wallet-Side Checks and Why They Work]]
    - [[#Checksums and Fingerprints|Checksums and Fingerprints]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Address poisoning tricks people into paying an attacker by planting a lookalike address in their own transaction history, then waiting for them to copy it. It works because humans check only the ends of a 40-character hex string, because anyone can write a transfer record into anyone's history, and because one success in ten thousand pays for the rest.*

- **The trick.** An attacker generates an address whose first and last few hex characters match an address the victim pays, then sends the victim a tiny, zero-value or fake-token transfer from or to it. The next time the victim copies "the address I used last time" from their history, they may copy the fake ([Tsuchiya et al., USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)).
- **The scale.** From July 2022 to June 2024 on Ethereum and BNB Smart Chain: about 270 million poisoning transfers against 17.4 million victims, 6,633 successes and at least \$83.8 million lost. About 1 in 10,000 attempts works, and 49 groups sent 97.4% of the attacks ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)).
- **The economics.** Each attempt costs about \$1 on Ethereum and about a cent on BSC. Overall return on fees was 5.1x. Any fee cut widens who is worth attacking: after Fusaka (December 3, 2025), sub-cent USDT transfers on Ethereum rose 612% in 90 days ([Etherscan](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum)).
- **The cost of a lookalike.** Matching $d$ hex characters takes about $16^d$ tries, divided by the number of targets searched at once. Seven characters (the December 2025 case) take about half a second on one GPU; the largest group matched up to 20.
- **The defences.** Explorers and wallets hide or label poisoning transfers, warn when a pasted address resembles one in your history, warn on first-time recipients and show more characters. MetaMask (June 2026) and Trust Wallet (March 2026) now do this by default ([MetaMask](https://metamask.com/news/address-poisoning-detection); [Trust Wallet](https://trustwallet.com/en/blog/announcements/introducing-address-poisoning-protection-on-trust-wallet)). Detection and shared labels are covered in [[Onchain Threat Monitoring and Shared Blocklists]].
- **Where it stands, December 20, 2026.** The biggest single loss is about \$50 million in USDT (December 20, 2025 UTC), laundered within about 30 minutes ([The Block](https://www.theblock.co/news/ecosystems/2025-12-20-crypto-trader-loses-50-million-in-address-poisoning-attack-offers-1-million-bounty-for-return-383423)). Attacks now span EVM chains and Solana, and naming standards with checksums (ERC-7828) are in review.

## ***The Problem***

---

*An address is a hash, so it carries no meaning a person can check, and the interface people use to recall addresses (their own history) is writable by strangers. The attack turns both facts into a cheap, high-volume lottery.*

An Ethereum address is 20 bytes taken from the hash of a public key, written as 40 hex characters. Nobody memorises it. In practice people do one of three things when paying someone they've paid before: paste from an address book, type a name such as an ENS name ([[Human-Readable Names and Homoglyph Attacks]]), or open their wallet or explorer history and copy the counterparty from the last transfer. The third is the habit poisoning exploits.

Two properties of public ledgers make it possible:

- **History is a shared log anyone can append to.** A token contract emits a `Transfer` event for any transfer it executes, and indexers show every event that names your address. An attacker can make an event that names you without your key: by sending you a few cents, by calling `transferFrom` for zero tokens on your behalf, or by deploying a fake token whose contract emits whatever it likes ([Guan and Li, CCS 2024](https://par.nsf.gov/servlets/purl/10580433)).
- **Addresses are cheap to make in bulk.** Generating key pairs costs nothing but compute, so an attacker can search for one whose visible characters match yours or your counterparty's.

The result is a classic distributed-systems failure in a new place: a client trusts a view (its activity feed) that is built from an append-only log with no access control, and treats the most recent entry as authoritative. Losses are permanent because transfers are final once confirmed ([[Fast Confirmation Rules]]), and the only partial undo is an issuer freeze on assets like USDT, which the attacker races to avoid.

## ***Foundations***

---

*Four ideas explain the whole attack: people compare only the ends of an address, the cost to match those ends grows as a power of 16, the ledger lets strangers write into your history, and a tiny success rate is fine when attempts cost cents.*

### What People Actually Check

Wallets and explorers usually truncate addresses to something like `0x1234…abcd`. Users compare what they see. That makes the visible prefix and suffix the real security boundary, not the 160 bits underneath.

- In the \$50 million case of December 2025, the fake matched the first three and last four hex characters of the real address (SlowMist's founder: "the first 3 characters and last 4 characters are the same"); The Block counted five and four because it included `0x` ([Cointelegraph](https://cointelegraph.com/news/address-poisoning-copy-paste-mistake-50m-usdt-loss); [The Block](https://www.theblock.co/news/ecosystems/2025-12-20-crypto-trader-loses-50-million-in-address-poisoning-attack-offers-1-million-bounty-for-return-383423)).
- Guan and Li found most phishing addresses share more than seven characters across the two ends with the address they mimic, with scores clustering at 7 to 10 and 13 to 16. They tie the jump to Etherscan widening its address display in early 2023: when the interface showed more, attackers matched more ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433)).
- MetaMask said in June 2026 that its old truncation, a few characters at each end, "created a blind spot", and changed the display to show more characters at both ends ([MetaMask](https://metamask.com/news/address-poisoning-detection)).

### The Cost of a Lookalike

Each hex character has 16 values, and a fresh key pair gives an address that is effectively random. Matching $d$ chosen characters (any split between prefix and suffix) therefore succeeds with probability $16^{-d}$ per try. If the attacker is happy to match *any* of $r$ target addresses, the expected number of tries is ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)):

$$
E[\text{tries}] \approx \frac{16^{d}}{r} = \frac{2^{4d}}{r}
$$

*In plain English:* every extra character an interface shows multiplies the attacker's work by 16; searching for many targets at once divides it by the number of targets. The second effect is why bulk attackers poison whoever their generator happens to match, rather than a chosen person.

The paper measured rates of about $3.98 \times 10^{10}$ addresses per CPU-day and $4.46 \times 10^{13}$ per GPU-day (the GPU tool Profanity2 at 516,437,000 addresses per second on a server GPU).

*Worked example (computed from the paper's rates; the $r = 1$ column is mine).*

| Characters matched $d$ | Tries $16^d$ | One chosen target ($r = 1$), one GPU | Any of $10^6$ targets ($r = 10^6$) |
|---|---|---|---|
| 7 (3 + 4, the Dec 2025 case) | $2.7 \times 10^{8}$ | about 0.5 seconds | negligible |
| 10 | $1.1 \times 10^{12}$ | about 35 minutes | negligible |
| 14 (most groups' maximum) | $7.2 \times 10^{16}$ | about 1,600 GPU-days | 1.81 CPU-days, or about 2 GPU-minutes (paper) |
| 20 (Group 1's maximum) | $1.2 \times 10^{24}$ | about 74 million GPU-years | about 27,000 GPU-days (paper: 27,093) |

Two lessons. A targeted lookalike for one specific whale, at the 7 characters many interfaces show, costs nothing. And showing 14 to 20 characters only stays expensive for a *chosen* target; a bulk attacker searching millions of targets still finds matches for someone.

### How a Stranger Writes Into Your History

ERC-20 tokens record movement as `Transfer(from, to, value)` events. Wallet activity feeds and explorers are views over those events, built by indexers. Three ways to put a fake counterparty into that view ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433); [USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)):

| Method | What the attacker does | What the victim sees | Cost to attacker |
|---|---|---|---|
| Tiny (dust) transfer | Sends a small amount of the real token from the lookalike to the victim | An incoming transfer from "a familiar address" | Gas plus the dust |
| Zero-value transfer | Calls the real token's public `transferFrom(victim, lookalike, 0)`, which succeeds and logs an event (a zero amount passes the allowance check in common token code; my reading) | An *outgoing* transfer to the lookalike, as if the victim sent it | Gas only |
| Fake-token transfer | Deploys a counterfeit token (often named like USDT or USDC) whose contract emits a transfer from the victim to the lookalike for the same amount the victim really sent | An outgoing transfer of "USDT" for the right amount | Gas plus a one-off contract |

The zero-value and fake-token methods are the most deceptive because they look like something the victim did. Tsuchiya et al. note that disallowing zero-value `transferFrom` at the contract level was proposed and rejected by the community because existing code depends on it.

### A Numbers Game

The attack is a lottery with cheap tickets. With success probability $s$ per poisoning transfer, average theft $\bar{L}$ when it works and cost $c$ per transfer:

$$
\text{EV per transfer} = s \cdot \bar{L} - c, \qquad \text{break-even loss } \bar{L}^{*} = \frac{c}{s}
$$

*In plain English:* the attacker only needs the rare success to be bigger than the cost of all the misses. The cheaper the ticket, the smaller the victims worth targeting.

*Worked example.* With $s = 10^{-4}$ (about 1 in 10,000, from both Etherscan and Tsuchiya et al.) and $c \approx \$1$ on Ethereum, the break-even average theft is \$10,000: only wallets that move five figures are worth poisoning. On BSC, at about one cent per transfer, break-even falls to \$100, and the paper indeed counts about 14.5 times as many poisoning transfers on BSC (252.7 million) as on Ethereum (17.4 million). A fee cut on Ethereum to \$0.10 per transfer (an illustrative figure) would drop break-even to \$1,000, which is the mechanism behind the post-Fusaka surge.

Christin, a co-author, put it as "It's a numbers game": attackers are buying cheap lottery tickets ([CyLab](https://cylab.cmu.edu/news/2026/01/07-blockchain-address-poisoning.html)).

## ***How We Got Here***

---

*Vanity-address tools came first, then a flaw in one of them showed the risk of grinding keys, then industrial poisoning arrived in 2022 to 2023, explorers and wallets answered in steps, and cheap fees in 2025 and 2026 widened the attack again.*

```mermaid
timeline
    title Address poisoning, 2017 to 2026
    2017 : Profanity GPU vanity-address tool released
    2022 : 1inch shows Profanity keys can be recomputed (Sep 15)
         : Wintermute loses about 160M, blamed on a vanity-address bug (Sep 20)
         : Industrial poisoning begins on Ethereum and BSC
    2023 : Etherscan widens its address display (early 2023)
         : Etherscan flags fake tokens (Aug), copy-time pop-up (Nov)
    2024 : Etherscan hides zero-value and fake-token transfers by default (Feb)
         : 71M WBTC poisoning, funds returned after negotiation (May)
         : Poison-Hunter at CCS (Oct)
    2025 : Blockchain Address Poisoning at USENIX Security (Aug)
         : Wallet study, 3 of 53 wallets warn (Aug)
         : Fusaka cuts the cost of dust (Dec 3)
         : About 50M USDT lost in one transfer (Dec 20 UTC)
    2026 : About 12.25M ETH loss (Jan)
         : Etherscan reports the post-Fusaka surge (Mar 9)
         : Trust Wallet protection on 32 EVM chains (Mar 10)
         : MetaMask blocking lookalike warning (Jun 17)
         : Bitquery counts 4.5M poisoned Solana wallets (Oct)
```

- **2017 to 2022, vanity tools.** Profanity, a GPU tool for addresses with chosen patterns, launched in 2017. On September 15, 2022, 1inch showed it could recompute private keys of some Profanity-generated addresses from their public keys using GPUs; Profanity's developer confirmed the issue and told users to stop ([The Block](https://www.theblock.co/news/business/2022-09-15-1inch-claims-potential-exploit-on-profanity-generated-ethereum-addresses-170359)). Five days later Wintermute lost about \$160 million, which experts blamed on that bug ([The Block](https://www.theblock.co/post/171192/experts-blame-a-vanity-address-bug-for-wintermutes-160-million-hack)). The same class of GPU tool (the fork Profanity2) is what poisoners use to grind lookalikes.
- **2022 to 2024, industrial poisoning.** Guan and Li's data starts in late 2022 (their abstract says November) and counts 14.77 million phishing transfers and about 6.09 million phishing addresses to February 2024 ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433)). Etherscan answered in steps: fake-token flags and a "low-reputation" label (August 2023), a pop-up when copying from a flagged transfer (November 2023), then hiding zero-value and fake-token transfers by default (February 2024).
- **May 3, 2024.** A victim sent 1,155 WBTC (about \$71.1 million) to a lookalike ([The Block](https://www.theblock.co/post/292472/victim-loses-over-71-million-worth-of-wbtc-in-purported-address-poisoning-attack)). Funds worth about \$66.8 million came back within about a week after negotiations ([The Block](https://www.theblock.co/news/ecosystems/2024-05-11-victim-of-71-million-address-poisoning-attack-recovers-funds-following-negotiations-293908)); that recovery is the exception.
- **2025.** Tsuchiya, Dong, Soska and Christin's USENIX Security paper measured 13 times more attempts than prior work ([CyLab](https://cylab.cmu.edu/news/2026/01/07-blockchain-address-poisoning.html)). Guan and Li's wallet study tested 53 Ethereum wallets: 16 displayed fake-token phishing transfers, 12 failed to load history at all because their activity provider failed, and only 3 warned before sending to a phishing address ([arXiv, Aug 2025](https://arxiv.org/abs/2508.12107v1)).
- **December 2025 to January 2026.** Fusaka activated December 3, 2025. On December 20, 2025 (UTC) one trader lost 49,999,950 USDT, and in January another lost about 4,556 ETH (about \$12.25 million) the same way ([crypto.news, ScamSniffer figures](https://crypto.news/ethereum-address-poisoning-coas-6-2-m-two-months-2026/)).
- **2026.** Wallets ship default protection (Trust Wallet in March, MetaMask in June), Etherscan publishes the post-Fusaka dust numbers, and the attack is measured on Solana.

## ***How It Works***

---

*The attack is a pipeline: watch the chain for transfers, look up or grind a lookalike, plant it within minutes, then launder fast when someone bites. Defences can cut it at each stage, and the ones that compare against the victim's own history are the most precise.*

### The Attack End to End

```mermaid
sequenceDiagram
    participant V as Victim wallet
    participant R as Real recipient
    participant C as Chain and indexers
    participant B as Attacker bot
    participant G as GPU generator
    V->>R: Test transfer, 50 USDT
    C-->>B: Transfer event seen, victim to recipient
    B->>G: Need lookalike of recipient
    G-->>B: 0xABC...wxyz (prefix and suffix match)
    B->>C: Batched zero-value / dust / fake-token transfers naming victim and lookalike
    C-->>V: History now shows the lookalike near the real entry
    Note over V: Minutes later, user copies "last recipient" from history
    V->>B: Main transfer to the lookalike
    B->>C: Swap out of freezable token, split, mix
```

The flow above is the December 2025 case in outline: a 50 USDT test at 3:06 UTC, poisoning in between, and the 49,999,950 USDT main transfer at 3:32 UTC, about 26 minutes later ([The Block](https://www.theblock.co/news/ecosystems/2025-12-20-crypto-trader-loses-50-million-in-address-poisoning-attack-offers-1-million-bounty-for-return-383423)). The careful habit of sending a test transfer first is exactly what triggers the poisoning, because the test creates the history entry the attacker imitates.

### Three Ways to Plant a Lookalike

The table in [[#How a Stranger Writes Into Your History|Foundations]] lists the methods. What the measurements say about their use:

- Guan and Li: of 14.77 million phishing transfers, 7.85 million were zero-value, 6.64 million fake-token and 277,000 dust. USDT and USDC made up over 95% of them ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433)).
- Tsuchiya et al. used a \$10 cutoff for "tiny" transfers and found the largest group was the only one using them ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)).
- Etherscan counted 13 poisoning transfers within a couple of minutes after one legitimate USDT transfer, from competing groups, and one user received more than 89 address-watch alert emails after two stablecoin transfers ([Etherscan](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum)).

### Batching, Speed and Competing Groups

**Batching.** A normal Ethereum transaction pays a 21,000-gas base cost. Poisoners deploy batching contracts so one transaction carries many poisoning transfers: 99.7% of the 14.77 million transfers were batched into about 1.5 million transactions, cutting the cost per transfer from about \$2.55 to \$1.73 (about 32%). Total fees were about 7,918 ETH (about \$25.5 million) ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433)).

**Speed.** For over 47% of legitimate transfers, the attacker's transfer arrived within about 2 minutes (about 10 blocks); about 22% came 2 to 20 minutes later and 7.56% more than a day later ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433)). Tsuchiya et al. found poisoning usually lands within 20 minutes (100 Ethereum blocks), and extending their window to 200 blocks added only 0.17% more, which suggests targets are chosen in advance ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)). On Solana, Bitquery's example shows dust 12 seconds after a payment ([CryptoSlate](https://cryptoslate.com/fake-payment-addresses-targeted-4-5-million-solana-wallets-study-finds/)). This speed is why shared blocklists can't get ahead of the attack (see [[Onchain Threat Monitoring and Shared Blocklists]]).

**Concentration.** Guan and Li report four entities controlling 98% of phishing addresses (their own table sums to about 97%) and collecting about 92% of confirmed profit; the largest controlled about 4.6 million addresses. Tsuchiya et al. find 49 multi-address groups sending 97.4% of poisoning transfers.

**Competition.** In 79% of successful Ethereum attacks, more than one group had planted a lookalike for the same victim. Among the top seven groups, win-loss ratios sit near 50%, and large groups mostly beat small ones ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)).

**Targeting.** Victims hold more stablecoins than average. The number of attacks an address receives correlates with how many transfers it makes (Spearman $\rho = 0.7$) and with its largest transfer ($\rho = 0.45$); one group mostly targets wallets above \$10,000. Lookalikes that are more similar or that appear earlier are picked more often, but the overall similarity-to-success correlation is weak.

**Profit by group (Ethereum and BSC, July 2022 to June 2024; [USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)):**

| Group | Successes | Revenue | Cost | Profit | Revenue / cost |
|---|---|---|---|---|---|
| 1 | 440 | \$12.49M | \$8.37M | \$4.13M | 1.5 |
| 2 | 363 | \$29.04M | \$2.70M | \$26.34M | 10.7 |
| 3 | 277 | \$9.42M | \$2.55M | \$6.87M | 3.7 |
| 5 | 48 | \$4.84M | \$0.20M | \$4.63M | 23.8 |
| 6 | 125 | \$9.02M | \$0.68M | \$8.34M | 13.2 |
| 7 | 156 | \$4.57M | \$0.23M | \$4.35M | 20.2 |

(Ratios computed from the paper's table; groups 4 and 8 omitted for space.) Group 1, the one that grinds the longest matches, spends the most and has the lowest revenue per dollar of all eight groups: its longer lookalikes did not buy it a better return.

The two papers disagree on overall return (5.1 vs 2.2) because Guan and Li used a fixed ETH-USD rate that inflated costs, according to Tsuchiya et al.

### Grinding Lookalikes on GPUs

An Ethereum address is the last 20 bytes of the Keccak-256 hash of a secp256k1 public key. A generator picks keys, derives addresses and keeps any whose characters match a target pattern. Tsuchiya et al. benchmarked (addresses per second): naive Python on an M1 Mac 12,152; optimised Python on a server CPU 460,665; Vanity-ETH about 4,800; Profanity2 on a server GPU 516,437,000. Using AWS prices (\$24.19 per CPU-day, \$62.69 per GPU-day), the largest group's 20-character matches would cost at most about \$1.7 million in GPU time, so the authors infer that group uses GPUs. Groups at 14 characters spend about \$43 ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)).

**Multi-target search.** Because the generator can compare each new address against a whole table of targets, cost per match falls with the table size (the $r$ in [[#The Cost of a Lookalike|the formula]]). The paper uses $r = 10^6$, matching the scale of active victims. It costs one hash-table lookup per candidate, so a bigger target table is almost free; see [[Adversarial Inputs to Data Structures]] for other attacks that exploit cheap hashing.

**Cross-chain reuse.** EVM chains share the address format, so one key gives the same address on Ethereum and BSC. Attackers reused 16,903 lookalikes across both chains against 107,542 victims ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)).

**Other encodings.** Solana addresses are base58, so each character carries about 5.9 bits instead of 4. Bitquery's Solana study counted a match of at least three characters at each end as a lookalike; six base58 characters are about $58^6 \approx 3.8 \times 10^{10}$ possibilities, versus $16^7 \approx 2.7 \times 10^8$ for the 3 + 4 hex match above (my arithmetic). Tsuchiya et al. list a larger alphabet such as Base58 as one protocol-level countermeasure, though it only buys a constant factor per character shown.

### After the Mistake

The attacker's race starts the moment the victim's transfer confirms:

1. **Leave freezable assets.** USDT and USDC issuers can blacklist addresses. In the December 2025 case the attacker swapped USDT to DAI via MetaMask Swap, then to ETH, within about 30 minutes; The Block notes DAI lacks the issuer freeze. About 16,680 ETH then went into Tornado Cash ([The Block](https://www.theblock.co/news/ecosystems/2025-12-20-crypto-trader-loses-50-million-in-address-poisoning-attack-offers-1-million-bounty-for-return-383423)). Freeze mechanics get their own note in [[Stablecoin Freezes and Issuer Blacklists]].
2. **When the freeze wins.** For the largest payoff Tsuchiya et al. observed, Tether blacklisted the attacker's address within an hour, which stopped the funds moving ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf)).
3. **Negotiation.** Victims post onchain bounty offers (the December 2025 victim offered \$1 million for 98% back). The May 2024 WBTC return is the rare success.

### Defences by Layer

Tsuchiya et al. and Guan and Li both list countermeasures at several layers ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf); [CCS 2024](https://par.nsf.gov/servlets/purl/10580433)):

| Layer | Defence | What it stops | Cost or catch |
|---|---|---|---|
| Protocol | [[Human-Readable Names and Homoglyph Attacks|Human-readable names]] (ENS); slower address generation (about 1 ms per address, or a [[Verifiable Delay Functions and Randomness Beacons|VDF]]); larger alphabets | Makes grinding expensive or makes copying hex unnecessary | Changes how every address is made; names bring their own homoglyph and resolver risks |
| Token contract | Reject zero-value `transferFrom` | The zero-value method | Rejected by the community for compatibility |
| Indexer and explorer | Hide zero-value and fake-token transfers, label poisoning addresses, highlight lookalikes, warn on copy (Etherscan) | Seeing the fake in history | Self-defined token symbols can slip past; over-filtering hides real activity |
| Wallet | Compare pasted address against history; first-time-recipient warning; show more characters; separate suspicious transfers from real ones | Sending to a lookalike | Warning fatigue if imprecise |
| Shared data | Lookalike and scam-address lists (Blockaid, Trust Wallet's Intel Security API, Etherscan labels) | Known lookalikes | Lists lag the 2-minute attack ([[Onchain Threat Monitoring and Shared Blocklists]]) |
| Issuer | Blacklist the attacker's address | Moving frozen stablecoins | Only works if faster than the swap |
| User | Address book or allowlist, ENS, verify every character on large sends | Copying from history at all | Relies on habit |

### Wallet-Side Checks and Why They Work

MetaMask's June 2026 check compares each pasted address with addresses the user has interacted with. If it matches one at the start and end but differs in the middle, a blocking warning stops the send until the user responds; sends to never-used addresses get a first-time warning. It runs in-house on all EVM networks, on mobile and extension, and warns rather than rejects ([MetaMask](https://metamask.com/news/address-poisoning-detection)). Trust Wallet's check, live by default since March 10, 2026, runs when an address is entered, pasted or copied, looks it up against a database of known scam and lookalike addresses, and shows a side-by-side comparison with the address it mimics ([Trust Wallet](https://trustwallet.com/en/blog/announcements/introducing-address-poisoning-protection-on-trust-wallet)).

The history-based check is precise because two honest addresses almost never share both ends by chance.

$$
P(\text{random address matches a given one on } a + b \text{ hex chars}) = 16^{-(a+b)}
$$

*Worked example (my numbers).* With $a + b = 7$, the chance is $16^{-7} \approx 3.7 \times 10^{-9}$. A user whose history holds 500 distinct counterparties pastes a genuinely new, honest address: the chance it triggers a false lookalike warning is about $500 \times 3.7 \times 10^{-9} \approx 1.9 \times 10^{-6}$, about one in half a million sends. Compare the global-list detector in [[Onchain Threat Monitoring and Shared Blocklists]], where a 1-in-1,000 false-positive rate at a 1-in-1,000 base rate makes half of all warnings wrong. The local check has a strong prior (this user's own counterparties) that a global list lacks, which is why Christin says "From a wallet operator's perspective, you need to be nearly perfect" ([CyLab](https://cylab.cmu.edu/news/2026/01/07-blockchain-address-poisoning.html)) and, in my reading, why the per-user comparison gets closer to that bar than a global list.

The catch is coverage: the check only knows counterparties the wallet has seen. A first payment to a new exchange deposit address, or history the wallet failed to load (12 of 53 wallets in Guan and Li's 2025 study), leaves it blind, which is what the first-time warning is for.

### Checksums and Fingerprints

**EIP-55 does not help.** EIP-55 encodes a checksum in the letter case of an address: a letter is uppercase if the matching nibble of the Keccak-256 hash of the lowercase address is 8 or more. It averages 15 check bits and lets a mistyped address pass with about 0.0247% probability ([EIP-55](https://eips.ethereum.org/EIPS/eip-55)). It catches typos, but a ground lookalike is a real address with its own valid checksum, so it passes. (Tsuchiya et al. also ignore case when matching.)

**ERC-7828's checksum.** ERC-7828 (status Review) writes a chain-specific address as `<address>@<chain>#<checksum>`, where the checksum is the first 4 bytes (8 uppercase hex characters) of a Keccak-256 hash over the ERC-7930 binary fields, excluding the version. The spec says it "helps mitigate homoglyph and spoofing attacks", recommends it for raw addresses but not for ENS names, and tells users to watch for address poisoning when a raw address is used ([ERC-7828](https://eips.ethereum.org/EIPS/eip-7828)). ERC-7930 itself, the binary format underneath, defines no checksum ([ERC-7930](https://eips.ethereum.org/EIPS/eip-7930)).

*Worked example (my reasoning, illustrative).* A user who compares the 3 + 4 visible hex characters *and* the 8-character checksum forces an attacker targeting them specifically to match 15 hex characters' worth of output, because the checksum is a hash of the whole address that the attacker cannot steer separately. That is $16^{15} \approx 1.15 \times 10^{18}$ tries, about 26,000 GPU-days at Profanity2's rate, up from half a second. The same gain comes from showing 8 more address characters; the fingerprint's advantages are that it is compact and binds the chain too. It does nothing against a bulk attacker who matches *someone*, if that someone doesn't compare it.

## ***Where It Is Now***

---

*As of December 20, 2026, poisoning is industrial, concentrated in a few groups, cheaper since Fusaka and spreading beyond EVM chains, while major wallets have finally shipped default warnings and the research community runs daily monitoring.*

- **Losses.** The two largest recent cases are about \$50 million (December 2025) and \$12.25 million (January 2026), per ScamSniffer ([crypto.news, Feb 9, 2026](https://crypto.news/ethereum-address-poisoning-coas-6-2-m-two-months-2026/)). Trust Wallet's page claims more than 225 million poisoning attacks detected and over \$500 million confirmed stolen, at about 34,000 attacks an hour; these are the vendor's own figures and methodology isn't given ([Trust Wallet, updated Jul 17, 2026](https://trustwallet.com/en/blog/announcements/introducing-address-poisoning-protection-on-trust-wallet)). Blockaid flagged 65.4 million poisoning transactions from January 2025 to February 2026 ([MetaMask](https://metamask.com/news/address-poisoning-detection)).
- **Cheaper attacks after Fusaka.** In the 90 days after December 3, 2025, sub-cent transfers rose 612% for USDT, 473% for USDC and 470% for DAI, then tapered but stayed above pre-Fusaka levels. Not all dust is poisoning ([Etherscan, Mar 9, 2026](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum)).
- **Wallets.** Trust Wallet (March 10, 2026, 32 EVM chains at launch) and MetaMask (June 17, 2026, all EVM networks) both ship default warnings. MetaMask chose a "speed bump" over hard blocking. A year earlier only 3 of 53 Ethereum wallets warned at all ([arXiv, Aug 2025](https://arxiv.org/abs/2508.12107v1)).
- **Explorers.** Etherscan labels poisoning addresses, hides zero-value and spoofed transfers, offers address highlighting, private name tags and copy-time reminders ([Etherscan](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum)).
- **Beyond EVM.** Bitquery counted 4,497,798 Solana wallets targeted from October 30, 2025 to October 7, 2026, and a floor of \$940,106 lost by 1,104 wallets; it stresses that targeting doesn't mean loss ([CryptoSlate, Oct 12, 2026](https://cryptoslate.com/fake-payment-addresses-targeted-4-5-million-solana-wallets-study-finds/)).
- **Research and monitoring.** The CMU group's Toxin Tagger reports attempts and losses daily and caught the December 2025 \$50 million loss in real time (dated December 19 in US time) ([CyLab, Jan 7, 2026](https://cylab.cmu.edu/news/2026/01/07-blockchain-address-poisoning.html)).
- **Standards.** ERC-7828 (interoperable names with an 8-hex checksum) and ERC-7930 (binary interoperable addresses) are both in Review.

## ***Trade-offs & Open Problems***

---

*Every defence trades precision, coverage or habit. The structural fix, never copying raw hex from a writable history, needs names and address books everywhere, and those bring their own risks.*

- **Display width is an arms race.** Showing more characters raises the cost per chosen target by 16 per character, but Etherscan's wider display in 2023 was followed by longer lookalikes. Showing the full address helps only if people read it.
- **Hiding vs honesty of the view.** Filtering zero-value and fake-token transfers makes the feed trustworthy but hides real events; Guan and Li note self-defined token symbols can bypass explorer rules, and Christin warns over-filtering frustrates users.
- **Local checks vs first contacts.** History matching is precise but blind on first payments and when history fails to load. First-time warnings fire on every new recipient, which invites click-through.
- **Names move the problem.** ENS removes hex copying but adds homoglyph and typo risks (ERC-7828 says implementers "MUST give consideration to" ENSIP-1 and ENSIP-15 normalisation), resolvers that can change, and names that expire and get re-registered; see [[Human-Readable Names and Homoglyph Attacks]].
- **Changing the ledger is slow.** Banning zero-value `transferFrom` was rejected for compatibility; slower address derivation would change every chain's key format.
- **Fees cut both ways.** Lower fees, the goal of scaling upgrades, lower the break-even theft. No chain prices "spam that names a third party" separately.
- **Freezes are partial and political.** Issuer blacklists can stop a theft within an hour but only for freezable assets, and attackers swap out within minutes. See [[Stablecoin Freezes and Issuer Blacklists]].
- **Measurement disagrees.** Success rates differ by unit (0.01% per transfer vs about 0.1% per targeted address), return estimates differ with exchange-rate assumptions, and vendor totals have no published method.

## ***Resources***

---

*Two measurement papers carry most of the facts; explorer and wallet posts show the defences; case reports date the big losses.*

- [Tsuchiya, Dong, Soska and Christin, Blockchain Address Poisoning](https://www.usenix.org/system/files/usenixsecurity25-tsuchiya.pdf) (USENIX Security 2025; [presentation page](https://www.usenix.org/conference/usenixsecurity25/presentation/tsuchiya))
- [CyLab, study uncovers 270 million crypto phishing attempts](https://cylab.cmu.edu/news/2026/01/07-blockchain-address-poisoning.html) (Jan 7, 2026)
- [Guan and Li, Characterizing Ethereum Address Poisoning Attack](https://par.nsf.gov/servlets/purl/10580433) (ACM CCS 2024; Poison-Hunter)
- [Guan and Li, Ethereum Crypto Wallets under Address Poisoning: How Usable and Secure Are They?](https://arxiv.org/abs/2508.12107v1) (arXiv, Aug 16, 2025)
- [Etherscan, Address poisoning attacks are rising on Ethereum](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum) (Mar 9, 2026)
- [MetaMask, address poisoning detection](https://metamask.com/news/address-poisoning-detection) (Jun 17, 2026)
- [Trust Wallet, Introducing Address Poisoning Protection](https://trustwallet.com/en/blog/announcements/introducing-address-poisoning-protection-on-trust-wallet) (Mar 10, 2026; updated Jul 17, 2026)
- [EIP-55, Mixed-case checksum address encoding](https://eips.ethereum.org/EIPS/eip-55)
- [ERC-7828, Interoperable Names](https://eips.ethereum.org/EIPS/eip-7828) and [ERC-7930, Interoperable Addresses](https://eips.ethereum.org/EIPS/eip-7930) (both Review)
- [The Block, Crypto trader loses \$50 million in address poisoning attack](https://www.theblock.co/news/ecosystems/2025-12-20-crypto-trader-loses-50-million-in-address-poisoning-attack-offers-1-million-bounty-for-return-383423) (Dec 20, 2025)
- [Cointelegraph, How a single copy-paste mistake cost a user \$50M in USDT](https://cointelegraph.com/news/address-poisoning-copy-paste-mistake-50m-usdt-loss) (Dec 20, 2025)
- [crypto.news, address poisoning and signature phishing losses, Dec 2025 to Jan 2026](https://crypto.news/ethereum-address-poisoning-coas-6-2-m-two-months-2026/) (Feb 9, 2026; ScamSniffer figures)
- [The Block, \$71 million WBTC address poisoning](https://www.theblock.co/post/292472/victim-loses-over-71-million-worth-of-wbtc-in-purported-address-poisoning-attack) (May 3, 2024) and [funds recovered](https://www.theblock.co/news/ecosystems/2024-05-11-victim-of-71-million-address-poisoning-attack-recovers-funds-following-negotiations-293908) (May 11, 2024)
- [The Block, 1inch on Profanity-generated addresses](https://www.theblock.co/news/business/2022-09-15-1inch-claims-potential-exploit-on-profanity-generated-ethereum-addresses-170359) (Sep 15, 2022) and [Wintermute's \$160 million hack](https://www.theblock.co/post/171192/experts-blame-a-vanity-address-bug-for-wintermutes-160-million-hack) (Sep 20, 2022)
- [CryptoSlate, fake payment addresses targeted 4.5 million Solana wallets](https://cryptoslate.com/fake-payment-addresses-targeted-4-5-million-solana-wallets-study-finds/) (Oct 12, 2026; Bitquery study)

## ***Related Notes***

---

*Where poisoning is detected and shared, the other wallet attacks it sits beside, and the ideas it borrows from.*

- [[Onchain Threat Monitoring and Shared Blocklists]] — how poisoning addresses are detected (Poison-Hunter, PTXPHISH), labelled and shared, and why lists lag; this note is the attack and the wallet-side defence.
- [[EIP-7702 Delegation Phishing and Wallet Defenses]] — the other big wallet-phishing class of 2025 and 2026, where one signature hands over the account.
- [[Stablecoin Freezes and Issuer Blacklists]] — the race between issuer freezes and the attacker's swap out of USDT.
- [[Transaction Simulation for Wallet Security]] — pre-sign checks that complement lookalike warnings.
- [[Approval and Permit Phishing]] — phishing for a permission to spend rather than a mistaken send.
- [[Account Abstraction and Smart Accounts]] — smart accounts that could enforce allowlists on sends.
- [[Human-Readable Names and Homoglyph Attacks]] — ENS names as the fix for copying hex, and their own lookalike, resolver and expiry risks.
- [[Intent-Based Interop and Solvers]] — ERC-7683 intents, which build on the ERC-7930 interoperable addresses that ERC-7828 names wrap.
- [[Adversarial Inputs to Data Structures]] — other attacks built on cheap hashing and many-target search.
- [[Verifiable Delay Functions and Randomness Beacons]] — the slow-to-compute functions proposed to make address grinding expensive.
- [[Fast Confirmation Rules]] — how quickly a mistaken transfer becomes irreversible.
- [[Cross-Chain Bridge Security]] — where laundered funds travel next.
