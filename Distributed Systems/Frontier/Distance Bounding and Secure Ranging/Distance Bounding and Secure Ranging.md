---
aliases:
  - Distance Bounding
  - Secure Ranging
  - Distance-Bounding Protocols
  - Relay Attacks
  - Ghost Peak
  - UWB Secure Ranging
tags:
  - distributed-systems
  - frontier
  - security
  - cryptography
  - time
  - wireless
status: complete
sources:
  - https://link.springer.com/chapter/10.1007%252F3-540-48285-7_30
  - https://www.rfidblog.org.uk/RFIDdistancebound-Securecomm2005.pdf
  - https://www.rfidblog.org.uk/esas2006-distance.pdf
  - https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf
  - https://usenix.org/event/sec10/tech/full_papers/Rasmussen.pdf
  - https://www.s3.eurecom.fr/docs/ndss11_francillon.pdf
  - https://www.cs.ox.ac.uk/files/6488/distance-hijacking.pdf
  - https://cs.ox.ac.uk/publications/publication10954-abstract.html
  - https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_06B-2_Singh_paper.pdf
  - https://arxiv.org/abs/2111.05313
  - https://ar5iv.labs.arxiv.org/html/2111.05313
  - https://nccgroup.com/us/research-blog/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks
  - https://www.usenix.org/conference/usenixsecurity23/presentation/anliker
  - https://ar5iv.labs.arxiv.org/html/2305.09433
  - https://arxiv.org/pdf/2312.03964
  - https://www.arxiv.org/pdf/2406.06252
  - https://www.bluetooth.com/press/bluetooth-channel-sounding/
  - https://www.hackster.io/news/bluetooth-core-6-2-improves-performance-protects-against-amplitude-based-ranging-attacks-5eec9678b050
  - https://arxiv.org/html/2605.10632v1
  - https://www.st.com/resource/en/white_paper/whitepaper-ieee-802-15-4ab-unlocking-uwb-potential.pdf
  - https://standards.ieee.org/ieee/802.15.4ab/10694/
  - https://www.businesswire.com/news/home/20260106270279/en/CCC-Digital-Key-Certifications-Surged-in-2025-Reinforcing-the-Global-Standard-for-Secure-Vehicle-Access
  - https://arxiv.org/pdf/2204.11641
  - https://www.rfc-editor.org/rfc/rfc8915
created: 2026-12-13
updated: 2026-12-18
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The One Physical Fact|The One Physical Fact]]
    - [[#Why One-Way Ranging Cannot Prove Freshness|Why One-Way Ranging Cannot Prove Freshness]]
    - [[#Who Is Lying: The Fraud Taxonomy|Who Is Lying: The Fraud Taxonomy]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Brands-Chaum: Commit, Race, Sign|Brands-Chaum: Commit, Race, Sign]]
    - [[#Hancke-Kuhn: Precompute Two Registers|Hancke-Kuhn: Precompute Two Registers]]
    - [[#Every Nanosecond at the Prover Is 15 cm|Every Nanosecond at the Prover Is 15 cm]]
    - [[#Distance Hijacking and Binding Identity|Distance Hijacking and Binding Identity]]
    - [[#The Physical Layer: Early-Detect and Late-Commit|The Physical Layer: Early-Detect and Late-Commit]]
    - [[#UWB HRP and the Scrambled Timestamp Sequence|UWB HRP and the Scrambled Timestamp Sequence]]
    - [[#Ghost Peak: Attacking the Receiver, Not the Crypto|Ghost Peak: Attacking the Receiver, Not the Crypto]]
    - [[#Clocks Break Two-Way Ranging Too|Clocks Break Two-Way Ranging Too]]
    - [[#Bluetooth Channel Sounding|Bluetooth Channel Sounding]]
    - [[#From One Distance to a Position: Verifiable Multilateration|From One Distance to a Position: Verifiable Multilateration]]
    - [[#The Same Rule in Clock Synchronization and GNSS|The Same Rule in Clock Synchronization and GNSS]]
    - [[#The Options Side by Side|The Options Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Distance bounding turns the speed of light into a security assumption: a verifier times a challenge and its response, and since nothing travels faster than light, the round trip gives a hard upper bound on how far away the responder is. It is the only known defence against relay attacks, and it works only because the verifier chooses the start time.*

- **The bound:** a verifier sends an unpredictable challenge and times the reply; the prover can be no farther than $c \cdot (t_{\text{rtt}} - t_{\text{proc}})/2$. A relay or a delay can only make the distance look *larger*, never smaller, as long as the response depends on the challenge ([Brands and Chaum, EUROCRYPT '93](https://link.springer.com/chapter/10.1007%252F3-540-48285-7_30), [Cremers et al.](https://www.cs.ox.ac.uk/files/6488/distance-hijacking.pdf)).
- **Why one-way can't:** a broadcast with no challenge, like GNSS, gives the receiver no event it controls to time against, so an authentic signal that has been delayed still verifies. That is why the 2022 GNSS relay work calls one-way ranging the fundamental flaw (see [[Signal-Level GNSS Authentication]], [Motallebighomi et al.](https://arxiv.org/pdf/2204.11641)).
- **Why relays matter:** car keyless entry systems tested in 2011 accepted relayed replies with 35 µs to 10 to 20 ms of extra delay ([Francillon et al., NDSS 2011](https://www.s3.eurecom.fr/docs/ndss11_francillon.pdf)); a 2022 Bluetooth LE link-layer relay unlocked a Tesla Model 3 adding as little as 8 ms ([NCC Group](https://nccgroup.com/us/research-blog/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks)). Encryption doesn't help: the relay forwards valid ciphertext.
- **The hard part is physics, not cryptography:** each nanosecond of slack is 15 cm. Attackers win by guessing early, committing late, overshadowing the receiver's leading-edge search (Ghost Peak, 12 m to 0 m on Apple U1, NXP and Qorvo chips, up to 4% success, [Leu et al., USENIX Security '22](https://arxiv.org/abs/2111.05313)), or exploiting clock drift (Mix-Down, 10 m to 0 m, [Anliker et al., USENIX Security '23](https://www.usenix.org/conference/usenixsecurity23/presentation/anliker)).
- **As of December 13, 2026:** IEEE 802.15.4z HRP UWB with its AES-generated scrambled timestamp sequence is the deployed secure-ranging layer for digital car keys (CCC certified 115 vehicle and module products in 2025, [CCC](https://www.businesswire.com/news/home/20260106270279/en/CCC-Digital-Key-Certifications-Surged-in-2025-Reinforcing-the-Global-Standard-for-Secure-Vehicle-Access)); 802.15.4ab is still a draft on the IEEE SA project page; Bluetooth Channel Sounding added a DFT-based attack detector in Core 6.2, and a WiSec '26 paper shows its round-trip mode can still be pulled up to about 18 to 20 m closer ([Anliker et al., 2026](https://arxiv.org/html/2605.10632v1)).

## ***The Problem***

---

*Many systems treat "the device is near me" as authorization: unlock the car, pay at the terminal, open the door. Proximity is a physical claim, and every cryptographic check passes when an attacker simply carries the real messages farther than they were meant to go.*

Passive keyless entry (PKES) is the canonical case. The car sends a short low-frequency wake-up that only reaches a key within a couple of metres, the key answers over UHF, and the car unlocks. Francillon, Danev and Čapkun tested 10 cars (nine models from eight manufacturers plus an aftermarket system) and relayed all of them, by cable (7 to 60 m) and over the air (30 m, about 120 ns added), with setups costing roughly $100 to $1,000 ([NDSS 2011](https://www.s3.eurecom.fr/docs/ndss11_francillon.pdf)). The systems tolerated 35 µs to 10 to 20 ms of added delay, which the paper converts to a theoretical relay range of about 10 to 3,000 km. The key's own response time varied by 11 to 436 µs between models, so the car could not tell a relay from a slow key.

Phones made it worse. Bluetooth LE phone-as-a-key systems often decide proximity by signal strength and response latency. NCC Group's link-layer relay unlocked a 2020 Tesla Model 3 with the phone about 25 m away on another floor, adding as little as 8 ms round trip; the car accepted up to 80 ms more because that is within normal BLE timing variation, and the relay forwarded encrypted link-layer traffic untouched ([NCC Group, May 2022](https://nccgroup.com/us/research-blog/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks)). Its long-term recommendation: time-of-flight secure ranging such as UWB.

This is a distributed systems problem in a physical costume. Two nodes run an authenticated protocol over a network controlled by an adversary ([[Failure Models|the Dolev-Yao network]], extended with geometry). Authentication tells you *who* sent a message. Nothing in a classical protocol tells you *where* it came from or *how long ago* it was produced. The one asymmetry an attacker cannot remove is the speed of light, and the same asymmetry is what bounds delay attacks on [[Securing Time|network time]].

## ***Foundations***

---

*Three ideas carry the note: a challenge-response round trip upper-bounds distance; a one-way signal cannot, because the receiver owns no starting event; and "who is cheating" (the prover, an outsider, or both) decides which protocol properties you need.*

### The One Physical Fact

Light covers about 0.3 m per nanosecond. If the verifier sends a challenge at $t_0$ and receives a response that depends on it at $t_1$, then

$$
d \;\le\; \frac{c\,\bigl(t_1 - t_0 - t_{\text{proc}}\bigr)}{2}
$$

*Plain English:* the response cannot exist before the challenge reached the prover, so half the round trip, minus the prover's known processing time, is the longest one-way flight the signal could have taken. *Worked example:* the verifier measures 70 ns, and the prover's fixed processing time is 50 ns. Then $d \le 0.3 \times (70-50)/2 = 3$ m. A relay that adds 120 ns (Francillon's over-the-air relay) makes it $0.3 \times 140/2 = 21$ m: the relay is caught, because it can only add time.

Two consequences recur all through the note. First, the bound is only as good as $t_{\text{proc}}$ is known and tiny: an unknown 1 µs of processing hides 150 m. Second, the response must be *computed from* the challenge; if the prover can predict or precompute what to send, the bound vanishes.

### Why One-Way Ranging Cannot Prove Freshness

In one-way ranging (GNSS, a broadcast beacon), the sender stamps a transmit time and the receiver measures arrival. Even if the stamp is authenticated, an attacker can record the signal and replay it later; the stamp still verifies, and the receiver concludes the sender is farther away, or, with several senders delayed by different amounts, that the receiver is somewhere else entirely. The 2022 relay paper moved u-blox and GNSS-SDR receivers by up to about 4,000 km this way without touching a data bit ([Motallebighomi et al.](https://arxiv.org/pdf/2204.11641)).

| | One-way ranging | Two-way ranging (distance bounding) |
|---|---|---|
| Who chooses the start time | Sender | Verifier (its own fresh challenge) |
| What a delay does | Shifts the receiver's solution; per-sender delays can move it anywhere | Only increases the measured distance |
| Needs synchronized clocks | Yes (or solves for clock bias, which absorbs a common delay) | No, only the verifier's own clock |
| What crypto proves | Who sent it | Who sent it **and** that it was produced after the challenge |
| Examples | GNSS, Galileo SAS, broadcast beacons | UWB 802.15.4z, Bluetooth CS RTT, RFID distance bounding |

The deeper reason: freshness needs a nonce the responder could not have known in advance. A broadcaster has no one to get a nonce from, which is exactly why [[Broadcast Authentication and Delayed Key Disclosure|TESLA]] and Galileo SAS fall back on *loose clocks* and delayed key release, and why a receiver protected by them still needs an independent clock to bound delay (see [[Signal-Level GNSS Authentication#What Signal Authentication Cannot See: Delay|the GNSS note]]).

### Who Is Lying: The Fraud Taxonomy

Cremers, Rasmussen, Schmidt and Čapkun gave the cleanest classification ([IEEE S&P 2012](https://www.cs.ox.ac.uk/files/6488/distance-hijacking.pdf)); the 16-author survey by Avoine et al. compares protocols against it ([ACM Computing Surveys 51(5), 2018](https://cs.ox.ac.uk/publications/publication10954-abstract.html)).

| Attack | Prover honest? | Who helps | Goal | Typical example |
|---|---|---|---|---|
| **Mafia fraud** (external distance fraud) | Yes | External attacker relays | Make an honest, far prover look near | Car key relay |
| **Distance fraud** (lone) | No | Nobody | A far, dishonest prover claims to be near by answering early | Tampered tag pre-sends responses |
| **Terrorist fraud** (assisted) | No | A colluding attacker near the verifier, without giving away the long-term key | Look near once without handing over the key | Lend a "proximity" to a friend |
| **Distance hijacking** | No | Exploits an *honest* prover who is near | Claim someone else's measurement as yours | Re-sign an honest prover's exchange |

Mafia fraud is the one most deployments fear, distance fraud is what tamper-resistant hardware is for, and distance hijacking is the one protocol designers kept missing.

## ***How We Got Here***

---

*The protocol ideas were settled between 1993 and 2012; the following decade was about radios fast enough to make them real and the receiver-level attacks that showed how much slack those radios still leave.*

```mermaid
timeline
    title Distance bounding and secure ranging
    1993 : Brands and Chaum, Distance-Bounding Protocols
    2005 : Hancke and Kuhn, RFID distance bounding with precomputed registers
    2006 : Early-detect and late-commit attacks; verifiable multilateration
    2010 : Rasmussen and Capkun build a sub-nanosecond RF prover
    2011 : Relay attacks on keyless entry in 10 cars
    2012 : Distance hijacking breaks Brands-Chaum and others
    2019 : UWB with pulse reordering
    2020 : IEEE 802.15.4z adds the scrambled timestamp sequence
    2022 : Ghost Peak on Apple U1; Tesla BLE relay; GNSS relays
    2023 : Clock-drift attacks on UWB two-way ranging
    2024 : Bluetooth Core 6.0 Channel Sounding
    2025 : Core 6.2 DFT detector; CCC certifies BLE and UWB
    2026 : NGD attack on Bluetooth CS round-trip ranging
```

| Year | Event | Why it mattered | Source |
|---|---|---|---|
| 1993 | Brands and Chaum time single challenge and response bits to bound distance, inside an identification protocol. | Founded the field: a rapid bit exchange plus a signature binds who and how far. | [EUROCRYPT '93](https://link.springer.com/chapter/10.1007%252F3-540-48285-7_30) |
| 2005 | Hancke and Kuhn precompute two response registers from a shared key and a nonce, and let the prover answer by table lookup. | Made the prover cheap enough for RFID and tolerant of bit errors, at a cost of 3/4 instead of 1/2 per-round guessing. | [SecureComm 2005](https://www.rfidblog.org.uk/RFIDdistancebound-Securecomm2005.pdf) |
| 2006 | Clulow, Hancke, Kuhn and Moore show early-detect and late-commit attacks at the bit level. | Showed that long symbols leak kilometres of slack: physical layer design is part of the protocol. | [ESAS 2006](https://www.rfidblog.org.uk/esas2006-distance.pdf) |
| 2006 | Čapkun and Hubaux: verifiable multilateration. | Turned distance upper bounds from several verifiers into a position a single device cannot fake. | [IEEE JSAC 24(2)](https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf) |
| 2010 | Rasmussen and Čapkun's CRCS prover reflects the challenge in under 1 ns. | Proved radio distance bounding can be accurate to about 15 cm against a dishonest prover. | [USENIX Security '10](https://usenix.org/event/sec10/tech/full_papers/Rasmussen.pdf) |
| 2011 | Relay attacks on PKES in 10 cars. | Put relay attacks on the street; proposed RF distance bounding as the long-term fix. | [NDSS 2011](https://www.s3.eurecom.fr/docs/ndss11_francillon.pdf) |
| 2012 | Distance hijacking. | Broke Brands-Chaum, CRCS and several others; fix by binding prover identity into the fast phase. | [IEEE S&P 2012](https://www.cs.ox.ac.uk/files/6488/distance-hijacking.pdf) |
| 2019 | UWB-PR: secret pulse reordering and blinding. | Physical-layer cryptography that blocks early-detect/late-commit with 93 m range. | [NDSS 2019](https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_06B-2_Singh_paper.pdf) |
| 2020 | IEEE 802.15.4z published with the HRP scrambled timestamp sequence (STS). | The secure-ranging waveform now in phones and digital car keys. | [Luo et al. (Apple)](https://arxiv.org/pdf/2312.03964) |
| 2022 | Ghost Peak; Tesla BLE relay; "Cryptography Is Not Enough" GNSS relays. | Showed deployed UWB receivers, BLE latency checks and authenticated GNSS all fall to timing attacks. | [Leu et al.](https://arxiv.org/abs/2111.05313), [NCC](https://nccgroup.com/us/research-blog/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks), [Motallebighomi et al.](https://arxiv.org/pdf/2204.11641) |
| 2023 | Mix-Down and Stretch-and-Advance clock attacks. | Two-way ranging leaks distance through clock drift; the 802.15.4ab proposal was analytically vulnerable to over 90 m. | [USENIX Security '23](https://www.usenix.org/conference/usenixsecurity23/presentation/anliker) |
| 2024 | Bluetooth Core 6.0 adds Channel Sounding (phase-based ranging plus round-trip time). | Secure ranging on the most widely deployed radio. | [Bluetooth SIG, 3 Sep 2024](https://www.bluetooth.com/press/bluetooth-channel-sounding/) |
| 2025 | Core 6.2 adds a DFT detector against an amplitude-based ranging attack; CCC extends Digital Key certification to BLE and UWB (March). | Standards bodies start patching physical-layer attacks. | [Hackster](https://www.hackster.io/news/bluetooth-core-6-2-improves-performance-protects-against-amplitude-based-ranging-attacks-5eec9678b050), [CCC](https://www.businesswire.com/news/home/20260106270279/en/CCC-Digital-Key-Certifications-Surged-in-2025-Reinforcing-the-Global-Standard-for-Secure-Vehicle-Access) |
| 2026 | Negative-group-delay attack on Bluetooth CS round-trip ranging (WiSec '26). | Narrowband round-trip timing is not secure ranging by itself. | [Anliker et al.](https://arxiv.org/html/2605.10632v1) |

## ***How It Works***

---

*Every scheme is the same skeleton: agree on secrets slowly, race single unpredictable symbols as fast as physics allows, then authenticate the race. The protocols differ in what the prover precomputes and how identity is bound; the radios differ in how much an attacker can shave off each symbol.*

### Brands-Chaum: Commit, Race, Sign

As presented by [Cremers et al.](https://www.cs.ox.ac.uk/files/6488/distance-hijacking.pdf):

1. **Commit.** The prover picks random bits $m_1 \dots m_k$ and sends a commitment to them.
2. **Rapid bit exchange.** For each $i$, the verifier sends a random bit $\alpha_i$ and the prover immediately replies $\beta_i = \alpha_i \oplus m_i$. The verifier times every round.
3. **Finalize.** The prover opens the commitment and signs $c = \alpha_1 \| \beta_1 \| \dots \| \alpha_k \| \beta_k$. The verifier checks the opening, recovers $m_i = \alpha_i \oplus \beta_i$, and checks the signature.

```mermaid
sequenceDiagram
    participant V as Verifier
    participant P as Prover
    P->>V: commit(m1..mk)
    Note over V,P: timed phase, one bit per round
    loop i = 1..k
        V->>P: alpha_i (random)
        P->>V: beta_i = alpha_i XOR m_i
        Note left of V: record round-trip time
    end
    P->>V: open(m1..mk), Sign_P(alpha_1 beta_1 ... alpha_k beta_k)
    Note left of V: accept if all bits match and max RTT within bound
```

The commitment stops a dishonest prover from choosing $m_i$ after seeing challenges; the XOR forces each response to depend on a challenge it could not predict. A relay attacker who answers early must guess either $\alpha_i$ or $\beta_i$:

$$
\Pr[\text{mafia fraud succeeds}] = \left(\tfrac{1}{2}\right)^{k}
$$

*Plain English:* each round is a coin the attacker must call correctly before it lands. *Worked example:* $k = 32$ rounds gives $2^{-32} \approx 2.3 \times 10^{-10}$ per attempt; an attacker trying once a second would expect to wait about 136 years.

### Hancke-Kuhn: Precompute Two Registers

Hancke and Kuhn moved all the cryptography before the timed phase ([SecureComm 2005](https://www.rfidblog.org.uk/RFIDdistancebound-Securecomm2005.pdf)). The verifier sends a fresh nonce $N_V$; both sides compute $h(K, N_V)$, a $2n$-bit pseudorandom string split into registers $R^0$ and $R^1$. In round $i$, the verifier sends challenge bit $C_i$ and the prover returns $R^{C_i}_i$, an asynchronous lookup, and discards the other bit. No final message is needed, so the scheme tolerates noise by accepting if at least $k$ of $n$ answers are correct.

The price is guessing odds. An attacker can query the prover early with a guessed challenge: right half the time, giving the correct response; otherwise it learns the wrong register bit and must guess, which is right half the time again.

$$
\Pr[\text{mafia fraud succeeds}] = \left(\tfrac{3}{4}\right)^{n}, \qquad n \ge \frac{s \ln 2}{\ln(4/3)} \text{ rounds for } 2^{-s} \text{ security}
$$

*Plain English:* each round leaks a little, so you need about 2.4 times as many rounds as Brands-Chaum for the same security. *Worked example:* for $2^{-20}$, Brands-Chaum needs 20 rounds; Hancke-Kuhn needs $20 \times 0.693 / 0.288 \approx 48.2$, so 49 rounds. The paper suggests $n$ and key lengths comparable to symmetric keys, 80 to 256 bits, and points out that ISO 14443's roughly 300 kHz data bandwidth gives only kilometre-scale resolution, so the fast phase needs a separate UWB channel.

### Every Nanosecond at the Prover Is 15 cm

The verifier must subtract $t_{\text{proc}}$, so any part of it the prover can shorten is distance it can steal. A dishonest prover that answers 1 ns faster than declared appears 15 cm closer. Rasmussen and Čapkun's CRCS prover reflects the challenge signal back without demodulating it, shifting it to one of two channels at ±500 MHz around a 3.5 GHz carrier according to its committed bit; it measured an average of about 913 ps (σ about 61 ps), bounding a malicious prover's gain to about 15 cm ([USENIX Security '10](https://usenix.org/event/sec10/tech/full_papers/Rasmussen.pdf)). The paper's point: XOR, which earlier designs chose because it looked fast, needs an ADC and demodulation that cost about 170 ns, or 25 m.

### Distance Hijacking and Binding Identity

The Brands-Chaum signature covers the challenges and responses but not *who produced them*. A dishonest far prover P relays the exchange between the verifier and an honest near prover P′, jams P′'s final signed message, re-signs the same transcript with P's key, and the verifier credits P with P′'s distance ([Cremers et al.](https://www.cs.ox.ac.uk/files/6488/distance-hijacking.pdf)). The paper found Brands-Chaum, CRCS, MAD and others vulnerable; Hancke-Kuhn derivatives resist in isolation but can be hijacked when several protocols share keys.

The fix is **explicit linking**: put an identity-bound, integrity-protected value into the fast-phase responses themselves, such as $\alpha_i \oplus h(P, N_P)$ or $\alpha_i \oplus \text{MAC}$. The naive $\alpha_i \oplus N_P \oplus P$ fails: an attacker whose identity differs in $k$ bits succeeds with probability $2^{-k}$. The general lesson matches [[Byzantine Fault Tolerance|BFT]] protocol design: a signature proves authorship of bytes, not participation in the event that produced them.

### The Physical Layer: Early-Detect and Late-Commit

A "bit" on the air is a symbol with duration. A receiver integrates energy over the whole symbol; an attacker with better hardware doesn't have to ([Clulow et al., ESAS 2006](https://www.rfidblog.org.uk/esas2006-distance.pdf)):

- **Early detect:** a high-SNR attacker decides the challenge bit from the first fraction of its symbol and starts responding before it has ended.
- **Late commit:** the attacker starts transmitting a response symbol with little energy and pushes most of it into the end, once it knows the right value. The honest receiver's integrator sees the right total.

*Worked example:* a MICA2 mote at 38.4 kbit/s has 26 µs bits, about 7.8 km of light travel per bit, so bit-level tricks alone can shift a bound by kilometres, many times the mote's 300 m range. The design rules that follow: radio-speed medium, single-bit responses with no error correction in the timed phase, the shortest possible symbols (narrow UWB pulses), and tolerance for bit errors.

UWB-PR applies this at the pulse level: it permutes pulses across several bits with a secret per-frame permutation and blinds polarities with a secret mask, so early detection gets nothing to work with ([Singh, Leu, Čapkun, NDSS 2019](https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_06B-2_Singh_paper.pdf)). Its prototype reached 93 m line of sight with 10 cm precision using 16 pulses per bit, and simulated attack success of at most about $4.5 \times 10^{-5}$ (single-power attacker) and $1.1 \times 10^{-3}$ (multi-power attacker) per attempt for that configuration.

### UWB HRP and the Scrambled Timestamp Sequence

IEEE 802.15.4z (published 2020) added the **scrambled timestamp sequence (STS)** to the high-rate pulse (HRP) UWB PHY: pulse polarities generated by AES-128 in counter mode from a 128-bit key set by a higher layer, in segments of $K_{\text{sts}} \times 512$ chips with $K_{\text{sts}} \in \{16, 32, 64, 128, 256\}$, chip time about 2 ns ([Luo et al., Apple](https://arxiv.org/pdf/2312.03964)). Because the STS is unpredictable, no outsider can transmit a valid copy that arrives *earlier* than the real one ([Leu et al.](https://ar5iv.labs.arxiv.org/html/2111.05313)).

Ranging runs as **two-way ranging (TWR)**. In single-sided TWR, the initiator measures $T_{\text{round}}$ and subtracts the responder's reported $T_{\text{reply}}$:

$$
\hat{t}_{\text{ToF}} = \frac{T_{\text{round}} - T_{\text{reply}}}{2}
$$

Double-sided TWR runs two exchanges (three messages when responses double as requests) to cancel clock offset ([Leu et al.](https://ar5iv.labs.arxiv.org/html/2111.05313)).

The receiver's real job is **leading-edge detection**: correlate the STS against the expected sequence, get a channel impulse response with several multipath peaks, and search back from the strongest peak for the earliest one above a threshold, because in a cluttered room the direct path is often weaker than a reflection. That threshold is the security parameter. Apple's reference receiver accepts a candidate tap if a saturated correlation statistic exceeds $\gamma$, with false acceptance bounded by

$$
\Pr[\text{false early peak}] \le e^{-\gamma^2/2}, \qquad \gamma = \sqrt{2 \ln (1/\rho)}
$$

*Plain English:* a stricter threshold makes a fake early peak exponentially less likely but also makes a weak real direct path harder to see. *Worked example:* for $\rho = 10^{-6}$ (FiRa's medium level), $\gamma \approx 5.26$; for $\rho = 2^{-48}$ (FiRa's high level), $\gamma = \sqrt{96 \ln 2} \approx 8.16$, and the paper still detects the first path with over 99% probability when its SNR is above -20 dB. The same paper says plain CIR thresholding (a tap above roughly 3σ) is "not recommended" for secure ranging, and that devices should not adjust their clocks from the received waveform ([Luo et al.](https://arxiv.org/pdf/2312.03964)).

### Ghost Peak: Attacking the Receiver, Not the Crypto

Ghost Peak doesn't try to guess the STS. It **overshadows** the victim's packet with its own packet carrying a random STS, sent with a weak preamble (so it doesn't trigger a new reception) and strong STS pulses, timed to land just before the real packet. The resulting noise in the correlation is misread as an early copy of the legitimate signal ([Leu et al.](https://ar5iv.labs.arxiv.org/html/2111.05313)). Results: the first over-the-air attack on 802.15.4z, against pairs of Apple U1 chips and U1 talking to NXP and Qorvo chips, reducing 12 m to 0 m with success up to 4% per attempt, using a $65 off-the-shelf device and no keys ([arXiv 2111.05313](https://arxiv.org/abs/2111.05313)).

Why 4% is a lot: access control has to decide in under a second and can be retried, so an attacker who wins one ranging round in 25 gets in within seconds. The paper's broader point is that "lax thresholds are necessary to accept legitimate early copies in challenging multi-path environments", a fundamental trade-off between security and performance. Apple's later analysis says random-sequence attacks like Ghost Peak create early peaks at *random* positions and cannot place one at a chosen position, while its own adaptive attack could, placing a fake peak 16 taps before the true first path in simulation ([Luo et al.](https://arxiv.org/pdf/2312.03964)). A 2025 preprint proposes randomizing the reply delay in double-sided TWR so the attacker can't time its overshadowing; on Qorvo DW3110 chips it cut success from 60.67% to 0% in one receiver mode over 10,000 attempts ([Gou et al.](https://www.arxiv.org/pdf/2406.06252)).

### Clocks Break Two-Way Ranging Too

Two-way ranging needs no shared clock, but it still trusts each side's *rate*. In single-sided TWR the responder's $T_{\text{reply}}$ is measured on its clock, and a frequency offset turns into a distance error. Anliker, Camurati and Čapkun's **Mix-Down** attack replays the responder's reply on a shifted carrier that looks like a strongly negative clock drift; the initiator's carrier-offset-based drift correction then concludes the responder's clock is slow and subtracts too much from the round trip. Only the frequency changes, not the content, so the STS doesn't help. It reduced 10 m to about 0 m on Qorvo DWM3000EVB boards ([USENIX Security '23](https://www.usenix.org/conference/usenixsecurity23/presentation/anliker), [arXiv](https://ar5iv.labs.arxiv.org/html/2305.09433)).

$$
\Delta d \approx \frac{c \cdot e \cdot T_{\text{reply}}}{2}
$$

*Plain English:* a relative clock error $e$ applied to the reply time is half-converted into distance. *Worked example:* standard-compliant clocks may each be off by ±20 ppm, so $e = 40$ ppm; with a 2 ms reply time, $40 \times 10^{-6} \times 2 \times 10^{-3} = 80$ ns, halved to 40 ns, which is 12 m. That is in line with the paper's figure for the same settings, about 12 m on average and about 24 m in the attacker's best case. Their **Stretch-and-Advance** attack, which exploits drift across long multi-millisecond messages and later resynchronizations, showed the then-proposed 802.15.4ab ranging allowed reductions of over 90 m analytically; they proposed a DS-TWR countermeasure and recommended it for 802.15.4ab.

This is the ranging version of a lesson from [[Clock Synchronization]] and [[Time in Virtual Machines]]: an adversary who can bias your notion of a second can move every interval you measure.

### Bluetooth Channel Sounding

Bluetooth Core 6.0 (adopted 2024, announced 3 September 2024) added Channel Sounding with **phase-based ranging (PBR)** as the primary method, for centimetre accuracy, and **round-trip time (RTT)** as a secondary method described as distance bounding against relay attacks ([Bluetooth SIG](https://www.bluetooth.com/press/bluetooth-channel-sounding/)). PBR measures phase differences across many tones, which is accurate but not secure on its own; earlier work had already shown distance-decreasing attacks on it ([Anliker et al.](https://arxiv.org/html/2605.10632v1)). RTT on a 1 or 2 MHz narrowband PHY has wide symbols, which is the early-detect/late-commit problem again.

Core 6.2 (2025) added a discrete Fourier transform (DFT) based detector against an amplitude-based ranging attack ([Hackster](https://www.hackster.io/news/bluetooth-core-6-2-improves-performance-protects-against-amplitude-based-ranging-attacks-5eec9678b050)). The SIG disclosed those amplification-based attacks in November 2025 ([Anliker et al.](https://arxiv.org/html/2605.10632v1)). Then Anliker, Coppola, Camurati and Čapkun (WiSec '26, arXiv May 2026) used a **negative group delay** filter that advances the received signal so the cross-correlation peaks early. In simulation against Core 6.2 they got mean reductions around 17 to 19 m (up to 18 m, about 60 ns, in the abstract's terms) on the LE 1M and 2M PHYs, and about 20 m with a commercial-component prototype on 1 MHz packets. The spec's NADM metrics could not reliably separate the attack from channel noise; the DFT metric catches their separate temporal-masking attack because GFSK has a constant envelope, and against NGD they instead suggest sharper symbol transitions or frequency stitching. Their conclusion: combining PBR with RTT does not reliably secure Channel Sounding, since PBR has its own distance-decreasing attacks ([arXiv 2605.10632](https://arxiv.org/html/2605.10632v1)).

### From One Distance to a Position: Verifiable Multilateration

Distance bounding gives an *upper* bound to one verifier. Čapkun and Hubaux combine three or more: each verifier runs distance bounding, the system estimates a position, and accepts it only if the distances are consistent and the position lies inside a triangle of verifiers ([IEEE JSAC, Feb 2006](https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf)). A device can only make itself look farther from each verifier. Moving to any other point inside the triangle means getting closer to at least one vertex, which it cannot fake, so the check fails. Outside the triangle there is no such guarantee, and colluding or cloned devices can spread out and defeat it; [[Secure Localization and Position Verification]] covers that colluding-prover limit, hidden and mobile verifiers, and internet-scale versions. Francillon et al. propose the same thing in a car: three in-cabin nodes running RF distance bounding to confirm the key is inside ([NDSS 2011](https://www.s3.eurecom.fr/docs/ndss11_francillon.pdf)).

*Worked example:* verifiers at the corners of a 10 m triangle; a phone at the centroid (about 5.8 m from each) wants to appear 1 m from verifier A to trigger an "inside the driver's door" rule. It would have to shrink its distance to A by about 4.8 m. It can enlarge distances to B and C, but not shrink A's, so the claimed point is rejected.

### The Same Rule in Clock Synchronization and GNSS

The invariant "an attacker can add delay but never remove it" shows up wherever two-way timing is used:

- **Network time.** An NTP or NTS client computes offset and round-trip delay $\delta$ from four timestamps. An on-path attacker who holds packets can pull the offset estimate by up to $\delta/2$ but cannot make the honest error bound wrong, because the bound grows with $\delta$; RFC 8915 caps delay attacks at half the round-trip delay ([RFC 8915](https://www.rfc-editor.org/rfc/rfc8915), worked through in [[Securing Time]]). That is distance bounding with time instead of metres.
- **Bounded-uncertainty clocks.** [[Time and Clocks|TrueTime-style]] intervals and [[Clock-Assisted Consensus]] stay safe under delay for the same reason; the danger is a server that *lies about* its bound, the analogue of a prover lying about $t_{\text{proc}}$.
- **GNSS.** Signal authentication (Galileo SAS, Chimera) proves the ranging code is real but not when it was emitted. A meaconer adding 10 µs to all satellites shifts a receiver's clock by 10 µs with every signature valid. Without a two-way channel, the only fix is a local clock good to better than the delay you want to detect ([[Signal-Level GNSS Authentication]]). Two-way satellite time transfer, and terrestrial two-way systems like [[White Rabbit and Sub-Nanosecond Timing|White Rabbit]] and [[PTP in Practice|PTP]], get delay bounds because they are two-way, though asymmetric path delay remains their equivalent of $t_{\text{proc}}$ uncertainty.

### The Options Side by Side

| Technology | Mode | What it measures | Relay-resistant? | Known distance-reduction attacks | Sources |
|---|---|---|---|---|---|
| LF/UHF passive keyless entry | Challenge-response, ms-scale timing | Field strength, coarse latency | No (35 µs to 20 ms tolerated) | Cable and wireless relays, 2011 | [Francillon et al.](https://www.s3.eurecom.fr/docs/ndss11_francillon.pdf) |
| BLE RSSI and latency | Connection timing | Signal strength | No | Link-layer relay, +8 ms, 2022 | [NCC Group](https://nccgroup.com/us/research-blog/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks) |
| Bluetooth CS PBR | Two-way, phase | Phase slope across tones | Not by itself | Phase manipulation (per Anliker et al.) | [Anliker et al. 2026](https://arxiv.org/html/2605.10632v1) |
| Bluetooth CS RTT | Two-way, 1 to 2 MHz symbols | Time of flight | Partly | NGD advance, ~18 to 20 m, 2026; amplification, disclosed Nov 2025 | [Anliker et al. 2026](https://arxiv.org/html/2605.10632v1) |
| UWB HRP with STS (802.15.4z) | Two-way, ~2 ns pulses, AES-CTR STS | Time of flight, leading edge | Yes, if the receiver is strict | Ghost Peak (4%, 12 m to 0 m), Mix-Down (10 m to 0 m) | [Leu et al.](https://arxiv.org/abs/2111.05313), [Anliker et al. 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/anliker) |
| UWB-PR (research) | Two-way, reordered and blinded pulses | Time of flight | Yes | Ideal advance about 1 m (paper gives 1.2 m and "less than 1 m"); distance fraud not covered | [Singh et al.](https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_06B-2_Singh_paper.pdf) |
| GNSS (even with SAS or Chimera) | One-way broadcast | Pseudorange | No | Meaconing, per-satellite relay, SCER | [Motallebighomi et al.](https://arxiv.org/pdf/2204.11641) |

## ***Where It Is Now***

---

*As of December 13, 2026: UWB with 802.15.4z's STS is the deployed answer to relay attacks on digital car keys; its successor 802.15.4ab has not been published; Bluetooth Channel Sounding is spreading but its secure-ranging mode is under active attack; and the research consensus is that the receiver's detection logic, not the cipher, is where the security lives.*

- **Digital car keys.** The Car Connectivity Consortium extended Digital Key certification to Bluetooth LE and UWB in March 2025, and 115 vehicle and module products were certified in 2025, including 16 newly certified automakers (among them BMW, Mercedes-Benz, Hyundai, Kia, Volvo, Polestar, NIO and XPENG) and module makers NXP, Qualcomm, TI and Thales ([CCC, Jan 6, 2026](https://www.businesswire.com/news/home/20260106270279/en/CCC-Digital-Key-Certifications-Surged-in-2025-Reinforcing-the-Global-Standard-for-Secure-Vehicle-Access)). This note found no public statement of which receiver thresholds certified products use.
- **IEEE 802.15.4ab.** The IEEE SA project page still lists it as an active PAR (approved 23 September 2021) with no board approval, as read in late November 2026 ([IEEE SA](https://standards.ieee.org/ieee/802.15.4ab/10694/)). ST's January 2026 white paper said the core features were frozen and completion was expected in 2026, listing narrowband assistance, multi-millisecond ranging split into up to 16 fragments with "Ranging Integrity Fragments", up to 30 dB more link budget, and radar sensing; it describes no new ranging-security mechanism beyond 802.15.4z's STS ([ST](https://www.st.com/resource/en/white_paper/whitepaper-ieee-802-15-4ab-unlocking-uwb-potential.pdf)). Whether the final text adopted the Stretch-and-Advance countermeasure is not confirmed here.
- **Bluetooth Channel Sounding.** Core 6.2's DFT detector targets amplitude attacks; the May 2026 NGD paper shows RTT on 1 to 2 MHz PHYs can still be advanced by about 18 to 20 m, and suggests sharper symbol transitions or frequency stitching at a cost in spectral efficiency ([Anliker et al., WiSec '26](https://arxiv.org/html/2605.10632v1)). This note found no SIG response to that paper.
- **Receiver design is the battleground.** Since 2022 the open literature has moved from "is the STS secret" to "is the leading-edge search strict enough": Apple's reference receiver with a $2^{-48}$ false-acceptance target ([Luo et al.](https://arxiv.org/pdf/2312.03964)), randomized reply timing against overshadowing ([Gou et al., rev. May 2025](https://www.arxiv.org/pdf/2406.06252)), and clock-drift-aware DS-TWR ([Anliker et al. 2023](https://ar5iv.labs.arxiv.org/html/2305.09433)).
- **GNSS.** The one-way limit is unchanged: Galileo SAS gave its first authenticated position fix under spoofing in September 2026, and the delay gap still needs local clocks and monitors (see [[Signal-Level GNSS Authentication#Where It Is Now|that note]]).

## ***Trade-offs & Open Problems***

---

*Secure ranging trades availability against security at the receiver threshold, and it protects one distance at a time, from one honest verifier, assuming the hardware on both ends is not cheating.*

- **Security vs multipath.** A strict leading-edge threshold rejects fake early peaks but also misses a weak true direct path behind a body or a car door, giving a distance that is too long (fail closed). Lax thresholds keep the user experience and reopen Ghost Peak. Vendors pick, and the choice is rarely public.
- **Per-attempt odds vs retries.** A 4% or even $10^{-3}$ per-attempt success is small for a one-shot protocol and large for a car that re-ranges every few hundred milliseconds; rate limiting failed rangings is as important as the waveform.
- **Prover honesty.** Everything above against distance fraud assumes the prover's $t_{\text{proc}}$ is fixed and honest. A phone whose UWB firmware is compromised can answer early. Tamper resistance, or protocols designed against terrorist fraud, cost hardware or rounds.
- **Narrowband radios.** Bluetooth's appeal is that it is everywhere; its symbols are hundreds of times longer than UWB pulses, which is the early-detect/late-commit problem in its purest form. Whether PBR plus RTT plus detectors can ever reach UWB's guarantees is open.
- **Clock trust inside two-way ranging.** Two-way ranging removes the need for synchronized clocks but not for honest *rates*; drift compensation driven by the received signal is an attack surface.
- **One verifier is not a position.** Distance bounding proves "within d of me". Proving a *location* needs several verifiers surrounding the device, and colluding devices break even that (see [[Secure Localization and Position Verification]]).
- **Broadcast stays one-way.** No protocol trick gives a GNSS receiver a two-way channel. Delay detection there depends on independent clocks, a theme shared with [[Securing Time]] and [[Verifiable Delay Functions and Randomness Beacons|other designs that rest on time passing]].
- **Formal verification of timing.** Symbolic tools can find logical flaws like distance hijacking, but the physical-layer attacks (overshadowing, NGD, drift) are outside their models; combining the two is still research.

## ***Resources***

---

*Start with Brands-Chaum and Hancke-Kuhn for the protocol idea, Clulow et al. for why the radio matters, then Ghost Peak and the 2023 clock paper for deployed UWB, and the 2026 Bluetooth paper for the newest radio.*

**Protocols and theory**
- [Distance-Bounding Protocols](https://link.springer.com/chapter/10.1007%252F3-540-48285-7_30): Brands and Chaum, EUROCRYPT '93 (LNCS 765, 1994).
- [An RFID Distance Bounding Protocol](https://www.rfidblog.org.uk/RFIDdistancebound-Securecomm2005.pdf): Hancke and Kuhn, SecureComm 2005.
- [So Near and Yet So Far: Distance-Bounding Attacks in Wireless Networks](https://www.rfidblog.org.uk/esas2006-distance.pdf): Clulow, Hancke, Kuhn, Moore, ESAS 2006.
- [Distance Hijacking Attacks on Distance Bounding Protocols](https://www.cs.ox.ac.uk/files/6488/distance-hijacking.pdf): Cremers, Rasmussen, Schmidt, Čapkun, IEEE S&P 2012.
- [Security of Distance-Bounding: A Survey](https://cs.ox.ac.uk/publications/publication10954-abstract.html): Avoine et al., ACM Computing Surveys 51(5), 2018.
- [Secure Positioning in Wireless Networks](https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf): Čapkun and Hubaux, IEEE JSAC 24(2), 2006.

**Radios and implementations**
- [Realization of RF Distance Bounding](https://usenix.org/event/sec10/tech/full_papers/Rasmussen.pdf): Rasmussen and Čapkun, USENIX Security 2010.
- [UWB with Pulse Reordering](https://www.ndss-symposium.org/wp-content/uploads/2019/02/ndss2019_06B-2_Singh_paper.pdf): Singh, Leu, Čapkun, NDSS 2019.
- [Secure Ranging with IEEE 802.15.4z HRP UWB](https://arxiv.org/pdf/2312.03964): Luo et al. (Apple).
- [Bluetooth Channel Sounding announcement](https://www.bluetooth.com/press/bluetooth-channel-sounding/): Bluetooth SIG, 3 September 2024.
- [IEEE 802.15.4ab: unlocking UWB potential](https://www.st.com/resource/en/white_paper/whitepaper-ieee-802-15-4ab-unlocking-uwb-potential.pdf): STMicroelectronics, January 2026; [IEEE SA project page](https://standards.ieee.org/ieee/802.15.4ab/10694/).

**Attacks**
- [Relay Attacks on Passive Keyless Entry and Start Systems in Modern Cars](https://www.s3.eurecom.fr/docs/ndss11_francillon.pdf): Francillon, Danev, Čapkun, NDSS 2011.
- [Tesla BLE phone-as-a-key passive entry vulnerable to relay attacks](https://nccgroup.com/us/research-blog/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks): NCC Group, May 2022.
- [Ghost Peak: Practical Distance Reduction Attacks Against HRP UWB Ranging](https://arxiv.org/abs/2111.05313): Leu, Camurati, Heinrich, Roeschlin, Anliker, Hollick, Čapkun, Classen, USENIX Security 2022 ([full text](https://ar5iv.labs.arxiv.org/html/2111.05313)).
- [Time for Change: How Clocks Break UWB Secure Ranging](https://www.usenix.org/conference/usenixsecurity23/presentation/anliker): Anliker, Camurati, Čapkun, USENIX Security 2023 ([full text](https://ar5iv.labs.arxiv.org/html/2305.09433)).
- [Security Analysis of Time-of-Arrival Estimation via Cross-Correlation under Narrow-Band Conditions](https://arxiv.org/html/2605.10632v1): Anliker, Coppola, Camurati, Čapkun, WiSec 2026.
- [Cryptography Is Not Enough: Relay Attacks on Authenticated GNSS Signals](https://arxiv.org/pdf/2204.11641): Motallebighomi et al., 2022.

**Defences and status**
- [Resilient Random Time-hopping Reply against Distance Attacks in UWB Ranging](https://www.arxiv.org/pdf/2406.06252): Gou, Yu, Wu, preprint rev. May 2025.
- [Bluetooth Core 6.2 protects against amplitude-based ranging attacks](https://www.hackster.io/news/bluetooth-core-6-2-improves-performance-protects-against-amplitude-based-ranging-attacks-5eec9678b050): Hackster, 2025.
- [CCC Digital Key certifications surged in 2025](https://www.businesswire.com/news/home/20260106270279/en/CCC-Digital-Key-Certifications-Surged-in-2025-Reinforcing-the-Global-Standard-for-Secure-Vehicle-Access): Car Connectivity Consortium, January 2026.
- [RFC 8915: Network Time Security for NTP](https://www.rfc-editor.org/rfc/rfc8915): §8.6 on delay attacks.

## ***Related Notes***

---

*Distance bounding is the two-way counterpart of the broadcast authentication notes, and the physical cousin of the delay bounds in clock synchronization.*

- [[Signal-Level GNSS Authentication]]: one-way ranging, where authenticated but delayed signals still verify.
- [[Broadcast Authentication and Delayed Key Disclosure]]: TESLA and OSNMA, freshness from loose clocks when there is no challenge.
- [[Securing Time]]: delay attacks on NTP, NTS and PTP, capped at half the round trip for the same reason relays can't shrink distance.
- [[Clock Synchronization]], [[PTP in Practice]] and [[White Rabbit and Sub-Nanosecond Timing]]: two-way time transfer and its asymmetry problem.
- [[Time in Virtual Machines]]: another place where a biased clock rate moves every measured interval.
- [[Time and Clocks]] and [[Clock-Assisted Consensus]]: systems that stay safe under delay as long as uncertainty bounds are honest.
- [[Failure Models]] and [[Byzantine Fault Tolerance]]: the adversary models, extended here with geometry.
- [[Secure Localization and Position Verification]]: from one distance bound to a verified position, and why colluding provers make it hard.
- [[Verifiable Delay Functions and Randomness Beacons]]: another design whose security rests on time passing.
- [[Cryptography]]: the AES, MACs and signatures used around the timed phase.
