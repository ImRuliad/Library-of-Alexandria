---
tags:
  - operating-systems
  - kernels
  - security
  - audit
  - auditd
  - logging
  - lsm
  - landlock
status: complete
sources:
  - https://lkml.indiana.edu/hypermail/linux/kernel/0403.1/0966.html
  - https://lwn.net/Articles/79326/
  - https://googlers.googlesource.com/maze/linux/+/v2.6.16/kernel/audit.c
  - https://github.com/torvalds/linux/blob/master/kernel/auditsc.c
  - https://man7.org/linux/man-pages/man8/auditctl.8.html
  - https://www.man7.org/linux/man-pages/man7/audit.rules.7.html
  - https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/9/html/security_hardening/understanding-audit-log-files_auditing-the-system
  - https://docs.redhat.com/de/documentation/red_hat_enterprise_linux/10/html/using_selinux/troubleshooting-problems-related-to-selinux
  - https://docs.kernel.org/admin-guide/LSM/landlock.html
  - https://docs.kernel.org/userspace-api/landlock.html
  - https://lore.kernel.org/all/29151.1282270393@neuling.org/T/
  - https://lore.kernel.org/lkml/1583474.SDnjg18Qf7@x2/T/
  - https://lwn.net/Articles/600568/
  - https://pagure.io/fesco/issue/1311
  - https://listman.redhat.com/archives/linux-audit/2015-January/010180.html
  - https://listman.redhat.com/archives/linux-audit/2021-September/018355.html
  - https://www.phoronix.com/news/SELinux-IO_uring-Linux-5.16
  - https://lwn.net/Articles/842353
  - https://slack.engineering/syscall-auditing-at-scale/
  - https://docs.rs/crate/laurel/0.8.1/source/README.md
  - https://arxiv.org/pdf/2307.15895
  - https://par.nsf.gov/servlets/purl/10554458
  - https://thehackernews.com/2025/04/linux-iouring-poc-rootkit-bypasses.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2509.3/07779.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2602.0/04656.html
  - https://lkml.iu.edu/2604.1/09220.html
  - https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2605.1/11806.html
  - https://kernsec.org/pipermail/linux-security-module-archive/2026-August/059040.html
  - https://lwn.net/Articles/1101211/
  - https://lists.linux-audit.osci.io/archives/list/linux-audit@lists.linux-audit.osci.io/2026/3/
  - https://github.com/linux-audit/audit-userspace/releases
  - https://lwn.net/Articles/629155/
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Logging Versus Tracing|Logging Versus Tracing]]
    - [[#Who Did It — auid and Sessions|Who Did It — auid and Sessions]]
    - [[#Events and Records|Events and Records]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pieces|The Pieces]]
    - [[#The Life of a Syscall Event|The Life of a Syscall Event]]
    - [[#Filter Lists and Rules|Filter Lists and Rules]]
    - [[#Reading a Record|Reading a Record]]
    - [[#How LSM Denials Reach the Log|How LSM Denials Reach the Log]]
    - [[#Landlock's Audit Records and Controls|Landlock's Audit Records and Controls]]
    - [[#io_uring Operations|io_uring Operations]]
    - [[#Backlog, Loss and Failure Modes|Backlog, Loss and Failure Modes]]
    - [[#What Syscall Auditing Costs|What Syscall Auditing Costs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*The Linux audit subsystem is the kernel's built-in security event log: it records who did what (which system call, which file, which denial) and hands those records to a user-space daemon, `auditd`, over netlink. It is what compliance regimes and SELinux troubleshooting rely on, and it is also a known source of per-syscall overhead.*

- **What it is:** kernel code (`kernel/audit.c`, `auditsc.c`, `auditfilter.c`) that builds structured records about security-relevant events and queues them to user space through a `NETLINK_AUDIT` socket, with no new system calls ([Faith, 2004](https://lkml.indiana.edu/hypermail/linux/kernel/0403.1/0966.html); [LWN](https://lwn.net/Articles/79326/)). `auditd` writes them to `/var/log/audit/audit.log` and feeds plugins; `auditctl` loads rules; `ausearch` and `aureport` query the log.
- **Two halves:** events that kernel code logs on its own (SELinux AVC denials, Landlock denials, logins sent by PAM, netfilter packets) and **syscall auditing**, where rules decide which system calls produce a `SYSCALL` record plus its `PATH`, `CWD` and `PROCTITLE` companions ([Red Hat](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/9/html/security_hardening/understanding-audit-log-files_auditing-the-system)).
- **Identity that survives `su` and `sudo`:** every record carries the **audit UID** (`auid`), set at login and unchanged by later identity switches, plus a session ID (`ses`).
- **LSM denials:** SELinux has always logged `type=AVC` records; since 6.15 Landlock logs `LANDLOCK_ACCESS` and `LANDLOCK_DOMAIN` records, and sandboxed programs can tune what is logged (see [[Linux Security Modules and Landlock]]) ([kernel docs](https://docs.kernel.org/admin-guide/LSM/landlock.html)).
- **The cost:** once syscall auditing is on, every system call of an audited task takes a slower entry and exit path, even with zero rules. Measured overheads range from about 25 ns to 170 ns per syscall on 2014 hardware ([FESCo #1311](https://pagure.io/fesco/issue/1311)), and much more once rules match and events must be written. Under event floods it drops records rather than slow the system ([Jiang et al., 2023](https://arxiv.org/pdf/2307.15895)).
- **Late 2026:** maintenance-mode kernel work led by Paul Moore (multi-LSM labels in records, netfilter ports, `AUDIT_LOCKED` fixes), `audit-userspace` 4.2 with TLS remote logging, and Landlock 7.4 logging namespace and capability denials ([audit pulls](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/04656.html); [releases](https://github.com/linux-audit/audit-userspace/releases); [kernel docs](https://docs.kernel.org/admin-guide/LSM/landlock.html)).

## ***The Problem***
---
*Prevention fails sometimes, so security needs a record of what happened that an attacker on the machine can't easily rewrite. Ordinary logs are written by programs that may be compromised and describe what the program chose to say; the audit trail is written by the kernel and describes what processes actually did.*

Four needs drove the design:

| Need | Example | What audit supplies |
|---|---|---|
| **Accountability** | Which human deleted `/etc/shadow.bak`, even if they did it through `sudo`? | `auid` and `ses` on every record |
| **Compliance evidence** | Government and payment-card rules that require logging changes to user accounts and security files | Rules that watch files and system calls, and a log that can be locked against changes (`-e 2`) |
| **Debugging mandatory access control** | Why did the web server get "permission denied" when the file mode looks fine? | SELinux and Landlock denial records, joined to the system call that hit them |
| **Detection** | A process starts making `ptrace` or `init_module` calls it never made before | Syscall rules streamed to a security pipeline (Slack's go-audit) |

The tension is that these needs want *complete* records, while a kernel that logs every system call slows everything down. The audit subsystem's history is a search for the right compromise between completeness, cost and what happens when the log can't keep up.

## ***Foundations***
---
*Three ideas make the rest readable: audit is a log rather than a tracer, it tracks the human behind a process rather than the current user ID, and one "event" is a group of records that share a timestamp and serial number.*

### Logging Versus Tracing

[[Kernel Observability and Tracing]] tools (tracepoints, kprobes, [[eBPF]]) answer performance and debugging questions; they can lose events, and nobody expects them to be complete. Audit is meant to be a **security record**:

| Property | Audit | Tracing |
|---|---|---|
| Goal | Who did what, for later accountability | What is slow or broken right now |
| When the consumer falls behind | Configurable: drop with a count, print to the kernel log, or panic the machine | Drop and count |
| Configuration | Rules can be locked until reboot | Root can change anything at any time |
| Format | Stable, key=value text records parsed by `ausearch` and SIEMs | Free-form or binary, tool-specific |
| Identity | `auid`, `ses`, SELinux context on every record | Whatever the probe collects |

A 2014 LWN article argued that new audit features should build on the tracing hooks, which cost almost nothing when disabled; audit kept its own hooks, partly because rebuilding it without breaking users would be hard ([LWN](https://lwn.net/Articles/600568/)).

### Who Did It — auid and Sessions

A process has a real UID, an effective UID, saved and file-system UIDs (see [[Processes and Threads]]), and all of them change when someone runs `su` or `sudo`. Audit adds one more, the **login UID** (`auid`, exposed as `/proc/<pid>/loginuid`). It is set when a user logs in and "stays the same even after switching accounts", and `ses` names the login session that started the process ([Red Hat](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/9/html/security_hardening/understanding-audit-log-files_auditing-the-system)). Daemons started at boot have no login, so their `auid` is "unset" (shown as `4294967295`, or `-1`); rules commonly filter on `auid>=1000 -F auid!=unset` to mean "actions by real users".

### Events and Records

An **event** is everything audit knows about one occurrence. It is written as several **records** (lines), each tagged `msg=audit(<seconds>.<ms>:<serial>)`; records with the same stamp belong together. A failed `open` of a watched file, for example, produces a `SYSCALL` record (the call and the process), a `CWD` record (working directory), one `PATH` record per path name touched, and a `PROCTITLE` record (the full command line, hex-encoded so spaces and quotes can't fool the parser) ([Red Hat](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/9/html/security_hardening/understanding-audit-log-files_auditing-the-system)). Because records of different events can interleave and arrive out of order, tools must regroup them by serial number, which is one reason Slack wrote its own collector ([Slack](https://slack.engineering/syscall-auditing-at-scale/)).

## ***How We Got Here***
---
*Audit arrived in 2004 as a "lightweight" Red Hat framework to complement SELinux, grew the features government certification wanted, then spent the 2010s under fire for its cost. Since 2021 its new work has been plugging gaps: io_uring, multiple LSMs and Landlock.*

```mermaid
timeline
    title Linux audit subsystem
    2004 : Rik Faith posts the lightweight auditing framework (March), merged for 2.6.6
    2005-2006 : HP and IBM add filter comparisons, IPC and file-system data, subject and object labels
    2010 : No-rules audit measured at 739 vs 205 cycles per null syscall on POWER
    2014 : Lutomirski reports audit bugs and overhead; Fedora defaults to "-a task,never"
    2016 : Slack open-sources go-audit
    2021 : io_uring operations audited (5.16); container-ID series reaches v11
    2025 : Landlock audit records (6.15); multi-LSM labels in records (6.18)
    2026 : Netfilter ports (7.0), AUDIT_LOCKED fixes (7.1), Landlock namespace and capability records (7.4)
```

- **The original design (2004).** Rik Faith posted the "Light-weight Auditing Framework" on 11 March 2004 as a low-overhead syscall audit facility that "LSM components such as SELinux" could use. It defers work until a record is actually needed: it allocates a per-task context, keeps pointers to file names instead of copying them, records inode data during path lookup, and filters in the kernel ([LKML](https://lkml.indiana.edu/hypermail/linux/kernel/0403.1/0966.html)). The file's stated goals were to "integrate fully with SELinux", keep run-time overhead minimal "when syscall auditing is disabled", allow `audit=0` at boot, and talk to user space over netlink ([audit.c, 2.6.16](https://googlers.googlesource.com/maze/linux/+/v2.6.16/kernel/audit.c)). LWN expected it in 2.6.6; it already shipped in Fedora Core 2 test 2 ([LWN](https://lwn.net/Articles/79326/)).
- **Growing for certification (2005-2006).** The `auditsc.c` header credits HP and IBM for comparison operators in filters, POSIX message queue support, extra file-system information and SELinux subject and object labels ([auditsc.c](https://github.com/torvalds/linux/blob/master/kernel/auditsc.c)).
- **The cost argument (2010-2014).** In 2010 Michael Neuling and Anton Blanchard found a null system call took about 739 cycles with audit enabled and no rules, but about 205 after adding one `-a task,never` rule. Eric Paris explained why the kernel couldn't simply skip the work when no rules were loaded: SELinux and other LSM denials can trigger audit records too ([thread](https://lore.kernel.org/all/29151.1282270393@neuling.org/T/)). In 2014 Andy Lutomirski showed that on stock Fedora, with "No rules", `__audit_syscall_entry` and `__audit_syscall_exit` took over 20% of syscall overhead ([thread](https://lore.kernel.org/lkml/1583474.SDnjg18Qf7@x2/T/)), found an unchecked syscall number that could oops the kernel, and proposed marking the whole subsystem broken ([LWN](https://lwn.net/Articles/600568/)). Fedora's FESCo then voted 6-0-0 to "turn off syscall auditing for all processes by default" by shipping a `task,never` rule ([FESCo #1311](https://pagure.io/fesco/issue/1311)).
- **Users route around `auditd` (2016 on).** Slack replaced the user-space half with go-audit, which reads netlink directly and emits one JSON object per event, shipping "hundreds of gigabytes per day" from about 5,500 instances ([Slack](https://slack.engineering/syscall-auditing-at-scale/)). LAUREL took the plugin route instead, enriching `auditd` events with JSON and parent-process details ([LAUREL](https://docs.rs/crate/laurel/0.8.1/source/README.md)).
- **Containers never got an audit ID.** Richard Guy Briggs's "audit container identifier" series added `/proc` controls, `CONTAINER_OP` and `CONTAINER_ID` records and nesting rules; its v11 posting in January 2021 is the last version found here, and mainline audit has no container-ID record ([LWN](https://lwn.net/Articles/842353)).
- **io_uring (2021).** Because [[io_uring]] operations aren't system calls, Paul Moore's 5.16 series added a separate audit path for them, alongside LSM hooks ([Phoronix](https://www.phoronix.com/news/SELinux-IO_uring-Linux-5.16)).

## ***How It Works***
---
*The kernel builds records in a per-task context, decides at syscall exit whether they are worth keeping, and queues them to a kernel thread that ships them over netlink. Everything interesting is in the filters, the identity fields and what happens when the queue fills.*

### The Pieces

```mermaid
flowchart LR
    subgraph Kernel
        S[Syscall entry and exit hooks] --> F[Rule filters<br/>task / exit / filesystem / io_uring]
        L[LSMs: SELinux, AppArmor,<br/>Smack, Landlock] --> B
        O[Other callers: netfilter,<br/>fanotify, module loads] --> B
        F --> B[Audit buffers]
        B --> Q[Backlog queue<br/>default limit 64]
        Q --> K[kauditd thread]
    end
    K -- NETLINK_AUDIT --> D[auditd]
    U[PAM, sshd, sudo<br/>user-space messages] -- NETLINK_AUDIT --> F2[user filter] --> Q
    D --> Log["/var/log/audit/audit.log"]
    D --> P[Plugins: syslog,<br/>audisp-remote, LAUREL]
    C[auditctl / augenrules] -- rules --> F
```

| Component | Role |
|---|---|
| `kernel/audit.c` | Netlink interface, backlog queue, `kauditd`, enable and failure settings |
| `kernel/auditsc.c` | Per-task audit context, syscall entry and exit, `PATH`/`CWD`/`EXECVE` collection |
| `kernel/auditfilter.c` | Rule lists and matching |
| `auditd` | Receives records, writes the log, rotates and checks disk space, dispatches to plugins through `libauplugin` (4.1+) |
| `auditctl`, `augenrules` | Load rules and control settings |
| `ausearch`, `aureport`, `auparse` | Regroup records into events, interpret numbers, report |

If no daemon is listening, kernel-originated messages fall back to the kernel log (`printk`) ([LWN](https://lwn.net/Articles/79326/)), which is where many people first see SELinux AVC lines.

### The Life of a Syscall Event

```mermaid
flowchart TD
    A["fork/clone: task filter runs"] -->|"matches 'never'"| N["No audit context;<br/>syscall-audit work flag clear: fast path"]
    A -->|otherwise| C["Context allocated;<br/>syscall-audit work flag set"]
    C --> E["Entry: record syscall number,<br/>arch and first arguments"]
    E --> R["Syscall runs: getname() and path lookup<br/>add audit_names; an LSM denial adds its record"]
    R --> X["Exit: exit filter (syscall rules)<br/>and inode filters (path and dir rules)"]
    X -->|"no rule matched,<br/>nothing else logged"| Z[Discard and reset context]
    X -->|"rule matched or<br/>an LSM logged"| W["Emit SYSCALL, CWD, PATH,<br/>PROCTITLE records"]
    W --> Q["Backlog queue → kauditd → netlink → auditd"]
```

The key decisions, in plain words:

1. **At process creation** the kernel runs the *task* filter list (`audit_filter_task()`). A `never` match means the task gets no audit context at all, so its system calls skip audit entirely. No match leaves the context in the **build** state: collect information in case it's needed ([auditsc.c](https://github.com/torvalds/linux/blob/master/kernel/auditsc.c); [thread](https://lore.kernel.org/all/29151.1282270393@neuling.org/T/)).
2. **At syscall entry** an audited task records the system call and arguments. The flag that sends a task down this path (historically `TIF_SYSCALL_AUDIT`) is per task, which is why it matters so much whether it is set ([thread](https://lore.kernel.org/lkml/1583474.SDnjg18Qf7@x2/T/)).
3. **During the call** the VFS hands audit each file name it resolves, which becomes an `audit_names` entry and later a `PATH` record; the original design avoided copying names by reusing `getname()` buffers ([LKML](https://lkml.indiana.edu/hypermail/linux/kernel/0403.1/0966.html)).
4. **At syscall exit** `audit_filter_syscall()` checks the exit list and `audit_filter_inodes()` checks path rules against the collected inodes. Only if something matched, or something else (an LSM denial) already made the event worth recording, are records emitted; otherwise the context is reset ([auditsc.c](https://github.com/torvalds/linux/blob/master/kernel/auditsc.c)).

### Filter Lists and Rules

Rules are appended to one of six lists, each checked at a different moment ([auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html)):

| List | When it is checked | Typical use |
|---|---|---|
| `task` | At `fork`/`clone`, with only creation-time fields (uid, gid) | `-a task,never` to switch syscall auditing off |
| `exit` | At every audited syscall exit | Almost all syscall and path rules |
| `user` | On messages from user space, before they reach `auditd` | Drop noisy PAM or `sudo` messages |
| `exclude` | On every record type; action is always "never" | `-a always,exclude -F msgtype=CRED_REFR` |
| `filesystem` | Per file-system type | Ignore `tracefs` or `debugfs` |
| `io_uring` | At io_uring operation exit, with `-S` naming operations | Audit chosen io_uring opcodes |

A small rules file shows the control settings and the common rule shapes:

```text
-D                                   # delete existing rules
-b 1024                              # backlog limit (kernel default is 64)
-f 1                                 # on failure: log to kernel (0 silent, 2 panic)

# Writes or attribute changes to /etc/passwd (syscall form of a watch)
-a always,exit -F arch=b64 -F path=/etc/passwd -F perm=wa -k passwd

# Failed opens by real users
-a always,exit -F arch=b64 -S openat -F success=0 -F auid>=1000 -F auid!=unset -k failed-open

-a always,exclude -F msgtype=CRED_REFR   # drop a noisy record type
-e 2                                 # lock the rules until reboot
```

Reading it line by line: `-a always,exit` appends a rule to the exit list that always records on a match; `-F` adds field conditions; `-S` names system calls; `-k` attaches a search key; `perm=wa` means writes and attribute changes. The `arch=b64` field matters because 32- and 64-bit syscall numbers "sometimes, but not always, line up", and leaving arch out selects all system calls, which hurts performance ([audit.rules(7)](https://www.man7.org/linux/man-pages/man7/audit.rules.7.html)). `-e 2` makes the configuration immutable: later changes are denied and themselves audited, and only a reboot undoes it ([auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html)).

The manual's performance advice follows from how matching works: "every syscall rule is evaluated for every syscall of every program", so merge rules that share fields (several `-S` options in one rule), and prefer path and directory rules, which are only checked on file-system calls. The old `-w` watch syntax is "deprecated due to poor system performance" in favour of the syscall form ([auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html)).

### Reading a Record

Red Hat's example is a failed `cat /etc/ssh/sshd_config` under the rule `-w /etc/ssh/sshd_config -p warx -k sshd_config` ([Red Hat](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/9/html/security_hardening/understanding-audit-log-files_auditing-the-system)). Excerpts of its four records:

```text
type=SYSCALL msg=audit(1364481363.243:24287): arch=c000003e syscall=2 success=no exit=-13 ... auid=1000 ... ses=1 comm="cat" exe="/bin/cat" subj=... key="sshd_config"
type=CWD msg=audit(1364481363.243:24287): cwd="/home/shadowman"
type=PATH msg=audit(1364481363.243:24287): item=0 name="/etc/ssh/sshd_config" inode=409248 ...
type=PROCTITLE msg=audit(1364481363.243:24287) : proctitle=636174002F6574632F7373682F737368645F636F6E666967
```

| Field | Meaning here |
|---|---|
| `arch=c000003e` | x86-64 (`AUDIT_ARCH_X86_64`) |
| `syscall=2` | `open` on x86-64 (`ausyscall` translates numbers) |
| `success=no exit=-13` | Failed with `-EACCES` |
| `auid=1000 ses=1` | The logged-in human and session, whatever UID `cat` ran as |
| `subj=` | The SELinux context of the process |
| `key="sshd_config"` | Which rule fired; what `ausearch -k sshd_config` searches |
| `proctitle=` | Hex for `cat\0/etc/ssh/sshd_config`; `ausearch -i` decodes it |

### How LSM Denials Reach the Log

[[Linux Security Modules and Landlock|Security modules]] don't need a syscall rule to log: a denial calls into the audit core directly, and if the task has an audit context the denial is folded into the same event as the system call that caused it, which is why enabling audit makes AVC messages more informative ([thread](https://lore.kernel.org/lkml/1583474.SDnjg18Qf7@x2/T/)).

**SELinux** writes `type=AVC` records ([Red Hat](https://docs.redhat.com/de/documentation/red_hat_enterprise_linux/10/html/using_selinux/troubleshooting-problems-related-to-selinux)):

```text
type=AVC msg=audit(1395177286.929:1638): avc:  denied  { read } for  pid=6591 comm="httpd" name="webpages" dev="0:37" ino=2112 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:nfs_t:s0 tclass=dir
```

In words: a process in domain `httpd_t` asked to `read` a directory labelled `nfs_t`, and policy had no allow rule. `ausearch -m AVC,USER_AVC,SELINUX_ERR,USER_SELINUX_ERR -ts recent` finds them. Policy can also contain `dontaudit` rules that silence expected denials; `semodule -DB` disables them temporarily when a denial seems to be missing ([Red Hat](https://docs.redhat.com/de/documentation/red_hat_enterprise_linux/10/html/using_selinux/troubleshooting-problems-related-to-selinux)).

**Several LSMs at once.** Audit predates LSM stacking, so a record had room for one security label. In 6.18 Casey Schaufler's patches added auxiliary records that carry each module's label for the subject and the object, touching the AppArmor, SELinux and Smack hooks ([6.18 audit pull](https://lkml.iu.edu/hypermail/linux/kernel/2509.3/07779.html)).

### Landlock's Audit Records and Controls

Landlock (ABI 7, Linux 6.15) logs through audit with two record types ([kernel docs](https://docs.kernel.org/admin-guide/LSM/landlock.html)):

- **`LANDLOCK_ACCESS`**: one per denied access, with the `domain` ID that blocked it, `blockers` naming the missing rights (`fs.write_file`, `net.connect_tcp`, `scope.signal`, and since ABI 12 `namespace.use` and `capability.use`), and object fields such as `path`, `dev` and `ino`.
- **`LANDLOCK_DOMAIN`**: `status=allocated` in the same event as a domain's first denial, naming the process that created the sandbox (`pid`, `uid`, `exe`, `comm`); `status=deallocated` when it goes away, with a `denials` count that includes denials that were not logged. Domain IDs are never reused while the system runs.

```text
type=LANDLOCK_ACCESS msg=audit(1729738800.268:30): domain=1a6fdc66f blockers=scope.signal opid=1 ocomm="systemd"
type=LANDLOCK_DOMAIN msg=audit(1729738800.268:30): domain=1a6fdc66f status=allocated mode=enforcing pid=286 uid=0 exe="/root/sandboxer" comm="sandboxer"
type=LANDLOCK_DOMAIN msg=audit(1729738800.324:31): domain=1a6fdc66f status=deallocated denials=1
```

Read it as: a sandbox created by `/root/sandboxer` (PID 286) tried to signal PID 1 outside its scope and was stopped; when the sandbox ended it had been denied once.

Because Landlock is unprivileged, a logging design that let any program spray the log would be a problem, and one that logged every denial of a sandboxed script interpreter would bury real events. So by default Landlock logs denials only from the program that created the domain, not from programs it later `execve`s, on the reasoning that a program should know its own behaviour ([userspace API](https://docs.kernel.org/userspace-api/landlock.html)). Flags to `landlock_restrict_self()` adjust this:

| Flag (ABI) | Effect |
|---|---|
| `LANDLOCK_RESTRICT_SELF_LOG_SAME_EXEC_OFF` (7) | Don't log denials from the creating program before any `execve`; for interpreters running untrusted scripts in-process |
| `LANDLOCK_RESTRICT_SELF_LOG_NEW_EXEC_ON` (7) | Also log denials after `execve`, when every program in the sandbox should comply |
| `LANDLOCK_RESTRICT_SELF_LOG_SUBDOMAINS_OFF` (7) | Mute nested sandboxes created later; can be passed with `ruleset_fd = -1` to set it without creating a domain |
| `LANDLOCK_ADD_RULE_QUIET` + `quiet_access_fs`, `quiet_access_net`, `quiet_scoped` (10) | Mark objects whose expected denials should not be logged |
| `quiet_capabilities`, `quiet_namespace_types` (12) | The same for capability and namespace denials |

```c
/* A container runtime that doesn't want its workloads' own sandboxes
   to flood the host's audit log: mute nested domains without creating one. */
syscall(SYS_landlock_restrict_self, -1,
        LANDLOCK_RESTRICT_SELF_LOG_SUBDOMAINS_OFF);
```

Two safety properties are worth knowing: a sandboxed program can't use the quiet flag to hide its own denials, because suppression only applies when the quiet layer is the innermost layer that denied the access; and the Landlock tracepoints ignore all of these flags ([userspace API](https://docs.kernel.org/userspace-api/landlock.html)). The admin guide also warns that audit "may silently drop records when its queue is full" ([kernel docs](https://docs.kernel.org/admin-guide/LSM/landlock.html)).

### io_uring Operations

An [[io_uring]] program can open, connect and send without making the corresponding system calls, so syscall rules alone don't see that work. Since 5.16 the kernel calls `audit_uring_entry()` before issuing each operation and `audit_uring_exit()` after it, applies the syscall and inode filters, and emits an `AUDIT_URINGOP` record (type 1336) with `uring_op=<opcode>`; io-wq workers and the SQPOLL thread get their own audit contexts ([patch v4](https://listman.redhat.com/archives/linux-audit/2021-September/018355.html)). Rules go on the `io_uring` filter list ([auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html)).

The catch is the per-opcode `audit_skip` bit. The original patch set it on high-volume operations such as `READ`, `WRITE`, `SEND`, `RECV`, `SPLICE`, `STATX`, `TIMEOUT` and `POLL_ADD`, while `ACCEPT`, `CONNECT`, `SENDMSG` and `RECVMSG` stay audited; the patch gives no per-opcode reasoning, only a warning that "security relevant io_uring operations" must not bypass auditing. A reviewer also noted the records lacked `auid` and `ses` ([patch v4](https://listman.redhat.com/archives/linux-audit/2021-September/018355.html)). In April 2025 ARMO's "curing" proof-of-concept rootkit ran command-and-control entirely through io_uring and was invisible to syscall-hooking tools such as Falco and Tetragon ([The Hacker News](https://thehackernews.com/2025/04/linux-iouring-poc-rootkit-bypasses.html)). The article doesn't test `auditd`; whether audit would catch such a tool depends on which opcodes it uses and on the rules.

### Backlog, Loss and Failure Modes

Records wait in a queue for `kauditd` to send them. Three settings decide what happens when it fills ([auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html); [audit.c, 2.6.16](https://googlers.googlesource.com/maze/linux/+/v2.6.16/kernel/audit.c)):

| Setting | Default | Meaning |
|---|---|---|
| `-b` backlog limit | 64 buffers | Records allowed to wait in the queue |
| `--backlog_wait_time` | `60*HZ` | How long a task that wants to log waits for space before giving up |
| `-r` rate limit | 0 (none) | Records per second before the failure action applies |
| `-f` failure mode | 1 (`printk`) | 0 silent, 1 log to the kernel log, 2 panic the machine |

`-f 2` is the high-assurance choice ("secure environments will likely want 2"): if the system can't record what it is doing, it stops ([auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html)). Everyone else accepts lost records, counted in `auditctl -s` as `lost`.

That trade-off is exploitable. Jiang et al. showed an unprivileged "super producer" that floods events can make Linux Audit drop nearly all of them once it reaches about 1% of its peak rate, and even the largest buffer they tried (77,000 messages per core) still dropped 99.1-99.6% of events; an attacker's real actions can hide in the gap ([Jiang et al., 2023](https://arxiv.org/pdf/2307.15895)).

### What Syscall Auditing Costs

Overhead comes in three layers: the slow path taken by every audited task even with no rules, rule evaluation at each exit, and the cost of building, queuing and writing records that match.

| Measurement | Result | Source |
|---|---|---|
| Null syscall, POWER, 2010 | ~739 cycles audit on with no rules, ~205 with `-a task,never` | [Neuling thread](https://lore.kernel.org/all/29151.1282270393@neuling.org/T/) |
| Stock Fedora, no rules, 2014 | `__audit_syscall_entry/exit` > 20% of syscall overhead (perf) | [Lutomirski thread](https://lore.kernel.org/lkml/1583474.SDnjg18Qf7@x2/T/) |
| `getpid`, 2014 laptop | 241.65 ns with audit, ~70 ns without | [FESCo #1311](https://pagure.io/fesco/issue/1311) |
| `getpid`, 2014 desktop | ~65.5 ns default, 40.37 ns with audit off | same |
| fio reads, 2014 | ~2094k IOPS → ~2412k IOPS after `auditctl -a task,never` | same |
| System call, 2015 | ~42 ns, ~75 ns with SELinux and auditing | [LWN](https://lwn.net/Articles/629155/) |
| open/close loop with a plugin, RHEL 6.5, 1 CPU, 2015 | 200,000 pairs/s no audit vs ~3,000/s with audit (rules not stated) | [linux-audit](https://listman.redhat.com/archives/linux-audit/2015-January/010180.html) |
| Lossless whole-system syscall logging | auditd needed ~5× slowdown (shbm) and ~8× (postmark) to avoid drops | [eAudit](https://par.nsf.gov/servlets/purl/10554458) |

**A worked example.** The per-call overhead is

$$\Delta t = t_{\text{audit}} - t_{\text{base}}, \qquad u = r \cdot \Delta t$$

where $r$ is the syscall rate and $u$ the fraction of a CPU spent on audit's slow path. In plain words: extra time per call, times calls per second, gives the share of a core you lose. With the 2014 laptop numbers, $\Delta t = 241.65 - 70 = 171.65$ ns. A server thread making $r = 1{,}000{,}000$ system calls per second loses $u = 10^6 \times 171.65 \times 10^{-9} \approx 0.17$, about 17% of a core, before a single rule matches. The fio result says the same thing from the other side: $(2412 - 2094) / 2094 \approx 15\%$ more I/O once audit stopped tracking each task.

Those numbers are from 2014; entry code has changed a lot since (see [[System Calls and the User-Kernel Boundary]]), but the structure hasn't: the cost is per audited task and per syscall, so syscall-heavy servers pay most. The standard mitigations are `-a task,never` (or `audit=0` at boot) where syscall records aren't needed, few merged rules with `arch=` set, path rules instead of broad syscall rules, and excluding noisy record types early.

## ***Where It Is Now***
---
*As of December 2026, the kernel side is in steady maintenance under Paul Moore, the user-space side has a busy release cadence under Steve Grubb, and most new audit features arrive through Landlock. eBPF-based tools have taken much of the detection market, while audit remains the compliance and SELinux record.*

| Date | Development |
|---|---|
| Apr 2025 | ARMO's io_uring "curing" rootkit evades syscall-hooking monitors ([The Hacker News](https://thehackernews.com/2025/04/linux-iouring-poc-rootkit-bypasses.html)) |
| May 2025 | Linux 6.15: Landlock audit records (ABI 7); `audit` 4.0.4 adds 6.15 syscall and io_uring tables ([kernel docs](https://docs.kernel.org/admin-guide/LSM/landlock.html); [releases](https://github.com/linux-audit/audit-userspace/releases)) |
| Jul 2025 | `audit` 4.1.0: `libauplugin` for dispatcher plugins, thread-safe `auparse` ([releases](https://github.com/linux-audit/audit-userspace/releases)) |
| Sep 2025 | 6.18 pull: per-LSM subject and object label records; fanotify events audited even without rules ([pull](https://lkml.iu.edu/hypermail/linux/kernel/2509.3/07779.html)) |
| Feb 2026 | 7.0 pull: ports in `NETFILTER_PKT` records, `fchmodat2()` and `*xattrat()` calls added to syscall classes ([pull](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/04656.html)) |
| Mar 2026 | `audit` 4.1.4: over 40 fixes, many from static analysis; 7.0 tables; `auditd` no longer blocks on disk-space alerts ([announcement](https://lists.linux-audit.osci.io/archives/list/linux-audit@lists.linux-audit.osci.io/2026/3/)) |
| Apr 2026 | Pulling the 7.1 audit tree, Linus Torvalds points at `get_fs_pwd()` in `audit_alloc_name()` causing cache-line contention when many processes share a working directory, and suggests a copy-on-write `fs_struct` reference ([LKML](https://lkml.iu.edu/2604.1/09220.html)) |
| May 2026 | 7.1-rc fixes: correct inheritable capabilities in `CAPSET` records; `AUDIT_TRIM` and `AUDIT_MAKE_EQUIV` now honour `AUDIT_LOCKED` ([pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2605.1/11806.html)) |
| Jul 2026 | `audit` 4.2 and 4.2.1: TLS for remote logging, IPv6 in the IDS plugin, netlink congestion avoidance in `auditd` ([releases](https://github.com/linux-audit/audit-userspace/releases)) |
| 2026 (7.2) | Landlock ABI 10 adds quiet flags so sandboxes can silence expected denials ([userspace API](https://docs.kernel.org/userspace-api/landlock.html)) |
| Aug–Oct 2026 | Landlock's namespace series adds an `LSM_AUDIT_DATA_NS` type for namespace records; the 7.4 merge window brings namespace LSM hooks and Landlock limits on namespaces and capabilities ([patch](https://kernsec.org/pipermail/linux-security-module-archive/2026-August/059040.html); [LWN](https://lwn.net/Articles/1101211/)) |
| Dec 2026 | Mainline is 7.4-rc6; Landlock ABI 12 logs `namespace.use` and `capability.use` blockers with `quiet_*` controls ([kernel docs](https://docs.kernel.org/admin-guide/LSM/landlock.html)) |

**The pattern.** Audit itself changes little; the subsystems around it keep adding event sources (multiple LSMs, fanotify, Landlock's growing rights). Meanwhile detection teams increasingly use [[eBPF]] tools that hook LSM points and tracepoints directly, accepting best-effort delivery for richer context, while regulated systems keep `auditd` for its locked rules, `auid` accountability and stable format.

## ***Trade-offs & Open Problems***
---
*Audit buys accountability with per-syscall cost and a log that can still drop records. The open problems are loss under attack, blind spots (io_uring skips, containers), contention in the hot path and a format that's hard to consume.*

| Approach | Strength | Weakness |
|---|---|---|
| `auditd` with syscall rules | In-kernel filtering, `auid`, lockable rules, a format compliance tools expect | Slow path for every audited task; drops or panics under floods; multi-line records |
| `-a task,never` + LSM denials only | AVC and Landlock records without syscall overhead | Denials lose their syscall context; no file or exec trail |
| go-audit / LAUREL | JSON, one object per event, central filtering | Still bound by the kernel's queue and netlink costs; go-audit gives up `auditd`'s disk handling |
| eBPF tools (Tetragon, Falco, Tracee) | Rich context, LSM-hook and in-kernel filtering in programs | Need root and BTF; best-effort; syscall-only hooks miss io_uring |
| Provenance research (NODROP, eAudit) | Lossless or far cheaper collection in papers | Not in mainline or common distributions |

**Open problems**

- **Loss under attack.** The backlog is shared, so one noisy process can push others' records out unless the machine is willing to panic. Per-process buffering, as in NODROP, is a research answer ([Jiang et al., 2023](https://arxiv.org/pdf/2307.15895)).
- **Cost that isn't tied to rules.** The 2010 and 2014 threads never fully resolved how to clear the per-task flag when no rule needs it, because LSM denials can still want syscall context ([thread](https://lore.kernel.org/all/29151.1282270393@neuling.org/T/)). Linus's 2026 `get_fs_pwd()` remark shows audit still adds shared-cache-line traffic on hot paths ([LKML](https://lkml.iu.edu/2604.1/09220.html)).
- **io_uring coverage.** Skipped opcodes trade visibility for speed; rules for the operations that remain must be written separately on the `io_uring` list ([patch v4](https://listman.redhat.com/archives/linux-audit/2021-September/018355.html)).
- **Containers.** Records carry PIDs and IDs as the host sees them, and the container-ID series stalled, so tying an event to a container is left to user-space correlation ([LWN](https://lwn.net/Articles/842353); see [[Containers, Namespaces and cgroups]]).
- **Who controls volume.** Landlock lets sandboxed programs quiet their own expected denials without being able to hide unexpected ones; SELinux's `dontaudit` puts the same choice in central policy. Getting volume low enough to read without hiding attacks remains a policy problem.
- **The record format.** Key=value lines, hex-encoded fields, interleaved events and numeric syscall IDs make every consumer write a parser ([Slack](https://slack.engineering/syscall-auditing-at-scale/)).

## ***Resources***
---
*Read the auditctl manual and Red Hat's record guide to use audit; the 2004 patch, the 2010-2014 threads and the Landlock admin guide explain why it behaves the way it does.*

**Primary documentation**
- [auditctl(8)](https://man7.org/linux/man-pages/man8/auditctl.8.html) and [audit.rules(7)](https://www.man7.org/linux/man-pages/man7/audit.rules.7.html): filter lists, control flags and performance advice.
- [Understanding Audit log files](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/9/html/security_hardening/understanding-audit-log-files_auditing-the-system): Red Hat, field-by-field.
- [Troubleshooting problems related to SELinux](https://docs.redhat.com/de/documentation/red_hat_enterprise_linux/10/html/using_selinux/troubleshooting-problems-related-to-selinux): AVC records and `dontaudit`.
- [Landlock: system-wide management](https://docs.kernel.org/admin-guide/LSM/landlock.html) and [Landlock userspace API](https://docs.kernel.org/userspace-api/landlock.html): Landlock records and logging flags.
- [auditsc.c](https://github.com/torvalds/linux/blob/master/kernel/auditsc.c): the syscall audit code.

**History and design**
- [Light-weight Auditing Framework](https://lkml.indiana.edu/hypermail/linux/kernel/0403.1/0966.html): Rik Faith's 2004 patch, and [LWN's write-up](https://lwn.net/Articles/79326/).
- [Speedup for syscalls when auditing is disabled](https://lore.kernel.org/all/29151.1282270393@neuling.org/T/), 2010, and [Why is syscall auditing on with no rules?](https://lore.kernel.org/lkml/1583474.SDnjg18Qf7@x2/T/), 2014.
- [Who audits the audit code?](https://lwn.net/Articles/600568/): LWN, 2014.
- [FESCo #1311: Disable syscall auditing by default](https://pagure.io/fesco/issue/1311): Fedora's measurements and decision.
- [Basic audit support for io_uring](https://listman.redhat.com/archives/linux-audit/2021-September/018355.html): the `URINGOP` and `audit_skip` patch.

**Cost and loss**
- [Auditing Frameworks Need Resource Isolation](https://arxiv.org/pdf/2307.15895): Jiang et al., the super-producer attack and NODROP.
- [eAudit](https://par.nsf.gov/servlets/purl/10554458): Sekar, Kimm and Aich, Stony Brook; auditd versus faster collectors.
- [Linux audit performance impact](https://listman.redhat.com/archives/linux-audit/2015-January/010180.html): a 2015 open/close measurement.

**Tools**
- [Syscall auditing at scale](https://slack.engineering/syscall-auditing-at-scale/): Slack's go-audit.
- [LAUREL](https://docs.rs/crate/laurel/0.8.1/source/README.md): JSON enrichment plugin for `auditd`.
- [audit-userspace releases](https://github.com/linux-audit/audit-userspace/releases): `auditd`, `auditctl`, `ausearch`.

**Where it is now**
- Audit pulls for [6.18](https://lkml.iu.edu/hypermail/linux/kernel/2509.3/07779.html), [7.0](https://lkml.iu.edu/hypermail/linux/kernel/2602.0/04656.html), [7.1](https://lkml.iu.edu/2604.1/09220.html) and [7.1-rc](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2605.1/11806.html).
- [audit-4.1.4 released](https://lists.linux-audit.osci.io/archives/list/linux-audit@lists.linux-audit.osci.io/2026/3/): Steve Grubb, 2026.
- [The first part of the 7.4 merge window](https://lwn.net/Articles/1101211/): LWN, namespace hooks and Landlock.

## ***Related Notes***
---
*These notes cover the security modules whose denials audit records, the boundary where syscall auditing hooks in, and the tracing tools that compete with it.*

- [[Linux Security Modules and Landlock]] — The SELinux, AppArmor and Landlock decisions whose denials end up in the audit log.
- [[System Calls and the User-Kernel Boundary]] — The entry and exit path where syscall auditing adds its slow path.
- [[Kernel Observability and Tracing]] — Tracepoints and perf, the best-effort alternative to an audit trail.
- [[eBPF]] — The machinery behind Tetragon, Falco and the BPF LSM.
- [[io_uring]] — Operations that bypass syscall rules and get their own `URINGOP` records.
- [[Kernel Security Hardening]] — Lockdown and attack-surface reduction that audit records complement.
- [[Containers, Namespaces and cgroups]] — Why tying an audit event to a container is still hard.
- [[Processes and Threads]] — Real, effective and saved UIDs, which `auid` sits beside.
- [[File Systems]] — The VFS name lookups that become `PATH` records.
- [[Linux Networking Stack]] — Netfilter, the source of `NETFILTER_PKT` records.
- [[Boot Process]] — `audit=1` and `audit=0` on the kernel command line.
- [[Kernel Bypass Networking]] — Measured syscall costs with SELinux and auditing on.
- [[Integrity Measurement and IPE]] — IPE's access and policy records (types 1420 to 1422) and IMA's audit mode.
