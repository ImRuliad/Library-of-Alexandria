---
tags:
  - operating-systems
  - kernels-and-architecture
  - power-management
  - cpuidle
  - cpufreq
  - energy-aware-scheduling
  - suspend
status: complete
sources:
  - https://docs.kernel.org/6.19-rc7/admin-guide/pm/cpuidle.html
  - https://docs.kernel.org/7.3/admin-guide/pm/cpufreq.html
  - https://docs.kernel.org/7.3/scheduler/schedutil.html
  - https://docs.kernel.org/7.2/_sources/scheduler/sched-energy.rst.txt
  - https://docs.kernel.org/7.2/_sources/admin-guide/pm/intel_pstate.rst.txt
  - https://docs.kernel.org/7.2/_sources/admin-guide/pm/amd-pstate.rst.txt
  - https://docs.kernel.org/admin-guide/pm/sleep-states.html
  - https://docs.kernel.org/admin-guide/pm/suspend-flows.html
  - https://docs.kernel.org/power/runtime_pm.html
  - https://www.kernel.org/doc/html/v7.4-rc2/admin-guide/pm/index.html
  - https://www.kernel.org/doc/ols/2007/ols2007v2-pages-119-126.pdf
  - https://lwn.net/Articles/682391
  - https://lwn.net/Articles/479841/
  - https://lwn.net/Articles/498693/
  - https://lwn.net/Articles/998996/
  - https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/energy-aware-scheduling-in-linux
  - https://news.microsoft.com/source/1997/01/06/intel-microsoft-and-toshiba-publish-specification-for-easy-flexible-power-management-on-desktops-laptops-and-servers/
  - https://googlers.googlesource.com/maze/linux/+/v2.6.32/Documentation/power/runtime_pm.txt
  - https://lore.kernel.org/all/1359744343-18690-1-git-send-email-dirk.brandewie@gmail.com/T/
  - https://www.phoronix.com/news/AMD-P-State-Linux-5.17
  - https://git.radix-linux.su/kernel/linux.git/log/drivers/cpufreq/intel_pstate.c?showmsg=1
  - https://lkml.indiana.edu/hypermail/linux/kernel/2506.3/10614.html
  - https://www.trustworthy.systems/publications/nicta_full_text/4158.pdf
  - https://www.arxiv.org/pdf/1610.01784
  - https://lkml.iu.edu/hypermail/linux/kernel/2601.1/10786.html
  - https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/11689.html
  - https://lkml.rescloud.iu.edu/2605.2/07609.html
  - https://lkml.iu.edu/2604.3/02318.html
  - https://phoronix.com/news/Linux-6.13-Power-Management
  - https://www.phoronix.com/news/Intel-Panther-Lake-Thermal-Slow
  - https://phoronix.com/news/linux-7.0-power-management
  - https://phoronix.com/news/Linux-Hibernation-With-Lockdown
  - https://phoronix.com/news/Linux-7.3-Power-Management
  - https://phoronix.com/news/Linux-7.3-AMD-Per-Core-Dynamic
  - https://phoronix.com/news/Linux-7.4-Power-Management
  - https://pbxscience.com/linux-7-4-merges-pci-pcie-update-with-hibernation-power-management-fix-to-help-meet-energy-certification-criteria/
  - https://www.phoronix.com/news/Linux-Improv-Hibernation-2026
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Watts Go|Where the Watts Go]]
    - [[#Two Kinds of Low-Power State - C-States and P-States|Two Kinds of Low-Power State - C-States and P-States]]
    - [[#Working-State versus System-Wide Power Management|Working-State versus System-Wide Power Management]]
    - [[#Who Decides - OS, Firmware or Hardware|Who Decides - OS, Firmware or Hardware]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Linux PM Stack at a Glance|The Linux PM Stack at a Glance]]
    - [[#cpuidle - Choosing How Deeply to Sleep|cpuidle - Choosing How Deeply to Sleep]]
    - [[#cpufreq - Choosing How Fast to Run|cpufreq - Choosing How Fast to Run]]
    - [[#schedutil - Frequency from Scheduler Utilization|schedutil - Frequency from Scheduler Utilization]]
    - [[#Hardware-Managed P-States - HWP, CPPC and EPP|Hardware-Managed P-States - HWP, CPPC and EPP]]
    - [[#Energy-Aware Scheduling|Energy-Aware Scheduling]]
    - [[#Worked Example - Is Slower Actually Cheaper|Worked Example - Is Slower Actually Cheaper]]
    - [[#Device Runtime PM and PM QoS|Device Runtime PM and PM QoS]]
    - [[#System Sleep - s2idle, S3 and Hibernation|System Sleep - s2idle, S3 and Hibernation]]
    - [[#Observing and Tuning|Observing and Tuning]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Power management is the kernel deciding, thousands of times a second, how deeply each idle CPU should sleep, how fast each busy CPU should run, which CPU a task should run on, and when a whole device or the whole machine can be switched off. Every one of those choices trades energy against latency, and the kernel only ever has a guess about the future.*

- **Idle: cpuidle.** When a CPU has nothing to run, a **governor** (menu or TEO) predicts how long it will stay idle and picks the deepest **idle state (C-state)** whose break-even time fits that prediction and whose wake-up latency fits the latency limit; a **driver** (`intel_idle`, `acpi_idle`, PSCI) enters it ([cpuidle docs](https://docs.kernel.org/6.19-rc7/admin-guide/pm/cpuidle.html)).
- **Busy: cpufreq.** A **scaling driver** sets the CPU's **performance state (P-state)**, either on a governor's orders (`schedutil`, `performance`, `powersave`, `ondemand`...) or by passing hints to hardware that chooses for itself (Intel HWP, AMD CPPC, both steered by an **EPP** value) ([cpufreq docs](https://docs.kernel.org/7.3/admin-guide/pm/cpufreq.html)).
- **schedutil** turns the scheduler's own utilization signal into a frequency: $f = 1.25 \cdot u \cdot f_{max}$, so a CPU 60% busy asks for 75% of maximum frequency ([schedutil docs](https://docs.kernel.org/7.3/scheduler/schedutil.html)).
- **Energy-Aware Scheduling (EAS)** places waking tasks on whichever CPU adds the least energy according to an **energy model**; it only applies to asymmetric (big/little or hybrid) CPUs without SMT, and turns itself off when any CPU is over 80% busy ([EAS docs](https://docs.kernel.org/7.2/_sources/scheduler/sched-energy.rst.txt)).
- **Devices and the system.** Drivers power devices down when idle (**runtime PM**), and the whole machine can **suspend-to-idle**, **suspend-to-RAM (S3)** or **hibernate** to disk ([sleep states](https://docs.kernel.org/admin-guide/pm/sleep-states.html)).
- **Where it is now (Dec 2026):** the work is mostly about hybrid CPUs and firmware hints: per-core dynamic EPP for AMD in Linux 7.3, Zen 6 tuning in 7.4, EAS on Intel hybrids without SMT since 6.16, "slow" workload hints for Panther Lake in 7.0, and long-running efforts to make laptop suspend behave like Windows Modern Standby.

## ***The Problem***
---
*A CPU at full speed may draw tens of watts; parked in its deepest state it draws a tiny fraction of that. But every low-power state costs time to enter and leave, and running slower stretches the work out. The OS must pick states with incomplete knowledge of what comes next, on hardware where the cost model keeps changing.*

| Pressure | Why it's hard | What the kernel does |
|---|---|---|
| Battery life | Phones and laptops sit idle most of the time; idle power dominates | Deep C-states, tickless idle, runtime PM, suspend-to-idle |
| Responsiveness | A deep state can take hundreds of microseconds to leave; a low frequency makes a tap feel laggy | Governors that predict idle length; schedutil reacts on every scheduler update |
| Thermal limits | Thin laptops and dense servers can't dissipate full power for long | Thermal framework, power capping (RAPL), firmware throttling (see [[Thermal Management and Power Capping]]) |
| Heterogeneous CPUs | Big and little cores have different speed per watt; the same task costs different energy on each | Capacity-aware scheduling, EAS, preferred-core rankings |
| Data-centre cost | Electricity and cooling are a large share of server cost | Power capping, EPP tuning, uncore frequency scaling |
| Real-time and latency SLOs | Some workloads cannot tolerate wake-up delay at all | PM QoS latency limits, `/dev/cpu_dma_latency`, disabling deep states |

The core tension is simple to state: **saving energy and being ready are opposites**, and the kernel has to bet on the future with every decision.

## ***Foundations***
---
*Four ideas carry the rest of the note: where a chip's power goes, the two kinds of low-power state (idle states and performance states), the split between per-CPU and whole-system power management, and the question of who actually makes the decision.*

#### **Where the Watts Go**

A CMOS chip's power has two parts. **Dynamic power** is spent switching transistors, and **static (leakage) power** is spent just being powered on:

$$P = \underbrace{\alpha\, C\, V^2 f}_{\text{dynamic}} + \underbrace{P_{\text{static}}(V, T)}_{\text{leakage}}$$

In plain words: dynamic power grows with how much of the chip is switching ($\alpha$), its capacitance ($C$), the **square** of the supply voltage ($V$) and the clock frequency ($f$). Leakage depends on voltage and temperature and is paid whenever the circuit has power at all ([Mei et al., GPU DVFS survey](https://www.arxiv.org/pdf/1610.01784)).

Two consequences drive all of power management:

- **Lower the voltage and you win quadratically.** Higher frequencies need higher voltage, so **DVFS** (dynamic voltage and frequency scaling) lowers both together.
- **Leakage only stops when power is removed.** Running slowly still pays leakage for longer; the only way to stop it is to **power-gate** the circuit, which is what deep idle states do.

#### **Two Kinds of Low-Power State - C-States and P-States**

| | **Idle states (C-states)** | **Performance states (P-states, OPPs)** |
|---|---|---|
| When used | CPU has nothing to run | CPU is running something |
| What changes | Clocks stopped, caches flushed, core or package power-gated | Frequency and voltage |
| Cost | **Exit latency** to wake up; **target residency** to break even | Work takes longer at lower frequency |
| Linux subsystem | `cpuidle` | `cpufreq` |
| Names | C0 (running), C1 (halt), C1E, C6, package C-states...; on Arm, PSCI states | P0 (fastest) ... Pn; on Arm "OPPs" (operating performance points) |

Two numbers define every idle state ([cpuidle docs](https://docs.kernel.org/6.19-rc7/admin-guide/pm/cpuidle.html)):

- **Target residency**: "the minimum time the hardware must spend in the given state", including entry, for it to save more energy than a shallower state.
- **Exit latency**: the worst-case time from a wake-up to the CPU running its first instruction.

So a deep state is only worth entering if the CPU will stay idle **longer than its target residency**, and only allowed if its exit latency fits whatever latency limit is in force.

#### **Working-State versus System-Wide Power Management**

The kernel docs split the field in two ([PM admin guide](https://www.kernel.org/doc/html/v7.4-rc2/admin-guide/pm/index.html)):

- **Working-state PM**: the machine stays usable, and individual parts go low-power: idle CPUs (cpuidle), busy CPUs (cpufreq), idle devices (runtime PM).
- **System-wide PM**: the whole machine goes to sleep and user space stops: suspend-to-idle, standby, suspend-to-RAM, hibernation.

#### **Who Decides - OS, Firmware or Hardware**

Over time the decision has moved back and forth:

- **Firmware-driven (APM era):** the BIOS guessed when to slow down or sleep, without knowing what the OS was doing.
- **OS-directed (ACPI era):** the OS decides, using tables of states that firmware describes. ACPI 1.0, published by Intel, Microsoft and Toshiba in January 1997, was the foundation of Microsoft's OnNow "instantly available" PC ([Microsoft press release](https://news.microsoft.com/source/1997/01/06/intel-microsoft-and-toshiba-publish-specification-for-easy-flexible-power-management-on-desktops-laptops-and-servers/)).
- **Collaborative (today):** the OS sends **hints and limits** (a minimum and maximum performance, an energy-performance preference), and on-die power controllers pick the exact frequency every millisecond or faster. Intel HWP and ACPI CPPC work this way ([amd-pstate docs](https://docs.kernel.org/7.2/_sources/admin-guide/pm/amd-pstate.rst.txt)).

## ***How We Got Here***
---
*Linux power management grew piece by piece: frequency scaling and idle states as separate subsystems, then tickless idle so CPUs could stay asleep, then device runtime PM, then hardware taking over frequency selection, and finally the scheduler itself becoming energy-aware. The common thread is moving decisions to whoever has the best information.*

```mermaid
timeline
    title Linux power management milestones
    section Firmware to OS
        1997 : ACPI 1.0 published (Intel, Microsoft, Toshiba)
        Early 2000s : cpufreq with timer-sampled governors (ondemand, conservative)
    section Idle gets serious
        2007 : cpuidle framework (OLS paper) with ladder and menu governors
        2009 : Runtime PM for devices (Linux 2.6.32)
        2012 : Autosleep, Android-style opportunistic suspend (Linux 3.5)
    section Hardware and scheduler take over
        2013 : intel_pstate driver (Linux 3.9)
        2016 : schedutil governor (Linux 4.7)
        2019 : Energy-Aware Scheduling in mainline (Linux 5.0)
        2022 : amd-pstate CPPC driver (Linux 5.17)
    section Hybrid era
        2025 : EAS for Intel hybrids without SMT (6.16)
        2026 : Per-core dynamic EPP (7.3), Zen 6 tuning (7.4)
```

- **cpufreq and timer-driven governors (early 2000s).** The first governors (`ondemand`, `conservative`) woke up on a timer, measured how busy the CPU had been, and set a frequency. The weakness: a CPU that has been idle stays slow until the next sample, so "the delay is both noticeable and undesirable" ([LWN, 2016](https://lwn.net/Articles/682391)).
- **cpuidle (2007).** Idle handling was duplicated per architecture, and ACPI's idle code had a "simplistic policy to choose a particular C-state". Pallipadi, Li and Belay split it into **governors** (policy) and **drivers** (mechanism), shipping the step-by-step `ladder` governor and the `menu` governor that "picks the deepest possible idle state straight away" ([OLS 2007](https://www.kernel.org/doc/ols/2007/ols2007v2-pages-119-126.pdf)).
- **Tickless idle.** The periodic timer tick would wake idle CPUs every 1 to 10 ms, so the kernel learned to stop it on idle CPUs ([cpuidle docs](https://docs.kernel.org/6.19-rc7/admin-guide/pm/cpuidle.html); see [[Timekeeping and Timers]]). That made long idle periods, and deep C-states, possible, and made `ladder` (which steps down one state per tick) a poor fit.
- **Runtime PM (2.6.32, 2009).** Rafael Wysocki's framework let each driver power its device down whenever it was idle, not only at system suspend ([runtime_pm.txt at v2.6.32](https://googlers.googlesource.com/maze/linux/+/v2.6.32/Documentation/power/runtime_pm.txt)); see [[Device Drivers and the Driver Model]].
- **The wakelock fight (2009 to 2012).** Android shipped "wakelocks" (suspend blockers): suspend whenever nobody holds a lock. Mainline refused them as too intrusive; Wysocki instead built **autosleep** on existing wakeup sources, with a `/sys/power/wake_lock` API mirroring Android's ([LWN, Feb 2012](https://lwn.net/Articles/479841/)), merged for 3.5 ([LWN, May 2012](https://lwn.net/Articles/498693/)).
- **intel_pstate (2013).** Dirk Brandewie's driver bypassed the generic governors and drove Intel P-states with its own algorithm ([patch posting, Feb 2013](https://lore.kernel.org/all/1359744343-18690-1-git-send-email-dirk.brandewie@gmail.com/T/)); later, with **HWP**, the CPU picks P-states itself and the driver only sends hints.
- **DVFS stops paying (2010).** Le Sueur and Heiser measured that on a 2009 AMD platform "DVFS actually increases energy usage ... even for highly memory-bound workloads", because leakage and the rest of the platform keep drawing power while the work drags on ([HotPower 2010](https://www.trustworthy.systems/publications/nicta_full_text/4158.pdf)). This is the "race to idle" argument: finish fast, then power-gate.
- **schedutil (4.7, 2016).** The scheduler already updates per-CPU utilization on every event; schedutil hooks those callbacks and picks frequencies from them, with no timers ([LWN](https://lwn.net/Articles/682391)).
- **EAS (5.0, 2019).** Arm and Linaro's energy-aware scheduler had lived in the Android Common Kernel since android-3.18; the mainline version, with the Energy Model framework, landed in Linux 5.0 ([Arm blog](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/energy-aware-scheduling-in-linux)).
- **amd-pstate (5.17, 2022).** AMD's CPPC-based driver replaced the old ACPI P-state tables on Zen CPUs ([Phoronix](https://www.phoronix.com/news/AMD-P-State-Linux-5.17)); it became the default on EPYC 9005 "Turin" in 6.13 ([Phoronix](https://phoronix.com/news/Linux-6.13-Power-Management)).

## ***How It Works***
---
*Linux power management is several cooperating subsystems: cpuidle for idle CPUs, cpufreq (often driven by schedutil) for busy ones, the scheduler's energy model for task placement, runtime PM and PM QoS for devices and latency limits, and the system sleep code for suspend and hibernation. Each has a policy part and a hardware part.*

#### **The Linux PM Stack at a Glance**

```mermaid
flowchart TB
    subgraph US["User space"]
        TOOLS["power-profiles-daemon, tuned, cpupower<br/>sysfs knobs, /dev/cpu_dma_latency"]
        SLEEP["systemd-sleep<br/>/sys/power/state"]
    end
    subgraph K["Kernel"]
        SCHED["Scheduler (EEVDF)<br/>PELT utilization, EAS"]
        EM["Energy Model"]
        IDLE["cpuidle core<br/>governor: menu / teo / ladder / haltpoll"]
        FREQ["cpufreq core<br/>governor: schedutil / performance / powersave ..."]
        QOS["PM QoS<br/>latency and frequency limits"]
        RPM["Runtime PM<br/>per-device usage counts"]
        SYS["System sleep<br/>freeze, device phases, s2idle / S3 / S4"]
        THERM["Thermal + powercap (RAPL)"]
    end
    subgraph HW["Drivers, firmware and hardware"]
        IDRV["intel_idle, acpi_idle, PSCI"]
        FDRV["intel_pstate, amd-pstate, cppc_cpufreq, SCMI"]
        DEV["Device drivers: dev_pm_ops"]
        FW["ACPI / firmware / on-die power controller"]
    end
    TOOLS --> FREQ
    TOOLS --> QOS
    SLEEP --> SYS
    SCHED -->|"utilization callbacks"| FREQ
    SCHED -->|"nothing runnable"| IDLE
    EM --> SCHED
    QOS --> IDLE
    QOS --> FREQ
    IDLE --> IDRV
    FREQ --> FDRV
    RPM --> DEV
    SYS --> DEV
    SYS --> IDLE
    THERM --> FREQ
    IDRV --> FW
    FDRV --> FW
```

#### **cpuidle - Choosing How Deeply to Sleep**

When the scheduler finds nothing runnable on a CPU, it runs the **idle loop** (see [[CPU Scheduling]]). Each pass has two steps: a **governor** picks an idle state from a driver-supplied array, then the **driver** asks the hardware to enter it ([cpuidle docs](https://docs.kernel.org/6.19-rc7/admin-guide/pm/cpuidle.html)).

| Governor | How it predicts idle length | Default when |
|---|---|---|
| **menu** | Takes the next timer event ("sleep length"), applies a correction factor, and checks the last 8 idle durations for a "typical interval" | Tickless kernels (the usual default) |
| **TEO** (timer events oriented) | Assumes timers cause most wake-ups; keeps per-state "hits" (woke when the timer said) and "intercepts" (woke earlier, from something else) and picks from that history | Opt-in, e.g. `cpuidle.governor=teo` |
| **ladder** | Steps one state deeper (or shallower) at a time | Kernels with a periodic tick |
| **haltpoll** | Polls briefly before halting | Guest VMs, where exiting to the hypervisor on halt is costly (see [[Virtualization and Hypervisors]]) |

Whatever the governor, the rule is the same: pick the **deepest state whose target residency is below the predicted idle time and whose exit latency is below the current PM QoS latency limit**. The governor also decides whether to **stop the scheduler tick**: it keeps it if it expects a non-timer wake-up soon, and stops it when it picks a deep state ([cpuidle docs](https://docs.kernel.org/6.19-rc7/admin-guide/pm/cpuidle.html)).

A small illustrative example, with made-up but typical-shaped numbers:

| State | Exit latency | Target residency |
|---|---|---|
| C1 (halt) | 1 µs | 2 µs |
| C1E | 10 µs | 20 µs |
| C6 (core power-gated) | 150 µs | 500 µs |

- Next timer in 2 ms, no recent early wake-ups, no latency limit: **C6** (2 ms > 500 µs).
- Next timer in 2 ms but the last eight idle periods were all around 80 µs (say, a NIC interrupting): the governor predicts ~80 µs and picks **C1E**. Picking C6 would pay its 150 µs wake-up for nothing.
- An audio application has written 100 to `/dev/cpu_dma_latency`: C6 (150 µs) is forbidden whatever the prediction, so **C1E**.

The cost of a wrong guess is asymmetric. Too shallow wastes energy; too deep adds latency **and** may cost more energy than it saved. `/sys/devices/system/cpu/cpuN/cpuidle/stateM/above` and `below` count exactly these misses.

#### **cpufreq - Choosing How Fast to Run**

cpufreq has three layers: the **core** (common code and sysfs), **governors** (estimate needed capacity) and **scaling drivers** (talk to hardware). CPUs that share a frequency control are grouped into one `struct cpufreq_policy` ([cpufreq docs](https://docs.kernel.org/7.3/admin-guide/pm/cpufreq.html)).

| Governor | Policy |
|---|---|
| `performance` | Highest frequency allowed by `scaling_max_freq` |
| `powersave` | Lowest frequency allowed by `scaling_min_freq` (but see intel_pstate below, where the name means something else) |
| `userspace` | Whatever a program writes to `scaling_setspeed` |
| `ondemand` | Frequency proportional to load sampled since the last run; jumps to max above `up_threshold` |
| `conservative` | Like ondemand, one `freq_step` at a time |
| `schedutil` | Frequency from the scheduler's utilization signal; the intended replacement for ondemand and conservative |

Some drivers, notably `intel_pstate` in active mode, **bypass the governor layer** through a `->setpolicy()` callback and run their own algorithm. Then `performance` and `powersave` are the driver's own two modes, not the generic governors ([cpufreq docs](https://docs.kernel.org/7.3/admin-guide/pm/cpufreq.html)).

**Boost** (Intel Turbo Boost, AMD Core Performance Boost) lets cores exceed the frequency the package can sustain. The global `/sys/devices/system/cpu/cpufreq/boost` file only **permits** boosting; whether boost actually happens is up to the hardware.

#### **schedutil - Frequency from Scheduler Utilization**

The scheduler tracks each CPU's utilization with **PELT** (per-entity load tracking), an exponentially decaying average over 1024 µs periods where the most recent 32 ms carry half the weight. Utilization is **frequency- and CPU-invariant**: scaled so that 512 means "half of the biggest CPU at its top speed" whatever the CPU is running at now ([schedutil docs](https://docs.kernel.org/7.3/scheduler/schedutil.html)).

schedutil combines the signals like this (simplified from the docs):

$$u = \text{clamp}(u_{cfs} + u_{rt},\ u_{min},\ u_{max}) + u_{irq} + u_{dl}$$
$$f_{des} = \min\!\left(f_{max},\ 1.25 \cdot \frac{u}{1024} \cdot f_{max}\right)$$

In plain words: add up the utilization of normal tasks, real-time tasks, interrupts and deadline tasks; let **uclamp** pull the total up or down (so an app can say "always at least this fast"); then ask for 25% more than that, so the CPU has headroom before it saturates.

**Worked example.** A CPU whose top frequency is 3.0 GHz shows $u = 600$:

$$f_{des} = 1.25 \times \frac{600}{1024} \times 3.0\ \text{GHz} \approx 2.20\ \text{GHz}$$

The driver then picks the nearest available P-state at or above that, or passes it as a CPPC desired-performance request. If $u$ reaches 820 or more, $1.25 \times 820/1024 \approx 1.0$, so the CPU runs flat out.

Because schedutil runs inside scheduler callbacks, the hardware call must be fast and non-blocking; where frequency changes are slow, it **rate-limits** requests (`rate_limit_us`), which blunts its responsiveness ([schedutil docs](https://docs.kernel.org/7.3/scheduler/schedutil.html)).

#### **Hardware-Managed P-States - HWP, CPPC and EPP**

On modern x86 the OS mostly sets **bounds and a bias**, and the CPU picks the frequency.

- **ACPI CPPC** replaces a list of P-states with an abstract performance scale and four capabilities: **highest** (maximum, maybe not sustainable), **nominal** (all cores sustained), **lowest non-linear** (below this, power savings stop being efficient) and **lowest** ([amd-pstate docs](https://docs.kernel.org/7.2/_sources/admin-guide/pm/amd-pstate.rst.txt)).
- **EPP (Energy Performance Preference)** is a 0 to 255 hint: 0 means "performance", 255 means "save energy". Strings like `performance`, `balance_performance`, `balance_power` and `power` map to values, exposed per policy as `energy_performance_preference`.

| Driver | Mode | Who picks the frequency |
|---|---|---|
| `intel_pstate` active, HWP | Default on HWP CPUs | The CPU, steered by EPP and min/max; `performance` forces EPP to 0 ([intel_pstate docs](https://docs.kernel.org/7.2/_sources/admin-guide/pm/intel_pstate.rst.txt)) |
| `intel_pstate` passive (`intel_cpufreq`) | `intel_pstate=passive`, or no HWP | Generic governors such as schedutil |
| `amd-pstate` active (`amd_pstate_epp`) | `amd_pstate=active` | Firmware, steered by EPP |
| `amd-pstate` passive | `amd_pstate=passive` | The OS sets a desired performance level directly |
| `amd-pstate` guided | `amd_pstate=guided` | OS sets min and max, platform picks within them |

**Preferred cores.** Silicon varies, so only some cores reach the top frequency. CPPC's per-core highest-performance values let the platform rank cores, and the scheduler favours the higher-ranked ones; rankings can change at run time ([amd-pstate docs](https://docs.kernel.org/7.2/_sources/admin-guide/pm/amd-pstate.rst.txt)).

#### **Energy-Aware Scheduling**

On a system with big and little cores, **where** a task runs matters as much as **how fast**. EAS uses an **Energy Model** (per performance domain: a table of capacity and power for each OPP) to estimate, at task wake-up, the total energy for each candidate CPU, and picks the cheapest ([EAS docs](https://docs.kernel.org/7.2/_sources/scheduler/sched-energy.rst.txt)).

The docs' own example: two little CPUs (OPPs with capacity 170/341/512 at power 50/150/300) and two big CPUs (capacity 512/768/1024 at power 400/800/1700). A task with utilization 200 last ran on CPU0. Each CPU's cost is roughly its utilization divided by the capacity of the OPP it will need, times that OPP's power; for CPU1 in case 1 that is $300/341 \times 150 \approx 131$.

| Placement | CPU0 | CPU1 | CPU2 | CPU3 | **Total** |
|---|---|---|---|---|---|
| Wake on CPU1 (little) | 88 | 131 | 625 | 520 | **1364** |
| Wake on CPU3 (big) | 88 | 43 | 625 | 729 | 1485 |
| Stay on CPU0 (little) | 234 | 58 | 625 | 520 | 1437 |

CPU1 wins: it fits the task without pushing the little cluster to a higher OPP, and avoids the big cores entirely.

EAS has firm preconditions ([EAS docs](https://docs.kernel.org/7.2/_sources/scheduler/sched-energy.rst.txt)):

- **Asymmetric CPU capacity** (it does nothing on symmetric systems).
- **An energy model** registered by the platform.
- **schedutil**: "the only sane governor to use together with EAS".
- **No SMT**: "EAS on SMT is not supported".
- **An 80% tipping point.** If any CPU passes 80% of its capacity, the root domain is marked **overutilized**, EAS steps aside and normal load balancing spreads the work.

On Intel hybrids without SMT (such as Lunar Lake), `intel_pstate` in passive mode with schedutil registers an **artificial** energy model with no real power numbers: small cores look cheaper than big ones, and busier CPUs look more expensive than idle ones of the same type, which spreads load ([intel_pstate docs](https://docs.kernel.org/7.2/_sources/admin-guide/pm/intel_pstate.rst.txt)). It landed for Linux 6.16 ([commit log](https://git.radix-linux.su/kernel/linux.git/log/drivers/cpufreq/intel_pstate.c?showmsg=1)); EAS with intel_pstate in **active** mode had "No plans as of today" in mid-2025 ([Wysocki on LKML](https://lkml.indiana.edu/hypermail/linux/kernel/2506.3/10614.html)). The placement side of hybrids (capacity, misfit migration, clusters) is covered in [[CPU Scheduling]].

#### **Worked Example - Is Slower Actually Cheaper**

Take a compute-bound job that needs 10 s at 3.0 GHz and 1.1 V. Assume (illustrative numbers) 20 W dynamic core power, 5 W leakage, and 10 W for the rest of the platform (memory, uncore, display) while the job runs.

Drop to 2.0 GHz at 0.9 V. Dynamic power scales with $V^2 f$:

$$\frac{P'}{P} = \left(\frac{0.9}{1.1}\right)^2 \times \frac{2.0}{3.0} \approx 0.669 \times 0.667 \approx 0.446 \Rightarrow 20\ \text{W} \to 8.9\ \text{W}$$

The job now takes 15 s.

| | Fast (3.0 GHz) | Slow (2.0 GHz) |
|---|---|---|
| Core only (dynamic + leakage) | $(20+5) \times 10 = 250$ J | $(8.9+5) \times 15 \approx 209$ J |
| Including the platform | $(20+5+10) \times 10 = 350$ J | $(8.9+5+10) \times 15 \approx 359$ J |

Looking at the core alone, slowing down saves 16%. Counting the 10 W the rest of the machine burns while waiting, **racing to idle wins**, and it wins more once the fast run lets the whole package drop into a deep C-state. This is the effect Le Sueur and Heiser measured ([HotPower 2010](https://www.trustworthy.systems/publications/nicta_full_text/4158.pdf)), and why governors aim for "fast enough" rather than "as slow as possible". For memory-bound work, where time barely shrinks at higher frequency, the answer flips back toward lower clocks.

#### **Device Runtime PM and PM QoS**

- **Runtime PM.** Each device has a usage count. Drivers call `pm_runtime_get()` before touching the device and `pm_runtime_put()` after; when the count reaches zero (and children are suspended), the core calls the driver's `runtime_suspend()` callback, possibly after an autosuspend delay ([runtime PM](https://docs.kernel.org/power/runtime_pm.html)). Because the driver model knows the device tree, parents are suspended after their children and resumed before them (see [[Device Drivers and the Driver Model]]).
- **PM QoS** lets anyone who cares about latency say so. A process holding `/dev/cpu_dma_latency` open with a value sets a **global CPU latency limit**; per-CPU `pm_qos_resume_latency_us` sets a per-CPU one; cpuidle uses the minimum, and never picks a state with a larger exit latency ([cpuidle docs](https://docs.kernel.org/6.19-rc7/admin-guide/pm/cpuidle.html)). This is the standard knob in [[PREEMPT_RT and Real-Time Linux]] setups.

```c
/* Keep CPUs out of idle states slower than 20 us while this fd is open. */
int fd = open("/dev/cpu_dma_latency", O_WRONLY);
int32_t max_latency_us = 20;
write(fd, &max_latency_us, sizeof(max_latency_us));
/* ... latency-critical work ... */
close(fd);   /* request dropped; deep states allowed again */
```

The request lives exactly as long as the file descriptor: if the process dies, the kernel drops it, so a crashed audio daemon can't pin the machine at high power forever.

#### **System Sleep - s2idle, S3 and Hibernation**

| State | `/sys/power` name | What stays powered | Wake-up | Notes |
|---|---|---|---|---|
| **Suspend-to-idle** | `freeze`, or `mem` with `mem_sleep=s2idle` | Everything nominally on; CPUs in their deepest idle states, devices in low-power states | Any in-band interrupt a device can raise | Always available; the basis of x86 "Modern Standby" (S0ix) laptops |
| **Standby** | `standby` / `shallow` | Core logic; non-boot CPUs offline | Platform-dependent | ACPI S1; rare today |
| **Suspend-to-RAM** | `mem` with `mem_sleep=deep` | Only RAM, in self-refresh | Platform wake devices | ACPI S3; firmware finishes the job |
| **Hibernation** | `disk` | Nothing (image saved to swap) | Power button, boot | Greatest savings; resume = boot a kernel that restores the image |

Source: [sleep states](https://docs.kernel.org/admin-guide/pm/sleep-states.html).

The suspend path is the same skeleton every time ([suspend code flows](https://docs.kernel.org/admin-guide/pm/suspend-flows.html)):

```mermaid
sequenceDiagram
    participant U as User space
    participant PM as PM core
    participant D as Device drivers
    participant C as CPUs / platform
    U->>PM: write "mem" to /sys/power/state
    PM->>PM: suspend notifiers
    PM->>U: freeze tasks
    PM->>D: prepare, suspend, suspend_late, suspend_noirq
    alt suspend-to-idle
        PM->>C: stop tick and timekeeping, all CPUs to deepest idle state
        C-->>PM: wake-up interrupt
    else suspend-to-RAM (S3)
        PM->>C: offline non-boot CPUs, suspend core components
        PM->>C: firmware removes power except RAM
        C-->>PM: platform wake event, firmware resumes
    end
    PM->>D: resume_noirq, resume_early, resume, complete
    PM->>U: thaw tasks, resume notifiers
```

The freezer is why suspend is reliable at all: user tasks are parked in an uninterruptible sleep so nothing touches devices mid-suspend (see [[Processes and Threads]] and [[Signals and IPC]]). On Android-style systems, **autosleep** turns suspend into the default: the kernel suspends whenever no **wakeup source** is active ([LWN](https://lwn.net/Articles/479841/)).

#### **Observing and Tuning**

| Question | Where to look |
|---|---|
| Which idle governor and driver? | `/sys/devices/system/cpu/cpuidle/current_governor`, `current_driver` |
| How often is each C-state used, and how often was the guess wrong? | `/sys/devices/system/cpu/cpu*/cpuidle/state*/{usage,time,above,below}` |
| Frequency driver, governor, limits | `/sys/devices/system/cpu/cpufreq/policy*/scaling_{driver,governor,min_freq,max_freq,cur_freq}` |
| EPP | `/sys/devices/system/cpu/cpufreq/policy*/energy_performance_preference` |
| Sleep states offered | `cat /sys/power/state /sys/power/mem_sleep` |
| Tools | `turbostat`, `powertop`, `cpupower`, and the `power:` tracepoints (`cpu_idle`, `cpu_frequency`) with perf or BPF ([[Kernel Observability and Tracing]], [[eBPF]]) |

## ***Where It Is Now***
---
*As of December 2026, Linux power management is mostly about hybrid CPUs (more core types, finer-grained hints) and laptop sleep (making suspend-to-idle behave like Windows Modern Standby). The core frameworks are mature; the churn is in drivers, firmware hints and governor tuning.*

- **Per-core dynamic EPP (AMD, Linux 7.3).** Dynamic EPP lets the kernel switch EPP with AC or battery power and platform profiles. In 7.3 the global `dynamic_epp` switch became a per-CPU `"dynamic"` value of `energy_performance_preference`, and the `amd_dynamic_epp` parameter was dropped ([Phoronix, Jul 2026](https://phoronix.com/news/Linux-7.3-AMD-Per-Core-Dynamic)). The same cycle added `_LPI` (ACPI low-power idle) support to `intel_idle` and directed package-level thermal interrupts, so one core handles them instead of all ([[Thermal Management and Power Capping]]) ([Phoronix, Aug 2026](https://phoronix.com/news/Linux-7.3-Power-Management)).
- **Zen 6 and Rugged Panther Lake (Linux 7.4).** amd-pstate gained initial maximum-frequency handling and EPP tuning for Zen 6 client chips with three core types (performance, power and low-power), and the RAPL power-capping driver gained Rugged Panther Lake ([Phoronix, Oct 2026](https://phoronix.com/news/Linux-7.4-Power-Management)).
- **Hibernation catches up with suspend (7.4).** Hibernation used to leave PCIe bridges with child devices at full power (D0); a patch from AMD's Mario Limonciello now puts them in D3hot/D3cold when the platform allows, aimed at regional energy-certification limits on machines with discrete GPUs ([report, Oct 2026](https://pbxscience.com/linux-7-4-merges-pci-pcie-update-with-hibernation-power-management-fix-to-help-meet-energy-certification-criteria/)). Linux 7.2 made LZ4 hibernation compression selected automatically ([patch](https://lkml.rescloud.iu.edu/2605.2/07609.html), [7.2 PM pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/11689.html)), and an LG RFC from September 2026 reworks swap-slot allocation for the image, cutting write time 18 to 25% in a VM test; it is not merged ([Phoronix](https://www.phoronix.com/news/Linux-Improv-Hibernation-2026)).
- **Workload hints from hardware.** Panther Lake can classify a workload as "power" or "performance" over a long window ("slow" hints that ignore short bursts), exposed through the INT340X thermal driver's `workload_slow_hint_enable` attribute ([Phoronix, Dec 2025](https://www.phoronix.com/news/Intel-Panther-Lake-Thermal-Slow)) and merged for Linux 7.0 ([Phoronix](https://phoronix.com/news/linux-7.0-power-management)). The trend is hardware telling the OS what kind of work is running, not only the reverse.
- **Idle governors keep being tuned.** Rafael Wysocki's January 2026 TEO series changed how wake-ups are classified as hits or intercepts and stopped counting most tick wake-ups as intercepts; he reported an idle-power gain from one patch ([LKML](https://lkml.iu.edu/hypermail/linux/kernel/2601.1/10786.html)).
- **Modern Standby on Linux is still an RFC.** Windows splits standby into Screen Off, Sleep and other phases and fires firmware notifications at each; Linux fires them inside the suspend sequence, which breaks some handhelds (ROG Ally controllers). Antheas Kapenekakis's series to move those notifications and expose a user-space "idle hint" reached RFC v2 in April 2026, rebased to 7.0, and has been used by thousands of Bazzite users but is not in mainline ([LWN archive, Nov 2024](https://lwn.net/Articles/998996/), [RFC v2](https://lkml.iu.edu/2604.3/02318.html)).
- **Cleanup.** Linux 7.2 removed the AMD Elan SC4xx cpufreq driver and let `intel_idle` hide C-states that are redundant when PC6 is disabled ([7.2 PM pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/11689.html)); the PM core and OPP library also grew Rust bindings ([[Rust in the Linux Kernel]]).

## ***Trade-offs & Open Problems***
---
*Every power decision trades energy against latency or throughput, and the kernel decides on predictions that are often wrong. The big open questions are how much to trust hardware and firmware, how to model energy on chips with many core types, and how to make laptop sleep reliable.*

| Choice | Gain | Cost |
|---|---|---|
| Deep C-states | Large idle savings; frees thermal budget for boost | Wake-up latency of tens to hundreds of µs; jitter for real-time work |
| Stopping the tick on idle CPUs | Longer, deeper idle | Governor complexity; mispredictions cost twice |
| Hardware-managed P-states (HWP, CPPC active) | Sub-ms reaction, sees thermal and power state the OS can't | The OS loses visibility; behaviour differs per CPU generation and firmware |
| schedutil | One signal for placement and frequency; reacts on every event | Only as good as PELT; 1.25 headroom is a fixed guess; rate limits on slow hardware |
| EAS | Real energy savings on big/little | Needs an accurate energy model; off when overutilized; unsupported with SMT |
| Race to idle | Wins when platform and leakage power dominate | Loses on memory-bound work and when peak power or heat is the limit |
| Suspend-to-idle vs S3 | Fast resume, no firmware hand-off | Every device must reach low power, or the battery drains overnight |
| Hibernation | Zero power, survives battery loss | Slow; image size and swap layout; long blocked under Secure Boot lockdown ([Phoronix](https://phoronix.com/news/Linux-Hibernation-With-Lockdown)) |

Open problems:

- **Energy models for x86 hybrids.** Intel's EM is artificial, with no real watts; AMD Zen 6 adds a third core type. Getting real power numbers per core and per OPP, and keeping EAS working where SMT exists, is unsolved.
- **Prediction quality.** Menu and TEO guess idle length from timers and history; interrupt-heavy and virtualized workloads still confuse them, and every governor change trades some benchmark for another.
- **Who is in charge.** With firmware choosing frequencies and hardware classifying workloads, the kernel's policy is increasingly a set of hints. Debugging "why is this core slow" now spans OS, firmware and microcode.
- **Laptop sleep reliability.** Many new x86 laptops offer only suspend-to-idle (the Modern Standby model), which depends on every driver reaching its lowest state; one misbehaving device drains the battery. The Modern Standby ordering work above is one piece of this.
- **Latency versus power at scale.** Data-centre operators often disable deep C-states to protect tail latency; doing better needs per-request knowledge the kernel doesn't have (see [[Interrupts and Exceptions]] for IRQ suspension, a related trick).

## ***Resources***
---
*Start with the kernel's admin-guide PM pages (cpuidle, cpufreq, sleep states), then the schedutil and EAS scheduler docs, then the driver pages for your CPU. For history read the 2007 cpuidle paper and LWN's 2016 schedutil article; for 2026 follow the PM pull requests and Phoronix's per-release coverage.*

**Kernel documentation**
- [Power Management admin guide (7.4)](https://www.kernel.org/doc/html/v7.4-rc2/admin-guide/pm/index.html): index of all the pages below.
- [CPU Idle Time Management](https://docs.kernel.org/6.19-rc7/admin-guide/pm/cpuidle.html), [CPU Performance Scaling](https://docs.kernel.org/7.3/admin-guide/pm/cpufreq.html), [System Sleep States](https://docs.kernel.org/admin-guide/pm/sleep-states.html), [System Suspend Code Flows](https://docs.kernel.org/admin-guide/pm/suspend-flows.html).
- [Schedutil](https://docs.kernel.org/7.3/scheduler/schedutil.html), [Energy Aware Scheduling](https://docs.kernel.org/7.2/_sources/scheduler/sched-energy.rst.txt).
- [intel_pstate](https://docs.kernel.org/7.2/_sources/admin-guide/pm/intel_pstate.rst.txt), [amd-pstate](https://docs.kernel.org/7.2/_sources/admin-guide/pm/amd-pstate.rst.txt), [Runtime PM](https://docs.kernel.org/power/runtime_pm.html).

**Papers and history**
- [cpuidle: Do nothing, efficiently](https://www.kernel.org/doc/ols/2007/ols2007v2-pages-119-126.pdf): Pallipadi, Li, Belay, OLS 2007.
- [Dynamic Voltage and Frequency Scaling: The Laws of Diminishing Returns](https://www.trustworthy.systems/publications/nicta_full_text/4158.pdf): Le Sueur and Heiser, HotPower 2010.
- [A Survey and Measurement Study of GPU DVFS on Energy Conservation](https://www.arxiv.org/pdf/1610.01784): Mei et al.; the power equation, measured on GPUs.
- [ACPI 1.0 announcement](https://news.microsoft.com/source/1997/01/06/intel-microsoft-and-toshiba-publish-specification-for-easy-flexible-power-management-on-desktops-laptops-and-servers/), January 1997.

**LWN and practitioner write-ups**
- [Improvements in CPU frequency management](https://lwn.net/Articles/682391): schedutil's origin, 2016.
- [Autosleep and wake locks](https://lwn.net/Articles/479841/) and [3.5 merge window](https://lwn.net/Articles/498693/), 2012.
- [Energy Aware Scheduling in Linux](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/energy-aware-scheduling-in-linux): Arm, 2019.

**2025–2026 mailing lists and news**
- [PM updates for 7.2-rc1](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/11689.html), [TEO wakeup classification series](https://lkml.iu.edu/hypermail/linux/kernel/2601.1/10786.html), [s2idle hint class RFC v2](https://lkml.iu.edu/2604.3/02318.html), [intel_pstate EAS discussion](https://lkml.indiana.edu/hypermail/linux/kernel/2506.3/10614.html).
- Phoronix: [6.13 PM](https://phoronix.com/news/Linux-6.13-Power-Management), [Panther Lake slow hints](https://www.phoronix.com/news/Intel-Panther-Lake-Thermal-Slow), [7.3 PM](https://phoronix.com/news/Linux-7.3-Power-Management), [7.3 per-core dynamic EPP](https://phoronix.com/news/Linux-7.3-AMD-Per-Core-Dynamic), [7.4 PM](https://phoronix.com/news/Linux-7.4-Power-Management), [hibernation RFC 2026](https://www.phoronix.com/news/Linux-Improv-Hibernation-2026).

## ***Related Notes***
---
*Power management touches the scheduler that decides where work runs, the timers that decide when CPUs wake, the drivers that power devices, and the real-time and virtualization setups that have to work around it.*

- [[CPU Scheduling]] — The idle loop, PELT, capacity and hybrid-core placement that EAS builds on.
- [[sched_ext and Pluggable Scheduling]] — BPF schedulers that can make their own placement and power trade-offs.
- [[Timekeeping and Timers]] — The tick, tickless idle and timer events that idle governors predict from.
- [[Interrupts and Exceptions]] — Wake-up interrupts, IRQ affinity and IRQ suspension.
- [[Device Drivers and the Driver Model]] — `dev_pm_ops`, runtime PM and the device tree that orders suspend.
- [[Boot Process]] — ACPI tables and device trees that describe power states to the kernel.
- [[Processes and Threads]] — Task states and the freezer used by suspend.
- [[PREEMPT_RT and Real-Time Linux]] — Disabling deep C-states and using PM QoS for latency.
- [[Virtualization and Hypervisors]] — Halt exits and the haltpoll governor in guests.
- [[Kernel Observability and Tracing]] — `cpu_idle` and `cpu_frequency` tracepoints, turbostat.
- [[Heterogeneous Memory and GPU Drivers]] — GPU runtime PM inside DRM drivers.
- [[Thermal Management and Power Capping]] — Thermal zones, cooling devices, RAPL power limits and firmware throttling.
- [[GPU Power, Thermals and Power Smoothing]] — DVFS and power capping on GPUs, from the GPU Programming area.
