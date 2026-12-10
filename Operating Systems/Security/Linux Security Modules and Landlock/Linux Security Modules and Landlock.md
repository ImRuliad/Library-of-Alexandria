---
tags:
  - operating-systems
  - security
  - lsm
  - selinux
  - apparmor
  - bpf-lsm
  - landlock
  - sandboxing
  - mandatory-access-control
status: complete
sources:
  - https://static.usenix.org/event/sec02/full_papers/wright/wright.pdf
  - https://en.wikipedia.org/wiki/Linux_Security_Modules
  - https://docs.kernel.org/admin-guide/LSM/index.html
  - https://docs.kernel.org/admin-guide/LSM/apparmor.html
  - https://docs.kernel.org/userspace-api/landlock.html
  - https://docs.kernel.org/bpf/prog_lsm.html
  - https://github.com/torvalds/linux/blob/master/include/linux/lsm_hook_defs.h
  - https://github.com/torvalds/linux/blob/master/security/security.c
  - https://github.com/torvalds/linux/blob/master/security/landlock/syscalls.c
  - https://github.com/torvalds/linux/blob/master/security/landlock/limits.h
  - https://github.com/torvalds/linux/blob/master/security/landlock/fs.c
  - https://source.android.com/docs/security/features/selinux/concepts
  - https://lwn.net/Articles/804906/
  - https://lwn.net/SubscriberLink/813261/332014ff2625c5d9
  - https://lwn.net/Articles/859908
  - https://lwn.net/Articles/1062618/
  - https://lore.kernel.org/all/20230928202410.3765062-1-kpsingh@kernel.org/T/
  - https://lkml.iu.edu/hypermail/linux/kernel/2409.1/07477.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2401.0/04584.html
  - https://landlock.io/rust-landlock/landlock/enum.ABI.html
  - https://ratatoskr.run/linux-man/2026/09/17494708/t
  - https://ratatoskr.run/selinux/2026/09/17501060/t
  - https://github.com/samcm/orbd/pull/59
  - https://www.openwall.com/lists/oss-security/2025/05/19/2
  - https://www.qualys.com/2025/three-bypasses-of-Ubuntu-unprivileged-user-namespace-restrictions.txt
  - https://www.paul-moore.com/blog/d/2026/08/linux_v73_merge_window.html
  - https://openai.com/index/inside-the-codex-sandbox/
  - https://codex.danielvaughan.com/2026/05/03/codex-cli-sandbox-internals-seatbelt-bubblewrap-landlock-windows-dacl/
  - https://www.techzine.eu/news/devops/146345/linux-7-4-is-likely-to-be-released-just-before-christmas/
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#DAC, Capabilities and MAC|DAC, Capabilities and MAC]]
    - [[#Labels Versus Paths|Labels Versus Paths]]
    - [[#Who Writes the Policy|Who Writes the Policy]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Hook Layer|The Hook Layer]]
    - [[#Stacking — Major, Minor and Blobs|Stacking — Major, Minor and Blobs]]
    - [[#SELinux — Type Enforcement|SELinux — Type Enforcement]]
    - [[#AppArmor — Path-Based Profiles|AppArmor — Path-Based Profiles]]
    - [[#BPF LSM — Policy as Programs|BPF LSM — Policy as Programs]]
    - [[#Landlock — Unprivileged Self-Sandboxing|Landlock — Unprivileged Self-Sandboxing]]
    - [[#The Landlock Decision as a Formula|The Landlock Decision as a Formula]]
    - [[#The Landlock ABI Ladder|The Landlock ABI Ladder]]
    - [[#What It Costs|What It Costs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Linux Security Modules (LSM) is a set of about 280 hooks inside the kernel where a security module can say "no" after the normal permission checks say "yes". SELinux, AppArmor, the BPF LSM and Landlock are all modules plugged into those hooks. Landlock is the odd one out: any unprivileged program can use it to lock itself down.*

- **What LSM is:** not one security model but a framework. The kernel calls `security_file_open()`, `security_bprm_check()` and about 280 other hooks at security-relevant points; each enabled module can deny the operation. The hooks are *restrictive*: they can only take away access that ordinary Unix permissions granted ([Wright et al., 2002](https://static.usenix.org/event/sec02/full_papers/wright/wright.pdf); [lsm_hook_defs.h](https://github.com/torvalds/linux/blob/master/include/linux/lsm_hook_defs.h), 280 `LSM_HOOK` entries in 7.4-rc6).
- **Why it exists:** in 2001 Linus Torvalds declined to merge the NSA's SELinux outright and asked for a generic interface instead, so that choosing a security model is "merely a matter of loading a different kernel module" ([paper](https://static.usenix.org/event/sec02/full_papers/wright/wright.pdf)). LSM shipped in Linux 2.6 in December 2003 ([Wikipedia](https://en.wikipedia.org/wiki/Linux_Security_Modules)).
- **The big modules:** **SELinux** labels every object and enforces a central type policy (Fedora, RHEL, Android). **AppArmor** confines programs by path-based profiles (Ubuntu, Debian, SUSE). **BPF LSM** (5.7) lets privileged users attach [[eBPF]] programs to the hooks at run time. **Landlock** (5.13) lets an unprivileged process restrict its own file, network and IPC access.
- **Stacking:** one "major" module plus any number of "minor" ones can run together, in a boot-time order; the first denial wins ([kernel docs](https://docs.kernel.org/admin-guide/LSM/index.html)). Running SELinux and AppArmor side by side still isn't fully possible because both want the single 32-bit network packet label.
- **Late 2026:** Landlock gains a new ABI almost every release: UDP ports (7.2), a `no_new_privs` flag (7.3), and in 7.4 (due about 20 December) rules that limit which namespaces a process may create and which capabilities it may use, aimed at the kernel bugs reached through unprivileged user namespaces ([kernel docs](https://docs.kernel.org/userspace-api/landlock.html); [LWN](https://lwn.net/Articles/1062618/)).

## ***The Problem***
---
*Unix permissions answer "who owns this file?", not "should this program be doing this?". Once an attacker controls a process, it can do anything that user can do, and root can do everything. LSM is how Linux adds rules that a compromised program, or even root, can't override.*

Three gaps in classic Unix security drive everything in this note:

| Gap | Example | What fixes it |
|---|---|---|
| **Programs inherit all of the user's power** | A PDF viewer running as you can read `~/.ssh/id_ed25519` and upload it | Confinement per program: AppArmor profiles, SELinux domains, Landlock |
| **Owners can give access away** | A careless `chmod 777`, or malware running as the owner, opens a file to everyone | Mandatory access control (MAC): a system policy owners can't change |
| **Root is all-powerful** | A root exploit in a web server owns the whole box | MAC policies that confine even root (SELinux), lockdown, capability limits |

A fourth gap is newer: **the kernel itself is the attack surface.** Unprivileged user namespaces let any user become "root" inside a namespace and reach code (netfilter, file-system mounting) that needs `CAP_NET_ADMIN` or `CAP_SYS_ADMIN`. CVE-2022-0185, CVE-2022-25636, CVE-2023-32233 and CVE-2022-0492 were all reached that way ([LWN](https://lwn.net/Articles/1062618/)). Some distributions answer by blocking user namespaces entirely, which also removes a useful sandboxing tool. LSMs are now how distributions and programs restrict namespaces selectively (see [[Containers, Namespaces and cgroups]]).

Before LSM, every one of these problems had its own out-of-tree kernel patch (SELinux, SubDomain/AppArmor, LIDS, DTE), and they couldn't coexist. The kernel needed one place where any of them could plug in.

## ***Foundations***
---
*Three ideas carry the whole topic: the difference between discretionary and mandatory control, the difference between labelling objects and naming paths, and the difference between an administrator's policy and a program's own.*

### DAC, Capabilities and MAC

| Model | Who decides | Linux mechanism | Can the owner override it? |
|---|---|---|---|
| **DAC** (discretionary) | The object's owner | rwx bits, ACLs, UIDs/GIDs | Yes, that's the point |
| **Capabilities** | Split root into ~40 privileges | `CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, ... (see [[Processes and Threads]]) | A process can drop its own |
| **MAC** (mandatory) | A system-wide policy | SELinux, AppArmor, Smack, TOMOYO | No, not even root unless the policy allows |
| **Self-sandboxing** | The program itself | seccomp, Landlock | Only ever tighter, never looser |

The order matters: in Linux the kernel runs its DAC check first, and the LSM hooks run after it. A hook can turn a DAC "yes" into "no" but can never turn a DAC "no" into "yes". The 2002 design paper calls these **restrictive hooks** and explains that **authoritative hooks** (which could also grant access) were rejected because they "would require many more hooks into the Linux kernel" ([paper](https://static.usenix.org/event/sec02/full_papers/wright/wright.pdf)). The one exception is capabilities, which were themselves moved into an LSM: `capable()` became "a simple wrapper for a LSM hook".

### Labels Versus Paths

The two big MAC designs disagree about how to name the thing being protected.

| | Label-based (SELinux, Smack) | Path-based (AppArmor, TOMOYO, Landlock) |
|---|---|---|
| Identity of a file | A label stored in an extended attribute, e.g. `system_u:object_r:httpd_sys_content_t:s0` | Where it is in the directory tree, e.g. `/srv/www/**` |
| Survives renames and hard links | Yes: the label moves with the inode | No: a new path can mean new rules |
| Covers non-file objects | Sockets, packets, IPC, processes, all labelled | Mostly files; other objects need separate rules |
| Ease of writing policy | Hard: every object needs a correct label | Easier: people think in paths |
| Needs file-system support | xattrs on every file system | No |

Landlock is path-based in the sense that rules are attached to directories, but it ties each rule to the directory's **inode**, not its name string, and checks by walking up the real directory tree at access time (see [[#Landlock — Unprivileged Self-Sandboxing|below]]). That's why moving files *between* directories needed its own right (`REFER`), added in ABI 2.

### Who Writes the Policy

The deepest split is between **system policy** and **self-imposed policy**:

- **SELinux, AppArmor, Smack, TOMOYO, BPF LSM** need root (or `CAP_MAC_ADMIN`/`CAP_BPF`) to load policy. An administrator or distribution describes what each program may do.
- **Landlock and seccomp** are used by the program on itself. The developer knows exactly which files and ports the program needs, so they can write a tight policy, and no root is involved. The rule that makes this safe: a sandbox can only add restrictions, and it is inherited by every child process, so a sandboxed program can't escape by running something else.

```mermaid
quadrantChart
    title Who sets policy vs how broad it is
    x-axis Program-scoped --> System-wide
    y-axis Unprivileged --> Needs root
    quadrant-1 Administrator MAC
    quadrant-2 Root sandboxing tools
    quadrant-3 Self-sandboxing
    quadrant-4 Rare
    SELinux: [0.9, 0.9]
    AppArmor: [0.75, 0.85]
    BPF LSM: [0.85, 0.75]
    Yama: [0.7, 0.6]
    Landlock: [0.15, 0.1]
    seccomp: [0.25, 0.15]
```

## ***How We Got Here***
---
*LSM began as a political compromise in 2001, spent its first decade hosting a handful of big MAC systems that couldn't run together, and has spent the last decade becoming stackable, faster and usable by unprivileged programs.*

```mermaid
timeline
    title Linux Security Modules
    2001 : NSA presents SELinux at the 2.5 Kernel Summit : Torvalds asks for a generic module interface : Crispin Cowan proposes LSM (April)
    2002 : LSM paper at USENIX Security
    2003 : LSM in Linux 2.6.0 (December) : SELinux in-tree
    2008-2010 : Smack (2.6.25) : TOMOYO (2.6.30) : AppArmor (2.6.36)
    2012-2019 : Yama ptrace limits (3.4) : LoadPin (4.7) : minor-LSM stacking and shared blobs (5.1) : Lockdown (5.4)
    2020-2021 : BPF LSM / KRSI (5.7) : Landlock (5.13)
    2024 : LSM syscalls (6.8) : static calls for hooks and IPE (6.12)
    2025 : Landlock audit logging (6.15)
    2026 : Landlock ABI 8 to 11 (7.0 to 7.3) : namespace and capability rules (7.4)
```

**2001: "make it a module".** At the Kernel Summit the NSA presented Security-Enhanced Linux, an implementation of the Flask architecture. Torvalds "appeared to accept that a general access control framework for the Linux kernel is needed" but would not pick one model; he wanted a framework that was "truly generic", "conceptually simple, minimally invasive, and efficient", and able to host POSIX.1e capabilities as a module ([paper](https://static.usenix.org/event/sec02/full_papers/wright/wright.pdf)). Crispin Cowan (WireX/Immunix) proposed LSM in April 2001; Immunix, the NSA, McAfee, IBM and SGI built it, and it became part of Linux 2.6 in December 2003 ([Wikipedia](https://en.wikipedia.org/wiki/Linux_Security_Modules)).

**2006: should LSM even exist?** With SELinux the only in-tree module, some developers proposed ripping out the indirection and hard-wiring SELinux. Torvalds again refused to choose a single model. Smack, TOMOYO and AppArmor followed between 2.6.25 and 2.6.36 ([Wikipedia](https://en.wikipedia.org/wiki/Linux_Security_Modules)).

**2010s: one module at a time.** Each major module kept its state in a single `void *security` pointer on each kernel object, so only one could own it. Small "minor" modules (Yama, LoadPin) that need no per-object state could already run alongside. Casey Schaufler's long stacking effort moved blob allocation into the framework in 5.1 so modules could share objects ([LWN, 2019](https://lwn.net/Articles/804906/)).

**2020: policy as programs.** KP Singh's KRSI patches let BPF programs attach to LSM hooks so security tools could "detect, and potentially deflect, active attacks against a running system" without writing a kernel module ([LWN](https://lwn.net/SubscriberLink/813261/332014ff2625c5d9)). After a debate about bypassing the normal LSM call path, it was merged as the BPF LSM in 5.7.

**2016–2021: Landlock's long road.** Mickaël Salaün first built Landlock on unprivileged BPF programs attached through `seccomp()`. Unprivileged BPF fell out of favour, and seccomp was a poor fit because Landlock doesn't work at the system-call level, so version 14 (February 2020) dropped BPF for dedicated system calls. It merged in 5.13 "after more than five years of development and 34 versions of the patch set", with three system calls and file-system rules only ([LWN](https://lwn.net/Articles/859908)).

**2024: speed and introspection.** Linux 6.8 added `lsm_list_modules`, `lsm_get_self_attr` and `lsm_set_self_attr` so programs can see which modules are stacked ([pull](https://lkml.iu.edu/hypermail/linux/kernel/2401.0/04584.html)). Linux 6.12 moved "the vast majority of the LSM callbacks into static calls", added the IPE module, and had the framework manage most per-object blobs ([pull](https://lkml.iu.edu/hypermail/linux/kernel/2409.1/07477.html)).

## ***How It Works***
---
*Every security-relevant operation passes through a hook; the framework calls each enabled module in order and stops at the first denial. The modules differ in what they remember about objects and who loads their rules.*

### The Hook Layer

A system call like `openat()` passes through the normal path lookup and DAC checks, then reaches the hook. In 7.4-rc6 the hook itself is one line ([security.c](https://github.com/torvalds/linux/blob/master/security/security.c)):

```c
int security_file_open(struct file *file)
{
	return call_int_hook(file_open, file);
}
```

`call_int_hook` unrolls into one slot per possible module. Each slot is a **static call** guarded by a **static key**:

```c
if (static_branch_unlikely(&SECURITY_HOOK_ACTIVE_KEY(HOOK, NUM))) {
	R = static_call(LSM_STATIC_CALL(HOOK, NUM))(__VA_ARGS__);
	if (R != LSM_RET_DEFAULT(HOOK))
		goto LABEL;        /* first module to object wins */
}
```

**In plain words:** for each module slot, if a module registered for this hook, call it with a direct (patched-in) call rather than through a function pointer; if it returns anything other than the default (0, "allowed"), stop and return that error. Slots no module uses are skipped by a branch that's patched out at boot. Before 6.12 this was a linked list of function pointers, and each indirect call paid the [[Transient Execution Attacks and Mitigations|retpoline]] cost.

```mermaid
flowchart LR
    A["openat()"] --> B[Path lookup]
    B --> C{"DAC: rwx bits, ACLs"}
    C -- deny --> X[EACCES]
    C -- allow --> D[security_file_open]
    subgraph LSM["LSM order from lsm= / CONFIG_LSM"]
        D --> E{capability}
        E -- ok --> F{"SELinux or AppArmor (one major)"}
        F -- ok --> G{BPF LSM programs}
        G -- ok --> H{Landlock layers}
    end
    E -- deny --> X
    F -- deny --> X
    G -- deny --> X
    H -- deny --> X
    H -- ok --> I[File opened]
```

The hooks cover tasks (`task_kill`, `bprm_check_security` at exec), credentials, inodes and files (`inode_permission`, `file_open`, `path_rename`), mounts (`sb_mount`), sockets and packets, IPC, keys, BPF and more: 280 `LSM_HOOK` definitions in [lsm_hook_defs.h](https://github.com/torvalds/linux/blob/master/include/linux/lsm_hook_defs.h). LSM is deliberately narrow. It isn't a general hook mechanism, and it can't support full auditing because the kernel often rejects a call before it reaches the object the hook would see ([Wikipedia](https://en.wikipedia.org/wiki/Linux_Security_Modules)).

### Stacking — Major, Minor and Blobs

From the [kernel docs](https://docs.kernel.org/admin-guide/LSM/index.html):

- `CONFIG_LSM` sets the build-time order; `lsm=...` on the kernel command line overrides it (`security=` is the deprecated older switch).
- **Capability** always comes first (lockdown can go before it), then any number of **minor** modules, then at most one **major** module; IMA and EVM always go last.
- `cat /sys/kernel/security/lsm` prints the active list, and "the list reflects the order in which checks are made."
- Despite the name, these are not loadable modules: they're compiled in.

| Module | Kind | What it does |
|---|---|---|
| SELinux, Smack, AppArmor | Major, flagged exclusive: only one can run | Full MAC with labels or profiles |
| TOMOYO | MAC | Path-based, learning mode |
| Yama | Minor | Limits `ptrace` to descendants |
| LoadPin | Minor | Kernel modules and firmware only from one file system |
| SafeSetID | Minor | Allow-lists UID/GID transitions |
| Lockdown | Minor | Stops even root changing the running kernel (see [[Boot Process]]) |
| [[Integrity Measurement and IPE|IPE]] | Minor | Run code only from integrity-protected storage (dm-verity) |
| BPF | Minor | Runs [[eBPF]] programs on hooks |
| Landlock | Minor | Unprivileged self-sandboxing |

**Why majors don't stack.** Each module needs its own per-object state ("blob"). The framework now allocates blobs for tasks, credentials, files, inodes, IPC, sockets and superblocks so several modules can share an object. What still can't be shared cleanly are single-valued interfaces: `/proc/PID/attr/current`, `SO_PEERSEC`, and above all the **32-bit `secmark`** on each network packet, which SELinux uses directly while Smack and AppArmor map their labels to IDs through it ([LWN, 2019](https://lwn.net/Articles/804906/)). Schaufler's September 2026 series replaces the secmark contents with an index into an array of per-module properties, because "a system that wants to use multiple LSMs that use secmarks is constrained by the size of the secmark" ([v2, 2 Sep 2026](https://ratatoskr.run/selinux/2026/09/17501060/t)).

### SELinux — Type Enforcement

Every process and object has a **security context** `user:role:type:sensitivity[:categories]`, e.g. Android's `u:r:untrusted_app:s0:c15,c256,c513,c768`. In practice the **type** does nearly all the work. Access is allowed only where a rule allows it ([Android](https://source.android.com/docs/security/features/selinux/concepts)):

```
allow untrusted_app app_data_file:file { read write };
```

**In plain words:** processes in the `untrusted_app` domain may read and write files labelled `app_data_file`; anything not allowed is denied. Policies are compiled from thousands of such rules, loaded by root, and decisions are cached in the access vector cache (AVC). In **permissive** mode denials are only logged, which is how policy is developed; in **enforcing** mode they fail with an error. Android has used SELinux on top of its normal Unix permissions since Android 4.3, with categories isolating apps and users from each other.

### AppArmor — Path-Based Profiles

AppArmor applies "task-centered" policy: profiles are written for programs and loaded from user space; programs without a profile "run in an unconfined state which is equivalent to standard Linux DAC permissions" ([kernel docs](https://docs.kernel.org/admin-guide/LSM/apparmor.html)). A profile names the program and lists the paths, capabilities and network access it may use, with globs:

```
profile myapp /usr/bin/myapp {
  /etc/myapp/**      r,
  /var/lib/myapp/**  rw,
  network inet tcp,
}
```

**In plain words:** `/usr/bin/myapp` may read its config tree, read and write its state tree, and open IPv4 TCP sockets; everything else is denied once the profile is enforcing. Because unconfined programs are unaffected, AppArmor is easier to deploy incrementally than SELinux, at the cost of only protecting what has a profile.

Ubuntu uses AppArmor for a newer job: since 23.10 (default in 24.04) the sysctl `kernel.apparmor_restrict_unprivileged_userns` lets unprivileged users create user namespaces but denies them capabilities inside unless a profile allows it. Qualys found three bypasses in 2025 (via `aa-exec`, busybox's permissive profile, and `LD_PRELOAD` into nautilus), each giving full capabilities inside a namespace, not on the host; they were coordinated with Ubuntu and published 27 March 2025 ([Qualys](https://www.qualys.com/2025/three-bypasses-of-Ubuntu-unprivileged-user-namespace-restrictions.txt)).

### BPF LSM — Policy as Programs

The BPF LSM lets privileged users attach [[eBPF]] programs to any LSM hook to build "system-wide mandatory access control and audit policies" at run time ([kernel docs](https://docs.kernel.org/bpf/prog_lsm.html)). The kernel's own example:

```c
SEC("lsm/file_mprotect")
int BPF_PROG(mprotect_audit, struct vm_area_struct *vma,
             unsigned long reqprot, unsigned long prot, int ret)
{
        if (ret != 0)
                return ret;          /* an earlier program already denied */
        int is_heap = (vma->vm_start >= vma->vm_mm->start_brk &&
                       vma->vm_end   <= vma->vm_mm->brk);
        if (is_heap)
                return -EPERM;       /* refuse to change heap permissions */
        return 0;
}
```

**In plain words:** on every `mprotect()`, if the region lies inside the process heap, refuse it, a way to stop an exploit from making heap memory executable. BTF lets the program read just the struct fields it needs, and the [[eBPF]] verifier checks those reads. Tools such as Tetragon and many cloud runtime-security agents are built on this. Its weakness is that it needs root-level privilege to load, so it's an administrator's tool, not a program's.

### Landlock — Unprivileged Self-Sandboxing

Landlock is "an unprivileged access-control mechanism and stackable LSM": any process can restrict itself to limit the damage of its own bugs ([kernel docs](https://docs.kernel.org/userspace-api/landlock.html)). Three system calls do everything:

1. `landlock_create_ruleset(attr, size, flags)` creates a ruleset and returns a file descriptor. The `attr` says which actions are **handled**: those become denied by default. Actions not handled are not restricted at all, which is why a sandbox never gets stricter just because the kernel was upgraded.
2. `landlock_add_rule(ruleset_fd, type, rule_attr, flags)` adds allow rules: `PATH_BENEATH` (a directory and everything under it), `NET_PORT`, and in ABI 12 namespace and capability rules.
3. `landlock_restrict_self(ruleset_fd, flags)` turns the ruleset into a **domain** on the calling thread. Children inherit it, and it can never be removed.

A minimal sandbox that allows reading and running anything under `/usr` and nothing else (all four rights exist since ABI 1):

```c
#define _GNU_SOURCE
#include <linux/landlock.h>
#include <sys/prctl.h>
#include <sys/syscall.h>
#include <fcntl.h>
#include <unistd.h>

int sandbox_usr_readonly(void)
{
    int abi = syscall(SYS_landlock_create_ruleset, NULL, 0,
                      LANDLOCK_CREATE_RULESET_VERSION);
    if (abi < 1)
        return -1;                    /* kernel has no Landlock */

    struct landlock_ruleset_attr attr = {
        .handled_access_fs = LANDLOCK_ACCESS_FS_READ_FILE |
                             LANDLOCK_ACCESS_FS_READ_DIR  |
                             LANDLOCK_ACCESS_FS_WRITE_FILE |
                             LANDLOCK_ACCESS_FS_EXECUTE,
    };
    int rs = syscall(SYS_landlock_create_ruleset, &attr, sizeof(attr), 0);

    struct landlock_path_beneath_attr usr = {
        .allowed_access = LANDLOCK_ACCESS_FS_READ_FILE |
                          LANDLOCK_ACCESS_FS_READ_DIR  |
                          LANDLOCK_ACCESS_FS_EXECUTE,
        .parent_fd = open("/usr", O_PATH | O_CLOEXEC),
    };
    syscall(SYS_landlock_add_rule, rs, LANDLOCK_RULE_PATH_BENEATH, &usr, 0);
    close(usr.parent_fd);

    prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);   /* required for unprivileged use */
    syscall(SYS_landlock_restrict_self, rs, 0);
    close(rs);
    return 0;
}
```

**In plain words:** ask the kernel which Landlock version it has; declare that reading files, listing directories, writing files and executing are now controlled; allow the first three only beneath `/usr`; set `no_new_privs` so a setuid program can't be used to escape; then lock in. Afterwards `open("/etc/passwd")` fails with `EACCES`, and writing anywhere fails, but files opened *before* the call keep working. Real programs follow the documented **best-effort** pattern: read the ABI, clear any rights the running kernel doesn't know, then enforce, so the same binary works on old and new kernels. The kernel ships a full example in `samples/landlock/sandboxer.c`.

**How a check runs.** Each rule is attached to the inode of its directory. On an access, Landlock walks from the target up through its parent directories to the root (crossing mount points), collecting which rights each layer's rules grant along the way ([fs.c](https://github.com/torvalds/linux/blob/master/security/landlock/fs.c)). Each `landlock_restrict_self` call adds a **layer**; access needs every layer to grant it, plus every other access control. There's a hard limit of **16 layers** (`LANDLOCK_MAX_NUM_LAYERS`, [limits.h](https://github.com/torvalds/linux/blob/master/security/landlock/limits.h)); past that the call fails with `E2BIG`.

**Beyond files.** Scopes (ABI 6) cut a domain off from the outside: `LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET` blocks connecting to abstract UNIX sockets made outside it, and `LANDLOCK_SCOPE_SIGNAL` blocks signalling outside processes (see [[Signals and IPC]]). Network rules (ABI 4, UDP in ABI 10) allow binding or connecting only to listed ports. Audit (ABI 7) logs denials, with flags to quiet noisy ones. ABI 12 adds `LANDLOCK_PERMISSION_NAMESPACE_USE` and `LANDLOCK_PERMISSION_CAPABILITY_USE`, so a sandbox can allow creating a user namespace but only use, say, `CAP_SYS_CHROOT` inside it ([kernel docs](https://docs.kernel.org/userspace-api/landlock.html)).

### The Landlock Decision as a Formula

For a handled access right $a$ on a path $p$, with $L$ layers and $R_\ell(d)$ the set of rights layer $\ell$'s rules grant at directory $d$:

$$
\text{allowed}(a, p) \;=\; \text{DAC}(a,p) \;\land\; \bigwedge_{m \in \text{other LSMs}} m(a,p) \;\land\; \bigwedge_{\ell=1}^{L} \;\bigvee_{d \,\in\, \text{ancestors}(p)} \big[a \in R_\ell(d)\big]
$$

**In plain words:** ordinary permissions and every other module must allow it, and then *each* Landlock layer must have *some* rule on the file or one of its parent directories that grants this right. Layers combine with AND, rules within a layer with OR.

**Worked example.** A build tool sandboxes itself (layer 1) with read rights on `/usr` and read+write on `/home/n/proj`. It then runs a test helper that adds its own layer 2 with read on `/home/n/proj` only.

| Access | Layer 1 | Layer 2 | Result |
|---|---|---|---|
| Read `/home/n/proj/src/main.c` | granted at `/home/n/proj` | granted at `/home/n/proj` | Allowed |
| Write `/home/n/proj/out.o` | granted at `/home/n/proj` | no write rule anywhere up the tree | Denied |
| Read `/usr/lib/libc.so.6` | granted at `/usr` | no rule on `/usr` or `/` | Denied |

The helper is more restricted than its parent and can't undo the parent's limits, which is exactly the property that lets untrusted code run nested sandboxes.

### The Landlock ABI Ladder

| ABI | Kernel | Added |
|---|---|---|
| 1 | 5.13 | File-system rights, three syscalls |
| 2 | 5.19 | `REFER`: rename and link across directories |
| 3 | 6.2 | `TRUNCATE` |
| 4 | 6.7 | TCP bind and connect by port |
| 5 | 6.10 | `IOCTL_DEV` on device files |
| 6 | 6.12 | Scopes: abstract UNIX sockets, signals |
| 7 | 6.15 | [[Linux Audit Subsystem|Audit]] logging of denials |
| 8 | 7.0 | `RESTRICT_SELF_TSYNC`: sandbox all threads at once |
| 9 | 7.1 | `RESOLVE_UNIX`: pathname UNIX sockets |
| 10 | 7.2 | UDP bind and send; quiet flags for audit |
| 11 | 7.3 | `RESTRICT_SELF_NO_NEW_PRIVS` flag |
| 12 | 7.4 (in rc) | Namespace and capability permissions |

Sources: features from the [kernel docs](https://docs.kernel.org/userspace-api/landlock.html); kernels 5.13–7.2 from [rust-landlock](https://landlock.io/rust-landlock/landlock/enum.ABI.html) and the [man-page patch](https://ratatoskr.run/linux-man/2026/09/17494708/t); 7.3 = ABI 11 from a [7.3.5 build reporting ABI 11](https://github.com/samcm/orbd/pull/59); 7.4-rc6 source sets `landlock_abi_version = 12` ([syscalls.c](https://github.com/torvalds/linux/blob/master/security/landlock/syscalls.c)).

### What It Costs

| Measurement | Result | Source |
|---|---|---|
| LSM hooks alone, 2002, kernel compile | 0% (4 CPUs), 0.3% (1 CPU) | [Wright et al.](https://static.usenix.org/event/sec02/full_papers/wright/wright.pdf) |
| LSM hooks alone, 2002, worst LMBench | select TCP +5.1%, 0K file delete +3.1% (4 CPUs) | same |
| SELinux, 2002, WebStone | about 16% (1 CPU), 20–22% (SMP) | same |
| Static calls vs function pointers (BPF LSM + SELinux on), UnixBench | pipe throughput +9.5%, syscall overhead +2.8%, eventfd ~10% | [KP Singh's series](https://lore.kernel.org/all/20230928202410.3765062-1-kpsingh@kernel.org/T/) |
| A modern system call | ~42 ns, ~75 ns with SELinux and auditing | see [[Kernel Bypass Networking]] |

The 2002 SELinux number reflects early code on old hardware; the modern figure shows the cost is still visible on very short system calls, and the static-call work shows why every indirect call in a hot path mattered once retpolines arrived.

## ***Where It Is Now***
---
*As of December 2026, Landlock is the fast-moving part: a new ABI nearly every release, now reaching into namespaces and capabilities. Classic MAC is stable maintenance work, full stacking of SELinux with AppArmor is still in review, and AI-agent sandboxes have made self-sandboxing mainstream.*

| Date | Development |
|---|---|
| Mar 2025 | Qualys publishes three bypasses of Ubuntu's AppArmor-based user-namespace restriction, coordinated with Ubuntu ([Qualys](https://www.qualys.com/2025/three-bypasses-of-Ubuntu-unprivileged-user-namespace-restrictions.txt)) |
| May 2025 | Landlock news #5: audit logging in 6.15 (ABI 7); Landlock enabled by default in RHEL 9.6 (with ABI 5 backported), Flatcar and GNOME OS; GNOME's tracker-extract, HashiCorp Nomad and the `landrun` tool use it; Rust and Go libraries recommended for best-effort support ([oss-security](https://www.openwall.com/lists/oss-security/2025/05/19/2)) |
| Apr 2026 | Linux 7.0: Landlock ABI 8, `TSYNC` applies a sandbox to every thread of a process at once ([man-page patch](https://ratatoskr.run/linux-man/2026/09/17494708/t)) |
| Mar–Jul 2026 | Salaün's "Namespace and capability control" goes from RFC (12 March) to v3, motivated by kernel bugs reached through user namespaces and by seccomp's inability to inspect `clone3()` flags ([LWN](https://lwn.net/Articles/1062618/)) |
| 2026 (7.1, 7.2) | ABI 9 controls connecting to pathname UNIX sockets; ABI 10 adds UDP port rules and quiet audit flags ([kernel docs](https://docs.kernel.org/userspace-api/landlock.html)) |
| Aug 2026 | LSM and SELinux pulls for 7.3 are maintenance: removing `task_euid()`, stricter checks on malformed SELinux policies, IMA cleanups ([Paul Moore](https://www.paul-moore.com/blog/d/2026/08/linux_v73_merge_window.html)) |
| Sep 2026 | Schaufler posts v2 of secmarks-as-array-indexes, a step toward networking LSMs stacking; review is ongoing ([thread](https://ratatoskr.run/selinux/2026/09/17501060/t)) |
| Oct 2026 | Linux 7.3 ships Landlock ABI 11 (`RESTRICT_SELF_NO_NEW_PRIVS`) ([7.3.5 build](https://github.com/samcm/orbd/pull/59)) |
| Nov 2026 | OpenAI documents Codex's Linux sandbox as bubblewrap plus seccomp-bpf ([OpenAI](https://openai.com/index/inside-the-codex-sandbox/), 18 Nov 2026); a May 2026 write-up says Codex keeps a legacy Landlock mode as a fallback, including where Ubuntu's AppArmor rules block bubblewrap ([write-up](https://codex.danielvaughan.com/2026/05/03/codex-cli-sandbox-internals-seatbelt-bubblewrap-landlock-windows-dacl/)) |
| Dec 2026 | Mainline is 7.4-rc6 with Landlock ABI 12 (namespace and capability permissions); 7.4 is expected around 20 December ([syscalls.c](https://github.com/torvalds/linux/blob/master/security/landlock/syscalls.c); [Techzine](https://www.techzine.eu/news/devops/146345/linux-7-4-is-likely-to-be-released-just-before-christmas/)) |

**The pattern.** Landlock is closing, one ABI at a time, the gaps that made people reach for namespaces or seccomp instead: UDP, UNIX sockets, signals, and now namespaces and capabilities themselves. Agent sandboxes ([[MicroVMs and Sandboxing]]) are the strongest new demand, though many still pick bubblewrap or gVisor because they need a whole private file-system view, not just a deny list.

## ***Trade-offs & Open Problems***
---
*Each module trades policy power against how hard it is to write and who can use it. The open problems are stacking the big modules, operations Landlock still can't restrict, and the fact that a confined process still talks to the same kernel.*

| Module | Strength | Weakness |
|---|---|---|
| SELinux | Labels everything, confines root, mature | Policy is hard to write and debug; teams often switch it to permissive |
| AppArmor | Readable path profiles; unconfined programs unaffected | Only protects what has a profile; paths can change under it |
| BPF LSM | Any logic, loaded at run time, no reboot | Needs root; a buggy program is a new attack surface |
| Landlock | No privilege, program-specific, never weakens on upgrade | Deny-list over existing access; some operations still unrestrictable |
| seccomp (not an LSM) | Cheapest, cuts the syscall surface | Can't see paths or dereference pointers (see [[System Calls and the User-Kernel Boundary]]) |

**Open problems**

- **Stacking major modules.** One major module at a time is still the norm because packet labels, `/proc/PID/attr` and peer labels each hold one value. Containers that want AppArmor inside an SELinux host are the main users waiting ([LWN](https://lwn.net/Articles/804906/); [secmark series](https://ratatoskr.run/selinux/2026/09/17501060/t)).
- **What Landlock can't restrict yet:** `chdir`, `stat`, `flock`, `chmod`, `chown`, `setxattr`, `utime`, `fcntl` and `access`; `mount` and `pivot_root` are simply denied once a sandbox has file rules; pipes and sockets reached through `/proc/<pid>/fd` can't be restricted directly; `ioctl` control is coarse and only for newly opened devices ([kernel docs](https://docs.kernel.org/userspace-api/landlock.html)).
- **Rights are checked at open.** File descriptors opened before the sandbox keep their rights, so programs must sandbox early or close what they don't need.
- **The kernel is still shared.** Every LSM runs inside the kernel it protects; a kernel bug reachable from inside the sandbox defeats all of them. That's why sandboxes combine Landlock with seccomp, and why the strongest isolation uses [[MicroVMs and Sandboxing|microVMs]] (see also [[Kernel Security Hardening]]).
- **Distribution restrictions get bypassed.** Ubuntu's namespace restriction was bypassed three ways in its first year, a sign that system-wide allow-lists are hard to get complete. Landlock's ABI 12 lets each program decide instead.
- **Out-of-tree modules.** Static calls fixed the speed problem but made loading unsupported modules harder, which TOMOYO's maintainer objected to ([pull](https://lkml.iu.edu/hypermail/linux/kernel/2409.1/07477.html)).

## ***Resources***
---
*Read the 2002 paper for why LSM looks the way it does, the kernel's Landlock page for the modern self-sandboxing interface, and LWN for each step since.*

**Primary documentation and source**
- [Landlock: unprivileged access control](https://docs.kernel.org/userspace-api/landlock.html): kernel docs, the reference for every ABI and limitation.
- [LSM admin guide](https://docs.kernel.org/admin-guide/LSM/index.html), [AppArmor](https://docs.kernel.org/admin-guide/LSM/apparmor.html), [BPF LSM](https://docs.kernel.org/bpf/prog_lsm.html): kernel docs.
- [lsm_hook_defs.h](https://github.com/torvalds/linux/blob/master/include/linux/lsm_hook_defs.h), [security.c](https://github.com/torvalds/linux/blob/master/security/security.c), [landlock/](https://github.com/torvalds/linux/blob/master/security/landlock/syscalls.c): the hook list, dispatcher and Landlock code.
- [SELinux concepts](https://source.android.com/docs/security/features/selinux/concepts): Android's clear introduction to contexts and allow rules.

**Papers and history**
- [Linux Security Modules: General Security Support for the Linux Kernel](https://static.usenix.org/event/sec02/full_papers/wright/wright.pdf): Wright, Cowan, Morris, Smalley, Kroah-Hartman, USENIX Security 2002.
- [Linux Security Modules](https://en.wikipedia.org/wiki/Linux_Security_Modules): Wikipedia, for dates of the 2001 and 2006 decisions.

**LWN and mailing lists**
- [LSM stacking and the future](https://lwn.net/Articles/804906/), 2019.
- [KRSI, the other BPF security module](https://lwn.net/SubscriberLink/813261/332014ff2625c5d9), 2020.
- [Landlock (finally) sets sail](https://lwn.net/Articles/859908), 2021.
- [Landlock: namespace and capability control](https://lwn.net/Articles/1062618/), 2026.
- [Static calls for LSM hooks](https://lore.kernel.org/all/20230928202410.3765062-1-kpsingh@kernel.org/T/) and the [6.12 LSM pull](https://lkml.iu.edu/hypermail/linux/kernel/2409.1/07477.html).
- [Secmarks as x-array indexes, v2](https://ratatoskr.run/selinux/2026/09/17501060/t), 2026.

**Where it is now**
- [Landlock news #5](https://www.openwall.com/lists/oss-security/2025/05/19/2): adoption and libraries.
- [rust-landlock ABI list](https://landlock.io/rust-landlock/landlock/enum.ABI.html) and the [landlock.7 man-page patch](https://ratatoskr.run/linux-man/2026/09/17494708/t): ABI-to-kernel mapping.
- [Three bypasses of Ubuntu's user-namespace restrictions](https://www.qualys.com/2025/three-bypasses-of-Ubuntu-unprivileged-user-namespace-restrictions.txt): Qualys, 2025.
- [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/): OpenAI, 2026.
- [Linux 7.3 merge window](https://www.paul-moore.com/blog/d/2026/08/linux_v73_merge_window.html): the LSM and SELinux maintainer's summary.

## ***Related Notes***
---
*These notes cover the other layers of Linux least-privilege, the kernel interfaces the hooks sit on, and the stronger isolation used when sharing a kernel isn't enough.*

- [[Kernel Security Hardening]] — Making kernel bugs hard to exploit; LSMs are its policy layer.
- [[eBPF]] — The machinery behind the BPF LSM.
- [[System Calls and the User-Kernel Boundary]] — seccomp, the syscall filter Landlock complements.
- [[Containers, Namespaces and cgroups]] — User namespaces, the attack surface Landlock ABI 12 and Ubuntu's AppArmor rules restrict.
- [[MicroVMs and Sandboxing]] — Process sandboxes versus gVisor and microVMs for untrusted code.
- [[Processes and Threads]] — Credentials, capabilities and `no_new_privs`.
- [[File Systems]] — The VFS objects most hooks guard.
- [[Signals and IPC]] — What Landlock's signal and socket scopes cut off.
- [[Linux Networking Stack]] — Where secmarks and socket hooks live.
- [[Boot Process]] — Secure Boot, lockdown and IPE's integrity chain.
- [[Kernel Observability and Tracing]] — Audit and tracing, used to debug denials.
- [[Transient Execution Attacks and Mitigations]] — Why indirect hook calls became expensive.
- [[Microkernels and seL4]] — Capability-based access control as the alternative design.
- [[Capability-Safe Code for AI Agents]] — Least privilege at the language level for agent code.
- [[Linux Audit Subsystem]] — Where SELinux AVC and Landlock denial records go, and how Landlock's logging flags shape them.
- [[Integrity Measurement and IPE]] — IMA, EVM and IPE, the integrity modules in the stack, in depth.
