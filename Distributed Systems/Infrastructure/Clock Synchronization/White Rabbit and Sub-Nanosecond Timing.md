---
tags:
  - distributed-systems
  - infrastructure
  - clock-synchronization
  - ptp
  - white-rabbit
  - time-and-clocks
status: complete
sources:
  - https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf
  - https://ohwr.org/project/white-rabbit/wikis/Synchronization
  - https://ohwr.org/project/wr-std/wikis/wrin1588
  - https://white-rabbit.web.cern.ch/documents/WR_Calibration-v1.1-20151109.pdf
  - https://ohwr.org/project/white-rabbit/wikis/Calibration
  - https://core.ac.uk/download/401696472.pdf
  - https://www.ee.ucl.ac.uk/lcs/previous/LCS2011/LCS1136.pdf
  - https://sagroups.ieee.org/1588/active-projects
  - https://resources.geant.org/wp-content/uploads/2026/05/GN5-2-White-Paper_Long-Haul-WR-Time-Distribution.pdf
  - https://arxiv.org/pdf/2511.23254
  - https://arxiv.org/abs/2602.20622
  - https://ep-news-wp.web.cern.ch/white-rabbit-revolution-timing-distribution-hl-lhc-experiments/
  - https://indico.jacow.org/event/86/contributions/10045/
  - https://wiki.gsi.de/pub/TOS/Timing/TimingSystemDocuments/2026_wrgsi_wrWorkshop_v7.pdf
  - https://ohwr.org/project/wr-switch-hw-v4/wikis
  - https://white-rabbit-collaboration-website.web.cern.ch/?p=1612
  - https://safran-navigation-timing.com/deutsche-borse-deploys-white-rabbit-solution/
  - https://safran-navigation-timing.com/white-rabbit-for-finance/
  - https://rntfnd.org/2026/01/12/norway-to-build-non-satellite-timing-network/
  - https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf
  - https://en.wikipedia.org/wiki/White_Rabbit_Project
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Syntonization vs Synchronization|Syntonization vs Synchronization]]
    - [[#Measuring Phase Instead of Time|Measuring Phase Instead of Time]]
    - [[#Where the Nanoseconds Hide|Where the Nanoseconds Hide]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Three Layers on One Link|Three Layers on One Link]]
    - [[#The Link Delay Model|The Link Delay Model]]
    - [[#Phase Tracking and Fine Delay|Phase Tracking and Fine Delay]]
    - [[#Calibration|Calibration]]
    - [[#White Rabbit Inside IEEE 1588-2019|White Rabbit Inside IEEE 1588-2019]]
    - [[#Going Long: Hundreds of Kilometres|Going Long: Hundreds of Kilometres]]
    - [[#How It Compares|How It Compares]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*[[PTP in Practice|Ordinary PTP]] gets a well-run data center to roughly a hundred nanoseconds. White Rabbit, born at CERN, gets a calibrated fibre network to well under one nanosecond, with picosecond jitter, by adding two things PTP lacks: a shared frequency carried by the Ethernet signal itself, and a per-link model of every delay that is not symmetric.*

- **Three mechanisms stacked.** White Rabbit (WR) is PTP for the coarse time, **Synchronous Ethernet (SyncE)** so every node runs at exactly the master's frequency, and a **DDMTD phase detector** that turns timestamping into a phase measurement good to about a picosecond ([OHWR](https://ohwr.org/project/white-rabbit/wikis/Synchronization), [IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf)).
- **Asymmetry is modelled, not assumed away.** Each port's fixed transmit and receive delays are calibrated, and the fibre's two directions are split with a measured coefficient $\alpha$ ([WR Calibration](https://white-rabbit.web.cern.ch/documents/WR_Calibration-v1.1-20151109.pdf)).
- **Measured results.** Four cascaded switches over 15 km of fibre stayed within ±200 ps while being heated, with about 6 ps precision ([IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf)).
- **It is a standard now.** IEEE 1588-2019 absorbed WR as the **High Accuracy (HA)** profile: L1Sync, configurable timestamp corrections and a dynamic delay-asymmetry term ([OHWR](https://ohwr.org/project/wr-std/wikis/wrin1588)).
- **Where it is now (Nov 2026):** CERN is replacing its 30-year-old accelerator timing and the LHC experiments' clock backbone with WR; GSI moved all its machines to WR in 2025; European research networks run WR over hundreds of kilometres; Deutsche Börse timestamps its co-location with it. The 1588f amendment on calibration is not due until 2029, and OCP calls the HA profile a niche choice for AI clusters ([CERN EP](https://ep-news-wp.web.cern.ch/white-rabbit-revolution-timing-distribution-hl-lhc-experiments/), [GÉANT](https://resources.geant.org/wp-content/uploads/2026/05/GN5-2-White-Paper_Long-Haul-WR-Time-Distribution.pdf), [IEEE 1588 WG](https://sagroups.ieee.org/1588/active-projects), [OCP](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf)).

## ***The Problem***
---
*Below about 100 ns, the errors that matter are no longer queues or software. They are a clock that drifts between messages, timestamp resolution, and fixed delays in optics and fibre that differ by direction. PTP's design can't see any of them.*

PTP computes the one-way delay as half the round trip, so it assumes the two directions are equal, which is "never completely accurate", and with free-running oscillators each node also drifts between exchanges. Plain PTP reaches about 1 µs on its own ([IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf)); with [[PTP in Practice#Transparent vs Boundary Clocks|transparent clocks]] and hardware timestamps, data centers get to around ±100 ns. Getting another two orders of magnitude means attacking four error sources:

| Error source | Why PTP can't fix it | What WR does |
|---|---|---|
| **Drift between messages** | Each node's oscillator runs at its own rate; the servo only corrects at each Sync. | Every node locks to the master's frequency over the wire (SyncE). |
| **Timestamp resolution** | A timestamp counter ticking at 125 MHz has 8 ns steps. | Measures the clock's phase with a DDMTD, at about 1 ps resolution. |
| **Fixed device delays** | Transceivers, PCB traces and FPGA paths add delays that differ between transmit and receive. | Calibrates each port's $\Delta_{TX}$ and $\Delta_{RX}$. |
| **Fibre asymmetry** | Two fibres differ in length; one fibre carrying two wavelengths has two different speeds. | Uses one fibre with two wavelengths, and splits the delay with a measured $\alpha$. |

How big is fibre asymmetry? GÉANT notes that a 20 cm length difference in a fibre pair causes about 1 ns of error, and the true lengths are often unknown or change after a repair ([GÉANT, May 2026](https://resources.geant.org/wp-content/uploads/2026/05/GN5-2-White-Paper_Long-Haul-WR-Time-Distribution.pdf)).

Who needs this? Particle accelerators and detectors (the beam-to-clock phase at the LHC must stay within a few tens of picoseconds), neutrino and gamma-ray observatories with thousands of detectors, exchanges that timestamp orders, and national time services that want a terrestrial alternative to GNSS ([CERN EP](https://ep-news-wp.web.cern.ch/white-rabbit-revolution-timing-distribution-hl-lhc-experiments/), [Wikipedia](https://en.wikipedia.org/wiki/White_Rabbit_Project), [RNTF](https://rntfnd.org/2026/01/12/norway-to-build-non-satellite-timing-network/)).

## ***Foundations***
---
*Three ideas carry the whole design: agreeing on frequency is a different job from agreeing on time; a phase can be measured far more finely than a timestamp; and every nanosecond lost is a delay that is constant but unequal in the two directions.*

#### **Syntonization vs Synchronization**
- **Syntonization:** two clocks tick at the same rate. Their offset is constant but unknown.
- **Synchronization:** two clocks also show the same time. The offset is known and corrected.

In ordinary [[Clock Synchronization]], one protocol does both, by repeatedly measuring the offset and nudging the clock. WR splits them. Gigabit Ethernet already carries a clock: the receiver's clock-and-data-recovery circuit has to lock onto the sender's bit rate to read the bits. **SyncE** exploits this: the slave uses that recovered clock as its own, and passes it downstream, so the whole tree runs at the grandmaster's frequency and "the drift problem is largely removed" ([IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf)). PTP then only has to find a constant offset, and it does not need extra messages to do so ([OHWR](https://ohwr.org/project/white-rabbit/wikis/Synchronization)).

#### **Measuring Phase Instead of Time**
A timestamp says which clock edge an event fell on, so its resolution is one clock period. But once two clocks run at exactly the same frequency, the gap between them is just a **phase**, and a phase can be measured by stretching it out in time.

The **Digital Dual-Mixer Time Difference (DDMTD)** samples both clocks with a helper clock at a slightly different frequency:

$$f_{helper} = \frac{N}{N+1}\, f_{clk}, \qquad f_{beat} = \frac{f_{clk}}{N+1}, \qquad \Delta t_{min} = \frac{1}{N\, f_{clk}}$$

*In plain English:* sampling a clock with one that is slightly slower produces a slow "beat" signal that repeats the original waveform, magnified $N+1$ times in time. A phase gap between two fast clocks becomes a gap between two slow beats, which ordinary flip-flops can measure ([Moreira and Darwazeh, LCS 2011](https://www.ee.ucl.ac.uk/lcs/previous/LCS2011/LCS1136.pdf)).

*Worked example:* in the WR-based design Girela-López et al. describe, $N = 16384$ and the reference clock runs at 62.5 MHz (16 ns period). The beat repeats at $62.5\ \text{MHz} / 16385 \approx 3.8$ kHz, one measurement takes $16\ \text{ns} \times 16384 \approx 262\ \mu\text{s}$, and the resolution is $1/(16384 \times 62.5\ \text{MHz}) \approx 0.98$ ps. A gap of 5 ns between two 62.5 MHz clocks appears as a gap of about 82 µs between their beats ([Girela-López et al., IEEE Access 2021](https://core.ac.uk/download/401696472.pdf)).

#### **Where the Nanoseconds Hide**
Every delay on a link is either symmetric (it cancels when you halve the round trip) or not. The ones that are not:

- **Transmit and receive paths in each device:** SFP optics, PCB traces, serializers and FPGA logic, written $\Delta_{TX}$ and $\Delta_{RX}$.
- **Bitslide** $\varepsilon$: an extra receive delay from aligning the recovered clock to the data stream; the hardware measures it, and it is subtracted from the round trip ([WR Calibration](https://white-rabbit.web.cern.ch/documents/WR_Calibration-v1.1-20151109.pdf)).
- **The fibre itself:** WR runs both directions on one fibre with different wavelengths (WDM). Light at different wavelengths travels at slightly different speeds, so $\delta_{MS} \neq \delta_{SM}$ even on the same glass ([OHWR Calibration](https://ohwr.org/project/white-rabbit/wikis/Calibration)).

## ***How We Got Here***
---
*WR began as CERN's replacement for its accelerator timing network, became a de facto standard in physics, spread to finance and national time labs, and was written into IEEE 1588 in 2019. Its story is a research project turned into a profile anyone can implement.*

```mermaid
timeline
    title White Rabbit, 2009 to 2026
    section Research
        2009 : First WR paper at ISPCS
        2013 : 18-port WR switch commercially supported
        2015 : Calibration procedure v1.1
    section Adoption
        2016 : GSI timing system in use (routine from 2018)
        2019 : IEEE 1588-2019 High Accuracy profile
        2023 : Deutsche Börse co-location timestamping
    section Scale
        2025 : GSI moves all machines to WR. 1588f calibration amendment approved
        2026 : 498 km field trial (GÉANT). HL-LHC tests. Norway plans national fibre time
```

| Year | What happened | Why it mattered | Source |
|---|---|---|---|
| 2009 | First paper, "White Rabbit: sub-nanosecond timing distribution over Ethernet", from a CERN and GSI-led collaboration. | Set the targets: under 1 ns accuracy, under 50 ps precision, over 1,000 nodes, around 10 km. | [Wikipedia](https://en.wikipedia.org/wiki/White_Rabbit_Project), [IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf) |
| 2013 | 18-port WR switch on a Virtex-6 FPGA described as mature and commercially supported; ±200 ps over 4 cascaded switches and 15 km. | Showed the targets were met in hardware anyone could buy. | [IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf) |
| 2015 | WR Calibration procedure v1.1 (Nov 2015). | Turned "calibrate the link" into a repeatable recipe with uncertainty budgets. | [WR Calibration](https://white-rabbit.web.cern.ch/documents/WR_Calibration-v1.1-20151109.pdf) |
| 2015 to 2016 | Horizon 2020 DEMETRA tests WR for distributing Galileo-derived UTC over ground fibre. | First steps toward time-over-fibre services. | [Wikipedia](https://en.wikipedia.org/wiki/White_Rabbit_Project) |
| 2016 to 2018 | GSI's General Machine Timing runs on WR; routine for all rings from 2018. | A large accelerator depending on WR in production. | [GSI, May 2026](https://wiki.gsi.de/pub/TOS/Timing/TimingSystemDocuments/2026_wrgsi_wrWorkshop_v7.pdf) |
| 2019 | IEEE 1588-2019 publishes the High Accuracy profile; OHWR says a proper implementation "is effectively White Rabbit". | WR stops being CERN-specific; vendors can build to the standard. | [OHWR](https://ohwr.org/project/wr-std/wikis/wrin1588) |
| Jan 2023 | Deutsche Börse timestamps 500+ co-location ports across 60 devices with WR. | Finance adopts it for sub-ns order timestamping. | [Safran](https://safran-navigation-timing.com/deutsche-borse-deploys-white-rabbit-solution/) |
| 2025 | IEEE approves the 1588f project on latency and asymmetry calibration (27 Mar); GSI runs beam on all-WR timing from 15 July; CERN presents WR Timing, replacing its RS-485 accelerator timing (Sept). | Calibration becomes the standards focus; big labs complete migrations. | [IEEE 1588 WG](https://sagroups.ieee.org/1588/active-projects), [GSI](https://wiki.gsi.de/pub/TOS/Timing/TimingSystemDocuments/2026_wrgsi_wrWorkshop_v7.pdf), [ICALEPCS 2025](https://indico.jacow.org/event/86/contributions/10045/) |
| 2025 to 2026 | Unamplified 300 km link (York, Dec 2025); 498 km amplified field loop on GÉANT (May 2026). | WR becomes a wide-area time service, not just a campus one. | [arXiv 2511.23254](https://arxiv.org/pdf/2511.23254), [GÉANT](https://resources.geant.org/wp-content/uploads/2026/05/GN5-2-White-Paper_Long-Haul-WR-Time-Distribution.pdf) |

## ***How It Works***
---
*A WR link does three jobs at once: SyncE locks frequency, PTP finds the coarse offset and round trip, and the DDMTD measures and corrects the sub-cycle phase. Calibration supplies the fixed delays and $\alpha$ that turn a round trip into an exact one-way delay.*

#### **Three Layers on One Link**
```mermaid
flowchart TB
    subgraph Master
        MO[Oscillator, from GNSS or atomic clock] --> MTX[Transmit at master frequency]
        MRX[Receive slave's traffic] --> MDD[DDMTD: phase of returning clock vs own]
    end
    subgraph Slave
        SRX[Clock-and-data recovery] --> SPS[Phase shifter]
        SPS --> SCLK[Local clock, syntonized]
        SCLK --> STX[Transmit with recovered clock]
    end
    MTX -- "fibre, wavelength 1" --> SRX
    STX -- "fibre, wavelength 2" --> MRX
    MDD -- "phase folded into delay calculation" --> SPS
```

| Layer | Job | Precision it brings |
|---|---|---|
| **SyncE** | Same frequency everywhere, recovered from the bit stream. | Removes drift between messages. |
| **PTP (WR-extended)** | Exchanges $t_1 \ldots t_4$ for the coarse offset and round trip; the phase measurement is folded into its delay calculation. | Clock-cycle level (nanoseconds). |
| **DDMTD phase** | Measures the phase of the clock coming back from the slave, and drives the slave's phase shifter. | About 1 ps resolution. |

In outline: the slave locks its oscillator to the recovered frequency, the master measures the phase of the clock coming back, and the slave's phase shifter then tracks the master ([IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf), [OHWR](https://ohwr.org/project/white-rabbit/wikis/Synchronization)).

#### **The Link Delay Model**
WR's model splits the measured round trip into its parts ([WR Calibration](https://white-rabbit.web.cern.ch/documents/WR_Calibration-v1.1-20151109.pdf)):

$$delay_{MM} = \Delta_{TX_M} + \Delta_{RX_S} + \varepsilon_S + \Delta_{TX_S} + \Delta_{RX_M} + \varepsilon_M + \delta_{MS} + \delta_{SM}$$

$$\alpha = \frac{\delta_{MS} - \delta_{SM}}{\delta_{SM}} \quad\Rightarrow\quad \delta_{MS} = (1+\alpha)\,\delta_{SM}$$

$$delay_{MS} = \frac{1+\alpha}{2+\alpha}\left(delay'_{MM} - \Delta\right) + \Delta_{TX_M} + \Delta_{RX_S}, \qquad offset_{MS} = t_1 - t_2 + delay_{MS}$$

where $delay'_{MM}$ is the round trip with both bitslides removed and $\Delta$ is the sum of the four fixed delays.

*In plain English:* subtract everything you know is in the round trip (bitslides, the four calibrated device delays). What is left is pure fibre. Don't split it 50/50; split it in the ratio the two wavelengths travel at. Add back the master's transmit and slave's receive delays, and you have the true one-way delay, which corrects the offset.

*Worked example (illustrative $\alpha$):* a 10 km fibre has about 100 µs of fibre round trip. Suppose the two wavelengths give $\alpha = 2.6 \times 10^{-4}$.
- Naive PTP split: 50.0000 µs each way.
- WR split: $\frac{1.00026}{2.00026} \times 100\ \mu s \approx 50.0065$ µs master to slave, 49.9935 µs back.
- Ignoring $\alpha$ would put the slave about **6.5 ns** off. That is why $\alpha$ is calibrated, and why its uncertainty matters: the calibration guide estimates it leaves only about 9 ps of uncompensated asymmetry on a 5 km link ([WR Calibration](https://white-rabbit.web.cern.ch/documents/WR_Calibration-v1.1-20151109.pdf)).

#### **Phase Tracking and Fine Delay**
The trick that gives WR picosecond precision ([IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf)):

1. The slave transmits back to the master **using the clock it recovered from the master**. So the master receives a delayed copy of its own clock.
2. Because the frequencies are identical, the only difference between the master's transmit clock and that returning clock is a constant phase, which is the round-trip delay modulo one clock period.
3. The master's DDMTD measures that phase to about a picosecond, and the result is folded into the PTP delay calculation. PTP's coarse timestamps say how many whole cycles the round trip is; the phase gives the fraction.
4. The slave's **phase shifter** moves its local clock until it lines up with the master's, and the programmed shift is folded into the delay calculation.
5. As the fibre warms or cools, the returning phase moves, and the master keeps tracking it, which is why heating a 15 km cascade moved the result by only a couple of hundred picoseconds.

```mermaid
sequenceDiagram
    participant M as Master
    participant S as Slave
    Note over M,S: SyncE: slave locked to master frequency
    M->>S: Sync (t1, coarse)
    M->>S: Follow_Up (precise t1)
    S->>M: Delay_Req (t3), sent on the recovered clock
    Note over M: DDMTD measures phase of returning clock
    M->>S: Delay_Resp (t4, refined by the phase measurement)
    Note over S: delay_MS from model and alpha
    Note over S: phase shifter aligns local clock
```

#### **Calibration**
Calibration is what makes WR accurate rather than merely precise. The recipe ([WR Calibration](https://white-rabbit.web.cern.ch/documents/WR_Calibration-v1.1-20151109.pdf)):

| Step | What you measure | How |
|---|---|---|
| 1. Reference fibres | Latency of a short fibre $f_1$ and a few-km fibre $f_2$ | Measure round trips on $f_1$, $f_2$ and $f_1 + f_2$; subtract. |
| 2. Fibre $\alpha$ | The wavelength asymmetry | Compare the 1-PPS skew between two devices on the short and the long fibre; the skew that grows with length is the fibre's asymmetry. |
| 3. Calibrator | A reference device's fixed delays | By convention assume $\Delta_{TX} = \Delta_{RX}$ for it. |
| 4. Every other device | Its $\Delta_{TX}$, $\Delta_{RX}$ relative to the calibrator | Connect it to the calibrator, split the delay evenly, then correct by the measured 1-PPS skew until the offset is under 1 ns. |

The calibrator's own hidden asymmetry cancels whenever two devices calibrated against it are connected, which is why relative calibration is enough. The values are per transceiver model and per firmware: OHWR warns that re-synthesizing the FPGA gateware means recalibrating ([OHWR Calibration](https://ohwr.org/project/white-rabbit/wikis/Calibration)).

#### **White Rabbit Inside IEEE 1588-2019**
IEEE 1588-2019 expressed WR's mechanisms in generic terms ([OHWR](https://ohwr.org/project/wr-std/wikis/wrin1588)):

| WR mechanism | IEEE 1588-2019 name | Note |
|---|---|---|
| SyncE-style frequency over Layer 1 | **L1Sync** (L1SyncBasicPortDS, L1SyncOptParamsPortDS) | More general than WR needs. |
| Fixed delays $\Delta_{TX}$, $\Delta_{RX}$ | **timestampCorrectionPortDS** (egressLatency, ingressLatency) | Unlike WR, the master also corrects its own timestamps. Bitslide is handled outside PTP. |
| $\alpha$ | **scaledDelayCoefficient** in asymmetryCorrectionPortDS, feeding **delayAsymmetry** | Adds "enable" and "constantAsymmetry" members WR lacked. |
| Fixed master and slave port roles | **masterOnly**, or external port configuration | Both off by default; they stop the [[PTP in Practice#The Best Master Clock Algorithm\|BMCA]] reshaping a calibrated tree. |
| WR calibration | An informative annex | Guidance, not a mandated procedure. |

The resulting **High Accuracy Delay Request-Response Default PTP Profile** interoperates with the ordinary Delay Request-Response default profile, so an HA node can still talk to a plain PTP node, just without sub-ns accuracy. The standard also extended clockAccuracy to picoseconds.

#### **Going Long: Hundreds of Kilometres**
Standard WR links work to about 80 to 100 km. Past that, GÉANT tested three ways to go further ([GÉANT, May 2026](https://resources.geant.org/wp-content/uploads/2026/05/GN5-2-White-Paper_Long-Haul-WR-Time-Distribution.pdf)):

| Method | What it is | Std. dev. (lab, 400 km) | MTIE over a day |
|---|---|---|---|
| **Bidirectional EDFA** | Optical amplifiers that boost both directions on one fibre | 48 ps | 200 ps |
| **OEO converters** | Convert to electrical and back | 104 ps | 400 ps |
| **WR switch cascade** | Full WR hop at each site | 61 ps | 600 ps |

The field trial on the Prague to Vienna route used five bidirectional amplifiers on a 498 km loop and stayed within about ±100 ps (σ 34 ps). WR channels shared the fibre with two 400G coherent data channels with no measurable change in their error rate, given about 100 GHz of guard band. Single-fibre bidirectional transmission is preferred, because it removes the fibre-pair length asymmetry, though it adds dispersion asymmetry that must be modelled.

Without amplifiers, York ran WR over a single 300 km span with endpoint amplifiers only: 4 ps time deviation and under 100 ps worst-case error up to 100 s averaging, 99.86% uptime over 20 hours, and recovery within 18 s after each drop. The asymmetry of the 300/100 km test layout was far outside the range $\alpha$ is meant to cover, so a constant skew was left uncorrected ([arXiv 2511.23254](https://arxiv.org/pdf/2511.23254)).

#### **How It Compares**
| Approach | Typical accuracy | What every hop must do | Source |
|---|---|---|---|
| NTP | Microseconds to milliseconds | Nothing special | [[Clock Synchronization]] |
| PTP, data-center profile | About ±100 ns | Transparent or boundary clocks | [[PTP in Practice]] |
| PTP telecom, Class C boundary clocks with SyncE | ±10 ns constant error per device | Boundary clocks and SyncE | [[PTP in Practice]] |
| **WR / HA profile** | Sub-ns, ps precision | SyncE, phase detection, calibrated ports, fixed roles | [OHWR](https://ohwr.org/project/white-rabbit/wikis/Synchronization) |

## ***Where It Is Now***
---
*As of November 2026, WR is the default timing network for big physics labs, a growing wide-area service in European research networks, and an option national time labs use to back up GNSS. Standards work is on calibration, and data-center adoption beyond finance is still small.*

- **CERN.** WR Timing, built on the WR Event Node (WREN), is replacing the accelerator timing system that ran on RS-485 for over 30 years ([ICALEPCS 2025](https://indico.jacow.org/event/86/contributions/10045/)). For HL-LHC, WR is planned to replace the experiments' TTC clock backbone entirely; a 2025 test campaign at Point 4 and CMS kept stable-beam phase variation under 37 ps peak to peak and fill-to-fill reproducibility within 60 ps ([CERN EP, mid-2026](https://ep-news-wp.web.cern.ch/white-rabbit-revolution-timing-distribution-hl-lhc-experiments/)).
- **GSI/FAIR.** About 76 WR switches and 533 nodes in production in 2025; all GSI machines on WR since July 2025. A fire in the UNILAC area on 5 February 2026 destroyed 18 switches and nodes on one level; around 90 switches were tentatively planned for installation in summer 2026 ([GSI, May 2026](https://wiki.gsi.de/pub/TOS/Timing/TimingSystemDocuments/2026_wrgsi_wrWorkshop_v7.pdf)).
- **Research networks and national time.** CESNET runs about 1,300 km of WR links, SUNET and Netnod about 1,100 km, SURF 11 locations under 1 ns; NORDUnet plans a 2026 proof of concept linking Nordic metrology institutes ([GÉANT](https://resources.geant.org/wp-content/uploads/2026/05/GN5-2-White-Paper_Long-Haul-WR-Time-Distribution.pdf)). Norway's proposed non-satellite national time service would offer PTP "including White Rabbit", for an estimated NOK 85 million ([RNTF, Jan 2026](https://rntfnd.org/2026/01/12/norway-to-build-non-satellite-timing-network/)). This is the terrestrial backup [[Securing Time]] describes.
- **Science beyond accelerators.** A 2026 experiment synchronized a pulsed laser over 100 km with WR, at 5.5 ps stability over half a day ([arXiv 2602.20622](https://arxiv.org/abs/2602.20622)).
- **Finance.** Safran calls WR "the gold standard for time distribution within electronic trading networks" (a vendor claim); Deutsche Börse uses it across co-location and sells timestamp services on it ([Safran](https://safran-navigation-timing.com/white-rabbit-for-finance/)).
- **Hardware.** The open WR Switch v4 (Zynq UltraScale+) roadmap targeted 1 Gb/s first and 10 Gb/s timing later; the WR Collaboration lists it, with three other products, as "pending" qualification, none yet granted ([OHWR](https://ohwr.org/project/wr-switch-hw-v4/wikis), [WR Collaboration](https://white-rabbit-collaboration-website.web.cern.ch/?p=1612)).
- **Standards.** The 1588f amendment, which "enhances support for latency and asymmetry calibration", has an expected submission of December 2029; the 1588-2019 roll-up revision was in comment resolution in May 2026 ([IEEE 1588 WG](https://sagroups.ieee.org/1588/active-projects), [[PTP in Practice#Where It Is Now|PTP in Practice]]).
- **AI data centers.** OCP's Oct 2026 draft calls the HA profile "the relevant reference point" for fabrics that need more than commodity PTP, but "not a general PTP guarantee" and worth its cost "mainly for specialized fabrics that need nanosecond-scale alignment" ([OCP](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf)). See [[GPU Cluster Infrastructure]].

## ***Trade-offs & Open Problems***
---
*WR's accuracy is paid for in control: every hop must be WR-capable, every port calibrated, and the topology kept fixed. Its open problems are what happens when that control slips: repairs, temperature, long-haul asymmetry and aging hardware.*

| Trade-off | What you gain | What you pay |
|---|---|---|
| **Layer-1 syntonization** | No drift; far fewer messages needed | Every hop must recover and forward the clock, so no ordinary switches in the path |
| **Calibration** | Sub-ns accuracy | Per device and transceiver; redo after gateware changes and fibre repairs |
| **Fixed port roles** | Calibrated tree stays as designed | Less automatic failover than a free-running [[PTP in Practice#The Best Master Clock Algorithm\|BMCA]] |
| **Single-fibre WDM** | Removes fibre-pair length asymmetry | Needs $\alpha$ per wavelength pair; dispersion asymmetry on long hauls |
| **Long-haul regeneration** | Hundreds of km | Each method adds jitter; cascaded switches add most |

Open problems:

- **Temperature.** Fibre delay changes with temperature, and the 2013 paper noted that delay changes inside nodes and switches were not yet compensated, potentially tens of picoseconds. Later work with online correction cut variation from 300 ps to 50 ps over a 50 °C range ([IBIC 2013](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf), [OHWR](https://ohwr.org/project/white-rabbit/wikis/Synchronization)). CERN's HL-LHC data still shows a two-peak phase distribution attributed to switch temperature ([CERN EP](https://ep-news-wp.web.cern.ch/white-rabbit-revolution-timing-distribution-hl-lhc-experiments/)).
- **Calibration that survives change.** Uncalibrated long-haul trials normalise the offset by measuring a loop, and GÉANT recommends planning to recalibrate after fibre repairs ([GÉANT](https://resources.geant.org/wp-content/uploads/2026/05/GN5-2-White-Paper_Long-Haul-WR-Time-Distribution.pdf)). Making calibration portable and standard is exactly 1588f's scope.
- **Asymmetry beyond the model.** At 300 km with unequal arms, the asymmetry was almost two orders of magnitude beyond what $\alpha$ supports ([arXiv 2511.23254](https://arxiv.org/pdf/2511.23254)).
- **Quiet hardware failures.** GSI has had 30 switch fan failures since 2016, with fan speed unmonitored and a single failed fan often missed by temperature monitoring: a textbook [[Gray and Fail-Slow Failures|gray failure]] ([GSI](https://wiki.gsi.de/pub/TOS/Timing/TimingSystemDocuments/2026_wrgsi_wrWorkshop_v7.pdf)).
- **Trusting the source.** WR distributes time precisely, but the grandmaster's time still comes from GNSS or a national lab; spoofing at the root is a [[Securing Time]] problem, and the HA profile adds no authentication of its own.
- **Does a distributed system need it?** Clock-bound protocols such as [[Clock-Assisted Consensus]] and [[Time and Clocks|TrueTime-style]] commit wait gain from tighter bounds, but most data-center systems are already limited by the host side (PHC to system clock, [[Time in Virtual Machines|VM time]]) rather than the network. OCP's view is that sub-ns is not a general requirement.

## ***Resources***
---
*Start with the 2013 overview, then the calibration procedure if you want the equations; the GÉANT paper is the best current guide to wide-area deployment.*

- [The White Rabbit Project (IBIC 2013)](https://proceedings.jacow.org/IBIC2013/papers/thbl2.pdf): Serrano, Cattin, Gousiou, van der Bij, Włostowski, Daniluk, Lipinski. The clearest overview of syntonization, phase tracking and results.
- [White Rabbit: Synchronization](https://ohwr.org/project/white-rabbit/wikis/Synchronization): OHWR, the three mechanisms and measured performance.
- [White Rabbit Calibration Procedure v1.1](https://white-rabbit.web.cern.ch/documents/WR_Calibration-v1.1-20151109.pdf): CERN, Nov 2015. The link delay model, $\alpha$ and uncertainty budgets.
- [White Rabbit devices calibration](https://ohwr.org/project/white-rabbit/wikis/Calibration): OHWR, delay model summary and default values.
- [White Rabbit in IEEE 1588-2019](https://ohwr.org/project/wr-std/wikis/wrin1588): OHWR, how WR maps onto the High Accuracy profile.
- [Precise Network Time Monitoring (IEEE Access 2021)](https://core.ac.uk/download/401696472.pdf): Girela-López, Ros, Díaz. DDMTD parameters in WR and picosecond packet timestamping for fintech.
- [Digital femtosecond time difference circuit for CERN's timing system (LCS 2011)](https://www.ee.ucl.ac.uk/lcs/previous/LCS2011/LCS1136.pdf): Moreira and Darwazeh, UCL. The helper-clock and beat-frequency equations.
- [Best Practices for WR in Long-Haul DWDM NREN Networks](https://resources.geant.org/wp-content/uploads/2026/05/GN5-2-White-Paper_Long-Haul-WR-Time-Distribution.pdf): GÉANT GN5-2, May 2026.
- [Unrepeated WR over a 300 km fibre](https://arxiv.org/pdf/2511.23254): Amies-King, Lucamarini (York), Dec 2025.
- [Laser synchronisation over 100 km](https://arxiv.org/abs/2602.20622): Renaux et al., 2026.
- [White Rabbit for HL-LHC experiments](https://ep-news-wp.web.cern.ch/white-rabbit-revolution-timing-distribution-hl-lhc-experiments/): CERN EP newsletter, 2026.
- [White Rabbit Timing at CERN (ICALEPCS 2025)](https://indico.jacow.org/event/86/contributions/10045/): Moscardi et al.
- [White Rabbit at GSI, 2026 workshop slides](https://wiki.gsi.de/pub/TOS/Timing/TimingSystemDocuments/2026_wrgsi_wrWorkshop_v7.pdf): GSI, May 2026, operations experience.
- [WR Switch hardware v4](https://ohwr.org/project/wr-switch-hw-v4/wikis) and [WR Collaboration qualified devices](https://white-rabbit-collaboration-website.web.cern.ch/?p=1612).
- [IEEE 1588 active projects](https://sagroups.ieee.org/1588/active-projects): 1588f and the roll-up revision.
- [Deutsche Börse deploys WR](https://safran-navigation-timing.com/deutsche-borse-deploys-white-rabbit-solution/) and [WR for finance](https://safran-navigation-timing.com/white-rabbit-for-finance/): Safran (vendor).
- [Norway to build non-satellite timing network](https://rntfnd.org/2026/01/12/norway-to-build-non-satellite-timing-network/): RNTF, Jan 2026.
- [Time Synchronization in AI Distributed Infrastructure, v0.9.1](https://www.opencompute.org/wp-content/uploads/2026/10/White-Paper-Time-Synchronization-in-AI-Distributed-Infrastructure-v0.9.1.pdf): OCP, Oct 2026 draft.
- [White Rabbit Project](https://en.wikipedia.org/wiki/White_Rabbit_Project): Wikipedia, adoption list (some entries marked citation needed).

## Related Notes

- [[Clock Synchronization]] — The overview: offset, delay, error bounds, NTP, Huygens and cloud time services.
- [[PTP in Practice]] — Profiles, BMCA, transparent and boundary clocks, holdover and the Linux daemons; WR is the High Accuracy profile there.
- [[Securing Time]] — GNSS jamming and spoofing; WR over fibre is one of the terrestrial backups.
- [[Time in Virtual Machines]] — Where host-side error usually dominates long before the network does.
- [[Time and Clocks]] — What systems do with a tight clock bound: HLC, TrueTime, commit wait.
- [[Clock-Assisted Consensus]] — Protocols whose fast paths depend on sub-µs clocks.
- [[Gray and Fail-Slow Failures]] — Failed fans and drifting oscillators that monitoring misses.
- [[GPU Cluster Infrastructure]] — Where AI-cluster time sync is being designed, and why sub-ns is rarely asked for.
