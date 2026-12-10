---
tags:
  - operating-systems
  - foundations
  - executable-loading
  - dynamic-linking
  - elf
  - execve
  - aslr
  - vdso
status: complete
sources:
  - https://lwn.net/Articles/630262
  - https://lwn.net/Articles/631631/
  - https://www.kernel.org/doc/html/v7.3-rc7/admin-guide/binfmt-misc.html
  - https://man.archlinux.org/man/ld.so.8.en.txt
  - https://man7.org/linux/man-pages/man7/vdso.7.html
  - https://cs.miami.edu/~burt/learning/Csc521.091/docs/dsohowto.pdf
  - https://maskray.me/blog/2021-10-31-relative-relocations-and-relr
  - https://git.almalinux.org/rpms/redhat-rpm-config/commit/5fca01af521462ee2cd2b29963312890512c288a
  - https://www.redhat.com/en/blog/hardening-elf-binaries-using-relocation-read-only-relro
  - https://lwn.net/Articles/961124/
  - https://documentation.ubuntu.com/security/security-features/process-memory/aslr/
  - https://documentation.ubuntu.com/security/security-features/process-memory/compiler-flags
  - https://poniponiponiponiponiponiponiponiponi.github.io/c/linux/alsr/2025/06/13/Linux-Internals-How-ASLR-REALLY-Works.html
  - https://lwn.net/Articles/844831/
  - https://uapi-group.org/specifications/specs/elf_dlopen_metadata/
  - https://www.tuhs.org/pipermail/tuhs/2021-October/024521.html
  - https://www.phoronix.com/news/Linux-6.1-Gutting-Out-a.out
  - https://www.qualys.com/cve-2023-4911
  - https://blog.qualys.com/vulnerabilities-threat-research/2023/10/03/cve-2023-4911-looney-tunables-local-privilege-escalation-in-the-glibcs-ld-so
  - https://lwn.net/SubscriberLink/967192/76aa1e2ab4f077af/
  - https://lwn.net/Articles/978010
  - https://docs.kernel.org/7.1/_sources/userspace-api/mseal.rst.txt
  - https://phoronix.com/news/gnu-c-library-glibc-2.43
  - https://lwn.net/Articles/1085030/
  - https://www.phoronix.com/news/Linux-6.14-AT_EXECVE_CHECK
  - https://lkml.iu.edu/hypermail/linux/kernel/2501.1/11665.html
  - https://lwn.net/Articles/1086947/
  - https://www.phoronix.com/news/Linux-7.3-binfmt-misc
  - https://ratatoskr.run/lkml/2026/08/17412654/t
  - https://phoronix.com/news/Linux-7.3-Released
  - https://github.com/systemd/systemd/pull/44830
  - https://ubuntu.com/security/CVE-2026-68186
  - https://ratatoskr.run/lkml/2026/05/17040979/t
  - https://phoronix.com/news/Linux-7.4-Sync-Close-Files
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#An ELF File Has Two Views|An ELF File Has Two Views]]
    - [[#Static, Dynamic and Position-Independent|Static, Dynamic and Position-Independent]]
    - [[#Relocations, the GOT and the PLT|Relocations, the GOT and the PLT]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Whole Path at a Glance|The Whole Path at a Glance]]
    - [[#Step 1 - The Kernel Picks a Loader|Step 1 - The Kernel Picks a Loader]]
    - [[#Step 2 - load_elf_binary Builds the Address Space|Step 2 - load_elf_binary Builds the Address Space]]
    - [[#Step 3 - The Initial Stack and the Auxiliary Vector|Step 3 - The Initial Stack and the Auxiliary Vector]]
    - [[#Step 4 - ld.so Finds the Libraries|Step 4 - ld.so Finds the Libraries]]
    - [[#Step 5 - Relocation and Symbol Lookup|Step 5 - Relocation and Symbol Lookup]]
    - [[#Lazy Binding Versus BIND_NOW and RELRO|Lazy Binding Versus BIND_NOW and RELRO]]
    - [[#Step 6 - Constructors, then main|Step 6 - Constructors, then main]]
    - [[#ASLR and PIE in Numbers|ASLR and PIE in Numbers]]
    - [[#The vDSO - a Library the Kernel Supplies|The vDSO - a Library the Kernel Supplies]]
    - [[#Seeing It on a Real System|Seeing It on a Real System]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Linux 7.3 Lets BPF Choose the Loader|Linux 7.3 Lets BPF Choose the Loader]]
    - [[#Asking Whether a File May Run|Asking Whether a File May Run]]
    - [[#Sealing What the Loader Maps|Sealing What the Loader Maps]]
    - [[#Smaller Binaries and Tunables|Smaller Binaries and Tunables]]
    - [[#Making Repeated exec Cheaper|Making Repeated exec Cheaper]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Running a program on Linux is a two-stage hand-off: the kernel's `execve()` maps the executable and a small "interpreter" (the dynamic loader, `ld.so`) into a fresh address space, and `ld.so` then finds, maps and patches every shared library before jumping to `main`. Almost every modern hardening feature (ASLR, PIE, RELRO, sealing) lives somewhere on this path, and so do some of the most serious recent attacks.*

- **The kernel's half:** `execve()` reads the first 128 bytes of the file, asks each registered binary-format handler whether it recognises them (ELF, `#!` scripts, `binfmt_misc` entries), and the ELF handler maps the file's `PT_LOAD` segments, maps the loader named in `PT_INTERP`, builds a new stack with `argc`, `argv`, `envp` and an **auxiliary vector**, then returns to user space at the loader's entry point ([LWN, Jan 2015](https://lwn.net/Articles/630262); [LWN, Feb 2015](https://lwn.net/Articles/631631/)).
- **The loader's half:** `ld.so` relocates itself, walks `DT_NEEDED` entries breadth-first to load libraries, applies relocations (mostly "add the load address" fixes), resolves symbols, runs constructors in dependency order and jumps to the program's entry. Relocation is usually the costliest part: Ulrich Drepper estimated **50 to 70%** of startup time when files are cached ([Drepper, 2006](https://cs.miami.edu/~burt/learning/Csc521.091/docs/dsohowto.pdf)).
- **Security lives here:** PIE plus ASLR puts the program at a random address (28 bits of randomness for mmap and PIE on x86-64 by default); full RELRO and `-z now` make the function-pointer table read-only after startup; but the loader also runs with full privilege for set-user-ID programs, which is why bugs like **Looney Tunables** (CVE-2023-4911) gave root ([Qualys](https://blog.qualys.com/vulnerabilities-threat-research/2023/10/03/cve-2023-4911-looney-tunables-local-privilege-escalation-in-the-glibcs-ld-so)), and why the **XZ backdoor** hid in a dynamic-linking hook ([LWN, Apr 2024](https://lwn.net/SubscriberLink/967192/76aa1e2ab4f077af/)).
- **Where it is now (Dec 2026):** Linux 7.3 (released 18 October 2026) lets a **BPF program pick the interpreter or loader per binary** through `binfmt_misc`, aimed at relocatable Nix binaries ([LWN, Aug 2026](https://lwn.net/Articles/1086947/)); Linux 6.14 added `AT_EXECVE_CHECK` so script interpreters can ask "may this file run?"; glibc 2.43 (January 2026) added an `mseal()` wrapper and glibc 2.44 (July 2026) a system-wide `/etc/tunables.conf`.

## ***The Problem***
---
*A program on disk is just bytes; to run it the system must decide what kind of file it is, give it memory at addresses it can use, connect it to libraries that were built separately and may change, and do all of this fast, every time anything starts, without letting an attacker predict or rewrite the result.*

Five goals pull against each other on this path:

| Goal | Why it matters | What gets in the way |
|---|---|---|
| **Sharing** | Hundreds of processes use the same C library; one copy in RAM saves memory and page-cache space ([[Page Cache and Memory Reclaim]]) | Shared code can't contain absolute addresses that differ per process |
| **Independent updates** | Fixing a bug in `libssl` should fix every program without relinking it | Symbol addresses aren't known until run time, so calls must go through a table the loader fills in |
| **Fast startup** | `fork`+`exec` runs constantly in shells, builds and services ([[Processes and Threads]]) | Each library to find, map and relocate adds work; Drepper's estimate puts relocation at the top of the bill |
| **Unpredictability** | Most memory-corruption exploits need to know where code and data sit | Randomizing addresses means code must be position-independent, and the loader must patch more |
| **Integrity** | A writable table of function pointers is a perfect target for an attacker who can write a few bytes | The loader itself must write those tables while it starts the program |

The loader is also unusual from a security point of view: it runs *before* the program's own code, reads environment variables the user controls, and, for set-user-ID programs, runs with the raised privileges. The ld.so manual describes a separate **secure-execution mode** for exactly this case ([ld.so(8)](https://man.archlinux.org/man/ld.so.8.en.txt)).

## ***Foundations***
---
*Three ideas carry the rest of the note: an ELF file is described twice (sections for the linker, segments for the loader); executables come in static, dynamic and position-independent forms; and dynamic linking works by leaving holes (relocations) that the loader fills, mostly through two tables, the GOT and the PLT.*

#### **An ELF File Has Two Views**
ELF (Executable and Linkable Format) is the object, library and executable format on Linux and most Unix systems. The same file is described in two ways:

| View | Table | Read by | Unit | Example entries |
|---|---|---|---|---|
| **Linking view** | Section header table | The static linker, debuggers | Sections | `.text`, `.data`, `.bss`, `.rodata`, `.dynsym`, `.rela.dyn`, `.got`, `.plt` |
| **Execution view** | Program header table | The kernel and `ld.so` | Segments | `PT_LOAD`, `PT_INTERP`, `PT_DYNAMIC`, `PT_GNU_STACK`, `PT_GNU_RELRO`, `PT_TLS` |

A segment groups sections with the same permissions so the kernel can map them in a few `mmap()` calls. The kernel reads only a handful of program headers: the loadable segments, the interpreter path and whether the stack should be executable ([LWN, Feb 2015](https://lwn.net/Articles/631631/)). The `.dynamic` section (pointed to by `PT_DYNAMIC`) is the loader's table of contents: needed libraries, symbol and string tables, relocation tables, hash table, flags. The static-linking side of sections, symbols and linker scripts is covered in [[Linking and LTO]] and in [[Compiler, Assembler, Linker, and Loader]].

#### **Static, Dynamic and Position-Independent**
| Kind | ELF type | Has `PT_INTERP`? | Load address | Typical use |
|---|---|---|---|---|
| **Static, fixed address** | `ET_EXEC` | No | Fixed at link time (classically 0x400000 on x86-64) | Old builds, tiny tools |
| **Dynamic, fixed address** | `ET_EXEC` | Yes | Program fixed; libraries random | Pre-PIE distributions |
| **PIE (position-independent executable)** | `ET_DYN` | Yes | Random each run | Default on modern distros |
| **Static PIE** | `ET_DYN` | No (self-relocating) | Random | Static binaries that still get ASLR |
| **Shared library** | `ET_DYN` | Usually no | Random (chosen by `ld.so`) | `libc.so.6`, `libssl.so.3` |

A PIE is built like a shared library: its code refers to its own data relative to the instruction pointer, so the kernel can place it anywhere. Ubuntu made PIE the default on amd64, ppc64el and s390x in 16.10 and on all architectures in 17.10 ([Ubuntu compiler flags](https://documentation.ubuntu.com/security/security-features/process-memory/compiler-flags)).

#### **Relocations, the GOT and the PLT**
A **relocation** is a note left by the linker: "at offset X, write value Y once you know it." Two kinds dominate:

- **Relative** (`R_X86_64_RELATIVE`): "write the load address plus a constant." Needed for every stored pointer inside a PIE or library, such as a vtable or a table of string pointers. In PIEs these are usually **about 90%** of all dynamic relocations, up to 99% in mostly static PIEs ([MaskRay, 2021](https://maskray.me/blog/2021-10-31-relative-relocations-and-relr)).
- **Symbolic** (`R_X86_64_GLOB_DAT`, `R_X86_64_JUMP_SLOT`): "write the address of symbol `printf`." These need a symbol lookup across all loaded objects.

Code never holds those addresses directly. It goes through two tables:

- **GOT (Global Offset Table):** an array of addresses in a writable data page. Code loads `printf`'s address from its GOT slot with a PC-relative instruction, so the code pages stay identical (and shareable) in every process.
- **PLT (Procedure Linkage Table):** small stubs in the code segment, one per external function. A call to `printf` really calls `printf@plt`, which jumps through the matching GOT slot (`.got.plt`). The loader updates the GOT slot, not the PLT code ([LWN comment thread on glibc 2.39](https://lwn.net/Articles/961124/)).

The calling convention across these jumps, and why a PLT stub may clobber only certain registers, is in [[Calling Conventions and ABIs]].

## ***How We Got Here***
---
*Shared libraries arrived in Unix in the late 1980s, first resolved at link time and then at run time; ELF won on Linux; and since the 2000s the path has mostly been reshaped by security, first randomization and read-only tables, then a run of loader bugs and a supply-chain backdoor that made people treat `ld.so` as attack surface.*

```mermaid
timeline
    title Loading and linking programs on Unix and Linux
    section Shared libraries arrive
        1987 : System V Release 3 ships static shared libraries (fixed addresses)
        1988 : SunOS 4 (May) maps libraries with mmap and links at run time
    section ELF era on Linux
        2006 : GNU hash table speeds symbol lookup (Drepper)
        2015 : Fedora 23 builds all binaries with full RELRO
        2016-2017 : Ubuntu PIE by default (16.10 on 64-bit, 17.10 everywhere)
    section Squeezing and hardening
        2021 : glibc 2.33 glibc-hwcaps (x86-64-v2/v3/v4 library variants)
        2022 : glibc 2.36 DT_RELR packed relocations; Linux 6.1 drops a.out
        2023 : Looney Tunables - ld.so tunables overflow gives root
        2024 : XZ backdoor hooks sshd through IFUNC and an audit hook; Fedora 39 RELR default
    section Policy moves into exec
        2025 : Linux 6.14 AT_EXECVE_CHECK
        2026 : glibc 2.43 mseal() and 2.44 tunables.conf; Linux 7.3 BPF binfmt_misc
```

- **Link-time shared libraries (mid-1980s).** Early Unix shared libraries, including System V Release 3 (1987), resolved symbols when the program was linked, which made calls cheap but forced every library into a pre-agreed address slot. Rob Gingell, who led SunOS's design, dates "SVR3 shipped in 1987, SunOS 4 in May 1988" ([TUHS, 2021](https://www.tuhs.org/pipermail/tuhs/2021-October/024521.html)). SunOS 4's run-time linking with `mmap` is the model ELF systems still follow.
- **a.out to ELF.** Linux started with the a.out format, long since "superseded by ELF"; it was deprecated in 2019 and removed entirely in the Linux 6.1 merge window (2022) ([Phoronix](https://www.phoronix.com/news/Linux-6.1-Gutting-Out-a.out)).
- **Making startup cheap (2000s).** Drepper's *How To Write Shared Libraries* (v4.0, 2006) documented why relocation and symbol lookup dominate startup and introduced the **GNU hash table**, whose Bloom filter rejects "80% or more (in many cases 90+%)" of failed lookups with one memory access; his OpenOffice.org example cut string comparisons per lookup from about 86 to 2.6 ([Drepper](https://cs.miami.edu/~burt/learning/Csc521.091/docs/dsohowto.pdf)).
- **Hardening by default (2010s).** Full RELRO (read-only GOT after startup) became Fedora's default for all binaries from Fedora 23 ([Red Hat](https://www.redhat.com/en/blog/hardening-elf-binaries-using-relocation-read-only-relro)); PIE became the default so the program itself, not just its libraries, moves with ASLR.
- **Squeezing size (2021-2024).** glibc 2.33 added **glibc-hwcaps**, letting one package ship x86-64-v2/v3/v4 builds of a library that `ld.so` picks by CPU ([LWN](https://lwn.net/Articles/844831/)); legacy hwcap directories were removed in glibc 2.37 ([ld.so(8)](https://man.archlinux.org/man/ld.so.8.en.txt)). **DT_RELR**, a compact encoding for relative relocations, reached glibc 2.36 ([MaskRay](https://maskray.me/blog/2021-10-31-relative-relocations-and-relr)) and became Fedora 39's default link flag ([redhat-rpm-config](https://git.almalinux.org/rpms/redhat-rpm-config/commit/5fca01af521462ee2cd2b29963312890512c288a)).
- **The loader as attack surface (2023-2024).** **Looney Tunables** (CVE-2023-4911, disclosed October 2023) was a buffer overflow in how `ld.so` parsed `GLIBC_TUNABLES`, introduced in April 2021; because the loader runs with raised privileges for set-user-ID programs, it gave root on default Fedora 37/38, Ubuntu 22.04/23.04 and Debian 12/13 ([Qualys](https://blog.qualys.com/vulnerabilities-threat-research/2023/10/03/cve-2023-4911-looney-tunables-local-privilege-escalation-in-the-glibcs-ld-so)). Months later the **XZ backdoor** (found March 2024 when Andres Freund noticed failed SSH logins burning CPU) used liblzma's **IFUNC resolvers**, which run while linking is still in progress, plus an **audit hook** that watches symbol binding, to swap out `RSA_public_decrypt` in `sshd`'s GOT ([LWN](https://lwn.net/SubscriberLink/967192/76aa1e2ab4f077af/)). Both pushed work on sealing loader mappings and on asking who decides what runs.

## ***How It Works***
---
*Follow one `execve("/usr/bin/cat")` from the system call to `main`: the kernel picks a format handler and builds the address space, then `ld.so` loads libraries, relocates, binds symbols and runs constructors. Each step below is one hand-off.*

#### **The Whole Path at a Glance**
```mermaid
sequenceDiagram
    participant P as Calling process
    participant K as Kernel (fs/exec.c, binfmt_elf.c)
    participant L as ld.so (in new process)
    participant A as Program (_start, main)
    P->>K: execve("/usr/bin/cat", argv, envp)
    K->>K: open file, read first 128 bytes, LSM check
    K->>K: search_binary_handler: ELF, shebang script or binfmt_misc rule
    K->>K: drop old mappings and threads, close O_CLOEXEC fds
    K->>K: map PT_LOAD segments + PT_INTERP loader + vDSO
    K->>K: build stack: argc, argv, envp, auxv (AT_PHDR, AT_ENTRY, AT_BASE...)
    K-->>L: return to user space at ld.so's entry point
    L->>L: relocate itself, read auxv and program's PT_DYNAMIC
    L->>L: load DT_NEEDED libraries breadth-first (mmap)
    L->>L: apply relocations, bind symbols, run IFUNC resolvers
    L->>L: mprotect RELRO pages read-only, set up TLS
    L->>L: run DT_INIT_ARRAY constructors (dependencies first)
    L->>A: jump to AT_ENTRY (_start)
    A->>A: __libc_start_main then main(argc, argv, envp)
```

*In plain words: the kernel does the minimum needed to get a loader running in the new address space; everything about libraries happens in user space, inside the new process, before the program's own first instruction.*

#### **Step 1 - The Kernel Picks a Loader**
`execve()` enters `do_execveat_common()` in `fs/exec.c` (the 2015 LWN article names its predecessor `do_execve_common()`), which builds a `struct linux_binprm` describing this exec: the open file, the file name, the interpreter name, credentials, and a 128-byte buffer holding the start of the file. The filename, environment strings and argument strings are copied onto the new stack first ([LWN](https://lwn.net/Articles/630262)).

`search_binary_handler()` then offers the file to each registered `struct linux_binfmt` in turn; each handler's `load_binary()` either takes it or declines. An LSM hook (`bprm_check_security`) runs before the search, which is where policies such as SELinux get their say (see [[Linux Security Modules and Landlock]]).

| Handler | Recognises | What it does |
|---|---|---|
| `binfmt_elf` | `\x7fELF` magic | The normal path; maps the program and its loader (Step 2) |
| `binfmt_script` | `#!` | Parses the interpreter and one optional argument from the first line, rewrites `argv` to `interpreter [arg] script ...`, and restarts the search with the interpreter. A `#!` line longer than the 128-byte buffer is truncated |
| `binfmt_misc` | Rules an admin registers at run time, by magic bytes or file extension | Runs a registered interpreter, e.g. QEMU for foreign-architecture binaries or Wine for `MZ` files |

Script and `binfmt_misc` handlers recurse into the search, so depth is limited and a loop fails with `ELOOP` ([LWN](https://lwn.net/Articles/630262)). `binfmt_misc` rules are strings written to `/proc/sys/fs/binfmt_misc/register` in the form `:name:type:offset:magic:mask:interpreter:flags`, for example `:DOSWin:M::MZ::/usr/local/bin/wine:`. Flags change how the interpreter runs: `P` keeps the original `argv[0]`, `O` passes an open file descriptor (`AT_EXECFD`) so the interpreter can run files it can't read by path, `C` takes credentials from the binary (so a set-user-ID binary runs its interpreter with raised privilege, hence "only use trusted interpreters"), and `F` opens the interpreter once at registration so it survives `chroot` and mount-namespace changes, which container emulation relies on ([kernel docs](https://www.kernel.org/doc/html/v7.3-rc7/admin-guide/binfmt-misc.html); see [[Containers, Namespaces and cgroups]]).

#### **Step 2 - load_elf_binary Builds the Address Space**
Once `binfmt_elf` accepts the file, `load_elf_binary()` does the following, per Drysdale's walk-through of `fs/binfmt_elf.c` ([LWN](https://lwn.net/Articles/631631/)):

1. **Read the program headers**, even if they lie past the first 128 bytes, and note `PT_INTERP` (the loader path, itself required to be ELF) and `PT_GNU_STACK` (whether the stack may be executable).
2. **Point of no return:** tear down the old program (`flush_old_exec`, now `begin_new_exec`): kill other threads, drop all old mappings, then `setup_new_exec()` resets caught signals to default (ignored ones stay ignored), sets the thread name and closes `O_CLOEXEC` file descriptors. A failure after this point can only kill the process, because there is no old program to return to (see [[Signals and IPC]]).
3. **Choose addresses.** For a PIE, pick a randomized load bias (see [[#ASLR and PIE in Numbers|ASLR and PIE in Numbers]]) and randomize the stack top.
4. **Map each `PT_LOAD` segment** with `mmap` of the file at its file offset and permissions (R, R+X, RW), and zero-fill the part of the last writable segment beyond the file's data (`.bss`). These are ordinary file-backed mappings, so the code pages come from the page cache and are shared by every process running the same binary ([[Virtual Memory and Paging]], [[Page Cache and Memory Reclaim]]).
5. **Map the interpreter** (`/lib64/ld-linux-x86-64.so.2`) the same way, at its own random base.
6. **Map the vDSO** and its data pages (see below).
7. **Commit credentials** (`install_exec_creds`, now `commit_creds` inside `begin_new_exec`), which is where set-user-ID takes effect and LSMs are notified.
8. **Build the stack** (`create_elf_tables`) and call `start_thread()` to set the saved instruction pointer to the loader's entry and the stack pointer to the new stack.

If there is no `PT_INTERP` (a static binary), the entry point is the program's own `_start`, and step 5 is skipped.

#### **Step 3 - The Initial Stack and the Auxiliary Vector**
The new stack is the program's first input. From the stack pointer upward it holds ([LWN](https://lwn.net/Articles/631631/)):

| Position (low to high) | Contents | Later becomes |
|---|---|---|
| `rsp` | `argc` | `main`'s first argument |
| above it | `argv[0..argc-1]`, then `NULL` | `main`'s `argv` |
| above it | `envp[0..]`, then `NULL` | `environ` |
| above it | Auxiliary vector: (type, value) pairs ending in `AT_NULL` | Read with `getauxval()` |
| top | The strings themselves, 16 random bytes for `AT_RANDOM`, platform string | |

The **auxiliary vector** is how the kernel tells the loader what it just did, so the loader never has to guess:

| Entry | Meaning | Used for |
|---|---|---|
| `AT_PHDR`, `AT_PHNUM` | Where the program's headers were mapped | `ld.so` finds the program's `PT_DYNAMIC` without reopening the file |
| `AT_ENTRY` | The program's real entry point | Where `ld.so` jumps at the end |
| `AT_BASE` | Where the loader itself was mapped | `ld.so` relocates itself |
| `AT_SYSINFO_EHDR` | Address of the vDSO's ELF header | Fast `clock_gettime` ([vdso(7)](https://man7.org/linux/man-pages/man7/vdso.7.html)) |
| `AT_RANDOM` | Address of 16 random bytes | Seeds the stack-protector canary and pointer mangling |
| `AT_SECURE` | Non-zero if this is a privilege-changing exec | Switches `ld.so` into secure-execution mode |
| `AT_HWCAP`, `AT_HWCAP2` | CPU feature bits | Library variant and IFUNC selection |
| `AT_EXECFD` | File descriptor of the program | Set by `binfmt_misc` `O`/`T` modes |

```c
#include <stdio.h>
#include <sys/auxv.h>

int main(void) {
    printf("AT_ENTRY        = %#lx\n", getauxval(AT_ENTRY));
    printf("AT_BASE (ld.so) = %#lx\n", getauxval(AT_BASE));
    printf("AT_SYSINFO_EHDR = %#lx (vDSO)\n", getauxval(AT_SYSINFO_EHDR));
    printf("AT_SECURE       = %lu\n", getauxval(AT_SECURE));
    return 0;
}
```

*In plain words: the program can read the kernel's notes to the loader. Run it twice and every address changes, which is ASLR at work; `AT_SECURE` is 0 unless the binary is set-user-ID or set-group-ID (or gained capabilities).*

#### **Step 4 - ld.so Finds the Libraries**
`ld.so` is itself a shared library that cannot rely on anyone to relocate it, so its first job is to apply its own relocations using `AT_BASE`. It then reads the program's `.dynamic` section and, for each `DT_NEEDED` name, searches in this order ([ld.so(8)](https://man.archlinux.org/man/ld.so.8.en.txt)):

1. `DT_RPATH` of the requesting object, only if it has no `DT_RUNPATH` (legacy).
2. `LD_LIBRARY_PATH` (ignored in secure-execution mode).
3. `DT_RUNPATH` (applies only to that object's direct dependencies).
4. `/etc/ld.so.cache`, the binary cache `ldconfig` builds.
5. Default directories (`/lib`, `/usr/lib`, or their `lib64` forms).

In each directory, glibc first tries **glibc-hwcaps** subdirectories that match the CPU, best first; on an x86-64-v3 machine the search starts with `glibc-hwcaps/x86-64-v3`, then `x86-64-v2`, then the baseline ([ld.so(8)](https://man.archlinux.org/man/ld.so.8.en.txt); [LWN](https://lwn.net/Articles/844831/)). `$ORIGIN` in a run path expands to the directory of the object that contains it, so an application can find libraries shipped beside it wherever it is unpacked. `LD_PRELOAD` (then `--preload`, then `/etc/ld.so.preload`) inserts libraries before everything else, which is how interposers like memory debuggers work, and is why secure-execution mode strips it.

Libraries are added to the **global lookup scope** in breadth-first order: the executable, then its direct dependencies, then theirs, skipping any already loaded ([Drepper](https://cs.miami.edu/~burt/learning/Csc521.091/docs/dsohowto.pdf)). The order matters because the first definition of a symbol in that order wins, which is what makes interposition (and `LD_PRELOAD`) work. Libraries loaded later with `dlopen()` get their own local scope unless opened with `RTLD_GLOBAL`. Because `dlopen()` dependencies don't appear in `DT_NEEDED`, package tools can't see them; the **UAPI.12** spec adds a `.note.dlopen` ELF note holding a JSON list of `soname`s with a `required`/`recommended`/`suggested` priority so packagers can generate dependencies ([UAPI Group](https://uapi-group.org/specifications/specs/elf_dlopen_metadata/)).

#### **Step 5 - Relocation and Symbol Lookup**
For each loaded object, `ld.so` walks its relocation tables:

- **Relative relocations** need no lookup: `*(base + offset) = base + addend`. They are cheap individually but numerous. With **DT_RELR**, the linker stores them as a bitmap instead of 24-byte `Elf64_Rela` records: an even 64-bit entry is an address, and each following odd entry is a bitmap whose 63 usable bits say which of the next 63 words also need relocating ([MaskRay](https://maskray.me/blog/2021-10-31-relative-relocations-and-relr)).
- **Symbolic relocations** need a lookup: hash the name, then for each object in scope order check its hash table. GNU hash's Bloom filter usually rules an object out with one memory access; on a hit, the stored hash is compared before the string, so full string comparisons are rare ([Drepper](https://cs.miami.edu/~burt/learning/Csc521.091/docs/dsohowto.pdf)). **Symbol versioning** (`.gnu.version`, `VERNEED`) lets one `libc.so.6` export several versions of a function, so old binaries keep the old behaviour.
- **IFUNC relocations** (`R_X86_64_IRELATIVE`) call a resolver function inside the library, which inspects CPU features and returns the best implementation (glibc uses this for `memcpy`, `strlen` and others). The resolver is library code that runs *during* linking, which is exactly the hook the XZ backdoor abused ([LWN](https://lwn.net/SubscriberLink/967192/76aa1e2ab4f077af/)).

**How much does RELR save? A worked example.** Take a PIE with $N = 100{,}000$ relative relocations, all pointing at consecutive 8-byte slots (a large vtable region, the best case).

$$
\text{RELA size} = 24N \text{ bytes} \qquad \text{RELR size} \approx 8\left(1 + \left\lceil \frac{N-1}{63} \right\rceil\right) \text{ bytes}
$$

*In plain words: RELA spends 24 bytes per relocation; RELR spends one 8-byte address word for a run, plus one 8-byte bitmap word for each further 63 slots.*

- RELA: $24 \times 100{,}000 = 2{,}400{,}000$ bytes, about 2.3 MiB.
- RELR: $8 \times (1 + 1{,}588) = 12{,}712$ bytes, about 12 KiB, roughly 0.5% of RELA.

Real binaries have gaps, so the ratio is worse than this best case, but MaskRay reports RELR "can typically encode the same information in `.rela.dyn` in less than 3% space"; on his Arch Linux system relative relocations had been 7.9% of the total size of `/usr/bin` executables ([MaskRay](https://maskray.me/blog/2021-10-31-relative-relocations-and-relr)).

#### **Lazy Binding Versus BIND_NOW and RELRO**
Function symbols can be resolved at startup or on first call:

```mermaid
flowchart LR
    subgraph Lazy["Lazy binding (default without -z now)"]
        C1["call printf@plt"] --> S1["PLT stub: jmp *GOT[printf]"]
        S1 -->|first call: GOT points back into PLT| R1["_dl_runtime_resolve in ld.so"]
        R1 -->|look up printf, write GOT slot| G1["GOT[printf] = &printf"]
        G1 --> F1["printf"]
        S1 -->|later calls| F1
    end
    subgraph Now["BIND_NOW + full RELRO"]
        C2["call printf@plt or via GOT"] --> S2["jmp *GOT[printf]"]
        S2 --> F2["printf"]
        X["At startup: ld.so fills every GOT slot, then mprotect(PROT_READ)"] -.-> S2
    end
```

| Mode | Link flags | GOT after startup | Startup cost | Exploit impact |
|---|---|---|---|---|
| Lazy, no RELRO | none | Writable | Lowest | A 4- or 8-byte write to a GOT slot redirects a call |
| **Partial RELRO** | `-z relro` | `.got` read-only, `.got.plt` still writable | Low | GOT overwrite of function slots still works |
| **Full RELRO** | `-z relro -z now` | Entire GOT read-only | All symbols resolved before `main` | Blocks GOT overwrite; the demo binary crashes with SIGSEGV instead |

Rows summarize [Red Hat's RELRO explainer](https://www.redhat.com/en/blog/hardening-elf-binaries-using-relocation-read-only-relro), which notes full RELRO "has a slight performance impact during application startup". `LD_BIND_NOW=1` forces eager binding at run time ([ld.so(8)](https://man.archlinux.org/man/ld.so.8.en.txt)). `PT_GNU_RELRO` marks the region that `ld.so` `mprotect`s read-only after relocation. Note the gap the XZ case exposed: IFUNC resolvers and audit hooks run *before* that `mprotect`, so RELRO can't stop code that runs during linking ([LWN on glibc sealing](https://lwn.net/Articles/978010)). On x86-64, glibc 2.39 also gained optional **PLT rewriting**, which patches PLT stubs into direct branches to save the indirect jump; it is a performance tunable, not a security feature ([LWN comments](https://lwn.net/Articles/961124/)).

#### **Step 6 - Constructors, then main**
After relocation, `ld.so` sets up **thread-local storage** ([[Thread-Local Storage]]; each object's `PT_TLS` block is placed in the initial thread's TLS area), then runs initializers (`DT_INIT`, `DT_INIT_ARRAY`) in an order produced by a topological sort, so a library's dependencies are initialized before it ([Drepper](https://cs.miami.edu/~burt/learning/Csc521.091/docs/dsohowto.pdf)). Finally it jumps to `AT_ENTRY`. The program's `_start` (from `crt1.o`) calls `__libc_start_main`, which finishes libc setup and calls `main(argc, argv, envp)`; when `main` returns, `exit()` runs `DT_FINI_ARRAY` destructors in reverse order. Unwinding tables (`PT_GNU_EH_FRAME`) found here are what C++ exceptions use; see [[Stack Unwinding and Exception Tables]].

#### **ASLR and PIE in Numbers**
`/proc/sys/kernel/randomize_va_space` sets the level: `0` off, `1` randomizes stack, mmap base and vDSO, `2` (the usual default) also randomizes the heap (`brk`) ([Ubuntu ASLR](https://documentation.ubuntu.com/security/security-features/process-memory/aslr/)). On x86-64 with default settings, a 2025 walk-through of the kernel source measured ([poniponi, Jun 2025](https://poniponiponiponiponiponiponiponiponi.github.io/c/linux/alsr/2025/06/13/Linux-Internals-How-ASLR-REALLY-Works.html)):

| Region | Entropy | How |
|---|---|---|
| mmap base (libraries, `ld.so`) | 28 bits | `mmap_rnd_bits` (tunable via `/proc/sys/vm/mmap_rnd_bits`) |
| PIE program | 28 bits | `ELF_ET_DYN_BASE` (0x555555554aaa) + `arch_mmap_rnd()`, page-aligned |
| Stack | About 30 bits | 22 bits from `randomize_stack_top()` plus sub-page alignment |
| Heap (`brk`) | 18 bits | Offset after the program's end |

**What 28 bits buys, a worked example.** The PIE base is chosen among $2^{28}$ page-aligned positions.

$$
\text{span} = 2^{28} \times 4096\ \text{B} = 2^{40}\ \text{B} = 1\ \text{TiB}, \qquad E[\text{guesses}] \approx \frac{2^{28}}{2} \approx 1.3 \times 10^{8}
$$

*In plain words: the program lands somewhere in a 1 TiB window, and an attacker guessing blindly needs on average about 134 million tries, each of which usually crashes the target.* That is why real exploits first **leak** one pointer: a single leaked address from the program reveals the whole program's layout, since segments move together. It is also why `fork()` without `exec` weakens ASLR (children share the parent's layout; see [[Processes and Threads]]), and why the kernel's own randomization is weaker and more fragile ([[Kernel Security Hardening]]).

#### **The vDSO - a Library the Kernel Supplies**
The **vDSO** (virtual dynamic shared object) is a small, complete ELF shared library that the kernel maps into every process at a random address and announces through `AT_SYSINFO_EHDR`. Because it is a real ELF image, the C library looks up its versioned symbols at run time (on x86-64: `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_time`, `__vdso_getcpu`), and calls like `clock_gettime` then run as plain function calls reading kernel-maintained data pages, with no system call ([vdso(7)](https://man7.org/linux/man-pages/man7/vdso.7.html)). It replaced the older fixed-address **vsyscall** page, which still shows up in `/proc/self/maps` as an execute-only legacy stub. Why skipping the kernel entry matters, and the 6.11 `getrandom` vDSO, are in [[System Calls and the User-Kernel Boundary]]; the clocks it reads are in [[Timekeeping and Timers]].

#### **Seeing It on a Real System**
On an Ubuntu 24.04 container (GCC 13.3, glibc 2.39), `readelf -lW` on the program above shows the loader's view:

```text
Elf file type is DYN (Position-Independent Executable file)
  INTERP   ... [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
  LOAD     0x000000 0x0000000000000000 ... R   0x1000
  LOAD     0x001000 0x0000000000001000 ... R E 0x1000
  LOAD     0x002000 0x0000000000002000 ... R   0x1000
  LOAD     0x002db0 0x0000000000003db0 ... RW  0x1000
  GNU_STACK  ...                           RW  0x10
  GNU_RELRO  0x002db0 0x0000000000003db0 ... R  0x1
 0x...0001 (NEEDED)    Shared library: [libc.so.6]
 0x...001e (FLAGS)     BIND_NOW
 0x...fffb (FLAGS_1)   Flags: NOW PIE
```

*In plain words: four `PT_LOAD` segments (headers, code, read-only data, writable data), each with its own permissions; the stack is not executable (`RW`); the writable segment's start is covered by `GNU_RELRO`; and Ubuntu's toolchain links with `BIND_NOW` by default, so this binary gets full RELRO.* `LD_DEBUG=statistics` on the same binary reported 162,693 cycles in the loader, of which relocation was 0.9% (97 relocations, only 3 relative): for a tiny program, mapping libc dominates, while Drepper's 50 to 70% figure applies to large C++ programs with tens of thousands of symbols. `/proc/self/maps` for `cat` shows the result: the program at `0x56...` (the PIE base), `libc.so.6` and `ld-linux-x86-64.so.2` near `0x7f...`, `[vvar]`, `[vvar_vclock]` and `[vdso]` between them, `[stack]` at the top of user space, and the legacy `[vsyscall]` page at `ffffffffff600000`.

## ***Where It Is Now***
---
*In late 2026 the action is in four places: who chooses the loader (BPF in `binfmt_misc`), who decides whether a file may run at all (`AT_EXECVE_CHECK`), locking down what the loader maps (sealing), and shaving startup and binary size. Dated December 2026.*

#### **Linux 7.3 Lets BPF Choose the Loader**
`PT_INTERP` must hold an absolute path such as `/lib64/ld-linux-x86-64.so.2`, which is a problem for **Nix**, whose binaries live under content-addressed store paths and should run wherever the store is placed. Farid Zakaria proposed in June 2026 to allow a path relative to the executable; Christian Brauner called that "ripe for malicious loader injection attacks" and built an alternative: **BPF-backed `binfmt_misc` handlers** ([LWN, 6 Aug 2026](https://lwn.net/Articles/1086947/)).

- A new rule type `B` names a BPF `struct_ops` handler with `match()` and `load()` callbacks; `load()` picks the interpreter through a kfunc (`bpf_binprm_set_interp()`), so the choice can be made per binary in code rather than by fixed magic bytes ([kernel docs](https://www.kernel.org/doc/html/v7.3-rc7/admin-guide/binfmt-misc.html); `struct_ops` background in [[eBPF]]).
- New flags: `T` (transparent: the interpreter gets the binary via `AT_EXECFD` with `argv` unchanged, and `/proc/pid/exe` shows the binary, so `ps` shows the real program), `L` (**loader substitution**: run a native ELF binary but swap in a different loader for the one its `PT_INTERP` names) and `D` (register disabled, bind interpreters, then enable).
- Brauner's "vfs binfmt" pull for v7.3 was sent on 14 August 2026 and merged on 17 August ([pull thread](https://ratatoskr.run/lkml/2026/08/17412654/t); [Phoronix](https://www.phoronix.com/news/Linux-7.3-binfmt-misc)); Linux 7.3 was released on 18 October 2026 ([Phoronix](https://phoronix.com/news/Linux-7.3-Released)).
- Userspace is catching up: a systemd pull request to register BPF handlers from `binfmt.d` (needs `CONFIG_BINFMT_MISC_BPF`, Linux 7.3+) was opened on 15 November 2026 and was still under review with requested rework on 17 November ([systemd PR #44830](https://github.com/systemd/systemd/pull/44830)).
- The new reach has costs: **CVE-2026-68186** (published 10 August 2026) was a NULL-pointer dereference in `binfmt_misc` where `load_misc_binary()` set `have_execfd` before the interpreter open succeeded, reachable by unprivileged users who mount `binfmt_misc` in a user namespace ([Ubuntu](https://ubuntu.com/security/CVE-2026-68186)).

#### **Asking Whether a File May Run**
Code doesn't only enter a process through `execve()`. Python runs `script.py`, the shell runs `source file`, and `dlopen()` maps a library, all without `execve` and therefore without the `noexec` mount flag or exec-time security checks. Linux 6.14 added the **`AT_EXECVE_CHECK`** flag to `execveat()`: it "only performs a check on a regular file and returns 0 if execution of this file would be allowed", without running it. Interpreters call it before running a file, and two securebits (`SECBIT_EXEC_RESTRICT_FILE`, `SECBIT_EXEC_DENY_INTERACTIVE`) tell them whether to enforce the result, so direct and indirect execution get the same answer ([Phoronix](https://www.phoronix.com/news/Linux-6.14-AT_EXECVE_CHECK); [Kees Cook's pull](https://lkml.iu.edu/hypermail/linux/kernel/2501.1/11665.html)). This pairs with LSM policies that decide which files are trusted ([[Linux Security Modules and Landlock]]).

#### **Sealing What the Loader Maps**
`mseal()` (Linux 6.10) makes a mapping immutable: no `mprotect`, `munmap`, `mremap` or shrinking. Two uses touch this path:

- **Kernel-made mappings.** With `CONFIG_MSEAL_SYSTEM_MAPPINGS`, the kernel seals the vDSO, `vvar`, `vvar_vclock`, Arm compat `sigpage`/`vectors` and uprobe pages on supported architectures (x86-64, arm64, loongarch, s390). The docs warn it "can't be enabled universally" because some software (checkpoint/restore, some emulators) moves or unmaps them ([kernel docs, 7.1](https://docs.kernel.org/7.1/_sources/userspace-api/mseal.rst.txt)).
- **Loader-made mappings.** Adhemerval Zanella's glibc series has `ld.so` seal the program's code, its libraries' read-only segments, preloaded libraries, the vDSO and `RTLD_NODELETE` `dlopen` objects, controlled by a `glibc.rtld.seal` tunable; LWN noted that sealing happens after RELRO setup, so it "would not have been enough to block the XZ backdoor" ([LWN, Jun 2024](https://lwn.net/Articles/978010)). glibc 2.43 (released January 2026) shipped the `mseal()` function itself ([Phoronix](https://phoronix.com/news/gnu-c-library-glibc-2.43)); release coverage of 2.43 and 2.44 does not list loader-wide automatic sealing as shipped, so treat that part as still in progress.

#### **Smaller Binaries and Tunables**
- **DT_RELR is now ordinary.** Supported by lld (2018), GNU ld 2.38 (2022, x86 and POWER; aarch64 and loongarch in 2024), glibc 2.36, musl, FreeBSD, Android and Fuchsia ([MaskRay](https://maskray.me/blog/2021-10-31-relative-relocations-and-relr)); Fedora's packaging macros add `-z pack-relative-relocs` by default since the Fedora 39 toolchain change (landed January 2024) ([redhat-rpm-config](https://git.almalinux.org/rpms/redhat-rpm-config/commit/5fca01af521462ee2cd2b29963312890512c288a)).
- **glibc 2.44 (25 July 2026)** added `/etc/tunables.conf`, applied system-wide by running `ldconfig`, and a tunable controlling **transparent huge pages for read-only executable segments**, which can cut iTLB misses for big binaries ([LWN](https://lwn.net/Articles/1085030/); see [[Huge Pages and Folios]]). Tunables are the same mechanism Looney Tunables attacked, which is why their parsing in secure-execution mode gets scrutiny.

#### **Making Repeated exec Cheaper**
- **Close-on-exec gets faster.** In Linux 7.4 (merge window, October 2026), close-on-exec, `close_range()` and exit close files synchronously instead of queueing each final release as deferred task work; with 1 million descriptors that cut close time by 16 to 21%, or 40 to 150 ns per file ([Phoronix, 21 Oct 2026](https://phoronix.com/news/Linux-7.4-Sync-Close-Files)).
- **Spawn templates (RFC, not merged).** Li Chen's May 2026 RFC proposed a `spawn_template` file descriptor so runtimes that repeatedly start the same short-lived tool (the cover letter names agent runtimes running `rg`, `git`, `sed`) can reuse the parsed ELF and program headers. It caches only the main executable's headers, not the loader's or libraries' state, drew replies from Brauner, Lutomirski, Kees Cook, Jann Horn, Florian Weimer and others, and the thread had gone quiet (marked stale) by December 2026 ([thread](https://ratatoskr.run/lkml/2026/05/17040979/t)). It is a sign that exec cost matters again as AI agents spawn thousands of processes.

## ***Trade-offs & Open Problems***
---
*Dynamic linking buys sharing and independent updates at the price of startup work, indirect calls and a large, privileged, user-controlled attack surface; most of the open questions are about how much of that price to keep paying.*

| Choice | Gains | Costs |
|---|---|---|
| **Dynamic vs static linking** | Shared pages, one-place security fixes, plugins via `dlopen` | Startup relocation and lookup, PLT/GOT indirection, "works on my machine" library drift; static binaries start faster and are easier to ship (common in Go and containers) but must be rebuilt for every library fix |
| **PIE everywhere** | The program itself moves with ASLR | More relative relocations (mitigated by RELR); historically a small cost on 32-bit x86 from losing a register to PIC |
| **Full RELRO / BIND_NOW** | Read-only GOT, no lazy-resolver attack surface | Resolves every symbol before `main`, even ones never called; slower start for huge programs |
| **ASLR** | Forces an information leak before most exploits | One leaked pointer reveals a whole object; `fork`-without-`exec` servers share layouts; 18-bit heap entropy is modest |
| **Flexible `binfmt_misc` / BPF loaders** | Relocatable binaries, transparent emulation | A new kernel path reachable from user namespaces (CVE-2026-68186), and a policy hook that admins must now audit |
| **Sealing** | Mappings can't be changed even after a write primitive | Breaks software that legitimately remaps (CRIU, some JITs, emulators); does not stop code that runs during linking |

Open problems:

- **Code that runs during linking.** IFUNC resolvers, audit modules, constructors and `LD_PRELOAD` all run with the process's full power before `main`. The XZ backdoor showed RELRO's timing gap; sealing doesn't close it. Restricting what resolvers may touch, or resolving IFUNCs in a more constrained way, is unsolved.
- **The privileged loader.** Set-user-ID programs run `ld.so` against a hostile environment. Secure-execution mode strips the dangerous variables, but every new loader feature (tunables, hwcaps, audit) widens what must be parsed safely; Looney Tunables was a parsing bug introduced in 2021 and found in 2023 ([Qualys](https://www.qualys.com/cve-2023-4911)).
- **Hidden dependencies.** `dlopen()` dependencies are invisible to package managers and container scanners until the `.note.dlopen` metadata convention is widely adopted ([UAPI.12](https://uapi-group.org/specifications/specs/elf_dlopen_metadata/)).
- **Indirect execution.** `AT_EXECVE_CHECK` only helps when interpreters opt in; a script engine that doesn't call it still bypasses `noexec`-style policy.
- **Relocatable binaries.** The 7.3 BPF route solves Nix's absolute-`PT_INTERP` problem but needs a privileged handler and userspace tooling that is still landing; a portable, unprivileged answer doesn't exist yet.
- **Startup at agent scale.** Spawning many short tools makes `fork`/`exec`/load cost visible again; whether caching belongs in the kernel (spawn templates) or in user space (prelinked or static tools) is open.

## ***Resources***
---
*Primary sources first, then explainers and analysis. Dates are publication dates where known.*

**Kernel and loader documentation**
- [Kernel Support for miscellaneous Binary Formats (binfmt_misc)](https://www.kernel.org/doc/html/v7.3-rc7/admin-guide/binfmt-misc.html): registration format, flags P/O/C/F/T/L/D, BPF type `B` (Linux 7.3).
- [ld.so(8)](https://man.archlinux.org/man/ld.so.8.en.txt): search order, `$ORIGIN`, secure-execution mode, `LD_PRELOAD`, `LD_BIND_NOW`, glibc-hwcaps.
- [vdso(7)](https://man7.org/linux/man-pages/man7/vdso.7.html): why the vDSO exists, `AT_SYSINFO_EHDR`, per-architecture symbols.
- [Introduction of mseal (kernel docs, 7.1)](https://docs.kernel.org/7.1/_sources/userspace-api/mseal.rst.txt): system-mapping sealing and loader use cases.
- [UAPI.12 dlopen() Metadata for ELF Files](https://uapi-group.org/specifications/specs/elf_dlopen_metadata/): the `.note.dlopen` format.
- [Ubuntu: ASLR](https://documentation.ubuntu.com/security/security-features/process-memory/aslr/) and [default compiler and linker flags](https://documentation.ubuntu.com/security/security-features/process-memory/compiler-flags).

**Papers and long-form explainers**
- Ulrich Drepper, [How To Write Shared Libraries](https://cs.miami.edu/~burt/learning/Csc521.091/docs/dsohowto.pdf), v4.0, Aug 2006: startup cost, lookup scope, GNU hash.
- David Drysdale, [How programs get run](https://lwn.net/Articles/630262) (LWN, Jan 2015) and [How programs get run: ELF binaries](https://lwn.net/Articles/631631/) (LWN, Feb 2015): the kernel's exec path.
- Fangrui Song (MaskRay), [Relative relocations and RELR](https://maskray.me/blog/2021-10-31-relative-relocations-and-relr), Oct 2021 (updated since).
- [Linux Internals: How ASLR REALLY Works](https://poniponiponiponiponiponiponiponiponi.github.io/c/linux/alsr/2025/06/13/Linux-Internals-How-ASLR-REALLY-Works.html), Jun 2025: entropy per region from the source.
- Red Hat, [Hardening ELF binaries using Relocation Read-Only (RELRO)](https://www.redhat.com/en/blog/hardening-elf-binaries-using-relocation-read-only-relro).

**Security events**
- Qualys, [Looney Tunables (CVE-2023-4911)](https://blog.qualys.com/vulnerabilities-threat-research/2023/10/03/cve-2023-4911-looney-tunables-local-privilege-escalation-in-the-glibcs-ld-so), Oct 2023; [advisory page](https://www.qualys.com/cve-2023-4911).
- Daroc Alden, [How the XZ backdoor works](https://lwn.net/SubscriberLink/967192/76aa1e2ab4f077af/), LWN, Apr 2024.
- Jonathan Corbet, [Memory sealing for the GNU C Library](https://lwn.net/Articles/978010), LWN, Jun 2024.
- [CVE-2026-68186](https://ubuntu.com/security/CVE-2026-68186), binfmt_misc `have_execfd`, Aug 2026.

**2026 developments**
- Jonathan Corbet, [Bringing BPF to binfmt_misc](https://lwn.net/Articles/1086947/), LWN, 6 Aug 2026; [vfs binfmt pull for v7.3](https://ratatoskr.run/lkml/2026/08/17412654/t); [Phoronix](https://www.phoronix.com/news/Linux-7.3-binfmt-misc), 16 Aug 2026; [Linux 7.3 released](https://phoronix.com/news/Linux-7.3-Released), 18 Oct 2026.
- [systemd PR #44830: register BPF handlers from binfmt.d](https://github.com/systemd/systemd/pull/44830), Nov 2026.
- [RFC: exec spawn templates](https://ratatoskr.run/lkml/2026/05/17040979/t), Li Chen, May 2026.
- [Linux 7.4 closes files synchronously for close_range, exec and exit](https://phoronix.com/news/Linux-7.4-Sync-Close-Files), Phoronix, Oct 2026.
- [AT_EXECVE_CHECK for Linux 6.14](https://www.phoronix.com/news/Linux-6.14-AT_EXECVE_CHECK) and [Kees Cook's pull request](https://lkml.iu.edu/hypermail/linux/kernel/2501.1/11665.html), Jan 2025.
- glibc releases: [2.33 (glibc-hwcaps), LWN](https://lwn.net/Articles/844831/), Feb 2021; [2.43, Phoronix](https://phoronix.com/news/gnu-c-library-glibc-2.43), Jan 2026; [2.44, LWN](https://lwn.net/Articles/1085030/), Jul 2026; [PLT rewriting discussion on 2.39, LWN](https://lwn.net/Articles/961124/).
- [Fedora: pack relative ELF relocations by default](https://git.almalinux.org/rpms/redhat-rpm-config/commit/5fca01af521462ee2cd2b29963312890512c288a), Jan 2024.

**History**
- [TUHS: Early shared library implementations](https://www.tuhs.org/pipermail/tuhs/2021-October/024521.html), Oct 2021 (Rob Gingell on SVR3 and SunOS 4 dates).
- [Linux 6.1 finishes removing a.out](https://www.phoronix.com/news/Linux-6.1-Gutting-Out-a.out), Phoronix, 2022.

## ***Related Notes***
---
*The process this path creates, the boundary it crosses, the memory it maps, the toolchain that produced the file, and the hardening built on top.*

- [[Processes and Threads]] — `fork`, `exec` and `wait`; why `fork` without `exec` shares the ASLR layout.
- [[Thread-Local Storage]] — How `PT_TLS` segments become each thread's static TLS block, and why initial-exec libraries can't always be `dlopen`ed.
- [[System Calls and the User-Kernel Boundary]] — `execve` is a system call; the vDSO lets some calls skip the kernel.
- [[Virtual Memory and Paging]] — `PT_LOAD` segments become file-backed mappings; page permissions enforce W^X.
- [[Page Cache and Memory Reclaim]] — Shared library code pages are page-cache pages shared by every process.
- [[Huge Pages and Folios]] — glibc 2.44's tunable for THP-backed read-only executable segments.
- [[Kernel Security Hardening]] — KASLR, the kernel's own randomization, and `mseal`.
- [[Hardware Memory Safety]] — On CHERI, the kernel must hand a new program capabilities instead of raw pointers at `execve` and `mmap`.
- [[Linux Security Modules and Landlock]] — The `bprm_check_security` hook and exec-time policy.
- [[eBPF]] — The `struct_ops` mechanism behind Linux 7.3's BPF `binfmt_misc` handlers.
- [[Containers, Namespaces and cgroups]] — `binfmt_misc` in user namespaces and `F`-flag emulators for multi-arch containers.
- [[Signals and IPC]] — Signal dispositions reset at exec; close-on-exec file descriptors.
- [[Timekeeping and Timers]] — The clocks the vDSO reads without a system call.
- [[Boot Process]] — How the very first program, `init`, is loaded the same way.
- [[Linking and LTO]] — The static linker that writes the GOT, PLT, relocations and `PT_*` headers this note consumes.
- [[Calling Conventions and ABIs]] — The register rules PLT stubs and lazy resolvers must respect.
- [[Stack Unwinding and Exception Tables]] — `PT_GNU_EH_FRAME` and `.eh_frame` found through the loaded objects.
- [[Compiler, Assembler, Linker, and Loader]] — The owner's base note on build stages and object-file sections.
