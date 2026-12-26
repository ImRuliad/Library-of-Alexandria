---
aliases:
  - Shared Blocklists
  - Onchain Threat Monitoring
  - Phishing Blocklists
  - Wallet Security Alerts
  - Drainer Monitoring
tags:
  - distributed-systems
  - infrastructure
  - blockchain
  - ethereum
  - security
  - threat-intelligence
  - monitoring
status: complete
sources:
  - https://arxiv.org/pdf/2610.41153
  - https://par.nsf.gov/servlets/purl/10580433
  - https://www.ndss-symposium.org/wp-content/uploads/2025-311-paper.pdf
  - https://www.ndss-symposium.org/wp-content/uploads/2026-f2854-paper.pdf
  - https://blocksec.com/blog/inside-ethereum-s-shadow-economy-new-research-unmasks-the-135-m-drainer-as-a-service-industry
  - https://radar.securityalliance.org/2025-10-phishing-defense-network/
  - https://radar.securityalliance.org/2025-10-verifiable-phishing-reports/
  - https://radar.securityalliance.org/2025-10-drainers-vol-1/
  - https://radar.securityalliance.org/protecting-ethereum-users-with-the-ef/
  - https://radar.securityalliance.org/seal-weekly-stats-18-24-nov-2026/
  - https://github.com/MetaMask/eth-phishing-detect
  - https://metamask.com/news/metamask-chainpatrol-protect-users-with-phishing-warnings
  - https://support.metamask.com/configure/wallet/security-alerts
  - https://github.com/phantom/blocklist
  - https://docs.gopluslabs.io/reference/response-details-1
  - https://www.coindesk.com/research/goplus-security-h2-2025
  - https://info.etherscan.com/report-address
  - https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum
  - https://github.com/forta-network/labelled-datasets
  - https://docs.forta.network/en/latest/what-is-forta-firewall/
  - https://cointelegraph.com/news/wintermute-crimeenjoyor-flags-malicious-ethereum-contracts
  - https://cointelegraph.com/news/crypto-phishing-losses-fell-83-percent-2025-wallet-drainers
  - https://cointelegraph.com/news/chainalysis-launches-free-sanctions-screening-tools/
  - https://www.theblock.co/post/142081/ethereum-mixer-tornado-cash-now-blocks-sanctioned-addresses
  - https://ofac.treasury.gov/recent-actions/20250321
  - https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025
  - https://developers.google.com/safe-browsing/reference/Real.Time.Mode
  - https://phishdestroy.io/analytics/?year=2026&month=11
  - https://defihacklabs.substack.com/p/wallet-drainers-starts-using-create2
created: 2026-12-20
updated: 2026-12-26
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Indicators and How Cheap They Are to Rotate|Indicators and How Cheap They Are to Rotate]]
    - [[#The Exposure Window|The Exposure Window]]
    - [[#Precision at a Low Base Rate|Precision at a Low Base Rate]]
    - [[#Two Meanings of Trace|Two Meanings of Trace]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline End to End|The Pipeline End to End]]
    - [[#Detectors That Read the Chain|Detectors That Read the Chain]]
    - [[#Detectors That Read the Web|Detectors That Read the Web]]
    - [[#Verifiable Phishing Reports|Verifiable Phishing Reports]]
    - [[#The Shared Lists Themselves|The Shared Lists Themselves]]
    - [[#Distribution and Private Lookup|Distribution and Private Lookup]]
    - [[#Where a Verdict Is Enforced|Where a Verdict Is Enforced]]
    - [[#Onchain Blocklists and the Freeze Race|Onchain Blocklists and the Freeze Race]]
    - [[#Evasion and Coverage|Evasion and Coverage]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Crypto theft defence is a distributed system: detectors spread across companies, researchers and volunteers produce verdicts about domains, addresses and contracts, and those verdicts have to reach millions of wallets before the next victim signs. The hard parts are the same as any propagation system (latency, agreement, mistakes and recall), with an attacker who rotates indicators faster than lists update.*

- **What gets shared.** Verdicts about *indicators*: phishing domains, attacker addresses, malicious contract code, and patterns in calldata or signatures. Wallets block pages, warn at signing time, or refuse to show a transfer; explorers attach labels; stablecoin issuers freeze balances onchain.
- **Who produces them.** Wallet vendors and their providers (MetaMask with ChainPatrol and Blockaid, Phantom), API vendors (GoPlus, SlowMist), explorers (Etherscan labels), market makers (Wintermute's CrimeEnjoyor labels), researchers (SweeperHunter, Poison-Hunter, PTXPHISH), and the non-profit Security Alliance (SEAL), whose Phishing Defense Network joined MetaMask, WalletConnect, Backpack and Phantom in October 2025 ([SEAL](https://radar.securityalliance.org/2025-10-phishing-defense-network/)).
- **How fast.** Once a domain is on a list, MetaMask says users get a warning within 15 minutes of it being added, and Phantom says under 15 minutes ([MetaMask, Oct 2024](https://metamask.com/news/metamask-chainpatrol-protect-users-with-phishing-warnings); [Phantom](https://github.com/phantom/blocklist)). The slow part is getting onto the list: research datasets keep finding that most malicious indicators were never listed (10.8% of drainer-as-a-service addresses flagged on public trackers; 17% of credential-phishing sites previously reported; 7.5% of poisoning addresses flagged by Forta).
- **Why attackers keep pace.** Every indicator except behaviour is cheap to change. Drainers rotate landing pages, cloak against scanners and load code from trusted hosts; sweepers use setters to change the destination address without a new onchain authorization ([SEAL](https://radar.securityalliance.org/2025-10-drainers-vol-1/); [Li et al.](https://arxiv.org/pdf/2610.41153)).
- **Where it stands, December 20, 2026.** Tracked wallet-drainer losses fell 83% in 2025 to \$83.85 million ([ScamSniffer via Cointelegraph](https://cointelegraph.com/news/crypto-phishing-losses-fell-83-percent-2025-wallet-drainers)). The Ethereum Foundation funds a SEAL engineer to chase drainers ([SEAL, Feb 2026](https://radar.securityalliance.org/protecting-ethereum-users-with-the-ef/)), SEAL publishes weekly indicator counts (1,835 phishing domains collected in the week of November 18 to 24, 2026), and address poisoning grew after cheaper fees in the Fusaka upgrade ([Etherscan](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum)).

## ***The Problem***

---

*A signed transaction cannot be recalled, so the only useful warning is one that arrives before the signature. That turns threat intelligence into a race between how fast an attacker can stand up a new indicator and how fast the whole ecosystem can learn about it.*

On a normal website, fraud can be reversed after the fact: a card payment is charged back, an account is restored. On a public chain, a transfer or an approval is final once included (see [[Fast Confirmation Rules]] for how quickly "final" arrives). So defence has to happen at three earlier points: before the user reaches the phishing page, before they sign, or before the stolen funds leave an asset that has an issuer who can freeze them.

Each of those points is owned by a different party. The page is blocked by the wallet extension or browser; the signature prompt belongs to the wallet; the freeze belongs to a stablecoin issuer or an onchain screening contract. None of them sees the whole attack. A drainer campaign spans a domain registrar, a hosting provider, ad networks, a JavaScript kit, a set of contracts and a chain of laundering addresses, and the evidence about each piece turns up at a different organisation. Shared blocklists exist to move that evidence between organisations quickly.

That raises the usual questions of any shared, replicated data set:

- **Latency.** How long from the first victim to every wallet knowing?
- **Agreement.** Do different wallets and explorers hold the same verdict? Nothing forces them to.
- **Errors.** A false positive blocks a real project's site or freezes an innocent balance. Who can correct it, and how fast?
- **Privacy.** Checking every URL or address against a remote service tells that service what the user is doing.
- **Recall.** A list only knows what someone reported. Indicators nobody reported are invisible.

## ***Foundations***

---

*Three ideas carry the rest of the note: indicators differ in how cheap they are to replace, a warning's value is set by the exposure window it closes, and at low base rates even a very accurate detector produces many false alarms.*

### Indicators and How Cheap They Are to Rotate

An **indicator** is anything a defender can match on. Indicators sit on a scale from cheap-to-rotate to expensive-to-rotate, and blocklists work best at the expensive end.

| Indicator | Example | Cost for the attacker to replace | Who matches on it |
|---|---|---|---|
| Domain or URL | A fake airdrop page | Low: register a domain, or use a subdomain on a trusted host | Wallet extensions, browsers |
| EOA address | Address receiving stolen funds | Near zero: generate a key | Explorers, wallets, address-risk APIs |
| Contract address | A drainer or sweeper contract | Low: redeploy | Explorers, signing-time checks |
| Contract code shape | Copy-pasted sweeper bytecode | Medium: change the code, which breaks tooling reuse | Decompile-and-label teams, trace rules |
| Infrastructure fingerprint | A drainer kit's backend path or file layout | Medium to high: re-engineer the kit | SEAL Intel, crawler teams |
| Behaviour | "ETH sent to a delegated account is forwarded to a third party" | High: the behaviour is the attack | Trace-rule detectors, [[Transaction Simulation for Wallet Security\|transaction simulation]] |

The attacker's response to a list is always to move down the table toward cheaper indicators. SEAL's account of two years of drainer work reads as this pattern: faster domain listing led to faster landing-page rotation, takedowns led to bulletproof hosting offshore, automated scanning led to cloaking ([SEAL, Oct 2025](https://radar.securityalliance.org/2025-10-phishing-defense-network/)).

### The Exposure Window

The damage a malicious indicator does depends on how long it is live and unlisted. Split that time into the three stages of the pipeline:

$$
V \approx \lambda \cdot (T_{\text{detect}} + T_{\text{list}} + T_{\text{propagate}})
$$

*In plain English:* expected victims $V$ is the rate at which victims arrive at the indicator, $\lambda$, times how long it takes to notice it ($T_{\text{detect}}$), to accept it onto a shared list ($T_{\text{list}}$, including any review), and to get that list into wallets ($T_{\text{propagate}}$). After that, only users who click through the warning or use an unprotected wallet are exposed.

*Worked example (my numbers, for illustration).* A drainer page draws $\lambda = 4$ victims per hour from a paid search ad. Suppose a crawler finds it in 6 hours, review takes 30 minutes, and propagation takes 15 minutes, the figure MetaMask's provider and Phantom both quote. Then $V \approx 4 \times 6.75 = 27$ victims. Halving propagation to 7.5 minutes saves half a victim; halving detection to 3 hours saves 12. With propagation already in minutes, the wins are in detection, which is why the 2025 to 2026 work (crowd reports, attested reports, LLM crawlers) concentrates there.

The window also limits what lists can do against short-lived indicators. CtPhishCapture found 69.8% of credential-phishing domains inactive within two weeks of detection ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-f2854-paper.pdf)), and Guan and Li found that [[Address Poisoning and Lookalike Addresses|address-poisoning]] bots sent their lookalike transfers within 2 minutes for more than 47% of legitimate transfers ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433)). A list that takes hours cannot catch a poisoning address before it is used; it can only catch the second use, which may never come.

### Precision at a Low Base Rate

Most URLs, addresses and transactions are benign. When the thing being detected is rare, a detector's false-positive rate dominates what users see:

$$
\text{precision} = \frac{r \cdot p}{r \cdot p + f \cdot (1 - p)}
$$

*In plain English:* of the items a detector flags, the share that are really malicious depends on recall $r$, false-positive rate $f$, and the base rate $p$ of malicious items in what it checks.

*Worked example (my numbers).* A lookalike-address check with recall $r = 0.973$ (Poison-Hunter's reported recall on its ground-truth set) runs over incoming transfers where 1 in 1,000 is a poisoning transfer ($p = 0.001$). If it falsely flags 1 in 1,000 benign transfers ($f = 0.001$), precision is $0.000973 / (0.000973 + 0.000999) \approx 0.49$: half of all warnings are wrong. Users learn to click through. This is why lists and labels carry human review, why MetaMask keeps an allowlist of known-good domains as a guard ([eth-phishing-detect](https://github.com/MetaMask/eth-phishing-detect)), and why research detectors such as SweeperHunter are built from rules that are *sufficient* conditions, trading recall for near-zero false positives ([Li et al.](https://arxiv.org/pdf/2610.41153)).

### Two Meanings of Trace

Onchain detectors work over **execution traces**: the tree of internal calls, value transfers and opcodes a transaction produced inside the EVM. That is a different object from the request traces in [[Distributed Tracing and Sampling]], where a trace is a tree of spans across services. The two share a shape (a causal tree rooted at one request) and a problem: you cannot store or inspect everything, so detectors filter cheaply on top-level fields (value, calldata length, recipient) before paying to replay or fetch the full trace, much as tail-based samplers decide late. Pattern-matching across traces to find a culprit is closer to [[Trace Analysis and Root Cause Localization]].

## ***How We Got Here***

---

*Shared crypto blocklists started as community lists of fake domains, added onchain sanctions screening in 2022, grew labelled datasets and academic detectors in 2023 and 2024 as drainer-as-a-service took off, and in late 2025 moved toward a cross-wallet network fed by cryptographically attested reports.*

```mermaid
timeline
    title Shared threat intelligence for wallets
    2022 : Chainalysis free sanctions oracle (Mar 11)
         : Tornado Cash frontend screens with it (Apr 15)
    2023 : Drainer-as-a-service era begins in He et al.'s data (Mar)
         : Etherscan flags fake tokens (Aug)
    2024 : Etherscan hides zero-value and fake transfers (Feb)
         : MetaMask and ChainPatrol, 205k listed domains (Oct 15)
         : Poison-Hunter at CCS (Oct)
    2025 : PTXPHISH at NDSS, integrated into Forta
         : OFAC delists Tornado Cash, 90 addresses (Mar 21)
         : Wintermute CrimeEnjoyor labels (May 30)
         : SEAL verifiable reports (Oct 13) and Phishing Defense Network (Oct 21)
    2026 : ScamSniffer, 2025 losses down 83 percent (Jan 3)
         : EF funds a SEAL drainer engineer (Feb 9)
         : Etherscan poisoning response after Fusaka (Mar 9)
         : SweeperHunter dataset shared with GoPlus and Chainabuse (Nov 2)
```

- **Early community lists.** Open repositories of scam domains and addresses, such as EtherScamDB, and MetaMask's eth-phishing-detect, a public list of domains that impersonate known sites or harvest keys ([eth-phishing-detect](https://github.com/MetaMask/eth-phishing-detect)). Phantom later ran the same model for Solana and EVM ([Phantom blocklist](https://github.com/phantom/blocklist)).
- **March 11, 2022.** Chainalysis releases a free sanctions-screening smart contract, aimed at DeFi, holding addresses on US, EU and UN sanctions lists ([Cointelegraph](https://cointelegraph.com/news/chainalysis-launches-free-sanctions-screening-tools/)). On April 15 Tornado Cash's frontend starts refusing sanctioned addresses through it; at that point the contract had made three update transactions covering 24 addresses ([The Block](https://www.theblock.co/post/142081/ethereum-mixer-tornado-cash-now-blocks-sanctioned-addresses)). This is the first widely used *onchain* shared blocklist.
- **2023 to April 2025.** Drainer-as-a-service grows into an industry: He et al. trace \$135 million stolen from 76,582 victims through 1,910 profit-sharing contracts, with Inferno, Angel and Pink taking 93.9% of profits ([BlockSec summary, Oct 21, 2025](https://blocksec.com/blog/inside-ethereum-s-shadow-economy-new-research-unmasks-the-135-m-drainer-as-a-service-industry)).
- **August 2023 to February 2024.** Etherscan answers address poisoning in steps: flagging fake tokens, a pop-up when copying from them, then hiding zero-value and fake-token transfers by default ([Guan and Li, CCS 2024](https://par.nsf.gov/servlets/purl/10580433)).
- **October 15, 2024.** MetaMask names ChainPatrol its phishing detection provider; eth-phishing-detect lists over 205,000 domains, built from ChainPatrol, SEAL and more than 100 community contributors and reviewed by MetaMask staff ([MetaMask](https://metamask.com/news/metamask-chainpatrol-protect-users-with-phishing-warnings)).
- **2025.** Chen et al.'s rule-based detector for payload-based transaction phishing reaches over 99% F1 at about 390 ms per block and is integrated into Forta ([NDSS 2025](https://www.ndss-symposium.org/wp-content/uploads/2025-311-paper.pdf)). On March 21, OFAC removes Tornado Cash and its 90 Ethereum addresses from the SDN list ([OFAC](https://ofac.treasury.gov/recent-actions/20250321)), a reminder that onchain lists have to support deletion.
- **May 30, 2025.** Wintermute publishes decompiled, verified source for the dominant EIP-7702 sweeper, whose text warns readers not to send ETH, and a Dune dashboard of delegations ([Cointelegraph](https://cointelegraph.com/news/wintermute-crimeenjoyor-flags-malicious-ethereum-contracts)). The label travels inside the contract's own explorer page. See [[EIP-7702 Delegation Phishing and Wallet Defenses]].
- **October 2025.** SEAL ships Verifiable Phishing Reports (October 13) and the Phishing Defense Network (October 21) ([SEAL](https://radar.securityalliance.org/2025-10-verifiable-phishing-reports/), [SEAL](https://radar.securityalliance.org/2025-10-phishing-defense-network/)).
- **2026.** ScamSniffer's 2025 figures (January 3), the EF-funded SEAL engineer (February 9), Etherscan's post on poisoning after Fusaka (March 9), and SweeperHunter (November 2), whose authors sent their sweeper list to GoPlus and Chainabuse ([Li et al.](https://arxiv.org/pdf/2610.41153)).

## ***How It Works***

---

*Detectors read the chain or the web, a review or attestation step turns detections into list entries, lists are distributed to clients that check locally or ask an API, and the verdict is enforced at a page, a signature prompt, an explorer page, or onchain. Each stage has its own latency, error modes and evasions.*

### The Pipeline End to End

```mermaid
flowchart LR
    subgraph Detect
        A[Crawlers: CT logs, ads, search]
        B[Chain detectors: trace rules, graph pivots]
        C[User and researcher reports]
    end
    subgraph Accept
        D[Attestation check]
        E[Human or rule review]
        F[Allowlist guard]
    end
    subgraph Distribute
        G[Public list repo]
        H[Vendor API]
        I[Explorer labels]
    end
    subgraph Enforce
        J[Wallet page block]
        K[Signing-time warning]
        L[Explorer banner, hidden transfers]
        M[Issuer freeze or onchain screen]
    end
    A --> E
    B --> E
    C --> D --> E
    E --> F --> G & H & I
    G --> J
    H --> K
    I --> L
    H --> M
```

The arrows hide that every box is run by someone different, under different rules. A domain reported to SEAL, an address labelled by Etherscan and an address flagged by GoPlus are three separate replicas of "this is bad" with no shared schema or update protocol between them.

### Detectors That Read the Chain

Chain detectors match behaviour, the expensive end of the indicator table. Three published designs show the range.

**SweeperHunter (rules over execution traces).** For EIP-7702 sweepers, Li et al. flag a transaction only when all five rules hold ([Li et al.](https://arxiv.org/pdf/2610.41153)):

| Rule | Condition | Meaning |
|---|---|---|
| R1 | `tx.value != 0` and `tx.input` empty | Someone is sending plain ETH |
| R2 | a trace transfer with value != 0 | The send triggered an internal transfer |
| R3 | `tx.to` is delegated at the time of the transaction | The recipient runs delegated code |
| R4 | the internal transfer comes from `tx.to` | The recipient's own code moved the ETH on |
| R5 | its destination is neither `tx.from` nor `tx.to` | The ETH went to a third party |

*Worked example.* Dana's key has leaked and her account is delegated to a sweeper. Her friend sends her 0.02 ETH with no calldata (R1). The trace shows an internal transfer of 0.02 ETH (R2) from Dana's account (R4); Dana's account is delegated at that block (R3); the transfer goes to an address that is neither Dana nor her friend (R5). Flagged. If Dana's account had instead forwarded the ETH back to the friend, R5 fails and nothing is flagged, which is the intended conservatism.

The pipeline first rebuilds a per-account delegation history by recovering the signer of every type-4 authorization and checking the account code equals `0xef0100` plus the delegate address, then applies the rules. Experts confirmed all 508 resulting contracts as sweepers; the authors report no false positives but do not measure false negatives, and they name gaps: ERC-20 sweeping uses different traces, and a sweeper that has not yet fired stays unlabelled. Only 42 of the 508 carried a Wintermute label ([Li et al.](https://arxiv.org/pdf/2610.41153)).

**Poison-Hunter (lookalike matching).** (The attack itself, its economics and wallet-side defences: [[Address Poisoning and Lookalike Addresses]].) Guan and Li separate dust, zero-value and fake-token transfers, pair each with an earlier legitimate transfer touching the same victim, score lookalikes by matching leading and trailing hex characters, and drop addresses that were active before the suspected poisoning so real counterparties aren't flagged. They report 100% precision and 97.3% recall on 5,890 known phishing addresses. Of 450,844 poisoning addresses it found for June 2023, Forta had flagged 7.5% and Etherscan 7 ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433)).

*Worked example (computed from the paper and Etherscan's figures).* Batching cut a poisoning transfer to about \$1.73 ([Guan and Li](https://par.nsf.gov/servlets/purl/10580433)). Etherscan puts the success rate near 1 in 10,000 attempts ([Etherscan](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum)). That is roughly \$17,300 of fees per success, so the attack only pays against wallets that move five figures, and any fee cut (such as Fusaka's) widens the target set. Etherscan counted a 612% rise in sub-cent USDT transfers in the 90 days after Fusaka.

**Profit-sharing graph pivots (drainer-as-a-service).** Drainer kits split each theft onchain, typically 20% to the operator and 80% to the affiliate, through a splitting contract ([BlockSec](https://blocksec.com/blog/inside-ethereum-s-shadow-economy-new-research-unmasks-the-135-m-drainer-as-a-service-industry); [SEAL](https://radar.securityalliance.org/2025-10-drainers-vol-1/)). That split is a fingerprint: starting from known phishing addresses, He et al. followed profit-sharing transactions to find 56 operator accounts, 6,087 affiliate accounts and 1,910 splitter contracts. Only 10.8% of the addresses they found had been flagged on public trackers such as Etherscan.

**Payload rules at block speed.** Chen et al.'s PTXPHISH classifies payload-based phishing (ice phishing approvals, covered in [[Approval and Permit Phishing]]; NFT orders; address poisoning; payable-function lures) with multi-dimensional rules at about 390 ms per block, fast enough to run on every block as a Forta detection bot ([NDSS 2025](https://www.ndss-symposium.org/wp-content/uploads/2025-311-paper.pdf)). Over 300 days to October 2023 it counted 130,637 phishing transactions and \$341.9 million in losses, and its categories covered 91.2% of 5,130 Etherscan `Fake_Phishing` addresses.

### Detectors That Read the Web

Phishing pages are found before anyone is robbed by watching where new sites appear. CtPhishCapture reads Certificate Transparency logs and search-engine snapshots, about 60 million entries a day, filters them to about 3,000 candidate URLs, and classifies pages with an LLM given brand assets; it found 5,138 credential-theft sites and 10,612 fake apps in six months of 2024, and only 17% of the sites had been reported anywhere it checked ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-f2854-paper.pdf)). CT logs work here because every TLS certificate is public before the site goes live; see [[Merkle Tree Certificates]] and the planned [[Tamper-Evident Logs and Auditing]] for how those logs work. ChainPatrol says it assesses millions of domains a day with image recognition, LLM analysis and malicious-code detection, and also watches social platforms and app stores ([MetaMask](https://metamask.com/news/metamask-chainpatrol-protect-users-with-phishing-warnings)).

Crawlers lose to **cloaking**: the kit checks the visitor's IP, Referer, query string or TLS fingerprint and serves a harmless page to anything that looks like a scanner. About 22.1% of CtPhishCapture's sites used user-agent cloaking, and SEAL reports Google Ads campaigns filtering out researchers and sandboxes ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-f2854-paper.pdf); [SEAL](https://radar.securityalliance.org/2025-10-drainers-vol-1/)).

### Verifiable Phishing Reports

SEAL's answer to cloaking is to let the victim, who was served the real page, prove it. The reporter runs a local HTTP proxy that terminates TLS with a pre-installed certificate. For an attested connection, it sends the browser's original ClientHello to SEAL's attestation server, which acts as the TLS client without opening the TCP connection: it encrypts the reporter's requests and decrypts the site's responses, so the reporter cannot forge what the server sent. The server signs a hash of the whole TLS transcript plus the certificate chain, and SEAL checks the signature and the content automatically ([SEAL, Oct 13, 2025](https://radar.securityalliance.org/2025-10-verifiable-phishing-reports/)).

```mermaid
sequenceDiagram
    participant B as Reporter's browser
    participant P as Local proxy
    participant A as SEAL attestation server
    participant S as Phishing site
    B->>P: ClientHello (real fingerprint)
    P->>A: forward ClientHello
    A-->>P: TLS handshake messages
    P->>S: TCP from reporter's own IP
    S-->>P: server handshake, certificate
    P->>A: server ciphertext
    A-->>P: decrypted page (reporter lacks the key)
    A-->>P: signed hash of transcript + cert chain
    P->>A: submit report with attestation
    Note over A: verify signature, check content, list domain
```

Two properties matter for a shared list. First, because the requests come from the reporter's IP with the reporter's real Referer and the original ClientHello replayed (so JA3/JA4 fingerprints match), the kit must decide to show its payload to a real visitor, which makes cloaking hard. Second, because the evidence is a signature, not a screenshot, reports can be accepted without a human in the loop, which attacks $T_{\text{list}}$ directly. The cost is trust: SEAL says plainly that the attestation server is assumed honest, chosen over TLSNotary-style MPC because those proofs were too large for high volume ([SEAL](https://radar.securityalliance.org/2025-10-verifiable-phishing-reports/)).

### The Shared Lists Themselves

| List | Keyed on | Format and update path | False-positive handling | Source |
|---|---|---|---|---|
| eth-phishing-detect (MetaMask) | Domains | `src/config.json` with blocklist and allowlist, changed by pull request; detector code moved to MetaMask's phishing-controller | Domains from popular-site lists in `test/resources` need an explicit bypass to block; disputes via ChainPatrol's search page "within minutes" | [Repo](https://github.com/MetaMask/eth-phishing-detect), [MetaMask](https://metamask.com/news/metamask-chainpatrol-protect-users-with-phishing-warnings) |
| Phantom blocklist | Domains | `blocklist.yaml`, auto-deployed on merge, live for all users in under 15 minutes; fuzzylist exists but is off | Whitelist for base domains; no formal appeal described | [Repo](https://github.com/phantom/blocklist) |
| GoPlus malicious address API | Addresses | Per-address flags (`phishing_activities`, `stealing_attack`, `sanctioned`, `mixer`, `blacklist_doubt` for "suspected") with `data_source` naming GoPlus or SlowMist | Not described in the API docs | [Docs](https://docs.gopluslabs.io/reference/response-details-1) |
| Etherscan labels | Addresses, tokens | Labels such as Phish/Hack, `Fake_Phishing`, Poisoning Address; user reports via a form, then team review, then a public notice on the address page | No review timeline or removal process stated | [Etherscan](https://info.etherscan.com/report-address), [Etherscan](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum) |
| Chainalysis sanctions oracle | Addresses | Smart contract updated by Chainalysis from US, EU and UN lists | Follows the designating authority (OFAC deletions) | [Cointelegraph](https://cointelegraph.com/news/chainalysis-launches-free-sanctions-screening-tools/) |
| SEAL indicators | Domains, wallets, kit infrastructure | Attested and researcher reports, published to partner wallets; SEAL is to supply its domain database to WalletConnect Certified wallets | Not described | [SEAL](https://radar.securityalliance.org/2025-10-phishing-defense-network/) |

Two patterns stand out. The domain lists are **public git repositories**, so every change is an auditable commit and anyone can see why a domain was blocked (`git log -S` on the config, per the eth-phishing-detect README). The address data is mostly **vendor APIs**, whose verdicts are opaque and whose labels differ: GoPlus distinguishes "did phishing" from "suspected", Etherscan has its own taxonomy, and research datasets such as Forta's labelled sets are rebuilt from Etherscan tags and inherit their gaps ([Forta labelled datasets](https://github.com/forta-network/labelled-datasets)).

### Distribution and Private Lookup

A wallet can check an indicator in three ways, and they trade freshness against privacy.

1. **Ship the whole list.** Phantom's extension downloads the list periodically and checks URLs locally, so it sees no browsing data ([Phantom](https://github.com/phantom/blocklist)). Fresh within the poll interval; private; costs bandwidth as the list grows (205,000+ domains in eth-phishing-detect by 2024).
2. **Ask a server per action.** MetaMask's security alerts send the dapp URL, the JSON-RPC method, the chain ID and the transaction data to MetaMask's server (or Blockaid's for non-EVM chains), which simulates the transaction and answers ([MetaMask](https://support.metamask.com/configure/wallet/security-alerts)). Always fresh and able to judge *behaviour*, not just identity; the server learns what you are about to sign. MetaMask argues that data is shared with the dapp anyway.
3. **Hash prefixes.** Google Safe Browsing's real-time mode, the reference design from the web, keeps a local cache of likely-benign sites and local lists of 4-byte SHA-256 prefixes, and only sends prefixes for URLs that miss locally. The server returns full hashes with an expiry; the client may pad a request with random prefixes, up to 30 per request ([Google](https://developers.google.com/safe-browsing/reference/Real.Time.Mode)). Each prefix matches many URLs, so the server learns little about which one was visited. This is the same idea as the probabilistic membership filters in [[Bloom and Range Filters]]: a small local structure that says "definitely not" for most lookups and "ask" for the rest. Cached full hashes with expiry are a TTL cache with the usual staleness trade-off ([[Caching and Invalidation]]).

No wallet list in this note documents a Safe Browsing-style prefix protocol; domain lists ship whole and address and transaction checks go to APIs.

### Where a Verdict Is Enforced

| Enforcement point | What it stops | Who can bypass it |
|---|---|---|
| Wallet blocks the page | Connecting to a listed domain | The user, by clicking through (Phantom then whitelists the site locally); users of wallets without the list |
| Signing-time warning | Signing a transaction that simulation or lists mark as harmful | The user; MetaMask "does not prevent you from proceeding" ([MetaMask](https://support.metamask.com/configure/wallet/security-alerts)) |
| Explorer label or hidden transfer | Copying a poisoned address from history | Users who copy from a wallet that shows the transfer |
| Frontend screening | A dapp's own interface serving a listed address | Anyone calling the contracts directly; Tornado Cash's contracts stayed unchanged ([The Block](https://www.theblock.co/post/142081/ethereum-mixer-tornado-cash-now-blocks-sanctioned-addresses)) |
| Rollup or protocol screening | Including or executing a flagged transaction | Forta Firewall drops flagged transactions before the sequencer, or makes protocol contracts require an attestation, delaying rather than permanently blocking high-risk transactions ([Forta](https://docs.forta.network/en/latest/what-is-forta-firewall/)); see [[Shared Sequencers]] and [[Fair Ordering]] for who controls inclusion |
| Issuer freeze | Moving a frozen stablecoin balance | Nobody, once the freeze transaction lands |

The pattern is a gradient from advisory to binding. Advisory verdicts tolerate false positives because the user can override; binding verdicts (freezes, sequencer drops) need stronger evidence and governance because nobody can.

### Onchain Blocklists and the Freeze Race

Stablecoin issuers run the most consequential blocklist. USDT's contract has `addBlackList`, which freezes an address in place, `removeBlackList`, and `destroyBlackFunds`, which burns the frozen balance, typically after a court order. In 2025 Tether froze \$1.26 billion across 4,163 addresses on Ethereum and Tron (383 later removed) and destroyed \$698.42 million ([BlockSec, Jan 30, 2026](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)).

A freeze is a distributed race. On Tron the freeze is a two-step multisig: one signer submits, a second confirms. The submission is public, so the target can see it coming. BlockSec reports windows of up to 44 minutes between the two steps, during which the address can still move funds; it cites over \$78 million moving in such windows, and finds 54% of blacklisted addresses had already moved most of their funds before the freeze and 33.7% held exactly zero when frozen ([BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)).

*Worked example (my construction).* A launderer's address holds 2 million USDT on Tron. The first signer submits the freeze at 14:00; a bot watching the multisig sees the pending call and sends the funds through a swap at 14:01. The second signer confirms at 14:30 and freezes an empty address. The fix is the same as for any two-phase operation exposed to an adversary: make the first phase invisible or make both phases atomic, which here means a single-transaction freeze or private submission. The contracts, the escalation to paying block proposers, burn-and-reissue, pooled-contract freezes and the GENIUS Act's freeze requirements are in [[Stablecoin Freezes and Issuer Blacklists]].

Sanctions lists add a second lesson: entries must be deletable. When OFAC removed Tornado Cash and 90 addresses on March 21, 2025 ([OFAC](https://ofac.treasury.gov/recent-actions/20250321)), every consumer that had copied the list had to notice and delete. An onchain oracle updated by one party gets that for free; copies in vendor databases and frontends do not.

### Evasion and Coverage

| Evasion | Defeats | Source |
|---|---|---|
| Rotate landing pages and domains; reuse across batches | Domain lists | [SEAL](https://radar.securityalliance.org/2025-10-drainers-vol-1/) |
| Offshore bulletproof hosting | Takedowns | [SEAL](https://radar.securityalliance.org/2025-10-phishing-defense-network/) |
| Load the kit from Google Sites, GitHub or jsDelivr | Lists that can't block a whole trusted host | [SEAL](https://radar.securityalliance.org/2025-10-drainers-vol-1/) |
| Cloak against scanners and sandboxes | Crawlers | [NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-f2854-paper.pdf) |
| Name a precomputed spender address with no code or history yet | Address reputation and lists ([[Approval and Permit Phishing]]) | [Scam Sniffer via DeFiHackLabs](https://defihacklabs.substack.com/p/wallet-drainers-starts-using-create2) |
| Setter that changes a sweeper's destination | Address blocklists keyed on the receiving address | [Li et al.](https://arxiv.org/pdf/2610.41153) (362 distinct destinations across 508 sweepers) |
| Millions of throwaway lookalike addresses | Address lists; Guan and Li found over 6 million phishing addresses | [CCS 2024](https://par.nsf.gov/servlets/purl/10580433) |
| Fake token with a self-chosen symbol | Explorer rules that hide known fake tokens | [CCS 2024](https://par.nsf.gov/servlets/purl/10580433) |
| Spam a trusted platform at scale | Moderation; one campaign opened 30,181 GitHub issues from 38 accounts in five days | [SEAL](https://radar.securityalliance.org/2025-10-drainers-vol-1/) |

Coverage numbers from independent datasets are consistently low: 10.8% of drainer-as-a-service addresses flagged before study ([BlockSec](https://blocksec.com/blog/inside-ethereum-s-shadow-economy-new-research-unmasks-the-135-m-drainer-as-a-service-industry)), 17% of credential-phishing sites and 21% of apps previously reported, 21.2% of exfiltration servers flagged by any VirusTotal vendor ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-f2854-paper.pdf)), 7.5% of poisoning addresses flagged by Forta ([CCS 2024](https://par.nsf.gov/servlets/purl/10580433)), and 42 of 508 sweepers labelled by Wintermute ([Li et al.](https://arxiv.org/pdf/2610.41153)). Each study measures a different slice and time window, so they don't add up to one recall figure, but they agree that the shared lists hold a minority of what researchers find.

## ***Where It Is Now***

---

*As of December 20, 2026, the cross-wallet network is running, the Ethereum Foundation funds dedicated drainer work, losses to drainers are down sharply from 2024, and the open fronts are address poisoning after cheaper fees, sweepers and the governance of binding lists.*

- **SEAL Phishing Defense Network.** Founded October 2025 with MetaMask, WalletConnect, Backpack and Phantom; reports flow from anyone through attested reports, and WalletConnect says its Certified wallets warn on known scam sites, with SEAL supplying the domain database ([SEAL](https://radar.securityalliance.org/2025-10-phishing-defense-network/)). SEAL's weekly stats for November 18 to 24, 2026 list 76 incidents triaged, 1,835 phishing domains and 129 wallets collected, and 1,793 indicators published; they do not give time-to-block or false-positive figures ([SEAL](https://radar.securityalliance.org/seal-weekly-stats-18-24-nov-2026/)).
- **Funding.** Since February 9, 2026, the Ethereum Foundation sponsors a SEAL security engineer to track and neutralize drainers, testing whether "a small team of well-funded security engineers can keep pace with drainer development" ([SEAL](https://radar.securityalliance.org/protecting-ethereum-users-with-the-ef/)).
- **Losses.** ScamSniffer counted \$83.85 million lost to wallet drainers in 2025, down 83% from about \$494 million in 2024, across 106,000 victims; only 11 cases topped \$1 million, and Permit signatures (see [[Approval and Permit Phishing]]) were 38% of losses in those large cases ([Cointelegraph, Jan 3, 2026](https://cointelegraph.com/news/crypto-phishing-losses-fell-83-percent-2025-wallet-drainers)). SEAL credits its work and market cycles together, without separating them.
- **Wallets.** MetaMask's security alerts are on by default, simulate transactions on about 20 networks (including Ethereum, Base, Arbitrum, Optimism, Linea, Solana, Monad and Tron), fall back to known-address and pattern checks elsewhere, and route false-positive reports through an in-app form or support, with reviews that can take several business days ([MetaMask](https://support.metamask.com/configure/wallet/security-alerts)).
- **Explorers and [[Address Poisoning and Lookalike Addresses|poisoning]].** Fusaka (December 3, 2025) made dust transfers cheaper; in the next 90 days sub-cent USDT transfers rose 612% and USDC 473%. Etherscan now labels poisoning addresses, hides zero-value and spoofed transfers, highlights lookalikes and warns on copy ([Etherscan, Mar 9, 2026, updated Jun 21](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum)).
- **Sweepers.** SweeperHunter's dataset of 508 sweepers was published and sent to GoPlus and Chainabuse in November 2026 ([Li et al.](https://arxiv.org/pdf/2610.41153)); 603,487 accounts never changed their malicious delegation, so they stay dangerous to anyone who pays them.
- **API vendors.** GoPlus reports (in a report it commissioned) about 22.2 million daily Token Security API calls in H2 2025 and over 80 B2B subscribers including wallets and exchanges ([CoinDesk Research, sponsored](https://www.coindesk.com/research/goplus-security-h2-2025)).
- **Independent feeds.** PhishDestroy, an independent threat-intelligence feed, counted 10,202 newly detected phishing domains in November 2026, 36.4% of them offline at its last check, and an "average response" of 260 hours that it does not define ([PhishDestroy](https://phishdestroy.io/analytics/?year=2026&month=11)).

## ***Trade-offs & Open Problems***

---

*The open questions are about governance and measurement as much as detection: who may make a verdict binding, how a wrong verdict gets undone, how much a lookup should reveal, and how anyone can tell whether the lists are working.*

- **Speed vs review.** Human review keeps precision up but adds to $T_{\text{list}}$. Attested reports remove the reviewer for one class of evidence, at the cost of trusting SEAL's attestation server.
- **No shared protocol.** Each list has its own format, taxonomy and update path. A domain blocked by MetaMask may be open in another wallet; an address flagged by GoPlus may carry no Etherscan label. There is no equivalent of a CRL or CT log that all wallets read and can audit for omissions.
- **Recourse is uneven.** ChainPatrol promises disputes handled within minutes; MetaMask's alert reviews can take days; Etherscan states no removal process; a burned USDT balance has no appeal. The more binding the enforcement point, the more a false positive costs, so the governance should get stricter in step, and today it mostly doesn't.
- **Privacy of checks.** Per-transaction simulation sends what you are about to sign to a vendor. Hash-prefix designs like Safe Browsing's exist but nothing in the wallet lists reviewed here uses one for addresses or transactions.
- **Behaviour beats identity, but costs more.** Simulation and trace rules catch indicators nobody has reported, but simulation needs node access and the state can change between simulation and inclusion (see [[Transaction Simulation for Wallet Security]] for red-pill and spoofing attacks, and enforced previews that revert on mismatch); trace rules need full traces and miss variants outside their rules (ERC-20 sweeps, funding through an intermediary).
- **Short-lived indicators.** Poisoning lookalikes appear within minutes and often are used once. Lists cannot get ahead of them; only client-side checks at the moment of copying or sending can.
- **Censorship surface.** A sequencer or frontend that drops flagged transactions applies someone else's list to everyone. Forta Firewall's choice to delay rather than permanently block is one answer; whose list, and who can appeal, are not settled.
- **Measuring effect.** Losses fell 83% in 2025, but nobody has separated the effect of blocklists from fewer users and lower prices. Coverage studies each measure a different slice. A standard measurement (time from first victim to first warning across major wallets) doesn't exist.
- **Dead accounts and dormant code.** Sweepers that haven't fired and accounts that never revoked a malicious delegation sit outside any list that keys on observed attacks.

## ***Resources***

---

*Measurement papers first, then the producers' own documentation, then reporting.*

- [Li et al., Who Swept My ETH? Uncovering EIP-7702-Based Ether Redirection Attacks on Ethereum](https://arxiv.org/pdf/2610.41153) (arXiv, Nov 2, 2026; SweeperHunter rules and dataset)
- [Guan and Li, Characterizing Ethereum Address Poisoning Attack](https://par.nsf.gov/servlets/purl/10580433) (ACM CCS 2024; Poison-Hunter)
- [Chen et al., Dissecting Payload-based Transaction Phishing on Ethereum](https://www.ndss-symposium.org/wp-content/uploads/2025-311-paper.pdf) (NDSS 2025; PTXPHISH)
- [Jiang et al., CtPhishCapture: Uncovering Credential-Theft-Based Phishing Scams Targeting Cryptocurrency Wallets](https://www.ndss-symposium.org/wp-content/uploads/2026-f2854-paper.pdf) (NDSS 2026)
- [BlockSec, Inside Ethereum's shadow economy](https://blocksec.com/blog/inside-ethereum-s-shadow-economy-new-research-unmasks-the-135-m-drainer-as-a-service-industry) (Oct 21, 2025; summary of He et al.'s drainer-as-a-service paper)
- [SEAL, Phishing Defense Network](https://radar.securityalliance.org/2025-10-phishing-defense-network/) (Oct 21, 2025)
- [SEAL, Verifiable Phishing Reports](https://radar.securityalliance.org/2025-10-verifiable-phishing-reports/) (Oct 13, 2025)
- [SEAL, Drainers Vol. 1](https://radar.securityalliance.org/2025-10-drainers-vol-1/) (Oct 2025)
- [SEAL, Protecting Ethereum users with the EF](https://radar.securityalliance.org/protecting-ethereum-users-with-the-ef/) (Feb 9, 2026)
- [SEAL, Weekly stats Nov 18 to 24, 2026](https://radar.securityalliance.org/seal-weekly-stats-18-24-nov-2026/)
- [MetaMask, eth-phishing-detect](https://github.com/MetaMask/eth-phishing-detect)
- [MetaMask, MetaMask and ChainPatrol protect users with phishing warnings](https://metamask.com/news/metamask-chainpatrol-protect-users-with-phishing-warnings) (Oct 15, 2024)
- [MetaMask, Security alerts](https://support.metamask.com/configure/wallet/security-alerts)
- [Phantom, blocklist](https://github.com/phantom/blocklist)
- [GoPlus, Malicious address API response fields](https://docs.gopluslabs.io/reference/response-details-1)
- [CoinDesk Research, GoPlus Security H2 2025](https://www.coindesk.com/research/goplus-security-h2-2025) (commissioned by GoPlus)
- [Etherscan, Report/Flag Address](https://info.etherscan.com/report-address)
- [Etherscan, Address poisoning attacks are rising on Ethereum](https://info.etherscan.com/address-poisoning-attacks-are-rising-on-ethereum) (Mar 9, 2026; updated Jun 21, 2026)
- [Forta, labelled datasets](https://github.com/forta-network/labelled-datasets)
- [Forta, What is Forta Firewall](https://docs.forta.network/en/latest/what-is-forta-firewall/)
- [Google, Safe Browsing real-time mode](https://developers.google.com/safe-browsing/reference/Real.Time.Mode)
- [OFAC, Recent actions Mar 21, 2025](https://ofac.treasury.gov/recent-actions/20250321)
- [BlockSec, USDT blacklisting in 2025](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025) (Jan 30, 2026)
- [Cointelegraph, Wintermute's CrimeEnjoyor flags malicious Ethereum contracts](https://cointelegraph.com/news/wintermute-crimeenjoyor-flags-malicious-ethereum-contracts) (Jun 2, 2025)
- [Cointelegraph, Crypto phishing losses fell 83% in 2025](https://cointelegraph.com/news/crypto-phishing-losses-fell-83-percent-2025-wallet-drainers) (Jan 3, 2026; ScamSniffer figures)
- [Cointelegraph, Chainalysis launches free sanctions screening tools](https://cointelegraph.com/news/chainalysis-launches-free-sanctions-screening-tools/) (Mar 11, 2022)
- [The Block, Tornado Cash blocks sanctioned addresses from its frontend](https://www.theblock.co/post/142081/ethereum-mixer-tornado-cash-now-blocks-sanctioned-addresses) (Apr 15, 2022)
- [PhishDestroy, November 2026 phishing threat report](https://phishdestroy.io/analytics/?year=2026&month=11)

## ***Related Notes***

---

*The attack this monitoring grew up around, the data structures and propagation ideas it borrows, and the places where verdicts become binding.*

- [[EIP-7702 Delegation Phishing and Wallet Defenses]] — the sweeper attack in depth; this note is the detection-and-sharing side.
- [[Approval and Permit Phishing]] — the signature class behind most of the large drainer losses in 2025: allowances, permits, clear signing and revocation.
- [[Stablecoin Freezes and Issuer Blacklists]] — the issuer freeze in depth: USDT and USDC contracts, the freeze race, destroy and reissue, and US law.
- [[Address Poisoning and Lookalike Addresses]] — the lookalike-address attack in depth: grinding cost, economics, and wallet history checks.
- [[Transaction Simulation for Wallet Security]] — the per-transaction, behaviour-based check at signing time: red pills, simulation spoofing, enforced previews and what leaves the wallet.
- [[Account Abstraction and Smart Accounts]] and [[Bundler and Paymaster Markets]] — the account features that widen what one signature can do.
- [[Bloom and Range Filters]] and [[Probabilistic Sketches]] — compact local structures for private membership checks.
- [[Caching and Invalidation]] — TTLs on cached verdicts and staleness.
- [[Gossip and Membership]] — how fast information spreads through many independent nodes.
- [[Safe Configuration Rollout]] and [[Feature Flag Systems]] — a blocklist push is a global config change with the same blast-radius risks.
- [[Distributed Tracing and Sampling]] and [[Trace Analysis and Root Cause Localization]] — the other kind of trace, and pattern-finding across traces.
- [[Merkle Tree Certificates]] and [[Tamper-Evident Logs and Auditing]] — CT logs that crawlers mine for new phishing domains, and the auditable-log model shared lists lack.
- [[Shared Sequencers]] and [[Fair Ordering]] — who decides inclusion when screening happens at the sequencer.
- [[Fast Confirmation Rules]] — how quickly a transaction becomes irreversible.
- [[Optimistic Oracles and Challenge Windows]] — another design for contested verdicts with a dispute window.
- [[Cross-Chain Bridge Security]] — where stolen funds go next.
- [[Upgradeable Contracts and Admin Keys]] — the pointer, role and timelock changes worth alerting on, and why notice only helps if users can exit or someone can cancel.
- [[DAO Governance Attacks]] — hostile proposals and sudden vote purchases, public for days before they execute, so alerts only matter if someone can cancel.
- [[Human-Readable Names and Homoglyph Attacks]] — ENS typosquatting and dropcatching, where researchers ask for blocklists that cover names as well as addresses.
- [[Liquid Staking and Stake Concentration]] — the April 2026 rsETH case: a token whose supply outran its backing while its price feed said nothing.
- [[Peer Prediction and Truthful Reporting]] — paying contributors whose verdicts are hard to check.
- [[Verifier's Dilemma and Watcher Incentives]] — why watching for rare fraud is hard to fund, and tests that show a watcher is awake.
