---
aliases:
  - TESLA
  - TESLA Broadcast Authentication
  - muTESLA
  - μTESLA
  - Delayed Key Disclosure
  - Multicast Source Authentication
  - OSNMA
tags:
  - distributed-systems
  - coordination
  - messaging
  - cryptography
  - broadcast
  - gnss
  - sensor-networks
  - time
status: complete
sources:
  - https://www.rfc-editor.org/rfc/rfc4082.html
  - https://people.eecs.berkeley.edu/%7Etygar/papers/Efficient_authentication_signing_multicast.pdf
  - https://users.ece.cmu.edu/~adrian/projects/tesla-ndss/index.html
  - https://css.csail.mit.edu/6.566/2015/readings/spins.pdf
  - https://people.cs.vt.edu/~wjlou/htmls/teaching/CS6204-F11/files/MutiTesla-liu.pdf
  - https://crypto.stanford.edu/~dabo/abstracts/mmac.html
  - https://eprint.iacr.org/2002/014
  - https://nds2.ccs.neu.edu/papers/wisec2009.pdf
  - https://www.euspa.europa.eu/sites/default/files/2024-03/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf
  - https://www.gsc-europa.eu/node/7775
  - https://www.euspa.europa.eu/newsroom-events/news/galileo-osnma-day-2026
  - https://arxiv.org/pdf/2312.11080
  - https://arxiv.org/pdf/2403.14739
  - https://arxiv.org/abs/2407.13386
  - https://arxiv.org/html/2501.09246v1
  - https://www.arxiv.org/pdf/2602.05517
  - https://arxiv.org/pdf/2608.01901
  - https://web.stanford.edu/group/scpnt/gpslab/pubs/theses/Neish-Thesis-Final.pdf
  - https://www.icao.int/sites/default/files/airnavigation/CNS/Draft-SARPs.pdf
  - https://datatracker.ietf.org/doc/html/draft-moskowitz-tesla-update-gnss-sbas-01
  - https://datatracker.ietf.org/doc/draft-moskowitz-rfc4082-update/
  - https://www.gps.gov/sites/default/files/2026-04/Lawrence%20CGSIC%20Apr%202026%20FAA%20Navigation%20Programs_Final.pdf
created: 2026-12-12
updated: 2026-12-13
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why a Shared MAC Key Fails|Why a Shared MAC Key Fails]]
    - [[#One-Way Key Chains|One-Way Key Chains]]
    - [[#Time as the Source of Asymmetry|Time as the Source of Asymmetry]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#TESLA Step by Step|TESLA Step by Step]]
    - [[#The Safety Check|The Safety Check]]
    - [[#Bootstrapping, Interval and Delay|Bootstrapping, Interval and Delay]]
    - [[#muTESLA and Multilevel Chains for Sensor Networks|muTESLA and Multilevel Chains for Sensor Networks]]
    - [[#OSNMA: TESLA in Galileo's Spare Bits|OSNMA: TESLA in Galileo's Spare Bits]]
    - [[#SBAS Authentication for Aviation|SBAS Authentication for Aviation]]
    - [[#Delayed Checksums for Coded Data|Delayed Checksums for Coded Data]]
    - [[#Delayed Disclosure at the Signal Level|Delayed Disclosure at the Signal Level]]
    - [[#The Options Side by Side|The Options Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Broadcast authentication lets one sender prove to many receivers that a packet is really theirs, cheaply enough to do it for every packet. TESLA gets there with only hashes and MACs by making time do the work of a public key: the sender MACs a packet with a key it will reveal later, and receivers accept the packet only if it arrived before that key could have been public.*

- **The job:** one sender, many receivers, a lossy one-way channel and very little bandwidth (a GNSS satellite, a sensor-network base station, a multicast video stream). A per-packet digital signature is too big or too slow; a shared MAC key lets any receiver forge packets for the others.
- **The trick:** the sender builds a one-way hash chain of keys, uses key $K_i$ to MAC packets in time interval $i$, and discloses $K_i$ only $d$ intervals later. Before disclosure only the sender knows $K_i$ (asymmetry); after disclosure anyone can check that $K_i$ hashes back to an earlier trusted key ([RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html)).
- **The price:** receivers need loose time synchronization (an upper bound on how far behind the sender they are), they must buffer packets until the key arrives, and there is no non-repudiation. One ordinary signature on the chain's anchor is still needed to bootstrap.
- **Where it runs:** Galileo's **OSNMA**, operational since 24 July 2025, authenticates navigation data this way, with 30 s subframes, keys disclosed one subframe later and a required receiver time error under 15 s ([OSNMA Receiver Guidelines v1.3](https://www.euspa.europa.eu/sites/default/files/2024-03/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf)). ICAO's draft SBAS authentication for aviation is also TESLA-based. μTESLA put the same idea on 8-bit sensor motes in 2001.
- **As of December 12, 2026:** the open problems are about time, not cryptography. A TESLA-protected GNSS receiver cannot use GNSS to set its own clock, and published attacks on OSNMA receivers work by manipulating the receiver's time or replaying real signals within the allowed window ([Wang et al., 2025](https://arxiv.org/html/2501.09246v1)). The hash-and-MAC core is considered quantum-safe; the signed anchor (ECDSA in OSNMA, Ed25519 in the SBAS draft) is not.

## ***The Problem***

---

*Point-to-point authentication is solved: two parties share a key and MAC everything. Broadcast breaks that, because every receiver holds the key, and the obvious fix (sign every packet) costs more bandwidth and CPU than many broadcast channels have.*

Picture the senders this note is about:

| Sender | Receivers | What makes it hard |
|---|---|---|
| A multicast video or market-data feed | Thousands of subscribers | Thousands of packets per second, packet loss, no retransmission |
| A sensor-network base station | Hundreds of motes with 512 bytes of RAM | 10 kbps radio, 30-byte packets, no room for public-key crypto ([SPINS](https://css.csail.mit.edu/6.566/2015/readings/spins.pdf)) |
| A GNSS satellite | Every receiver on Earth | Spare capacity of tens of bits per page, broadcast only, no back channel, receivers that cold-start with no state |
| An SBAS satellite (aviation corrections) | Aircraft | 250-bit messages every second, strict time-to-alert, safety-of-life certification |

Three requirements pull against each other:

- **Source authentication:** a receiver must know the packet came from the sender, not from another receiver or an outsider. In a [[Byzantine Fault Tolerance|Byzantine]] setting, other receivers are exactly the attackers to worry about.
- **Low overhead:** in 2000, a dedicated server could make about 100 RSA-1024 signatures per second, each 128 bytes ([Perrig et al., S&P 2000](https://people.eecs.berkeley.edu/%7Etygar/papers/Efficient_authentication_signing_multicast.pdf)). Modern curves are faster and smaller, but a 64-byte Ed25519 or ECDSA signature still does not fit in a 216-bit SBAS data field ([Neish, 2020](https://web.stanford.edu/group/scpnt/gpslab/pubs/theses/Neish-Thesis-Final.pdf)), and post-quantum signatures are kilobytes ([Junquera-Sánchez et al., 2024](https://arxiv.org/pdf/2312.11080)).
- **Loss tolerance:** schemes that chain packets together (hash each packet into the next) fail when the chain breaks, and broadcast channels drop packets with no retransmission.

This is a different problem from [[Reliable Broadcast]], which makes correct nodes *agree* on what a possibly faulty sender said. Broadcast authentication only answers "did this packet come from that sender, unmodified?"; it does not stop a sender from equivocating.

## ***Foundations***

---

*Three ideas carry the whole note: why plain MACs cannot authenticate a broadcast, how a hash chain lets a sender commit to many future keys at once, and how a delay turns a symmetric key into a temporarily private one.*

### Why a Shared MAC Key Fails

A MAC (see [[Cryptography]]) proves the packet came from *someone who holds the key*. In a broadcast group everyone holds the key, so any receiver can forge packets "from the sender" to every other receiver. Giving each receiver its own key means one MAC per receiver per packet. Boneh, Durfee and Franklin proved there is no clever way around this: "one cannot build a short collusion resistant multicast MAC without relying on digital signatures" ([Eurocrypt 2001](https://crypto.stanford.edu/~dabo/abstracts/mmac.html)). TESLA does not contradict the bound; it escapes it by adding an assumption the bound does not make, namely loosely synchronized clocks.

### One-Way Key Chains

Pick a random final key $K_N$ and a one-way function $F$ (built from a hash or PRF). Compute backwards:

$$K_{i} = F(K_{i+1}), \qquad K_0 = F^{N}(K_N)$$

*Plain English:* each key is the hash of the next one. Publishing $K_0$ commits the sender to the whole chain, but because $F$ is one-way, nobody can compute $K_1$ from $K_0$. When the sender later reveals $K_5$, anyone can check it by hashing it five times and comparing with $K_0$, and if packets carrying $K_3$ and $K_4$ were lost, those keys can be recomputed from $K_5$ ([RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html)).

*Worked example:* a chain of length 4: the sender picks $K_4$, computes $K_3 = F(K_4)$, $K_2 = F(K_3)$, $K_1 = F(K_2)$, $K_0 = F(K_1)$, and signs $K_0$ once. A receiver that missed the disclosure of $K_2$ but receives $K_3$ checks $F(F(F(K_3))) = K_0$ and gets $K_2 = F(K_3)$ and $K_1 = F(K_2)$ for free.

TESLA derives a separate MAC key from each chain key, $K'_i = F'(K_i)$, so the same value is never used both as a chain link and as a MAC key ([RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html)).

### Time as the Source of Asymmetry

A digital signature is asymmetric because the signing key is never revealed. TESLA's MAC key is revealed, just *late*. While $K_i$ is still secret, a valid MAC under $K'_i$ could only have come from the sender. After $K_i$ is public, anyone can produce such MACs. So the receiver has to know, for each packet, that it arrived before $K_i$ could have been disclosed. That needs an upper bound on the sender's current time, which is why TESLA requires **loose time synchronization**: not tight agreement, just a known maximum by which the receiver's clock can lag the sender's ([Perrig et al., S&P 2000](https://people.eecs.berkeley.edu/%7Etygar/papers/Efficient_authentication_signing_multicast.pdf)). The same dependency shows up wherever time is used as a security input; see [[Securing Time]] and [[Clock Synchronization]].

## ***How We Got Here***

---

*Stream signing came first and was too heavy; TESLA (2000) swapped signatures for timed key disclosure; sensor networks and then satellite navigation became its main users, and the 2020s work is about fitting it into tiny broadcast budgets and defending its clock assumption.*

```mermaid
timeline
    title Broadcast authentication with delayed disclosure
    2000 : TESLA and EMSS (Perrig, Canetti, Tygar, Song)
    2001 : Immediate authentication, SPINS muTESLA, Boneh-Durfee-Franklin lower bound
    2002 : HORS short one-time signatures
    2004 : Multilevel muTESLA
    2005 : RFC 4082
    2009 : DART delayed checksums for network coding
    2021 : OSNMA public observation phase
    2025 : OSNMA initial service (24 July), IETF TESLA update drafts for SBAS
    2026 : OSNMA Info Day, attacks on receiver time, SAS simulation studies
```

| Year | Development | Why it mattered | Source |
|---|---|---|---|
| 2000 | **TESLA** and **EMSS** at IEEE S&P. TESLA: one MAC and one hash per packet, 24 bytes of overhead in the prototype (10-byte key, 10-byte truncated HMAC-MD5, 4-byte index), 27,677 packets/s on a 550 MHz PC. EMSS: hash links between packets plus a signature every 100 to 1,000 packets, 20 to 50 bytes per packet. | Showed time asymmetry could replace per-packet signatures, and gave a signature-amortizing alternative for when non-repudiation matters. | [Perrig et al.](https://people.eecs.berkeley.edu/%7Etygar/papers/Efficient_authentication_signing_multicast.pdf) |
| 2001 | **Efficient and Secure Source Authentication for Multicast** (NDSS): immediate authentication of most packets, cheaper concurrent TESLA instances, more DoS resistance. | Addressed TESLA's buffering delay and multi-receiver scaling. | [Perrig et al., NDSS](https://users.ece.cmu.edu/~adrian/projects/tesla-ndss/index.html) |
| 2001 | **SPINS / μTESLA** (MobiCom): TESLA with symmetric bootstrap and one key disclosure per epoch, on 8-bit, 4 MHz motes. | Made broadcast authentication fit sensor networks. | [Perrig et al.](https://css.csail.mit.edu/6.566/2015/readings/spins.pdf) |
| 2001 | **Lower bounds for multicast MACs** (Eurocrypt). | No short collusion-resistant multicast MAC without signatures, so some extra assumption (time) is necessary. | [Boneh, Durfee, Franklin](https://crypto.stanford.edu/~dabo/abstracts/mmac.html) |
| 2002 | **HORS** one-time signatures (ACISP), improving on Perrig's BiBa (CCS 2001). | Hash-only signatures with fast signing and verifying; the signature-based route for broadcast that is also post-quantum. | [Reyzin and Reyzin](https://eprint.iacr.org/2002/014) |
| 2003 to 2004 | **Multilevel μTESLA** (NDSS 2003, ACM TECS 2004). | Removed per-node unicast bootstrapping; chains of chains cover years. | [Liu and Ning](https://people.cs.vt.edu/~wjlou/htmls/teaching/CS6204-F11/files/MutiTesla-liu.pdf) |
| 2005 | **RFC 4082**, TESLA's informational specification. | Fixed the safety test, bootstrapping and DoS guidance used by later designs. | [RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html) |
| 2009 | **DART** delayed checksums for network-coded wireless mesh. | Applied TESLA-style timing to verifying *recoded* packets. | [Dong, Curtmola, Nita-Rotaru](https://nds2.ccs.neu.edu/papers/wisec2009.pdf) |
| 2020 | Stanford dissertation on TESLA for SBAS L5: 115-bit keys and 30-bit MACs in a 216-bit field, salted chains. | Detailed design for aviation's very short messages. | [Neish](https://web.stanford.edu/group/scpnt/gpslab/pubs/theses/Neish-Thesis-Final.pdf) |
| 2021 to 2025 | OSNMA public observation (2021), SIS ICD v1.1 (October 2023), Receiver Guidelines v1.3 (January 2024), initial service 24 July 2025. | First TESLA deployment at planetary scale. | [GSC documents in force](https://www.gsc-europa.eu/node/7775), [EUSPA](https://www.euspa.europa.eu/newsroom-events/news/galileo-osnma-day-2026) |
| 2025 | IETF individual drafts to update RFC 4082 for GNSS SBAS (Moskowitz and Canetti, November and December 2025; both now expired). | Brought SHA-2/SHA-3, KMAC and MAC aggregation into the TESLA spec. | [draft -sbas-01](https://datatracker.ietf.org/doc/html/draft-moskowitz-tesla-update-gnss-sbas-01), [rfc4082-update](https://datatracker.ietf.org/doc/draft-moskowitz-rfc4082-update/) |

## ***How It Works***

---

*The core protocol fits on one page; the interesting engineering is in choosing the interval and delay, bootstrapping receivers, and squeezing keys and MACs into channels that carry a few dozen spare bits.*

### TESLA Step by Step

Sender setup ([RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html)):

1. Split time into intervals of length $T_{int}$ starting at $T_0$.
2. Build a key chain $K_0 \dots K_N$ and derive MAC keys $K'_i = F'(K_i)$.
3. Choose a disclosure delay of $d$ intervals.
4. Sign a bootstrap message containing $K_0$, $T_0$, $T_{int}$, $N$ and $d$ (any signature scheme; the only signature in the protocol).

Each packet sent in interval $i$ carries: the message $M$, the index $i$, $\mathrm{MAC}_{K'_i}(M)$, and the disclosed key $K_{i-d}$.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    Note over S,R: Bootstrap: signed (K0, T0, Tint, N, d), time sync gives bound Dt
    S->>R: interval 5: M1, i=5, MAC(K'5, M1), K3
    R->>R: safety check passes, buffer M1
    S->>R: interval 6: M2, i=6, MAC(K'6, M2), K4
    R->>R: K4 hashes to known key, verify buffered interval-4 packets
    S->>R: interval 7: M3, i=7, MAC(K'7, M3), K5
    R->>R: F(K5) = K4, so K5 is authentic, then verify and deliver M1
```

Receiver steps, per packet: (1) run the safety check below and drop unsafe packets; (2) if the packet discloses a new key, check it hashes back to the last authenticated key; (3) use each newly authenticated key to verify buffered packets from its interval and deliver those that pass ([RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html)).

### The Safety Check

Before synchronizing, the receiver learns $D_t$, an upper bound on how far its clock lags the sender's (from an authenticated request-response with the sender, padded by a drift allowance). For a packet that claims interval $i$ and arrives at local time $T$:

$$x = \left\lfloor \frac{T + D_t - T_0}{T_{int}} \right\rfloor, \qquad \text{safe} \iff x < i + d$$

*Plain English:* $T + D_t$ is the latest the sender's clock could read right now, and $x$ is the latest interval the sender could be in. Key $K_i$ is disclosed in interval $i + d$, so if the sender cannot yet have reached interval $i + d$, nobody but the sender knows $K_i$ and the MAC is meaningful ([RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html)). Network delay never enters the check: a slow network makes authentic packets fail the test (they are dropped), but cannot make forged ones pass.

*Worked example:* $T_0 = 0$, $T_{int} = 1$ s, $d = 2$, and the receiver's bound is $D_t = 0.3$ s. A packet claiming $i = 5$ arrives at local time 6.4 s. The sender's clock reads at most 6.7 s, so $x = 6 < 7$: safe, buffer it. If the same packet arrived at 6.8 s, the sender could be at 7.1 s, already in interval 7, where it discloses $K_5$; $x = 7 \not< 7$, so the receiver drops it, because an attacker who saw $K_5$ could have forged it.

### Bootstrapping, Interval and Delay

- **Disclosure delay.** RFC 4082 suggests $d = \lceil 2m / T_{int} \rceil + 1$, where $2m$ bounds the round-trip time, which forces $d \ge 2$; with $d = 1$, packets sent near the end of an interval would arrive after their key ([RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html)).
- **Interval length.** Short intervals mean short authentication delay but long chains and more hashing to catch up after a gap; long intervals mean more buffering. Liu and Ning give the scale: one day of 100 ms intervals is about 6.9 MB of chain at the base station, and a receiver that slept an hour must do about 36,000 PRF steps to catch up ([Multilevel μTESLA](https://people.cs.vt.edu/~wjlou/htmls/teaching/CS6204-F11/files/MutiTesla-liu.pdf)).
- **Lost packets** cost nothing beyond the lost data: any later key recovers earlier ones.
- **Denial of service.** Receivers must buffer unverified packets, so an attacker can flood them. RFC 4082 lists defenses: drop replays and badly misordered keys, add a group MAC so outsiders are rejected at once, or disclose a new key in every packet so buffers fill only as fast as genuine traffic arrives.
- **Immediate authentication.** Moving the buffering to the sender (it holds packets for $d$ intervals and sends each with a commitment to the next) lets receivers verify most packets on arrival ([NDSS 2001](https://users.ece.cmu.edu/~adrian/projects/tesla-ndss/index.html), [RFC 4082 §3.7.3](https://www.rfc-editor.org/rfc/rfc4082.html)).
- **No non-repudiation.** A receiver cannot prove to a third party what the sender said, since after disclosure anyone could have computed the MAC.

### muTESLA and Multilevel Chains for Sensor Networks

SPINS ran on prototype motes with an 8-bit 4 MHz CPU, 8 KB of program flash (about 4,500 bytes free after TinyOS), 512 bytes of RAM and a 10 kbps radio ([SPINS](https://css.csail.mit.edu/6.566/2015/readings/spins.pdf)). Standard TESLA adds about 24 bytes to a 30-byte message, and a signed bootstrap was out of reach. μTESLA changes three things:

- **Symmetric bootstrap:** each node gets the chain commitment from the base station in a nonce-based exchange MACed with the node's own master key, instead of a signature.
- **One disclosure per epoch:** keys are broadcast once per interval rather than in every packet.
- **Few senders:** only the base station keeps a chain; a node that wants to broadcast either sends to the base station, which rebroadcasts, or uses keys the base station hands it.

The implementation used $d = 2$, about 574 bytes of code for μTESLA itself and about 2 KB with the crypto library, 120 bytes of RAM for TESLA state, and buffered four messages; the authors found buffering, not CPU, limited throughput ([SPINS](https://css.csail.mit.edu/6.566/2015/readings/spins.pdf)).

**Multilevel μTESLA** fixes two scaling limits. Unicast bootstrapping of 2,000 nodes at 10 kbps needs at least 4,000 packets, about 94 s of perfect channel use; and one chain cannot have both short intervals and a long lifetime. The fix is a high-level chain with long intervals, committed at manufacture, whose keys authenticate **commitment distribution messages** (CDMs) announcing short-interval low-level chains. Three levels of 1,000 keys at 100 ms intervals cover about $10^8$ s, over three years. Forged CDMs are a DoS vector, so nodes keep several randomly chosen copies; under severe forging, about 20% of bandwidth for CDMs with 10 buffers, or under 5% with 40 buffers, kept 90% of commitments authenticated ([Liu and Ning](https://people.cs.vt.edu/~wjlou/htmls/teaching/CS6204-F11/files/MutiTesla-liu.pdf)).

### OSNMA: TESLA in Galileo's Spare Bits

Galileo's Open Service Navigation Message Authentication puts TESLA into a 40-bit field of the E1-B I/NAV pages that was previously reserved. Per 30 s subframe of 15 pages, that gives 120 bits of **HKROOT** (root-key and public-key material, the "DSM" messages) and 480 bits of **MACK** (tags plus a disclosed TESLA key) per transmitting satellite ([Junquera-Sánchez et al.](https://arxiv.org/pdf/2312.11080)).

```mermaid
flowchart LR
    MT["Merkle tree root<br/>(SHA-256 or SHA3-256,<br/>published by GSC)"] --> PK["ECDSA public key<br/>(DSM-PKR, under 13 h)"]
    PK --> KR["Signed TESLA root key<br/>(DSM-KROOT, under 1 h)"]
    KR --> CH["TESLA key chain<br/>(one key per 30 s subframe)"]
    CH --> TAG["MACK tags on ephemeris,<br/>clock and timing data"]
```

How the layers fit, from the [Receiver Guidelines v1.3](https://www.euspa.europa.eu/sites/default/files/2024-03/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf):

- **Anchor:** a Merkle tree root (renewal expected after more than 10 years, with the new root published at least two years ahead) authenticates ECDSA P-256 or P-521 public keys; those keys sign the TESLA root key. A receiver must re-verify the root key's signature at least once per hour.
- **Chain:** one TESLA key per 30 s subframe; the example configuration uses 128-bit keys and 40-bit tags, six tags per MACK. Tags in one subframe's MACK are verified with the key disclosed in the next subframe, so data is authenticated roughly a minute after reception ([Wang et al.](https://arxiv.org/html/2501.09246v1)).
- **Cross-authentication:** only some satellites transmit OSNMA; their tags also cover other satellites' data.
- **Slow MAC:** some tags use a key disclosed 10 subframes later, which tolerates a much looser clock.
- **Chain events:** status values cover end of chain, chain revoked, new public key, public key revoked, new Merkle tree, and an alert message that puts the service in "Don't Use".

The time requirement is the TESLA safety check in GNSS clothing. With $T_L = 30$ s:

$$\lvert GST_{SIS} - GST_{Rx} \rvert < \frac{T_L}{2} = 15\ \text{s}, \qquad \text{slow MAC only: } \lvert GST_{SIS} - GST_{Rx} \rvert < \frac{T_L + 300}{2} = 165\ \text{s}$$

*Plain English:* the receiver's own estimate of Galileo System Time must be within 15 s of the time in the signal, or 165 s if it uses only slow-MAC tags; otherwise OSNMA "shall not be used" ([Receiver Guidelines v1.3](https://www.euspa.europa.eu/sites/default/files/2024-03/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf)). *Worked example:* a receiver whose real-time clock drifted 20 s while powered off fails the 15 s check and cannot use fast tags until it resynchronizes from a non-GNSS source; it can still use slow-MAC tags, whose keys appear about 300 s later, at the cost of slower authentication.

Time to first authenticated fix is the user-visible cost. In a hot-start study, standard processing averaged 84.5 s in open sky and 266.1 s in hard urban conditions; page-level processing plus an optimized way of matching tags to data brought open-sky averages to 68.8 s (best case 44 s) and hard-urban to 146.1 s ([Galan et al., 2024](https://arxiv.org/pdf/2403.14739)).

### SBAS Authentication for Aviation

Satellite-based augmentation systems (WAAS, EGNOS and others) broadcast 250-bit correction and integrity messages to aircraft every second. A Stanford dissertation laid out the constraints for the L5 signal: 216 data bits per message, so 115-bit keys (sized against an attacker with 25,000 machines at $1.4 \times 10^{13}$ hashes/s over a 6 s window) and MACs of at least 30 bits (forgery chance $2^{-30} \approx 10^{-9}$), with salted chains to stop precomputation ([Neish, 2020](https://web.stanford.edu/group/scpnt/gpslab/pubs/theses/Neish-Thesis-Final.pdf)).

ICAO's draft amendment to Annex 10 (marked TBC in places, undated) has converged on ([ICAO draft SARPs](https://www.icao.int/sites/default/files/airnavigation/CNS/Draft-SARPs.pdf)):

- Hash chains of at most 60 weeks (6,048,000 hashes, one per 6 s authentication frame), each with a 128-bit random **salt** and 128-bit hash points: $HP' = \mathrm{Trunc}_{128}(H(HP \parallel WN \parallel a_f \parallel S))$, so the week number, frame index and salt are mixed into every step.
- Six-message frames: five data messages share one aggregated MAC, truncated to 28 bits on L1 or 36 bits on L5, carried with block erasure codes in a dedicated message type, so one recovered code word restores authentication for 25 messages ([IETF draft](https://datatracker.ietf.org/doc/html/draft-moskowitz-tesla-update-gnss-sbas-01)).
- HMAC-SHA-256, HMAC-SHA3-256 or KMAC256 for MACs, SHA-256 or SHA3-256 for the chain, and certificates for the anchor signed with Ed25519 (the L1 certificate supports only Ed25519; the self-signed root may also use P-256, P-384 or P-521).
- A 7 to 11 s authentication delay, which is why authenticated integrity data is allowed to time out 11 s later than unauthenticated data.

In the US, FAA material from April 2026 lists SBAS navigation message authentication as a requirement still being validated, "Data Authentication" as an undated future item on the WAAS roadmap, and a joint RTCA/EUROCAE DFMC SBAS standard expected in 2026 ([FAA at CGSIC, Apr 2026](https://www.gps.gov/sites/default/files/2026-04/Lawrence%20CGSIC%20Apr%202026%20FAA%20Navigation%20Programs_Final.pdf)).

### Delayed Checksums for Coded Data

In [[Network Coding for Data Availability|random linear network coding]], relays send fresh combinations of packets, which the source never signed, so a malicious relay can pollute the stream. DART has the source periodically broadcast a signed **checksum** (a random linear map seeded by a value revealed in the checksum packet) together with a timestamp; a node checks only packets that arrived before that timestamp minus the clock-skew bound, because an attacker who has seen the checksum could otherwise craft packets that pass it. The authors describe it as close in spirit to TESLA ([Dong, Curtmola, Nita-Rotaru, WiSec 2009](https://nds2.ccs.neu.edu/papers/wisec2009.pdf)). Costs, attack probabilities and why this is the one construction that is post-quantum, publicly checkable and fast today are worked through in [[Post-Quantum Homomorphic Authentication#Delayed Random Checksums|Post-Quantum Homomorphic Authentication]].

### Delayed Disclosure at the Signal Level

OSNMA authenticates the *data*, not the ranging signal, so a replay of real signals with a delay (meaconing) is out of its scope (see [[Securing Time]]). Galileo's planned **Signal Authentication Service (SAS)** applies delayed disclosure to the signal itself: parts of the E6-C ranging code are encrypted, the receiver records short snapshots, and keys derived from later OSNMA TESLA keys let it decrypt a replica afterwards and correlate it with what it recorded. A 2026 simulation study of this record-and-verify design reports authentication latency averaging 45.1 s (30.2 to 60.0 s) and notes that SAS is still under development ([Wang et al., GalSAS-SDR-SIM](https://arxiv.org/pdf/2608.01901)); EUSPA said in February 2026 that SAS will complement OSNMA "in the short term" ([EUSPA, 2026](https://www.euspa.europa.eu/newsroom-events/news/galileo-osnma-day-2026)); five satellites gave the first civil authenticated position fix under spoofing on 16 September 2026, with the service declaration planned for 2027. Signal authentication proves who generated the chips, not when they arrived, so a delayed replay of authentic signals still passes it. The design, Chimera, the attacks and the field results are in [[Signal-Level GNSS Authentication]].

### The Options Side by Side

| Approach | Per-packet cost | Verify when | Loss tolerance | Non-repudiation | Needs clocks | Post-quantum |
|---|---|---|---|---|---|---|
| Signature on every packet | One signature (64 B classical, kilobytes PQ) | Immediately | Full | Yes | No | Only with PQ signatures |
| Amortized stream signing (EMSS) | 20 to 50 B of hash links, a signature every 100 to 1,000 packets | When a signature packet arrives | Good with redundant links | Yes | No | If the signature is |
| Hash-based few-time signatures (BiBa, HORS; see [[Hash-Based One-Time and Few-Time Signatures]]) | Large public keys (about 10 KB for HORS) with signatures of a few hundred bytes, fast to make and check | Immediately | Full | Yes | No | Yes |
| Group MAC | One MAC | Immediately | Full | No | No | Yes |
| TESLA / μTESLA | One MAC plus one key (OSNMA: 40-bit tags, 128-bit key per 30 s) | After key disclosure ($d$ intervals) | Full | No | Yes, loose | Chain and MACs yes; anchor signature no |
| DART delayed checksums | Periodic checksum packets | After the checksum | Full | No | Yes, loose | Yes if the checksum signature is |

Sources: [Perrig et al. 2000](https://people.eecs.berkeley.edu/%7Etygar/papers/Efficient_authentication_signing_multicast.pdf), [Reyzin and Reyzin](https://eprint.iacr.org/2002/014), [RFC 4082](https://www.rfc-editor.org/rfc/rfc4082.html), [Dong et al.](https://nds2.ccs.neu.edu/papers/wisec2009.pdf). *This note's reading:* the group MAC row only stops outsiders; any group member can still forge, which is the whole problem.

## ***Where It Is Now***

---

*As of December 12, 2026: TESLA is in operational service on Galileo, written into a draft aviation standard, and under attack mainly through the clocks it depends on.*

- **OSNMA in service.** Initial service since 24 July 2025 under Service Definition Document v1.0 (July 2025), SIS ICD v1.1 and Receiver Guidelines v1.3 ([GSC documents in force](https://www.gsc-europa.eu/node/7775)). At the February 2026 OSNMA Info Day, eight manufacturers demonstrated receivers (STMicroelectronics, Furuno, ANavS, TeleOrbit/Fraunhofer IIS, Aumovio, Qascom, u-blox, Qualinx), and EUSPA said OSNMA will be extended to more navigation data, including data relevant to civil aviation ([EUSPA](https://www.euspa.europa.eu/newsroom-events/news/galileo-osnma-day-2026)). Its use in next-generation EU tachographs is covered in [[Securing Time]].
- **Attacks target time and coverage, not the cryptography.** A 2025 paper (extending ION GNSS+ 2023 work) showed four attacks that passed OSNMA on a commercial Septentrio receiver or a software receiver: replaying live or recorded signals while staying inside the time-sync rule, forging data with an already disclosed key after falsifying the receiver's local time (for example through a man-in-the-middle on NTP), and exploiting the pause in authentication after a broken subframe ([Wang et al.](https://arxiv.org/html/2501.09246v1)). A February 2026 INTA paper ("SpAmming") argues that because only part of the constellation transmits OSNMA, an attacker can push receivers toward unauthenticated satellites, and recommends authenticating all satellites and adding signal-level authentication ([Angulo Cosín et al.](https://www.arxiv.org/pdf/2602.05517)).
- **How receivers should keep time.** Stanford's Anderson, Lo and Walter give algorithms for a GNSS-independent onboard clock synchronized over a modified NTS exchange, with proofs against a delay-capable adversary; they show that a receiver synchronized only for a slow TESLA instance cannot claim the security of a faster one ([IEEE TAES, 2025](https://arxiv.org/abs/2407.13386)). This is the [[Securing Time]] problem with a hard deadline attached.
- **Aviation.** The ICAO draft for SBAS authentication specifies salted TESLA chains with Ed25519 anchors; the IETF drafts that would update RFC 4082 to match expired in 2026 ([datatracker](https://datatracker.ietf.org/doc/draft-moskowitz-rfc4082-update/)); FAA lists WAAS data authentication as future work ([FAA, Apr 2026](https://www.gps.gov/sites/default/files/2026-04/Lawrence%20CGSIC%20Apr%202026%20FAA%20Navigation%20Programs_Final.pdf)).
- **Post-quantum.** INTA's 2024 assessment treats OSNMA's TESLA chain, MACs and Merkle tree as quantum-resistant (with longer keys against Grover) and the ECDSA anchor as the weak point: a forged root key would let an attacker load a fake chain "at least for an hour". Falcon-512 is the most compact replacement, but its public key would need 71 DSM blocks against a 16-block limit, so the authors see out-of-band distribution as the only option without changing the signal specification, or a 7-bit block ID that stretches DSM transmission from 30 s to 142 s ([Junquera-Sánchez et al., NAVIGATION 2024](https://arxiv.org/pdf/2312.11080)). Compare [[Post-Quantum Signature Aggregation]], where Ethereum makes the same hash-based bet for consensus votes.

## ***Trade-offs & Open Problems***

---

*Every TESLA deployment trades signature size for three things: a clock assumption, a verification delay and a buffer an attacker can fill. Most open problems are about making those three safe in the field.*

| Trade-off | What you gain | What you pay |
|---|---|---|
| Time asymmetry instead of signatures | MAC-sized overhead, hash-speed verification, quantum-safe core | Loose sync required; security fails silently if the receiver's time bound is wrong |
| Longer disclosure delay $d$ | Tolerates more network delay and clock error | Longer wait before data can be used (OSNMA about a minute; SBAS 7 to 11 s) |
| Shorter intervals | Faster authentication | Longer chains, more catch-up hashing, more frequent re-anchoring |
| Truncated tags (28 to 40 bits) | Fits tiny channels | Each forgery attempt succeeds with probability $2^{-t}$; acceptable only because a successful guess covers one message and keys are fresh every interval |
| Partial coverage (OSNMA on some satellites) | Lower bandwidth cost | Attackers steer receivers to unauthenticated satellites |

Open problems:

- **The time circularity.** A GNSS receiver that authenticates GNSS with TESLA cannot take its time bound from GNSS. It needs an independent clock (RTC with bounded drift, authenticated network time) and must stop authenticating when that clock's bound is no longer valid ([Anderson et al.](https://arxiv.org/abs/2407.13386)). Many devices use GNSS precisely because they have no other good time source.
- **Data authentication is not signal authentication.** OSNMA and the SBAS design authenticate what is said, not when it was received. Forged ranging signals need signal-level measures like SAS, which is not yet in service, and delayed replays of real signals need a trusted clock or antenna checks on top of that (see [[Signal-Level GNSS Authentication]]).
- **Cold start.** A receiver with no trusted time and no current chain state must wait for a signed root key and a few subframes before anything authenticates; time to first authenticated fix in cities is still minutes ([Galan et al.](https://arxiv.org/pdf/2403.14739)).
- **Buffer exhaustion.** Receivers must hold unverified data, so flooding remains a cheap attack; defenses (group MACs, per-packet key disclosure, random CDM sampling) trade bandwidth or delay for resilience.
- **Post-quantum anchors.** The hash chain survives quantum computers; the one signature on its root does not, and PQ signatures do not fit the bandwidth of existing broadcast formats.
- **Gossip relays.** In [[Gossipsub and Its Successors|gossip networks]], every relay is a re-sender and propagation latency is hundreds of milliseconds, so TESLA-style delays (as in DART) cost real throughput. *This note's assessment:* delayed disclosure fits a single trusted sender broadcasting on a schedule far better than peer-to-peer meshes where everyone sends.

## ***Resources***

---

*The original TESLA papers and RFC first, then sensor networks, then GNSS and aviation, then the 2025 to 2026 attack and timing work.*

**TESLA and its alternatives**
- [Efficient Authentication and Signing of Multicast Streams over Lossy Channels](https://people.eecs.berkeley.edu/%7Etygar/papers/Efficient_authentication_signing_multicast.pdf): Perrig, Canetti, Tygar, Song, IEEE S&P 2000 (TESLA and EMSS).
- [Efficient and Secure Source Authentication for Multicast](https://users.ece.cmu.edu/~adrian/projects/tesla-ndss/index.html): Perrig, Canetti, Song, Tygar, NDSS 2001.
- [RFC 4082: TESLA Multicast Source Authentication Transform Introduction](https://www.rfc-editor.org/rfc/rfc4082.html): Perrig, Song, Canetti, Tygar, Briscoe, 2005.
- [Lower Bounds for Multicast Message Authentication](https://crypto.stanford.edu/~dabo/abstracts/mmac.html): Boneh, Durfee, Franklin, Eurocrypt 2001.
- [Better than BiBa: Short One-Time Signatures with Fast Signing and Verifying](https://eprint.iacr.org/2002/014): Reyzin, Reyzin, ACISP 2002 (HORS).
- [Practical Defenses Against Pollution Attacks in Intra-Flow Network Coding for Wireless Mesh Networks](https://nds2.ccs.neu.edu/papers/wisec2009.pdf): Dong, Curtmola, Nita-Rotaru, WiSec 2009 (DART).

**Sensor networks**
- [SPINS: Security Protocols for Sensor Networks](https://css.csail.mit.edu/6.566/2015/readings/spins.pdf): Perrig, Szewczyk, Wen, Culler, Tygar, MobiCom 2001 (μTESLA).
- [Multilevel μTESLA: Broadcast Authentication for Distributed Sensor Networks](https://people.cs.vt.edu/~wjlou/htmls/teaching/CS6204-F11/files/MutiTesla-liu.pdf): Liu, Ning, ACM TECS 2004 (NDSS 2003).

**GNSS and aviation**
- [Galileo OSNMA Receiver Guidelines v1.3](https://www.euspa.europa.eu/sites/default/files/2024-03/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf): EUSPA/GSC, January 2024; [documents in force](https://www.gsc-europa.eu/node/7775).
- [Galileo OSNMA Day 2026](https://www.euspa.europa.eu/newsroom-events/news/galileo-osnma-day-2026): EUSPA, February 2026.
- [Improving Galileo OSNMA Time To First Authenticated Fix](https://arxiv.org/pdf/2403.14739): Galan, Fernandez-Hernandez, De Wilde, Pollin, Seco-Granados, 2024.
- [Assessment of Cryptographic Approaches for a Quantum-Resistant Galileo OSNMA](https://arxiv.org/pdf/2312.11080): Junquera-Sánchez et al., NAVIGATION, June 2024.
- [Establishing Trust Through Authentication in Satellite Based Augmentation Systems](https://web.stanford.edu/group/scpnt/gpslab/pubs/theses/Neish-Thesis-Final.pdf): Neish, Stanford PhD dissertation, 2020.
- [ICAO draft amendment to Annex 10, Volume I (SBAS authentication)](https://www.icao.int/sites/default/files/airnavigation/CNS/Draft-SARPs.pdf): draft, undated.
- [TESLA Update for GNSS SBAS Authentication](https://datatracker.ietf.org/doc/html/draft-moskowitz-tesla-update-gnss-sbas-01): Moskowitz, Canetti, IETF draft, November 2025 (expired; [successor](https://datatracker.ietf.org/doc/draft-moskowitz-rfc4082-update/)).
- [FAA Navigation Programs](https://www.gps.gov/sites/default/files/2026-04/Lawrence%20CGSIC%20Apr%202026%20FAA%20Navigation%20Programs_Final.pdf): CGSIC, April 2026.

**Attacks and receiver time (2024 to 2026)**
- [Time Synchronization of TESLA-enabled GNSS Receivers](https://arxiv.org/abs/2407.13386): Anderson, Lo, Walter, IEEE TAES 2025.
- [Practical Spoofing Attacks on Galileo Open Service Navigation Message Authentication](https://arxiv.org/html/2501.09246v1): Wang et al., January 2025.
- [GNSS SpAmming: a Spoofing-Based GNSS Denial-of-Service Attack](https://www.arxiv.org/pdf/2602.05517): Angulo Cosín et al., February 2026.
- [GalSAS-SDR-SIM: An End-to-End Simulation Platform for Galileo Signal Authentication Service](https://arxiv.org/pdf/2608.01901): Wang et al., 2026.

## ***Related Notes***

---

*Time is the dependency, coded gossip is the newest consumer, and the post-quantum notes explain why a hash-and-MAC scheme is attractive again.*

- [[Securing Time]]: GNSS jamming and spoofing, OSNMA's place among timing defenses, and NTS for the network time TESLA receivers need.
- [[Signal-Level GNSS Authentication]]: Galileo SAS and GPS Chimera, delayed disclosure applied to spreading-code chips, and the replay attacks it cannot stop.
- [[Clock Synchronization]]: offsets, error bounds and the "maximum lag" that the safety check consumes.
- [[Time and Clocks]]: other systems that turn a clock error bound into a correctness rule.
- [[Post-Quantum Homomorphic Authentication]]: DART's delayed random checksums in detail, as the post-quantum option for recoded packets.
- [[Network Coding for Data Availability]]: why relayed, recoded shares need authentication the source never signed.
- [[Gossipsub and Its Successors]] and [[Gossip and Membership]]: peer-to-peer broadcast, where every node relays and delays compound.
- [[Reliable Broadcast]]: agreement on what a sender said, a stronger and different guarantee.
- [[Authenticated Data Structures]]: Merkle trees, used here to anchor OSNMA's public keys.
- [[Post-Quantum Signature Aggregation]]: hash-based signatures chosen for quantum safety in consensus.
- [[Hash-Based One-Time and Few-Time Signatures]]: BiBa and HORS in detail, and the post-quantum signatures (LMS, XMSS, SLH-DSA) that could anchor TESLA key chains.
- [[Distance Bounding and Secure Ranging]]: the two-way alternative, where the verifier's own challenge gives freshness without a shared clock.
- [[Verifiable Delay Functions and Randomness Beacons]]: another protocol whose security rests on time passing.
- [[Byzantine Fault Tolerance]]: the adversary model where other receivers may be forgers.
- [[Cryptography]]: MACs, hashes and signatures in the networking area.
