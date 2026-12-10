---
tags:
  - operating-systems
  - kernel
  - livepatch
  - kexec
  - kdump
  - live-update
  - linux
status: complete
sources:
  - https://docs.kernel.org/livepatch/livepatch.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1502.1/00753.html
  - https://www.redhat.com/en/blog/live-kernel-patching-update
  - https://www.suse.com/blog/upstream-live-patching-yet/
  - https://en.wikipedia.org/wiki/KGraft
  - https://lkml.iu.edu/1705.0/01102.html
  - https://lore.kernel.org/lkml/cover.1484839971.git.jpoimboe@redhat.com/
  - https://lkml.indiana.edu/hypermail/linux/kernel/2506.3/10550.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00371.html
  - https://lwn.net/Articles/1020723
  - https://docs.kernel.org/admin-guide/kdump/kdump.html
  - https://lkml.rescloud.iu.edu/2506.1/06638.html
  - https://docs.kernel.org/6.16/core-api/kho/concepts.html
  - https://lwn.net/Articles/1020700/
  - https://docs.kernel.org/core-api/liveupdate.html
  - https://www.phoronix.com/news/Linux-6.19-Live-Update-LUO
  - https://lwn.net/Articles/1042580/
  - https://ratatoskr.run/kexec/2026/06/17099720/t
  - https://ratatoskr.run/kexec/2026/07/17329439/t
  - https://ubuntu.com/blog/canonical-announces-live-kernel-patching-for-arm64
  - https://lwn.net/Articles/1089791/
  - https://lkml.iu.edu/2601.3/05227.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Change a Running Kernel|Three Ways to Change a Running Kernel]]
    - [[#ftrace as a Redirect Mechanism|ftrace as a Redirect Mechanism]]
    - [[#Why Changing Code Is Not Enough - Consistency|Why Changing Code Is Not Enough - Consistency]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Livepatch Module|A Livepatch Module]]
    - [[#Redirecting Calls|Redirecting Calls]]
    - [[#The Per-Task Consistency Model|The Per-Task Consistency Model]]
    - [[#Cumulative Patches, Shadow Variables and State|Cumulative Patches, Shadow Variables and State]]
    - [[#Building Patches - kpatch-build and klp-build|Building Patches - kpatch-build and klp-build]]
    - [[#kexec - Loading a Kernel From a Kernel|kexec - Loading a Kernel From a Kernel]]
    - [[#kdump - The Crash Capture Kernel|kdump - The Crash Capture Kernel]]
    - [[#Worked Example - Sizing crashkernel and the Dump|Worked Example - Sizing crashkernel and the Dump]]
    - [[#Kexec HandOver and the Live Update Orchestrator|Kexec HandOver and the Live Update Orchestrator]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#klp-build Lands Upstream|klp-build Lands Upstream]]
    - [[#Live Update for Hypervisor Hosts|Live Update for Hypervisor Hosts]]
    - [[#Crash Dumps in 2026|Crash Dumps in 2026]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Three tools for the moment a kernel must change or has died without a normal reboot: livepatch swaps functions in place, kexec boots a new kernel straight from the old one, and kdump uses kexec to boot a spare kernel that saves the dead one's memory.*

- **Livepatch** (Linux 4.0, 2015) replaces whole kernel functions at runtime. A loaded module registers new versions; an [[Kernel Observability and Tracing|ftrace]] hook at each old function's entry redirects callers. A **per-task consistency model** (4.12) moves each task to the new code only when none of the patched functions is on its stack.
- It merged the ideas of Red Hat's **kpatch** and SUSE's **kGraft** (both 2014), after Oracle's **Ksplice** (2008) showed it was possible. Patches are built by `kpatch-build` or, since Linux 6.19, the in-tree **klp-build**.
- **kexec** loads a new kernel into memory and jumps to it, skipping firmware and boot loader (see [[Boot Process]]). `kexec_file_load` lets the kernel verify the image's signature under Secure Boot.
- **kdump** reserves memory at boot (`crashkernel=`) for a second kernel. On panic, kexec jumps there; that kernel exposes the dead kernel's memory as `/proc/vmcore`, which `makedumpfile` filters and compresses for the `crash` tool.
- **Kexec HandOver (KHO, 6.16)** and the **Live Update Orchestrator (LUO, 6.19)** turn kexec into a live-update path: memory, memfds and devices survive the reboot, so a cloud host can swap kernels while guest VMs keep running. In 2026 work focused on preserving VFIO devices and KVM `guest_memfd`.

## ***The Problem***
---
*Rebooting fixes a kernel, but reboots are expensive, and when a kernel dies you want to know why. These three tools trade some complexity for less downtime and better evidence.*

A security fix to the kernel normally means a reboot. On a laptop that's a minute; on a database server it means draining traffic, failing over and warming caches; on a cloud host it means migrating or stopping every VM on it. Operators delay reboots, and the fix sits unapplied.

There are three distinct needs:

| Need | Downtime goal | Tool |
|---|---|---|
| Fix a bug in a few functions now | Zero: nothing restarts | **Livepatch** |
| Move to a whole new kernel quickly | Seconds: skip firmware | **kexec** (plus **KHO/LUO** to keep state) |
| Find out why the kernel crashed | Capture memory before it's lost | **kdump** |

Each one runs into the same core difficulty: the kernel is the thing doing the work. Livepatch has to change code that is executing on other CPUs; kexec has to overwrite the memory it is running from; kdump has to run reliably on a machine that just proved it is broken.

## ***Foundations***
---
*Livepatch works at function granularity, relies on ftrace's entry hooks, and needs a rule for when each task may start using the new code.*

#### **Three Ways to Change a Running Kernel**

| Approach | What changes | Examples |
|---|---|---|
| **Function replacement** | Whole functions; old code stays in memory, callers are redirected | Linux livepatch, kpatch, kGraft |
| **Binary patching of call sites** | Instructions rewritten in place | Ksplice's original design (rewrote the start of old functions with jumps) |
| **Replace the whole kernel** | Everything, but with a kernel-to-kernel handover | kexec, KHO/LUO live update |

Function replacement is the upstream choice because it composes with the kernel's existing tracing hooks and module loader, and because "this function now behaves differently" is easy to reason about. It cannot easily change data structure layouts, which is the main limit on what can be live-patched.

#### **ftrace as a Redirect Mechanism**

When the kernel is built with function tracing, the compiler leaves a few bytes at the start of almost every function (a call to `__fentry__` on x86, patchable NOPs elsewhere). [[Kernel Observability and Tracing|ftrace]] turns these into calls to a handler only when something is attached. Livepatch registers an ftrace handler that does not trace at all: it changes the saved instruction pointer so that, when the handler returns, execution continues in the new function instead of the old one ([livepatch docs](https://docs.kernel.org/livepatch/livepatch.html)).

#### **Why Changing Code Is Not Enough - Consistency**

Suppose a fix changes both `A()` and `B()`, and the new `B()` expects a lock that the new `A()` takes. A task already inside old `A()` that then calls new `B()` gets a combination nobody tested. So a patch needs a rule for *when* each task switches:

- **Global stop** (kpatch's original model): stop all CPUs, check that no patched function is on any stack, switch everything at once. Simple, but it needs a quiet moment that busy systems may never have.
- **Per-task, lazy** (kGraft's model): each task switches at a safe point, like returning to user space. Never needs a global stop, but long-sleeping tasks may never get there.
- **Hybrid** (upstream since 4.12): switch tasks whose stacks are clean right away, others at their next kernel exit, and nudge stragglers.

## ***How We Got Here***
---
*Ksplice proved it in 2008; two distributions built competing tools in 2014; the kernel merged a common core in 2015 and spent the next decade making it safe on more architectures and easier to build. kexec took a parallel path from fast reboot to crash dumps to live update.*

```mermaid
timeline
    title Changing and capturing a running Linux kernel
    2005 : kexec and kdump merged (Linux 2.6.13)
    2008 : Ksplice (MIT) - rebootless updates from source diffs
    2011 : Oracle acquires Ksplice
    2014 : SUSE kGraft and Red Hat kpatch announced - kexec_file_load (3.17)
    2015 : Common livepatch core in Linux 4.0
    2017 : Hybrid per-task consistency model (4.12)
    2019 : Atomic replace for cumulative patches (5.1)
    2025 : KHO (6.16) - crashkernel from CMA (6.17) - arm64 livepatch support posted
    2026 : klp-build and LUO in 6.19 (released Feb) - VFIO and guest_memfd preservation series
```

- **kexec (2005)** was merged as a fast reboot path, and **kdump** used it at once to boot a capture kernel after a crash ([kdump docs](https://docs.kernel.org/admin-guide/kdump/kdump.html)). Before that, crash dumps needed fragile in-kernel dump code running on the crashed kernel itself.
- **Ksplice** (Jeff Arnold and Frans Kaashoek, MIT, 2008) built rebootless updates by compiling the kernel twice and comparing object code; Oracle bought it in 2011 and kept it for its own Linux.
- **kpatch and kGraft (2014).** Red Hat's kpatch used `stop_machine` and stack checks; SUSE's kGraft (Jiri Kosina, Jiri Slaby) switched tasks lazily, borrowing RCU's idea of waiting for each thread to pass a quiescent point ([kGraft](https://en.wikipedia.org/wiki/KGraft), [Red Hat](https://www.redhat.com/en/blog/live-kernel-patching-update), [SUSE](https://www.suse.com/blog/upstream-live-patching-yet/)). Neither could get the other's model upstream.
- **Linux 4.0 (2015)** merged the parts they agreed on: function redirection through ftrace and a `klp_*` registration API, with no consistency model at all ([pull request, "for 3.20"](https://lkml.iu.edu/hypermail/linux/kernel/1502.1/00753.html)).
- **Linux 4.12 (2017)** added Josh Poimboeuf's hybrid consistency model ([v4 cover letter](https://lore.kernel.org/lkml/cover.1484839971.git.jpoimboe@redhat.com/), [4.12 pull](https://lkml.iu.edu/1705.0/01102.html)). It depends on **reliable stack traces**, which is why x86's ORC unwinder and objtool's stack validation matter here, and why each new architecture takes years.
- **kexec_file_load (3.17)** let the kernel itself load and verify a signed image, so kexec could coexist with Secure Boot and [[Kernel Security Hardening|lockdown]], which blocks the older `kexec_load` of arbitrary images.

## ***How It Works***
---
*Livepatch: a module registers replacement functions, ftrace redirects callers, and each task migrates when its stack is clean. kexec: stage a new kernel in memory and jump. kdump: keep a kernel in reserve for the crash.*

#### **A Livepatch Module**

A live patch is an ordinary kernel module that describes which functions it replaces. This is the kernel's own sample, which changes what `/proc/cmdline` prints:

```c
static int livepatch_cmdline_proc_show(struct seq_file *m, void *v)
{
        seq_printf(m, "%s\n", "this has been live patched");
        return 0;
}

static struct klp_func funcs[] = {
        { .old_name = "cmdline_proc_show",
          .new_func = livepatch_cmdline_proc_show, },
        { }
};

static struct klp_object objs[] = {
        { /* name == NULL means vmlinux */ .funcs = funcs, },
        { }
};

static struct klp_patch patch = { .mod = THIS_MODULE, .objs = objs, };

static int livepatch_init(void)
{
        return klp_enable_patch(&patch);
}
```

In plain words: "find `cmdline_proc_show` in the core kernel and send its callers to my version". A `klp_object` can also name a module; if that module isn't loaded yet, the patch is applied when it loads. Once enabled, the patch appears under `/sys/kernel/livepatch/<name>/` with `enabled` and `transition` files.

#### **Redirecting Calls**

```mermaid
flowchart LR
    C[Caller] -->|call old_func| F[old_func entry: __fentry__ hook]
    F --> H[klp_ftrace_handler]
    H -->|task patched? set IP to new_func| N[new_func]
    H -->|task not yet patched| O[rest of old_func]
    N --> R[Return to caller]
    O --> R
```

The handler looks up the most recent patch for this function on a per-function stack (several patches can stack on one function), then checks the *current task's* patch state. That is how both versions can run at the same time during a transition: tasks already switched get new code, tasks still pending keep the old.

#### **The Per-Task Consistency Model**

Every task carries a flag (`TIF_PATCH_PENDING`) and a patch state. When a patch is enabled ([livepatch docs](https://docs.kernel.org/livepatch/livepatch.html)):

1. All tasks are marked pending, and the redirect is installed.
2. **Stack check**: periodically, the kernel walks each sleeping task's stack. If no function being patched appears on it, the task is switched. This needs a *reliable* unwinder; when the stack can't be trusted, the task waits.
3. **Kernel exit**: a task returning to user space (from a syscall, interrupt or signal) is by definition not inside any kernel function, so it switches there.
4. **Idle**: each CPU's idle task switches in the idle loop.
5. **Stragglers**: every 15 seconds the kernel sends a fake signal to tasks still pending, which wakes sleeping ones and pushes them through kernel exit. As a last resort an admin can write 1 to `force`, which clears `TIF_PATCH_PENDING` on every task without checks; the patch module can then never be removed. Writing the opposite value to `enabled` cancels a transition, and `/proc/<pid>/patch_state` shows which tasks are holding it up.

```mermaid
sequenceDiagram
    participant Admin
    participant Klp as livepatch core
    participant T1 as Task in user space
    participant T2 as Task sleeping in old_func
    Admin->>Klp: insmod patch.ko (klp_enable_patch)
    Klp->>T1: mark pending
    Klp->>T2: mark pending
    T1->>Klp: next syscall return - switch to patched
    Klp->>T2: stack check fails (old_func on stack)
    T2->>T2: wakes, returns from old_func
    Klp->>T2: stack check passes - switch
    Klp->>Admin: transition = 0, patch fully applied
```

Disabling a patch runs the same transition in reverse. Kernel threads that never return to user space have to call `klp_update_patch_state()` at safe points in their loops, or be caught by the stack check.

#### **Cumulative Patches, Shadow Variables and State**

- **Atomic replace** (5.1): a patch can declare `.replace = true`, meaning "I contain every fix so far". It takes over from all older patches in one transition, then the old ones can be unloaded. Distributions ship live patches this way, so each new patch is the whole set.
- **Shadow variables**: since a patch can't change a structure's layout, it can attach extra data to an existing object by its address (`klp_shadow_alloc(obj, id, ...)`, `klp_shadow_get()`), like a side hash table of new fields.
- **System state tracking**: patches can record that they changed some global state (for example, enabled a mitigation), so a later cumulative patch knows whether it must keep doing so.
- **Pre/post callbacks** run code before or after a transition, for fixes that need a one-time setup.

#### **Building Patches - kpatch-build and klp-build**

Writing patch modules by hand is error-prone, because the compiler inlines functions, clones them (`foo.constprop.0`), and moves code around, so a one-line source change can alter many object-code functions. Both tools take the "compile twice and diff" approach:

1. Build the kernel from the original source and from the patched source with `-ffunction-sections -fdata-sections`, so each function is a separate section.
2. Compare the two object files function by function; keep only changed functions and new ones.
3. Resolve references from changed code to *unexported* local symbols in the running kernel with special livepatch relocations, which the module loader applies at load time.
4. Emit a livepatch module.

`kpatch-build` has done this out of tree since 2014. Josh Poimboeuf's **klp-build** reimplements it inside the kernel tree on top of objtool, which already parses every object file; it was merged for Linux 6.19 ([objtool pull for 6.19](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00371.html), [LWN](https://lwn.net/Articles/1020723)).

#### **kexec - Loading a Kernel From a Kernel**

| Step | What happens |
|---|---|
| Load | `kexec -l bzImage --initrd=... --append=...` calls `kexec_load()` or `kexec_file_load()`. The image is copied into kernel memory as scattered segments. |
| Verify | With `kexec_file_load`, the kernel checks the image's signature (required under lockdown). A small "purgatory" stub later checks a SHA-256 of the segments. |
| Shut down | `kexec -e` (or `systemctl kexec`) stops devices via their shutdown hooks and takes CPUs offline. |
| Relocate and jump | With interrupts off, the kernel copies segments to their final addresses (possibly over itself), runs purgatory, and jumps to the new kernel's entry point with boot parameters. |

Firmware never runs, so a reboot that takes minutes on a big server (memory training, option ROMs) can take seconds. The cost: devices must be left in a state the new kernel's drivers can take over, which isn't always true. See [[Boot Process]] for where kexec sits among boot paths.

#### **kdump - The Crash Capture Kernel**

```mermaid
flowchart TD
    B[Boot with crashkernel=512M] --> L[kexec -p loads capture kernel and initramfs into reserved region]
    L --> R[System runs normally]
    R --> P{Panic, oops with panic_on_oops, or NMI watchdog}
    P --> S[crash_kexec: save CPU registers, minimal shutdown]
    S --> J[Jump to capture kernel - no firmware, old RAM untouched]
    J --> V[Capture kernel boots in reserved memory only - exposes old memory as /proc/vmcore]
    V --> M[makedumpfile filters and compresses - writes vmcore to disk or network]
    M --> X[Reboot into normal kernel - analyse with crash]
```

Details ([kdump docs](https://docs.kernel.org/admin-guide/kdump/kdump.html)):

- The capture kernel is loaded in advance with `kexec -p` into memory reserved at boot. On a crash, the dying kernel does as little as possible (save registers, stop other CPUs) and jumps; it does not trust its own drivers.
- The capture kernel is told, through an ELF header (`elfcorehdr=`), which physical ranges belonged to the old kernel. `/proc/vmcore` presents them as an ELF core file.
- `vmcoreinfo` is a small note the old kernel prepared with structure offsets and symbol addresses, so tools can make sense of the dump without the exact debug build.
- **makedumpfile** walks the old kernel's page structures to drop pages that aren't useful. Its dump level is a bitmask: 1 = zero pages, 2 = page cache, 4 = private page cache, 8 = user process data, 16 = free pages; `-d 31` drops all five, keeping essentially kernel memory. It also compresses (zlib, lzo, snappy, zstd).
- **crash** (originally from Red Hat) opens the result with the matching `vmlinux` debug file to inspect tasks, stacks, logs and structures.

#### **Worked Example - Sizing crashkernel and the Dump**

`crashkernel=` accepts ranges keyed on installed RAM ([kdump docs](https://docs.kernel.org/admin-guide/kdump/kdump.html)):

```text
crashkernel=1G-4G:192M,4G-64G:256M,64G-:512M
```

Read as: "on 1-4 GiB machines reserve 192 MiB, on 4-64 GiB reserve 256 MiB, above 64 GiB reserve 512 MiB". On a 128 GiB server that is 512 MiB, or

$$\frac{512\ \text{MiB}}{128 \times 1024\ \text{MiB}} = 0.39\%$$

of RAM held back for a kernel that may never run.

Now the dump itself. Writing all 128 GiB at a sustained 1 GB/s takes about 137 s ($128 \times 1.074 / 1$). If filtering at `-d 31` leaves, say, 4% of pages (kernel memory on a busy server is often a few percent of RAM), the capture kernel writes about 5.1 GiB, about 5.5 s before compression. That difference is why distributions default to heavy filtering: the machine is down for the whole capture.

#### **Kexec HandOver and the Live Update Orchestrator**

Plain kexec throws away everything. **KHO** (Linux 6.16) lets the old kernel hand specific memory to the new one ([KHO concepts](https://docs.kernel.org/6.16/core-api/kho/concepts.html), [LWN](https://lwn.net/Articles/1020700/)):

- Subsystems mark folios or ranges to preserve and describe them in a **flattened device tree** passed to the new kernel.
- The new kernel must not hand out preserved pages during early boot. KHO reserves **scratch areas**: the only memory early boot allocators use, so they can't land on preserved data before the description has been read.
- After boot, subsystems in the new kernel look up their nodes in the tree and take back their memory.

**LUO** (Linux 6.19) builds a user-space-facing flow on top ([LUO docs](https://docs.kernel.org/core-api/liveupdate.html), [Phoronix](https://www.phoronix.com/news/Linux-6.19-Live-Update-LUO)): a privileged agent (a VMM, or since systemd v261 PID 1) registers file descriptors such as memfds, VFIO devices and iommufd objects; LUO freezes them during the `reboot` syscall, the new kernel restores them, and user space retrieves each by token before a final "finish" step. The intent is that a guest VM's memory and passthrough devices keep working through a host kernel swap measured in seconds, with the VMM process restarted around it.

## ***Where It Is Now***
---
*As of December 2026: patch building moved in-tree, live update is a hypervisor-vendor project with weekly calls, and crash dumping is being made cheaper to reserve.*

#### **klp-build Lands Upstream**

With klp-build in 6.19, the kernel builds its own livepatch modules; objtool's knowledge of every function's code and relocations replaces kpatch-build's separate ELF tooling ([objtool pull](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00371.html)). Fixes continued into 2026, for example for `CONFIG_MODULE_SRCVERSION_ALL` builds in January ([fix](https://lkml.iu.edu/2601.3/05227.html)). arm64 livepatch support (`HAVE_LIVEPATCH`) was posted by Song Liu through v5 in June 2025 ([v5](https://lkml.indiana.edu/hypermail/linux/kernel/2506.3/10550.html)); Canonical announced live kernel patching for arm64 in its Livepatch service ([Ubuntu blog](https://ubuntu.com/blog/canonical-announces-live-kernel-patching-for-arm64)).

#### **Live Update for Hypervisor Hosts**

- **VFIO preservation** keeps a passthrough device (a GPU or NIC given to a guest) running across the kexec, without resetting it or losing its DMA mappings ([LWN](https://lwn.net/Articles/1042580/)).
- **guest_memfd preservation** for KVM went from an RFC in May 2026 through v4 in July 2026 ([v4 thread](https://ratatoskr.run/kexec/2026/07/17329439/t)); guest_memfd backs confidential VMs and is where guest memory increasingly lives (see [[Confidential Computing]]).
- A "Hypervisor Live Update" group of cloud and kernel developers holds regular calls with public notes on the kexec list ([June 1, 2026 notes](https://ratatoskr.run/kexec/2026/06/17099720/t)).
- Huge pages are the next obstacle: Linux 7.3 lets KHO allocate boot-time huge pages outside its scratch area, a prerequisite for keeping 1 GiB HugeTLB guest memory across an update; HugeTLB preservation itself is not there yet ([LWN, Aug 2026](https://lwn.net/Articles/1089791/), see [[Huge Pages and Folios]]).

#### **Crash Dumps in 2026**

The cost of `crashkernel=` is that hundreds of megabytes sit unused. Jiri Bohac's series, merged in Linux 6.17 (September 2025, [Kernelnewbies](https://kernelnewbies.org/Linux_6.17)), adds `crashkernel=1G,cma`: the crash kernel and initrd stay in a small normal reservation, and the rest comes from **CMA**, so movable allocations can use it until a crash ([v5, June 2025](https://lkml.rescloud.iu.edu/2506.1/06638.html)). The catch is DMA: a device may still be writing into a pinned page in that area when the crash kernel boots. The series waits 10 seconds before starting the crash kernel so pending transfers can finish, and the documentation says plainly that this makes kdump less reliable, a trade for people who prefer a less reliable dump to none. Movable pages that lived there are missing from the dump. The first version covered x86 only; other architectures were left to follow-up series.

## ***Trade-offs & Open Problems***
---
*Each tool buys uptime or evidence with complexity in the most delicate parts of the kernel.*

| Tool | Gains | Costs |
|---|---|---|
| Livepatch | No restart; fixes applied in minutes | Function granularity only; data layout changes are hard; each patch needs expert review; relies on reliable stack unwinding |
| `force` transition | Completes a stuck patch | No consistency guarantee; kernel is tainted |
| kexec reboot | Skips firmware: seconds instead of minutes | Devices must survive the handover; firmware-level fixes don't apply |
| kdump | Full post-mortem evidence | Reserved memory; capture time scales with RAM; capture kernel can itself fail on bad hardware |
| KHO/LUO | Keeps VMs and devices alive across a kernel swap | Every preserved subsystem needs a stable serialisation format between two kernel versions |

Open problems:

- **What can't be livepatched**: changes to structures, to functions that never return (the scheduler's core loop), to early boot code, to functions ftrace can't trace (`notrace`, some inlined code), or to assembly without proper annotations. Kretprobes on a patched function conflict with the redirect, so the docs warn against combining them. Shadow variables cover some cases at the price of clumsy code.
- **Livepatch and security**: the same ability to rewrite functions at runtime is what rootkits want, so patches must be signed modules and lockdown applies.
- **Versioned handover formats**: KHO/LUO need an ABI between *two kernel versions* for each preserved object, a new kind of compatibility promise inside the kernel.
- **Crash dumps from confidential VMs and huge memory hosts**: encrypted guest memory can't be read by the host, and multi-terabyte hosts make even filtered dumps slow.

## ***Resources***
---
*Kernel documentation for the mechanisms, mailing-list posts for the history and 2026 state.*

**Livepatch**
- [Livepatch documentation](https://docs.kernel.org/livepatch/livepatch.html): ftrace redirection, consistency model, sysfs, limitations.
- [Live patching pull for 3.20/4.0 (2015)](https://lkml.iu.edu/hypermail/linux/kernel/1502.1/00753.html) and [livepatching for 4.12](https://lkml.iu.edu/1705.0/01102.html).
- [Hybrid consistency model cover letter (2017)](https://lore.kernel.org/lkml/cover.1484839971.git.jpoimboe@redhat.com/).
- [Red Hat: live kernel patching update](https://www.redhat.com/en/blog/live-kernel-patching-update), [SUSE: upstream live patching](https://www.suse.com/blog/upstream-live-patching-yet/), [kGraft (Wikipedia)](https://en.wikipedia.org/wiki/KGraft).
- [klp-build (LWN)](https://lwn.net/Articles/1020723) and [objtool changes for 6.19](https://lkml.iu.edu/hypermail/linux/kernel/2512.0/00371.html).
- [arm64: Implement HAVE_LIVEPATCH v5](https://lkml.indiana.edu/hypermail/linux/kernel/2506.3/10550.html) and [Canonical on arm64 Livepatch](https://ubuntu.com/blog/canonical-announces-live-kernel-patching-for-arm64).

**kexec, kdump and live update**
- [Kdump documentation](https://docs.kernel.org/admin-guide/kdump/kdump.html).
- [kdump: crashkernel reservation from CMA, v5](https://lkml.rescloud.iu.edu/2506.1/06638.html).
- [KHO concepts (6.16)](https://docs.kernel.org/6.16/core-api/kho/concepts.html) and [LWN on KHO](https://lwn.net/Articles/1020700/).
- [Live Update Orchestrator docs](https://docs.kernel.org/core-api/liveupdate.html) and [LUO merged for 6.19 (Phoronix)](https://www.phoronix.com/news/Linux-6.19-Live-Update-LUO).
- [VFIO live update support (LWN)](https://lwn.net/Articles/1042580/), [guest_memfd preservation v4](https://ratatoskr.run/kexec/2026/07/17329439/t), [Hypervisor Live Update notes](https://ratatoskr.run/kexec/2026/06/17099720/t).

## ***Related Notes***
---
*The hooks livepatch uses, the boot path kexec skips, and the memory and devices live update must preserve.*

- [[Boot Process]] — Firmware, boot loaders, Secure Boot and the kexec/KHO/LUO overview this note expands.
- [[Kernel Observability and Tracing]] — ftrace, the `__fentry__` hooks livepatch redirects through, and reliable stack unwinding.
- [[Kernel Security Hardening]] — Lockdown, module signing and why unsigned kexec is blocked.
- [[Integrity Measurement and IPE]] — IPE's `KEXEC_IMAGE` and `KMODULE` rules for what may be loaded.
- [[Kernel Architectures]] — Why a monolithic kernel needs these tools; microkernels restart components instead.
- [[Device Drivers and the Driver Model]] — Shutdown hooks kexec calls and devices that must survive a handover.
- [[Virtualization and Hypervisors]] — The hosts that want live update; VFIO passthrough.
- [[Confidential Computing]] — guest_memfd and encrypted guest memory.
- [[Huge Pages and Folios]] — HugeTLB pages that live update must preserve.
- [[Memory Compaction and Anti-Fragmentation]] — CMA, now also used for the crash kernel reservation.
- [[Read-Copy-Update (RCU)]] — The quiescent-state idea kGraft's lazy switching borrowed.
- [[OOM Handling and Pressure Stall Information]] — The other "kernel is in trouble" path: panic on OOM can feed kdump.
