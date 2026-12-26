---
aliases:
  - Stablecoin Freezes
  - Issuer Blacklists
  - USDT Blacklist
  - USDC Blacklist
  - Stablecoin Blacklisting
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - security
  - stablecoins
  - compliance
status: complete
sources:
  - https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025
  - https://blocksec.com/blog/destroyblackfunds-tether-mechanic-explained
  - https://rya-sge.github.io/access-denied/2025/07/06/tether-stablecoin-overview
  - https://www.github.com/circlefin/stablecoin-evm/blob/master/doc/tokendesign.md
  - https://www.github.com/circlefin/stablecoin-evm/blob/master/contracts/v2/FiatTokenV2_2.sol
  - https://www.circle.com/hubfs/Blog%20Posts/Circle%20Stablecoin%20Access%20Denial%20Policy_pdf.pdf
  - https://arxiv.org/html/2603.27739v1
  - https://cointelegraph.com/news/tether-blacklist-delay-allowed-78-million-usdt-move
  - https://blog.amlbot.com/stablecoin-freezes-2023-2025-a-data-backed-analysis-of-usdt-vs-usdc-by-amlbot/
  - https://www.elliptic.co/stablecoin-freeze.html
  - https://theblock.co/news/regulation/2026-12-14-tether-froze-3800-wallets-2026-7-2-billion-usdt-455309
  - https://cryptobriefing.com/tether-freezes-usdt-suspected-binance-hack/
  - https://theblock.co/post/403091/court-ordered-circle-freeze-traps-12-6-million-in-zama-cusdc-contract-amid-overnight-finance-suit
  - https://cryptoslate.com/circle-usdc-freeze-power-scrutiny-wallets-stolen-funds/
  - https://www.govinfo.gov/content/pkg/PLAW-119publ27/html/PLAW-119publ27.htm
  - https://www.law.cornell.edu/uscode/text/12/5907
  - https://www.govinfo.gov/content/pkg/FR-2026-04-10/html/2026-06963.htm
  - https://www.orrick.com/en/Insights/2026/04/FinCEN-and-OFAC-Propose-Rule-for-Payment-Stablecoin-Issuers-to-Implement-GENIUS-Act
  - https://www.theblock.co/news/regulation/2026-10-21-aba-occ-genius-rewards-rule-421470
  - https://occ.gov/news-issuances/news-releases/2026/nr-occ-2026-9.html
  - https://news.bloomberglaw.com/banking-law/stablecoin-platforms-face-a-genius-act-test-in-january-not-2028
created: 2026-12-20
updated: 2026-12-26
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Token Is a Ledger Inside a Contract|A Token Is a Ledger Inside a Contract]]
    - [[#Freeze, Remove, Destroy, Reissue|Freeze, Remove, Destroy, Reissue]]
    - [[#A Freeze Is Just Another Transaction|A Freeze Is Just Another Transaction]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#USDT and USDC Side by Side|USDT and USDC Side by Side]]
    - [[#Who Pulls the Trigger|Who Pulls the Trigger]]
    - [[#The Freeze Race|The Freeze Race]]
    - [[#From Gas Auctions to Paying Proposers|From Gas Auctions to Paying Proposers]]
    - [[#Destroy and Reissue|Destroy and Reissue]]
    - [[#Pooled Contracts and Collateral Damage|Pooled Contracts and Collateral Damage]]
    - [[#One Token, Many Chains|One Token, Many Chains]]
    - [[#The US Legal Frame in 2026|The US Legal Frame in 2026]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Fiat-backed stablecoins like USDT and USDC have a blacklist built into their token contracts, so the issuer can stop any address from moving its balance. It is the most binding blocklist on public chains, and it is enforced by an ordinary transaction that has to win a race against the target's own transactions.*

- **The mechanism.** The token contract keeps a map of blacklisted addresses and refuses to move their balances. Tether's USDT contract has `addBlackList`, `removeBlackList` and `destroyBlackFunds`, which burns a frozen balance; Circle's USDC contract has a `blacklister` role that blocks an address from sending and receiving ([BlockSec](https://blocksec.com/blog/destroyblackfunds-tether-mechanic-explained); [Circle token design](https://www.github.com/circlefin/stablecoin-evm/blob/master/doc/tokendesign.md)).
- **The scale.** In 2025 Tether blacklisted 4,163 addresses on Ethereum and Tron, froze about \$1.26 billion and destroyed about \$698 million ([BlockSec, Jan 30, 2026](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)). By its own count, Tether froze more than \$3.7 billion across more than 3,800 wallets in 2026 and \$7.2 billion across 10,100+ wallets all-time ([The Block, Dec 14, 2026](https://theblock.co/news/regulation/2026-12-14-tether-froze-3800-wallets-2026-7-2-billion-usdt-455309)). USDC freezes are far smaller: about \$109 million across 372 addresses in 2023 to 2025 ([AMLBot](https://blog.amlbot.com/stablecoin-freezes-2023-2025-a-data-backed-analysis-of-usdt-vs-usdc-by-amlbot/)).
- **The race.** On Tron and Ethereum a USDT freeze is a two-step multisig: one signer submits, a second confirms. The submission is public, and the gap has run to 44 minutes. About \$78 million moved inside such gaps from 2017 to May 2025 ([Cointelegraph on AMLBot, May 15, 2025](https://cointelegraph.com/news/tether-blacklist-delay-allowed-78-million-usdt-move)). Targets now pay block proposers directly to get their escape in first; a 2026 paper calls this sanction-evasion MEV ([Wu et al., arXiv 2603.27739](https://arxiv.org/html/2603.27739v1)).
- **The law.** The US GENIUS Act (signed July 18, 2025) requires permitted issuers, and foreign issuers whose coins are offered in the US, to have the technical ability to "seize, freeze, burn, or prevent the transfer" of their coins under lawful orders ([Pub. L. 119-27](https://www.govinfo.gov/content/pkg/PLAW-119publ27/html/PLAW-119publ27.htm)). Treasury's April 2026 proposal would make that reach secondary-market transfers through the issuer's contract ([Orrick](https://www.orrick.com/en/Insights/2026/04/FinCEN-and-OFAC-Propose-Rule-for-Payment-Stablecoin-Issuers-to-Implement-GENIUS-Act)).
- **Where it stands, December 20, 2026.** The biggest freeze race yet came on October 29, 2026, when about \$3.3 billion left two Binance hot wallets; Tether froze over 1.567 billion USDT and Circle about \$823 million USDC within roughly an hour, while about \$700 million moved before or beyond the freezes ([Crypto Briefing](https://cryptobriefing.com/tether-freezes-usdt-suspected-binance-hack/)). The GENIUS Act framework and the OCC's rule take effect January 18, 2027.

## ***The Problem***

---

*Public chains make transfers final, so the only undo button for stolen or sanctioned funds is an issuer who controls the token's contract. That button is powerful, centralised and slow enough to race, and its errors land on people who did nothing wrong.*

A transfer on a public chain is final once included ([[Fast Confirmation Rules]]). Nobody can reverse a theft, a scam payment or a sanctioned transfer. Native assets like ETH have no issuer, so nothing can be done once they move. A fiat-backed stablecoin is different: the issuer runs the token contract and can change who may move what.

That makes the issuer's blacklist the end of the line for the shared blocklists described in [[Onchain Threat Monitoring and Shared Blocklists]]. A phishing-domain list warns; a wallet alert asks the user to confirm; an issuer freeze stops the money, and the holder cannot override it. Every hard question about blocklists gets sharper here:

- **Speed.** Stolen funds are swapped out of USDT or USDC within minutes. A freeze that lands after the swap freezes an empty address.
- **Ordering.** The freeze is a transaction like any other. Whoever controls block ordering decides whether it lands before or after the target's escape.
- **Precision.** A blacklist acts on addresses, not people. Freezing a shared contract (a bridge, a pool, a privacy wrapper) freezes everyone in it.
- **Recourse.** Tether publishes no appeals process; a destroyed balance cannot be restored by the contract ([BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)).
- **Coverage.** Each chain has its own token contract, and swaps into assets without an issuer escape every blacklist ([Elliptic](https://www.elliptic.co/stablecoin-freeze.html)).

For a distributed-systems reader, the freeze is a two-phase operation run in public against an adversary who sees phase one, plus an access-control list with a single, centralised writer.

## ***Foundations***

---

*Three ideas carry the rest of the note: a token balance is just an entry in a contract's own table, a freeze has a small life cycle with one irreversible step, and the freeze competes with the target for block space.*

### A Token Is a Ledger Inside a Contract

An ERC-20 or TRC-20 token is not stored in wallets. The token contract keeps a table from address to balance and moves entries when someone calls `transfer`. Because the contract writes its own table, it can refuse a transfer for any reason its code checks. A blacklist is one extra check before the move:

$$
\text{transfer}(a \to b, v)\ \text{succeeds} \iff \neg\,\text{paused} \;\wedge\; \neg\,\text{BL}(a) \;\wedge\; \big(\neg\,\text{BL}(b)\ \text{for USDC}\big) \;\wedge\; \text{bal}(a) \ge v
$$

*Plain English:* the move happens only if the token isn't paused, the sender isn't blacklisted, the sender has enough, and (for USDC only) the recipient isn't blacklisted either.

*Worked example.* Address A is blacklisted on both tokens. B sends A 100 USDT: it succeeds, because Tether's Ethereum contract checks only the sender in `transfer` (`require(!isBlackListed[msg.sender])`) and the debited holder in `transferFrom` ([USDT contract overview](https://rya-sge.github.io/access-denied/2025/07/06/tether-stablecoin-overview)). B sends A 100 USDC: it reverts, because a blacklisted USDC address "will be unable to receive tokens" ([Circle](https://www.github.com/circlefin/stablecoin-evm/blob/master/doc/tokendesign.md)). A tries to send either token anywhere: both revert. So money can flow *into* a frozen USDT address and get stuck there, which matters for victims who send funds to an address after it was frozen. Since v2.2, USDC stores the blacklist flag in the top bit of each account's balance word (`1 << 255`), so one storage read answers both "how much" and "is it frozen", and setting a balance on a blacklisted account reverts ([FiatTokenV2_2.sol](https://www.github.com/circlefin/stablecoin-evm/blob/master/contracts/v2/FiatTokenV2_2.sol)).

The issuer also holds bigger levers. Both tokens can be paused as a whole, and both can be replaced: USDT through `deprecate`, which forwards transfers, approvals and balance lookups to a new contract, and USDC through a proxy whose `admin` can upgrade the logic ([USDT overview](https://rya-sge.github.io/access-denied/2025/07/06/tether-stablecoin-overview); [Circle](https://www.github.com/circlefin/stablecoin-evm/blob/master/doc/tokendesign.md)). An upgrade could add any power the current code lacks, so the code shows today's rules, not a ceiling. [[Upgradeable Contracts and Admin Keys]] compares the two mechanisms and what limits this kind of power.

### Freeze, Remove, Destroy, Reissue

A frozen balance can end up in one of three places: it stays frozen, it is released, or (for USDT) it is burned and the same amount is minted again for someone else.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Pending: multisig submits addBlackList (USDT)
    Pending --> Frozen: second signer confirms
    Active --> Frozen: blacklister calls blacklist (USDC)
    Frozen --> Active: removeBlackList / unBlacklist
    Frozen --> Destroyed: destroyBlackFunds (USDT only)
    Destroyed --> [*]: issuer mints and sends replacement
    note right of Pending
        Target can still move funds here
    end note
```

The difference between a **freeze** and a **seizure** is legal as well as technical. BlockSec describes Tether's freeze as a temporary hold that needs no court order, while seizure (burn and reissue) generally follows a court order, often civil forfeiture ([BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)). Removal happens: in 2025, 383 USDT addresses came off the list (150 of them frozen that same year), with a median of 18.2 days from freeze to removal and a longest wait of 278 days.

### A Freeze Is Just Another Transaction

The issuer has no special channel into the chain. Its `addBlackList` call enters the mempool, pays a fee and waits for a block producer like everyone else. The target's escape (a swap into ETH, a bridge transfer, a send to a fresh address) does the same. Whichever is ordered first wins. That puts stablecoin enforcement inside the same ordering market as MEV, covered in [[Fair Ordering]], [[Enshrined Proposer-Builder Separation]] and [[Based Preconfirmations and Proposer Lookahead]]. The paper behind this framing is titled for it: *Ordering Power is Sanctioning Power* ([Wu et al., Mar 29, 2026](https://arxiv.org/html/2603.27739v1)).

## ***How We Got Here***

---

*Freezing started as an occasional response to big thefts, became a routine compliance pipeline with sanctions lists wired in, and is now written into US law.*

| When | What changed | Source |
|---|---|---|
| Nov 28, 2017 | Earliest freeze in AMLBot's delay study; USDT blacklisting dates from Tether's first years | [Cointelegraph on AMLBot](https://cointelegraph.com/news/tether-blacklist-delay-allowed-78-million-usdt-move) |
| Aug 2021 | Tether freezes about \$33 million of USDT after the roughly \$600 million Poly Network theft | [Elliptic](https://www.elliptic.co/stablecoin-freeze.html) |
| Aug 2022 | OFAC designates Tornado Cash; Circle blacklists the related USDC addresses (designation lifted March 2025) | [Elliptic](https://www.elliptic.co/stablecoin-freeze.html) |
| Dec 2023 | Tether starts freezing OFAC SDN-listed addresses automatically, all 161 at once | [BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025) |
| May 15, 2025 | AMLBot reports about \$78 million moved during multisig freeze delays; Tether calls the "systemic loophole" framing misleading | [Cointelegraph](https://cointelegraph.com/news/tether-blacklist-delay-allowed-78-million-usdt-move) |
| Jul 18, 2025 | GENIUS Act signed: issuers must be able to comply with orders to seize, freeze, burn or block transfers | [Pub. L. 119-27](https://www.govinfo.gov/content/pkg/PLAW-119publ27/html/PLAW-119publ27.htm) |
| Jul 2025 | Peak USDT month: 1,158 addresses blacklisted, about three times any other 2025 month | [BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025) |
| Jan 30, 2026 | BlockSec's full-year 2025 USDT study (\$1.26B, 4,163 addresses) | [BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025) |
| Mar 29, 2026 | Sanction-evasion MEV paper: freezes as an ordering race, 2017 to 2025 data for USDT and USDC | [arXiv 2603.27739](https://arxiv.org/html/2603.27739v1) |
| Apr 2026 | FinCEN and OFAC propose AML and sanctions rules for issuers (published Apr 10); Circle's freeze record draws scrutiny | [Federal Register](https://www.govinfo.gov/content/pkg/FR-2026-04-10/html/2026-06963.htm); [CryptoSlate](https://cryptoslate.com/circle-usdc-freeze-power-scrutiny-wallets-stolen-funds/) |
| May 29–30, 2026 | A federal court order leads Circle to freeze Zama's whole cUSDC contract (\$12.6M) | [The Block](https://theblock.co/post/403091/court-ordered-circle-freeze-traps-12-6-million-in-zama-cusdc-contract-amid-overnight-finance-suit) |
| Oct 21, 2026 | OCC issues its final GENIUS Act rule, effective January 18, 2027 | [The Block](https://www.theblock.co/news/regulation/2026-10-21-aba-occ-genius-rewards-rule-421470) |
| Oct 29, 2026 | Binance hot-wallet outflows; Tether and Circle freeze about \$2.4B between them | [Crypto Briefing](https://cryptobriefing.com/tether-freezes-usdt-suspected-binance-hack/) |

## ***How It Works***

---

*The two big issuers built similar switches with different reach. What decides whether a freeze works is less the code than the timing, the ordering market, what else shares the frozen address and which chain the money sits on.*

### USDT and USDC Side by Side

| | USDT (Tether) | USDC (Circle) |
|---|---|---|
| Freeze call | `addBlackList(addr)`, owner only | `blacklist(addr)`, `blacklister` role |
| Who holds the key | Owner is a Tether multisig; one signer proposes, another confirms ([BlockSec](https://blocksec.com/blog/destroyblackfunds-tether-mechanic-explained)) | A dedicated role the `owner` can reassign ([Circle](https://www.github.com/circlefin/stablecoin-evm/blob/master/doc/tokendesign.md)) |
| Blocks sending | Yes | Yes |
| Blocks receiving | No (sender-only checks on Ethereum) | Yes, and minting to the address fails |
| Burn a frozen balance | `destroyBlackFunds`: zeroes the balance and cuts total supply | No such function in Circle's published design; AMLBot reports no burn-and-reissue for USDC |
| Unfreeze | `removeBlackList` | The `blacklister` removes the entry, which clears the flag bit |
| Whole-token stop | `pause` | `pause` (blacklist changes and upgrades still work while paused) |
| Replace the logic | `deprecate(newAddress)` forwards transfers, approvals and lookups (not `issue` or `redeem`) | Proxy `admin` calls `upgradeTo` |
| Stated triggers | Law-enforcement requests (900+ in three years, about 460 from US agencies), OFAC SDN list, proactive T3 FCU freezes ([BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)) | Security threats "in its sole discretion", legal orders from US or French authorities, urgent interim government requests ([Circle policy](https://www.circle.com/hubfs/Blog%20Posts/Circle%20Stablecoin%20Access%20Denial%20Policy_pdf.pdf)) |
| Volume 2023–2025 | \$3.29B, 7,268 addresses | \$109M, 372 addresses ([AMLBot](https://blog.amlbot.com/stablecoin-freezes-2023-2025-a-data-backed-analysis-of-usdt-vs-usdc-by-amlbot/)) |

Sources disagree on one row. Elliptic writes that both issuers have a burn or wipe capability ([Elliptic](https://www.elliptic.co/stablecoin-freeze.html)); Circle's token design document lists no function that burns another holder's balance, and AMLBot says USDC does not support burn and reissue. Since USDC is upgradeable, Circle could add one, which is how the GENIUS Act's "burn" requirement could be met.

### Who Pulls the Trigger

The pipeline behind a freeze is mostly offchain:

1. **A signal.** A law-enforcement request, a sanctions designation, a court order, or an issuer's own finding. Tether's T3 Financial Crime Unit freezes proactively and had frozen over \$300 million across 23 jurisdictions by BlockSec's count ([BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)).
2. **A decision.** Tether's cadence is continuous, with freezes most days; Circle's comes in batches tied to legal events, typically \$1 to \$5 million in an active month ([AMLBot](https://blog.amlbot.com/stablecoin-freezes-2023-2025-a-data-backed-analysis-of-usdt-vs-usdc-by-amlbot/)).
3. **An onchain write.** The freeze transaction, which may take one or two signatures.
4. **Afterwards.** Removal on formal confirmation that an order is lifted (Circle states this rule), or burn and reissue to victims or agencies (Tether). US persons must report blocked property to OFAC within ten business days ([Federal Register](https://www.govinfo.gov/content/pkg/FR-2026-04-10/html/2026-06963.htm)).

Most freezes have no public sanctions designation behind them. Of the freeze events Wu et al. studied, over 94% had no matching OFAC designation ([arXiv 2603.27739](https://arxiv.org/html/2603.27739v1)), so outsiders usually cannot tell why an address was frozen.

### The Freeze Race

On Tron, and per AMLBot on Ethereum too, a USDT freeze is two multisig transactions. The first submits a pending `addBlackList` call, which anyone watching the multisig can see. The second confirms it and emits `AddedBlackList`. Only then does the freeze bite ([Cointelegraph on AMLBot](https://cointelegraph.com/news/tether-blacklist-delay-allowed-78-million-usdt-move)).

```mermaid
sequenceDiagram
    participant S1 as Tether signer 1
    participant MS as Owner multisig
    participant T as Target address
    participant B as Watcher bot (target's)
    participant S2 as Tether signer 2
    S1->>MS: submit addBlackList(T)
    MS-->>B: pending call is public
    B->>T: sign transfer to fresh address or swap
    T->>T: funds leave before confirmation
    S2->>MS: confirm
    MS->>MS: AddedBlackList(T) on an emptied address
```

AMLBot's example: a Tron address submitted at 11:10:12 UTC and enforced at 11:54:51 UTC, a 44-minute gap. Across November 2017 to May 12, 2025, about \$49.6 million left Tron addresses and \$28.5 million left Ethereum addresses inside such windows, about \$78.1 million in all; 170 of 3,480 Tron wallets (4.88%) used the gap. Tether answered that the delay comes from multisig governance, which stops any single person freezing funds, and called it "a trade-off for responsible responsiveness" ([Cointelegraph](https://cointelegraph.com/news/tether-blacklist-delay-allowed-78-million-usdt-move)).

The window is only part of the problem. Many targets move long before anyone submits:

- 33.7% of addresses Tether blacklisted in 2025 held exactly zero when frozen, and 7.4% held under \$100 ([BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)).
- In a separate BlockSec sample of 151 addresses (June 13–30, 2025), 54% had already moved most of their funds.
- Wu et al.'s Ethereum-only set (November 2017 to August 2025) counts 7.3% of USDT and 18.7% of USDC addresses at zero balance when the freeze took effect ([arXiv 2603.27739](https://arxiv.org/html/2603.27739v1)). The figures differ from BlockSec's because the windows, chains and address sets differ.

A simple way to see how much a freeze can recover:

$$
R \;=\; \text{bal}\big(T,\ t_{\text{confirm}}\big), \qquad W \;=\; t_{\text{confirm}} - t_{\text{visible}}
$$

*Plain English:* the issuer recovers whatever is still in the address at the moment the freeze is confirmed, not when it was decided. $W$ is how long the target can see the freeze coming. Lowering $R$ to zero takes the target one transaction inside $W$.

*Worked example (illustrative numbers).* An address holds 2,000,000 USDT on Tron. Signer 1 submits at 14:00:00. The target's bot sees it and sends a swap at 14:00:05 that lands at 14:00:09. Signer 2 confirms at 14:30:00. $W$ = 30 minutes, the swap needed under 10 seconds, and $R$ = 0. If the two signatures were one transaction, or the submission were private, $W$ would shrink to the time the freeze waits in a block builder's hands, and the race would turn on ordering rather than on watching a multisig. The same lesson shows up in [[Distributed Transactions]]: a two-phase operation leaks intent between its phases, so an adversary who can act on that leak needs either atomicity or secrecy.

### From Gas Auctions to Paying Proposers

Wu et al. trace how the race escalated on Ethereum ([arXiv 2603.27739](https://arxiv.org/html/2603.27739v1)):

| Stage | What they observed |
|---|---|
| Issuer mistakes | 8 USDT freeze transactions reverted out of gas |
| Public gas auctions | Targets outbid the freeze's fee in the public mempool |
| [[Private Order Flow and Protected Transactions|Private order flow]] | Escapes sent through private channels so watchers and the issuer cannot react (116 USDT instances from November 2022); issuers went private too (74 USDT submissions in 2025, USDC from December 2024) |
| Direct proposer payments | 122 cases of targets sending ETH straight to block fee recipients, outside the fee mechanism |

In one case the freeze sat in the mempool about 22 minutes before the evasive outflow, then was confirmed about 2.8 hours later. Their tightest "race" regime (outflow within 242 seconds of the freeze) had only nine USDT episodes, but median outflows there were roughly 50 times larger than in slower regimes. Their game-theory model predicts that a compliant issuer cannot stay out of the ordering market, that evasion concentrates in specialist operators, and that proposer rents grow as penalties rise. They call all figures lower bounds, since private flow and offchain side payments are only partly visible.

The fix lives where [[Fair Ordering]] and [[Enshrined Proposer-Builder Separation]] work: who orders transactions, and what they may be paid for. A freeze sent privately to builders hides intent but trusts those builders; [[Rollup Escape Hatches and Forced Inclusion|forced inclusion]] and inclusion lists guarantee inclusion but not position.

### Destroy and Reissue

When an order calls for funds to go back to victims or to an agency, Tether doesn't move the frozen tokens. It burns them and mints new ones:

1. `destroyBlackFunds(T)` requires T to be blacklisted, zeroes its balance, subtracts it from total supply and emits `DestroyedBlackFunds(T, d)`.
2. `issue(d)` mints $d$ to the owner and raises total supply.
3. The owner transfers $d$ to the approved recipient.

([BlockSec](https://blocksec.com/blog/destroyblackfunds-tether-mechanic-explained))

$$
\Delta S \;=\; -d + d \;=\; 0, \qquad \text{bal}(T)\ \to\ 0,\quad \text{bal}(\text{recipient})\ \to\ \text{bal}(\text{recipient}) + d
$$

*Plain English:* total supply ends where it started; the value has moved from the frozen address to the recipient without the frozen key ever signing.

*Worked example (illustrative).* A frozen address holds 5,000,000 USDT and total supply is 100,000,000,000. Destroy drops supply to 99,995,000,000; issue raises it back to 100,000,000,000; the transfer credits the victim's exchange address. Onchain, an observer sees three events from the owner and none from the frozen key. There is no `undoDestroy`, so a mistake here can only be fixed by another issuance. In 2025 Tether destroyed about \$698 million, roughly 55% of what it froze, with destruction lagging freezes (179 destroy events in August after July's freeze wave) ([BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025)).

### Pooled Contracts and Collateral Damage

A blacklist entry is an address, and many addresses hold other people's money: bridges, lending pools, exchange hot wallets, and wrapper contracts. Freezing one freezes every user behind it.

- **Zama cUSDC, May 2026.** On an ex parte motion in a dispute over Overnight Finance funds, Judge P. Casey Pitts of the Northern District of California issued an order on May 29; Circle blacklisted Zama's confidential-USDC wrapper contract at 1:08 a.m. UTC on May 30, locking 12,606,386 USDC. Zama's CEO said over 99% came from the disputed depositor, but the freeze locked every holder, and Zama said it got no warning. Zama paused its cUSDC, cUSDT and cWETH contracts ([The Block, May 30, 2026](https://theblock.co/post/403091/court-ordered-circle-freeze-traps-12-6-million-in-zama-cusdc-contract-amid-overnight-finance-suit)).
- **Sixteen business wallets, reported April 2026.** In a sealed US civil matter, Circle froze 16 operational wallets that investigator ZachXBT said belonged to exchanges, casinos and forex services with no apparent link; at least one (Goated.com) was later unfrozen ([CryptoSlate, Apr 5, 2026](https://cryptoslate.com/circle-usdc-freeze-power-scrutiny-wallets-stolen-funds/)).

Exchange-held balances work differently: the issuer freezes onchain addresses, while an exchange freezes its own customers' accounts under its own legal process ([Elliptic](https://www.elliptic.co/stablecoin-freeze.html)).

### One Token, Many Chains

USDT and USDC run as separate contracts on many chains, so an issuer has to blacklist the address on each chain where the target holds tokens ([Elliptic](https://www.elliptic.co/stablecoin-freeze.html)). The chains behave differently:

| | Tron (TRC-20) | Ethereum (ERC-20) |
|---|---|---|
| USDT addresses blacklisted, 2025 | 3,506 (84.2%) | 657 (15.8%) |
| USDT frozen, 2025 | \$853.08M | \$402.97M |
| Average frozen balance | about \$243K | about \$613K |
| Five largest 2025 freezes | none | all five (largest \$50.25M, Jan 16) |

([BlockSec](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025))

Destruction is mostly a Tron activity, typically 85–97% of a week's destroy events ([BlockSec](https://blocksec.com/blog/destroyblackfunds-tether-mechanic-explained)). USDC freezes are almost all on Ethereum, with almost no Tron cases in AMLBot's data. Any bridge or swap that turns a frozen-able token into ETH, BTC or a token without an issuer ends the issuer's reach; the paths those funds take are the subject of [[Intent-Based Interop and Solvers]] and the laundering patterns in [[Address Poisoning and Lookalike Addresses]].

### The US Legal Frame in 2026

*This section describes the texts as their sources state them, as of December 20, 2026; it is not legal advice.*

- **GENIUS Act, Pub. L. 119-27 (July 18, 2025).** Defines a "lawful order" as one that "requires a person to seize, freeze, burn, or prevent the transfer of payment stablecoins issued by the person" (Sec. 2(16)). A permitted issuer needs "technical capabilities, policies, and procedures to block, freeze, and reject specific or impermissible transactions" (Sec. 4(a)(5)(A)(iv)) and may issue only if it "has the technological capability to comply, and will comply, with the terms of any lawful order" (Sec. 4(a)(6)(B)). Treasury is to coordinate with the issuer before blocking transactions "to the best of the Secretary's ability" but need not notify it ([govinfo](https://www.govinfo.gov/content/pkg/PLAW-119publ27/html/PLAW-119publ27.htm)).
- **Foreign issuers, Sec. 8 (12 U.S.C. 5907).** A US digital asset service provider may not offer a foreign issuer's stablecoin unless the issuer can and does comply with lawful orders. Treasury may designate a foreign issuer noncompliant; if it doesn't comply within 30 days, Treasury publishes the determination and prohibits service providers from facilitating secondary trading, with civil penalties up to \$100,000 per violation per day for providers and \$1,000,000 for the issuer; the designation is reviewable in the D.C. Circuit ([Cornell LII](https://www.law.cornell.edu/uscode/text/12/5907)). This is the clause most relevant to Tether's offshore USDT.
- **FinCEN and OFAC proposed rule (Apr 10, 2026; comments closed Jun 9).** Would require the block-freeze-reject capability and lawful-order compliance to cover secondary-market transfers, where the issuer is involved only "via a smart contract"; an issuer "is deemed to control stablecoins it issues that are transferred via its smart contract" ([Orrick, Apr 30, 2026](https://www.orrick.com/en/Insights/2026/04/FinCEN-and-OFAC-Propose-Rule-for-Payment-Stablecoin-Issuers-to-Implement-GENIUS-Act)). It would not require issuers to monitor secondary-market activity for their AML programs. A lawful order must be final, issued by a court or authorised federal agency, and name the coins or accounts "with reasonable particularity" ([Federal Register](https://www.govinfo.gov/content/pkg/FR-2026-04-10/html/2026-06963.htm)).
- **Dates.** The OCC's final rule (Oct 21, 2026) takes effect January 18, 2027 ([The Block](https://www.theblock.co/news/regulation/2026-10-21-aba-occ-genius-rewards-rule-421470)); its February 2026 proposal had left BSA, AML and OFAC sanctions rules to a separate rulemaking with Treasury ([OCC, Feb 25, 2026](https://occ.gov/news-issuances/news-releases/2026/nr-occ-2026-9.html)). Commentary names the same date as the Act's effective date, when service providers would need a documented basis that foreign issuers can comply with lawful orders; the general ban on coins from non-permitted issuers starts July 18, 2028 ([Bloomberg Law opinion, Nov 27, 2026](https://news.bloomberglaw.com/banking-law/stablecoin-platforms-face-a-genius-act-test-in-january-not-2028)).

In systems terms, the law turns a freeze function from a product choice into a required interface, and the proposed rule makes the token contract itself the enforcement point for transfers between strangers.

## ***Where It Is Now***

---

*As of December 20, 2026, freezes are bigger and faster than ever, the largest single response came in a matter of an hour, and the US rules that require the capability are a month from taking effect.*

- **Tether's 2026 numbers (its own, Dec 14, 2026).** More than 3,800 wallets frozen in 2026 (2,140+ with US authorities) and over \$3.7 billion, including about \$1.7 billion tied to the Binance incident and nearly \$550 million linked to Iran. All-time: 10,100+ wallets, over \$7.2 billion frozen, about \$1.2 billion returned to victims and agencies, cooperation with 375+ agencies in 76 countries ([The Block](https://theblock.co/news/regulation/2026-12-14-tether-froze-3800-wallets-2026-7-2-billion-usdt-455309)). The Block notes the release mostly recaps earlier actions.
- **Binance, October 29, 2026.** Roughly \$3.3 billion left two Binance hot wallets on Ethereum between 20:24 and 21:04 UTC. Tether froze about \$971 million at first and over 1.567 billion USDT in total; Circle froze about \$823 million USDC; the freezes reportedly landed within about an hour of detection; about \$700 million in USDT and ETH moved before the blacklisting or out of its reach. Binance had not confirmed a breach when Crypto Briefing reported ([Crypto Briefing, Oct 29, 2026](https://cryptobriefing.com/tether-freezes-usdt-suspected-binance-hack/)). Tether's December recap calls it a \$6.3 billion hack, a larger figure than the outflows first reported ([The Block](https://theblock.co/news/regulation/2026-12-14-tether-froze-3800-wallets-2026-7-2-billion-usdt-455309)).
- **Circle under scrutiny.** ZachXBT's "Circle Files" allege Circle was too slow in 15 cases involving more than \$420 million since 2022, including an exploit of Drift in which over \$280 million of USDC moved in 100+ transactions over about six hours; these are allegations ([CryptoSlate](https://cryptoslate.com/circle-usdc-freeze-power-scrutiny-wallets-stolen-funds/)). Circle's policy commits it to "regularly report publicly" the amount of access-denied tokens ([Circle policy](https://www.circle.com/hubfs/Blog%20Posts/Circle%20Stablecoin%20Access%20Denial%20Policy_pdf.pdf)).
- **Rules.** OCC final rule effective January 18, 2027. The FinCEN/OFAC AML and sanctions rule was still a proposal in the sources read for this note.
- **Research.** The sanction-evasion MEV paper (March 2026) is the first systematic look at freezes as an ordering problem; BlockSec and AMLBot (both vendors) publish the main dashboards and yearly studies.

## ***Trade-offs & Open Problems***

---

*Every lever that makes a freeze more effective makes it more dangerous when it's wrong, and the ordering market decides more than either issuers or regulators would like.*

- **Speed versus safeguards.** A multisig stops one insider freezing funds, but its public first step warns the target. A single-key, single-transaction freeze closes the window but concentrates power. Private submission hides intent but trusts block builders.
- **Ordering is the real enforcement point.** If targets can pay proposers to go first, the issuer must bid too, and proposer rents grow with penalties ([arXiv 2603.27739](https://arxiv.org/html/2603.27739v1)). Neutral ordering ([[Fair Ordering]]) and censorship resistance cut both ways: they protect users from censorship and protect launderers from freezes.
- **Addresses are not people.** Pooled contracts mean collateral damage (Zama), and business wallets can be swept up in sealed cases (the 16 wallets). Precision would need per-user accounting inside shared contracts, which the token can't see.
- **Recourse is thin.** Tether publishes no appeals process; Circle releases on formal confirmation an order is lifted; burned USDT cannot be unburned. The most binding blocklist has the least visible error correction, the same pattern noted in [[Onchain Threat Monitoring and Shared Blocklists]].
- **Transparency.** Over 94% of freezes in Wu et al.'s data had no public designation behind them, and many are court-sealed. Outsiders can see that an address is frozen, never why.
- **Coverage gaps.** Each chain is a separate contract, swaps into ETH or assets without an issuer end the reach, and USDT still accepts deposits into frozen addresses on Ethereum.
- **Upgrade power.** Both tokens can be upgraded or redirected by their admins, so code audits describe current behaviour only. The GENIUS "burn" requirement could push issuers like Circle to add powers they don't have today.
- **Open questions.** How the final FinCEN/OFAC rule treats secondary-market freezes; whether Treasury will designate any foreign issuer noncompliant; whether issuers move to atomic, privately submitted freezes; and how pooled-contract designers (bridges, wrappers, privacy pools) should isolate a single depositor's funds from a whole-contract freeze.

## ***Resources***

---

*Primary code and legal texts first, then measurement studies, then reporting on specific incidents.*

- [Circle, stablecoin-evm token design](https://www.github.com/circlefin/stablecoin-evm/blob/master/doc/tokendesign.md) (roles, blacklisting, pause, proxy upgrades) and [FiatTokenV2_2.sol](https://www.github.com/circlefin/stablecoin-evm/blob/master/contracts/v2/FiatTokenV2_2.sol) (blacklist bit in the balance word)
- [Circle Stablecoin Access Denial Policy](https://www.circle.com/hubfs/Blog%20Posts/Circle%20Stablecoin%20Access%20Denial%20Policy_pdf.pdf) (undated PDF)
- [BlockSec, destroyBlackFunds: Tether's mechanic explained](https://blocksec.com/blog/destroyblackfunds-tether-mechanic-explained) (Jul 26, 2026; contract code)
- [rya-sge, Tether USDT smart contract overview](https://rya-sge.github.io/access-denied/2025/07/06/tether-stablecoin-overview) (Jul 6, 2025; transfer checks, deprecate)
- [GENIUS Act, Pub. L. 119-27](https://www.govinfo.gov/content/pkg/PLAW-119publ27/html/PLAW-119publ27.htm) (Jul 18, 2025) and [12 U.S.C. 5907](https://www.law.cornell.edu/uscode/text/12/5907) (Sec. 8, foreign issuers)
- [FinCEN and OFAC, proposed rule for permitted payment stablecoin issuers](https://www.govinfo.gov/content/pkg/FR-2026-04-10/html/2026-06963.htm) (91 FR 18582, Apr 10, 2026) and [Orrick's summary](https://www.orrick.com/en/Insights/2026/04/FinCEN-and-OFAC-Propose-Rule-for-Payment-Stablecoin-Issuers-to-Implement-GENIUS-Act) (Apr 30, 2026)
- [Wu et al., Ordering Power is Sanctioning Power: Sanction Evasion-MEV and the Limits of On-Chain Enforcement](https://arxiv.org/html/2603.27739v1) (arXiv, Mar 29, 2026)
- [BlockSec, USDT blacklisting in 2025: \$1.26B frozen on Ethereum and Tron](https://blocksec.com/blog/1-26-billion-frozen-usdt-blacklisting-on-ethereum-and-tron-in-2025) (Jan 30, 2026; vendor)
- [AMLBot, Stablecoin freezes 2023–2025: USDT vs USDC](https://blog.amlbot.com/stablecoin-freezes-2023-2025-a-data-backed-analysis-of-usdt-vs-usdc-by-amlbot/) (Dec 5, 2025; vendor)
- [Cointelegraph, Tether blacklist delay allowed \$78 million USDT to move](https://cointelegraph.com/news/tether-blacklist-delay-allowed-78-million-usdt-move) (May 15, 2025; AMLBot report and Tether's response)
- [Elliptic, How stablecoin issuers freeze illicit funds](https://www.elliptic.co/stablecoin-freeze.html) (undated, after Sep 2026)
- [The Block, Tether froze more than 3,800 wallets in 2026](https://theblock.co/news/regulation/2026-12-14-tether-froze-3800-wallets-2026-7-2-billion-usdt-455309) (Dec 14, 2026)
- [Crypto Briefing, Tether freezes over \$1.567 billion in USDT tied to suspected Binance hack](https://cryptobriefing.com/tether-freezes-usdt-suspected-binance-hack/) (Oct 29, 2026)
- [The Block, Court-ordered Circle freeze traps \$12.6 million in Zama cUSDC contract](https://theblock.co/post/403091/court-ordered-circle-freeze-traps-12-6-million-in-zama-cusdc-contract-amid-overnight-finance-suit) (May 30, 2026)
- [CryptoSlate, Circle's USDC freeze powers face fresh scrutiny](https://cryptoslate.com/circle-usdc-freeze-power-scrutiny-wallets-stolen-funds/) (Apr 5, 2026)
- [The Block, OCC final rule implementing the GENIUS Act](https://www.theblock.co/news/regulation/2026-10-21-aba-occ-genius-rewards-rule-421470) (Oct 21, 2026) and [OCC news release 2026-9](https://occ.gov/news-issuances/news-releases/2026/nr-occ-2026-9.html) (Feb 25, 2026 proposal)
- [Bloomberg Law, Stablecoin platforms face a GENIUS Act test in January, not 2028](https://news.bloomberglaw.com/banking-law/stablecoin-platforms-face-a-genius-act-test-in-january-not-2028) (Nov 27, 2026; opinion by Dmitri Mihhailov)

## ***Related Notes***

---

*The blocklists that feed issuer freezes, the ordering market that decides the race, and the attacks whose proceeds get frozen.*

- [[Onchain Threat Monitoring and Shared Blocklists]] — the wider pipeline of shared verdicts; issuer freezes are its most binding enforcement point.
- [[Address Poisoning and Lookalike Addresses]] — attackers swap stolen USDT out within minutes to beat a freeze.
- [[Approval and Permit Phishing]] — one common way stablecoins are stolen: a signed permission rather than a stolen key.
- [[EIP-7702 Delegation Phishing and Wallet Defenses]] — another large source of stolen stablecoins.
- [[Fair Ordering]] — who decides transaction order, and therefore who wins a freeze race.
- [[Enshrined Proposer-Builder Separation]] — the builder and proposer roles that targets now pay to go first.
- [[Based Preconfirmations and Proposer Lookahead]] — knowing the next proposers in advance, which also helps anyone buying ordering.
- [[Rollup Escape Hatches and Forced Inclusion]] — guarantees of inclusion that say nothing about position, and the chain-level freezes Arbitrum's Security Council sent through the same inbox in 2026.
- [[Distributed Transactions]] — why a two-phase operation leaks intent between its phases.
- [[Intent-Based Interop and Solvers]] — cross-chain routes that move value out of an issuer's reach.
- [[Account Abstraction and Smart Accounts]] — smart accounts and paymasters that hold and spend stablecoins.
- [[Fast Confirmation Rules]] — how quickly a transfer, or a freeze, becomes final.
- [[Transaction Simulation for Wallet Security]] — pre-sign checks that could warn before sending to a frozen address.
- [[Upgradeable Contracts and Admin Keys]] — how USDT and USDC can be replaced, and what timelocks and audits do about upgrade power.
- [[Private Order Flow and Protected Transactions]] — the protect RPCs and private channels both issuers and evaders use, what they hide and whom they trust.
