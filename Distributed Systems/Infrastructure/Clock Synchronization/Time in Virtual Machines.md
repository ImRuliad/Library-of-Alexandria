---
tags:
  - distributed-systems
  - infrastructure
  - clock-synchronization
  - virtualization
  - time-and-clocks
status: complete
sources:
  - https://docs.kernel.org/7.1/virt/kvm/x86/timekeeping.html
  - https://docs.kernel.org/6.19/virt/kvm/x86/msr.html
  - https://uapi-group.org/specifications/specs/vmclock/
  - https://tangled.org/tjh.dev/kernel/commit/20503272422693d793b84f88bf23fe4e955d3a33
  - https://cateee.net/lkddb/web-lkddb/PTP_1588_CLOCK_VMCLOCK.html
  - https://lkml.iu.edu/2511.3/06832.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2602.0/02293.html
  - https://lwn.net/Articles/1072754/
  - https://lkml.indiana.edu/2605.2/08445.html
  - https://lkml.iu.edu/2607.3/08309.html
  - https://lkml.iu.edu/2607.3/09124.html
  - https://lkml.iu.edu/2607.0/07530.html
  - https://lkml.rescloud.iu.edu/2503.2/06340.html
  - https://lkml.indiana.edu/1701.2/04438.html
  - https://qemu.googlesource.com/qemu/+/3634039b93cc51816263e0cb5ba32e1b61142d5d
  - https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/CHANGELOG.md
  - https://newreleases.io/project/github/firecracker-microvm/firecracker/release/v1.15.0
  - https://www.prisma.io/blog/prisma-compute-time-synchronization
  - https://learn.microsoft.com/en-us/azure/virtual-machines/linux/time-sync
  - https://docs.cloud.google.com/compute/docs/instances/time-synchronization/configure-time-sync
  - https://aws.amazon.com/blogs/compute/its-about-time-microsecond-accurate-clocks-on-amazon-ec2-instances
  - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/set-time.md
  - https://github.com/aws/clock-bound
  - https://heap.io/blog/engineering/clocksource-aws-ec2-vdso
  - https://queue.acm.org/detail.cfm?id=1773943
  - https://phoronix.com/news/Linux-6.18-KVM
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Layers Between Oscillator and App|The Layers Between Oscillator and App]]
    - [[#Feedback vs Feed-Forward|Feedback vs Feed-Forward]]
    - [[#Five Things That Happen to a VM's Clock|Five Things That Happen to a VM's Clock]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The TSC, Offset and Scaling|The TSC, Offset and Scaling]]
    - [[#kvmclock: the Paravirtual Clock Page|kvmclock: the Paravirtual Clock Page]]
    - [[#Steal Time|Steal Time]]
    - [[#Host Time as a Guest PHC: ptp_kvm and Hyper-V|Host Time as a Guest PHC: ptp_kvm and Hyper-V]]
    - [[#VMClock|VMClock]]
    - [[#Live Migration, Step by Step|Live Migration, Step by Step]]
    - [[#Snapshots and Clones|Snapshots and Clones]]
    - [[#What It Means for Leases and Commit Wait|What It Means for Leases and Commit Wait]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most distributed systems run in virtual machines, and a VM's clock is a copy of the host's clock passed through a hypervisor that can pause, move or clone the machine without asking. This note covers how that copy is made, the events that break it, and the new mechanisms (VMClock, feed-forward discipline) that let a guest keep a trustworthy clock and error bound.*

- **A guest doesn't own its clock.** It reads a hardware counter (the x86 **TSC** or the Arm virtual counter) that the hypervisor can offset and scale, and converts it to nanoseconds with parameters the hypervisor publishes in a shared page (**kvmclock** on KVM) ([KVM MSRs](https://docs.kernel.org/6.19/virt/kvm/x86/msr.html)).
- **The dangerous events are hypervisor events.** Pauses (Azure host maintenance can pause a VM for up to 30 seconds, [Microsoft](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/time-sync)), live migration to a host whose counter runs at a different rate and offset, and snapshot restore, which can start many VMs from one saved clock state.
- **The classic fix is the guest's own NTP daemon.** That works between events but is a feedback loop: after a migration its learned frequency is wrong and its error estimate is a lie until it re-converges.
- **Clouds now hand the guest the host's clock.** Azure exposes `/dev/ptp_hyperv`, Google `ptp_kvm` on C3/C4-class VMs ("designed to achieve accuracy within 1 ms"), AWS a Nitro PTP hardware clock with an error bound typically under 40 µs ([Microsoft](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/time-sync), [Google](https://docs.cloud.google.com/compute/docs/instances/time-synchronization/configure-time-sync), [AWS](https://aws.amazon.com/blogs/compute/its-about-time-microsecond-accurate-clocks-on-amazon-ec2-instances)).
- **VMClock is the new piece.** A shared page in which the hypervisor publishes time as a linear function of the counter, with error bounds, a clock status, a **disruption marker** that changes on live migration, and (since early 2026) a **VM generation counter** that changes on snapshot restore or cloning ([UAPI spec](https://uapi-group.org/specifications/specs/vmclock/)).
- **Where it is now (Nov 2026):** Linux's `ptp_vmclock` driver reads it; ClockBound uses it; Firecracker 1.15 and QEMU expose it, so far mainly for the disruption and generation signals; an RFC series (v3, May 2026) would lock the guest kernel's clock directly to it with no NTP daemon; and a 36-patch "Cleaning up the KVM clock mess" series (v7, July 2026) is fixing kvmclock drift and migration precision ([LKML](https://lkml.indiana.edu/2605.2/08445.html), [LKML](https://lkml.iu.edu/2607.3/08309.html)).

## ***The Problem***
---
*Clock-based protocols assume the clock and its error bound are honest. In a VM, the hypervisor can change the clock underneath the guest at any moment, and unless the guest is told, it keeps reporting a tight bound it no longer has.*

The [[Clock Synchronization]] overview builds a clock error bound $\varepsilon$ and hands it to systems such as [[Distributed Transactions|commit wait]], [[Leases and Fencing|leases]] and [[Clock-Assisted Consensus]]. Each of these is safe only if the true time really lies within the bound. Virtualization attacks that assumption in four ways:

| What the hypervisor does | What the guest sees | Why it breaks a bound |
|---|---|---|
| **Deschedules a vCPU** (noisy neighbor, overcommit) | A gap in execution; timers fire late. | Time keeps flowing but the guest's view of "now" is stale for that gap. Legacy guests that counted timer interrupts fall behind ([KVM timekeeping](https://docs.kernel.org/7.1/virt/kvm/x86/timekeeping.html)). |
| **Pauses the whole VM** (host maintenance, snapshot) | Nothing at all, then a jump. | Azure's example: a VM paused for 28 s at 10:00:00 AM "would still show 10:00:00 AM, which would be 28 seconds off" until corrected ([Microsoft](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/time-sync)). |
| **Live-migrates** the VM | The counter's rate and absolute value may change. | "The frequency of the hardware counter may be different" on the new host, so everything the guest's NTP daemon learned is invalid, and the counter may step by however much the two hosts' clocks disagree ([vmclock commit](https://tangled.org/tjh.dev/kernel/commit/20503272422693d793b84f88bf23fe4e955d3a33)). |
| **Restores a snapshot** (possibly many times) | The clock resumes from the saved moment; several VMs share one past. | The guest wakes believing it is still the time of the snapshot, and copies share random seeds and IDs ([[MicroVMs and Sandboxing]]). |

The VMClock spec states the stakes plainly: after a migration a guest's clock "should be considered inaccurate until it has been resynchronised from scratch," and failing to do so "can lead to data corruption" where databases depend on timestamps ([UAPI spec](https://uapi-group.org/specifications/specs/vmclock/)).

## ***Foundations***
---
*Three ideas carry the rest of the note: the stack of layers a timestamp passes through inside a VM, the difference between steering a clock and computing time from a raw counter, and the short list of events that disturb a guest clock.*

#### **The Layers Between Oscillator and App**
```mermaid
flowchart TB
    OSC["Host oscillator<br/>(drives the TSC / Arm counter)"] --> HW["Hardware counter<br/>read by the guest directly"]
    HYP["Hypervisor<br/>sets TSC offset and scale,<br/>publishes conversion page"] -.-> HW
    HW --> PV["Paravirtual clock page<br/>(kvmclock, Hyper-V TSC page, VMClock)"]
    PV --> CS["Guest kernel clocksource<br/>(kvm-clock or tsc)"]
    PHC["Guest PHC device<br/>(ptp_kvm, ptp_hyperv, ptp_vmclock)"] --> D["chrony / ClockBound"]
    D -->|"steers"| TK["Guest timekeeping<br/>(CLOCK_REALTIME, CLOCK_MONOTONIC)"]
    CS --> TK
    TK --> V["vDSO clock_gettime()<br/>no syscall"] --> APP["Application"]
    HYP -.-> PHC
```

- The **hardware counter** keeps ticking even while the guest isn't running. The guest reads it with an unprivileged instruction, so reading the clock costs no exit to the hypervisor.
- The **hypervisor** controls how that counter appears (an offset and, on newer CPUs, a scale factor) and publishes how to turn ticks into nanoseconds.
- The **guest kernel** picks a clocksource and runs timekeeping. If the clocksource can be read in user space, `clock_gettime()` runs in the **vDSO** without a system call ([[System Calls and the User-Kernel Boundary]]). If it can't, every timestamp is a syscall: Heap found the `xen` clocksource on older EC2 kernels forced this and estimated timing calls were eating about 16% of a Postgres host's CPU, fixed by switching to `tsc` ([Heap, Sep 2019](https://heap.io/blog/engineering/clocksource-aws-ec2-vdso)).
- A **PHC device** in the guest is how a sync daemon gets the host's view of real time without a network round trip, then steers the guest clock to it.

#### **Feedback vs Feed-Forward**
Ridoux and Veitch drew this distinction for network sync in 2010, and it is exactly the choice a guest faces ([ACM Queue, 2010](https://queue.acm.org/detail.cfm?id=1773943)):

| | **Feedback** (NTP-style) | **Feed-forward** |
|---|---|---|
| How time is produced | The clock is steered (sped up or slowed down) based on measurements taken with the clock itself. | Raw counter readings are kept; time is computed as a function of the counter and estimated parameters. |
| State | The correction lives inside the clock; past corrections affect future measurements. | Parameters can be replaced at once without a transient. |
| After a sudden change | The loop has to re-converge, and classic PLL/FLL loops "cannot be guaranteed" to stay locked. | Swap in new parameters and the next reading is right. |

Their RADclock argument was about noisy networks. In a VM the hypervisor already knows the right parameters, so feed-forward becomes natural: the host publishes $T = T_1 + P\,(C - C_1)$ and the guest just evaluates it. That is the design of kvmclock's page and, more fully, of VMClock.

#### **Five Things That Happen to a VM's Clock**
1. **Steal:** the vCPU isn't scheduled for a while. Time is correct afterwards, but work and timers were delayed.
2. **Pause:** the whole VM stops; the guest's wall clock is behind by the pause length until something corrects it.
3. **Frequency change:** after migration, the counter may tick at a different rate.
4. **Step:** after migration or restore, the counter's absolute value and the host's notion of real time may jump.
5. **Fork:** a snapshot is restored more than once, and several VMs share one history.

Every mechanism below exists to make one of these visible to the guest or to hide it correctly.

## ***How We Got Here***
---
*Guest timekeeping went from counting timer interrupts, to paravirtual pages that describe the counter, to devices that hand the guest the host's real-time clock with an error bound and a warning when it is disturbed.*

```mermaid
timeline
    title Time inside virtual machines
    2005 : Live migration of VMs (Xen, NSDI)
    2010 : Feed-forward clock sync argued (Ridoux and Veitch)
    2017 : ptp_kvm posted, host time as a guest PHC
    2019 : vDSO-less clocksources shown to cost real CPU (Heap)
    2023 : EC2 exposes a Nitro PTP hardware clock
    2024 : VMClock device driver merged (Oct)
    2025 : QEMU vmclock device (Jan), pvclock drift after migration reported (Mar)
    2026 : VM generation counter applied (Feb), feed-forward RFC (May), KVM clock cleanup v7 (Jul)
```

- **Interrupt counting.** Early guests kept time by counting periodic PIT or RTC interrupts. A host that can't deliver every interrupt makes the guest fall behind, and the kernel's own documentation calls lost-tick compensation "extremely error prone" ([KVM timekeeping](https://docs.kernel.org/7.1/virt/kvm/x86/timekeeping.html)).
- **Paravirtual clocks.** kvmclock (and the Xen and Hyper-V equivalents) "simply" store multipliers and offsets against the TSC so the guest can convert ticks to nanoseconds itself ([KVM timekeeping](https://docs.kernel.org/7.1/virt/kvm/x86/timekeeping.html)).
- **Live migration** (Clark et al., NSDI 2005) made the counter's rate and offset change under a running guest; see [[Virtualization and Hypervisors#Live Migration|Virtualization and Hypervisors]].
- **Host time as a PHC.** Marcelo Tosatti's 2017 `ptp_kvm` driver let chrony read host wall-clock time paired with a TSC value through a hypercall; the sample in its commit shows a last offset of +162 ns with ±11 ns uncertainty ([LKML, Jan 2017](https://lkml.indiana.edu/1701.2/04438.html)). Hyper-V gained the same idea as a `hyperv` PTP clock ([Microsoft](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/time-sync)).
- **Cloud PHCs with bounds.** In November 2023 AWS exposed a PTP hardware clock on Nitro instances through the ENA driver, with an error bound typically under 40 µs versus under 100 µs over NTP ([AWS, Nov 2023](https://aws.amazon.com/blogs/compute/its-about-time-microsecond-accurate-clocks-on-amazon-ec2-instances)).
- **VMClock.** David Woodhouse's driver for the `AMZNC10C` device was committed on 9 October 2024 to "address the problem of live migration with precision clocks" ([commit](https://tangled.org/tjh.dev/kernel/commit/20503272422693d793b84f88bf23fe4e955d3a33)). QEMU added a vmclock device in January 2025 that, in its first phase, "merely advertises a 'disruption_marker'" ([QEMU commit](https://qemu.googlesource.com/qemu/+/3634039b93cc51816263e0cb5ba32e1b61142d5d)).

## ***How It Works***
---
*Each layer is covered bottom-up: the counter, the paravirtual page that converts it, steal-time accounting, PHC devices that carry host time, VMClock, and then the events (migration, snapshots) and what they mean for clock-dependent protocols.*

#### **The TSC, Offset and Scaling**
The x86 **Time Stamp Counter** counts at a fixed rate on modern CPUs and is read by `RDTSC` without a VM exit. Hardware virtualization adds two controls:

- **TSC offset:** VMX and SVM let "the guest visible TSC [be] offset by a constant" ([KVM timekeeping](https://docs.kernel.org/7.1/virt/kvm/x86/timekeeping.html)). Guest TSC = host TSC + offset. On migration, the hypervisor picks a new offset so the guest's TSC continues from where it was.
- **TSC scaling:** guest TSC = host TSC × ratio + offset. With it, a guest moved to a host with a different TSC frequency still sees its original frequency. KVM's own migration documentation was described in July 2026 as "woefully inadequate" because it ignored scaling, and a new `KVM_VCPU_TSC_SCALE` attribute exposes the ratio to the VMM ([LKML, Jul 2026](https://lkml.iu.edu/2607.0/07530.html)).

Without scaling, a passthrough TSC on a faster destination makes guest time run fast; a slower one is easier because it can be caught up ([KVM timekeeping](https://docs.kernel.org/7.1/virt/kvm/x86/timekeeping.html)). Even with scaling, the ratio is a ratio of *nominal* frequencies: two oscillators labelled 2.5 GHz differ by parts per million, so precise time still needs the destination's measured rate.

#### **kvmclock: the Paravirtual Clock Page**
The guest writes a guest-physical address to `MSR_KVM_SYSTEM_TIME_NEW`; KVM fills a per-vCPU `pvclock_vcpu_time_info` structure there ([KVM MSRs](https://docs.kernel.org/6.19/virt/kvm/x86/msr.html)):

| Field | Meaning |
|---|---|
| `version` | Sequence counter; read it before and after, and retry unless both are equal and even. |
| `tsc_timestamp` | The TSC value when the page was last updated. |
| `system_time` | Host monotonic time (including sleep) at that moment, in ns. |
| `tsc_to_system_mul`, `tsc_shift` | Fixed-point factor converting TSC ticks to ns. |
| `flags` | Bit 0: readings across CPUs are guaranteed monotonic (the "stable" bit). |

The guest computes:

$$
t_{ns} = \text{system\_time} + \Big(\big((\text{TSC} - \text{tsc\_timestamp}) \ll \text{tsc\_shift}\big) \times \text{tsc\_to\_system\_mul}\Big) \gg 32
$$

**In plain words:** take the ticks since the host last wrote the page, convert them to nanoseconds with the host's factor, and add them to the host's time at that moment. Negative shifts mean shift right. Wall-clock time is the boot-time wall clock from `MSR_KVM_WALL_CLOCK_NEW` plus this value ([KVM MSRs](https://docs.kernel.org/6.19/virt/kvm/x86/msr.html)).

**Worked example.** TSC at 2.5 GHz, so 0.4 ns per tick. With `tsc_shift = 0`, `tsc_to_system_mul` $= 0.4 \times 2^{32} \approx 1{,}717{,}986{,}918$. The page says `system_time` = 10,000,000,000 ns at `tsc_timestamp` = 100,000,000. The guest reads TSC = 105,000,000: delta 5,000,000 ticks, times 1,717,986,918, shifted right 32 ≈ 2,000,000 ns. Result: 10.002 s since boot.

This is feed-forward in miniature, and its weakness is visible: the page describes the host's *monotonic* clock, not real time, and it gives no error bound. Precision bugs live in how the host recomputes the page. A 2025 report showed a guest's kvmclock diverging from its TSC-derived time by about 93 µs over 2 hours after the host re-snapshotted its reference, and more than 2 seconds after a migration of a guest up 30 days ([LKML, Mar 2025](https://lkml.rescloud.iu.edu/2503.2/06340.html)). The July 2026 cleanup series names the causes: the host computed kvmclock "from the *host* TSC without applying guest TSC scaling," and "gratuitous" master-clock updates re-snapshotted the reference and made the guest clock jump ([LKML, Jul 2026](https://lkml.iu.edu/2607.3/08309.html)).

#### **Steal Time**
Steal time answers "how long was this vCPU runnable but not running?" The guest registers a page with `MSR_KVM_STEAL_TIME`; KVM writes `steal`, "the amount of time in which this vCPU did not run, in nanoseconds," excluding time the vCPU was idle, plus a `preempted` flag ([KVM MSRs](https://docs.kernel.org/6.19/virt/kvm/x86/msr.html)). Linux shows it as the `st` column in `top` and `vmstat`.

Steal doesn't make the clock wrong; it makes the *guest's work* late. For distributed systems it matters in three places:

- **Timeouts and heartbeats.** A leader's heartbeat thread that was stolen for 500 ms looks, to followers, like a 500 ms partition. This is the partially synchronous model's "occasionally arbitrarily slow" in practice ([[Failure Models]]).
- **Tail latency.** Steal is one source of the stragglers in [[Tail Latency and Hedging]], and of the fail-slow symptoms in [[Gray and Fail-Slow Failures]].
- **Capacity.** Steal is the guest-visible cost of host overcommit ([[Overcommit and Vertical Autoscaling]]); the scheduler side is in [[CPU Scheduling]].

#### **Host Time as a Guest PHC: ptp_kvm and Hyper-V**
A PHC device inside the guest lets a daemon compare the guest clock with the host's real-time clock, with no network involved:

- **`ptp_kvm`** issues a `KVM_HC_CLOCK_PAIRING` hypercall that returns host wall-clock time paired with a TSC reading; the driver turns it into a cross-timestamp for chrony, configured as `refclock PHC /dev/ptpX poll 3 dpoll -2 offset 0` ([LKML, Jan 2017](https://lkml.indiana.edu/1701.2/04438.html)). Google's "accurate time" configuration uses chrony and `ptp_kvm` on C3, C4, C3D and C4D machines, "designed to achieve accuracy within 1 ms" ([Google](https://docs.cloud.google.com/compute/docs/instances/time-synchronization/configure-time-sync)).
- **Hyper-V** creates a PTP clock whose `clock_name` is `hyperv`; Azure images add a `/dev/ptp_hyperv` symlink because Mellanox NICs also create PTP devices, and chrony should always use the symlink. Azure's sample config is `refclock PHC /dev/ptp_hyperv poll 3 dpoll -2 offset 0 stratum 2` plus `makestep 1.0 -1` so a large post-pause error is stepped, not slewed ([Microsoft](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/time-sync)).
- **AWS Nitro** exposes a real PTP hardware clock through the ENA driver (2.10.0 or later), with the error bound in sysfs ([AWS](https://aws.amazon.com/blogs/compute/its-about-time-microsecond-accurate-clocks-on-amazon-ec2-instances)). Unlike AWS's NTP service, the PHC does not smear leap seconds ([AWS docs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/set-time.md)), so mixing the two around a leap second is discouraged.

All three are still **feedback**: chrony measures an offset and steers. They remove network asymmetry but not the re-convergence after a migration, and the guest still has to be told when its learned frequency is stale.

#### **VMClock**
VMClock is a read-only shared-memory structure the hypervisor keeps up to date. It is discovered via ACPI (hardware ID `AMZNC10C`) or device tree (`amazon,vmclock`) ([UAPI spec](https://uapi-group.org/specifications/specs/vmclock/)).

| Field group | What it carries |
|---|---|
| `seq_count` | Seqlock: odd while the host writes. |
| `disruption_marker` | Changes when the counter may have been disrupted, typically by live migration. |
| `flags` | Includes `DISRUPTION_SOON` (about a day ahead), `DISRUPTION_IMMINENT` (about an hour ahead), TAI offset valid, error fields valid, generation counter present, notification present. |
| `clock_status` | `UNKNOWN`, `INITIALIZING`, `SYNCHRONIZED`, `FREERUNNING` (lost sync, parameters still usable) or `UNRELIABLE`. |
| `counter_id` | Arm virtual counter, x86 TSC, or none. |
| `time_type` | TAI recommended; UTC discouraged because of leap seconds; never smeared. |
| `counter_value`, `counter_period_*`, `time_sec`, `time_frac_sec` | The line: reference counter $C_1$, period $P$, reference time $T_1$ (fractions in units of $2^{-64}$ s). |
| `time_maxerror_nanosec`, `counter_period_maxerror_rate_*` | Error bounds on $T_1$ and on $P$. |
| `vm_generation_counter` | Changes on snapshot restore, cloning, import or failover; not on pause, reboot, host upgrade or live migration. |

Reading it follows the seqlock pattern: wait for an even `seq_count`, read the counter, compute, re-read `seq_count`, retry if it changed. The time and its bound are:

$$
T(C) = T_1 + P\,(C - C_1), \qquad \varepsilon(C) = T_{maxerr} + P_{maxerr}\,(C - C_1)
$$

**In plain words:** time is a straight line through the host's last reference point, and the uncertainty is the reference point's error plus how wrong the slope could be, multiplied by how far you've travelled along it. The spec promises later updates never contradict an earlier range for the same counter value ([UAPI spec](https://uapi-group.org/specifications/specs/vmclock/)).

**Worked example.** A TSC at 2.5 GHz ($P$ = 0.4 ns). The host published $T_1$ = 1,000,000,000.000000 s TAI at $C_1$ = 0, with $T_{maxerr}$ = 2 µs and a period error rate of 1 ppm. The guest reads $C$ = 2,500,000,000 (one second later): $T$ = 1,000,000,001.000000 s, $\varepsilon$ = 2 µs + 1 s × 1 ppm = 3 µs. ClockBound would publish `[…000.999997, …001.000003]`. Ten seconds after the reference, without a host update, $\varepsilon$ would be 12 µs.

Two things set VMClock apart from a PHC:

- **It is feed-forward.** There is nothing to converge: a new host writes a new line and the next read is right.
- **It says when not to trust it.** A changed `disruption_marker` means discard anything the guest learned itself; `clock_status` says whether the host itself is synchronized; the advance-warning flags let an application drain or hand off leadership before a planned migration.

Linux's `ptp_vmclock` driver exports VMClock as a PTP clock for chrony and `phc2sys`; its Kconfig help says that, "unlike the KVM virtual PTP clock, the VMCLOCK device offers support for reliable timekeeping even across live migration" ([LKDDB](https://cateee.net/lkddb/web-lkddb/PTP_1588_CLOCK_VMCLOCK.html)). ClockBound lists VMClock alongside NTP and PHC as a reference source ([ClockBound](https://github.com/aws/clock-bound)).

#### **Live Migration, Step by Step**
```mermaid
sequenceDiagram
    participant A as Source host A
    participant G as Guest (DB replica)
    participant B as Destination host B
    A->>G: VMClock flags: DISRUPTION_IMMINENT
    Note over G: optional: hand off leases,<br/>stop serving clock-bound reads
    A->>B: pre-copy memory while guest runs
    A->>A: pause guest (blackout)
    A->>B: final dirty pages + vCPU state + TSC
    B->>B: set TSC offset (and scale) so guest TSC continues
    B->>G: resume; new line (T1, C1, P), new disruption_marker
    Note over G: marker changed: drop own NTP<br/>frequency and offset, use B's line
    G->>G: error bound comes from B's T_maxerr
```

Without VMClock, the guest would resume with kvmclock continuing smoothly (if the VMM migrated it precisely) but with real time off by whatever the two hosts disagree, and with chrony believing its old frequency estimate. With VMClock the jump is still there (host B's clock is what it is) but the guest knows, and its reported bound reflects host B's error rather than a stale tight number.

#### **Snapshots and Clones**
Restore is a bigger step than migration: the guest has been frozen for an unknown time and may now exist many times.

- **Clock.** Firecracker 1.16 fixed a bug where the monotonic clock jumped on restore by the wall time elapsed since the snapshot ([Firecracker changelog](https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/CHANGELOG.md)); a still-unreleased fix addresses guests on the `tsc` clocksource seeing time go backwards when a task moves between vCPUs. Setting `clock_realtime: true` at restore advances the guest's wall clock ([Prisma, Jun 2026](https://www.prisma.io/blog/prisma-compute-time-synchronization)).
- **Uniqueness.** The VMClock `vm_generation_counter` lets a guest tell a clone from a migration, so it can regenerate UUIDs, reset connections and reseed entropy. The series adding it (with an ACPI notification so user space can `poll()` for changes instead of spinning) was applied to net-next on 2 February 2026 ([LKML](https://lkml.iu.edu/2511.3/06832.html), [LKML](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/02293.html)). See also VMGenID in [[MicroVMs and Sandboxing]].
- **Long-running microVMs drift too.** Prisma measured an always-awake Firecracker guest drifting about 13.75 ms an hour (3.82 ppm) because its realtime "rides along on a frozen offset" and nothing disciplines it; they step the clock from `ptp_kvm` at launch instead of running an NTP daemon ([Prisma, Jun 2026](https://www.prisma.io/blog/prisma-compute-time-synchronization)).

#### **What It Means for Leases and Commit Wait**
**Worked example: a lease across a migration.** A three-replica database runs in three VMs, R1 to R3. R1 holds a 2 s leader lease from its own clock, with an assumed clock error of ±10 µs from chrony, and stops serving at expiry minus 10 µs ([[Leases and Fencing]]).

1. At $t$ = 1.5 s into the lease, R1 is live-migrated. The blackout is 200 ms.
2. Host B's clock is 50 µs behind host A's. R1's guest clock, continuing via kvmclock, is now 50 µs slow, but chrony still reports ±10 µs.
3. R1 believes its lease runs until true time + 50 µs − 10 µs, so it serves reads for up to 40 µs after the lease really expired.
4. R2 waited out the lease with its own correct clock and was elected at expiry. For 40 µs two replicas serve reads: stale reads are possible.

With VMClock, step 2 changes: the disruption marker flips, ClockBound marks the clock unsynchronized or widens the bound to host B's $T_{maxerr}$, and R1's lease check fails safe. Google takes the blunt route for self-managed Spanner Omni and forbids live migration because it can break the TrueTime bound ([[Clock Synchronization#Where It Is Now|Clock Synchronization]]).

The same reasoning applies to commit wait in [[Distributed Transactions]] and HLC-based uncertainty windows in [[Time and Clocks]]: the bound must come from the hypervisor's knowledge, not from the guest's memory.

## ***Where It Is Now***
---
*As of November 2026, the pieces for honest time in VMs exist across the stack: a spec, a guest driver, hypervisor support in QEMU and Firecracker, and cloud PHCs. What's still in progress is the kernel locking itself to the host clock and KVM's own clock code becoming precise across migration.*

- **VMClock spec and driver.** The spec is published by the UAPI group as UAPI.13 with the generation counter and notification fields ([UAPI spec](https://uapi-group.org/specifications/specs/vmclock/)). The guest driver is `ptp_vmclock`, enabled by default whenever the KVM PTP clock is ([LKDDB](https://cateee.net/lkddb/web-lkddb/PTP_1588_CLOCK_VMCLOCK.html)).
- **Hypervisors.** Firecracker 1.15 added VMClock, with snapshot-safety features but not yet clock information to sync guests ([newreleases](https://newreleases.io/project/github/firecracker-microvm/firecracker/release/v1.15.0)); QEMU's device began with the disruption marker only ([QEMU](https://qemu.googlesource.com/qemu/+/3634039b93cc51816263e0cb5ba32e1b61142d5d)). So in open-source hypervisors VMClock is today mainly a "something happened" signal; a full host-time line is what the kernel work below adds.
- **Feed-forward in the guest kernel (RFC).** Woodhouse's series adds `timekeeping_set_reference()` so the guest's tick can "clamp directly to the vmclock reference," and `/dev/vmclock_host` so a VMM can export the host's NTP-disciplined time as a vmclock page. v1 (13 May 2026) reported convergence in about 60 s and ±500 ns; v3 (20 May 2026) reports convergence "within seconds" and single-digit-nanosecond tracking in QEMU passthrough tests, and fixes drift bugs in core timekeeping on the way ([LWN](https://lwn.net/Articles/1072754/), [LKML](https://lkml.indiana.edu/2605.2/08445.html)).
- **KVM clock cleanup.** "Cleaning up the KVM clock mess" (36 patches, v7 on 28 July 2026, Woodhouse and Jack Allister) fixes kvmclock precision under TSC scaling, removes jumps from needless master-clock updates, and adds `KVM_[GS]ET_CLOCK_GUEST` to migrate the exact TSC-to-kvmclock relationship. KVM maintainer Sean Christopherson aimed to get the cleanups and tests into Linux 7.3, with the rest likely to take longer ([LKML](https://lkml.iu.edu/2607.3/08309.html), [LKML](https://lkml.iu.edu/2607.3/09124.html)).
- **Clouds.** AWS: Nitro PHC with bound typically under 40 µs, ClockBound with VMClock support ([AWS](https://aws.amazon.com/blogs/compute/its-about-time-microsecond-accurate-clocks-on-amazon-ec2-instances), [ClockBound](https://github.com/aws/clock-bound)). Azure: host time via `/dev/ptp_hyperv` and corrections after pauses of up to 30 s ([Microsoft](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/time-sync)). Google: `ptp_kvm` "accurate time" within 1 ms on C3/C4-family VMs ([Google](https://docs.cloud.google.com/compute/docs/instances/time-synchronization/configure-time-sync)).
- **Confidential VMs.** Here the host is untrusted, so the question flips: can the guest trust the host's clock at all? AMD SEV-SNP **Secure TSC** (Linux 6.18 KVM) keeps the untrusted host from tampering with the guest's TSC frequency ([Phoronix](https://phoronix.com/news/Linux-6.18-KVM)); see [[Confidential Computing]]. A host-written VMClock page is, by design, host-controlled, so its role in confidential guests is an open question; trusted time sources are covered in [[Securing Time]].

## ***Trade-offs & Open Problems***
---
*Trusting the hypervisor's clock gives better time and honest bounds, but it concentrates trust in the host and still depends on the host being synchronized itself. Several pieces are new and only partly deployed.*

| Approach | Gets right | Costs or gaps |
|---|---|---|
| Guest NTP over the network | Independent of the host; works anywhere | Network asymmetry; re-converges slowly after migration; bound is stale after a disruption |
| chrony + host PHC (`ptp_kvm`, `ptp_hyperv`, Nitro PHC) | No network asymmetry; µs-level | Still feedback; still needs to learn of migrations; depends on host sync |
| VMClock (feed-forward) | Instant correctness after migration; explicit status and bound | Trusts the host; open-source hypervisors don't yet fill in full time; kernel lock-in is RFC |
| Forbid live migration (Spanner Omni) | Bound never silently breaks | Hosts can't be patched without restarting the database's VMs |

- **Trusting the host.** Feed-forward is only as good as the host's own synchronization, which is why `clock_status` and the error fields exist. A guest that ignores `FREERUNNING` or `UNRELIABLE` has the same problem as one that ignores a disruption.
- **Steal is not a clock problem, but it breaks timing assumptions.** No clock fix helps a heartbeat thread that wasn't scheduled. Protocols still need fencing tokens rather than pure time-based safety ([[Leases and Fencing]]).
- **Kernel ownership.** Should the kernel itself follow the host clock (the RFC), or should user-space daemons do it (chrony via `ptp_vmclock`)? Kernel lock-in avoids a daemon but moves policy into the kernel.
- **Snapshot semantics.** The generation counter tells a guest it was cloned, but libraries must actually reseed and regenerate on that signal; see [[MicroVMs and Sandboxing]].
- **Arm and other architectures.** VMClock supports the Arm virtual counter ([UAPI spec](https://uapi-group.org/specifications/specs/vmclock/)), but most of the KVM precision work discussed above is x86-specific.
- **Testing.** Clock jumps from migration are rare events; [[Deterministic Simulation Testing]] and [[Fault Injection and Chaos Engineering]] are the tools for exercising them deliberately.

## ***Resources***
---
*Primary sources first: the kernel's KVM docs and patches, the VMClock spec, and the clouds' own documentation; then practitioner reports.*

- [Timekeeping Virtualization for x86-Based Architectures](https://docs.kernel.org/7.1/virt/kvm/x86/timekeeping.html): Linux kernel docs.
- [KVM-specific MSRs](https://docs.kernel.org/6.19/virt/kvm/x86/msr.html): kvmclock and steal-time layouts.
- [VMClock specification (UAPI.13)](https://uapi-group.org/specifications/specs/vmclock/): UAPI group.
- [ptp: Add support for the AMZNC10C 'vmclock' device](https://tangled.org/tjh.dev/kernel/commit/20503272422693d793b84f88bf23fe4e955d3a33): Woodhouse, Oct 2024.
- [ptp: vmclock: Add VM generation counter and ACPI notification](https://lkml.iu.edu/2511.3/06832.html): Chalios, Nov 2025; [applied Feb 2026](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/02293.html).
- [timekeeping: add feed-forward clock discipline via vmclock (RFC v1)](https://lwn.net/Articles/1072754/) and [v3](https://lkml.indiana.edu/2605.2/08445.html): Woodhouse, May 2026.
- [Cleaning up the KVM clock mess (v7)](https://lkml.iu.edu/2607.3/08309.html): Woodhouse and Allister, Jul 2026; [maintainer reply](https://lkml.iu.edu/2607.3/09124.html); [KVM_VCPU_TSC_SCALE patch](https://lkml.iu.edu/2607.0/07530.html).
- [pvclock time drifting backward](https://lkml.rescloud.iu.edu/2503.2/06340.html): Ming Lin, Mar 2025.
- [PTP: add kvm PTP driver](https://lkml.indiana.edu/1701.2/04438.html): Tosatti, Jan 2017.
- [hw/acpi: Add vmclock device](https://qemu.googlesource.com/qemu/+/3634039b93cc51816263e0cb5ba32e1b61142d5d): QEMU, Jan 2025.
- [Firecracker changelog](https://raw.githubusercontent.com/firecracker-microvm/firecracker/main/CHANGELOG.md) and [v1.15.0 notes](https://newreleases.io/project/github/firecracker-microvm/firecracker/release/v1.15.0).
- [Time synchronization in Prisma Compute](https://www.prisma.io/blog/prisma-compute-time-synchronization): Orlenko, Jun 2026.
- [Time sync for Linux VMs in Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/time-sync): Microsoft.
- [Configure accurate time for Compute Engine VMs](https://docs.cloud.google.com/compute/docs/instances/time-synchronization/configure-time-sync): Google.
- [It's About Time: Microsecond-Accurate Clocks on Amazon EC2](https://aws.amazon.com/blogs/compute/its-about-time-microsecond-accurate-clocks-on-amazon-ec2-instances): AWS, Nov 2023; [EC2 precision clock docs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/set-time.md); [ClockBound](https://github.com/aws/clock-bound).
- [Clocksource on AWS EC2 and the vDSO](https://heap.io/blog/engineering/clocksource-aws-ec2-vdso): Heap, Sep 2019.
- [Principles of Robust Timing over the Internet](https://queue.acm.org/detail.cfm?id=1773943): Ridoux and Veitch, ACM Queue 2010.
- [Linux 6.18 KVM changes (Secure TSC)](https://phoronix.com/news/Linux-6.18-KVM): Phoronix.

## Related Notes

- [[Clock Synchronization]] — The overview: offset, delay, error bounds, NTP, PTP, ClockBound and TrueTime.
- [[PTP in Practice]] — How the host gets its time before handing it to guests.
- [[Securing Time]] — Trustworthy time sources, relevant when the host itself is untrusted.
- [[Time and Clocks]] — HLC, TrueTime and commit wait, all of which consume the bound.
- [[Leases and Fencing]] — Why pauses and clock steps break leases, and fencing tokens as the backstop.
- [[Distributed Transactions]] — Commit wait depends on an honest bound.
- [[Clock-Assisted Consensus]] — Fast paths that assume synchronized clocks.
- [[Failure Models]] — Partial synchrony, with VM migration and steal as real causes.
- [[Gray and Fail-Slow Failures]] — Steal and noisy neighbors as fail-slow symptoms.
- [[Tail Latency and Hedging]] — Stolen vCPU time as a source of stragglers.
- [[Overcommit and Vertical Autoscaling]] — Where steal time comes from on the host side.
- [[Virtualization and Hypervisors]] — How VMs, exits and live migration work.
- [[MicroVMs and Sandboxing]] — Snapshot restore and the uniqueness problem.
- [[Confidential Computing]] — Secure TSC and guests that can't trust the host.
- [[System Calls and the User-Kernel Boundary]] — Why the clocksource decides whether `clock_gettime` is a syscall.
- [[CPU Scheduling]] — The host scheduler decides when a vCPU runs.
- [[Timekeeping and Timers]] — Clocksources, the timekeeper and the vDSO inside the guest kernel.
