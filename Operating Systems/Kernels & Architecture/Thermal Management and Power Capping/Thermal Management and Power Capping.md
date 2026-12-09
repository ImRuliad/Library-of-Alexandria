---
tags:
  - operating-systems
  - kernels-and-architecture
  - thermal-management
  - power-capping
  - rapl
  - powercap
  - cooling-devices
status: complete
sources:
  - https://kernel.org/doc/html/next/driver-api/thermal/sysfs-api.html
  - https://kernel.org/doc/Documentation/ABI/testing/sysfs-class-thermal
  - https://www.kernel.org/doc/html/latest/.doctrees/driver-api/thermal/power_allocator.doctree
  - https://docs.kernel.org/7.2/_sources/driver-api/thermal/cpu-idle-cooling.rst.txt
  - https://docs.kernel.org/7.2/_sources/admin-guide/thermal/intel_powerclamp.rst.txt
  - https://kernel.org/doc/html/v7.2/admin-guide/thermal/intel_thermal_throttle.html
  - https://www.kernel.org/doc/html/v7.4-rc2/driver-api/thermal/intel_dptf.html
  - https://kernel.org/doc/html/v7.3-rc1/driver-api/thermal/index.html
  - https://docs.kernel.org/7.3/power/powercap/powercap.html
  - https://docs.kernel.org/7.2/_sources/power/powercap/dtpm.rst.txt
  - https://android.googlesource.com/kernel/common/+/3ec022196c4e/include/linux/intel_rapl.h
  - https://gbmc.googlesource.com/linux/+/refs/heads/master/drivers/thermal/gov_step_wise.c
  - https://lkml.iu.edu/hypermail/linux/kernel/0801.2/0519.html
  - https://www.kernel.org/doc/ols/2008/ols2008v2-pages-227-234.pdf
  - https://lwn.net/Articles/569535
  - https://web.eece.maine.edu/~vweaver/projects/rapl/rapl_support.html
  - https://lore.kernel.org/all/20150202154450.GA8092@e104805/T/
  - https://gem5.googlesource.com/arm/linux/+/6b775e870c56c59c3e16531ea2307b797395f9f7
  - https://lore.kernel.org/all/1435218038.2913.20.camel@rzhang1-mobl4/T/
  - https://lore.kernel.org/r/20210115094744.21156-1-rui.zhang@intel.com
  - https://lore.kernel.org/all/20201027072358.13725-2-victording@google.com/T/
  - https://lore.kernel.org/20220712145847.3438544-5-Shyam-sundar.S-k@amd.com/
  - https://intel.com/content/www/us/en/develop/articles/software-security-guidance/advisory-guidance/running-average-power-limit-energy-reporting.html
  - https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol3/o_fe12b1e2a880e0ce-486.html
  - https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol3/o_fe12b1e2a880e0ce-488.html
  - https://www.intel.com/content/www/us/en/support/articles/000005597/processors.html
  - https://lkml.iu.edu/2606.1/11684.html
  - https://phoronix.com/news/Intel-Direct-Pkg-Therm-Linux-73
  - https://phoronix.com/news/Linux-7.4-Power-Management
  - https://phoronix.com/news/linux-7.0-power-management
  - https://phoronix.com/news/framework-13-fan-target
  - https://www.usenix.org/conference/osdi20/presentation/li-shaohong
  - https://www.usenix.org/conference/osdi26/presentation/li-ruihao
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Heat Is Power Averaged Over Time|Heat Is Power Averaged Over Time]]
    - [[#Three Layers of Defence|Three Layers of Defence]]
    - [[#Thermal Control versus Power Capping|Thermal Control versus Power Capping]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Thermal Framework - Zones, Trips and Cooling Devices|The Thermal Framework - Zones, Trips and Cooling Devices]]
    - [[#Writing a Cooling Device|Writing a Cooling Device]]
    - [[#Governors - step_wise and power_allocator|Governors - step_wise and power_allocator]]
    - [[#Worked Example - A Power Allocator Budget|Worked Example - A Power Allocator Budget]]
    - [[#Idle Injection - Cooling by Forced Sleep|Idle Injection - Cooling by Forced Sleep]]
    - [[#Firmware and Hardware Throttling - TCC, TM2 and Shutdown|Firmware and Hardware Throttling - TCC, TM2 and Shutdown]]
    - [[#The Powercap Framework and RAPL|The Powercap Framework and RAPL]]
    - [[#Worked Example - How Long Can a Burst Last|Worked Example - How Long Can a Burst Last]]
    - [[#Platform Frameworks - Intel DPTF, AMD PMF and DTPM|Platform Frameworks - Intel DPTF, AMD PMF and DTPM]]
    - [[#Observing Thermal and Power State|Observing Thermal and Power State]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Thermal management keeps a chip and the device around it below safe temperatures; power capping keeps power draw below a budget. Linux does both with two frameworks, the thermal framework (sensors, trip points, cooling devices, governors) and the powercap framework (RAPL and friends), while firmware and hardware enforce hard limits underneath the OS.*

- **Thermal framework.** A **thermal zone** reports a temperature and has **trip points**; **cooling devices** (fans, CPU frequency limits, idle injection, a TCC offset) have numbered states from 0 (no cooling) to `max_state`; a **governor** decides which state each bound cooling device should be in ([sysfs-api](https://kernel.org/doc/html/next/driver-api/thermal/sysfs-api.html)).
- **Governors.** `step_wise` moves each device one step at a time based on the temperature trend; `power_allocator` (from Arm, Linux 4.2) runs a **PID controller** that turns temperature into a power budget and splits it among devices ([power_allocator docs](https://www.kernel.org/doc/html/latest/.doctrees/driver-api/thermal/power_allocator.doctree)).
- **Powercap and RAPL.** Intel's **Running Average Power Limit** enforces power limits over time windows (PL1 long-term, PL2 short-term, PL4 peak) on package, core, uncore, DRAM and platform domains, and reports energy counters; Linux exposes it as `intel-rapl` zones with `constraint_N_power_limit_uw` and `energy_uj` files ([powercap docs](https://docs.kernel.org/7.3/power/powercap/powercap.html), [intel_rapl.h](https://android.googlesource.com/kernel/common/+/3ec022196c4e/include/linux/intel_rapl.h)). AMD's RAPL-style counters are read-only: "the hardware does not support capping of power" ([LKML, 2020](https://lore.kernel.org/all/20201027072358.13725-2-victording@google.com/T/)).
- **Under the OS.** When the die reaches its **TCC activation temperature** (near Tjmax, typically 100 to 110°C), the CPU lowers frequency and voltage on its own; if that fails it shuts down ([Intel](https://www.intel.com/content/www/us/en/support/articles/000005597/processors.html)). The kernel can move that threshold down with a **TCC offset** cooling device and counts throttle events per CPU.
- **Where it is now (Dec 2026):** the thermal core was reworked for 7.2 (cooling-device lifetime, per-zone hwmon, cooling IDs in device tree); Intel got directed package thermal interrupts in 7.3 and Rugged Panther Lake RAPL and TCC support in 7.4; at fleet scale, power capping is how Google and Meta oversubscribe data-centre power by roughly 10 to 25%.

## ***The Problem***
---
*A chip can draw far more power for a few seconds than its cooler can remove for minutes, and the power delivery, the battery and the rack all have limits of their own. Something has to watch temperatures and watts continuously and pull performance back just enough, without letting anything melt, brown out or burn a user's lap.*

| Limit | What goes wrong | Who enforces it |
|---|---|---|
| Silicon junction temperature (Tjmax) | Damage, errors, shortened life | CPU hardware (TCC, catastrophic shutdown), then the OS |
| Skin temperature of phones and laptops | Uncomfortable or unsafe to touch; usually far below Tjmax | OS and platform policy (DPTF, thermal zones on skin sensors) |
| Voltage regulator and battery current | Brown-outs, resets | Short-term power limits (PL2, PL4), PROCHOT-style signals |
| Sustained cooling capacity (TDP) | Chip heats until it throttles hard | Long-term power limit (PL1), governors |
| Rack and data-centre power budget | Breakers trip; capacity is wasted if provisioned for peak | Fleet-level capping software using RAPL or CPU bandwidth control |

The awkward part is **time**. Heat builds up slowly (a heat sink takes seconds to minutes to warm), while power changes in microseconds. A good controller lets the chip burst when there is thermal headroom and throttles before the headroom runs out, without oscillating.

## ***Foundations***
---
*Three ideas carry the note: temperature responds to power averaged over time, not to instantaneous power; protection is layered from fast hardware to slow software; and "thermal control" (react to temperature) and "power capping" (enforce a watt budget) are two different tools that meet in the middle.*

#### **Heat Is Power Averaged Over Time**

A simple model of a chip and its cooler is a thermal resistance $R_{th}$ (°C per watt) and a thermal capacitance $C_{th}$ (joules per °C):

$$T(t) = T_{amb} + P\,R_{th}\left(1 - e^{-t/(R_{th}C_{th})}\right)$$

In plain words: at a steady power $P$, temperature rises toward $T_{amb} + P R_{th}$, approaching it with time constant $\tau = R_{th} C_{th}$. Example with illustrative numbers: ambient 35°C, $R_{th} = 2$ °C/W, $P = 30$ W gives a final temperature of $35 + 60 = 95$°C; with $\tau = 20$ s the die is only about $35 + 60(1 - e^{-0.5}) \approx 59$°C after 10 s. That lag is exactly the headroom that turbo bursts spend, and why power limits are defined over **time windows** rather than as instantaneous caps. (The model is a textbook first-order approximation, not a kernel formula.)

#### **Three Layers of Defence**

| Layer | Reaction time | Examples | Can the OS override? |
|---|---|---|---|
| **Hardware last resort** | Immediate | Catastrophic shutdown: "processor execution is halted until after the next reset cycle" ([Intel SDM](https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol3/o_fe12b1e2a880e0ce-486.html)) | No |
| **Hardware and firmware throttling** | Microseconds to ms | TM1 clock modulation, TM2 and Adaptive TM frequency/voltage drops, RAPL limits, PROCHOT | Partly: the OS can lower thresholds and limits, not raise them past what firmware allows |
| **OS policy** | ms to seconds | Thermal governors, cooling devices, user-space daemons (thermald), powercap writes | Yes; this is the OS's own layer |

The OS layer exists because it **knows things hardware doesn't**: the skin sensor near the user's palm, which device is the heat source, what the user is doing, and that it would rather slow a background job than the foreground app.

#### **Thermal Control versus Power Capping**

- **Thermal control** is feedback on temperature: when a zone crosses a trip point, apply cooling. Linux's thermal framework.
- **Power capping** is a budget on watts (or energy over time), regardless of temperature: never average more than $X$ W over $Y$ s. Linux's powercap framework.

They connect: a power limit is often the best knob for controlling temperature (the `power_allocator` governor turns temperature into a power budget), and platform firmware such as Intel DPTF adjusts RAPL limits from temperature readings. See [[Power Management]] for the DVFS and idle-state machinery both of them steer.

## ***How We Got Here***
---
*Linux thermal management started as ACPI's fan-and-CPU model, became a generic framework so phones and handhelds without fans could join, gained a power-aware governor from Arm, and grew a separate power-capping framework once Intel's RAPL made watts directly controllable. Each step moved from fixed rules toward budgets.*

```mermaid
timeline
    title Linux thermal and power capping milestones
    section Generic framework
        2008 : Generic thermal sysfs driver (Zhang Rui) : OLS paper on user-space thermal policy
        2012 : step_wise governor (Intel)
    section Power becomes a knob
        2011-2013 : Intel RAPL on Sandy Bridge : powercap framework and intel_rapl (Linux 3.13)
        2015 : power_allocator governor from Arm (Linux 4.2)
    section Hardening and new vendors
        2020 : PLATYPUS restricts energy_uj to root : AMD RAPL energy counters (Linux 5.11)
        2021 : TCC offset cooling device
        2022 : AMD PMF static power slider
    section 2026
        Linux 7.2 : Cooling-device lifetime rework, per-zone hwmon
        Linux 7.3 : Directed package thermal interrupts
        Linux 7.4 : Rugged Panther Lake RAPL and TCC
```

- **ACPI's model (1990s to 2000s).** ACPI thermal zones assumed fans for active cooling and the CPU as the main heat source. Sujith Thomas and Zhang Rui argued in 2008 that handhelds broke all three assumptions: many have no fan, the CPU is not the only hot part, and ACPI did not support sensors with programmable AUX trip points ([OLS 2008](https://www.kernel.org/doc/ols/2008/ols2008v2-pages-227-234.pdf)).
- **The generic thermal sysfs driver (2008).** Zhang Rui's patch made a platform-independent framework where "each thermal zone contains its own temperature, trip points, cooling devices", and "cur_state == 0 means no cooling" ([LKML, Jan 2008](https://lkml.iu.edu/hypermail/linux/kernel/0801.2/0519.html)). The OLS paper's case study, Intel Menlow, kept skin temperature under 45°C by throttling the memory controller, CPU, fan and LCD backlight, with policy in user space because "heating by about 1°C takes roughly 20 to 30 seconds" on most platforms, so the kernel need not react itself ([OLS 2008](https://www.kernel.org/doc/ols/2008/ols2008v2-pages-227-234.pdf)).
- **In-kernel governors (2012).** `step_wise`, written by Durgadoss R at Intel in 2012, made the kernel able to run a closed loop itself ([gov_step_wise.c](https://gbmc.googlesource.com/linux/+/refs/heads/master/drivers/thermal/gov_step_wise.c)).
- **RAPL and powercap (2013).** Intel's RAPL let software set and read power directly. Srinivas Pandruvada's October 2013 series added the **powercap framework**, "an effort to have a uniform interface available to Linux drivers", with `intel_rapl` as its first user, noting "Intel is slowly adding many devices under RAPL control" ([LWN, Oct 2013](https://lwn.net/Articles/569535)). Powercap RAPL for Sandy Bridge arrived in 3.13 and the perf RAPL events in 3.14 ([Weaver's RAPL table](https://web.eece.maine.edu/~vweaver/projects/rapl/rapl_support.html)).
- **power_allocator (2015).** Javi Merino and Punit Agrawal at Arm proposed a governor that "allocates device power to control temperature" with a PID controller, after six RFC rounds ([cover letter, Jan 2015](https://lore.kernel.org/all/20150202154450.GA8092@e104805/T/)); it was committed in May 2015 ([commit](https://gem5.googlesource.com/arm/linux/+/6b775e870c56c59c3e16531ea2307b797395f9f7)) and the 4.2 thermal pull called it "First in kernel" ([4.2 pull](https://lore.kernel.org/all/1435218038.2913.20.camel@rzhang1-mobl4/T/)).
- **PLATYPUS (2020).** Researchers showed RAPL energy readings could leak secrets, including from SGX enclaves. Linux's fix (commit 949dd0104c49) made `energy_uj` readable by root only; Intel's microcode filters RAPL when SGX is enabled ([Intel guidance](https://intel.com/content/www/us/en/develop/articles/software-security-guidance/advisory-guidance/running-average-power-limit-energy-reporting.html)). See [[Confidential Computing]] for why enclaves care.
- **AMD joins, read-only (2020).** Google's Victor Ding and AMD's Kim Phillips enabled RAPL energy counters for AMD Family 17h and 19h in powercap for 5.11; the domains are monitoring-only ([LKML](https://lore.kernel.org/all/20201027072358.13725-2-victording@google.com/T/)).
- **TCC offset as a cooling device (2021).** Zhang Rui's driver exposed the TCC Offset bits in `MSR_IA32_TEMPERATURE_TARGET`, so the OS can make the CPU throttle earlier ([patch, Jan 2021](https://lore.kernel.org/r/20210115094744.21156-1-rui.zhang@intel.com)).

## ***How It Works***
---
*Sensors feed thermal zones; governors compare temperatures with trip points and set cooling-device states; cooling devices turn states into frequency caps, idle time, fan speed or firmware limits. Separately, powercap zones expose RAPL limits and energy counters, and firmware enforces both its own thermal limits and whatever power limits the OS writes.*

```mermaid
flowchart TB
    subgraph US["User space"]
        TD["thermald, DPTF / PMF daemons, Android thermal HAL"]
        FLEET["Fleet power-capping agents"]
    end
    subgraph TF["Thermal framework"]
        TZ["Thermal zones<br/>temp, trip points, hysteresis"]
        GOV["Governor<br/>step_wise / power_allocator / fair_share / bang_bang / user_space"]
        CD["Cooling devices<br/>cur_state 0..max_state"]
    end
    subgraph PC["Powercap framework"]
        RAPL["intel-rapl zones<br/>package, core, uncore, dram, psys"]
        DTPM["DTPM tree (SoCs)"]
        IDLEINJ["idle-injection"]
    end
    subgraph HW["Firmware and hardware"]
        SENS["Sensors: DTS, ACPI _TMP, SoC TMU"]
        PCU["On-die power controller<br/>RAPL enforcement, TCC, TM2"]
        FAN["Fans, regulators"]
    end
    SENS --> TZ
    TZ --> GOV
    GOV --> CD
    CD -->|"cpufreq cooling"| PCU
    CD -->|"TCC offset"| PCU
    CD --> FAN
    TD --> CD
    TD --> RAPL
    FLEET --> RAPL
    RAPL --> PCU
    PCU -->|"thermal interrupt, throttle counters"| TZ
```

#### **The Thermal Framework - Zones, Trips and Cooling Devices**

The kernel docs define two kinds of object ([sysfs-api](https://kernel.org/doc/html/next/driver-api/thermal/sysfs-api.html)):

- A **thermal zone** is a sensor, registered with `thermal_zone_device_register_with_trips()`, appearing as `/sys/class/thermal/thermal_zoneN`. Its callbacks include `get_temp`, `set_trips` (so hardware can interrupt when a trip is crossed), `get_trend`, `hot` and `critical`.
- A **cooling device** is anything that can reduce heat, registered with `thermal_cooling_device_register()`, appearing as `cooling_deviceN`. It has three callbacks: `get_max_state`, `get_cur_state` and `set_cur_state`.

When either registers, the core tries to **bind** it to every compatible counterpart, and a `should_bind` callback decides whether a given cooling device belongs to a given trip point.

**Trip points** are thresholds, each with a temperature, a type and a hysteresis:

| Trip type | Meaning | What happens |
|---|---|---|
| `active` | Turn on active cooling (fans) | Governor raises bound cooling devices |
| `passive` | Slow the heat source (CPU, GPU) | Governor throttles bound devices; may poll faster (`passive_delay`) |
| `hot` | Near the limit | The zone's `hot` callback runs (driver-specific) |
| `critical` | Unsafe | Hardware protection shutdown or reboot: orderly first, forced after a delay, `emergency_restart()` last ([sysfs-api](https://kernel.org/doc/html/next/driver-api/thermal/sysfs-api.html)) |

What a zone directory looks like:

| File | Purpose |
|---|---|
| `type`, `temp` | Zone name and current temperature in millidegrees Celsius |
| `mode` | `enabled` or `disabled` |
| `policy`, `available_policies` | Current and available governors |
| `trip_point_N_temp/_type/_hyst` | Trip table |
| `cdevN`, `cdevN_trip_point`, `cdevN_weight` | Bound cooling devices, which trip they serve, their relative weight |
| `sustainable_power`, `k_po`, `k_pu`, `k_i`, `k_d`, `integral_cutoff` | power_allocator tuning |
| `emul_temp` | Fake a temperature, for testing |

Polling is set by `polling_delay`, which is 0 for interrupt-driven sensors ([sysfs-api](https://kernel.org/doc/html/next/driver-api/thermal/sysfs-api.html)). Cooling devices also expose `stats/time_in_state_ms` and a `trans_table`, useful for seeing how often a device throttled. Common cooling devices are **cpufreq cooling** (cap the CPU's maximum frequency; one state per OPP), **devfreq cooling** (GPUs, memory buses), **cpuidle cooling** (idle injection), fans, backlight and Intel's TCC offset.

#### **Writing a Cooling Device**

A driver for a three-speed fan only needs the three callbacks:

```c
static int fan_get_max_state(struct thermal_cooling_device *cdev,
                             unsigned long *state)
{
        *state = 3;                     /* off, low, medium, high */
        return 0;
}

static int fan_get_cur_state(struct thermal_cooling_device *cdev,
                             unsigned long *state)
{
        struct my_fan *fan = cdev->devdata;
        *state = fan->level;
        return 0;
}

static int fan_set_cur_state(struct thermal_cooling_device *cdev,
                             unsigned long state)
{
        struct my_fan *fan = cdev->devdata;
        return my_fan_set_pwm(fan, state);   /* program the hardware */
}

static const struct thermal_cooling_device_ops fan_ops = {
        .get_max_state = fan_get_max_state,
        .get_cur_state = fan_get_cur_state,
        .set_cur_state = fan_set_cur_state,
};

/* in probe(): */
cdev = thermal_cooling_device_register("my-fan", fan, &fan_ops);
```

In plain words: the driver says "I have states 0 to 3", reports which one it is in, and changes speed when told. It never decides **when** to cool; that is the governor's job, which is what lets the same fan driver work on any board. Since Linux 7.2 there is also a `devm_thermal_cooling_device_register()` that unregisters automatically when the device goes away ([7.2 thermal pull](https://lkml.iu.edu/2606.1/11684.html)); see [[Device Drivers and the Driver Model]] for devres.

#### **Governors - step_wise and power_allocator**

| Governor | Idea | Good for |
|---|---|---|
| `step_wise` | One step more cooling while above a trip and rising; one step less while dropping | Simple platforms, fans, most x86 laptops |
| `power_allocator` | PID controller turns temperature error into a power budget, split among devices by weight and request | Phones and SoCs with several heat sources sharing a skin limit |
| `fair_share` | Splits cooling among devices by weight | Static weightings |
| `bang_bang` | On above the trip, off below the hysteresis | Single-speed fans |
| `user_space` | Sends events to user space and lets a daemon decide | thermald, vendor daemons |

**step_wise** ([source](https://gbmc.googlesource.com/linux/+/refs/heads/master/drivers/thermal/gov_step_wise.c)) skips `hot` and `critical` trips and, for each other trip:

- above the trip and the trend is **raising**: cooling state +1 (clamped to the binding's limits);
- above the trip and **dropping**: state −1, but never below the lowest limit plus one, so some cooling stays on;
- below the trip and **dropping**: release the device;
- otherwise keep the current state.

It reacts only to direction, which makes it stable but slow, and it has no notion of how much power each step saves.

**power_allocator** ([docs](https://www.kernel.org/doc/html/latest/.doctrees/driver-api/thermal/power_allocator.doctree)) uses two passive trips: **switch-on** (start controlling) and **desired temperature** (the target). Each period it computes the total power the zone may use:

$$P_{max} = k_p\,e + k_i \sum e + k_d\,\Delta e + P_{sustainable}, \qquad e = T_{desired} - T$$

In plain words: start from the power the zone can dissipate forever at the target temperature ($P_{sustainable}$); add more when below target and subtract when above, in proportion to the gap ($k_p$, with $k_{pu}$ below target and $k_{po}$ above), plus a small integral term to remove steady-state error. The defaults are

$$k_{pu} = \frac{2\,P_{sustainable}}{T_{desired} - T_{switch\_on}}, \qquad k_{po} = \frac{P_{sustainable}}{T_{desired} - T_{switch\_on}}$$

so the budget falls linearly from $3 \times P_{sustainable}$ at switch-on to $P_{sustainable}$ at the target. Every cooling device must provide a **power model**: `get_requested_power()`, `state2power()` and `power2state()`, all in milliwatts or the same abstract scale. The budget is then divided among devices in proportion to their weighted requests, each device turning its grant back into a state. The docs warn the controller "works best if there is a periodic tick"; calling it repeatedly from interrupts degrades it.

#### **Worked Example - A Power Allocator Budget**

A phone zone with `sustainable-power = <2500>` (2.5 W, the docs' example value), switch-on at 65°C and desired temperature at 75°C:

- $k_{pu} = 2 \times 2500 / 10 = 500$ mW/°C and $k_{po} = 2500 / 10 = 250$ mW/°C.
- At 65°C: $e = 10$, so $P_{max} = 500 \times 10 + 2500 = 7500$ mW.
- At 72°C: $P_{max} = 500 \times 3 + 2500 = 4000$ mW.
- At 78°C: $e = -3$, so $P_{max} = 250 \times (-3) + 2500 = 1750$ mW.

At 72°C, if the big CPU cluster requests 3000 mW and the GPU 2000 mW with equal weights, the 4000 mW budget splits in proportion: about 2400 mW to the CPU and 1600 mW to the GPU, which `power2state()` turns into the highest OPP that fits each grant. (This ignores the integral term and the kernel's redistribution of unused grant; the numbers show the shape, not exact kernel output.)

```mermaid
xychart-beta
    title "power_allocator budget vs temperature (proportional term only)"
    x-axis "Zone temperature (°C)" [65, 67, 69, 71, 73, 75, 77, 79]
    y-axis "Budget P_max (mW)" 0 --> 8000
    line [7500, 6500, 5500, 4500, 3500, 2500, 2000, 1500]
```

The kink at 75°C is the switch from $k_{pu}$ to the gentler $k_{po}$: the controller backs off fast while there is headroom and more cautiously once over target, to avoid oscillating.

#### **Idle Injection - Cooling by Forced Sleep**

Sometimes lowering frequency isn't enough. The kernel's CPU idle cooling docs list three cases: temperature can't be stabilized, **leakage runaway** (static leakage keeps heating a clock-gated chip, so "the only solution is to power down the component"), and OPP steps too coarse to hit a budget ([cpu-idle-cooling](https://docs.kernel.org/7.2/_sources/driver-api/thermal/cpu-idle-cooling.rst.txt)). The fix is to force the CPU into a real idle state for a fraction of each cycle. The cooling state is the **duty cycle**, idle / (idle + running).

$$T_{idle} = T_{running}\left(\frac{P_{running}}{P_{target}} - 1\right)$$

In plain words (assuming idle power is near zero): idle long enough that the average comes down to the target. Example: a CPU drawing 4 W running, target 3 W, running slices of 30 ms gives $T_{idle} = 30 \times (4/3 - 1) = 10$ ms, a 25% duty cycle. Two constraints apply: each idle period must exceed the idle state's **target residency** (or it costs energy) and must not exceed the latency the system tolerates ([[Power Management]] explains residency and exit latency).

Two implementations exist:

- **cpuidle cooling** (generic, SoCs): a thermal cooling device driven by governors.
- **intel_powerclamp** (Arjan van de Ven, Jacob Pan): per-CPU `kidle_inject/N` SCHED_FIFO threads aligned to jiffies so whole packages reach package C-states together, with a closed loop on measured package C-state residency; it reported up to 40% better performance per watt than offlining CPUs on an 8-socket Ivy Bridge system ([intel_powerclamp docs](https://docs.kernel.org/7.2/_sources/admin-guide/thermal/intel_powerclamp.rst.txt)). It caps injected idle with `max_idle` (default 50%).

Idle injection uses SCHED_FIFO threads, so it interacts with [[CPU Scheduling]] and real-time work; see [[PREEMPT_RT and Real-Time Linux]].

#### **Firmware and Hardware Throttling - TCC, TM2 and Shutdown**

Below the OS, Intel CPUs carry their own thermal controller:

- **TM1** "controls the processor's temperature by modulating the duty cycle of the processor clock"; **TM2** instead reduces "the operating frequency and voltage", which gives better performance for the same power reduction; **Adaptive Thermal Monitor**, on a subset of TM2 CPUs, can step through several operating points rather than one fixed target ([SDM p.486](https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol3/o_fe12b1e2a880e0ce-486.html), [SDM p.488](https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol3/o_fe12b1e2a880e0ce-488.html)).
- These engage at the **TCC activation temperature**, near **Tjunction max**, which Intel says "usually is between 100°C-110°C"; if throttling can't hold the temperature the CPU "will automatically shut down to prevent permanent damage" ([Intel support](https://www.intel.com/content/www/us/en/support/articles/000005597/processors.html)).
- The thermal sensor can raise a **thermal interrupt** through the local APIC's thermal LVT entry, programmed by `IA32_THERM_INTERRUPT`, to be handled by the OS or SMM ([SDM p.488](https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol3/o_fe12b1e2a880e0ce-488.html)); see [[Interrupts and Exceptions]].

**TCC offset.** `MSR_IA32_TEMPERATURE_TARGET` holds the default activation temperature and an offset in °C; the `intel_tcc_cooling` cooling device writes the offset so the CPU throttles earlier ([patch](https://lore.kernel.org/r/20210115094744.21156-1-rui.zhang@intel.com)). Example: Tjmax 100°C, offset 10 means hardware throttles at 90°C. DPTF platforms expose the same knob as `tcc_offset_degree_celsius` ([DPTF docs](https://www.kernel.org/doc/html/v7.4-rc2/driver-api/thermal/intel_dptf.html)). Why lower it? A thin laptop's skin may hit its limit long before the die reaches 100°C, and hardware throttling reacts far faster than any OS governor.

**Counting throttle events.** Linux counts every time the thermal status flag in `MSR_IA32_THERM_STATUS` or `MSR_IA32_PACKAGE_THERM_STATUS` goes from 0 to 1 ([intel_thermal_throttle](https://kernel.org/doc/html/v7.2/admin-guide/thermal/intel_thermal_throttle.html)):

| `/sys/devices/system/cpu/cpuX/thermal_throttle/` | Meaning |
|---|---|
| `core_throttle_count` | Times this core entered thermal throttling since boot |
| `core_throttle_max_time_ms`, `core_throttle_total_time_ms` | Longest and total time throttled |
| `package_throttle_count`, `_max_time_ms`, `_total_time_ms` | The same for the whole package |

The docs advise reading these rather than the MSRs, because the driver clears the sticky log bit for rate limiting.

#### **The Powercap Framework and RAPL**

The **powercap framework** is a tree in sysfs: **control types** at the root (`intel-rapl`, `idle-injection`, `dtpm`), **power zones** below, nested so a parent's limit covers its children ([powercap docs](https://docs.kernel.org/7.3/power/powercap/powercap.html)). RAPL's domains and limits ([intel_rapl.h](https://android.googlesource.com/kernel/common/+/3ec022196c4e/include/linux/intel_rapl.h)):

| Domain | Meaning |
|---|---|
| `package` | Entire package/socket |
| `core` (PP0) | Core power plane |
| `uncore` (PP1) | Graphics uncore on clients |
| `dram` | Memory |
| `psys` (platform) | Whole platform, where supported |

| Limit | Kernel name | Role |
|---|---|---|
| **PL1** | `POWER_LIMIT1`, "aka long term" | Sustained power, averaged over time window 1 (TDP-like) |
| **PL2** | `POWER_LIMIT2`, "aka short term, instantaneous" | Burst power over a short window |
| **PL4** | `POWER_LIMIT4`, "aka max peak power" | Never-exceed peak, no time window |

`PL1_CLAMP` lets the hardware go "below OS request", that is, below the frequency the OS asked for, to honour the limit. Limits can be **locked** by firmware (`PL1_LOCK`), in which case writes from Linux fail. The kernel reaches RAPL through three interfaces: **MSR** (classic), **MMIO** (the processor thermal PCI device on clients) and **TPMI** (newer Xeons) ([intel_rapl.h](https://android.googlesource.com/kernel/common/+/3ec022196c4e/include/linux/intel_rapl.h)).

Each zone exposes ([powercap docs](https://docs.kernel.org/7.3/power/powercap/powercap.html)):

| File | Meaning |
|---|---|
| `name` | e.g. `package-0`, `core`, `dram` |
| `energy_uj`, `max_energy_range_uj` | Energy counter in µJ and where it wraps; root-only since PLATYPUS |
| `constraint_N_name` | `long_term`, `short_term`, `peak_power` on RAPL |
| `constraint_N_power_limit_uw` | The limit in µW (writable) |
| `constraint_N_time_window_us` | Its averaging window in µs ("not applicable to peak power") |
| `constraint_N_max_power_uw` | The most you may set |
| `enabled` | Turn the zone's limits on or off |

Measuring average power is a counter delta, with care for wraparound:

```sh
# package-0 power over one second (run as root)
Z=/sys/class/powercap/intel-rapl:0
E1=$(cat $Z/energy_uj); sleep 1; E2=$(cat $Z/energy_uj)
echo $(( (E2 - E1) / 1000000 )) W    # wrong if the counter wrapped
```

If `energy_uj` reads 1,000,000,000 then 1,012,000,000 one second later, the package used 12 J, so it averaged 12 W. RAPL on most Intel chips reports **modelled** energy from on-die estimates, not a measurement; some server Haswell parts measured through the voltage regulator, a feature later models dropped ([Weaver](https://web.eece.maine.edu/~vweaver/projects/rapl/rapl_support.html)). Capping a package to 45 W is one write: `echo 45000000 > $Z/constraint_0_power_limit_uw`.

**AMD.** Zen's counters are "semi-compatible with RAPL" with different MSR numbers ([Weaver](https://web.eece.maine.edu/~vweaver/projects/rapl/rapl_support.html)); Linux exposes package and core energy through the same `intel-rapl` tree but with no writable limits ([LKML](https://lore.kernel.org/all/20201027072358.13725-2-victording@google.com/T/)). AMD laptops set power limits through firmware instead (AMD PMF, below).

#### **Worked Example - How Long Can a Burst Last**

Take a laptop with PL1 = 28 W over a 28 s window and PL2 = 64 W, idle at 10 W, then a compile starts that would use 64 W. Model RAPL's running average as an exponentially weighted average with time constant $\tau = 28$ s (an approximation: the exact filter is implemented in firmware and not described in the kernel docs):

$$\bar P(t) = P_2 + (\bar P_0 - P_2)\,e^{-t/\tau} \quad\Rightarrow\quad t_{burst} = \tau \ln\frac{P_2 - \bar P_0}{P_2 - P_1}$$

$$t_{burst} = 28 \ln\frac{64 - 10}{64 - 28} = 28 \ln 1.5 \approx 11.4\ \text{s}$$

In plain words: starting from idle, the chip can run at 64 W for roughly 11 seconds before its running average reaches 28 W; after that the controller holds the average at 28 W, so the clocks drop. Starting from an already-busy 20 W average, $28 \ln(44/36) \approx 5.6$ s, so back-to-back bursts get shorter. This is why short benchmarks on laptops look faster than sustained ones, and why "PL1/PL2/tau" tuning is the main lever OEMs pull for thin-and-light performance.

#### **Platform Frameworks - Intel DPTF, AMD PMF and DTPM**

- **Intel DPTF** (Dynamic Platform and Thermal Framework), "a platform level hardware/software solution for power and thermal management" ([DPTF docs](https://www.kernel.org/doc/html/v7.4-rc2/driver-api/thermal/intel_dptf.html)). ACPI devices (`INT3400`, `INTC10A0`...) expose sensors as ordinary thermal zones and the processor thermal device exposes RAPL `power_limits`, `tcc_offset_degree_celsius`, **workload hints** (`workload_type_index`: idle, battery life, sustained, bursty; on Panther Lake bit 4 adds a power/performance classification, see [[Power Management]]), **platform temperature control** (`ptc_N_control/temperature_target` with a `thermal_tolerance` of 0 to 7), and a `power_floor_status` that says the platform can't go any lower without reconfiguration. The docs advise that a single user-space manager, typically **thermald**, own these controls.
- **AMD PMF** (Platform Management Framework). Its Static Power Slider maps the `platform_profile` choices (low-power, balanced, performance) to firmware tables of **SPL** ("Sustained Power Limit"), fast and slow package power limits (fPPT, sPPT) and skin-temperature limits, per AC or battery ([patch, Jul 2022](https://lore.kernel.org/20220712145847.3438544-5-Shyam-sundar.S-k@amd.com/)). The OS picks a mode; firmware enforces the watts.
- **DTPM** (Dynamic Thermal Power Management), from Linaro's Daniel Lezcano, models an SoC as a powercap tree whose leaves are real devices (CPU clusters, GPU). A limit set on a node is split among children by weights on a 1024 scale; in the docs' example a 3200 mW limit on the SoC becomes about 1681 mW for the CPU package and 1519 mW for the other domain ([DTPM docs](https://docs.kernel.org/7.2/_sources/power/powercap/dtpm.rst.txt)). It is built for user space that knows the platform, such as a phone's thermal daemon.

#### **Observing Thermal and Power State**

| Question | Where to look |
|---|---|
| What temperatures and trips exist? | `/sys/class/thermal/thermal_zone*/{type,temp,trip_point_*}`; hwmon (`sensors`) |
| Is a cooling device active? | `/sys/class/thermal/cooling_device*/{type,cur_state,stats/}` |
| Did the CPU throttle itself? | `/sys/devices/system/cpu/cpu*/thermal_throttle/*_count` |
| What power is the package drawing, and what's the cap? | `/sys/class/powercap/intel-rapl:*`; `turbostat`; perf `power/energy-pkg/` events |
| Which governor runs a zone? | `policy`, `available_policies` |
| Trace it | The `thermal` tracepoints (`thermal_temperature`, `cdev_update`, power_allocator's own) with perf or BPF; see [[Kernel Observability and Tracing]] and [[eBPF]] |

## ***Where It Is Now***
---
*As of December 2026, the thermal core is being made more robust (device lifetime, hwmon, device-tree cooling IDs), Intel keeps adding per-platform RAPL, TCC and DPTF features, laptops are gaining real fan control, and at data-centre scale power capping is the standard way to fit more servers into the same megawatts.*

- **Thermal core rework (Linux 7.2).** Rafael Wysocki's June 2026 pull added release callbacks for cooling devices and zones, a dynamically allocated thermal class, `devm_thermal_cooling_device_register()`, one hwmon device per thermal zone instead of per zone type (to fix removal deadlocks), and a 3-cell device-tree cooling specifier whose third cell is a **cooling mechanism ID**. It also added Arrow Lake to `intel_tcc_cooling` and new sensors (i.MX93, Amlogic T7, SpacemiT K1) ([7.2 thermal pull](https://lkml.iu.edu/2606.1/11684.html)).
- **Directed package thermal interrupts (Linux 7.3).** Package-wide thermal interrupts used to hit every core in the package; recent Intel CPUs can direct them to one core, avoiding "needlessly waking up the rest of possibly idle CPU cores" ([Phoronix, Jul 2026](https://phoronix.com/news/Intel-Direct-Pkg-Therm-Linux-73)).
- **Linux 7.4.** Rugged Panther Lake support in both the RAPL powercap driver and `intel_tcc_cooling`, plus an int340x fix for temperatures mis-reported near 0°C ([Phoronix, Oct 2026](https://phoronix.com/news/Linux-7.4-Power-Management)).
- **Hardware workload hints (Linux 7.0).** Panther Lake's "slow" workload hints through the int340x driver let the platform tell the OS whether a sustained workload is power- or performance-bound ([Phoronix](https://phoronix.com/news/linux-7.0-power-management)); the details are in [[Power Management]].
- **Laptop fans become controllable.** Framework 13 gained fan target speed and per-sensor fan temperature thresholds through the ChromeOS EC driver in Linux 7.0, following hwmon semantics ([Phoronix, Feb 2026](https://phoronix.com/news/framework-13-fan-target)). Much laptop fan control still lives in embedded-controller firmware the OS can only nudge.
- **Fleet-scale capping.** Google's **Thunderbolt** caps power by throttling batch tasks with the kernel's CPU bandwidth control (the CFS quota behind [[Containers, Namespaces and cgroups|cgroup]] CPU limits) rather than by RAPL, protecting serving tasks and enabling 9 to 25% power oversubscription "where none was previously possible" ([OSDI '20](https://www.usenix.org/conference/osdi20/presentation/li-shaohong)). Meta reports about 20% average oversubscription across its fleet from rack power budgeting, and at OSDI '26 described predicting power for new hardware generations before telemetry exists ([OSDI '26](https://www.usenix.org/conference/osdi26/presentation/li-ruihao)). For accelerators the same idea runs per GPU; see [[GPU Power, Thermals and Power Smoothing]].

## ***Trade-offs & Open Problems***
---
*Every thermal decision trades performance now against headroom later, and every power cap trades throughput against safety margin. The hard problems are who controls the knobs (OS, firmware or embedded controller), how accurate the power models are, and how to cap at fleet scale without hurting latency-sensitive work.*

| Choice | Gain | Cost |
|---|---|---|
| `step_wise` | Simple, stable, needs no power model | Slow; no idea how much each step saves; can't balance several heat sources |
| `power_allocator` | Shares a budget across CPU and GPU by need | Needs accurate power models and tuned PID constants; dislikes irregular updates |
| Frequency capping (cpufreq cooling) | Fine-grained, quadratic power savings | Can't stop leakage; stuck if lowest OPP is still too hot |
| Idle injection | Removes leakage; hits exact budgets | Adds latency jitter; SCHED_FIFO threads fight real-time tasks |
| Firmware throttling (TCC, RAPL) | Microsecond reaction, always on | Opaque to the OS; limits may be locked; behaviour varies by firmware |
| Long PL2 / tau | Snappy bursts, good short benchmarks | Hotter chassis, noisier fans, slower sustained runs |
| RAPL energy counters | Cheap per-domain energy | Modelled, not measured, on most parts; side-channel risk; root-only |
| Cap with CPU bandwidth (Thunderbolt) | Hardware-agnostic, task-aware | Indirect: watts follow CPU time only roughly |

Open problems:

- **Split control.** On x86 laptops, the OS, BIOS/DPTF tables, AMD PMF firmware and the embedded controller all touch the same limits. Diagnosing "why is it slow when warm" means reading RAPL, TCC, throttle counters and firmware policy together.
- **Model accuracy.** power_allocator and DTPM are only as good as the per-device power numbers; on x86 hybrids even the scheduler's energy model is artificial (see [[Power Management]]).
- **Skin versus junction.** Users feel the case, not the die. Good skin-temperature models need platform sensors and firmware data that vary per chassis.
- **Side channels.** PLATYPUS showed energy readings leak data; restricting them hurts monitoring tools, and filtering adds noise to legitimate measurement.
- **Fleet capping and tail latency.** Caps that slow the whole socket hurt latency-critical services; task-aware capping needs priorities the hardware doesn't know about, and AI clusters with synchronised power swings add their own problems.

## ***Resources***
---
*Start with the kernel's thermal sysfs-api and powercap pages, then the power_allocator and idle-cooling docs. For history read the 2008 OLS paper and the 2013 powercap posting; for today follow Wysocki's thermal pulls and Phoronix's per-release coverage.*

**Kernel documentation**
- [Generic Thermal Sysfs driver How To](https://kernel.org/doc/html/next/driver-api/thermal/sysfs-api.html), [sysfs-class-thermal ABI](https://kernel.org/doc/Documentation/ABI/testing/sysfs-class-thermal), [thermal driver-api index (7.3)](https://kernel.org/doc/html/v7.3-rc1/driver-api/thermal/index.html).
- [Power allocator governor](https://www.kernel.org/doc/html/latest/.doctrees/driver-api/thermal/power_allocator.doctree), [CPU Idle Cooling](https://docs.kernel.org/7.2/_sources/driver-api/thermal/cpu-idle-cooling.rst.txt), [Intel Powerclamp](https://docs.kernel.org/7.2/_sources/admin-guide/thermal/intel_powerclamp.rst.txt).
- [Intel thermal throttle events](https://kernel.org/doc/html/v7.2/admin-guide/thermal/intel_thermal_throttle.html), [Intel DPTF sysfs](https://www.kernel.org/doc/html/v7.4-rc2/driver-api/thermal/intel_dptf.html).
- [Power Capping Framework](https://docs.kernel.org/7.3/power/powercap/powercap.html), [DTPM](https://docs.kernel.org/7.2/_sources/power/powercap/dtpm.rst.txt).

**Source code and patches**
- [intel_rapl.h](https://android.googlesource.com/kernel/common/+/3ec022196c4e/include/linux/intel_rapl.h), [gov_step_wise.c](https://gbmc.googlesource.com/linux/+/refs/heads/master/drivers/thermal/gov_step_wise.c).
- [Generic thermal sysfs driver, 2008](https://lkml.iu.edu/hypermail/linux/kernel/0801.2/0519.html), [powercap and RAPL, 2013](https://lwn.net/Articles/569535), [power_allocator series, 2015](https://lore.kernel.org/all/20150202154450.GA8092@e104805/T/), [TCC cooling, 2021](https://lore.kernel.org/r/20210115094744.21156-1-rui.zhang@intel.com), [AMD RAPL, 2020](https://lore.kernel.org/all/20201027072358.13725-2-victording@google.com/T/), [AMD PMF static slider, 2022](https://lore.kernel.org/20220712145847.3438544-5-Shyam-sundar.S-k@amd.com/).

**Papers and vendor documents**
- [Thermal Management in User Space](https://www.kernel.org/doc/ols/2008/ols2008v2-pages-227-234.pdf): Thomas and Zhang, OLS 2008.
- [Thunderbolt](https://www.usenix.org/conference/osdi20/presentation/li-shaohong): Google, OSDI 2020. [Hardware Lifecycle-Aware Power Planning](https://www.usenix.org/conference/osdi26/presentation/li-ruihao): Meta, OSDI 2026.
- Intel SDM thermal monitoring ([p.486](https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol3/o_fe12b1e2a880e0ce-486.html), [p.488](https://xem.github.io/minix86/manual/intel-x86-and-64-manual-vol3/o_fe12b1e2a880e0ce-488.html)), [Intel on Tjunction max](https://www.intel.com/content/www/us/en/support/articles/000005597/processors.html), [RAPL energy reporting guidance (PLATYPUS)](https://intel.com/content/www/us/en/develop/articles/software-security-guidance/advisory-guidance/running-average-power-limit-energy-reporting.html).
- [Vince Weaver's RAPL support table](https://web.eece.maine.edu/~vweaver/projects/rapl/rapl_support.html): which kernel exposes RAPL on which CPU, and accuracy caveats.

**2026 mailing lists and news**
- [Thermal control updates for 7.2-rc1](https://lkml.iu.edu/2606.1/11684.html).
- Phoronix: [directed package thermal interrupts (7.3)](https://phoronix.com/news/Intel-Direct-Pkg-Therm-Linux-73), [7.4 PM](https://phoronix.com/news/Linux-7.4-Power-Management), [7.0 PM and slow hints](https://phoronix.com/news/linux-7.0-power-management), [Framework 13 fan control](https://phoronix.com/news/framework-13-fan-target).

## ***Related Notes***
---
*Thermal management steers the same DVFS and idle machinery as power management, interrupts and drivers deliver its events, and cgroups and GPUs carry the same ideas to fleets and accelerators.*

- [[Power Management]] — cpuidle, cpufreq, EPP and the energy model that cooling devices and power limits act through.
- [[CPU Scheduling]] — Where throttled capacity shows up, and how idle-injection threads compete with tasks.
- [[Interrupts and Exceptions]] — The thermal LVT interrupt and directed package thermal interrupts.
- [[Device Drivers and the Driver Model]] — Cooling-device and sensor drivers, devres registration.
- [[Kernel Observability and Tracing]] — Thermal tracepoints, turbostat and perf RAPL events.
- [[Containers, Namespaces and cgroups]] — CPU bandwidth control used for task-aware fleet power capping.
- [[PREEMPT_RT and Real-Time Linux]] — Why idle injection and throttling are hard on real-time workloads.
- [[Confidential Computing]] — SGX and the PLATYPUS energy side channel.
- [[Boot Process]] — ACPI tables (thermal zones, DPTF) and device trees that describe sensors and cooling maps.
- [[GPU Power, Thermals and Power Smoothing]] — Power capping and thermals on GPUs, from the GPU Programming area.
