---
tags:
  - distributed-systems
  - infrastructure
  - clock-synchronization
  - ptp
  - time-and-clocks
status: complete
sources:
  - https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/
  - https://engineering.fb.com/2024/02/07/production-engineering/simple-precision-time-protocol-sptp-meta/
  - https://engineering.fb.com/2021/08/11/open-source/time-appliance/
  - https://timebeat.app/learn/ptp-profile-selection
  - https://timebeat.app/hardware/ocp-tap-timecard
  - https://linuxptp.nwtime.org/documentation/default
  - https://man.archlinux.org/man/phc2sys.8.en
  - https://man.archlinux.org/man/ts2phc.8.en.txt
  - https://wiki.gentoo.org/wiki/Chrony_with_hardware_timestamping
  - https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_time_synchronization/chrony-with-hw-timestamping
  - https://datatracker.ietf.org/doc/html/rfc10030
  - https://networklessons.com/ip-services/precision-time-protocol-ptp-explained
  - https://www.nokia.com/asset/f/214241
  - https://ohwr.org/project/wr-std/wikis/wrin1588
  - https://sagroups.ieee.org/1588/active-projects
  - https://standards.ieee.org/ieee/1588g/10478
  - https://datatracker.ietf.org/meeting/126/materials/slides-126-ntp-ieee-1588-update-00
  - https://1.ieee802.org/maintenance/802-1as-2025-revision-timing-and-synchronization-for-time-sensitive-applications/
  - https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf
  - https://www.kernelconfig.io/CONFIG_PTP_1588_CLOCK_OCP
  - https://www.shoshin.co.jp/c/endrun/1588ptp/IEEE1588v1_vs_IEEE1588v2.pdf
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Cast of Clocks|The Cast of Clocks]]
    - [[#The Messages|The Messages]]
    - [[#One-Step vs Two-Step, E2E vs P2P|One-Step vs Two-Step, E2E vs P2P]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Profiles: Choosing a Flavor of PTP|Profiles: Choosing a Flavor of PTP]]
    - [[#The Best Master Clock Algorithm|The Best Master Clock Algorithm]]
    - [[#Transparent vs Boundary Clocks|Transparent vs Boundary Clocks]]
    - [[#Grandmasters, GNSS and Holdover|Grandmasters, GNSS and Holdover]]
    - [[#The Host Side: ptp4l, phc2sys, ts2phc and chrony|The Host Side: ptp4l, phc2sys, ts2phc and chrony]]
    - [[#An Error Budget, End to End|An Error Budget, End to End]]
    - [[#Serving a Million Clients: Unicast and SPTP|Serving a Million Clients: Unicast and SPTP]]
    - [[#Which Setup for Which Job|Which Setup for Which Job]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*The [[Clock Synchronization]] overview explains why PTP beats NTP: hardware timestamps and switches that account for their own queuing. This note is about running it: which profile to pick, how the network elects its best clock, what switches must do, how a grandmaster survives losing GPS, and which Linux daemons carry time the last few centimetres to the application.*

- **PTP is a family, not a protocol.** IEEE 1588 defines the machinery; a **profile** fixes the choices (multicast or unicast, Layer 2 or IP, message rates, how the best clock is elected). Data centers, 5G radio networks, broadcast studios and TSN networks each run a different profile ([Timebeat](https://timebeat.app/learn/ptp-profile-selection)).
- **Switches decide the accuracy.** A **transparent clock** adds each packet's time inside the switch to a correction field; a **boundary clock** ends PTP at the switch and restarts it. Meta measured an offset jump from about ±100 ns to about −400 µs when one switch's transparent clock was off ([Meta, Nov 2022](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)).
- **The best clock is elected.** The **Best Master Clock Algorithm (BMCA)** compares advertised clock quality field by field (priority1, clockClass, accuracy, variance, priority2, identity) and re-elects when a grandmaster degrades ([networklessons](https://networklessons.com/ip-services/precision-time-protocol-ptp-explained)).
- **Holdover is the oscillator's job.** When GNSS drops, a grandmaster coasts on its local oscillator: under 1.5 µs a day for an OCXO, under 200 to 300 ns a day for rubidium on the OCP Time Card ([Timebeat Time Card](https://timebeat.app/hardware/ocp-tap-timecard)).
- **On Linux,** `ptp4l` disciplines the NIC's hardware clock (PHC), `phc2sys` or chrony copies it to the system clock, and `ts2phc` feeds a grandmaster's PHC from a GNSS pulse ([linuxptp](https://man.archlinux.org/man/phc2sys.8.en)).
- **Where it is now (Nov 2026):** Meta runs its own simplified, client-driven **SPTP** on over 100,000 clients; IETF published **NTP over PTP** as RFC 10030 (Aug 2026); the IEEE 1588 roll-up revision is in comment resolution with security (P1588k) and a client-server PTP (P1588.1) in drafting ([RFC 10030](https://datatracker.ietf.org/doc/html/rfc10030), [IETF 126 update](https://datatracker.ietf.org/meeting/126/materials/slides-126-ntp-ieee-1588-update-00)).

## ***The Problem***
---
*Hardware timestamps fix the endpoints, but sub-microsecond time also needs every switch, every failover and every hop inside the host to behave. Most PTP outages are configuration and topology problems, not protocol bugs.*

The four-timestamp exchange in [[Clock Synchronization#The Four-Timestamp Exchange|Clock Synchronization]] is exact only if the two directions take the same time. In a real network four things break that:

| Where error enters | What goes wrong | Example |
|---|---|---|
| **Switch queues** | A packet waits in a buffer in one direction only, so the path looks lopsided. | Data-center switch buffers can hold a packet for up to a couple of milliseconds, giving path-delay errors of hundreds of microseconds ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)). |
| **Grandmaster failure** | GNSS reception or the grandmaster itself fails; clients must notice and move. | Meta lowers a grandmaster's advertised class to holdover when GNSS is lost so clients migrate away ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)). |
| **The last hop in the host** | The NIC's clock is precise, but applications read the system clock, so the copy between them adds error. | Copying the Time Card's clock to the NIC over PCIe with `phc2sys` loses about 1 to 2 µs; Meta used a PPS cable instead ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)). |
| **Scale** | One grandmaster answering every client's delay requests runs out of CPU and state. | Servers Meta evaluated reached about 50,000 clients; its own `ptp4u` serves over a million ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)). |

Each section below answers one of these: switch roles for queues, BMCA and holdover for failures, the Linux daemons for the last hop, and unicast or SPTP for scale.

## ***Foundations***
---
*PTP has a small vocabulary: a handful of clock roles, six message types, and two binary choices (one-step or two-step, end-to-end or peer-to-peer). Once these are clear, every profile is just a setting of them.*

#### **The Cast of Clocks**
| Role | What it does | Typical device |
|---|---|---|
| **Grandmaster (GM)** | The root of a PTP domain; its time is the reference everyone follows. | A server with a GNSS receiver and good oscillator, such as a Time Card host. |
| **Ordinary clock (OC)** | One PTP port; either a master or a slave. | A server NIC. |
| **Boundary clock (BC)** | Several ports; slave on one, master on the others. It recovers time, then re-serves it. | A switch or router in telecom profiles. |
| **Transparent clock (TC)** | Forwards PTP messages but adds the time each spent inside it to a **correctionField**. | A data-center switch. |
| **PTP hardware clock (PHC)** | The counter on the NIC that hardware timestamps are taken against; on Linux, `/dev/ptpN`. | Any NIC with hardware timestamping. |

A **domain** (a number, 0 by default in linuxptp) separates independent PTP hierarchies sharing one network ([linuxptp defaults](https://linuxptp.nwtime.org/documentation/default)). IEEE 1588g-2022, published March 2023, added optional alternative terms for master and slave ([IEEE](https://standards.ieee.org/ieee/1588g/10478)); this note uses the original terms because the tools and most docs still do.

#### **The Messages**
- **Announce:** a grandmaster's advertisement of its quality. The BMCA runs on these.
- **Sync** and **Follow_Up:** carry the master's send time $T_1$.
- **Delay_Req** and **Delay_Resp:** the client's send time $T_3$ and the master's receive time $T_4$.
- **Pdelay_Req / Pdelay_Resp / Pdelay_Resp_Follow_Up:** measure the delay of a single link between neighbors.
- **Signaling:** control traffic, such as unicast negotiation requests.

Sync, Delay_Req and Pdelay messages are **event messages**: they are timestamped in hardware. The rest are **general messages** and are not.

#### **One-Step vs Two-Step, E2E vs P2P**
**One-step vs two-step.** A one-step clock writes $T_1$ into the Sync message as it leaves the port. A two-step clock sends Sync without the timestamp, then sends a Follow_Up carrying it, which is easier for hardware but doubles the messages ([networklessons](https://networklessons.com/ip-services/precision-time-protocol-ptp-explained)). linuxptp defaults to two-step ([linuxptp defaults](https://linuxptp.nwtime.org/documentation/default)).

**End-to-end vs peer-to-peer delay.**

| Mechanism | How delay is measured | Scaling |
|---|---|---|
| **E2E** (delay request-response) | Each slave measures the whole path to the grandmaster with Delay_Req. E2E transparent clocks correct for their residence time. | Every slave's Delay_Req reaches the grandmaster, which doesn't scale well. |
| **P2P** (peer delay) | Every link's delay is measured by its two neighbors; P2P transparent clocks add link delay plus residence time. | Slaves never talk to the grandmaster directly, so it scales better, but every device on the path must speak PTP. |

Source: [networklessons](https://networklessons.com/ip-services/precision-time-protocol-ptp-explained). linuxptp defaults to E2E over UDPv4 with hardware timestamping ([linuxptp defaults](https://linuxptp.nwtime.org/documentation/default)).

## ***How We Got Here***
---
*PTP began as a factory-floor protocol, grew profiles as telecom and broadcasting adopted it, and reached data centers once hyperscalers needed sub-microsecond time for databases. Each step added either a profile for a new industry or a way to serve more clients more simply.*

```mermaid
timeline
    title PTP in practice, 2002 to 2026
    section The standard
        2002 : IEEE 1588 v1
        2008 : PTPv2, transparent clocks, profiles
        2019 : IEEE 1588-2019, White Rabbit as High Accuracy profile
        2023 : 1588g alternative terminology
    section Data centers
        2021 : Meta open-sources the Time Card
        2022 : Meta runs PTP fleet-wide, OCP Data Center PTP Profile v1.1
        2024 : Meta's Simple PTP (SPTP)
    section 2026
        Aug : RFC 10030, NTP over PTP
        Oct : OCP white paper on time in AI infrastructure
        Nov : 1588 roll-up in comment resolution
```

| Year | Step | Problem it answered | Source |
|---|---|---|---|
| 2002 to 2008 | **IEEE 1588 v1, then v2.** v2 added transparent clocks, the peer-delay mechanism, separate Announce messages, TLV extensions and the idea of profiles, with a default profile in an annex. | Industrial and test equipment needed sub-µs sync over Ethernet; cascaded switches compounded error. | [EndRun v1 vs v2](https://www.shoshin.co.jp/c/endrun/1588ptp/IEEE1588v1_vs_IEEE1588v2.pdf), [Timebeat](https://timebeat.app/learn/ptp-profile-selection) |
| 2010s | **Telecom profiles** (ITU-T G.8275.1 and G.8275.2) and **SMPTE ST 2059-2** for broadcast. | Mobile networks needed phase sync at cell sites; IP studios needed frame-accurate time. | [Timebeat](https://timebeat.app/learn/ptp-profile-selection) |
| 2019 | **High Accuracy (HA) profile.** CERN's White Rabbit, generalized into IEEE 1588-2019: Layer-1 syntonization, asymmetry correction and calibration, for sub-ns. | Particle accelerators needed sub-nanosecond timing. | [OHWR](https://ohwr.org/project/wr-std/wikis/wrin1588) |
| 2021 | **OCP Time Card.** An open PCIe card with GNSS and an atomic oscillator. | Grandmasters were costly, closed appliances. | [Meta, Aug 2021](https://engineering.fb.com/2021/08/11/open-source/time-appliance/) |
| 2022 | **PTP at Meta,** with transparent clocks only, unicast, `ptp4u` and `fbclock`. OCP publishes its Data Center PTP Profile v1.1 (Nov 2022). | Databases wanted a sub-µs window of uncertainty. | [Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/), [OCP white paper](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf) |
| 2024 | **SPTP.** Three packets per exchange, no subscriptions, client picks servers. | Unicast PTP's state machines were fragile and costly at a million clients. | [Meta, Feb 2024](https://engineering.fb.com/2024/02/07/production-engineering/simple-precision-time-protocol-sptp-meta/) |
| 2026 | **RFC 10030, NTP over PTP.** NTP carried inside PTP packets to reuse hardware timestamps and transparent-clock corrections. | NICs that timestamp only PTP packets left NTP in software. | [RFC 10030](https://datatracker.ietf.org/doc/html/rfc10030) |

## ***How It Works***
---
*Running PTP is a sequence of choices: a profile, how the network elects a grandmaster, what the switches do, how the grandmaster keeps time without GNSS, and which daemons carry time through the host. Each has a failure mode that sets the error bound.*

#### **Profiles: Choosing a Flavor of PTP**
A profile is a contract: every device in the domain agrees on transport, rates, delay mechanism and election rules. Mixing profiles needs a grandmaster or boundary clock that can run a different profile per port ([Timebeat](https://timebeat.app/learn/ptp-profile-selection)).

| Profile | Transport and delay | Election | Used for |
|---|---|---|---|
| **IEEE 1588 default** | Multicast over Ethernet or IP; Sync and Delay_Req at 1 Hz. | Standard BMCA, permissive. | Labs and proofs of concept; rarely right for production ([Timebeat](https://timebeat.app/learn/ptp-profile-selection)). |
| **High Accuracy ([[White Rabbit and Sub-Nanosecond Timing\|White Rabbit]])** | Default-profile compatible, plus Layer-1 syntonization, asymmetry and hardware-delay calibration. | Fixed port roles can enforce the topology. | Sub-ns timing in calibrated networks (accelerators, research) ([OHWR](https://ohwr.org/project/wr-std/wikis/wrin1588), [OCP](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf)). |
| **ITU-T G.8275.1** (full timing support) | Layer-2 multicast; every hop a boundary or transparent clock; Announce 1/s, Sync and Delay_Req 16/s. | Alternate BMCA; priority1 fixed at 128 so clockClass and accuracy decide. | 5G fronthaul and O-RAN, mobile backhaul, targets of ±1.5 µs or ±1.1 µs ([Timebeat](https://timebeat.app/learn/ptp-profile-selection)). |
| **ITU-T G.8275.2** (partial timing support) | Unicast over IP, crosses PTP-unaware routers. | Alternate BMCA. | Backhaul over third-party transport; less accurate because hops aren't corrected ([Timebeat](https://timebeat.app/learn/ptp-profile-selection)). |
| **SMPTE ST 2059-2** | IP multicast, about 8 Sync and 8 Delay_Req per second. | Tuned for one stable grandmaster plus a backup. | IP broadcast studios (ST 2110), AES67 audio ([Timebeat](https://timebeat.app/learn/ptp-profile-selection)). |
| **IEEE 802.1AS (gPTP)** | The TSN working group's use of 1588 inside 802.1Q networks; current edition 802.1AS-2025, with a roll-up revision started May 2026. | Profile-specific. | Time-Sensitive Networking ([IEEE 802.1](https://1.ieee802.org/maintenance/802-1as-2025-revision-timing-and-synchronization-for-time-sensitive-applications/)). |
| **OCP Data Center PTP Profile v1.1** | A transparent-clock chain over IPv6, E2E delay request-response. | Standard. | Data centers ([OCP white paper](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf)). |
| **SPTP** (Meta; not an IEEE profile) | Client-driven unicast, three packets per exchange, no subscription state. | Client ranks servers itself from Announce data. | Meta's fleet ([Meta, Feb 2024](https://engineering.fb.com/2024/02/07/production-engineering/simple-precision-time-protocol-sptp-meta/)). |

#### **The Best Master Clock Algorithm**
Every clock that could be a grandmaster sends Announce messages describing itself. Each port compares what it hears, field by field, lowest value winning at the first field that differs ([networklessons](https://networklessons.com/ip-services/precision-time-protocol-ptp-explained)):

```mermaid
flowchart LR
    P1["priority1<br/>(operator set)"] --> CC["clockClass<br/>(traceability)"] --> CA["clockAccuracy"] --> VAR["offsetScaledLogVariance<br/>(stability)"] --> P2["priority2<br/>(operator set)"] --> ID["clockIdentity<br/>(tie-break, from MAC)"]
```

- **priority1 and priority2** (0 to 255, default 128 in linuxptp) are the operator's overrides, before and after the quality fields ([linuxptp defaults](https://linuxptp.nwtime.org/documentation/default)).
- **clockClass** says how traceable the time is: 6 for a clock locked to GPS, 7 for one that has lost its source and dropped from 6, and 248 as the default for an unconfigured clock ([networklessons](https://networklessons.com/ip-services/precision-time-protocol-ptp-explained), [linuxptp defaults](https://linuxptp.nwtime.org/documentation/default)).
- When two Announces describe the same grandmaster arriving on different ports, the port with fewer **stepsRemoved** (hops) wins; linuxptp ignores paths longer than `maxStepsRemoved`, 255 by default.
- **Failure detection** is a timeout: a port gives up on its master after `announceReceiptTimeout` missed Announces. With linuxptp's defaults that is 3 × 2 s = **6 s** ([linuxptp defaults](https://linuxptp.nwtime.org/documentation/default)). During those seconds the slave free-runs, so the error bound must cover them.

Worked example with three grandmasters, all at priority1 128:

| Grandmaster | clockClass | clockAccuracy | Result |
|---|---|---|---|
| GM-A | 6 (GNSS locked) | within 100 ns | Wins: ties B on class, beats it on accuracy. |
| GM-B | 6 (GNSS locked) | within 250 ns | Backup. |
| GM-C | 248 (default) | unknown | Never wins while A or B is locked. |

GM-A's antenna is cut. Its software lowers clockClass to 7. Within one Announce interval every slave re-runs the comparison: B (class 6) now beats A (class 7) at the second field, and the domain fails over to B. The catch: if A has a rubidium oscillator and B a cheap OCXO, A in holdover may still be the better clock for hours, which the class field alone can't express. Operators use priority1, or profile-specific classes for "in holdover, within spec", to encode that judgment.

Telecom profiles use an **alternate BMCA** (`dataset_comparison G.8275.x` in linuxptp) with priority1 pinned, so the election is driven by clock quality rather than hand tuning ([Timebeat](https://timebeat.app/learn/ptp-profile-selection), [linuxptp defaults](https://linuxptp.nwtime.org/documentation/default)). Meta's SPTP drops the election entirely: each client polls several servers, reads their Announce data and measured offsets, rejects outliers with Chauvenet's criterion over 400 samples, and takes a variance-weighted average of the rest, much like NTP's [[Clock Synchronization#Choosing Which Servers to Believe|truechimer selection]] ([Meta, Feb 2024](https://engineering.fb.com/2024/02/07/production-engineering/simple-precision-time-protocol-sptp-meta/)).

#### **Transparent vs Boundary Clocks**
Both exist to stop switch queuing from looking like path delay. They do it differently.

```mermaid
sequenceDiagram
    participant M as Grandmaster
    participant T as Switch (E2E transparent clock)
    participant S as Slave
    M->>T: Sync (T1 = 0)
    Note over T: held 30 µs in queue, CF += 30
    T->>S: Sync, correctionField = 30 µs
    Note over S: T2 = 33 (slave clock)
    S->>T: Delay_Req (T3 = 100, slave clock)
    Note over T: held 5 µs, CF += 5
    T->>M: Delay_Req, correctionField = 5 µs
    Note over M: T4 = 104
    M->>S: Delay_Resp (T4 = 104, CF = 5)
```

With correction fields, the two-step formulas become ([Meta, Feb 2024](https://engineering.fb.com/2024/02/07/production-engineering/simple-precision-time-protocol-sptp-meta/)):

$$
d_{\text{mean}} = \frac{(T_2 - T_1 - CF_{\text{sync}}) + (T_4 - T_3 - CF_{\text{dreq}})}{2}, \qquad \theta = T_2 - T_1 - CF_{\text{sync}} - d_{\text{mean}}
$$

*In plain English: subtract the time each message sat inside switches before averaging, so only wire time is left to split evenly between directions.*

Worked example, using the diagram. The slave is truly 2 µs ahead, each wire direction takes 1 µs, the Sync queued 30 µs and the Delay_Req 5 µs:

- **Without correction:** $d = ((33-0) + (104-100))/2 = 18.5$ µs, so $\theta = 33 - 18.5 = 14.5$ µs. The slave would step itself 12.5 µs the wrong way.
- **With correction:** $d = ((33-0-30) + (104-100-5))/2 = (3 + (-1))/2 = 1$ µs, so $\theta = 3 - 1 = 2$ µs. Exactly right.

| | Transparent clock | Boundary clock |
|---|---|---|
| **What the switch does** | Forwards PTP, adds its residence time to the correction field. | Terminates PTP: slave to the upstream clock, master to downstream ports. |
| **Grandmaster load** | E2E: every slave's Delay_Req reaches the grandmaster. | Each BC serves only its own downstream ports. |
| **Errors accumulate as** | Residence-time measurement error per hop. | Each BC's servo noise and time error, chained. |
| **Who uses it** | Meta (TCs only, BCs avoided), OCP Data Center profile ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)). | Telecom (G.8275.1 T-BCs), the OCP AI white paper's illustration ([OCP](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf)). |

Telecom specifies how much error one boundary clock may add, so planners can count how many fit in a chain ([Nokia on G.8273.2](https://www.nokia.com/asset/f/214241)):

| T-BC class | max\|TE\| (total) | Constant time error | Suits |
|---|---|---|---|
| A | 100 ns | ±50 ns | Mobile backhaul, with SyncE |
| B | 70 ns | ±20 ns | Mobile backhaul, with SyncE |
| C | 30 ns | ±10 ns | Fronthaul, with enhanced SyncE |
| D | for further study | for further study | Not yet usable |

Ten Class A boundary clocks in a chain could, in the worst case, stack 10 × 50 ns = 500 ns of constant error before any link asymmetry, a third of a ±1.5 µs budget. Class C cuts that to 100 ns, which is why fronthaul needs it. (G.8273.2 is a per-device spec; chain budgets need a proper calculation, as Nokia notes.)

#### **Grandmasters, GNSS and Holdover**
A grandmaster is a GNSS receiver, an oscillator, a PHC and PTP server software. Meta's design ([Meta, Nov 2022](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/), [Meta, Aug 2021](https://engineering.fb.com/2021/08/11/open-source/time-appliance/)):

```mermaid
flowchart LR
    ANT["GNSS antenna<br/>(signal over fiber)"] --> TC["Time Card<br/>GNSS receiver + atomic oscillator + FPGA"]
    TC -->|"PPS cable, ts2phc"| NIC["Grandmaster NIC PHC<br/>(within ±50 ns of Time Card)"]
    NIC --> SRV["ptp4u unicast server<br/>(c4u sets clockClass, accuracy, UTC offset)"]
    SRV --> NET["Transparent-clock switches"]
    NET --> CLI["Client NIC PHC (ptp4l or SPTP)"]
    CLI --> FB["fbclock: window of uncertainty"]
```

- **Antenna path.** GNSS travels to the roof over fiber at about 4.9 ns per metre plus about 45 ns per box, a few hundred ns end to end, compensated on the appliance. Time mode needs a GNSS 3D error under 10 m ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)).
- **The Time Card** is the OCP Time Appliance Project's open grandmaster card: PCIe x4, FPGA gateware, PPS and 10 MHz outputs, and swappable oscillators ([Timebeat Time Card](https://timebeat.app/hardware/ocp-tap-timecard)). Linux supports it in mainline with the `ptp_ocp` driver (`CONFIG_PTP_1588_CLOCK_OCP`), described as "an atomic clock along with a GPS receiver that provides a Grandmaster clock source for a PTP enabled network" ([kernelconfig.io](https://www.kernelconfig.io/CONFIG_PTP_1588_CLOCK_OCP)).

Holdover specs for the Time Card's oscillator options ([Timebeat Time Card](https://timebeat.app/hardware/ocp-tap-timecard)):

| Oscillator | Holdover error over 24 h | Notes |
|---|---|---|
| OCXO (Rakon) | under 1.5 µs | 0.5 ppb stability |
| Rubidium (Microchip SA-53) | under 300 ns | Ageing under 5×10⁻¹¹ per month |
| Rubidium (Microchip SA55) | under 200 ns | |

Why oscillators matter: in holdover, time error grows from three terms:

$$
TE(t) \approx x_0 + y_0\,t + \tfrac{1}{2}\,D\,t^2
$$

*In plain English: the error you had when GNSS dropped ($x_0$), plus the leftover frequency error times elapsed time ($y_0 t$), plus the slow ageing of the oscillator's frequency ($D$).*

Worked example (illustrative): a rubidium oscillator disciplined to a residual frequency error $y_0 = 3\times10^{-12}$ gains $3\times10^{-12} \times 86{,}400\text{ s} \approx 260$ ns in a day. Ageing of $5\times10^{-11}$ per month is about $1.9\times10^{-17}$ per second, adding only $\tfrac12 \times 1.9\times10^{-17} \times 86{,}400^2 \approx 0.07$ ns. So a day of holdover is dominated by $y_0$, and the result sits inside the SA-53's 300 ns spec. A quartz oscillator left with $y_0 = 10^{-9}$ (1 ppb) would drift 86 µs in the same day.

Meta's servers also adjust the holdover estimate with temperature and vibration telemetry, and the client widens its window at a rate derived from its oscillator's recent stability ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)). Jamming, spoofing and other attacks on GNSS are covered in [[Securing Time]].

#### **The Host Side: ptp4l, phc2sys, ts2phc and chrony**
On Linux the open-source **linuxptp** suite and **chrony** split the work:

| Tool | Job | Key facts |
|---|---|---|
| **`ptp4l`** | Speaks PTP; disciplines the NIC's PHC to the grandmaster. | Defaults: E2E, UDPv4, hardware timestamps, two-step, PI servo; steps the clock only at start and only if off by more than 20 µs (`first_step_threshold`) ([linuxptp defaults](https://linuxptp.nwtime.org/documentation/default)). |
| **`phc2sys`** | Copies the PHC to the system clock (`CLOCK_REALTIME`), or between PHCs. | `-a` follows ptp4l's port states automatically; `-r` adds the system clock; `-E ntpshm` or the chrony socket servo hands samples to chrony instead ([phc2sys man](https://man.archlinux.org/man/phc2sys.8.en)). |
| **`ts2phc`** | Disciplines a PHC from external pulses, such as a GNSS receiver's PPS plus NMEA time of day. Used on grandmasters. | Optional holdover keeps serving when NMEA stops, if the servo was locked and stable ([ts2phc man](https://man.archlinux.org/man/ts2phc.8.en.txt)). |
| **chrony** `refclock PHC` | Uses a ptp4l-disciplined PHC as a reference clock alongside NTP sources. | The PHC runs on TAI, so the config needs `tai` or `offset -37`; chrony may mark a bad PHC as a falseticker ([Gentoo wiki](https://wiki.gentoo.org/wiki/Chrony_with_hardware_timestamping)). |
| **chrony** `hwtimestamp` | NTP with NIC hardware timestamps; with `xleave` (interleaved mode) and `minpoll 0 maxpoll 0`. | Sub-µs possible under ideal conditions, tens to hundreds of ns stability under normal load; needs PTP-capable switches for the best result ([Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_time_synchronization/chrony-with-hw-timestamping)). |

```mermaid
flowchart LR
    GM["Grandmaster"] -->|"PTP over the network"| NIC["NIC PHC /dev/ptp0"]
    NIC -->|"ptp4l disciplines"| NIC
    NIC -->|"phc2sys, or chrony refclock PHC"| SYS["System clock<br/>CLOCK_REALTIME"]
    SYS -->|"vDSO clock_gettime"| APP["Application"]
```

The choice between `phc2sys` and chrony is about mixing sources: `phc2sys` follows one PHC; chrony can combine a PHC with NTP servers and reject whichever disagrees. A common bridge pattern uses ptp4l and phc2sys on one NIC to discipline the system clock, and chrony with `hwtimestamp` on another to serve stratum-1 NTP to machines without PTP ([Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_time_synchronization/chrony-with-hw-timestamping)). How the system clock reaches user space is in [[System Calls and the User-Kernel Boundary]].

RFC 10030 (August 2026, Proposed Standard, by chrony's maintainer Miroslav Lichvar) closes a gap from the other side: it carries NTP messages inside unicast PTP event messages as a TLV, so NICs that timestamp only PTP packets can timestamp NTP, and one-step E2E transparent clocks correct NTP's path delay too. The server echoes the request's correction in a new NTP extension field, and the client rejects any negative correction ([RFC 10030](https://datatracker.ietf.org/doc/html/rfc10030)).

#### **An Error Budget, End to End**
Meta's published budget shows how the pieces add up. Independent error sources add as variances ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)):

| Stage | Standard deviation |
|---|---|
| GNSS receiver | 12 ns |
| Atomic oscillator | 43 ns |
| Time Card to NIC (ts2phc), total | 52 ns |
| ptp4l offset on the client | 61 ns |

$$
\sigma_{\text{E2E}} = \sqrt{12^2 + 43^2 + 52^2 + 61^2} = \sqrt{8418} \approx 92\text{ ns}, \qquad \text{WOU} = 4.745\,\sigma \approx 436\text{ ns}
$$

*In plain English: square each stage's noise, add, take the root; then widen by 4.745 standard deviations to cover 99.9999% of cases.* An independent Calnex monitor measured the end-to-end error at about 92 ns, matching the estimate. The largest term is the client's own servo, which is why the last hop gets so much attention. The window is what `fbclock` hands to applications, the same shape as [[Time and Clocks|TrueTime's interval]].

#### **Serving a Million Clients: Unicast and SPTP**
Multicast PTP sends one Sync to everyone, but E2E still sends every Delay_Req to the grandmaster. Data centers prefer **unicast**: each client negotiates grants for Announce, Sync and Delay_Resp, each with a rate and a duration ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)). That needs a server built for it: Meta's Go-based `ptp4u` holds over a million concurrent clients per device.

Unicast negotiation has its own costs: per-client state on both sides, about 11 packets per exchange cycle in typical two-step unicast, and "abandoned syncs" where a server keeps streaming for hours to a client that crashed. **SPTP** replaces it with a client-driven exchange of three packets (Delay_Req from the client; Sync and a combined Follow_Up/Announce from the server) and no subscription. Meta reports no loss of precision against ptp4l, and over 40% less CPU, 70% less memory and 50% less network on a time appliance ([Meta, Feb 2024](https://engineering.fb.com/2024/02/07/production-engineering/simple-precision-time-protocol-sptp-meta/)). The IEEE is now standardizing a similar idea as **P1588.1, Client Server PTP (CSPTP)** ([IEEE 1588 WG](https://sagroups.ieee.org/1588/active-projects)).

One hardware limit to remember: a NIC's timestamp buffer may hold only 128 packets, so a busy server must drain timestamps fast or lose them ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)).

#### **Which Setup for Which Job**
| Need | Setup | Expected result |
|---|---|---|
| Better than NTP with no new switches | chrony with `hwtimestamp` and `xleave`, or G.8275.2-style unicast PTP | Tens to hundreds of ns stability, worse under queuing |
| Sub-µs fleet time with a bound, for [[Distributed Transactions|commit wait]] or [[Clock-Assisted Consensus|clock fast paths]] | Unicast PTP or SPTP, transparent-clock switches, redundant GNSS grandmasters, `fbclock`- or ClockBound-style interval API | Hundreds of ns window ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)) |
| Cell sites, fronthaul | G.8275.1 with Class C boundary clocks and SyncE | ±1.1 to ±1.5 µs at the radio |
| Sub-ns, calibrated links | High Accuracy profile ([[White Rabbit and Sub-Nanosecond Timing\|White Rabbit]]) | Sub-ns |
| Cloud VMs | The provider's PHC or time service, read through chrony or ClockBound | See [[Time in Virtual Machines]] |

## ***Where It Is Now***
---
*As of November 2026, PTP is routine in hyperscale data centers and telecom, the IEEE is folding five years of amendments into one revision with security and client-server work behind it, and the newest push is time for AI clusters, framed as observability rather than correctness.*

- **Standards.** The IEEE 1588 roll-up revision (folding 1588a, b, d, e and g into 1588-2019) was in comment resolution as of May 2026. Behind it: **P1588k** security (key management, authentication TLVs) and **P1588.1** client-server PTP are being drafted; **P1588f** (asymmetry and latency calibration) is in working-group ballot; **P1588h**, which lets Announce messages be disabled, was submitted for approval ([IETF 126 update](https://datatracker.ietf.org/meeting/126/materials/slides-126-ntp-ieee-1588-update-00), [IEEE 1588 WG](https://sagroups.ieee.org/1588/active-projects)). IEEE 802.1AS (gPTP for TSN) started its own roll-up of 802.1AS-2025 in May 2026 ([IEEE 802.1](https://1.ieee802.org/maintenance/802-1as-2025-revision-timing-and-synchronization-for-time-sensitive-applications/)).
- **NTP borrows PTP's hardware.** RFC 10030 (August 2026) standardizes NTP over PTP ([RFC 10030](https://datatracker.ietf.org/doc/html/rfc10030)), and NTPv5 drafts add a PTP-like correction field (see [[Clock Synchronization#Where It Is Now|Clock Synchronization]]). The two protocol families are converging on hardware timestamps plus switch corrections.
- **Meta's SPTP at scale.** Its Feb 2024 post already showed P99.99 offsets from over 100,000 SPTP clients; source for client and server is in the open `facebook/time` repository ([Meta, Feb 2024](https://engineering.fb.com/2024/02/07/production-engineering/simple-precision-time-protocol-sptp-meta/)).
- **AI infrastructure.** An OCP Time Appliance Project white paper (v0.9.1, draft for community review, 1 Oct 2026) argues that synchronized clocks in AI clusters serve observability and measurement, not the correctness of [[Collective Communication|collectives]] or [[Checkpointing|checkpoints]], which rely on ordering and versioned state. It proposes, without validating, two fault-separated GNSS references feeding redundant grandmasters, boundary clocks at ToR and spine, and SmartNIC PHCs on every GPU host, and it flags unauthenticated BMCA elections and GNSS spoofing as risks. It treats vendor claims such as Clockwork's "sub-microsecond fleet alignment" as unvalidated ([OCP white paper](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf)). See [[GPU Cluster Infrastructure]].

## ***Trade-offs & Open Problems***
---
*Every PTP design trades accuracy against how much of the network must cooperate. The open problems are the ones no protocol field can fix: asymmetric paths, trusting an elected clock, and knowing when holdover has run out.*

| Choice | Gain | Cost |
|---|---|---|
| Transparent clocks | Simple switches, no servo chains | E2E Delay_Req load on grandmasters; one misconfigured switch silently adds hundreds of µs |
| Boundary clocks | Scales by hierarchy; per-hop error is specified | Servo noise chains up; every switch is a clock to monitor |
| Multicast | One Sync for many clients | Needs multicast routing; poor fit for large Layer-3 data centers |
| Unicast negotiation | Works over routed networks | Per-client state, fragile state machines, abandoned syncs |
| SPTP / CSPTP | Stateless, cheap, client chooses servers | Not yet an IEEE standard; subscription-based features such as authentication need extra TLVs |
| Rubidium holdover | Hundreds of ns per day without GNSS | Cost and ageing; still finite |

Open problems:

- **Asymmetry.** Transparent clocks remove queuing, but fiber length differences, transceivers and PHY delays still bias the offset. P1588f exists to improve calibration, and the HA profile's per-link calibration is what makes White Rabbit sub-ns; see [[White Rabbit and Sub-Nanosecond Timing]] ([IEEE 1588 WG](https://sagroups.ieee.org/1588/active-projects), [OHWR](https://ohwr.org/project/wr-std/wikis/wrin1588)).
- **Trusting the election.** Standard BMCA believes Announce messages. A rogue or misconfigured clock advertising priority1 0 or class 6 can capture a domain; P1588k is the standards answer, but authenticated PTP is not yet common ([OCP white paper](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf)).
- **When does holdover stop being good enough?** clockClass says "in holdover", not "in holdover with 180 ns of error so far". Error-bounded clients like `fbclock` model the growth themselves, and Meta says those coefficients were still being tuned ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)). This is the "bound that lies" problem from [[Clock Synchronization#Trade-offs & Open Problems|Clock Synchronization]], and a classic [[Gray and Fail-Slow Failures|gray failure]].
- **Failover gaps.** Seconds of Announce timeout are seconds of free-running; [[Leases and Fencing|leases]] and commit wait must budget for the drift in that gap.
- **Monitoring.** Errors are invisible to the client that has them. Meta monitors PHCs with an independent device on each NIC's PPS output, and `ptpcheck` flags grandmaster offsets beyond thresholds ([Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/)).

## ***Resources***
---
*Start with Meta's 2022 PTP post for a whole deployment, then the SPTP post for why unicast PTP was simplified, then the linuxptp defaults page while configuring. Telecom readers should go to the ITU-T recommendations themselves.*

**Primary specs and standards bodies**
- [RFC 10030: NTP over PTP](https://datatracker.ietf.org/doc/html/rfc10030): Lichvar, Aug 2026.
- [IEEE 1588 Working Group active projects](https://sagroups.ieee.org/1588/active-projects) and the [IETF 126 IEEE 1588 update](https://datatracker.ietf.org/meeting/126/materials/slides-126-ntp-ieee-1588-update-00): status of the roll-up, P1588k, P1588.1 and others.
- [IEEE 1588g-2022](https://standards.ieee.org/ieee/1588g/10478): alternative terminology.
- [802.1AS-2025 revision](https://1.ieee802.org/maintenance/802-1as-2025-revision-timing-and-synchronization-for-time-sensitive-applications/): IEEE 802.1 TSN.
- [White Rabbit in IEEE 1588-2019](https://ohwr.org/project/wr-std/wikis/wrin1588): OHWR, how WR became the High Accuracy profile.
- [ITU-T G.8273.2 explained](https://www.nokia.com/asset/f/214241): Nokia, boundary clock classes.

**Engineering posts and docs from the teams that built it**
- [Precision Time Protocol at Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/): Meta, Nov 2022.
- [Simple Precision Time Protocol at Meta](https://engineering.fb.com/2024/02/07/production-engineering/simple-precision-time-protocol-sptp-meta/): Meta, Feb 2024.
- [Open Sourcing a More Precise Time Appliance](https://engineering.fb.com/2021/08/11/open-source/time-appliance/): Meta, Aug 2021.
- [linuxptp default configuration](https://linuxptp.nwtime.org/documentation/default), [phc2sys(8)](https://man.archlinux.org/man/phc2sys.8.en), [ts2phc(8)](https://man.archlinux.org/man/ts2phc.8.en.txt).
- [Chrony with hardware timestamping](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_time_synchronization/chrony-with-hw-timestamping): Red Hat, RHEL 10; [Gentoo wiki](https://wiki.gentoo.org/wiki/Chrony_with_hardware_timestamping) for `refclock PHC`.
- [CONFIG_PTP_1588_CLOCK_OCP](https://www.kernelconfig.io/CONFIG_PTP_1588_CLOCK_OCP): the Linux Time Card driver.
- [IEEE 1588 v1 vs v2](https://www.shoshin.co.jp/c/endrun/1588ptp/IEEE1588v1_vs_IEEE1588v2.pdf): EndRun Technologies, what PTPv2 added.

**Explainers and analysis**
- [PTP Profile Selection](https://timebeat.app/learn/ptp-profile-selection) and [OCP-TAP Time Card](https://timebeat.app/hardware/ocp-tap-timecard): Timebeat.
- [Precision Time Protocol explained](https://networklessons.com/ip-services/precision-time-protocol-ptp-explained): NetworkLessons.
- [Time Synchronization in AI Distributed Infrastructure, v0.9.1](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf): OCP Time Appliances Project, Oct 2026 draft.

## Related Notes

- [[Clock Synchronization]] — The overview: offset, delay, error bounds, NTP, Huygens, Sundial and cloud time services.
- [[Time and Clocks]] — What systems do with the bound PTP produces: HLC, TrueTime, commit wait.
- [[Time in Virtual Machines]] — How host time reaches guests, and what migration does to it.
- [[White Rabbit and Sub-Nanosecond Timing]] — The High Accuracy profile in depth: SyncE, DDMTD phase tracking, the link delay model and calibration.
- [[Securing Time]] — GNSS jamming and spoofing, PTP authentication (Annex P, NTS4PTP) and resilient timing.
- [[Clock-Assisted Consensus]] — Protocols whose fast paths need sub-µs clocks.
- [[Leases and Fencing]] — Lease safety must budget for failover and holdover drift.
- [[Distributed Transactions]] — Commit wait shrinks with the window of uncertainty.
- [[Gray and Fail-Slow Failures]] — A switch with its transparent clock off, or an oscillator drifting in holdover.
- [[GPU Cluster Infrastructure]] — Where AI-cluster time sync is being designed now.
- [[Collective Communication]] — Correct by ordering, not by synchronized clocks.
- [[System Calls and the User-Kernel Boundary]] — How the disciplined system clock reaches applications via the vDSO.
