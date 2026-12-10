---
tags:
  - operating-systems
  - foundations
  - timekeeping
  - timers
status: complete
sources:
  - https://docs.kernel.org/timers/highres.html
  - https://docs.kernel.org/7.1/_sources/timers/no_hz.rst.txt
  - https://github.com/torvalds/linux/blob/master/Documentation/timers/timekeeping.rst
  - https://github.com/torvalds/linux/blob/master/Documentation/timers/hrtimers.rst
  - https://github.com/torvalds/linux/blob/master/kernel/time/timer.c
  - https://github.com/torvalds/linux/blob/master/include/linux/timekeeper_internal.h
  - https://man7.org/linux/man-pages/man7/time_namespaces.7.html
  - https://man7.org/linux/man-pages/man2/pr_set_timerslack.2const.html
  - https://man7.org/linux/man-pages/man7/vdso.7.html
  - https://blog.acolyer.org/2015/11/23/hashed-and-hierarchical-timing-wheels/
  - https://lkml.indiana.edu/0610.0/0222.html
  - https://www.osnews.com/story/17768/linux-kernel-2621-released/
  - https://lwn.net/Articles/549580
  - https://lkml.iu.edu/hypermail/linux/kernel/1606.1/03947.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1606.3/00404.html
  - https://git.yoctoproject.org/linux-yocto-4.8/log/kernel/time/timer.c?h=v4.8-rc2
  - https://lkml.iu.edu/hypermail/linux/kernel/2001.3/05499.html
  - https://lkml.iu.edu/2001.1/06552.html
  - https://lkml.iu.edu/2403.1/01855.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2506.3/03459.html
  - https://patchew.org/linux/175365569231.581055.7096435229102369205.tglx@xen13/
  - https://lkml.iu.edu/2606.0/08165.html
  - https://lkml.iu.edu/2602.3/01221.html
  - https://lkml.iu.edu/2604.1/07272.html
  - https://lkml.iu.edu/2604.1/05732.html
  - https://lkml.iu.edu/2604.0/10420.html
created: 2026-12-09
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Jobs - Reading Time and Waking Up Later|Two Jobs - Reading Time and Waking Up Later]]
    - [[#The Clocks a Program Can Ask For|The Clocks a Program Can Ask For]]
    - [[#Jiffies, HZ and the Tick|Jiffies, HZ and the Tick]]
    - [[#Data Structures for Timers|Data Structures for Timers]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Layers at a Glance|The Layers at a Glance]]
    - [[#Clocksources - Turning Cycles Into Nanoseconds|Clocksources - Turning Cycles Into Nanoseconds]]
    - [[#The Timekeeper and the vDSO|The Timekeeper and the vDSO]]
    - [[#Clock Event Devices|Clock Event Devices]]
    - [[#hrtimers - the Precise Path|hrtimers - the Precise Path]]
    - [[#The Timer Wheel - the Cheap Path|The Timer Wheel - the Cheap Path]]
    - [[#Tickless Operation - NO_HZ|Tickless Operation - NO_HZ]]
    - [[#Timer Slack and Batching|Timer Slack and Batching]]
    - [[#Time Namespaces|Time Namespaces]]
    - [[#What It Costs - Measured on a Cloud VM|What It Costs - Measured on a Cloud VM]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An OS has to answer two questions about time all day long: "what time is it?" and "wake me up at time T". Linux answers the first with a clocksource (a free-running hardware counter) plus a timekeeper that turns counts into nanoseconds, and the second with programmable clock event hardware driving two timer systems: precise hrtimers and a cheap, deliberately sloppy timer wheel.*

- **Reading time:** a **clocksource** such as the x86 TSC counts cycles; the kernel converts cycles to nanoseconds with one multiply and one shift, `ns ≈ (cycles × mult) >> shift`, and NTP steers time by adjusting `mult`, not the counter ([timekeeping.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/timekeeping.rst)). The **vDSO** lets `clock_gettime()` do this in user space without a system call (about 32 ns versus about 147 ns through the syscall on the VM this note was written on).
- **Waking up later:** a **clock event device** (local APIC timer, TSC deadline, Arm generic timer) is told "interrupt me at T". **hrtimers** keep precise timers in a time-ordered red-black tree; the **timer wheel** holds the far more numerous timeouts (network, disk I/O), which are almost always cancelled before they fire, so it trades precision for O(1) insert and delete ([hrtimers.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/hrtimers.rst), [timer.c](https://github.com/torvalds/linux/blob/master/kernel/time/timer.c)).
- **The tick is optional now.** The old periodic interrupt (HZ = 100 to 1000 per second) still drives the wheel and scheduler accounting when a CPU is busy, but **NO_HZ** stops it on idle CPUs and, with `nohz_full`, on CPUs running one task ([NO_HZ docs](https://docs.kernel.org/7.1/_sources/timers/no_hz.rst.txt)).
- **Containers get their own clocks:** time namespaces offset `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME` (not wall-clock time) so a checkpointed container can move hosts without its clocks jumping ([time_namespaces(7)](https://man7.org/linux/man-pages/man7/time_namespaces.7.html)).
- **Where it is now (Dec 2026):** Linux 7.1 overhauled hrtimers so the scheduler's high-resolution tick (**HRTICK**) can be on by default, cutting clock reprogramming in a hackbench run from about 2,500 to about 100 per second and hackbench time by about 42% ([cover letter, Feb 2026](https://lkml.iu.edu/2602.3/01221.html), [7.1 pull](https://lkml.iu.edu/2604.1/07272.html)); the clocksource watchdog was rewritten; and **auxiliary clocks** (Linux 6.17) give PTP hardware clocks their own lock-free, vDSO-readable timekeepers.

## ***The Problem***
---
*Hardware gives the kernel only counters that tick and timers that can raise an interrupt. Everything else (wall-clock time, sleeping, timeouts, scheduler slices, NTP correction) has to be built on top, fast enough to call millions of times a second and cheap enough not to wake an idle CPU for nothing.*

Consider what needs time on a busy server:

| Who | Needs | How often | Precision needed |
|---|---|---|---|
| Tracing, logging, databases | Read the current time | Millions per second | Nanoseconds, never going backwards |
| TCP retransmit, disk I/O, watchdogs | A timeout that is usually cancelled | Hundreds of thousands per second | Roughly right; late is fine, early is not |
| `nanosleep`, audio, real-time control loops | Wake at an exact moment | Thousands per second | Microseconds |
| The scheduler ([[CPU Scheduling]]) | Preempt a task when its slice ends | Every context switch | Sub-millisecond |
| Laptops and phones | Sleep as long as possible | Always | Fewer interrupts beats precision |

These pull in different directions. A single sorted structure is precise but costs O(log n) per operation, which is too much for timeouts that are created and destroyed constantly. A periodic tick is simple but wakes every CPU hundreds of times a second even when there is nothing to do; the kernel's NO_HZ docs note that a mainframe running 1,500 guest OSes "might find that half of its CPU time was consumed" by unneeded ticks ([NO_HZ docs](https://docs.kernel.org/7.1/_sources/timers/no_hz.rst.txt)). Hardware adds its own problems: counters that wrap, counters that stop in deep idle states, counters that differ between CPUs or change speed with frequency scaling ([[Power Management]]), and virtual machines where reading or programming a timer can cost a trap to the hypervisor ([[Time in Virtual Machines]]).

## ***Foundations***
---
*Four ideas carry the rest of the note: reading time and setting alarms are separate jobs with separate hardware, user programs choose among several clocks that differ in whether they jump, the tick is just one periodic alarm, and the choice of data structure decides what timers cost.*

#### **Two Jobs - Reading Time and Waking Up Later**
The kernel's own docs put it in one sentence: "the clock source provides the basic timeline, whereas clock events shoot interrupts on certain points on this timeline" ([timekeeping.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/timekeeping.rst)).

| | Clocksource | Clock event device |
|---|---|---|
| Question it answers | Where are we on the timeline? | Interrupt me at time T |
| Hardware examples | x86 TSC, HPET counter, ACPI PM timer, Arm `CNTVCT`, `kvm-clock` | Local APIC timer, TSC-deadline MSR, HPET comparator, Arm generic timer |
| Key property | Monotonic, high resolution, stable rate, never misses cycles | Can fire an interrupt; ideally one per CPU |
| Kernel users | Timekeeping, `clock_gettime()`, `sched_clock()` | hrtimers, the tick, the timer wheel |

#### **The Clocks a Program Can Ask For**
POSIX `clock_gettime()` takes a clock ID. The ones that matter:

| Clock | Counts | Jumps? | Use it for |
|---|---|---|---|
| `CLOCK_REALTIME` | Wall-clock time since 1970 | Yes: stepped by `settimeofday`, NTP, leap seconds | Timestamps other machines will read |
| `CLOCK_MONOTONIC` | Time since boot, excluding suspend | Never backwards; rate slewed by NTP | Timeouts, durations |
| `CLOCK_MONOTONIC_RAW` | Like monotonic, but never NTP-adjusted | No | Measuring the hardware oscillator itself |
| `CLOCK_BOOTTIME` | Monotonic plus time spent suspended | No | "How long has this device been up" |
| `CLOCK_TAI` | International Atomic Time | No leap seconds | PTP and time-sensitive networking |
| `*_COARSE` variants | Last tick's value | Same as parent | Very cheap reads where ms precision is enough |
| `CLOCK_AUX` + n (6.17+) | Independently steered clocks, up to 8 | Set by their own owner | Following a PTP hardware clock |

Why the distinction matters for distributed systems is covered in [[Time and Clocks]]; how the wall clock is disciplined over the network is in [[Clock Synchronization]].

#### **Jiffies, HZ and the Tick**
The **tick** is a periodic interrupt at `HZ` per second (typically 100, 250 or 1000). Each tick increments the global counter `jiffies`, runs expired timer-wheel timers, charges the running task for its CPU time and lets RCU and the scheduler do housekeeping ([[Interrupts and Exceptions]]). At HZ = 250 a jiffy is 4 ms, which is exactly the resolution `clock_getres(CLOCK_MONOTONIC_COARSE)` reported on the VM this note was written on. Jiffies are cheap to compare but coarse, so anything precise uses nanosecond `ktime_t` values instead.

#### **Data Structures for Timers**
The classic analysis is Varghese and Lauck's 1987 paper on timing wheels, which compares timer structures by the cost of start, stop and per-tick work ([summary](https://blog.acolyer.org/2015/11/23/hashed-and-hierarchical-timing-wheels/)):

| Structure | Start | Stop | Per tick | Good for |
|---|---|---|---|---|
| Unordered list | O(1) | O(1) | O(n) | Almost nothing |
| Sorted list | O(n) | O(1) | O(1) | Few timers |
| Balanced tree / heap | O(log n) | O(log n) | O(1) | Precise expiry, moderate counts |
| Simple timing wheel (one slot per tick) | O(1) | O(1) | O(1) | Bounded intervals, lots of memory |
| Hierarchical wheels | O(1) | O(1) | O(1) amortised, plus migrating between wheels | Many timers over a wide range |

The paper's hierarchical example covers 100 days at one-second resolution with four small wheels (100 days, 24 hours, 60 minutes, 60 seconds): 244 slots instead of 8.64 million. Linux uses both ends of this table: a hierarchical wheel for timeouts and a red-black tree for precise timers.

## ***How We Got Here***
---
*Linux started with one tick-driven wheel for everything. Precise timers, power-hungry idle ticks and multicore scaling each forced a split, so today time is a stack of separate layers, most of them built by Thomas Gleixner's linutronix group with the real-time Linux effort.*

```mermaid
timeline
    title Linux timekeeping and timers
    1987 : Hashed and hierarchical timing wheels (Varghese and Lauck)
    2006 : hrtimers, red-black tree in nanoseconds (2.6.16)
         : Generic clocksource layer, GTOD (2.6.18)
    2007 : Clock events, high-res mode, idle dynticks (2.6.21)
    2008 : Per-thread timer slack (2.6.28)
    2013 : NO_HZ_FULL, tickless while running (3.10)
    2016 : Non-cascading timer wheel (4.8)
    2020 : y2038-ready 32-bit base and time namespaces (5.6)
    2024 : Timer migration pull model (6.9)
    2025 : Auxiliary clocks for PTP (6.17)
    2026 : hrtimer overhaul, HRTICK by default, watchdog rewrite (7.1)
```

- **One wheel for everything.** The classic kernel kept all timers in a five-level cascading wheel (vectors `tv1` to `tv5`) driven by the tick. As time advanced, timers were moved ("cascaded") from coarse outer vectors into finer inner ones, an operation the 2016 rewrite called potentially "unbound" ([non-cascading changelog](https://lkml.iu.edu/hypermail/linux/kernel/1606.1/03947.html)).
- **Precise timers split off (2006).** The hrtimer authors tried for a long time to bolt high resolution onto the wheel and gave up: the wheel was "tightly coded" around jiffies and 32-bit assumptions, cascading added unpredictable O(N) delays, and readjusting absolute `CLOCK_REALTIME` timers on every `settimeofday` was a mess. They chose a red-black tree in 64-bit nanoseconds instead ([hrtimers.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/hrtimers.rst)).
- **Hardware abstraction and dynticks (2006 to 2007).** The generic clocksource layer (GTOD) moved timekeeping out of architecture code in 2.6.18. Gleixner's 21-patch series added **clock event devices**, a high-resolution mode that switches off the periodic tick in favour of a per-CPU hrtimer, and **dynamic ticks** that stop the tick on idle CPUs ([highres design notes](https://docs.kernel.org/timers/highres.html), [patch set, Oct 2006](https://lkml.indiana.edu/0610.0/0222.html)). Dynticks shipped in 2.6.21, initially only on x86 ([OSnews, Apr 2007](https://www.osnews.com/story/17768/linux-kernel-2621-released/)).
- **Batching for power (2008).** Per-thread **timer slack** (2.6.28) lets the kernel fire user timers up to 50 µs late by default so nearby wakeups merge ([PR_SET_TIMERSLACK(2const)](https://man7.org/linux/man-pages/man2/pr_set_timerslack.2const.html)).
- **Tickless while running (2013).** `NO_HZ_FULL` in 3.10 stops the tick even on a CPU running a single task, for HPC and real-time isolation ([LWN, May 2013](https://lwn.net/Articles/549580)).
- **The wheel stops cascading (2016).** Gleixner measured laptops, workstations and web servers and found "the vast majority of the timer wheel timers are canceled or rearmed before expiration", so he dropped cascading entirely and let precision fall with distance instead ([changelog](https://lkml.iu.edu/hypermail/linux/kernel/1606.1/03947.html)). The commit landed in July 2016 ([kernel log](https://git.yoctoproject.org/linux-yocto-4.8/log/kernel/time/timer.c?h=v4.8-rc2)).
- **2038 and containers (2020).** After years of `time64` work, 5.6 was the first kernel that "can serve as a base for a 32-bit system designed to run beyond year 2038", given 64-bit `time_t` user space ([y2038 pull](https://lkml.iu.edu/hypermail/linux/kernel/2001.3/05499.html)). The same release added time namespaces from Andrei Vagin and Dmitry Safonov, built for checkpoint/restore ([tip commit](https://lkml.iu.edu/2001.1/06552.html)).
- **Scaling and precision again (2024 to 2026).** The pull model for timer migration (6.9), auxiliary clocks (6.17) and the 7.1 hrtimer overhaul are covered under [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*Follow the layers bottom up: a counter becomes nanoseconds, nanoseconds become the clocks programs read, and a programmable interrupt becomes the two timer systems, with NO_HZ deciding when the periodic tick is needed at all.*

#### **The Layers at a Glance**

```mermaid
flowchart TB
    subgraph HW["Hardware"]
        CNT["Counter<br/>(TSC, Arm CNTVCT, HPET)"]
        EVT["Per-CPU timer<br/>(APIC / TSC deadline, Arm timer)"]
    end
    subgraph READ["Reading time"]
        CS["Clocksource<br/>cycles to ns: mult, shift"]
        TK["Timekeeper<br/>MONOTONIC, REALTIME, BOOTTIME, TAI, AUX"]
        VD["vDSO data page<br/>clock_gettime() in user space"]
    end
    subgraph WAKE["Waking up"]
        CE["Clock event device<br/>'interrupt me at T'"]
        HR["hrtimers<br/>red-black tree, ns"]
        TICK["Tick (an hrtimer)<br/>jiffies, accounting, RCU"]
        WH["Timer wheel<br/>timeouts, jiffies"]
    end
    CNT --> CS --> TK --> VD
    TK -->|"expiry times"| HR
    EVT --> CE --> HR
    HR --> TICK --> WH
```

Once a CPU switches to high-resolution mode, the tick itself is just one more hrtimer ([highres design notes](https://docs.kernel.org/timers/highres.html)).

#### **Clocksources - Turning Cycles Into Nanoseconds**
A clocksource is "a monotonic, atomic counter" of `n` bits that wraps to 0 ([timekeeping.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/timekeeping.rst)). Each registers a quality rating, and the kernel picks the best one; on this VM the list was `tsc kvm-clock` with `tsc` selected (`/sys/devices/system/clocksource/clocksource0/`). Conversion must be fast, so it avoids division:

$$
\text{ns} \approx \frac{\Delta\text{cycles} \times \text{mult}}{2^{\text{shift}}}
$$

*In plain English: multiply the number of cycles since the last update by a fixed-point "nanoseconds per cycle" and shift the result right, which is a cheap division by a power of two.*

**Worked example.** A 2.1 GHz TSC lasts 0.476 ns per cycle. With `shift = 24`, `mult` $= 2^{24} \times 10^9 / (2.1 \times 10^9) \approx 7{,}989{,}150$. A delta of 2,100,000 cycles gives $2{,}100{,}000 \times 7{,}989{,}150 \gg 24 = 999{,}999$ ns, one millisecond to within a nanosecond.

Two more details matter:

- **Wraparound.** A 32-bit counter at 100 MHz wraps after about 43 seconds, so each clocksource carries a `mask` and the timekeeper must read it often enough to see every wrap ([timekeeping.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/timekeeping.rst)).
- **Distrust.** The TSC has historically stopped in deep C-states, varied with frequency and differed between sockets. The **clocksource watchdog** compares it periodically with a reference (HPET or ACPI PM timer) and demotes it if they disagree; this is the code Linux 7.1 rewrote ([7.1 pull](https://lkml.iu.edu/2604.1/07272.html)).

`sched_clock()` is a separate, even faster nanosecond counter for the scheduler and printk timestamps. It may drift between CPUs and may reset in suspend, because speed matters more than agreement there ([timekeeping.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/timekeeping.rst)).

#### **The Timekeeper and the vDSO**
The **timekeeper** holds the conversion state and the offsets that turn one running count into every clock. Its hot part, `struct tk_read_base` (clocksource pointer, `mask`, `cycle_last`, NTP-adjusted `mult`, `shift`, base time), is "56 byte on 64 bit. Together with a seqcount it occupies a single 64byte cache line" ([timekeeper_internal.h](https://github.com/torvalds/linux/blob/master/include/linux/timekeeper_internal.h)). `CLOCK_REALTIME`, `CLOCK_BOOTTIME`, `CLOCK_TAI` and the auxiliary clocks are `CLOCK_MONOTONIC` plus an offset (`offs_real`, `offs_boot`, `offs_tai`, `offs_aux`).

A read is lock-free and retries if an update raced with it:

```c
do {
    seq   = read_seqcount_begin(&tk_core.seq);   /* even = stable */
    base  = tk->tkr_mono.base;
    nsecs = ((clocksource_read() - tk->tkr_mono.cycle_last) & mask)
              * tk->tkr_mono.mult >> tk->tkr_mono.shift;
} while (read_seqcount_retry(&tk_core.seq, seq)); /* writer moved it: retry */
return base + nsecs;
```

*In plain words: note the sequence number, read the counter and convert the cycles since the last update, then check the sequence number did not change; if a writer was updating, just try again. Readers never block writers.* (Simplified from [timekeeping.c](https://github.com/torvalds/linux/blob/master/kernel/time/timekeeping.c).)

The kernel copies the same fields into a page mapped read-only into every process, so the **vDSO** runs this loop in user space whenever the clocksource can be read there (TSC, Arm `CNTVCT`, `kvm-clock`). If it can't, every `clock_gettime()` becomes a real system call ([vdso(7)](https://man7.org/linux/man-pages/man7/vdso.7.html), [[System Calls and the User-Kernel Boundary]]). NTP discipline (`adjtimex`) adjusts `mult` slightly so time is slewed smoothly rather than stepped ([[Clock Synchronization]]).

#### **Clock Event Devices**
A clock event device is the reverse of a clocksource: it takes a time and programs hardware to interrupt then, using the same mult/shift arithmetic ([timekeeping.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/timekeeping.rst)). Devices are per-CPU (local APIC, TSC deadline, Arm generic timer) or system-wide (HPET). Some per-CPU timers stop in deep idle states; then a global **broadcast** device wakes sleeping CPUs on their behalf, which is why the original patches disabled high-res mode on i386 SMP machines "whose local APIC stops in C3" ([patch set, 2006](https://lkml.indiana.edu/0610.0/0222.html)).

Since 7.1, a device can run in **coupled** mode: the TSC deadline is computed straight from `CLOCK_MONOTONIC` using the timekeeper's own conversion factors, instead of reading time, converting it and converting back ([7.1 pull](https://lkml.iu.edu/2604.1/07272.html)).

#### **hrtimers - the Precise Path**
hrtimers keep every timer in a per-CPU, per-clock red-black tree ordered by absolute expiry in nanoseconds (`ktime_t`). The earliest timer decides when the clock event device fires; its interrupt handler runs everything that has expired, then programs the device for the new earliest timer ([highres design notes](https://docs.kernel.org/timers/highres.html)).

Because expiry is stored as an absolute time on a specific clock, changing the wall clock no longer means pulling every timer out and re-inserting it: "the clock can simply be set without having to touch the rbtree" ([hrtimers.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/hrtimers.rst)).

Users include `nanosleep`, `clock_nanosleep`, POSIX timers, `timerfd`, `itimer`, the scheduler's HRTICK and many drivers. Under [[PREEMPT_RT and Real-Time Linux|PREEMPT_RT]], callbacks run in softirq context unless marked `HRTIMER_MODE_HARD`.

#### **The Timer Wheel - the Cheap Path**
`timer_list` timers (`mod_timer()`, `timer_delete()`) live in a per-CPU hierarchical wheel indexed by jiffies. Its design is explained in its own source comment: "the vast majority of timeout timers (networking, disk I/O ...) are canceled before expiry. If the timeout expires it indicates that normal operation is disturbed, so it does not matter much whether the timeout comes with a slight delay" ([timer.c](https://github.com/torvalds/linux/blob/master/kernel/time/timer.c)).

- 8 or 9 **levels** (`LVL_DEPTH`; 9 when HZ > 100), each with 64 **buckets** (`LVL_BITS = 6`).
- Each level is 8 times coarser than the one below (`LVL_CLK_SHIFT = 3`).
- A timer goes in the level that fits its distance, rounded **up** to that level's granularity, so it never fires early. It stays in that bucket until it fires or is cancelled: no cascading.
- Timers beyond the last level are clamped to the maximum; the comment notes the longest real timeout seen was about 5 days (connection tracking).
- A bitmap of non-empty buckets makes "when is the next timer?" cheap, which NO_HZ needs ([changelog](https://lkml.iu.edu/hypermail/linux/kernel/1606.1/03947.html)).

| Level (HZ = 1000) | Granularity | Range |
|---|---|---|
| 0 | 1 ms | 0 to 63 ms |
| 1 | 8 ms | 64 to 511 ms |
| 2 | 64 ms | 0.5 to 4 s |
| 3 | 512 ms | 4 to 32 s |
| 4 | ~4 s | 32 s to ~4 min |
| 5 | ~32 s | ~4 to ~34 min |
| 6 | ~4 min | ~34 min to ~4 h |
| 7 | ~34 min | ~4 h to ~1 day |
| 8 | ~4 h | ~1 to ~12 days |

The bucket index is computed like this:

```c
static inline unsigned calc_index(unsigned long expires, unsigned lvl,
                                  unsigned long *bucket_expiry)
{
    expires = (expires >> LVL_SHIFT(lvl)) + 1;     /* round UP to level granularity */
    *bucket_expiry = expires << LVL_SHIFT(lvl);
    return LVL_OFFS(lvl) + (expires & LVL_MASK);  /* which of the 64 buckets */
}
```

*In plain words: drop the low bits the level can't represent, add one so the timer can only be late, and use the next six bits to pick the bucket.* ([timer.c](https://github.com/torvalds/linux/blob/master/kernel/time/timer.c))

**Worked example.** HZ = 1000, wheel clock at jiffy 0, a 5-second timeout (5,000 jiffies). That is beyond level 2's reach (4,095), so it goes in level 3 with 512-jiffy granularity. $\lfloor 5000/512 \rfloor + 1 = 10$, so the bucket expires at $10 \times 512 = 5{,}120$ jiffies: **120 ms late**. A 100 ms timeout lands in level 1 (8 ms granularity) and fires at 104 ms, 4 ms late. The worst case is one granularity step, a 12.5% error for a timer just inside a level ([changelog](https://lkml.iu.edu/hypermail/linux/kernel/1606.1/03947.html)). For a TCP retransmit or I/O timeout, that error is invisible; for anything that needs precision, use an hrtimer.

**Where timers run.** Since 6.9 each CPU keeps separate wheels for **pinned** timers (must run here) and **global** ones (may run anywhere). An idle CPU hands its global timers to a hierarchy of groups of eight CPUs, where one busy "migrator" per group expires them. Queueing no longer has to guess which CPU will be awake, and Intel reported fully powering down one die of a multi-die socket in a mostly idle system for the first time ([6.9 timers pull](https://lkml.iu.edu/2403.1/01855.html)).

#### **Tickless Operation - NO_HZ**
On an idle CPU, the kernel looks up the next hrtimer and the next wheel bucket, programs the clock event device for that moment and stops the tick; on wakeup it catches `jiffies` up ([highres design notes](https://docs.kernel.org/timers/highres.html)). The three modes:

| Mode | Tick stops when | Cost |
|---|---|---|
| `CONFIG_HZ_PERIODIC` | Never | Wasted wakeups and power |
| `CONFIG_NO_HZ_IDLE` (default) | The CPU is idle | Slightly slower idle entry and exit |
| `CONFIG_NO_HZ_FULL` + `nohz_full=` | Idle, or one runnable task | Costlier user/kernel transitions; a residual tick about once a second; a housekeeping CPU keeps time |

([NO_HZ docs](https://docs.kernel.org/7.1/_sources/timers/no_hz.rst.txt); the isolation side is in [[Interrupts and Exceptions]].)

```mermaid
sequenceDiagram
    participant CPU as CPU (going idle)
    participant HR as hrtimers + wheel
    participant CE as Clock event device
    CPU->>HR: Next expiry? (hrtimer tree, wheel bitmap)
    HR-->>CPU: 37 ms from now
    CPU->>CE: Program interrupt in 37 ms, stop tick
    Note over CPU: Deep idle, no 4 ms ticks
    CE-->>CPU: Interrupt (or a device IRQ earlier)
    CPU->>HR: Catch up jiffies, run expired timers
    CPU->>CE: Restart tick if a task is runnable
```

#### **Timer Slack and Batching**
User-space timers are hrtimers with a window: each one may fire anywhere between its expiry and expiry plus the thread's **timer slack**, so the kernel can serve several with one interrupt. The default is 50 µs (inherited from init), it covers `select`, `poll`, `epoll_wait`, `nanosleep`, `clock_nanosleep` and futex waits, and it is not applied to real-time threads ([PR_SET_TIMERSLACK(2const)](https://man7.org/linux/man-pages/man2/pr_set_timerslack.2const.html)). It can be changed per thread with `prctl()` or `/proc/PID/timerslack_ns`. The timer wheel gets the same batching for free from its granularity levels.

#### **Time Namespaces**
A time namespace (`unshare(CLONE_NEWTIME)`, Linux 5.6) applies per-namespace offsets to `CLOCK_MONOTONIC` (and its `_COARSE`/`_RAW` variants) and `CLOCK_BOOTTIME`, affecting `clock_gettime`, `nanosleep`, timers, `timerfd` and `/proc/uptime` ([time_namespaces(7)](https://man7.org/linux/man-pages/man7/time_namespaces.7.html)).

- `CLOCK_REALTIME` is **not** virtualised, because of the complexity and overhead it would add.
- The caller stays outside; its later children enter the new namespace. Offsets are written to `/proc/PID/timens_offsets` as `<clock> <secs> <nanosecs>` (e.g. `monotonic 172800 0`) and can only be set while the namespace has no members; after that, writes fail with `EACCES`.
- The man page's example sets boottime +7 days, and `uptime` inside reports "1 week, 21 hours" while the host still reports 21 hours.

The main user is checkpoint/restore of [[Containers, Namespaces and cgroups|containers]]: a restored process sees its monotonic clock continue from where it was rather than jumping to the new host's uptime.

#### **What It Costs - Measured on a Cloud VM**
Measured on the 4-vCPU KVM guest (Intel Xeon at 2.1 GHz, Linux 6.18, `tsc` clocksource, HZ = 250) this note was written on, two runs each:

| Operation | Cost |
|---|---|
| `clock_gettime(CLOCK_MONOTONIC)` through the vDSO | 31.5 to 32.3 ns |
| Same call forced through `syscall()` | 144 to 150 ns |
| `clock_gettime(CLOCK_MONOTONIC_COARSE)` (vDSO, resolution 4 ms) | 4.0 ns |
| 100 µs `nanosleep`, default 50 µs slack: median overshoot | ~61 µs |
| 100 µs `nanosleep`, slack set to 1 ns: median overshoot | ~11 µs |

```mermaid
xychart-beta
    title "Median nanosleep(100 us) overshoot by timer slack (us)"
    x-axis ["slack 50 us (default)", "slack 1 ns"]
    y-axis "Overshoot (us)" 0 --> 70
    bar [61, 11]
```

*Reading it: the vDSO makes reading the clock about 4 to 5 times cheaper than a syscall, and almost all of a short sleep's lateness under default settings is the slack the kernel was allowed to add; the remaining ~11 µs is interrupt, wakeup and scheduling latency inside a VM.* These are one machine's numbers, not a benchmark.

## ***Where It Is Now***
---
*As of December 2026 (mainline at 7.4-rc6): the hrtimer core was reworked in 7.1 so precise scheduler ticks are affordable, the TSC watchdog was rebuilt, PTP clocks became first-class kernel clocks, and a user-triggerable timer interrupt starvation was fixed.*

- **hrtimer overhaul and HRTICK by default (Linux 7.1, released June 2026).** The scheduler's HRTICK timer fires exactly when a task's slice ends rather than at the next tick, but its deadline changes on every context switch. Gleixner measured about 2,500 clock-event reprogrammings per second in a hackbench run (costly in VMs, where each one is a VM exit), with about 25% of hrtimer interrupts spurious. His 48-patch series cut that to about 100 per second, handled about 35% of tree updates with a new fast path, brought `hrtimer_start_range_ns()` to about 50 ns at 2 GHz, and cut a 112-CPU hackbench pipe run from 0.840 s to 0.481 s (about 42%) ([cover letter, Feb 2026](https://lkml.iu.edu/2602.3/01221.html)). The merged pull adds linked red-black trees for in-place rearm, `HRTIMER_MODE_LAZY_REARM`, deferred reprogramming on the interrupt return path, coupled TSC-deadline programming, and enables HRTICK by default where deferred rearming is configured ([timers/core for 7.1](https://lkml.iu.edu/2604.1/07272.html)). This builds on the [[CPU Scheduling|EEVDF scheduler]], whose slices the tick previously overshot.
- **Clocksource watchdog rewrite (7.1).** Checking against HPET or the ACPI PM timer is now limited to the boot CPU, other CPUs are checked round-robin against the TSC, the frequency check allows 500 ppm when both clocks are calibrated, and the `CLOCKSOURCE_WATCHDOG_MAX_SKEW_US` option is gone ([7.1 pull](https://lkml.iu.edu/2604.1/07272.html)). False watchdog verdicts that demote a healthy TSC to a slow, non-vDSO clocksource have long been a production problem, especially in VMs.
- **Timer interrupt starvation fixed (April 2026).** Calvin Owens showed that a user program rearming a `timerfd` in a loop with an absolute expiry of 1 ns could keep the kernel reprogramming the clock event device at its minimum delta so the interrupt never fired, starving the NMI watchdog's hrtimer and triggering a false lockup report. The fix in `clockevents_program_event()` stops re-arming once a forced minimum-delta event is pending; it went into `timers/urgent` on 10 April 2026 ([commit](https://lkml.iu.edu/2604.1/05732.html)), with a wider 12-patch hrtimer series discussed alongside it ([thread](https://lkml.iu.edu/2604.0/10420.html)). Whether that wider series has been merged could not be confirmed.
- **Auxiliary clocks (6.17, 2025).** Up to 8 extra clock IDs (`CLOCK_AUX` = 16 to 23), each with its own timekeeper, steered independently of the system clock and readable lock-free (and from the vDSO, space permitting), aimed at PTP hardware clocks and other clock domains ([tip commit](https://lkml.iu.edu/hypermail/linux/kernel/2506.3/03459.html), [6.17 pull](https://patchew.org/linux/175365569231.581055.7096435229102369205.tglx@xen13/)). In June 2026 the last piece landed: hardware cross-timestamps against AUX clocks ([commit](https://lkml.iu.edu/2606.0/08165.html)). See [[PTP in Practice]].
- **2038 is a user-space problem now.** The kernel has offered 64-bit time interfaces since 5.1/5.6; what remains is software that bundles old headers, calls syscalls directly, or stores 32-bit seconds on disk ([y2038 pull](https://lkml.iu.edu/hypermail/linux/kernel/2001.3/05499.html)).

## ***Trade-offs & Open Problems***
---
*Timekeeping keeps trading precision for cost: exact timers cost interrupts and reprogramming, cheap timers cost lateness, and the most precise clock is useless if the hardware underneath it cannot be trusted.*

| Choice | Gain | Cost |
|---|---|---|
| hrtimer (tree) | Nanosecond expiry, absolute times on any clock | O(log n) per operation; an interrupt per distinct expiry |
| Timer wheel | O(1) arm and cancel, natural batching | Up to 12.5% late; jiffy resolution |
| Higher HZ | Finer wheel and coarse clocks, tighter accounting | More interrupts and power on busy CPUs |
| NO_HZ_IDLE | Long idle sleeps | Slightly slower idle entry and exit |
| NO_HZ_FULL | No tick jitter for isolated tasks | Costlier kernel entry; needs housekeeping CPUs |
| Timer slack | Fewer wakeups, less power | Sleeps up to 50 µs late by default |
| TSC clocksource | ~30 ns vDSO reads | Must be trusted: watchdogs, VM migration, firmware bugs |
| Time namespaces | Portable monotonic clocks for containers | Wall-clock time still shared |

Open problems:

- **Trusting the counter.** Watchdog false positives, TSC frequency changes after live migration and unsynchronised sockets still demote clocksources in production; virtual machines layer offsets and scaling on top ([[Time in Virtual Machines]]).
- **Precise ticks without the cost.** HRTICK by default (7.1) is new; its effect on VMs, where every timer reprogram is a hypervisor exit, is the thing to watch.
- **Isolation is never total.** `nohz_full` still leaves a once-a-second tick and remote IPIs ([[Interrupts and Exceptions]]).
- **User space can stress the timer core.** The 2026 starvation bug showed that a single unprivileged `timerfd` loop could stall a CPU's timer interrupt; more hardening was planned.
- **Wall-clock time in containers.** `CLOCK_REALTIME` is still shared by every namespace, so a container that needs a different wall clock needs a VM.

## ***Resources***
---
*Start with the kernel's own timer docs (timekeeping.rst for the two halves, highres for the layers, hrtimers.rst for why there are two timer systems), then read the comment at the top of kernel/time/timer.c, then the 2026 hrtimer cover letter for where the work is going.*

**Kernel documentation and source**
- [Clock sources, clock events, sched_clock() and delay timers](https://github.com/torvalds/linux/blob/master/Documentation/timers/timekeeping.rst).
- [High resolution timers and dynamic ticks design notes](https://docs.kernel.org/timers/highres.html) and [hrtimers.rst](https://github.com/torvalds/linux/blob/master/Documentation/timers/hrtimers.rst).
- [NO_HZ: Reducing Scheduling-Clock Ticks](https://docs.kernel.org/7.1/_sources/timers/no_hz.rst.txt).
- [kernel/time/timer.c](https://github.com/torvalds/linux/blob/master/kernel/time/timer.c) (the wheel's design comment and level tables), [timekeeping.c](https://github.com/torvalds/linux/blob/master/kernel/time/timekeeping.c), [timekeeper_internal.h](https://github.com/torvalds/linux/blob/master/include/linux/timekeeper_internal.h).

**Manual pages (man7.org)**
- [time_namespaces(7)](https://man7.org/linux/man-pages/man7/time_namespaces.7.html), [PR_SET_TIMERSLACK(2const)](https://man7.org/linux/man-pages/man2/pr_set_timerslack.2const.html), [vdso(7)](https://man7.org/linux/man-pages/man7/vdso.7.html).

**Papers and history**
- Varghese and Lauck, *Hashed and Hierarchical Timing Wheels*, 1987 ([summary by Adrian Colyer](https://blog.acolyer.org/2015/11/23/hashed-and-hierarchical-timing-wheels/)).
- [High resolution timers / dynamic ticks, V2](https://lkml.indiana.edu/0610.0/0222.html): Gleixner, Oct 2006.
- [(Nearly) full tickless operation in 3.10](https://lwn.net/Articles/549580): LWN, May 2013.
- [timer: Switch to a non cascading wheel](https://lkml.iu.edu/hypermail/linux/kernel/1606.1/03947.html) and [Refactor the timer wheel, V3](https://lkml.iu.edu/hypermail/linux/kernel/1606.3/00404.html): Gleixner, June 2016.
- [y2038: core, driver and file system changes](https://lkml.iu.edu/hypermail/linux/kernel/2001.3/05499.html): Arnd Bergmann, Jan 2020.
- [ns: Introduce Time Namespace](https://lkml.iu.edu/2001.1/06552.html): Jan 2020.

**Recent work, 2024 to 2026**
- [timers/core for 6.9 (pull model)](https://lkml.iu.edu/2403.1/01855.html): Anna-Maria Behnsen's series.
- [Auxiliary POSIX clocks](https://lkml.iu.edu/hypermail/linux/kernel/2506.3/03459.html), [timers/ptp for 6.17](https://patchew.org/linux/175365569231.581055.7096435229102369205.tglx@xen13/), [AUX cross-timestamping](https://lkml.iu.edu/2606.0/08165.html).
- [hrtimer,sched: general optimizations and hrtick enablement](https://lkml.iu.edu/2602.3/01221.html): Feb 2026, and [timers/core for 7.1](https://lkml.iu.edu/2604.1/07272.html).
- [clockevents: Prevent timer interrupt starvation](https://lkml.iu.edu/2604.1/05732.html) and [discussion](https://lkml.iu.edu/2604.0/10420.html): April 2026.

## ***Related Notes***
---
*The notes below cover what drives timers (interrupts), what consumes them (the scheduler, real-time tasks, containers) and how time is shared between machines.*

- [[Interrupts and Exceptions]] — The timer interrupt, softirqs and NO_HZ_FULL isolation in depth.
- [[CPU Scheduling]] — The tick and HRTICK decide when slices end; EEVDF relies on them.
- [[PREEMPT_RT and Real-Time Linux]] — hrtimers came from the RT tree; hard versus softirq expiry.
- [[System Calls and the User-Kernel Boundary]] — How the vDSO serves `clock_gettime()` without a syscall.
- [[Containers, Namespaces and cgroups]] — Where time namespaces fit among the other namespaces.
- [[Processes and Threads]] — Per-thread timer slack, sleeping and wakeups.
- [[Read-Copy-Update (RCU)]] — Why RCU needs the tick, and what nohz_full does to callbacks.
- [[Power Management]] — Idle states that stop local timers, and why fewer wakeups save energy.
- [[Executable Loading and Dynamic Linking]] — How the vDSO is mapped into every process.
- [[Virtualization and Hypervisors]] — Timer and clock virtualization costs VM exits.
- [[Time and Clocks]] — Wall versus monotonic clocks from the distributed-systems side.
- [[Clock Synchronization]] — NTP and PTP, which steer the kernel's clocks.
- [[Time in Virtual Machines]] — kvm-clock, TSC scaling and migration.
- [[PTP in Practice]] — Hardware clocks that auxiliary clocks now track.
- [[Futexes]] — Futex wait timeouts and `FUTEX_CLOCK_REALTIME`.
