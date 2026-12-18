---
aliases:
  - Galileo SAS
  - Signal Authentication Service
  - GNSS Signal Authentication
  - Ranging Authentication
  - Chimera
  - Spreading Code Authentication
tags:
  - distributed-systems
  - frontier
  - cryptography
  - broadcast
  - gnss
  - time
  - security
status: complete
sources:
  - https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf
  - https://www.euspa.europa.eu/newsroom-events/news/galileo-signal-authentication-service-underway
  - https://www.mdpi.com/2673-4591/126/1/40
  - https://gssc.esa.int/navipedia/index.php?title=Galileo_Signal_Authentication_Service
  - https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo-service-notice-21-v1.0.pdf
  - https://ion-ch.ch/wp/wp-content/uploads/2025/12/Weber_AHORN2025_Galileo-Authentication-Services.pdf
  - https://arxiv.org/pdf/2609.15824
  - https://www.esa.int/Applications/Satellite_navigation/Galileo/Galileo_s_first_civil_authenticated_position_fix_under_spoofing_conditions
  - https://www.electronicsforu.com/news/galileo-beats-fake-gps-signals-in-first-live-test
  - https://arxiv.org/pdf/2608.01901
  - https://arxiv.org/html/2510.02196v2
  - https://insidegnss.com/new-chimera-signal-enhancement-could-spoof-proof-gps-receivers
  - https://www.gps.gov/governance/advisory/meetings/2021-12/scott.pdf
  - https://www.ietf.org/ietf-ftp/internet-drafts/draft-cole-cose-encoded-gnss-chimera-marker-keys-00.html
  - https://navi.ion.org/content/navi/70/4/navi.616.full.pdf
  - https://insidegnss.com/?p=195555
  - https://arxiv.org/pdf/2204.11641
  - https://arxiv.org/pdf/2010.12502
  - https://arxiv.org/html/2502.03868v2
  - https://www.arxiv.org/pdf/2602.05517
  - https://arxiv.org/html/2501.09246v1
  - https://qzss.go.jp/en/overview/services/sv14_sas.html
  - https://www.euspa.europa.eu/sites/default/files/2024-03/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf
  - https://www.xonaspace.com/pulsar
created: 2026-12-13
updated: 2026-12-18
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#How a GNSS Receiver Measures Range|How a GNSS Receiver Measures Range]]
    - [[#Data Authentication vs Signal Authentication|Data Authentication vs Signal Authentication]]
    - [[#The Attacker Ladder|The Attacker Ladder]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Galileo SAS: Record Now, Verify Later|Galileo SAS: Record Now, Verify Later]]
    - [[#The Key Path From OSNMA to E6-C|The Key Path From OSNMA to E6-C]]
    - [[#How Much Signal Is Enough|How Much Signal Is Enough]]
    - [[#GPS Chimera: Markers in the L1C Pilot|GPS Chimera: Markers in the L1C Pilot]]
    - [[#What Signal Authentication Cannot See: Delay|What Signal Authentication Cannot See: Delay]]
    - [[#Detecting Replay and SCER|Detecting Replay and SCER]]
    - [[#The Options Side by Side|The Options Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Signal-level authentication proves that a satellite's ranging signal is real, not just that its navigation message is. It does this by making part of the spreading code unpredictable until after it has been broadcast, then letting the receiver check a recording against the code once its key is published: the same delayed-disclosure trick as TESLA, applied to radio chips instead of message bits.*

- **The gap it fills:** Galileo's OSNMA (in service since 24 July 2025) authenticates the navigation *data*. A spoofer can still fake the *ranges* by re-transmitting real data with forged timing, or push receivers onto satellites that carry no authentication ([Wang et al., 2025](https://arxiv.org/html/2501.09246v1), [Angulo Cosín et al., 2026](https://www.arxiv.org/pdf/2602.05517)). Position comes from signal arrival times, so the signal itself needs protecting.
- **Galileo SAS:** the E6-C pilot's spreading code is encrypted. The receiver downloads **re-encrypted code sequences (RECS)** ahead of time, records a short E6-C snapshot, and once the next OSNMA TESLA key is broadcast it decrypts the RECS into the real code and correlates. A correlation peak means an authentic range. One authentication every 30 s, a few seconds to tens of seconds late ([Fernandez-Hernandez et al., 2026](https://www.mdpi.com/2673-4591/126/1/40), [EUSPA, Feb 2026](https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf)).
- **GPS Chimera:** an AFRL design that punctures the L1C pilot with encrypted **markers** whose keys are released later, over the navigation message (minutes) or out of band (1.5 s or 6 s). It flies as an experiment on NTS-3, launched August 2025 ([Inside GNSS](https://insidegnss.com/?p=195555), [IETF draft, Aug 2026](https://www.ietf.org/ietf-ftp/internet-drafts/draft-cole-cose-encoded-gnss-chimera-marker-keys-00.html)).
- **The limit:** an authentic but *delayed* signal still verifies. Meaconing (record and rebroadcast) and SCER (estimate the secret chips on the fly and replay them) defeat cryptography alone; catching them needs a trustworthy local clock, signal-quality monitors or antenna arrays ([Motallebighomi et al., 2022](https://arxiv.org/pdf/2204.11641), [Anderson, 2025](https://arxiv.org/html/2510.02196v2)).
- **As of December 13, 2026:** Galileo's first civil authenticated position fix under spoofing came on 16 September 2026 with five satellites at Jammertest in Norway; EUSPA plans validation and accreditation before declaring SAS in 2027 ([ESA](https://www.esa.int/Applications/Satellite_navigation/Galileo/Galileo_s_first_civil_authenticated_position_fix_under_spoofing_conditions)).

## ***The Problem***

---

*Every GNSS user trusts a broadcast nobody can answer back to. The receiver turns signal arrival times into a position and a time, so anyone who can control what arrives when can move the receiver or its clock, even if every bit of data on the signal is authentic.*

GNSS is the root of most timekeeping in [[Securing Time|computing infrastructure]] and the position source for aircraft, ships, trucks and phones. Its signals arrive far below the noise floor, so they are easy to replace. Three things an attacker can change, and what protects each today:

| What the attacker changes | Effect on the receiver | Protected by |
|---|---|---|
| Navigation data (ephemeris, clock corrections, time) | Wrong satellite positions, wrong time | Navigation message authentication: OSNMA, QZSS's signature service |
| Which satellites are visible | Receiver uses only satellites the attacker chose | Nothing cryptographic if only some satellites authenticate ([SpAmming](https://www.arxiv.org/pdf/2602.05517)) |
| When each signal arrives (the ranging code's timing) | Wrong pseudoranges, so wrong position and time | **Signal-level authentication**, plus delay detection |

The third row is the one this note is about. A position fix needs pseudoranges, and pseudoranges come from the timing of the spreading code, not from the data. [Motallebighomi et al.](https://arxiv.org/pdf/2204.11641) built a relay that records authentic signals and shifts each satellite's signal by a chosen delay; for under $1,500 of software radio hardware, it moved a u-blox M8N and GNSS-SDR up to about 4,000 km without touching a single data bit, so message authentication passed throughout.

This is a distributed systems problem in disguise. A satellite is a sender with no back channel, a receiver is a node that must decide alone whether to trust what it heard, and the only cheap source of asymmetry between the real sender and a forger is *time*. That is the same structure as [[Broadcast Authentication and Delayed Key Disclosure|TESLA]], and the same circular dependency on clocks that runs through [[Securing Time]].

## ***Foundations***

---

*Three ideas carry the rest of the note: pseudoranges come from code timing, data authentication says nothing about code timing, and attackers come in a ladder from cheap replay to expensive chip-by-chip estimation.*

### How a GNSS Receiver Measures Range

Each satellite modulates its carrier with a known pseudorandom **spreading code**: a sequence of ±1 **chips** that repeats (Galileo's E6-C code has 5,115 chips, the length used in [Anderson's analysis](https://arxiv.org/html/2510.02196v2)). The receiver correlates the incoming signal with a local copy of the code and slides the copy until the correlation peaks. The slide that maximizes correlation gives the signal's transmit time; with the receive time, that gives a **pseudorange**:

$$\rho_i = c\,(t_{rx} - t_{tx,i}) = \lVert \mathbf{x} - \mathbf{s}_i \rVert + c\,b + \varepsilon_i$$

*Plain English:* the measured range to satellite $i$ is the true distance from the receiver at $\mathbf{x}$ to the satellite at $\mathbf{s}_i$, plus the speed of light times the receiver's clock bias $b$, plus noise. Four satellites give four equations for the three position coordinates and $b$. *Worked example:* a receiver with a clock 1 µs fast sees every pseudorange about 300 m too long; the solver attributes that common 300 m to $b$ and leaves the position unchanged. That is why a *common* delay moves time but not position, and a *per-satellite* delay moves position.

Because open-service codes are public, anyone can generate them. That is what makes spoofing possible: a spoofer synthesizes correct codes with whatever timing it likes.

### Data Authentication vs Signal Authentication

| | Navigation message authentication (OSNMA, QZSS) | Signal (ranging) authentication (SAS, Chimera) |
|---|---|---|
| What is secret until later | MAC keys for the data bits | Part of the spreading code itself |
| Proves | The data came from the system | The ranging signal was generated by the system |
| Stops | Forged ephemeris or time messages | Synthesized signals with forged timing (a spoofer cannot make chips it does not know) |
| Does not stop | Replay of real signals with forged timing; partial-constellation steering | Replay or relay of real signals with added delay |
| Receiver cost | Firmware; bits already demodulated | Snapshot recording, storage, extra correlation; for SAS an E6 front end |

Sources: [Galileo OSNMA Receiver Guidelines v1.3](https://www.euspa.europa.eu/sites/default/files/2024-03/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf), [QZSS](https://qzss.go.jp/en/overview/services/sv14_sas.html), [Fernandez-Hernandez et al.](https://www.mdpi.com/2673-4591/126/1/40). Note the naming clash: QZSS calls its service "Signal Authentication Service", but its page describes digital signatures in the navigation message, which is data authentication in this table's terms.

### The Attacker Ladder

| Attacker | What it does | Defeated by data authentication? | Defeated by signal authentication? |
|---|---|---|---|
| Simulator spoofer | Synthesizes signals and data from scratch | Yes | Yes |
| Data forger on real timing | Forges data with an already disclosed key after shifting the receiver's clock (for example via NTP) | Yes, if the receiver's clock is trustworthy | Yes |
| Meaconer / relay | Records real signals and rebroadcasts them, possibly with a different delay per satellite | No | No; needs delay detection |
| **SCER** (security code estimation and replay) | Listens to the secret chips with a high-gain antenna, estimates each one in near real time, and replays with a small delay | No | Only probabilistically, by catching estimation errors and delay |
| Partial-constellation steering (SpAmming) | Denies the authenticated satellites by spoofing their PRNs, so the receiver falls back to unauthenticated ones | No | Yes, if all satellites authenticate |

Sources: [Wang et al., 2025](https://arxiv.org/html/2501.09246v1), [Motallebighomi et al.](https://arxiv.org/pdf/2204.11641), [Anderson, 2025](https://arxiv.org/html/2510.02196v2), [Angulo Cosín et al.](https://www.arxiv.org/pdf/2602.05517).

## ***How We Got Here***

---

*The idea that a hidden code could authenticate a broadcast is two decades old; it waited for TESLA-style key chains to land on a live constellation and for spoofing to become routine before anyone switched it on for civil users.*

```mermaid
timeline
    title Signal-level GNSS authentication
    2003 : Logan Scott proposes spreading-code authentication (Chimera's ancestor)
    2017 : Galileo conceives a fee-based Commercial Authentication Service on E6-C
    2019 : AFRL publishes IS-AGT-100, Chimera for L1C on NTS-3
    2022 : Relay attacks shift positions without touching data
    2024 : EU makes SAS free, QZSS starts its message signature service
    2025 : OSNMA in service (24 Jul), NTS-3 launches (Aug), E6-C encrypted on E14 and E18 (Dec)
    2026 : SAS demos and first authenticated time and position fixes, Chimera key draft at IETF
```

| Year | Event | Why it mattered | Source |
|---|---|---|---|
| 2003 | Logan Scott proposes cryptographic watermarking of GNSS spreading codes; formally proposed for L1C in 2005. | The core idea: hide unpredictable chips in the ranging code and release the key later. | [Inside GNSS, 2019](https://insidegnss.com/new-chimera-signal-enhancement-could-spoof-proof-gps-receivers), [Scott, 2021](https://www.gps.gov/governance/advisory/meetings/2021-12/scott.pdf) |
| 2017 to 2023 | Galileo conceives a fee-based Commercial Authentication Service on E6-C with receiver-held private keys, then develops a "semi-assisted" design that needs no receiver secrets. | Removing receiver secrets made a mass-market, free service possible. | [EUSPA, Feb 2026](https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf) |
| 2019 | AFRL releases Interface Specification IS-AGT-100 for Chimera on L1C, to fly on NTS-3. | First published civil signal-authentication interface for GPS. | [Inside GNSS](https://insidegnss.com/new-chimera-signal-enhancement-could-spoof-proof-gps-receivers) |
| 2020 | Seco-Granados et al. propose detecting SCER replay of OSNMA bits by comparing partial correlations at the start and end of unpredictable symbols. | Showed that the same unpredictability that authenticates also exposes an estimating attacker. | [arXiv 2010.12502](https://arxiv.org/pdf/2010.12502) |
| 2022 | "Cryptography Is Not Enough": relay with per-satellite delays moves receivers thousands of kilometres with authentic data. | Made the case that one-way ranging cannot be fully secured by cryptography. | [Motallebighomi et al.](https://arxiv.org/pdf/2204.11641) |
| 2024 | EU decides SAS will be free; renamed Galileo SAS. QZSS starts its navigation-message signature service (April). | Civil signal authentication becomes a public service, not a paid one. | [EUSPA](https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf), [QZSS](https://qzss.go.jp/en/overview/services/sv14_sas.html) |
| 2025 | OSNMA initial service (24 July). NTS-3 launches on Vulcan (August) with Chimera aboard. E6-C encrypted permanently on L3 satellites GSAT0201 and GSAT0202 from 3 December. | The key source SAS needs is live; both GPS and Galileo have a signal in orbit to test. | [Inside GNSS](https://insidegnss.com/?p=195555), [Service Notice #21](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo-service-notice-21-v1.0.pdf) |
| 2026 | SAS prototype status (March), GalSAS-SDR-SIM simulator, Chimera fast-channel key draft at IETF (27 August), first SAS-authenticated time solution (recorded 9 September), first civil authenticated position under spoofing (16 September). | Moves from design to measured results. | [MDPI](https://www.mdpi.com/2673-4591/126/1/40), [arXiv 2608.01901](https://arxiv.org/pdf/2608.01901), [IETF](https://www.ietf.org/ietf-ftp/internet-drafts/draft-cole-cose-encoded-gnss-chimera-marker-keys-00.html), [arXiv 2609.15824](https://arxiv.org/pdf/2609.15824), [ESA](https://www.esa.int/Applications/Satellite_navigation/Galileo/Galileo_s_first_civil_authenticated_position_fix_under_spoofing_conditions) |

## ***How It Works***

---

*Both designs make some chips unpredictable, have the receiver record before it can check, and release the key afterwards; they differ in where the hidden chips live and how the key arrives. Neither can tell a real signal from the same real signal delayed, which is why receivers add timing and signal-quality checks on top.*

### Galileo SAS: Record Now, Verify Later

Galileo's E6 band (1,278.75 MHz) carries three components: E6-A for the encrypted Public Regulated Service, E6-B carrying High Accuracy Service data, and the E6-C pilot. SAS encrypts the E6-C spreading code with a key only the ground segment holds ([Weber, AHORN 2025](https://ion-ch.ch/wp/wp-content/uploads/2025/12/Weber_AHORN2025_Galileo-Authentication-Services.pdf), [electronicsforu](https://www.electronicsforu.com/news/galileo-beats-fake-gps-signals-in-first-live-test)). The receiver never gets that key. Instead the SAS server in the Galileo Service Centre publishes, in advance, the pieces of encrypted code it will need, wrapped under a key that does not exist publicly yet.

- **ECS (encrypted code sequences):** sections of the encrypted E6-C code, up to 16 ms per satellite in every 200 ms, aligned with Galileo System Time ([Galan-Figueras et al.](https://arxiv.org/pdf/2609.15824)). So at most 8% of the signal is ever used for authentication.
- **RECS (re-encrypted code sequences):** the ECS re-encrypted with the nearest *future* OSNMA TESLA key. Signed with Galileo PKI keys and served over HTTPS, downloadable up to a week ahead, so a receiver can run offline for up to seven days ([MDPI](https://www.mdpi.com/2673-4591/126/1/40), [Navipedia](https://gssc.esa.int/navipedia/index.php?title=Galileo_Signal_Authentication_Service)).
- **BGD and SLOG files:** broadcast group delays (so E1-B navigation data can be used with E6-C measurements) and service status and events.

```mermaid
sequenceDiagram
    participant GSC as SAS server (GSC)
    participant SV as Galileo satellite
    participant RX as Receiver
    GSC->>RX: RECS for the next days (signed, HTTPS)
    Note over RX: Stores RECS, needs no secrets
    SV->>RX: E6-C with encrypted code chips (time t)
    Note over RX: Records a tens-of-ms E6-C snapshot at t
    SV->>RX: E1-B OSNMA: TESLA key K_j disclosed (t + seconds)
    Note over RX: Verifies K_j against the OSNMA chain
    RX->>RX: ECS = Decrypt(SHA256(K_j), RECS)
    RX->>RX: Correlate ECS with snapshot
    Note over RX: Peak at the expected delay: authentic E6-C range
```

**Why this is TESLA again.** At time $t$ the spreading chips are unpredictable to everyone outside the ground segment. After the key is disclosed, anyone can compute them, but by then the receiver has already committed to its recording. The receiver's job, as in [[Broadcast Authentication and Delayed Key Disclosure|TESLA]], is to be sure the recording was made *before* the key could have been known. That requires a loose clock, and the [MDPI status paper](https://www.mdpi.com/2673-4591/126/1/40) says SAS needs trusted reference time accurate to a few seconds.

**Sizes, from the March 2026 prototype paper:** for an 8 ms RECS the snapshot should not exceed about 40 ms; at 10 Msps complex with 2-bit quantization that is about 200 KB per snapshot. With 10 satellites, each fix needs about 51.2 KB of RECS, and a day of fixes every 30 s about 147.5 MB ([Fernandez-Hernandez et al.](https://www.mdpi.com/2673-4591/126/1/40)). *Worked example:* a receiver that wants one week of autonomy at that rate stores about $7 \times 147.5 \approx 1$ GB of RECS, which is fine for a timing appliance and heavy for a phone; Galileo Second Generation is expected to derive E6-C encryption from OSNMA-dependent keys so receivers no longer pre-store RECS ([Weber](https://ion-ch.ch/wp/wp-content/uploads/2025/12/Weber_AHORN2025_Galileo-Authentication-Services.pdf)).

**Latency:** one authentication every 30 s (inherited from OSNMA's subframe), with a minimum latency of about 10 s in the first time-solution paper ([Galan-Figueras et al.](https://arxiv.org/pdf/2609.15824)); a simulation of the full record-and-verify chain averaged 45.1 s, ranging 30.2 to 60.0 s ([GalSAS-SDR-SIM](https://arxiv.org/pdf/2608.01901)). The prototype SAS server also offers authenticated network time (NTP/NTS) so receivers can meet the clock requirement ([EUSPA](https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf), [Navipedia](https://gssc.esa.int/navipedia/index.php?title=Galileo_Signal_Authentication_Service)).

### The Key Path From OSNMA to E6-C

The EUSPA OSNMA Day slides give the receiver-side derivation for the prototype ([EUSPA, Feb 2026](https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf)):

$$K'_j = \mathrm{SHA256}(K_j), \qquad IV = \mathrm{trunc}_{128}\big(\mathrm{SHA256}(GST_{SF,j} \parallel RAND \parallel p_1)\big), \qquad ECS_{j,i} = \mathrm{AES256\text{-}CBC}^{-1}(K'_j,\ RECS_{j,i},\ IV)$$

*Plain English:* hash the OSNMA key for subframe $j$ to get an AES-256 key, build the IV from that subframe's start time and a randomization field, and decrypt the downloaded RECS to recover the encrypted code chips that were on the air. If the randomization flag is set, $K'_j$ also chooses which of three positions in the 200 ms stream carries the sequence, so an attacker cannot know in advance which milliseconds matter. *Worked example:* a receiver records 40 ms around the slot the RECS file names for subframe $j$ starting at 10:00:00 GST. When OSNMA discloses $K_j$ in the next subframe and the receiver checks it hashes back to its trusted chain key, it computes $K'_j$, decrypts the 8 ms ECS, and slides it across the 40 ms recording. A peak at the delay predicted by its E1 tracking (corrected by the BGD file) authenticates that satellite's range for this epoch.

The whole structure inherits OSNMA's trust anchor: a Merkle root authenticates ECDSA keys, which sign the TESLA root key, whose chain authenticates both the navigation data and now the code ([[Broadcast Authentication and Delayed Key Disclosure#OSNMA: TESLA in Galileo's Spare Bits|OSNMA]], [[Authenticated Data Structures]]). Breaking ECDSA with a quantum computer would therefore break SAS too, which is one reason [[Hash-Based One-Time and Few-Time Signatures]] and [[Post-Quantum Signature Aggregation]] matter here.

### How Much Signal Is Enough

A spoofer that cannot see the encrypted chips must guess them, so its signal is uncorrelated with the true code. Anderson's 2025 analysis turns this into explicit probabilities of missed detection (PMD) and false alarm (PFA) for a correlation test on aggregated PRF chips ([Anderson](https://arxiv.org/html/2510.02196v2)).

A simplified version (this note's reading, idealized: perfect tracking, Gaussian noise) shows the shape of the result. Normalize the correlator output $Z$ so that

$$Z \sim \mathcal{N}(\mu, 1)\ \text{(authentic)}, \qquad Z \sim \mathcal{N}(0, 1)\ \text{(spoofer without the code)}, \qquad \mu = \sqrt{2\,(C/N_0)\,T}$$

and accept when $Z > \lambda$. Then $PMD = Q(\lambda)$ and $PFA = Q(\mu - \lambda)$, where $Q$ is the Gaussian tail. *Plain English:* longer recordings $T$ and stronger signals $C/N_0$ push the authentic peak further from zero, so the threshold can sit far enough out that a guessing spoofer almost never crosses it. *Worked example:* at $C/N_0 = 30$ dB-Hz (1,000 Hz), 32-bit security needs $Q(\lambda) = 2^{-32}$, so $\lambda \approx 6.2$; with a $10^{-3}$ false-alarm rate, $\mu \approx 9.3$, so $T \approx 9.3^2 / 2000 \approx 43$ ms. For 128-bit security, $\lambda \approx 13.1$, $\mu \approx 16.2$, $T \approx 131$ ms.

Anderson's full analysis, which handles tracking from another signal, single attempts and real code statistics, gives about **77 ms for 32-bit** and about **341 ms for 128-bit** security on E6-C at 30 dB-Hz, and recommends receivers aggregate roughly 100 to 400 ms of PRF data depending on the target ([Anderson](https://arxiv.org/html/2510.02196v2)). With SAS giving at most 16 ms per 200 ms per satellite, a 128-bit decision either aggregates across satellites and epochs or accepts lower per-epoch security.

### GPS Chimera: Markers in the L1C Pilot

Chimera (Chips Message Robust Authentication) combines two things on GPS L1C ([Scott, 2021](https://www.gps.gov/governance/advisory/meetings/2021-12/scott.pdf), [Mina et al., 2023](https://navi.ion.org/content/navi/70/4/navi.616.full.pdf)):

- **Data authentication:** a digital signature over the L1C navigation message, appended in message types 8 and 9.
- **Ranging authentication:** **markers**, short stretches of the L1C pilot code replaced by chips generated from a symmetric key, so the pilot is "punctured" with unpredictable sections. The amount of puncturing is a configurable duty factor (1 to 7 in the NTS-3 interface) ([IETF draft](https://www.ietf.org/ietf-ftp/internet-drafts/draft-cole-cose-encoded-gnss-chimera-marker-keys-00.html)).

The marker key is released only after its successor is in use, through two channels:

| Channel | How the key arrives | Latency | Who it suits |
|---|---|---|---|
| Slow channel | Derived from material in the L1C navigation message | About 3 minutes (1.5 minutes in some configurations) | Any L1C receiver, no network |
| Fast channel | Out of band: SBAS or a network | 6 s via augmentation, 1.5 s via the internet | Connected or SBAS-equipped receivers |

Sources: [Inside GNSS](https://insidegnss.com/new-chimera-signal-enhancement-could-spoof-proof-gps-receivers), [Scott](https://www.gps.gov/governance/advisory/meetings/2021-12/scott.pdf), [Mina et al.](https://navi.ion.org/content/navi/70/4/navi.616.full.pdf).

The August 2026 IETF Internet-Draft from The Aerospace Corporation specifies the fast-channel **marker key package**: a COSE_Sign1 container holding one or more marker keys with GNSS ID, cryptoperiod and configuration, signed (Ed25519 in all examples), and sent one package per datagram over source-specific multicast UDP. The only marker algorithm defined is AES-256 in ECB mode, made safe by unique inputs (signal ID, timestamp, counter). For NTS-3, cryptoperiods are 1.5 s or 6 s, and consumers must keep their clocks within half a cryptoperiod, ±3 s for 6 s ([IETF draft](https://www.ietf.org/ietf-ftp/internet-drafts/draft-cole-cose-encoded-gnss-chimera-marker-keys-00.html)). Scott's 2021 figures give the receiver side: 4-bit samples at 10 MHz on L1C produce 5 MB/s of snapshot data, and a 1 s recording detects spoofing with 99.9% probability at a $10^{-3}$ false-alarm rate ([Scott](https://www.gps.gov/governance/advisory/meetings/2021-12/scott.pdf)).

**SAS and Chimera compared.** SAS hides the code in a separate band (E6) and moves the encrypted chips to receivers through the internet ahead of time, so the satellite's key never leaves the ground; Chimera hides markers in the same L1C pilot users already track and sends the marker key itself, after the fact. SAS needs no network at verification time but needs an E6 front end and stored RECS; Chimera's fast channel needs a network or SBAS but no pre-download.

### What Signal Authentication Cannot See: Delay

Signal authentication proves *who generated* the chips. It cannot prove *when they arrived*, because a delayed copy of an authentic signal carries authentic chips. Two attacks exploit this:

- **Meaconing / relay.** Record the real signal and rebroadcast it later. With a single delay $\delta$ for all satellites, the receiver solves for the recording location and a clock bias off by $\delta$. With per-satellite delays, it can be pushed anywhere; the 2022 relay did this in real time with under 24 ms of total latency ([Motallebighomi et al.](https://arxiv.org/pdf/2204.11641)).
- **SCER.** A spoofer with a high-gain antenna observes each secret chip, estimates its sign, and replays its estimate with a small delay. Anderson finds that an adversary with about -19 dB pre-correlation chip SNR already breaks 32-bit security, which he estimates needs a directional or phased-array antenna with about 15 dB of gain, hard to miniaturize and so detectable by authorities ([Anderson](https://arxiv.org/html/2510.02196v2)).

The time check a receiver already does for TESLA is far too coarse to catch either:

$$\text{TESLA check: } \lvert \Delta t \rvert < \text{seconds} \qquad \text{vs.} \qquad \text{range error from delay } \delta: \ c\,\delta \approx 0.3\ \text{m per ns}$$

*Plain English:* the key-disclosure rule only stops an attacker who waits seconds, until the key is public; a relay that adds microseconds passes it and still shifts time or position. *Worked example:* a meaconer at the same site adds $\delta = 10$ µs to every satellite. Position stays put, the clock bias grows by 10 µs (3 km of common range), every SAS correlation still peaks, and a power-grid PMU or a [[PTP in Practice|PTP grandmaster]] fed by that receiver is now 10 µs wrong. Only an independent clock good to better than 10 µs would notice, and Anderson notes the limit of this defence: 1 ns of clock error is about 3 m of position error ([Anderson](https://arxiv.org/html/2510.02196v2)).

This is why the 2022 relay paper argues one-way ranging is the fundamental flaw and that only two-way ranging, which GNSS cannot offer, would close it ([Motallebighomi et al.](https://arxiv.org/pdf/2204.11641)). Why a verifier's own challenge makes delay harmless, and how two-way secure ranging works in UWB and Bluetooth, is in [[Distance Bounding and Secure Ranging]].

### Detecting Replay and SCER

Receivers layer non-cryptographic checks on top. The SAS prototype receiver itself includes vestigial signal search, C/N0 and AGC monitoring, measurement consistency checks and E1 OSNMA-based anti-replay ([EUSPA](https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf)).

| Check | What it catches | Weakness | Source |
|---|---|---|---|
| Partial correlations on unpredictable symbols | Zero-delay SCER: the start of each secret symbol is wrong until the spoofer has estimated it | Needs tens to hundreds of symbols: about 110 OSNMA symbols at equal power, about 380 with a 5 dB spoofer advantage, for 0.9 detection at 0.02 false alarm | [Seco-Granados et al.](https://arxiv.org/pdf/2010.12502) |
| Independent time sources (NTS, Roughtime, local oscillator) | Time pushes and relays that shift time | Network time is only good to milliseconds; position-only spoofing is invisible | [Spanghero and Papadimitratos, 2025](https://arxiv.org/html/2502.03868v2), [[Securing Time]] |
| Vestigial peak search | Overpowering spoofer leaves the real signal's peak visible | Fails if the attacker first jams or aligns carefully | [EUSPA](https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf) |
| C/N0 and AGC monitoring | Sudden power jumps from injected signals | Gradual power ramps evade it | [Motallebighomi et al.](https://arxiv.org/pdf/2204.11641) |
| Antenna arrays (angle of arrival, CRPA nulling) | All signals coming from one direction | Cost and size; multiple attacker antennas | [Motallebighomi et al.](https://arxiv.org/pdf/2204.11641), [SpAmming](https://www.arxiv.org/pdf/2602.05517) |
| Inertial or other sensors between authentications | Drift between 6 s or 30 s authentication epochs | Sensor cost and drift | [Mina et al.](https://navi.ion.org/content/navi/70/4/navi.616.full.pdf) |

The partial-correlation numbers also show how slow an SCER attacker must be to hide: about 26 µs of estimation delay at 45 dB-Hz, which a TCXO-class clock (stability around $10^{-7}$) would take about 260 s to drift by, so the attack has to be paired with a slow clock push from the start ([Seco-Granados et al.](https://arxiv.org/pdf/2010.12502)).

### The Options Side by Side

| System | Layer | Secret part | Key delivery | Verify latency | Status (Dec 2026) |
|---|---|---|---|---|---|
| Galileo OSNMA | Data | MAC keys (TESLA) | In E1-B, 30 s later | About a minute | In service since July 2025 |
| QZSS signature service | Data | Private signing key | Public key distributed ahead | Per message | Started April 2024 |
| Galileo SAS | Signal (E6-C) | E6-C code encryption key, never released | RECS downloaded ahead, unlocked by OSNMA keys | About 10 to 60 s | Testing; initial service planned 2027 |
| GPS Chimera | Data + signal (L1C) | Marker keys | Slow channel in L1C (minutes) or fast channel out of band (1.5 to 6 s) | 1.5 s to minutes | Experimental on NTS-3 |
| Xona Pulsar (commercial LEO) | Signal | Not published in detail | Not published | Not published | Pulsar-0 in orbit, constellation planned |

Sources: [OSNMA guidelines](https://www.euspa.europa.eu/sites/default/files/2024-03/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf), [QZSS](https://qzss.go.jp/en/overview/services/sv14_sas.html), [MDPI](https://www.mdpi.com/2673-4591/126/1/40), [IETF](https://www.ietf.org/ietf-ftp/internet-drafts/draft-cole-cose-encoded-gnss-chimera-marker-keys-00.html), [Xona](https://www.xonaspace.com/pulsar). Xona describes "range-authenticated" signals with "cryptographically provable signal encryption" but this note found no public design for them.

## ***Where It Is Now***

---

*As of December 13, 2026: Galileo SAS has authenticated real time and position fixes in the field and is heading for validation and a 2027 service declaration; Chimera is an experiment in orbit with a draft key format; and the research consensus is that signal authentication must be paired with delay detection.*

- **Galileo SAS milestones.** E6-C encryption has been permanent on the L3 satellites GSAT0201 (E18) and GSAT0202 (E14) since 3 December 2025 ([Service Notice #21](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo-service-notice-21-v1.0.pdf)). EUSPA's August 2026 update said the final configuration, with E6-C encrypted across the constellation except the three IOV satellites kept for SAS development, would be reached within 2026, and that an interface control document and receiver guidelines would follow "in the coming months" ([EUSPA, Aug 2026](https://www.euspa.europa.eu/newsroom-events/news/galileo-signal-authentication-service-underway)). Navipedia still lists the interface documents as "to be published soon" and the service as an initial testing capability ([Navipedia](https://gssc.esa.int/navipedia/index.php?title=Galileo_Signal_Authentication_Service)). This note found no public confirmation yet of full-constellation encryption.
- **First authenticated time.** KU Leuven, the European Commission, Septentrio and UAB computed what they believe is the first timing solution from an authenticated civil GNSS signal: a single E18 pass recorded on 9 September 2026 gave 20.0 ns RMS clock error (about 6 m), using a known position, 50 ms snapshots every 200 ms and the first 16 ms slot ([Galan-Figueras et al.](https://arxiv.org/pdf/2609.15824)). Only E14 and E18 were transmitting it then, roughly 180 degrees apart, so a full position fix was not possible.
- **First authenticated position under spoofing.** On 16 September 2026, five operational satellites (E06, E21, E23, E34, E36 per [electronicsforu](https://www.electronicsforu.com/news/galileo-beats-fake-gps-signals-in-first-live-test)) broadcast encrypted E6-C over Europe for two hours. At Jammertest on Andøya, Norway, and at ESTEC, conventional receivers were spoofed while SAS receivers kept the correct position; ESA and JRC ran the tests and EUSPA plans validation and accreditation before declaring the service "next year" ([ESA](https://www.esa.int/Applications/Satellite_navigation/Galileo/Galileo_s_first_civil_authenticated_position_fix_under_spoofing_conditions)). HAS users are expected to be able to use the authentication too.
- **Shifting dates.** In December 2025 the target was full-constellation encryption in Q4 2025 and initial service in Q4 2026 ([Weber](https://ion-ch.ch/wp/wp-content/uploads/2025/12/Weber_AHORN2025_Galileo-Authentication-Services.pdf)); by March 2026 the prototype paper gave both "by the end of 2026" and "early 2027" ([MDPI](https://www.mdpi.com/2673-4591/126/1/40)); ESA now says 2027.
- **Chimera.** NTS-3 launched in August 2025 with Chimera listed among its experiments, and AFRL planned a year of demonstrations ([Inside GNSS](https://insidegnss.com/?p=195555)). This note found no published Chimera on-orbit results. The August 2026 IETF draft defines the fast-channel key package and says an adaptation of Chimera is proposed for a future GPS civil signal authentication service ([IETF draft](https://www.ietf.org/ietf-ftp/internet-drafts/draft-cole-cose-encoded-gnss-chimera-marker-keys-00.html)).
- **Security analysis is catching up.** Anderson's 2025 paper is the first to give PMD/PFA bounds for SAS-style PRF ranging at standard bit-security levels, and treats SCER as a problem for clocks and spectrum monitoring rather than cryptography ([Anderson](https://arxiv.org/html/2510.02196v2)). The 2026 SpAmming paper names signal-level authentication on every satellite as the fix for partial-constellation steering ([Angulo Cosín et al.](https://www.arxiv.org/pdf/2602.05517)).
- **Why it matters for systems.** Interference is routine over parts of Europe (see [[Securing Time]]), and authenticated GNSS time is the input to grandmasters that drive [[Clock Synchronization]] across datacenters and to the clock bounds that systems like Spanner turn into correctness rules ([[Time and Clocks]]).

## ***Trade-offs & Open Problems***

---

*Signal authentication buys proof of origin at the cost of storage, latency and a second band, and leaves the hardest attack, delay, to clocks and antennas.*

| Choice | Gains | Costs |
|---|---|---|
| Encrypted code in a separate band (SAS on E6-C) | Key never leaves the ground; no receiver secrets; open-service tracking unaffected | E6 front end; stored RECS (about 150 MB per day at one fix per 30 s with 10 satellites); internet for downloads |
| Markers in the tracked pilot (Chimera) | Same band receivers already use; fast channel can be 1.5 s | Some pilot energy given up to markers; fast channel needs a network or SBAS |
| Longer snapshots / more aggregation | Higher bit security (77 ms for 32-bit, 341 ms for 128-bit on E6-C at 30 dB-Hz) | More storage and compute per check |
| Authenticate every 30 s | Low bandwidth and processing | Position can drift between checks; needs inertial or other bridging |
| All satellites authenticate | Removes SpAmming-style steering | Bandwidth on every satellite; SAS planned all except IOV |

Open problems:

- **Delay is unsolved by cryptography.** One-way ranging cannot prove freshness at nanosecond scale. Defences rely on clocks good to nanoseconds, which most receivers lack, or on antenna arrays and monitoring ([Motallebighomi et al.](https://arxiv.org/pdf/2204.11641), [Anderson](https://arxiv.org/html/2510.02196v2)).
- **The clock dependency stacks.** SAS needs a few-seconds clock for key disclosure, like OSNMA, and attacks on OSNMA already work by manipulating receiver time ([Wang et al.](https://arxiv.org/html/2501.09246v1)). Catching replay needs a far better clock than that. The [[Securing Time]] note's diversity advice applies twice over.
- **Classical trust anchor.** SAS keys come from OSNMA's chain, anchored in ECDSA; a quantum break of the anchor breaks both data and signal authentication. Out-of-band distribution of a post-quantum key is the option INTA identified for OSNMA (see [[Broadcast Authentication and Delayed Key Disclosure]]).
- **Mass-market cost.** Snapshot recording at megabytes per second, RECS storage and an extra band are fine for timing appliances and aviation, heavy for phones. Galileo Second Generation plans OSNMA-dependent E6-C keys so RECS are no longer needed, but that is 2030 or later ([Weber](https://ion-ch.ch/wp/wp-content/uploads/2025/12/Weber_AHORN2025_Galileo-Authentication-Services.pdf)).
- **Unconfirmed details.** Full-constellation E6-C encryption, the SAS ICD and receiver guidelines, and Chimera on-orbit results were not publicly confirmed as of this note's date.

## ***Resources***

---

*Start with EUSPA's SAS overview and the prototype paper, then the two 2026 field results, then Chimera, then the attack and detection papers.*

**Galileo SAS**
- [Beyond OSNMA: Signal Authentication Service](https://www.euspa.europa.eu/sites/default/files/documents/Beyond%20OSNMA%20-%20Signal%20Authentication%20Service.pdf): EUSPA OSNMA Day, February 2026.
- [Galileo Signal Authentication Service underway](https://www.euspa.europa.eu/newsroom-events/news/galileo-signal-authentication-service-underway): EUSPA, 6 August 2026.
- [Prototyping Galileo Signal Authentication Service: Current Status and Plans](https://www.mdpi.com/2673-4591/126/1/40): Fernandez-Hernandez et al., Engineering Proceedings, March 2026.
- [Galileo Signal Authentication Service](https://gssc.esa.int/navipedia/index.php?title=Galileo_Signal_Authentication_Service): ESA Navipedia.
- [Galileo Service Notice #21](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo-service-notice-21-v1.0.pdf): E6-C encryption on L3 satellites from 3 December 2025.
- [Galileo Authentication Services](https://ion-ch.ch/wp/wp-content/uploads/2025/12/Weber_AHORN2025_Galileo-Authentication-Services.pdf): Weber, AHORN 2025.
- [First Galileo SAS Authenticated Time Solution](https://arxiv.org/pdf/2609.15824): Galan-Figueras et al., 2026.
- [Galileo's first civil authenticated position fix under spoofing conditions](https://www.esa.int/Applications/Satellite_navigation/Galileo/Galileo_s_first_civil_authenticated_position_fix_under_spoofing_conditions): ESA, September 2026; [electronicsforu summary](https://www.electronicsforu.com/news/galileo-beats-fake-gps-signals-in-first-live-test).
- [GalSAS-SDR-SIM](https://arxiv.org/pdf/2608.01901): Wang et al., 2026.

**GPS Chimera**
- [New Chimera Signal Enhancement Could Spoof-Proof GPS Receivers](https://insidegnss.com/new-chimera-signal-enhancement-could-spoof-proof-gps-receivers): Inside GNSS, June 2019.
- [Chimera briefing](https://www.gps.gov/governance/advisory/meetings/2021-12/scott.pdf): Logan Scott, PNT Advisory Board, December 2021.
- [GNSS Fast Channel Chimera Marker Key Package using COSE](https://www.ietf.org/ietf-ftp/internet-drafts/draft-cole-cose-encoded-gnss-chimera-marker-keys-00.html): Cole and Shah, IETF Internet-Draft, August 2026.
- [Stochastic Reachability-Based GPS Spoofing Detection with Chimera Signal Enhancement](https://navi.ion.org/content/navi/70/4/navi.616.full.pdf): Mina et al., NAVIGATION 2023.
- [NTS-3 Reaches Orbit](https://insidegnss.com/?p=195555): Inside GNSS, August 2025.

**Attacks and detection**
- [Authentication Security of PRF GNSS Ranging](https://arxiv.org/html/2510.02196v2): Anderson, 2025.
- [Cryptography Is Not Enough: Relay Attacks on Authenticated GNSS Signals](https://arxiv.org/pdf/2204.11641): Motallebighomi, Sathaye, Singh, Ranganathan, 2022.
- [Detection of Replay Attacks to GNSS based on Partial Correlations and Authentication Data Unpredictability](https://arxiv.org/pdf/2010.12502): Seco-Granados et al.
- [Time-based GNSS attack detection](https://arxiv.org/html/2502.03868v2): Spanghero and Papadimitratos, 2025.
- [GNSS SpAmming](https://www.arxiv.org/pdf/2602.05517): Angulo Cosín et al., February 2026.
- [Practical Spoofing Attacks on Galileo OSNMA](https://arxiv.org/html/2501.09246v1): Wang et al., 2025.

**Other systems**
- [QZSS Signal Authentication Service](https://qzss.go.jp/en/overview/services/sv14_sas.html): Cabinet Office, Japan.
- [Xona Pulsar](https://www.xonaspace.com/pulsar): Xona Space Systems.

## ***Related Notes***

---

*The delayed-key mechanism, the clocks it depends on, and the trust anchors underneath.*

- [[Broadcast Authentication and Delayed Key Disclosure]]: TESLA and OSNMA, whose keys unlock SAS.
- [[Securing Time]]: GNSS jamming and spoofing as a timing threat, and the network time that receivers need.
- [[Clock Synchronization]] and [[PTP in Practice]]: grandmasters fed by GNSS, which a meaconer shifts without breaking any cryptography.
- [[White Rabbit and Sub-Nanosecond Timing]]: terrestrial time good enough to notice a nanosecond-scale delay.
- [[Time and Clocks]]: systems that turn a clock error bound into correctness.
- [[Authenticated Data Structures]]: the Merkle tree at the top of OSNMA's key hierarchy.
- [[Post-Quantum Signature Aggregation]] and [[Hash-Based One-Time and Few-Time Signatures]]: post-quantum options for the anchor.
- [[Distance Bounding and Secure Ranging]]: two-way ranging, where a relay or delay can only make a sender look farther away.
- [[Secure Localization and Position Verification]]: proving a device's position to others, which a receiver's own GNSS fix cannot do.
- [[Verifiable Delay Functions and Randomness Beacons]]: another design whose security rests on time passing.
- [[Byzantine Fault Tolerance]]: the adversary model, with the satellite as the only honest sender and the air as the network.
- [[Cryptography]]: AES, hashes and signatures in the networking area.
