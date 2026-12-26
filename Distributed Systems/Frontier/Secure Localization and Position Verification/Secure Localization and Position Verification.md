---
aliases:
  - Secure Localization
  - Position Verification
  - Location Verification
  - Location Proofs
  - Proof of Location
  - Secure Internet Geolocation
tags:
  - distributed-systems
  - frontier
  - security
  - cryptography
  - time
  - wireless
  - networking
status: complete
sources:
  - https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf
  - https://www.cs.ox.ac.uk/publications/publication7162-abstract.html
  - https://scispace.com/pdf/secure-location-verification-with-hidden-and-mobile-base-1ot4ene7dp.pdf
  - https://eprint.iacr.org/2009/364
  - https://www.arxiv.org/abs/1009.2490v4
  - https://pure.uva.nl/ws/files/10088090/Position_based_quantum_cryptography.pdf
  - https://arxiv.org/abs/2601.16892
  - https://nist.gov/news-events/news/2026/11/quantum-physics-can-verify-persons-location-nist-researchers-show
  - https://people.cs.umass.edu/%7Ephillipa/papers/UsenixSec2010.pdf
  - https://www.andrew.cmu.edu/user/nicolasc/publications/Weinberg-IMC18.pdf
  - https://www.cmu.edu/news/stories/archives/2018/december/lies-about-server-locations.html
  - https://arxiv.org/abs/1906.11288v1
  - https://blog.apnic.net/2018/05/25/securing-internet-geolocation-server-location-verification/
  - https://www.microsoft.com/en-us/research/publication/enabling-new-mobile-applications-with-location-proofs/
  - https://ar5iv.labs.arxiv.org/html/2404.04297
  - https://github.com/helium/HIP/blob/main/0058-poc-distance-limit.md
  - https://raw.githubusercontent.com/helium/HIP/main/0149-helium-utility-and-emissions-realignment.md
  - https://heliumgeek.com/faq/hip149-iot-heliumgeek-changes.html
  - https://www.cs.ox.ac.uk/files/7797/Strohmeier%20-%20DASC%202015%20-%20Paper.pdf
  - https://iaps.ai/research/location-verification-for-ai-chips
  - https://arxiv.org/pdf/2609.07637
  - https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf
  - https://www.technologyreview.com/2026/11/12/1148483/nvidia-chip-tracking/amp/
  - https://www.itiger.com/news/2691567670
  - https://manufacturingdive.com/news/fy-2027-ndaa-restricts-exports-advanced-semiconductors-nvidia/876996
  - https://www.cnas.org/publications/commentary/sharper-the-2027-ndaa
  - https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html
  - https://www.rollcall.com/2026/12/21/chips-export-package-cleared-for-trumps-signature
  - https://abcnews.com/Politics/trump-hell-sign-chip-export-control-bill-congress/story?id=139175009
  - https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs
created: 2026-12-18
updated: 2026-12-26
---

# Secure Localization and Position Verification

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Localization Is Not Verification|Localization Is Not Verification]]
    - [[#Upper Bounds From Time, Nothing From Signal Strength|Upper Bounds From Time, Nothing From Signal Strength]]
    - [[#Which Speed Goes in the Formula|Which Speed Goes in the Formula]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Verifiable Multilateration and the Triangle|Verifiable Multilateration and the Triangle]]
    - [[#Hidden and Mobile Verifiers|Hidden and Mobile Verifiers]]
    - [[#The Colluding-Prover Wall|The Colluding-Prover Wall]]
    - [[#Getting Past the Wall: Storage, Quantum and Trusted Keys|Getting Past the Wall: Storage, Quantum and Trusted Keys]]
    - [[#Internet Geolocation and the Delay-Only Adversary|Internet Geolocation and the Delay-Only Adversary]]
    - [[#Signed Pings to Landmarks: Verifying Where a Chip Runs|Signed Pings to Landmarks: Verifying Where a Chip Runs]]
    - [[#Location Proofs From Witnesses|Location Proofs From Witnesses]]
    - [[#Checking a Broadcast Position: ADS-B|Checking a Broadcast Position: ADS-B]]
    - [[#The Options Side by Side|The Options Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Proving where a device is turns out to be much harder than proving how close it is. One timed challenge gives an upper bound on distance; a position needs several verifiers, and even then a team of colluding devices can fake any position unless something stops them sharing the challenge or the key.*

- **The building block:** [[Distance Bounding and Secure Ranging|distance bounding]] gives each verifier a hard upper bound, $d \le v_{\max} \cdot (t_{\text{rtt}} - t_{\text{proc}})/2$, because an attacker can add delay but never remove it, as long as the reply depends on a fresh challenge.
- **From distances to a position:** Čapkun and Hubaux's verifiable multilateration accepts a claimed position only if it sits inside a triangle of verifiers and every measured distance agrees with it; a lone cheater inside the triangle cannot move its claim without shrinking some distance ([IEEE JSAC, 2006](https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf)).
- **The wall:** Chandran, Goyal, Moriarty and Ostrovsky proved that in the standard model no classical protocol can verify a position against colluding provers, because classical challenges can be copied and forwarded ([CRYPTO 2009](https://eprint.iacr.org/2009/364)). Quantum no-cloning helps only if the cheaters lack pre-shared entanglement ([Buhrman et al.](https://www.arxiv.org/abs/1009.2490v4)).
- **On the internet:** delay-based geolocation can be pushed around by an adversary who adds delay (median error of 1,143 km in one 2010 attack, [Gill et al.](https://people.cs.umass.edu/%7Ephillipa/papers/UsenixSec2010.pdf)), and unauthenticated pings can even be answered early by a proxy ([Weinberg et al., IMC 2018](https://www.andrew.cmu.edu/user/nicolasc/publications/Weinberg-IMC18.pdf)). Signing the challenge with a key that never leaves the device turns it back into a clean upper bound.
- **As of December 26, 2026:** that exact design, signed pings from AI chips to trusted landmark servers, is a leading proposal for enforcing chip export controls. CSET estimates city-level (about 20 miles) best-case accuracy with about 500 landmarks ([CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf)), and Congress passed the Chip Security Act within S. 6088 on December 21, which lists such pings as one acceptable method; it was not yet signed in the sources read ([Roll Call](https://www.rollcall.com/2026/12/21/chips-export-package-cleared-for-trumps-signature), [enrolled bill](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html)). NIST reported the first complete, device-independent quantum position verification in *Nature* on November 18, 2026 ([NIST](https://nist.gov/news-events/news/2026/11/quantum-physics-can-verify-persons-location-nist-researchers-show)), and Helium retired its radio "proof of coverage" in 2026 ([HIP 149](https://raw.githubusercontent.com/helium/HIP/main/0149-helium-utility-and-emissions-realignment.md)).

## ***The Problem***

---

*Many systems make decisions based on where a node says it is. Self-reported location is just another message, so any node with a reason to lie will lie, and the system has to check the claim against something the node cannot forge.*

Examples run across scales:

| Setting | Who claims a location | Why they would lie |
|---|---|---|
| Sensor and ad hoc networks | A sensor reporting its position for routing or event reports | A compromised node wants traffic routed through it, or wants to make an event appear elsewhere ([Čapkun and Hubaux](https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf)) |
| Mobile apps | A phone checking in, voting, or claiming a local price | Location-based rewards and access ([Saroiu and Wolman, HotMobile 2009](https://www.microsoft.com/en-us/research/publication/enabling-new-mobile-applications-with-location-proofs/)) |
| Internet services | A VPN exit, a cloud server, a client logging in | Advertised exit countries that don't exist, data kept outside the promised jurisdiction, account takeover from far away ([Weinberg et al.](https://www.andrew.cmu.edu/user/nicolasc/publications/Weinberg-IMC18.pdf), [Abdou and van Oorschot](https://arxiv.org/abs/1906.11288v1)) |
| Decentralized wireless networks | A hotspot claiming it covers an area | Token rewards for coverage it doesn't provide ([HIP 58](https://github.com/helium/HIP/blob/main/0058-poc-distance-limit.md)) |
| Air traffic | An aircraft broadcasting its GPS position | Ghost aircraft and spoofed tracks ([Strohmeier et al., DASC 2015](https://www.cs.ox.ac.uk/files/7797/Strohmeier%20-%20DASC%202015%20-%20Paper.pdf)) |
| Export controls | A data centre hosting restricted AI chips | Diverting chips to a country they may not go to ([IAPS](https://iaps.ai/research/location-verification-for-ai-chips)) |

The distributed systems framing is the same as in [[Distance Bounding and Secure Ranging]]: nodes talk over a network the adversary partly controls ([[Failure Models|Dolev-Yao, plus geometry]]). Signatures prove *who* sent a message. Nothing in an ordinary protocol proves *where* it was produced. GNSS does not help, because a device can spoof or simply misreport its own receiver output ([[Signal-Level GNSS Authentication]]). The only physical lever is again the speed of light, and the new difficulty is that "where" needs more than one measurement.

## ***Foundations***

---

*Three ideas carry the rest of the note: secure localization is different from accurate localization, time of flight gives bounds while signal strength gives none, and the speed you plug into the bound decides whether it is a security guarantee or just an estimate.*

### Localization Is Not Verification

Two distinct jobs share the word "localization":

- **Secure localization** (infrastructure-centric): the system works out where a node is, for example from time differences of arrival at its own receivers, and the node may try to distort that.
- **Location verification** (node-centric): the node claims a position, and the system checks the claim.

Čapkun, Rasmussen, Čagalj and Srivastava treat both and show their hidden and mobile base station approach applies to each ([IEEE TMC 7(4), 2008](https://www.cs.ox.ac.uk/publications/publication7162-abstract.html)). Verification is usually the easier one, because the verifier only has to reject positions that don't fit, not find the right one.

### Upper Bounds From Time, Nothing From Signal Strength

A timed challenge-response gives an upper bound that an attacker can only loosen:

$$
d \;\le\; \frac{v_{\max}\,\bigl(t_{\text{rtt}} - t_{\text{proc}}\bigr)}{2}
$$

*In plain English:* the reply cannot come back faster than the signal can travel there and back, so a short round trip proves the responder is close. Holding, relaying or slowing the reply only makes it look farther. The bound fails only if the responder can answer before it has seen the challenge (guessing, or early-detect/late-commit at the physical layer, covered in [[Distance Bounding and Secure Ranging]]), or if $t_{\text{proc}}$ is overstated.

Received signal strength (RSSI) gives no such bound. A transmitter can turn its power up to look close, an attacker can amplify, and obstacles make honest readings unreliable. Helium's own proposal to cap witness distance at 100 km says the free-space path loss model behind its distance checks was being gamed by hotspots that inflated reported distances ([HIP 58, 2022](https://github.com/helium/HIP/blob/main/0058-poc-distance-limit.md)). The hidden-base-station design uses either RSS or time of flight, but its security comes from the attacker not knowing where the listeners are, not from the measurement itself (see [[#Hidden and Mobile Verifiers|below]]).

### Which Speed Goes in the Formula

The bound is only a *security* bound if $v_{\max}$ is the fastest any signal could have travelled. That is the speed of light in vacuum, about 299.8 km per millisecond. Accurate geolocation uses something slower, because real internet paths are fibre (light at roughly two thirds of $c$) and not straight.

*Worked example.* A landmark measures a 1.0 ms round trip to a chip, with negligible processing time.

| Speed assumed | One-way distance bound | What it means |
|---|---|---|
| $c$ in vacuum, 299.8 km/ms | 1.0 × 299.8 / 2 ≈ **150 km** (93 miles) | A hard guarantee. Nothing physical can beat it. |
| Light in fibre, about 200 km/ms | about **100 km** | Holds only if every hop is fibre. A private microwave or free-space link travels near $c$ and could carry the reply from about 150 km away in the same time. |
| An empirical "best line" fitted to past measurements | often much less than 100 km | A good *estimate* for honest hosts, and the number attackers exploit, since it assumes the target's path is as slow as typical paths. |

IAPS's chip-location proposal uses the vacuum figure: 1 ms round trip, at most 93 miles (about 150 km) from the landmark ([IAPS](https://iaps.ai/research/location-verification-for-ai-chips)). The Wall Street Journal's December 2026 piece on Rep. Bill Foster's proposal gives the same 93 miles ([WSJ via iTiger](https://www.itiger.com/news/2691567670)). Measurement-based geolocation tools tune the speed to get tighter regions; Weinberg et al.'s CBG++ keeps each landmark's calibrated speed above a floor of 84.5 km/ms and throws out disks that disagree with a conservative baseline ([IMC 2018](https://www.andrew.cmu.edu/user/nicolasc/publications/Weinberg-IMC18.pdf)). The gap between "fast enough to be safe" and "slow enough to be accurate" is the central tension of internet location verification.

## ***How We Got Here***

---

*The field started in wireless sensor networks, hit a cryptographic impossibility result in 2009, moved to the internet in the 2010s, and in 2025-26 became a policy question about where AI chips run.*

```mermaid
timeline
    title Proving where a node is
    1993 : Brands and Chaum distance bounding
    2006 : Verifiable multilateration (Capkun and Hubaux)
    2008 : Hidden and mobile base stations
    2009 : Location proofs from Wi-Fi infrastructure
         : Position-based cryptography and its impossibility result
    2010 : Delay-adding attacks on IP geolocation
         : Quantum position verification impossibility with entanglement
    2015 : OpenSky multilateration checks on ADS-B
    2018 : Server location verification pilots
         : A third of VPN server locations found false
    2022 : Helium caps witness distance at 100 km
    2024 : ProLoc location proofs in hindsight
    2025 : Chip Security Act introduced
         : Nvidia shows delay-based chip location software
    2026 : CSET costs out ping-based verification
         : Helium retires proof of coverage
         : NIST device-independent quantum position verification
         : Congress passes the Chip Security Act in S. 6088
```

| Year | Event | Why it mattered | Source |
|---|---|---|---|
| 2006 | Čapkun and Hubaux: verifiable multilateration. | First secure way to turn distance bounds into a position, with a clear geometric guarantee. | [IEEE JSAC 24(2)](https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf) |
| 2008 | Čapkun, Rasmussen, Čagalj, Srivastava: hidden and mobile base stations. | Security from the attacker not knowing where it is being measured from. | [IEEE TMC 7(4)](https://www.cs.ox.ac.uk/publications/publication7162-abstract.html) |
| 2009 | Saroiu and Wolman: location proofs. | Wi-Fi access points or cell towers hand nearby devices proofs of presence. | [HotMobile 2009](https://www.microsoft.com/en-us/research/publication/enabling-new-mobile-applications-with-location-proofs/) |
| 2009 | Chandran, Goyal, Moriarty, Ostrovsky: position-based cryptography. | Secure positioning is impossible in the standard model; possible in the bounded retrieval model. | [CRYPTO 2009](https://eprint.iacr.org/2009/364) |
| 2010 | Gill, Ganjali, Wong, Lie: "Dude, where's that IP?" | Measured how far delay-adding and topology-faking attackers can move a host in delay-based geolocation. | [USENIX Security 2010](https://people.cs.umass.edu/%7Ephillipa/papers/UsenixSec2010.pdf) |
| 2010-11 | Buhrman et al.: position-based quantum cryptography. | Any scheme falls to adversaries with enough pre-shared entanglement; secure if they have none. | [arXiv 1009.2490](https://www.arxiv.org/abs/1009.2490v4) |
| 2015 | Strohmeier et al.: OpenSky. | Showed multilateration and track checks for verifying aircraft position broadcasts at scale. | [DASC 2015](https://www.cs.ox.ac.uk/files/7797/Strohmeier%20-%20DASC%202015%20-%20Paper.pdf) |
| 2016-19 | Abdou and van Oorschot: CPV and SLV. | Real-time client and server location verification built to survive VPNs and anonymizers. | [arXiv 1906.11288](https://arxiv.org/abs/1906.11288v1), [APNIC 2018](https://blog.apnic.net/2018/05/25/securing-internet-geolocation-server-location-verification/) |
| 2018 | Weinberg et al.: VPN location claims. | About one third of 2,269 VPN servers were definitely not where advertised. | [IMC 2018](https://www.andrew.cmu.edu/user/nicolasc/publications/Weinberg-IMC18.pdf) |
| 2022 | Helium HIP 58. | A decentralized network admits its radio location checks are being gamed. | [HIP 58](https://github.com/helium/HIP/blob/main/0058-poc-distance-limit.md) |
| 2024 | De Viti et al.: ProLoc. | Location proofs computed after the fact, with collusion handled by trust ranking. | [arXiv 2404.04297](https://ar5iv.labs.arxiv.org/html/2404.04297) |
| 2025 | IAPS brief; Chip Security Act introduced (May); Nvidia's location software reported (Dec). | Delay-based verification moves from papers to export-control policy. | [IAPS](https://iaps.ai/research/location-verification-for-ai-chips), [MIT Tech Review](https://www.technologyreview.com/2026/11/12/1148483/nvidia-chip-tracking/amp/) |
| 2026 | HIP 149 (approved, from June 2); CSET study; NIST QPV in *Nature* (Nov 18); Congress passes S. 6088 (Dec 21). | Radio proof of coverage retired; signed-ping verification costed, and named in a bill as one option; quantum version demonstrated. | See [[#Where It Is Now|Where It Is Now]] |

## ***How It Works***

---

*Each technique below answers one question: what stops the prover from appearing somewhere it isn't? The answers are geometry, secrecy of the verifiers' positions, limits on what colluders can copy, keys that cannot leave a device, and independent witnesses.*

### Verifiable Multilateration and the Triangle

Each of three or more verifiers runs distance bounding with the device. The system estimates a position from the distances and accepts it only if the position lies inside the triangle formed by the verifiers and the measured distances agree with it ([Čapkun and Hubaux, JSAC 2006](https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf)).

Why the triangle matters: a cheater can only *enlarge* each measured distance. To move its apparent position from its true point $P$ to another point $P'$ inside the triangle, it must appear closer to at least one vertex, which it cannot fake. Outside the triangle, moving away from all verifiers at once is possible, so no guarantee holds. The basic worked example is in [[Distance Bounding and Secure Ranging#From One Distance to a Position: Verifiable Multilateration|the distance bounding note]].

Three assumptions hold the guarantee up:

1. **One prover.** Each verifier is talking to the same physical device.
2. **No early replies.** The distance-bounding layer resists early-detect and late-commit tricks.
3. **Verifiers are trusted and know their own positions.**

The first is the one that breaks, as the next two sections show.

### Hidden and Mobile Verifiers

If the attacker doesn't know where it is being measured from, it can't tune its per-verifier delays to agree. Čapkun, Rasmussen, Čagalj and Srivastava use two kinds of base station ([IEEE TMC 2008](https://www.cs.ox.ac.uk/publications/publication7162-abstract.html); details below are from the authors' talk slides hosted on [SciSpace](https://scispace.com/pdf/secure-location-verification-with-hidden-and-mobile-base-1ot4ene7dp.pdf)):

- **Covert (hidden) base stations** are passive listeners at positions the attacker doesn't know. In infrastructure-centric localization they compute the node's position from time differences of arrival; in node-centric verification they check that the distance implied by the node's claimed position matches what they measure. To cheat, the attacker would have to aim directional antennas at the right hidden stations and none of the wrong ones. The slides give a best-case cheating probability of $9.6 \times 10^{-9}$ with four hidden stations.
- **Mobile base stations** know their own position and share a key with each node. A mobile station sends a request from one place and listens for the reply from another, so a single fixed delay can't satisfy both positions.

Assumptions: hidden stations can't be found or compromised, the link from hidden stations back to the system doesn't reveal where they are (wired or infrared), and each node gets limited attempts. The slides list wormholes only partly addressed and node cloning not addressed, which is the collusion problem again.

*Worked example* (an illustration of the idea, not taken from the paper). A sensor truly at (0, 0) claims to be at (30 m, 0) and knows of visible verifiers but not of a hidden receiver H at (0, 40 m). It transmits so that its timing fits (30, 0) at the visible verifiers. For H, the claim implies a distance of $\sqrt{30^2 + 40^2} = 50$ m, but the signal really travels 40 m, arriving about 33 ns early (10 m at 0.3 m/ns). Arriving early is the one thing a cheater cannot hide by adding delay, so H rejects the claim. To pass, the sensor would have had to know H existed and send it a separately delayed signal through a directional antenna.

### The Colluding-Prover Wall

Chandran, Goyal, Moriarty and Ostrovsky asked whether *any* protocol can verify a position against several colluding adversaries, none of them at the claimed point. In the standard ("vanilla") model the answer is no, which also showed earlier schemes insecure ([ePrint 2009/364, CRYPTO 2009](https://eprint.iacr.org/2009/364)). The intuition, as Buhrman et al.'s later work puts it, is that classical messages can be copied: an adversary who intercepts a challenge can keep it and forward a copy to a partner ([UvA](https://pure.uva.nl/ws/files/10088090/Position_based_quantum_cryptography.pdf)).

*Worked example on a line* (my construction of the standard attack, with light at 300 km per ms). Verifier $V_1$ sits at 0 km, $V_2$ at 300 km, and the claimed position $P$ at 150 km. The verifiers time their challenges $x$ and $y$ to reach $P$ together at $t = 0$, and accept only if $f(x, y)$ comes back to each at the honest arrival time, $t = +0.5$ ms. Two colluders sit at $A_1$ = 100 km and $A_2$ = 200 km.

| Time (ms) | $A_1$ (100 km) | $A_2$ (200 km) |
|---|---|---|
| −0.167 | Receives $x$ from $V_1$, sends a copy toward $A_2$ | Receives $y$ from $V_2$, sends a copy toward $A_1$ |
| +0.167 | Receives $y$; computes $f(x, y)$ and sends it to $V_1$ | Receives $x$; computes $f(x, y)$ and sends it to $V_2$ |
| +0.5 | Reply reaches $V_1$ (100 km at 300 km/ms after 0.167) | Reply reaches $V_2$ |

An honest prover at $P$ would compute at $t = 0$, and its reply would pass $A_1$ and $A_2$ at $t = +0.167$ ms on its way out. The colluders are exactly on schedule. Because the line through $A_1$, $P$ and $A_2$ is the shortest path, forwarding costs them nothing. More verifiers in more dimensions don't fix it: each verifier gets its own colluder on its own straight line.

```mermaid
sequenceDiagram
    participant V1 as Verifier V1 (0 km)
    participant A1 as Colluder A1 (100 km)
    participant A2 as Colluder A2 (200 km)
    participant V2 as Verifier V2 (300 km)
    V1->>A1: challenge x (arrives t = -0.167 ms)
    V2->>A2: challenge y (arrives t = -0.167 ms)
    A1->>A2: copy of x (arrives +0.167 ms)
    A2->>A1: copy of y (arrives +0.167 ms)
    Note over A1,A2: both now hold x and y, compute f(x, y)
    A1->>V1: f(x, y) (arrives +0.5 ms, on time)
    A2->>V2: f(x, y) (arrives +0.5 ms, on time)
```

This is the positional version of what [[Distance Bounding and Secure Ranging]] calls *terrorist fraud*: an accomplice near the verifier answers on the real prover's behalf. In distance bounding the defence is to make answering require the long-term key, so helping means giving the key away. Position verification inherits that choice.

### Getting Past the Wall: Storage, Quantum and Trusted Keys

Every way around the impossibility result adds an assumption that stops the copy-and-forward step:

| Escape | Assumption | What it buys | Source |
|---|---|---|---|
| Bounded retrieval model | Challenges are so large that adversaries can't store or forward all of them in time | Information-theoretic secure positioning and position-based key exchange | [Chandran et al.](https://eprint.iacr.org/2009/364) |
| Quantum challenges | Qubits can't be cloned; adversaries share **no** entanglement before the protocol | Secure positioning (a BB84-style protocol, soundness error about 0.89 per round in the thesis treatment) | [Buhrman et al.](https://www.arxiv.org/abs/1009.2490v4), [UvA](https://pure.uva.nl/ws/files/10088090/Position_based_quantum_cryptography.pdf) |
| Device-independent quantum | Adversaries are only weakly entangled before each trial; nothing assumed about the honest hardware | Localization 2.47 times tighter in one dimension than the best classical protocol that can't be run remotely | [Kavuri et al., *Nature* 2026](https://arxiv.org/abs/2601.16892) |
| Trusted hardware key | Only one tamper-resistant device holds the key that must sign the reply | Classical upper bounds work again, because a colluder far from the device can't sign | [IAPS](https://iaps.ai/research/location-verification-for-ai-chips), [Avellar and Grunewald](https://arxiv.org/pdf/2609.07637) |

Quantum isn't a clean escape either. With arbitrarily large pre-shared entanglement, colluders can perform the needed quantum operation using local operations and one round of classical messages, so no quantum scheme is secure against them ([Buhrman et al.](https://www.arxiv.org/abs/1009.2490v4)). The original attack needs a doubly exponential number of EPR pairs, later reduced to exponential, and how much is really needed is open ([UvA thesis](https://pure.uva.nl/ws/files/10088090/Position_based_quantum_cryptography.pdf)). Loss is the practical problem: if too many photons go missing, even an honest prover fails.

NIST's 2026 experiment closed the loopholes in a full run. One verifier sends one photon of an entangled pair to the prover; both verifiers send random bits timed to reach the claimed spot together; the prover uses the bits to pick a polarization measurement and returns the result; and the verifiers accept only if the results pass a loophole-free Bell test and arrive in time. The verifier stations were 195 m apart on NIST's Boulder campus, with the claimed location between them; NIST says real-world use is more than a decade away ([NIST, Nov 2026](https://nist.gov/news-events/news/2026/11/quantum-physics-can-verify-persons-location-nist-researchers-show), [arXiv 2601.16892](https://arxiv.org/abs/2601.16892)).

The trusted-key route is the one being deployed. It quietly changes the question from "is *a* responder at this position?" to "is *this key* within this distance?", and it holds only as long as the key can't be extracted or used remotely.

### Internet Geolocation and the Delay-Only Adversary

Active geolocation of an internet host works like multilateration with landmarks: servers at known positions measure round-trip times to the target, convert each to a disk, and intersect the disks. Constraint-Based Geolocation (CBG) is the method Weinberg et al. found most reliable among four they reimplemented ([IMC 2018](https://www.andrew.cmu.edu/user/nicolasc/publications/Weinberg-IMC18.pdf)).

Gill, Ganjali, Wong and Lie measured how a host that controls its own network can fool it ([USENIX Security 2010](https://people.cs.umass.edu/%7Ephillipa/papers/UsenixSec2010.pdf)):

- **Delay-adding adversary.** It holds back replies to each landmark so it looks farther from some than others. Against CBG, moves within North America landed a median 1,143 km from the forged target (671 km if it knew the landmarks' calibration). Pointing the move in the right direction worked 74 to 91% of the time. It could only push the host *away* from landmarks, so moving a European host to a specific country was impractical (minimum error 4,947 km). The size of the feasible region gave it away much of the time: a 1,000,000 km² threshold missed the speed-of-light adversary only 36% of the time overall.
- **Topology-faking adversary.** It controls a network with gateway routers in three or more places and fabricates internal routers, hops and reverse-DNS names. A European host was placed in the US with a median error of 929 km, every time, and with forged naming entries within 50 km half the time. Topology-aware methods did worse than plain delay-based ones, since they trust more inputs the adversary controls.

The lesson matches distance bounding: delay-based bounds hold up only if the target cannot reply early. With plain pings or TCP handshakes it sometimes can. Weinberg et al. note that a proxy in the middle can selectively delay packets *and* forge early SYN-ACKs, distorting round trips in both directions ([IMC 2018](https://www.andrew.cmu.edu/user/nicolasc/publications/Weinberg-IMC18.pdf)). Their study of 2,269 VPN servers from seven providers, claimed across 222 countries and territories, found 989 credible, 642 uncertain and 638 false; 401 of the false ones were on a different continent from the claim.

Abdou and van Oorschot designed verification for this setting: Client Presence Verification (CPV) and Server Location Verification (SLV), both delay-based and meant to survive VPNs and anonymizers ([arXiv 1906.11288](https://arxiv.org/abs/1906.11288v1)). SLV picks three verifiers around the claimed server location, each measures application-layer and TCP round trips, and each pair of verifiers checks that the server falls in a region between them. A pilot of about 200 PlanetLab experiments had 0% false accepts and 2.4% false rejects, and the author suggested uses such as location pinning in the browser and data-sovereignty checks ([APNIC, May 2018](https://blog.apnic.net/2018/05/25/securing-internet-geolocation-server-location-verification/)). Proving where *data* is held, rather than where a server answers, is the planned [[Data Residency and Sovereignty]] note's problem, and connects to the remote auditing in [[Proofs of Storage and Retrievability]].

### Signed Pings to Landmarks: Verifying Where a Chip Runs

The 2025-26 proposals for AI chip export controls combine the delay-only argument with the trusted-key escape ([IAPS](https://iaps.ai/research/location-verification-for-ai-chips), [Avellar and Grunewald, arXiv 2609.07637](https://arxiv.org/pdf/2609.07637)):

1. Each chip holds a unique key in its hardware root of trust (a firmware update on existing chips; IAPS points to the open-source Caliptra root of trust for new ones). This is the same machinery as attestation in [[Confidential Computing]].
2. Trusted landmark servers at known places, in or near data-centre hubs, send the chip a fresh nonce.
3. The chip signs the nonce and returns it; the landmark times the round trip and checks the signature.
4. The round trip gives an upper bound on how far *the key* is from the landmark. Several landmarks can trilaterate a region.

```mermaid
sequenceDiagram
    participant L as Landmark (known place, HSM)
    participant G as GPU (key in root of trust)
    L->>L: draw fresh nonce n, start timer
    L->>G: n
    G->>G: sign(n) with chip key
    G->>L: chip ID, sig(n)
    L->>L: stop timer, check signature
    Note over L: accept "within c x RTT / 2 of me"<br/>if signature valid and RTT short
```

Why it resists the obvious attacks:

- **Relays and proxies** near the landmark can't sign, so forwarding to the real chip only adds delay. Unlike a TCP handshake, there's nothing to answer early.
- **Faking distance upward** is pointless for a smuggler who wants to look *close* to a permitted landmark.

What it can't stop, as the sources list it:

| Weakness | Why |
|---|---|
| Key extraction or compromised firmware | The bound applies to the key. A key copied to a machine near the landmark answers for a chip that is elsewhere, the trusted-key version of [[#The Colluding-Prover Wall|collusion]]. |
| Compromised landmarks | An attacker controlling a landmark can report any time it likes ([Avellar and Grunewald](https://arxiv.org/pdf/2609.07637)). |
| Faster-than-assumed paths | Dark fibre or high-speed links can make a chip look closer than the calibrated estimate, unless the bound uses $c$ in vacuum ([Avellar and Grunewald](https://arxiv.org/pdf/2609.07637), and the [[#Which Speed Goes in the Formula|speed table]]). |
| Transit, storage, offline | Only works once the chip is installed and networked; silence is ambiguous ([CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf)). |
| Same-site diversion | It verifies location, not who uses the chip ([CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf)). |
| Detection, not prevention | It produces leads after diversion; it does not switch chips off ([CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf), [WSJ via iTiger](https://www.itiger.com/news/2691567670)). |

Numbers from the analyses:

| Item | Figure | Source |
|---|---|---|
| Prototype | A Singapore landmark verified an H100 in Singapore to within 300 miles (about 480 km) | [IAPS](https://iaps.ai/research/location-verification-for-ai-chips) |
| Accuracy, ~500 landmarks | Best case about 20 miles (city level), worst case about 1,000 miles (region level) | [CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf) |
| Accuracy, 39 landmarks | About 2,120 miles (continent level) | [CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf) |
| Firmware work | Under $1 million | [IAPS](https://iaps.ai/research/location-verification-for-ai-chips) |
| Landmark network | $2.5M to $12.5M a year for 100 to 500 landmarks (IAPS); $3.1M to $28.8M owned or $2.6M to $72.4M rented (CSET) | [IAPS](https://iaps.ai/research/location-verification-for-ai-chips), [CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf) |

*Worked example.* A licence says a chip runs in Singapore, and a landmark sits in a Singapore data centre. A smuggler moves the chip 1,500 km away and runs a relay in Singapore. The relay can't sign, so it forwards each nonce to the real chip. The round trip is at least $2 \times 1500 / 299.8 \approx 10$ ms, plus processing, against a threshold of about 1 ms. The check fails. If the smuggler instead extracted the key and put it on a box in Singapore, the check would pass, which is why the scheme is exactly as strong as the chip's key protection.

### Location Proofs From Witnesses

Where there's no infrastructure to measure from, other devices can vouch: "I heard you, so you were near me."

- **Infrastructure witnesses.** Saroiu and Wolman proposed Wi-Fi access points and cell towers handing out location proofs; short radio range means the receiver was nearby ([HotMobile 2009](https://www.microsoft.com/en-us/research/publication/enabling-new-mobile-applications-with-location-proofs/)).
- **Peer witnesses.** Phones vouch for each other. The problem is Sybils: an attacker can create virtual devices "in any number at any location without any cost". ProLoc (MPI-SWS) builds proofs in hindsight from recorded Bluetooth Low Energy encounters and location reports, relaxes them to "within $d$ of here", bounds movement with road-network travel-time maps, and ranks devices by a TrustRank variant seeded with trust anchors to spot fabricated clusters ([arXiv 2404.04297](https://ar5iv.labs.arxiv.org/html/2404.04297)). It was evaluated on a dataset of 850 devices over three years.
- **Token-rewarded witnesses.** Helium's IoT proof of coverage had hotspots send beacons and paid others for witnessing them. Witness reports used signal strength, not time of flight, so they gave no distance bound. HIP 58 (2022) proposed treating witnesses beyond 100 km as invalid after finding that about 7,000 of nearly 700,000 gateways got over 10% of witness activity from beyond that range, and nearly a third of the hardest-hit ones were already on the denylist ([HIP 58](https://github.com/helium/HIP/blob/main/0058-poc-distance-limit.md)).

Witness schemes inherit the [[#The Colluding-Prover Wall|collusion problem]] in its plainest form: if witnesses and prover are the same party, the proof proves nothing. Defences come from outside cryptography, through trust graphs, stake ([[Proof-of-Stake Consensus]]) or, as Helium finally chose, paying for actual use instead of proofs.

### Checking a Broadcast Position: ADS-B

Aircraft broadcast their own GNSS position over ADS-B with no authentication. Ground receivers can check it the way hidden base stations do: compute a position from time differences of arrival at four or more receivers and compare. Strohmeier et al. report multilateration median errors around 92 m with five sensors in OpenSky data, and a fingerprinting alternative (k-nearest neighbours) with mean errors of 122 to 312 m depending on sensor count. For *sequences* of claims, they cite a proof that a stationary attacker can't fake propagation-delay differences at more than three receivers at once ([DASC 2015](https://www.cs.ox.ac.uk/files/7797/Strohmeier%20-%20DASC%202015%20-%20Paper.pdf)). A determined attacker with one transmitter can still steer a multilateration fix; multiple receivers narrow where it could be, but the paper does not analyse attackers with several synchronized transmitters. This is a one-way setting like [[Signal-Level GNSS Authentication|GNSS]], but the verifiers are the ones receiving, so geometry, not a challenge, is what the attacker must beat.

### The Options Side by Side

| Technique | What it proves | Handles | Breaks under |
|---|---|---|---|
| Single distance bound | "Within $d$ of this verifier" | Relays, delay | Early reply at the physical layer; key sharing |
| Verifiable multilateration | "Inside this triangle, at this point" | A lone cheater | Colluding provers; positions outside the triangle |
| Hidden or mobile verifiers | Claim consistent with listeners it couldn't see | A cheater who must guess verifier positions | Discovered verifiers; cloned nodes |
| Delay-based internet geolocation (unsigned) | A rough region, for honest hosts | Little | Delay padding, faked topology, early SYN-ACKs |
| Signed pings to landmarks | "This key is within $d$ of that landmark" | Relays, proxies | Key extraction, bad landmarks, faster-than-assumed links |
| Bounded retrieval | Position, information-theoretically | Colluders with bounded storage | Adversaries who can store the challenges |
| Quantum position verification | Position, device-independent in the 2026 version | Colluders without much pre-shared entanglement | Large entanglement; photon loss |
| Witness location proofs | "Some trusted peer saw me" | Lone cheaters, with a trust graph | Sybils and colluding witnesses |

## ***Where It Is Now***

---

*As of December 26, 2026, the action is in export-control policy, where Congress has passed a bill that names ping-based checks as one option; in quantum optics, where a full protocol now runs in the lab; and in decentralized wireless networks, which gave up on radio location proofs.*

- **AI chip location verification.** Nvidia has reportedly built location verification from communication delays to its own servers, reportedly debuting on Blackwell ([Avellar and Grunewald](https://arxiv.org/pdf/2609.07637)). It announced Fleet Intelligence in December 2025 and confirmed to Reuters that it can indicate which country chips are in, without quantifying accuracy ([MIT Technology Review, Nov 12, 2026](https://www.technologyreview.com/2026/11/12/1148483/nvidia-chip-tracking/amp/)). The Semiconductor Industry Association opposed the Chip Security Act's tracking mandates in March 2026 as "new, untested, and potentially infeasible" (same source). On November 30 Nvidia said it would require Fleet Intelligence for non-US "Neocloud" providers, to verify the identity and location of their chips ([NVIDIA](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs)). The House bill (H.R.3447) passed the House Foreign Affairs Committee unanimously in March 2026 ([Avellar and Grunewald](https://arxiv.org/pdf/2609.07637)).
- **The law.** The Chip Security Act was first carried in both chambers' FY2027 defence bill texts ([Manufacturing Dive, Dec 11](https://manufacturingdive.com/news/fy-2027-ndaa-restricts-exports-advanced-semiconductors-nvidia/876996), [CNAS, Dec 10](https://www.cnas.org/publications/commentary/sharper-the-2027-ndaa)). That bill stalled, so Congress passed the chip measures on their own as S. 6088, by unanimous consent in the Senate on December 20 and 331 to 0 in the House on December 21 ([Roll Call](https://www.rollcall.com/2026/12/21/chips-export-package-cleared-for-trumps-signature)). The president said on December 24 that he would sign it, and no source read shows a signature yet ([ABC News](https://abcnews.com/Politics/trump-hell-sign-chip-export-control-bill-congress/story?id=139175009)). Within a year of enactment, Commerce must require a mechanism on exported data-centre AI chips that can verify they weren't diverted. The ping test is one listed example, beside on-site audits and company attestations, so it isn't mandatory. The text doesn't direct Commerce to require kill switches, geofencing or hardware changes for location checks ([enrolled bill](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html)). Foster champions the ping test itself ([WSJ via iTiger, Dec 14](https://www.itiger.com/news/2691567670)). [[Hardware-Enabled Compute Governance#The Law|Hardware-Enabled Compute Governance]] covers the rest of the section and the arguments around it.
- **Cost and design advice.** CSET's September 2026 study rated ping-based verification and physical inspections the only two of seven methods meeting all four of its criteria, found inspections never beat it on detections per dollar across more than ten million simulated scenarios, and recommended firmware-based signing with landmarks run by certified third parties ([CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf)). Feldgoise put the government's cost at $3 million to $72 million a year ([WSJ via iTiger](https://www.itiger.com/news/2691567670)).
- **Quantum position verification.** Kavuri, Shalm, Glancy and colleagues published the first complete, loophole-free, device-independent demonstration in *Nature* on November 18, 2026, secure against adversaries weakly entangled before each trial; the protocol in general is described as loss tolerant ([NIST](https://nist.gov/news-events/news/2026/11/quantum-physics-can-verify-persons-location-nist-researchers-show), [arXiv 2601.16892](https://arxiv.org/abs/2601.16892)).
- **Helium.** HIP 149, approved with a start date of June 2, 2026, retired Proof-of-Coverage from both the Mobile and IoT verifier oracles, saying that PoC "pays for existing rather than for serving subscribers" ([HIP 149](https://raw.githubusercontent.com/helium/HIP/main/0149-helium-utility-and-emissions-realignment.md)). In August 2026 Helium's Advisory Council recommended moving IoT to another operator or decommissioning it, and Nova Labs set a goal of finishing that before the end of 2026 ([HeliumGeek](https://heliumgeek.com/faq/hip149-iot-heliumgeek-changes.html)).

## ***Trade-offs & Open Problems***

---

*Every deployed scheme trades accuracy against safety, and every secure one rests on an assumption outside the protocol: trusted verifiers, a key that can't move, or adversaries with limited storage or entanglement.*

- **Safe bounds are coarse.** Using $c$ in vacuum makes the bound unbeatable but loose; calibrated speeds give tight regions that a faster path can beat. Data centres near a border, or neighbouring sites in one city, may be impossible to tell apart ([CSET](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf)).
- **Upper bounds only.** Timing proves "close to here", never "far from there". Showing a chip is *not* in a forbidden country needs a nearby trusted landmark whose disk excludes it.
- **The key is the prover.** Trusted-hardware schemes verify a key's position. Their security equals the chip's resistance to key extraction and firmware compromise, plus the landmarks' integrity.
- **Collusion is fundamental.** Without bounded storage, quantum assumptions or non-transferable keys, classical position verification against colluders is impossible ([Chandran et al.](https://eprint.iacr.org/2009/364)).
- **Quantum isn't ready.** The NIST run was 195 m across one campus; scaling needs high-fidelity quantum networks, and how much entanglement an attack really needs is still open ([NIST](https://nist.gov/news-events/news/2026/11/quantum-physics-can-verify-persons-location-nist-researchers-show), [UvA](https://pure.uva.nl/ws/files/10088090/Position_based_quantum_cryptography.pdf)).
- **Witness networks need an identity layer.** Peer-vouched proofs need a defence against Sybils (trust ranking, stake or real usage), and Helium's experience suggests token rewards for coverage invite gaming faster than the checks improve.
- **Privacy.** Infrastructure-centric localization reveals the node's position to the system ([talk slides](https://scispace.com/pdf/secure-location-verification-with-hidden-and-mobile-base-1ot4ene7dp.pdf)), and chip tracking raises questions about what operators must reveal; the bill Congress passed doesn't direct Commerce to require kill switches or hardware changes for tracking ([enrolled bill](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html)).

## ***Resources***

---

*Start with Čapkun and Hubaux for the geometry, Chandran et al. for the limit, Gill et al. and Weinberg et al. for the internet, and CSET for how it is being deployed.*

- [Čapkun and Hubaux, "Secure Positioning in Wireless Networks", IEEE JSAC 2006](https://infoscience.epfl.ch/record/99327/files/secpos_JSAC.pdf): verifiable multilateration.
- [Čapkun, Rasmussen, Čagalj, Srivastava, IEEE TMC 2008](https://www.cs.ox.ac.uk/publications/publication7162-abstract.html) and [talk slides](https://scispace.com/pdf/secure-location-verification-with-hidden-and-mobile-base-1ot4ene7dp.pdf): hidden and mobile base stations.
- [Chandran, Goyal, Moriarty, Ostrovsky, "Position Based Cryptography", CRYPTO 2009](https://eprint.iacr.org/2009/364): the impossibility result and the bounded retrieval model.
- [Buhrman et al., "Position-Based Quantum Cryptography: Impossibility and Constructions"](https://www.arxiv.org/abs/1009.2490v4) and [the UvA thesis treatment](https://pure.uva.nl/ws/files/10088090/Position_based_quantum_cryptography.pdf).
- [Kavuri et al., "Quantum Position Verification with Remote Untrusted Devices"](https://arxiv.org/abs/2601.16892) and [NIST's account](https://nist.gov/news-events/news/2026/11/quantum-physics-can-verify-persons-location-nist-researchers-show).
- [Gill, Ganjali, Wong, Lie, "Dude, where's that IP?", USENIX Security 2010](https://people.cs.umass.edu/%7Ephillipa/papers/UsenixSec2010.pdf): attacks on delay- and topology-based geolocation.
- [Weinberg et al., "How to Catch when Proxies Lie", IMC 2018](https://www.andrew.cmu.edu/user/nicolasc/publications/Weinberg-IMC18.pdf) and [CMU summary](https://www.cmu.edu/news/stories/archives/2018/december/lies-about-server-locations.html).
- [Abdou and van Oorschot, "Secure Client and Server Geolocation Over the Internet"](https://arxiv.org/abs/1906.11288v1) and [APNIC post on SLV](https://blog.apnic.net/2018/05/25/securing-internet-geolocation-server-location-verification/).
- [Saroiu and Wolman, "Enabling New Mobile Applications with Location Proofs", HotMobile 2009](https://www.microsoft.com/en-us/research/publication/enabling-new-mobile-applications-with-location-proofs/).
- [De Viti et al., "ProLoc: Robust Location Proofs in Hindsight"](https://ar5iv.labs.arxiv.org/html/2404.04297).
- [Helium HIP 58](https://github.com/helium/HIP/blob/main/0058-poc-distance-limit.md), [HIP 149](https://raw.githubusercontent.com/helium/HIP/main/0149-helium-utility-and-emissions-realignment.md) and [HeliumGeek on HIP 149](https://heliumgeek.com/faq/hip149-iot-heliumgeek-changes.html).
- [Strohmeier et al., "OpenSky: A Swiss Army Knife for Air Traffic Security Research", DASC 2015](https://www.cs.ox.ac.uk/files/7797/Strohmeier%20-%20DASC%202015%20-%20Paper.pdf).
- [IAPS, "Location Verification for AI Chips"](https://iaps.ai/research/location-verification-for-ai-chips), [Avellar and Grunewald, "Near-Term Verification Methods for AI Chip Exports"](https://arxiv.org/pdf/2609.07637) and [CSET key takeaways](https://cset.georgetown.edu/wp-content/uploads/CSET-Key-Takeaways-Tracking-AI-Chips.pdf).
- [MIT Technology Review on Nvidia and the Chip Security Act](https://www.technologyreview.com/2026/11/12/1148483/nvidia-chip-tracking/amp/), [WSJ's "one-millisecond test" via iTiger](https://www.itiger.com/news/2691567670), [S. 6088 as enrolled](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html), [Roll Call on its passage](https://www.rollcall.com/2026/12/21/chips-export-package-cleared-for-trumps-signature), [Manufacturing Dive on the FY2027 NDAA](https://manufacturingdive.com/news/fy-2027-ndaa-restricts-exports-advanced-semiconductors-nvidia/876996), [CNAS](https://www.cnas.org/publications/commentary/sharper-the-2027-ndaa).

## ***Related Notes***

---

*Position verification is distance bounding repeated across several verifiers, plus an answer to the question of who else might be answering.*

- [[Distance Bounding and Secure Ranging]]: the single-verifier bound, terrorist fraud and the physical-layer attacks every scheme here depends on.
- [[Signal-Level GNSS Authentication]]: why a device's own GNSS fix can't prove its location.
- [[Securing Time]] and [[Clock Synchronization]]: the same "delay can only be added" rule, applied to time.
- [[Broadcast Authentication and Delayed Key Disclosure]]: one-way broadcast settings like ADS-B and GNSS.
- [[TEE-Attested Block Building]]: Proof of Cloud, which shows that an attested machine sits in a known provider's data centre.
- [[Hardware-Enabled Compute Governance]]: the other things a chip could be made to prove or enforce, such as usage and licences, and the policy around them.
- [[Confidential Computing]]: hardware roots of trust and attestation, which chip location checks build on.
- [[Failure Models]] and [[Byzantine Fault Tolerance]]: adversary models; colluding provers are Byzantine nodes with geometry.
- [[Proof-of-Stake Consensus]] and [[Peer Discovery and Kademlia DHTs]]: Sybil resistance and eclipse attacks, the identity problems witness proofs inherit.
- [[Proofs of Storage and Retrievability]] and [[Data Residency and Sovereignty]]: proving what a remote node stores, and where data must stay.
- [[Verifiable Delay Functions and Randomness Beacons]]: another design where security rests on time passing.
