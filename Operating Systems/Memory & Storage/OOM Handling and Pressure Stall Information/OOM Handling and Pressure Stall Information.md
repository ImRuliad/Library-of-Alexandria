---
tags:
  - operating-systems
  - memory
  - oom
  - oom-killer
  - psi
  - cgroups
  - systemd-oomd
  - linux
status: complete
sources:
  - https://docs.kernel.org/7.3/accounting/psi.html
  - https://docs.kernel.org/5.4/accounting/psi.html
  - https://android.googlesource.com/kernel/common/+/1794308d463f6fc05c5fef7192f55882ba6252ce/kernel/sched/psi.c
  - https://docs.kernel.org/admin-guide/cgroup-v2.html
  - https://docs.kernel.org/mm/overcommit-accounting.html
  - https://stuff.mit.edu/afs/sipb.mit.edu/contrib/linux/mm/oom_kill.c
  - https://www.man7.org/linux/man-pages/man5/proc_pid_oom_score_adj.5.html
  - https://man7.org/linux/man-pages/man5/proc_pid_oom_score.5.html
  - https://android-kvm.googlesource.com/linux/+/d46078b2888947a86b6bb997cd5927e602e8fdc9
  - https://lore.kernel.org/patchwork/patch/1270150/raw/
  - https://lwn.net/Articles/864184
  - https://www.phoronix.com/news/Linux-6.1-PSI
  - https://lkml.iu.edu/2209.1/02472.html
  - https://engineering.fb.com/2018/07/19/production-engineering/oomd/
  - https://www.freedesktop.org/software/systemd/man/261/systemd-oomd.service.html
  - https://www.freedesktop.org/software/systemd/man/259/oomd.conf.html
  - https://third-party-mirror.googlesource.com/systemd/+/refs/heads/master/src/oom/oomd-util.h
  - https://fedoraproject.org/wiki/Changes/EnableSystemdOomd
  - https://source.android.com/docs/core/perf/lmkd
  - https://lwn.net/Articles/1043791/
  - https://lwn.net/Articles/1056177/
  - https://ratatoskr.run/lkml/2026/01/3388142/t
  - https://lwn.net/Articles/1019670/
  - https://lkml.iu.edu/2607.2/14312.html
  - https://www.tenable.com/cve/CVE-2026-93241
  - https://2i2c.org/blog/kubernetes-cgroup-changes/
  - https://kubernetes.io/blog/2026/05/12/kubernetes-v1-36-psi-metrics-ga/
  - https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/
  - https://www.pdl.cmu.edu/PDL-FTP/NVM/tmo_asplos22.pdf
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why Memory Runs Out - Overcommit|Why Memory Runs Out - Overcommit]]
    - [[#Thrashing Comes Before OOM|Thrashing Comes Before OOM]]
    - [[#Global OOM vs cgroup OOM|Global OOM vs cgroup OOM]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Kernel OOM Path|The Kernel OOM Path]]
    - [[#Choosing a Victim - oom_badness|Choosing a Victim - oom_badness]]
    - [[#Worked Example - Who Gets Killed|Worked Example - Who Gets Killed]]
    - [[#The OOM Reaper and process_mrelease|The OOM Reaper and process_mrelease]]
    - [[#memcg Limits and memory.oom.group|memcg Limits and memory.oom.group]]
    - [[#Pressure Stall Information - The Model|Pressure Stall Information - The Model]]
    - [[#PSI Files, Averages and Triggers|PSI Files, Averages and Triggers]]
    - [[#Worked Example - Reading avg10|Worked Example - Reading avg10]]
    - [[#User-Space OOM Killers - oomd, systemd-oomd and lmkd|User-Space OOM Killers - oomd, systemd-oomd and lmkd]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#BPF OOM Policies, Still Out of Tree|BPF OOM Policies, Still Out of Tree]]
    - [[#Dying Tasks That Cannot Die|Dying Tasks That Cannot Die]]
    - [[#Kubernetes - Group Kills and PSI Metrics|Kubernetes - Group Kills and PSI Metrics]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*When memory truly runs out, something has to die; the questions are who, and when. The kernel's OOM killer answers "the biggest process, as late as possible"; Pressure Stall Information (PSI) lets user space answer "the least important workload, as soon as it starts losing time".*

- The **OOM killer** runs when an allocation fails after reclaim has given up. It scores each candidate by **RSS + swap + page tables**, shifts the score by `oom_score_adj` (−1000 to +1000), kills the highest scorer with `SIGKILL`, and lets the **OOM reaper** strip its memory without waiting for it to exit.
- **cgroup v2** moves the same logic inside a container: hitting `memory.max` runs the OOM killer *in that cgroup*, `memory.high` throttles instead, and `memory.oom.group` kills a whole workload at once.
- **PSI** (Linux 4.20, 2018) measures the share of wall time tasks lose waiting on CPU, memory, I/O and (since 6.1) IRQs, as `some` and `full` percentages over 10, 60 and 300 seconds, per system and per cgroup, with `poll()`able thresholds.
- **User-space killers** built on PSI (Meta's **oomd**, **systemd-oomd**, Android's **lmkd**) act seconds or minutes before the kernel would, which is where most real "OOM handling" now happens; the kernel OOM killer is the backstop.
- **As of December 2026**: a BPF hook for custom OOM policy is on its third posting but not merged; a 2026 fix stopped dying tasks from re-entering the memcg OOM killer; Kubernetes made PSI metrics GA (v1.36) and kills whole pods on cgroup v2.

## ***The Problem***
---
*A kernel that hands out more memory than it has needs a way out when everyone collects at once, and "just fail the allocation" is not always possible.*

Linux lets processes allocate address space that is only backed by RAM when first touched (see [[Virtual Memory and Paging]]). `fork()` duplicates whole address spaces copy-on-write; `malloc()` of a gigabyte costs nothing until the pages are written. That makes the machine efficient, and it makes running out a deferred surprise: the failure shows up as a page fault in some unrelated process, which has no error path to return to.

Before memory is gone, the machine gets slow. Reclaim evicts the page cache, then executable pages, then anonymous memory to swap (see [[Page Cache and Memory Reclaim]]); every evicted page that is needed again is a stall. A server can sit in this **thrashing** state for many minutes, technically alive and doing almost no work, because the kernel's OOM killer only fires once reclaim stops making *any* progress. Meta reported such livelocks lasting 30 minutes before it moved OOM decisions to user space ([Facebook Engineering, 2018](https://engineering.fb.com/2018/07/19/production-engineering/oomd/)).

So there are two separate problems:

| Problem | Question | Kernel answer | Better signal |
|---|---|---|---|
| **Victim** | Who dies? | The biggest process, adjusted by `oom_score_adj` | Workload priority, known to the operator |
| **Timing** | When? | When an allocation cannot be satisfied at all | When tasks start losing time to memory stalls (PSI) |

## ***Foundations***
---
*Three ideas carry the rest of the note: memory is overcommitted, thrashing is the real failure, and "out of memory" can mean the whole machine or one cgroup.*

#### **Why Memory Runs Out - Overcommit**

`vm.overcommit_memory` picks how much address space the kernel promises ([kernel docs](https://docs.kernel.org/mm/overcommit-accounting.html)):

| Mode | Behaviour | Consequence |
|---|---|---|
| `0` (default) | Heuristic: refuse only "obvious overcommits" | Allocations rarely fail; OOM kills happen later instead |
| `1` | Always overcommit | Suits sparse arrays; OOM is the only safety net |
| `2` | Strict: total commit ≤ swap + a share of RAM (`overcommit_ratio`, default 50%) | `malloc()` returns `NULL` instead; wasteful, and many programs don't handle it |

`/proc/meminfo` shows the strict-mode limit as `CommitLimit` and the current promise as `Committed_AS`. Almost every distribution runs mode 0, which is why an OOM killer exists at all.

#### **Thrashing Comes Before OOM**

Thrashing means the working set no longer fits, so the system spends its time moving pages instead of running code. The kernel can see this as **refaults**: pages evicted from the page cache that come back quickly (the workingset detection described in [[Page Cache and Memory Reclaim]]). PSI turns those stalls, plus direct reclaim and compaction stalls (see [[Memory Compaction and Anti-Fragmentation]]), into a time-based number. The PSI documentation describes a workload stuck in the `full` state as thrashing: "actual CPU cycles are going to waste" ([PSI docs](https://docs.kernel.org/5.4/accounting/psi.html)).

#### **Global OOM vs cgroup OOM**

| Kind | Trigger | Who can be killed |
|---|---|---|
| **Global** | The whole machine (or a cpuset/mempolicy node set) has no reclaimable memory | Any process |
| **memcg** | A cgroup hits `memory.max` and reclaim can't bring it down | Only tasks inside that cgroup, "regardless memory.oom.group values of ancestor cgroups" ([cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html)) |

In containerised systems almost every OOM kill is a memcg OOM: the container hit its limit while the host had plenty of RAM (see [[Containers, Namespaces and cgroups]]).

## ***How We Got Here***
---
*Thirty years of moving from "kill whatever looks bad" toward "kill the right workload early", with user space taking over the judgement.*

```mermaid
timeline
    title OOM handling on Linux
    1998-2000 : Rik van Riel's OOM killer with a badness heuristic
    2005 : /proc/pid/oom_adj (Linux 2.6.11)
    2008 : Memory cgroups (2.6.25) bring per-container OOM
    2010 : David Rientjes rewrites badness - oom_score_adj (2.6.36)
    2016 : OOM reaper frees a victim's memory without waiting for it (4.6)
    2017 : Android's in-kernel lowmemorykiller removed (4.12)
    2018 : root 3% bonus removed (4.17) - Meta open-sources oomd - memory.oom.group (4.19) - PSI merged (4.20)
    2019 : Android 10 lmkd switches to PSI
    2020 : systemd-oomd ships in systemd 247
    2021 : Fedora 34 enables systemd-oomd by default - process_mrelease (5.15)
    2022 : PSI irq pressure and per-cgroup disable (6.1) - Meta's TMO paper
    2025 : BPF OOM patch series posted (v1, v2)
    2026 : BPF OOM v3 (January) - Kubernetes PSI metrics GA (v1.36) - memcg fix for dying tasks
```

- **The original heuristic** (copyright Rik van Riel, 1998/2000, in `mm/oom_kill.c`) mixed memory size with guesses: before 2.6.36, processes that forked many children or had low nice values scored higher, long-running and CPU-heavy ones lower, and those doing direct hardware access lower ([oom_score(5)](https://man7.org/linux/man-pages/man5/proc_pid_oom_score.5.html)).
- **The 2010 rewrite** by David Rientjes replaced that with one idea: the share of allowed memory a process uses, plus a linear user bias, `oom_score_adj` ([oom_score_adj(5)](https://www.man7.org/linux/man-pages/man5/proc_pid_oom_score_adj.5.html)). The older `oom_adj` (−17 to +15) became a compatibility alias.
- **Simplification continued.** The 3% discount for `CAP_SYS_ADMIN` processes was removed in April 2018 ("so that all processes are treated equally") ([commit](https://android-kvm.googlesource.com/linux/+/d46078b2888947a86b6bb997cd5927e602e8fdc9)), and the "prefer children over parent" heuristic went too; the proc documentation was synced in 2020 ([doc patch](https://lore.kernel.org/patchwork/patch/1270150/raw/)). The man page still mentions the root bonus, which is out of date.
- **The OOM reaper (2015–16)** moved the freeing of a victim's memory into a kernel thread, so a victim stuck in uninterruptible sleep no longer blocks recovery ([LWN](https://lwn.net/Articles/864184)).
- **User space takes over timing.** Android dropped its in-kernel low memory killer in 4.12 for the user-space `lmkd` ([AOSP](https://source.android.com/docs/core/perf/lmkd)); Meta built oomd on cgroup v2 and Johannes Weiner's PSI ([Facebook Engineering](https://engineering.fb.com/2018/07/19/production-engineering/oomd/)); systemd folded the idea into systemd-oomd.
- **Using pressure as a control signal, not just an alarm.** Meta's Transparent Memory Offloading (TMO, ASPLOS 2022) runs a controller that keeps offloading memory to swap or zswap until PSI rises to a target, saving memory without hurting latency; the details are in [[Overcommit and Vertical Autoscaling]] ([TMO paper](https://www.pdl.cmu.edu/PDL-FTP/NVM/tmo_asplos22.pdf)).

## ***How It Works***
---
*The kernel path is: reclaim fails → pick a victim by score → kill it → reap its memory. PSI runs beside it, measuring lost time so user space can act earlier.*

#### **The Kernel OOM Path**

```mermaid
flowchart TD
    A[Page allocation or memcg charge] --> B{Free pages or under memory.max?}
    B -- yes --> OK[Allocation succeeds]
    B -- no --> C[Direct reclaim and compaction - PSI memstall time accrues]
    C --> D{Progress?}
    D -- yes --> B
    D -- "no, retries exhausted" --> E[out_of_memory - take oom_lock]
    E --> F{Victim already dying?}
    F -- yes --> W[Wait for it to free memory]
    F -- no --> G[select_bad_process - score every task in scope]
    G --> H[oom_kill_process - SIGKILL victim]
    H --> I{memory.oom.group set on an ancestor?}
    I -- yes --> J[Kill every task in that cgroup]
    I -- no --> K[OOM reaper unmaps victim's private memory]
    J --> K
    K --> B
```

Notes on the path:

- Every OOM invocation serialises on a global `oom_lock`, so only one kill decision runs at a time.
- If an existing victim is still exiting, the kernel waits for it instead of killing a second process.
- The kill is a `SIGKILL` (see [[Signals and IPC]]); the kernel logs the victim and a memory report to `dmesg`.
- Hard-limit memcg OOMs scan only tasks in the cgroup (`mem_cgroup_scan_tasks`), global OOMs scan all processes under RCU ([`oom_kill.c`](https://stuff.mit.edu/afs/sipb.mit.edu/contrib/linux/mm/oom_kill.c)).

#### **Choosing a Victim - oom_badness**

The scoring function is short ([`mm/oom_kill.c`](https://stuff.mit.edu/afs/sipb.mit.edu/contrib/linux/mm/oom_kill.c)):

```c
/* returns LONG_MIN for "never kill": unkillable tasks, no mm,
 * oom_score_adj == -1000, already reaped, or inside vfork */
points = get_mm_rss(p->mm) + get_mm_counter(p->mm, MM_SWAPENTS) +
         mm_pgtables_bytes(p->mm) / PAGE_SIZE;

/* Normalize to oom_score_adj units */
adj *= totalpages / 1000;
points += adj;
```

In plain words: a process's score is the number of pages it holds in RAM, in swap and as page tables. `totalpages` is the memory the OOM is about (RAM plus swap for a global OOM, the limit for a memcg OOM), so each step of `oom_score_adj` is worth one thousandth of that. Then:

$$\text{points} = \text{rss} + \text{swap} + \text{pgtables} + \text{oom\_score\_adj} \times \left\lfloor \frac{\text{totalpages}}{1000} \right\rfloor$$

Read it as: "the process holding the most memory dies, unless someone told the kernel otherwise". `oom_score_adj = +500` makes a process look as if it held an extra half of all memory; `−1000` makes it immune. `/proc/<pid>/oom_score` shows a scaled version of this number.

#### **Worked Example - Who Gets Killed**

A host with 16 GiB of RAM and no swap: `totalpages` = 16 GiB / 4 KiB = 4,194,304, so one `oom_score_adj` unit = ⌊4,194,304 / 1000⌋ = 4,194 pages.

| Process | RSS | Page tables | `oom_score_adj` | Points |
|---|---|---|---|---|
| Database | 8 GiB = 2,097,152 | 16 MiB = 4,096 | −500 | 2,101,248 − 2,097,000 = **4,248** |
| Batch job | 3 GiB = 786,432 | 6 MiB = 1,536 | +300 | 787,968 + 1,258,200 = **2,046,168** |
| Web server | 2 GiB = 524,288 | 4 MiB = 1,024 | 0 | **525,312** |
| `sshd` | 8 MiB = 2,048 | 64 KiB = 16 | −1000 | never |

The batch job dies even though the database is nearly three times larger: −500 removed about 8 GiB worth of points from the database, and +300 added about 4.8 GiB to the batch job. Systemd sets `OOMScoreAdjust=` per unit, and Android assigns adj values per app state, which is how real systems encode "importance".

#### **The OOM Reaper and process_mrelease**

A `SIGKILL`ed process frees its memory only when it runs its exit path, and it may be stuck in uninterruptible sleep or on a busy CPU. The **OOM reaper** kernel thread, added in 4.6, does the freeing for it: it marks the `mm` unstable (`MMF_UNSTABLE`) and unmaps anonymous and private pages directly, leaving shared file pages alone ([`oom_kill.c`](https://stuff.mit.edu/afs/sipb.mit.edu/contrib/linux/mm/oom_kill.c)). It is best-effort: it needs `mmap_lock` for reading and gives up if it can't get it.

User-space killers send ordinary signals, which don't engage the reaper. Suren Baghdasaryan's `process_mrelease(pidfd, 0)` (Linux 5.15) lets a killer reap a process it has already killed, with the work charged to the caller's own CPU and priority ([LWN, 2021](https://lwn.net/Articles/864184)). Android's lmkd uses it.

#### **memcg Limits and memory.oom.group**

cgroup v2 gives each cgroup a ladder of memory controls ([cgroup v2 docs](https://docs.kernel.org/admin-guide/cgroup-v2.html)):

| File | Meaning | OOM behaviour |
|---|---|---|
| `memory.min` | Hard protection | Never reclaimed; if nothing else is reclaimable, OOM runs |
| `memory.low` | Best-effort protection | Reclaimed only after unprotected cgroups |
| `memory.high` | Throttle point | "never invokes the OOM killer"; heavy reclaim and throttling instead |
| `memory.max` | Hard limit | If reclaim can't get below it, OOM kill inside the cgroup |
| `memory.oom.group` | Kill as a unit (4.19) | All tasks die together, except those at −1000 |
| `memory.events` | Counters: `low`, `high`, `max`, `oom`, `oom_kill`, `oom_group_kill` | How to see OOMs without reading `dmesg` |

`memory.oom.group` matters because killing one worker of a multi-process service often leaves the rest broken but alive. The kernel picks a victim as usual, then walks up to the highest ancestor with `oom.group` set and kills everything under it.

#### **Pressure Stall Information - The Model**

PSI defines pressure as lost productivity. Its header comment ([`kernel/sched/psi.c`](https://android.googlesource.com/kernel/common/+/1794308d463f6fc05c5fef7192f55882ba6252ce/kernel/sched/psi.c)) sets the model:

- **SOME**: at least one task is delayed on the resource. `SOME = nr_delayed_tasks != 0`.
- **FULL**: all non-idle tasks are delayed, so "nobody is advancing and the CPU goes idle". `FULL = nr_delayed_tasks != 0 && nr_productive_tasks == 0`.
- **Productive** means running (for I/O), running and not reclaiming (for memory), on a CPU (for CPU).

With many CPUs, PSI measures wasted *potential*:

$$\text{threads} = \min(n_{\text{nonidle}}, n_{\text{cpus}}), \quad \text{SOME} = \min\!\left(\frac{n_{\text{delayed}}}{\text{threads}}, 1\right), \quad \text{FULL} = \frac{\text{threads} - \min(n_{\text{productive}}, \text{threads})}{\text{threads}}$$

The comment's own examples: 257 CPU-bound tasks on 256 CPUs is only about 0.4% pressure (one of 256 possible threads is contended), while 4 tasks on 4 CPUs with one always waiting is 25%.

Memory stalls are marked with `psi_memstall_enter()`/`psi_memstall_leave()` around direct reclaim, compaction, throttling and waits on refaulting working-set pages. Tracking exact global states would mean freezing the system on every task change, so PSI keeps state counts per CPU and aggregates them weighted by each CPU's non-idle time.

```mermaid
stateDiagram-v2
    direction LR
    NONE: No task delayed
    SOME: Some tasks delayed, others productive
    FULL: All non-idle tasks delayed
    NONE --> SOME: a task enters reclaim or waits on a refault
    SOME --> FULL: last productive task stalls
    FULL --> SOME: one task makes progress
    SOME --> NONE: all stalls end
```

#### **PSI Files, Averages and Triggers**

Each resource has a file in `/proc/pressure/` (`cpu`, `memory`, `io`, and `irq` since 6.1) and the same files exist per cgroup (`memory.pressure` etc.) ([PSI docs](https://docs.kernel.org/7.3/accounting/psi.html)):

```text
some avg10=0.00 avg60=0.00 avg300=0.00 total=0
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

- `avg10/60/300` are stall percentages, updated every 2 seconds as exponentially decaying averages.
- `total` is cumulative stall time in microseconds, which catches short spikes the averages smooth away.
- System-wide `cpu full` is undefined; it has been printed (as zero at system level) since 5.13 for compatibility.
- Writing `0` to a cgroup's `cgroup.pressure` turns PSI accounting off for it (6.1), which saves scheduler overhead for cgroups nobody watches ([Phoronix](https://www.phoronix.com/news/Linux-6.1-PSI)); the same release added `PSI_IRQ` for IRQ and softirq time ([tip commit](https://lkml.iu.edu/2209.1/02472.html)).

**Triggers** let a program sleep until pressure crosses a threshold, instead of polling the files. The format is `<some|full> <stall µs> <window µs>`; the window must be 500 ms to 10 s, unprivileged users need a multiple of 2 s, and each trigger needs its own file descriptor:

```c
int fd = open("/proc/pressure/memory", O_RDWR | O_NONBLOCK);
write(fd, "some 150000 1000000", strlen("some 150000 1000000") + 1);
struct pollfd p = { .fd = fd, .events = POLLPRI };
while (poll(&p, 1, -1) > 0 && (p.revents & POLLPRI))
        handle_pressure();   /* >150 ms of stall in the last 1 s */
```

This asks to be woken when tasks spent more than 150 ms (15%) of any 1-second window stalled on memory. Notifications are rate-limited to one per window.

#### **Worked Example - Reading avg10**

The averages use the kernel's load-average style decay, sampled every 2 s. For the 10-second average the decay factor is $e^{-2/10} \approx 0.8187$, stored as fixed point `EXP_10s = 1677` (1677 / 2048 ≈ 0.8188) ([`psi.c`](https://android.googlesource.com/kernel/common/+/1794308d463f6fc05c5fef7192f55882ba6252ce/kernel/sched/psi.c)):

$$\text{avg}_{\text{new}} = \text{avg}_{\text{old}} \cdot e^{-2/10} + \text{sample} \cdot \left(1 - e^{-2/10}\right)$$

Start idle (`avg10 = 0`) and stall memory 100% of the time:

| After | avg10 | Reading |
|---|---|---|
| 2 s | 18.1% | One sample in |
| 6 s | 45.1% | 1 − 0.8187³ |
| 10 s | 63.2% | 1 − e⁻¹: one time constant |
| 20 s | 86.5% | Two time constants |

So systemd-oomd's default "60% over 30 s" means a cgroup has been stalled most of the time for half a minute, not that it touched 60% once.

#### **User-Space OOM Killers - oomd, systemd-oomd and lmkd**

| Killer | Signal | Victim choice | Notes |
|---|---|---|---|
| **Meta oomd** (2018) | PSI plus holistic system state; plugin rules per workload | Ordered "kill list" of known offenders, by pressure generated and memory used | Can send a back-off RPC instead of killing ([Facebook Engineering](https://engineering.fb.com/2018/07/19/production-engineering/oomd/)) |
| **systemd-oomd** (systemd 247+) | Memory PSI per unit; system swap use | Swap rule: cgroups using >5% of swap, biggest first. Pressure rule: the candidate with the highest page-scan (reclaim) rate | Kills the whole cgroup with `SIGKILL` |
| **Android lmkd** (Android 9+, PSI since 10) | PSI monitors, refault-based thrashing limits | Lowest-importance app by `oom_score_adj` | Replaced `vmpressure`, which gave many false positives ([AOSP](https://source.android.com/docs/core/perf/lmkd)) |

systemd-oomd's defaults ([oomd.conf](https://www.freedesktop.org/software/systemd/man/259/oomd.conf.html), [systemd-oomd(8)](https://www.freedesktop.org/software/systemd/man/261/systemd-oomd.service.html)):

| Setting | Default | Meaning |
|---|---|---|
| `SwapUsedLimit=` | 90% | Act when both memory and swap use exceed this |
| `DefaultMemoryPressureLimit=` | 60% | Unit's memory pressure threshold (10 s window) |
| `DefaultMemoryPressureDurationSec=` | 30 s | How long it must stay above |
| `ManagedOOMPreference=` | none | `avoid` sorts a cgroup last; set through `user.oomd_avoid`/`user.oomd_omit` xattrs ([oomd-util.h](https://third-party-mirror.googlesource.com/systemd/+/refs/heads/master/src/oom/oomd-util.h)) |

It only kills leaf cgroups or ones with `memory.oom.group=1`, needs cgroup v2, memory accounting and a kernel with PSI (4.20+), and "highly recommends" swap, since without it the system can livelock before oomd can act. Fedora 34 turned it on by default in place of `earlyoom`, with a 50%/20 s pressure limit on user sessions ([Fedora change](https://fedoraproject.org/wiki/Changes/EnableSystemdOomd)).

## ***Where It Is Now***
---
*As of December 2026: OOM policy is trying to move into BPF, real outages keep exposing the corners of the memcg OOM path, and orchestrators are finally consuming PSI directly.*

#### **BPF OOM Policies, Still Out of Tree**

Roman Gushchin's "mm: BPF OOM" series adds a `bpf_oom` [[eBPF]] struct_ops that runs *before* the kernel's own victim selection: a program can pick a task or a whole memcg, or free memory another way (deleting tmpfs files was the example). It also lets BPF decide when to declare OOM from PSI. The argument is that the right policy depends on workload and cgroup layout, which a dozen sysctls can't express, and that user-space daemons have "limited data access" and reliability under heavy pressure ([v2, Oct 2025](https://lwn.net/Articles/1043791/)).

- **v3 (January 26, 2026)**: one system-wide program plus one per memcg; kfuncs `bpf_out_of_memory()`, `bpf_oom_kill_process()`, `bpf_task_is_oom_victim()`; the PSI part became a tracepoint in `psi_avgs_work()` on Tejun Heo's advice; 17 patches, about 1,400 lines ([LWN](https://lwn.net/Articles/1056177/)).
- **Status**: review continued into February; the series tracker shows it pending with 2 of 17 patches reviewed and no v4 as of late 2026 ([thread](https://ratatoskr.run/lkml/2026/01/3388142/t)). It follows the same pattern as [[sched_ext and Pluggable Scheduling]]: kernel mechanism, BPF policy.
- **The counter-argument** in the 2025 discussion: user-space killers aren't meant to be fast in a crisis, because they act on PSI *before* the kernel OOM; `memory.min` can reserve memory for the daemon itself ([LWN comment](https://lwn.net/Articles/1019670/)).

#### **Dying Tasks That Cannot Die**

In July 2026 Shakeel Butt reported an OOM-killed Meta job stuck in exit for **more than 8 hours**. Its memory was almost all in [[Swap, zswap and zram|zswap]], so nothing was reclaimable; each of ~20,000 exiting threads walked its robust-futex list (see [[Futexes]]), faulted on a swapped-out page, failed the memcg charge, entered the OOM killer, found no new victim, and queued on `oom_lock` one at a time. The OOM reaper had given up for lack of `mmap_lock` ([RFC](https://lkml.iu.edu/2607.2/14312.html)).

The fix, "memcg: bypass the reclaim and oom killer for dying tasks once oom_reaper is done", lets those charges fail fast instead; in the reproduction, exit time fell from about 90 s to about 3 s. It was published as CVE-2026-93241 on September 24, 2026 ([Tenable](https://www.tenable.com/cve/CVE-2026-93241)). The general lesson: the OOM path is full of locks and retries that assume the victim can make progress.

#### **Kubernetes - Group Kills and PSI Metrics**

- On cgroup v2, Kubernetes 1.28+ sets `memory.oom.group` on containers, so one process over the limit kills the whole container. Users moving off cgroup v1 (for example to Amazon Linux 2023) found whole Jupyter pods dying where only one kernel used to; the kubelet's `singleProcessOOMKill` option (1.32) restores the old behaviour ([2i2c, May 2026](https://2i2c.org/blog/kubernetes-cgroup-changes/)).
- PSI metrics at node, pod and container level went beta in 1.34 (September 2025) and **GA in 1.36 (May 2026)** ([Kubernetes blog](https://kubernetes.io/blog/2026/05/12/kubernetes-v1-36-psi-metrics-ga/)); a December 2026 post argues for using CPU PSI over utilization to spot contention for latency-sensitive inference services ([Kubernetes blog](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)).

## ***Trade-offs & Open Problems***
---
*Kill too early and you lose work for nothing; kill too late and the machine is useless for minutes. Every design here is a different bet on that line.*

| Choice | Gains | Costs |
|---|---|---|
| Kernel OOM killer only | Always present, can't be starved | Acts after thrashing; picks by size, not importance |
| PSI-based user-space killer | Acts early, knows workload priority | Needs its own memory and CPU under pressure; extra service to deploy |
| `memory.oom.group` | No half-dead services | Larger blast radius (whole pod/notebook dies) |
| Strict overcommit (mode 2) | Failures are `NULL` returns, not kills | Wastes memory; most software doesn't handle `NULL` well |
| BPF OOM policy | Policy in-kernel, with full data | More kernel attack and bug surface; not merged |
| PSI everywhere | One common pressure signal | Scheduler overhead per cgroup (hence `cgroup.pressure`) |

Open problems:

- **Where to draw "OOM"**: the kernel's definition (no progress) is too late, and any PSI threshold is a tuning guess per workload; desktops and servers want very different numbers.
- **Reaping is best-effort**: lock contention (`mmap_lock`, `oom_lock`) can stall recovery, as the 2026 zswap case showed.
- **Without swap, pressure appears late**: anonymous memory can't be reclaimed, so PSI jumps from low to catastrophic; systemd-oomd's docs warn about livelock without swap.
- **Kernel memory and shared page cache** are charged to whichever cgroup touched them first, so the cgroup that hits its limit isn't always the one that caused it (see [[Containers, Namespaces and cgroups]]).
- **Scheduling by pressure**: [[Overcommit and Vertical Autoscaling]] notes that no mainstream scheduler places work by PSI yet, even though it is the best shared signal.

## ***Resources***
---
*Kernel docs and source for the mechanisms; the oomd and lmkd docs for user-space policy; mailing-list posts for the 2026 state.*

**Kernel documentation and source**
- [PSI - Pressure Stall Information](https://docs.kernel.org/7.3/accounting/psi.html): file format, triggers, cgroup files (Linux 7.3 docs).
- [`kernel/sched/psi.c`](https://android.googlesource.com/kernel/common/+/1794308d463f6fc05c5fef7192f55882ba6252ce/kernel/sched/psi.c): the model, multi-CPU formula and averaging constants.
- [Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html): `memory.*` files and `cgroup.pressure`.
- [Overcommit accounting](https://docs.kernel.org/mm/overcommit-accounting.html).
- [`mm/oom_kill.c`](https://stuff.mit.edu/afs/sipb.mit.edu/contrib/linux/mm/oom_kill.c): `oom_badness`, victim selection, the reaper.
- [proc_pid_oom_score_adj(5)](https://www.man7.org/linux/man-pages/man5/proc_pid_oom_score_adj.5.html) and [proc_pid_oom_score(5)](https://man7.org/linux/man-pages/man5/proc_pid_oom_score.5.html).

**History**
- [Remove 3% bonus for CAP_SYS_ADMIN (2018)](https://android-kvm.googlesource.com/linux/+/d46078b2888947a86b6bb997cd5927e602e8fdc9) and [proc docs sync (2020)](https://lore.kernel.org/patchwork/patch/1270150/raw/).
- [Freeing memory from a dying process (LWN, 2021)](https://lwn.net/Articles/864184): the OOM reaper and `process_mrelease()`.
- [Linux 6.1 PSI changes (Phoronix)](https://www.phoronix.com/news/Linux-6.1-PSI) and [PSI_IRQ commit](https://lkml.iu.edu/2209.1/02472.html).
- [TMO: Transparent Memory Offloading (ASPLOS 2022)](https://www.pdl.cmu.edu/PDL-FTP/NVM/tmo_asplos22.pdf).

**User-space killers**
- [Open-sourcing oomd (Facebook Engineering, 2018)](https://engineering.fb.com/2018/07/19/production-engineering/oomd/).
- [systemd-oomd.service(8)](https://www.freedesktop.org/software/systemd/man/261/systemd-oomd.service.html), [oomd.conf(5)](https://www.freedesktop.org/software/systemd/man/259/oomd.conf.html), [oomd-util.h](https://third-party-mirror.googlesource.com/systemd/+/refs/heads/master/src/oom/oomd-util.h).
- [Fedora: enable systemd-oomd by default](https://fedoraproject.org/wiki/Changes/EnableSystemdOomd).
- [Android low memory killer daemon](https://source.android.com/docs/core/perf/lmkd).

**2025-2026**
- [mm: BPF OOM v2](https://lwn.net/Articles/1043791/), [v3](https://lwn.net/Articles/1056177/) and [v3 thread status](https://ratatoskr.run/lkml/2026/01/3388142/t); [LWN comment on user-space killers](https://lwn.net/Articles/1019670/).
- [Robust futex causing memcg OOM storm on exit (RFC, July 2026)](https://lkml.iu.edu/2607.2/14312.html) and [CVE-2026-93241](https://www.tenable.com/cve/CVE-2026-93241).
- [Fixing OOM behaviour in recent Kubernetes deployments (2i2c, 2026)](https://2i2c.org/blog/kubernetes-cgroup-changes/).
- [Kubernetes v1.36: PSI metrics GA](https://kubernetes.io/blog/2026/05/12/kubernetes-v1-36-psi-metrics-ga/) and [Using PSI to diagnose contention](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/).

## ***Related Notes***
---
*Where the memory comes from, how it is reclaimed, who limits it, and who acts on the pressure numbers.*

- [[Page Cache and Memory Reclaim]] — Reclaim, workingset refaults and MGLRU, the steps before OOM.
- [[Containers, Namespaces and cgroups]] — The memory controller, `memory.max`, `memory.oom.group` and the pressure files.
- [[Virtual Memory and Paging]] — Demand paging and copy-on-write, why overcommit exists.
- [[Swap, zswap and zram]] — Where anonymous memory goes under pressure; why "no swap" makes PSI late.
- [[Memory Compaction and Anti-Fragmentation]] — Compaction stalls counted as memory pressure.
- [[Huge Pages and Folios]] — THP bloat as a cause of early OOM kills.
- [[Signals and IPC]] — `SIGKILL` and pidfds, the tools OOM killers use.
- [[Futexes]] — Robust futex cleanup in the 2026 OOM storm.
- [[eBPF]] — struct_ops, the mechanism behind BPF OOM.
- [[sched_ext and Pluggable Scheduling]] — The same "BPF policy, kernel mechanism" approach for the scheduler.
- [[CPU Scheduling]] — CPU pressure and the per-CPU accounting PSI hooks into.
- [[Kernel Observability and Tracing]] — Tracepoints and tools for watching reclaim and OOM events.
- [[Overcommit and Vertical Autoscaling]] — TMO/Senpai and Kubernetes rightsizing that use PSI and OOM history.
