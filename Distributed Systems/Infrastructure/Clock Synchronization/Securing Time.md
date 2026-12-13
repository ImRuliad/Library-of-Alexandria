---
tags:
  - distributed-systems
  - infrastructure
  - clock-synchronization
  - security
  - time-and-clocks
status: complete
sources:
  - https://www.rfc-editor.org/rfc/rfc8915
  - https://www.rfc-editor.org/rfc/rfc10049.html
  - https://www.rfc-editor.org/rfc/rfc9523.xml
  - https://www.cs.bu.edu/~goldbe/papers/NTPattacks.html
  - https://arxiv.org/abs/2602.12321
  - https://www.sidnlabs.nl/downloads/4ZYbgAM6xtydn2DCkwMctt/e31f9ba9784d5901b5db3a5a639f26e9/BigTime_Characterizing_Large_Time_Service_Providers_tech_report_20260623.pdf
  - https://datatracker.ietf.org/doc/minutes-126-ntp-202607211430/
  - https://ftp.kaist.ac.kr/ietf/draft-ietf-ntp-nts-for-ptp-04.html
  - https://datatracker.ietf.org/doc/html/draft-ietf-ntp-ntpv5-09
  - https://www.omgubuntu.co.uk/2025/06/ubuntu-chrony-nts-default-25-10
  - https://man.archlinux.org/man/chrony.conf.5.txt
  - https://www.mpi-inf.mpg.de/fileadmin/inf/d1/teaching/summer19/tkds/Lec04.pdf
  - https://www.ics.uci.edu/~cs237/reading/files/An%20Optimal%20Internal%20Clock%20Synchronization%20Algorithm.pdf
  - https://www.euspa.europa.eu/galileo-osnma
  - https://www.euspa.europa.eu/newsroom-events/news/testing-operations-galileo-osnma-service-now-available-users
  - https://www.GPS.gov/systems/gps/performance/2016-UTC-offset-anomaly-impact.pdf
  - https://ideas.repec.org/a/eee/ijocip/v5y2012i3p146-153.html
  - https://www.khaleejtimes.com/business/gps-spoofers-hack-time-on-commercial-airlines-researchers-say?amp=1
  - https://www.lrt.lt/en/news-in-english/19/2862230/gps-jamming-incidents-reported-by-pilots-continue-in-lithuania-regulator-says
  - https://www.easa.europa.eu/en/domains/air-operations/global-navigation-satellite-system-outages-and-alterations
  - https://www.gov.uk/government/news/landmark-government-investment-to-safeguard-the-essential-signals-we-all-rely-on
  - https://dhs.gov/sites/default/files/publications/2020_12_resilient_pnt_conformance_framework.pdf
  - https://www.federalregister.gov/documents/2020/02/18/2020-03337/strengthening-national-resilience-through-responsible-use-of-positioning-navigation-and-timing
  - https://docs.cockroachlabs.com/docs/v24.3/operational-faqs.md
  - https://web.mit.edu/Kerberos/www/krb5-current/doc/admin/conf_files/krb5_conf.html
created: 2026-11-28
updated: 2026-12-13
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where an Attacker Can Stand|Where an Attacker Can Stand]]
    - [[#What Cryptography Can and Can't Fix|What Cryptography Can and Can't Fix]]
    - [[#Outvoting Liars: Byzantine Clock Synchronization|Outvoting Liars: Byzantine Clock Synchronization]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Attacks on Plain NTP|Attacks on Plain NTP]]
    - [[#NTS: Authenticated NTP|NTS: Authenticated NTP]]
    - [[#Khronos: Many Servers, Trimmed|Khronos: Many Servers, Trimmed]]
    - [[#Roughtime: Time With Receipts|Roughtime: Time With Receipts]]
    - [[#Securing PTP|Securing PTP]]
    - [[#GNSS: Jamming, Spoofing and OSNMA|GNSS: Jamming, Spoofing and OSNMA]]
    - [[#Resilient Timing Architecture|Resilient Timing Architecture]]
    - [[#What a Lying Clock Does to a Distributed System|What a Lying Clock Does to a Distributed System]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Time is a security input: certificates, tickets, leases and timestamp-ordered databases all trust the local clock. This note covers how that clock can be attacked (on the network, at the server, and at the satellite signal) and the defenses that exist in late 2026.*

- **Plain NTP is unauthenticated UDP.** An attacker on the path can rewrite replies; Malhotra et al. showed in 2015 that even off-path attackers could stop or shift clients with spoofed Kiss-o'-Death packets and IPv4 fragments ([BU](https://www.cs.bu.edu/~goldbe/papers/NTPattacks.html)).
- **NTS (RFC 8915, 2020) authenticates NTP** with a TLS 1.3 key exchange and stateless cookies. It stops forged packets but not **delay attacks**, which no cryptography can stop; their damage is capped at half the round-trip delay ([RFC 8915 §8.6](https://www.rfc-editor.org/rfc/rfc8915)).
- **Lying servers are outvoted, not decrypted away.** Byzantine clock sync needs more than three times as many clocks as liars ($n > 3f$), and practical clients trim the extremes: **Khronos** (RFC 9523, 2024) samples many pool servers and discards the top and bottom thirds ([RFC 9523](https://www.rfc-editor.org/rfc/rfc9523.xml)).
- **Roughtime (RFC 10049, Oct 2026) adds receipts.** Signed replies chained by nonce mean a lying server leaves a cryptographic **malfeasance report** anyone can verify ([RFC 10049](https://www.rfc-editor.org/rfc/rfc10049.html)).
- **The root of the tree is radio.** Almost all reference time comes from GNSS, which is easy to jam and spoof; Lithuanian pilots alone filed a record 1,022 jamming reports in June 2025 ([LRT](https://www.lrt.lt/en/news-in-english/19/2862230/gps-jamming-incidents-reported-by-pilots-continue-in-lithuania-regulator-says)). Galileo's **OSNMA** authenticates navigation data since July 2025, and governments are funding terrestrial backups such as eLoran ([EUSPA](https://www.euspa.europa.eu/newsroom-events/news/testing-operations-galileo-osnma-service-now-available-users), [GOV.UK](https://www.gov.uk/government/news/landmark-government-investment-to-safeguard-the-essential-signals-we-all-rely-on)).
- **Where it is now (Nov 2026):** NTS is on by default in new Ubuntu installs but offered by only 2 of 7 large public time providers; 10 or fewer malicious servers could capture most NTP Pool traffic in 90% of countries; NTPv5 aims for last call by year end; IEEE 1588 security work and NTS-for-PTP are in drafting ([BigTime](https://www.sidnlabs.nl/downloads/4ZYbgAM6xtydn2DCkwMctt/e31f9ba9784d5901b5db3a5a639f26e9/BigTime_Characterizing_Large_Time_Service_Providers_tech_report_20260623.pdf), [Beverly and Rye](https://arxiv.org/abs/2602.12321), [IETF 126](https://datatracker.ietf.org/doc/minutes-126-ntp-202607211430/)).

## ***The Problem***
---
*[[Clock Synchronization]] assumes the servers and the network are honest and only noisy. Security drops that assumption: an attacker who controls your idea of "now" controls everything that expires, orders by time, or waits out an uncertainty window.*

| What trusts the clock | What a shifted clock does | Example |
|---|---|---|
| TLS certificates, DNSSEC signatures, RPKI | Shift back to accept expired or revoked credentials; shift forward to reject valid ones (denial of service) | Malhotra et al. list TLS, DNSSEC, RPKI, Kerberos and Bitcoin as exposed ([BU](https://www.cs.bu.edu/~goldbe/papers/NTPattacks.html)) |
| Kerberos and other ticket systems | Tickets accepted or refused outside their window | MIT Kerberos tolerates 300 s of skew by default ([krb5.conf](https://web.mit.edu/Kerberos/www/krb5-current/doc/admin/conf_files/krb5_conf.html)) |
| [[Leases and Fencing\|Leases]] | A holder whose clock runs slow keeps acting after its lease expired, giving two leaders | See [[#What a Lying Clock Does to a Distributed System]] |
| [[Time and Clocks\|HLC and TrueTime databases]] | Skew beyond the configured bound breaks real-time ordering guarantees | CockroachDB: violations of single-key linearizability between causally dependent transactions ([CockroachDB](https://docs.cockroachlabs.com/docs/v24.3/operational-faqs.md)) |
| Encrypted links with time-checked keys | Keys look expired, so the system locks itself out | An airliner's clocks were spoofed forward by years and it was grounded for weeks ([Khaleej Times/Reuters, Aug 2024](https://www.khaleejtimes.com/business/gps-spoofers-hack-time-on-commercial-airlines-researchers-say?amp=1)) |
| Power grid measurement (PMUs) | Phase measurements become wrong | A few tens of µs exceeds the PMU phase-error limit; spoofing could trip a generator ([Shepard et al., 2012](https://ideas.repec.org/a/eee/ijocip/v5y2012i3p146-153.html)) |

Two facts make this harder than ordinary security. First, there is a **bootstrap loop**: checking a certificate needs the time, and getting authenticated time needs a certificate (RFC 10049 positions Roughtime as the way out; [RFC 10049 §1](https://www.rfc-editor.org/rfc/rfc10049.html)). Second, a clock attack can be **invisible**: a slow skew looks exactly like normal drift until the damage is done.

## ***Foundations***
---
*Three ideas carry the whole topic: where the attacker sits, what signatures can and can't prove about time, and how many honest clocks you need to outvote liars.*

#### **Where an Attacker Can Stand**

```mermaid
flowchart LR
    subgraph RF["Radio"]
        SAT["GNSS satellites"]
    end
    subgraph TOP["Reference"]
        GM["Grandmaster / stratum 1<br/>(GNSS receiver + oscillator)"]
    end
    subgraph NET["Network"]
        SRV["NTP / PTP / Roughtime servers"]
        PATH["Routers, switches, DNS, BGP"]
    end
    subgraph HOST["Host"]
        D["chrony / ptp4l"] --> APP["Applications"]
    end
    SAT -->|"A: jam or spoof"| GM
    GM --> SRV
    SRV -->|"B: malicious or broken server"| PATH
    PATH -->|"C: on-path rewrite or delay<br/>D: off-path spoof"| D
```

| Position | What it can do | Main defense |
|---|---|---|
| **A. Radio** | Jam (no time, so holdover) or spoof (wrong time with a valid-looking signal) | Holdover oscillators, multiple constellations, OSNMA, terrestrial backups |
| **B. A server** | Serve any time it likes, signed or not | Many independent servers and outvoting; Roughtime receipts |
| **C. On the path** | Rewrite, drop or delay packets (BGP or DNS hijack puts an attacker here) | NTS against rewrite; nothing against pure delay except the delay bound and diverse paths |
| **D. Off the path** | Spoof packets without seeing replies | NTS; randomized ports and origin timestamps |

#### **What Cryptography Can and Can't Fix**

NTP and PTP estimate offset from four timestamps (see [[Clock Synchronization]]): $T_1$ client send, $T_2$ server receive, $T_3$ server send, $T_4$ client receive.

$$\theta = \frac{(T_2 - T_1) + (T_3 - T_4)}{2}, \qquad \delta = (T_4 - T_1) - (T_3 - T_2)$$

*In plain English: the offset $\theta$ assumes the trip out took as long as the trip back; $\delta$ is the round-trip time spent on the network.*

A **delay attack** holds one direction's packet back by $\Delta$. Every byte is authentic, so signatures can't catch it, but the estimate moves by $\Delta/2$ and the measured round trip grows by $\Delta$:

$$\text{error} = \frac{\Delta}{2} \le \frac{\delta}{2}$$

*In plain English: an attacker who only delays can never move you further than half the round trip you actually measured.* It is the same rule that lets [[Distance Bounding and Secure Ranging|distance bounding]] turn a round trip into an upper bound on distance: delay can be added, never removed.

**Worked example.** True offset 0, symmetric 5 ms each way, so $\delta = 10$ ms and $\theta = 0$. The attacker holds every reply for 40 ms. Now $T_4$ is 40 ms later: $\theta = -20$ ms, $\delta = 50$ ms. The client is 20 ms wrong, but its honest error bound, which adds $\delta/2 = 25$ ms (as ClockBound and TrueTime do), still contains the truth. The bound gets wider, not wrong. That is why RFC 8915 caps a delay attack at MAXDIST/2 ([RFC 8915 §8.6](https://www.rfc-editor.org/rfc/rfc8915)) and why an error bound that includes root delay is itself a security property. The catch is availability: a client that rejects samples with large $\delta$ can be starved, and one that doesn't can be pulled by up to $\delta/2$.

So cryptography gives **origin authentication** (this reply came from that server, unmodified, and answers my request), not **truth** (the server's clock is right) and not **timeliness** (the network carried it promptly).

#### **Outvoting Liars: Byzantine Clock Synchronization**

If a server can lie, the only defense is more servers. The classic results:

- **$n > 3f$.** With $f$ arbitrarily faulty clocks and no signatures, synchronization is impossible when $n \le 3f$ (Dolev, Halpern and Strong, 1986; [MPI lecture notes](https://www.mpi-inf.mpg.de/fileadmin/inf/d1/teaching/summer19/tkds/Lec04.pdf)). The same bound as [[Byzantine Fault Tolerance|Byzantine agreement]], for the same reason: a two-faced liar can tell different honest nodes different times.
- **Fault-tolerant midpoint.** Lundelius Welch and Lynch (1988): collect $n$ readings, drop the $f$ smallest and $f$ largest, take the midpoint of what is left ([Fetzer and Cristian](https://www.ics.uci.edu/~cs237/reading/files/An%20Optimal%20Internal%20Clock%20Synchronization%20Algorithm.pdf)).

$$\text{FTM}(x_1 \le \dots \le x_n) = \frac{x_{f+1} + x_{n-f}}{2}$$

*In plain English: throw away as many readings at each end as there could be liars; whatever survives is bracketed by honest clocks.*

**Worked example, $n = 4$, $f = 1$.** Offsets: honest +2, +3, +4 ms; liar +900 ms. Sorted: 2, 3, 4, 900. Drop 2 and 900, midpoint of 3 and 4 is **+3.5 ms**. If the liar instead says −900, sort gives −900, 2, 3, 4; drop both ends, midpoint **+2.5 ms**. Either way the liar can only move the answer within the honest range.

NTP's selection works the same way for external sync: it intersects the servers' confidence intervals and keeps the sources ("truechimers") that overlap, discarding the rest as falsetickers. chrony adds knobs that make this safer: `minsources` requires several sources to agree before the clock moves, `maxchange` refuses implausibly large corrections, and `maxdistance` (default 3 s) drops sources with too large an error bound ([chrony.conf](https://man.archlinux.org/man/chrony.conf.5.txt)). The weak point is independence: four servers run by one operator, or reached through one hijacked prefix, are one vote.

## ***How We Got Here***
---
*Time security moved from theory (how many liars can you tolerate) to attacks on deployed NTP in 2015, to authenticated protocols in 2020, and now to the radio layer, where state actors jam and spoof at scale.*

```mermaid
timeline
    title Securing time
    1986 : n > 3f lower bound (Dolev, Halpern, Strong)
    1988 : Fault-tolerant midpoint (Lundelius Welch, Lynch)
    2012 : GPS spoofing shown to break PMU timing
    2015 : Off-path NTP attacks (Malhotra et al.)
    2016 : GPS UTC offset anomaly, ~13 µs
    2020 : EO 13905 and DHS resilience levels, NTS (RFC 8915)
    2024 : Khronos (RFC 9523), airliner clocks spoofed by years
    2025 : Galileo OSNMA operational, NTS default in Ubuntu 25.10
    2026 : NTP Pool monopoly study, Roughtime (RFC 10049)
```

| Year | Step | What it fixed or revealed | Source |
|---|---|---|---|
| 1986 to 1988 | **$n > 3f$ bound and the fault-tolerant midpoint.** | How many liars a clock ensemble can survive, and how to combine readings. | [MPI notes](https://www.mpi-inf.mpg.de/fileadmin/inf/d1/teaching/summer19/tkds/Lec04.pdf), [Fetzer and Cristian](https://www.ics.uci.edu/~cs237/reading/files/An%20Optimal%20Internal%20Clock%20Synchronization%20Algorithm.pdf) |
| 2012 | **PMU spoofing.** Counterfeit GPS shifts a grid sensor's timestamps; tens of µs breaks its spec. | Timing receivers are a physical attack surface. | [Shepard et al.](https://ideas.repec.org/a/eee/ijocip/v5y2012i3p146-153.html) |
| 2015 | **Attacking the Network Time Protocol.** Spoofed Kiss-o'-Death (CVE-2015-7704), "priming the pump" (CVE-2015-7705), reboot time-shifting past the panic threshold (CVE-2015-5300), IPv4 fragmentation shifts. | Even off-path attackers could disable or shift ntpd. | [Malhotra et al., NDSS 2016](https://www.cs.bu.edu/~goldbe/papers/NTPattacks.html) |
| 2016 | **GPS UTC offset anomaly.** 15 satellites broadcast a bad UTC correction for up to 13.5 hours, an error of about 13 µs. | A fault at the very top of the tree, with no attacker at all; receivers that honored the data's fit interval were fine. | [GPS.gov](https://www.GPS.gov/systems/gps/performance/2016-UTC-offset-anomaly-impact.pdf) |
| 2020 | **EO 13905** (Feb) asks for responsible use of PNT; **DHS Resilient PNT Conformance Framework** defines levels 0 to 4; **NTS** published (Sept). | Policy names timing as critical infrastructure; NTP gets real authentication. | [Federal Register](https://www.federalregister.gov/documents/2020/02/18/2020-03337/strengthening-national-resilience-through-responsible-use-of-positioning-navigation-and-timing), [DHS](https://dhs.gov/sites/default/files/publications/2020_12_resilient_pnt_conformance_framework.pdf), [RFC 8915](https://www.rfc-editor.org/rfc/rfc8915) |
| 2024 | **Khronos** (RFC 9523, Feb, Informational). DEF CON talk: an airliner's clocks spoofed forward by years (Aug). | Server-side liars handled by sampling; spoofing proven to hit time, not only position. | [RFC 9523](https://www.rfc-editor.org/rfc/rfc9523.xml), [Reuters via Khaleej Times](https://www.khaleejtimes.com/business/gps-spoofers-hack-time-on-commercial-airlines-researchers-say?amp=1) |
| 2025 | **OSNMA** declared operational (24 July); **Ubuntu 25.10** ships chrony with NTS by default (Oct); **UK** commits £155m to eLoran and a National Timing Centre (Nov). | First authenticated open GNSS service; first mainstream OS with authenticated time by default; terrestrial backup funded. | [EUSPA](https://www.euspa.europa.eu/newsroom-events/news/testing-operations-galileo-osnma-service-now-available-users), [OMG Ubuntu](https://www.omgubuntu.co.uk/2025/06/ubuntu-chrony-nts-default-25-10), [GOV.UK](https://www.gov.uk/government/news/landmark-government-investment-to-safeguard-the-essential-signals-we-all-rely-on) |
| 2026 | **NTP Pool monopoly study** (Feb); **Roughtime** RFC 10049 (Oct). | The pool is less independent than it looks; lying servers can now be caught with proof. | [Beverly and Rye](https://arxiv.org/abs/2602.12321), [RFC 10049](https://www.rfc-editor.org/rfc/rfc10049.html) |

## ***How It Works***
---
*Each defense covers one attacker position from [[#Where an Attacker Can Stand]]. None covers all of them, which is why a real deployment layers them.*

#### **Attacks on Plain NTP**
From the Boston University study ([Malhotra et al.](https://www.cs.bu.edu/~goldbe/papers/NTPattacks.html)), the patterns worth remembering:

| Attack | Position | Idea | Effect |
|---|---|---|---|
| Spoofed **Kiss-o'-Death** | Off-path | One forged "stop asking me" packet per configured server | Client stops polling for days; then any drift or other attack goes unchecked |
| **Priming the pump** | Off-path | Flood servers with queries spoofed from the victim so the servers send real KoDs | Same denial, survives the patch for the first |
| **Small-step-big-step / reboot** | On-path | Exploit ntpd's behavior on restart to get past the ~16 minute panic threshold | Large shifts: expire caches, accept old credentials |
| **IPv4 fragmentation** | Off-path | Forge overlapping fragments the OS reassembles into a self-consistent reply | Time shift without seeing traffic, depends on OS fragment policy |

The common lesson: **unauthenticated control messages** (KoD, rate limits) are as dangerous as forged time, and **first sync** (boot, restart) is when clients accept the biggest jumps.

#### **NTS: Authenticated NTP**

```mermaid
sequenceDiagram
    participant C as Client
    participant KE as NTS-KE server (TCP 4460)
    participant S as NTP server (UDP 123)
    C->>KE: TLS 1.3 handshake, ALPN "ntske/1"
    KE-->>C: AEAD algorithm, 8 cookies (server state, encrypted to itself)
    Note over C,KE: TLS closes. Keys derived from the TLS session.
    C->>S: NTP request + Unique ID + 1 cookie + placeholders, MAC'd
    S-->>C: NTP reply + same Unique ID + fresh cookies (encrypted), MAC'd
    Note over C: Check MAC and that Unique ID matches an outstanding request
```

The details from [RFC 8915](https://www.rfc-editor.org/rfc/rfc8915):

- **Key exchange** runs over TLS 1.3 or later (never earlier) on TCP port 4460 with ALPN `ntske/1`. The client and server export keys from the TLS session; the mandatory AEAD is AEAD_AES_SIV_CMAC_256.
- **Stateless server.** The server packs the keys into opaque **cookies** it encrypts to itself, sends eight at the start, and returns a fresh one for each one used, plus one per **placeholder** the client sends (at most seven). A server can therefore serve millions of clients with no per-client table, the same property that makes plain NTP scale.
- **Unlinkability.** A client uses each cookie once, so an observer can't link requests from a laptop moving between networks.
- **Replay** protection is for the client: a 32-byte random Unique Identifier must be echoed.
- **Not covered:** delay attacks (above), confidentiality of NTP headers, and **unauthenticated KoD**, which an on-path attacker can still forge to cause denial of service (§8.3).

Two operational traps. NTS needs a certificate check, which needs roughly correct time, so a device that boots at 1970 can't validate the server; chrony's `nocerttimecheck` disables the check for the first N updates as a "last resort" ([chrony.conf](https://man.archlinux.org/man/chrony.conf.5.txt)), and Roughtime exists to break this loop properly. And NTS is per server: there is no NTS for "pool.ntp.org" as a whole yet, which is what the NTS pool drafts address (see [[#Where It Is Now]]).

#### **Khronos: Many Servers, Trimmed**
Khronos (RFC 9523, Informational, Feb 2024; Rozen-Schiff, Dolev, Schapira, Mizrahi) is a watchdog that runs beside NTPv4 and defends against **compromised servers**, not forged packets ([RFC 9523](https://www.rfc-editor.org/rfc/rfc9523.xml)):

1. **Calibrate** about every two weeks: query DNS repeatedly to collect a pool of up to hundreds of servers (≈125 queries for 500 addresses).
2. **Poll** about 10 times less often than NTP: pick $m$ random servers, drop the lowest and highest third of offsets.
3. **Check** that the survivors agree (spread ≤ $2w$) and that their average is within $\text{ERR} + 2w$ of the offset expected since the last poll ($\text{ERR}$ bounds clock error between polls). If not, resample; after $K$ failures, **panic**: query all $n$, trim thirds, average.
4. If the Khronos offset differs from NTP's by more than $H$, treat it as an attack and steer the clock by Khronos.

**Worked numbers** from the RFC: $n = 500$, $m = 15$, $w \approx 25$ ms, $H = 30$ ms, $K = 3$. With one seventh of the pool malicious, shifting the clock by more than 100 ms takes "over 20 years" in expectation; the guarantee holds while compromised samples are below two thirds. The trimming is the fault-tolerant midpoint idea applied to a random sample, which is why it needs a big, independent pool.

#### **Roughtime: Time With Receipts**
Roughtime gives up precision (whole seconds) to get **accountability** ([RFC 10049](https://www.rfc-editor.org/rfc/rfc10049.html)):

- **Reply.** A signed response (SREP) holds MIDP, the server's time in seconds since 1970, and RADI, a radius in seconds that must not be zero (at least 3 s if the server has no leap-second information). The claim is that true time lies in $(\text{MIDP}-\text{RADI}, \text{MIDP}+\text{RADI})$ (§5.2.5).
- **Keys.** A long-term Ed25519 key, kept offline, signs a **delegation** (DELE) to a short-lived online key valid between MINT and MAXT (§5.2.6).
- **Batching.** The server signs one **Merkle tree** root over many requests; each reply carries its leaf's path, so one signature covers a batch (§5.3).
- **Wire.** UDP or TCP on port 5319; requests are padded to at least 1024 bytes and replies may not be larger than requests, so it can't be used for amplification (§5, §9.7).

**Chaining.** The client asks at least three servers, run by different parties, in sequence, then repeats the sequence once. Each nonce after the first is $H(\text{previous response} \,\|\, \text{rand})$, so every reply provably came *after* the one before it (§8.2). The client then checks every earlier $i$ and later $j$:

$$\text{MIDP}_i - \text{RADI}_i \le \text{MIDP}_j + \text{RADI}_j$$

*In plain English: a later answer may not claim a time that is entirely before an earlier answer's window.*

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Server A
    participant B as Server B
    participant X as Server C
    C->>A: nonce n1 = random
    A-->>C: signed MIDP=1000, RADI=1
    C->>B: nonce n2 = H(reply A || r2)
    B-->>C: signed MIDP=1010, RADI=1
    C->>X: nonce n3 = H(reply B || r3)
    X-->>C: signed MIDP=940, RADI=2
    Note over C: Check B vs C: 1010-1 = 1009 > 940+2 = 942. Violation.
    C->>C: Build malfeasance report (all requests, replies, rand values)
```

**Worked example.** In the diagram, B signed 1010 ± 1 and C, asked strictly later (its nonce commits to B's reply), signed 940 ± 2. Both can't be honest. The client bundles the requests, responses, public keys and `rand` values into a JSON **malfeasance report** (`application/roughtime-malfeasance+json`) and POSTs it to the server list's report URL, backing off from 10 s to 24 h (§8.4). Anyone can re-verify the signatures and hash chain; deciding what to do about the server is explicitly out of scope (§9.6). Roughtime is meant for bootstrapping (validating certificates before NTS works) and as a sanity check, not as a precision source; if NTP uses it, RADI goes into root dispersion (§6).

#### **Securing PTP**
PTP has had an optional security mechanism since IEEE 1588-2019 (Annex P): an AUTHENTICATION TLV carrying an integrity check value. What it lacked was key management. The IETF draft **NTS4PTP** (Langer, PTB, and Bermbach; -04, Aug 2026) reuses NTS-KE to hand out PTP keys ([draft -04](https://ftp.kaist.ac.kr/ietf/draft-ietf-ntp-nts-for-ptp-04.html)):

| Mode | For | How |
|---|---|---|
| **Group-based** | Multicast and mixed PTP | Grandmasters, clients and transparent clocks fetch a shared group key |
| **Ticket-based** | Negotiated unicast | Client gets a unicast key plus an encrypted ticket it hands to the server |

Two limits from the draft: it "does not provide protection against delay attacks", and a **transparent clock** must hold the group key to rewrite the correction field and recompute the check value; if any switch can't, the correction field stays unprotected. Key lifetimes should stay under 24 hours, and the key server becomes a high-value availability target, so it needs redundancy. Inside a data center (see [[PTP in Practice]]) the practical defenses today are still network isolation, hardware-timestamped redundancy across grandmasters, and monitoring.

#### **GNSS: Jamming, Spoofing and OSNMA**
GNSS signals arrive far below the noise floor, so a cheap transmitter can drown them (**jamming**) or replace them with a counterfeit (**spoofing**). For timing, jamming is the easier case: the receiver knows it lost lock and the grandmaster enters **holdover** on its oscillator. Spoofing is worse, because the receiver keeps reporting lock while its time is walked away, which is how an airliner's clocks ended up years ahead ([Reuters via Khaleej Times](https://www.khaleejtimes.com/business/gps-spoofers-hack-time-on-commercial-airlines-researchers-say?amp=1)).

| Threat | What the receiver sees | Typical mitigation |
|---|---|---|
| Jamming | Loss of lock | Holdover (rubidium keeps hundreds of ns per day; see [[PTP in Practice]]), alternate constellations or terrestrial time |
| Spoofing (forged data) | Lock, plausible but false time | Navigation-message authentication (OSNMA), cross-checks against holdover and network time |
| Meaconing (replay with delay) | Lock, real signals, delayed | Hard: real signals pass even [[Signal-Level GNSS Authentication|signal-level authentication]], so compare against independent clocks and references |
| Constellation fault | Lock, wrong data from the system itself | Validity checks on broadcast parameters; the 2016 receivers that honored the UTC data's fit interval were unaffected ([GPS.gov](https://www.GPS.gov/systems/gps/performance/2016-UTC-offset-anomaly-impact.pdf)) |

**OSNMA** (Galileo Open Service Navigation Message Authentication), operational since 24 July 2025, puts cryptographic data in previously reserved bits of the E1-B I/NAV message, so receivers can verify ephemeris and timing parameters with public keys from the GNSS Service Centre. The data is protected with TESLA, a MAC whose key is disclosed one 30 s subframe later, which is why an OSNMA receiver needs its own clock within 15 s of Galileo time (see [[Broadcast Authentication and Delayed Key Disclosure]]). It authenticates **navigation data, not the ranging signal**; pseudorange-level protection is the job of a planned Signal Authentication Service ([EUSPA](https://www.euspa.europa.eu/galileo-osnma)), which gave its first authenticated position fix under spoofing in September 2026 (see [[Signal-Level GNSS Authentication]]). So OSNMA stops an attacker from inventing data, but a sophisticated replay that delays real signals is a separate problem.

#### **Resilient Timing Architecture**
DHS's Resilient PNT Conformance Framework gives a vocabulary for how a timing system degrades under attack ([DHS, 2020](https://dhs.gov/sites/default/files/publications/2020_12_resilient_pnt_conformance_framework.pdf)):

| Level | During a threat | Requires |
|---|---|---|
| 0 | Not specified | Doesn't meet level 1; may accept unverified input |
| 1 | No solution required; recovers | Verify stored data, manual full recovery, secure firmware reload |
| 2 | Solution with possibly unbounded degradation | Detect and exclude a compromised source; recover sources automatically |
| 3 | Solution with bounded degradation | Keep one corrupted source from affecting others; cross-verify all sources |
| 4 | No degradation | Diverse source technologies to defeat common-mode threats |

Mapped to a data center:

- **Diversity at the top.** Two constellations plus authenticated data, a terrestrial source (time over fibre from a national lab, often over [[White Rabbit and Sub-Nanosecond Timing]], eLoran where it exists), and atomic holdover. The UK's 2025 package funds eLoran (£71m), a distributed National Timing Centre run by NPL (£68m) and interference monitoring (£13m), citing an estimated £1.4bn cost of a 24-hour GNSS outage ([GOV.UK](https://www.gov.uk/government/news/landmark-government-investment-to-safeguard-the-essential-signals-we-all-rely-on)).
- **Cross-checking, not just failover.** A grandmaster that compares GNSS against its own holdover prediction can notice a spoof that walks time faster than the oscillator could drift.
- **Independent servers.** Use several operators and networks; counting addresses overstates independence (only 19.7% of active NTP Pool servers are fully independent; [Beverly and Rye](https://arxiv.org/abs/2602.12321)).
- **Refuse big jumps after boot.** `maxchange` and `minsources` in chrony; step only at startup with `makestep` ([chrony.conf](https://man.archlinux.org/man/chrony.conf.5.txt)).
- **Publish an honest bound.** As shown in [[#What Cryptography Can and Can't Fix]], a bound that includes delay survives delay attacks.

#### **What a Lying Clock Does to a Distributed System**
Most distributed protocols treat clock error as a [[Failure Models|failure model]] parameter. An attacker turns a rare fault into a chosen one:

- **Leases.** A leader holds a 10 s lease. An attacker gets its time daemon to accept a 3 s backward step (a shifted server at boot, when daemons allow steps), so after 12 real seconds its clock says only 9 have passed. A new leader was elected at real second 10.5. For 1.5 s both write. The fix is the same as for pauses: **fencing tokens** checked by the storage layer, so correctness doesn't depend on the clock ([[Leases and Fencing]]).
- **HLC databases.** CockroachDB assumes a maximum offset (default 500 ms) and makes a node shut itself down when its mean offset from the others exceeds 80% of that (400 ms) ([CockroachDB](https://docs.cockroachlabs.com/docs/v24.3/operational-faqs.md)). Shifting one node's time is therefore at worst a crash, unless the attacker shifts the whole fleet together, which is exactly what a compromised shared time source does. Self-checks against peers catch the outlier, not the common mode.
- **Commit wait.** [[Time and Clocks|TrueTime-style]] systems wait out an uncertainty interval. If an attacker makes the published bound too small (a lying server claims tiny dispersion), commit wait is too short and external consistency breaks silently. Delay attacks only make the bound bigger; **lying about the bound** is the real threat, which is why the bound's sources must be outvoted like time itself.
- **[[Clock-Assisted Consensus]]** fast paths that assume synchronized clocks should fall back to the slow path when offsets look wrong, so an attack costs latency, not safety.
- **Virtual machines** add one more party that can lie: the host. In [[Confidential Computing]] the guest can't trust the hypervisor's clock, which is why Secure TSC exists ([[Time in Virtual Machines]]).

## ***Where It Is Now***
---
*As of November 2026, authenticated time exists but is thinly deployed, the volunteer NTP Pool is easier to capture than its size suggests, standards for NTPv5 and PTP security are close but not done, and GNSS interference is a normal operating condition in parts of Europe.*

- **NTS adoption is still thin.** Ubuntu 25.10 replaced systemd-timesyncd with chrony and NTS on new installs ([OMG Ubuntu](https://www.omgubuntu.co.uk/2025/06/ubuntu-chrony-nts-default-25-10)). A 2026 study of seven big providers (Microsoft, Apple, Google, Ubuntu, AWS, Cloudflare, Meta) found only **Cloudflare and Ubuntu** offer NTS; Microsoft served about half of 9,000 vantage points from a single server, against best practice ([BigTime, SIDN Labs, June 2026](https://www.sidnlabs.nl/downloads/4ZYbgAM6xtydn2DCkwMctt/e31f9ba9784d5901b5db3a5a639f26e9/BigTime_Characterizing_Large_Time_Service_Providers_tech_report_20260623.pdf)).
- **The NTP Pool can be monopolized.** Beverly and Rye measured over 15,000 pool servers for nine months: only 19.7% of active servers are fully independent, and an informed adversary needs **10 or fewer** malicious servers to capture most of the pool's traffic in 90% of countries ([arXiv, Feb 2026](https://arxiv.org/abs/2602.12321)). That is the attack Khronos and Roughtime are built for.
- **NTS pools are in experiment.** At IETF 126 (July 2026), an NTS key-exchange pool at sectime.org ran about 20 servers with IANA early allocations, and a DNS SRV approach ran at srv.sectime.org with support in ntpsec and ntp-rs ([minutes](https://datatracker.ietf.org/doc/minutes-126-ntp-202607211430/)).
- **NTPv5** (draft -09, July 2026) authenticates with MAC or NTS and adds loop detection and explicit timescales; the working group aims to start last call before the end of 2026 ([draft -09](https://datatracker.ietf.org/doc/html/draft-ietf-ntp-ntpv5-09), [minutes](https://datatracker.ietf.org/doc/minutes-126-ntp-202607211430/)).
- **Roughtime** is RFC 10049 (Oct 2026, Experimental). Interop testing in July found TCP support low across implementations ([RFC 10049](https://www.rfc-editor.org/rfc/rfc10049.html), [minutes](https://datatracker.ietf.org/doc/minutes-126-ntp-202607211430/)).
- **PTP security.** The IEEE 1588 security work (fixing known vulnerabilities, NTS as key management, security datasets) was expected in July 2026 to finish in 6 to 10 months, and NTS4PTP waits on it; a client-server PTP effort has an NTS proposal of its own ([minutes](https://datatracker.ietf.org/doc/minutes-126-ntp-202607211430/), [NTS4PTP -04](https://ftp.kaist.ac.kr/ietf/draft-ietf-ntp-nts-for-ptp-04.html)).
- **GNSS interference is routine.** In Lithuania, pilots filed a record 1,022 jamming reports in June 2025 and still 118 to 169 a month in early 2026; the regulator says spoofing incidents rose from several hundred a month to more than 3,000 between June and August 2025 ([LRT, Mar 2026](https://www.lrt.lt/en/news-in-english/19/2862230/gps-jamming-incidents-reported-by-pilots-continue-in-lithuania-regulator-says)). EASA issued revision 4 of its GNSS outage bulletin on 3 July 2026, citing growing severity and sophistication ([EASA](https://www.easa.europa.eu/en/domains/air-operations/global-navigation-satellite-system-outages-and-alterations)).
- **Authenticated GNSS and backups.** Galileo OSNMA has been an operational free service since July 2025 and is mandatory for EU smart tachographs v2 ([EUSPA](https://www.euspa.europa.eu/newsroom-events/news/testing-operations-galileo-osnma-service-now-available-users)); the UK is building eLoran and a national timing centre ([GOV.UK](https://www.gov.uk/government/news/landmark-government-investment-to-safeguard-the-essential-signals-we-all-rely-on)).

## ***Trade-offs & Open Problems***
---
*Every defense trades something: authentication costs a bootstrap problem, outvoting costs independent servers, and nothing yet stops an attacker who only delays packets or replays real satellite signals.*

| Defense | Gives | Costs or leaves open |
|---|---|---|
| NTS | Authentic, unlinkable replies from a named server | Certificate bootstrap; trusts that server's clock; no delay protection; KoD still spoofable |
| Many servers + trimming (Khronos, chrony `minsources`) | Survives a minority of liars | Needs genuinely independent operators and paths; slower reaction to real changes |
| Roughtime | Cryptographic proof of lying | Second-level precision; what happens to a reported server is undefined |
| PTP Annex P + NTS4PTP | Authenticated sub-µs time | Every transparent clock must hold keys; key server is a DoS target; still in drafting |
| OSNMA | Authenticated navigation data | Not the ranging signal; replay and jamming remain |
| Holdover + terrestrial backups | Keeps time through outages and lets you detect spoofs | Cost (atomic oscillators, eLoran infrastructure); coverage limited |

Open problems:

- **Delay attacks** are unsolved by design. Mitigation is diversity (several paths and servers) and honest bounds that include delay.
- **Common-mode failure.** Peer checks like CockroachDB's catch one bad node but not a whole fleet fed by one bad grandmaster or one spoofed antenna. Diversity at the top is the only answer.
- **Who adjudicates?** Roughtime produces evidence of misbehavior, but server-list maintenance and response are out of scope (§9.6 of [RFC 10049](https://www.rfc-editor.org/rfc/rfc10049.html)).
- **Post-quantum.** Roughtime's Ed25519 is not quantum-resistant (§9.5).
- **Pool independence.** Counting servers overstates resilience when accounts, aliases and networks are shared ([Beverly and Rye](https://arxiv.org/abs/2602.12321)).
- **Leap seconds ending** (after 20 May 2027, see [[Clock Synchronization]]) removes one source of mismatched smeared and unsmeared time, a confusion an attacker could exploit, but legacy smearing will linger.

## ***Resources***
---
*Primary sources first, then the measurements and incident reports that show where things stand.*

- [RFC 8915: Network Time Security for NTP](https://www.rfc-editor.org/rfc/rfc8915): Franke, Sibold, Teichel, Dansarie, Sundblad, Sept 2020.
- [RFC 10049: Roughtime](https://www.rfc-editor.org/rfc/rfc10049.html): Ladd and Dansarie, Oct 2026.
- [RFC 9523: Khronos](https://www.rfc-editor.org/rfc/rfc9523.xml): Rozen-Schiff, Dolev, Schapira, Mizrahi, Feb 2024.
- [Attacking the Network Time Protocol](https://www.cs.bu.edu/~goldbe/papers/NTPattacks.html): Malhotra, Cohen, Brakke, Goldberg, NDSS 2016.
- [On Borrowed Time: the NTP Pool's Robustness to Monopoly Attacks](https://arxiv.org/abs/2602.12321): Beverly and Rye, Feb 2026.
- [BigTime: Characterizing Large Time Service Providers](https://www.sidnlabs.nl/downloads/4ZYbgAM6xtydn2DCkwMctt/e31f9ba9784d5901b5db3a5a639f26e9/BigTime_Characterizing_Large_Time_Service_Providers_tech_report_20260623.pdf): Huppert et al., SIDN Labs, June 2026.
- [NTS4PTP (draft-ietf-ntp-nts-for-ptp-04)](https://ftp.kaist.ac.kr/ietf/draft-ietf-ntp-nts-for-ptp-04.html): Langer and Bermbach, Aug 2026.
- [NTPv5 (draft-ietf-ntp-ntpv5-09)](https://datatracker.ietf.org/doc/html/draft-ietf-ntp-ntpv5-09): July 2026.
- [IETF 126 NTP working group minutes](https://datatracker.ietf.org/doc/minutes-126-ntp-202607211430/): July 2026.
- [chrony.conf manual](https://man.archlinux.org/man/chrony.conf.5.txt): `nts`, `minsources`, `maxchange`, `maxdistance`, `nocerttimecheck`.
- [Fault-tolerant clock synchronization lecture](https://www.mpi-inf.mpg.de/fileadmin/inf/d1/teaching/summer19/tkds/Lec04.pdf): MPI, the $n > 3f$ bound.
- [An Optimal Internal Clock Synchronization Algorithm](https://www.ics.uci.edu/~cs237/reading/files/An%20Optimal%20Internal%20Clock%20Synchronization%20Algorithm.pdf): Fetzer and Cristian, 1995, on the fault-tolerant midpoint.
- [Galileo OSNMA](https://www.euspa.europa.eu/galileo-osnma) and [OSNMA operational](https://www.euspa.europa.eu/newsroom-events/news/testing-operations-galileo-osnma-service-now-available-users): EUSPA.
- [2016 GPS UTC offset anomaly impact](https://www.GPS.gov/systems/gps/performance/2016-UTC-offset-anomaly-impact.pdf): GPS.gov.
- [Vulnerability of PMUs to GPS spoofing](https://ideas.repec.org/a/eee/ijocip/v5y2012i3p146-153.html): Shepard, Humphreys, Fansler, IJCIP 2012.
- [GPS spoofers "hack time" on commercial airlines](https://www.khaleejtimes.com/business/gps-spoofers-hack-time-on-commercial-airlines-researchers-say?amp=1): Reuters, Aug 2024.
- [GPS jamming in Lithuania continues](https://www.lrt.lt/en/news-in-english/19/2862230/gps-jamming-incidents-reported-by-pilots-continue-in-lithuania-regulator-says): LRT, Mar 2026; [EASA GNSS outages bulletin](https://www.easa.europa.eu/en/domains/air-operations/global-navigation-satellite-system-outages-and-alterations).
- [UK investment in eLoran and the National Timing Centre](https://www.gov.uk/government/news/landmark-government-investment-to-safeguard-the-essential-signals-we-all-rely-on): GOV.UK, Nov 2025.
- [DHS Resilient PNT Conformance Framework](https://dhs.gov/sites/default/files/publications/2020_12_resilient_pnt_conformance_framework.pdf) and [Executive Order 13905](https://www.federalregister.gov/documents/2020/02/18/2020-03337/strengthening-national-resilience-through-responsible-use-of-positioning-navigation-and-timing): 2020.
- [CockroachDB operational FAQs: clock offset](https://docs.cockroachlabs.com/docs/v24.3/operational-faqs.md); [MIT Kerberos krb5.conf](https://web.mit.edu/Kerberos/www/krb5-current/doc/admin/conf_files/krb5_conf.html).

## Related Notes

- [[Clock Synchronization]] — The overview: offset, delay, strata, error bounds and the short summary of NTS and Roughtime.
- [[PTP in Practice]] — Grandmasters, GNSS antennas and holdover, the layer GNSS attacks hit.
- [[White Rabbit and Sub-Nanosecond Timing]] — Time over fibre from national labs and research networks, a terrestrial alternative to GNSS.
- [[Time in Virtual Machines]] — The hypervisor as one more party that hands the guest its time.
- [[Time and Clocks]] — HLC, TrueTime and commit wait, which consume the error bound.
- [[Leases and Fencing]] — Why fencing tokens keep a lying clock from causing split brain.
- [[Byzantine Fault Tolerance]] — The same $n > 3f$ bound for agreement with liars.
- [[Failure Models]] — Clock faults as a failure model, now with an adversary.
- [[Clock-Assisted Consensus]] — Fast paths that must degrade safely when clocks are attacked.
- [[Distributed SQL]] — Uncertainty intervals that assume a maximum offset.
- [[Confidential Computing]] — Guests that can't trust the host's clock.
- [[Cryptography]] — Signatures, MACs and AEAD used by NTS and Roughtime.
- [[Broadcast Authentication and Delayed Key Disclosure]] — How OSNMA's TESLA key chain works, its 15 s time requirement, and the 2025 to 2026 attacks that manipulate receiver time.
- [[Signal-Level GNSS Authentication]] — Galileo SAS and GPS Chimera authenticate the ranging signal itself; why delayed replay still needs a trusted local clock.
- [[Distance Bounding and Secure Ranging]] — The two-way ranging version of the delay-attack bound: relays can only make a device look farther away.
- [[DNS]] — DNS hijacks as a way onto the path, and DNSSEC as a consumer of time.
