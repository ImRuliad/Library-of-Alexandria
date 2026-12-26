---
tags:
  - compilers
  - toolchains
  - reproducible-builds
  - determinism
  - supply-chain
  - bootstrapping
  - trusting-trust
status: complete
sources:
  - https://reproducible-builds.org/docs/definition/
  - https://reproducible-builds.org/specs/source-date-epoch
  - https://reproducible-builds.org/docs/build-path/
  - https://reproducible-builds.org/docs/history/
  - https://reproducible-builds.org/reports/2026-06/
  - https://reproducible-builds.org/reports/2026-07/
  - https://lists.reproducible-builds.org/pipermail/rb-general/2026-June/004121.html
  - https://itsfoss.com/news/debian-makes-reproducible-builds-mandatory.md
  - https://www.cl.cam.ac.uk/teaching/2223/R209/Reflections-Trusting-Trust.pdf
  - https://research.swtch.com/nih
  - https://arxiv.org/abs/1004.5534
  - https://dwheeler.com/trusting-trust
  - https://guix.gnu.org/blog/2023/the-full-source-bootstrap-building-from-source-all-the-way-down/
  - https://go.dev/blog/rebuild
  - https://maskray.me/blog/2022-08-14-dwarf-in-reproducible-builds
  - https://lists.llvm.org/pipermail/llvm-dev/2017-July/115025.html
  - https://blog.google/security/introducing-oss-rebuild-open-source/
  - https://nesbitt.io/2026/02/24/reproducible-builds-in-language-package-managers.html
  - https://doc.rust-lang.org/cargo/reference/unstable.html
  - https://luj.fr/blog/how-nixos-could-have-detected-xz.html
  - https://man.archlinux.org/man/diffoscope.1
  - https://bazel.build/basics/hermeticity
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What "Reproducible" Means|What "Reproducible" Means]]
    - [[#Where Nondeterminism Comes From|Where Nondeterminism Comes From]]
    - [[#Trusting Trust|Trusting Trust]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Worked Example - Two Directories, Two Hashes|A Worked Example - Two Directories, Two Hashes]]
    - [[#Timestamps - SOURCE_DATE_EPOCH|Timestamps - SOURCE_DATE_EPOCH]]
    - [[#Paths - Prefix Maps and Debug Info|Paths - Prefix Maps and Debug Info]]
    - [[#Nondeterminism Inside the Compiler|Nondeterminism Inside the Compiler]]
    - [[#Recording the Environment and Finding Differences|Recording the Environment and Finding Differences]]
    - [[#Diverse Double-Compiling|Diverse Double-Compiling]]
    - [[#Bootstrappable Builds - Shrinking the Seed|Bootstrappable Builds - Shrinking the Seed]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A build is reproducible when anyone who rebuilds the same source with the same tools gets the same bytes. That turns "trust the person who built this binary" into "check it yourself", and it is mostly a compiler and toolchain problem: timestamps, paths and hash-table order leak into output unless every tool is careful.*

- **The definition.** "Given the same source code, build environment and build instructions, any party can recreate bit-by-bit identical copies of all specified artifacts" ([reproducible-builds.org](https://reproducible-builds.org/docs/definition/)). Matching hashes from independent rebuilders are the evidence that a binary came from its source.
- **What breaks it.** Embedded build times (`__DATE__`, archive mtimes), absolute paths in debug info and `__FILE__`, directory listing order, locale and umask, randomness, and unordered-container iteration inside compilers. Each is both a reproducibility bug and a cache miss for [[Persistent Compiler Caches]].
- **The standard fixes.** `SOURCE_DATE_EPOCH` replaces "now" with a fixed timestamp ([spec](https://reproducible-builds.org/specs/source-date-epoch)); `-ffile-prefix-map=OLD=NEW` (GCC 8, Clang 10) rewrites paths ([build-path docs](https://reproducible-builds.org/docs/build-path/)); deterministic archives, sorted file lists and recorded build environments (`.buildinfo`) do the rest. `diffoscope` finds what still differs.
- **The deeper reason.** Ken Thompson's 1984 "Reflections on Trusting Trust" showed a compiler binary can carry a backdoor that its source never shows. David A. Wheeler's *diverse double-compiling* (DDC) detects that, but only for a deterministic compiler; Guix's *full-source bootstrap* (2023) avoids it by building the whole toolchain up from a 357-byte seed ([Guix](https://guix.gnu.org/blog/2023/the-full-source-bootstrap-building-from-source-all-the-way-down/)).
- **As of November 2026,** Debian blocks packages that fail to reproduce from migrating to testing for Debian 14 "Forky" (since May 9, 2026), with 98.29% of architecture-independent packages passing; the `debian:sid` container userland reproduces 100% (June 2026); Go toolchains have been bit-for-bit reproducible since Go 1.21 (2023); Google's OSS Rebuild re-creates PyPI, npm and crates.io packages but compares them *semantically*, not bit for bit.

## ***The Problem***
---
*Almost everyone runs binaries they did not build. Source can be audited; binaries cannot, so the link between the two is where a supply-chain attacker hides. Reproducibility makes that link checkable.*

A distribution signs its packages, but a signature only says *who* built a file, not *what* went into it. If the build machine is compromised, or a maintainer is coerced, the signed binary can differ from the public source and nobody can tell. The project's history credits the 2013 global surveillance disclosures with raising interest, and Tor was among the first to act ([history](https://reproducible-builds.org/docs/history/)).

Reproducibility changes the question. If three unrelated parties rebuild a package and all get the same SHA-256, an attacker must compromise all three, or the source itself, to slip something in.

| Without reproducibility | With reproducibility |
|---|---|
| Trust the builder's machine, keys and honesty | Trust any one honest rebuilder, or yourself |
| A tampered binary looks like every other build, since every build differs anyway | A tampered binary is a hash mismatch |
| Caches and mirrors must trust whoever filled them | Content hashes let anyone verify a cached artifact |
| "Why did this binary change?" has no answer | `diffoscope` shows exactly which bytes changed and why |

The catch is that ordinary toolchains are not deterministic by default. The [[#A Worked Example - Two Directories, Two Hashes|worked example]] below compiles the same file twice, two seconds apart in two directories, and gets 113 differing bytes.

Reproducibility also helps people who do not care about attacks. [[Build Systems]] with shared caches need deterministic outputs for early cutoff and remote cache hits, and debugging a crash dump needs the exact binary that crashed, which is easier when you can rebuild it.

## ***Foundations***
---
*Three ideas: what "same" means and against which inputs, the catalogue of ways a build picks up hidden inputs, and why a compiler that compiles itself makes the whole question recursive.*

### What "Reproducible" Means
*A build is a function. Reproducibility says it is a function of the declared inputs only, so its output is the same no matter who runs it, where, or when.*

Write a build as

$$a = B(s, e, i)$$

where $s$ is the source, $e$ the build environment (compiler versions, libraries), $i$ the build instructions, and $a$ the artifact. Reproducibility is the claim that for any two runs,

$$s_1 = s_2 \;\wedge\; e_1 = e_2 \;\wedge\; i_1 = i_2 \;\Rightarrow\; \mathrm{hash}(a_1) = \mathrm{hash}(a_2).$$

In plain English: if two people agree on the source, the tools and the recipe, they get byte-identical output, whatever their clock, username, directory, CPU count or locale says. Any byte that depends on something outside $(s, e, i)$ is a bug. A statement about two runs like this one is a *hyperproperty*; see [[Relational Verification and Hyperproperties]].

The definition deliberately includes the environment. A Debian package built with GCC 13 need not match one built with GCC 14; what matters is that the environment can be recorded and recreated. Go 1.21 goes further and makes the host irrelevant: "its only relevant input is the source code for that build" ([Go blog](https://go.dev/blog/rebuild)).

Three neighbouring words get confused:

| Term | Means | Who cares |
|---|---|---|
| **Deterministic** | Same inputs on the same machine give the same output | Compiler authors, caches |
| **Hermetic** | The build cannot read undeclared inputs at all; Bazel: "a hermetic build system always returns the same output" for the same source and configuration ([Bazel](https://bazel.build/basics/hermeticity)) | [[Build Systems]] |
| **Reproducible** | Independent parties on different machines get bit-identical artifacts | Distributions, security auditors |

Hermeticity is a way to get reproducibility; determinism is a precondition for both. *Semantic* reproducibility, used by Google's OSS Rebuild, is weaker: both artifacts are normalized (for example, archive compression stripped) before comparing ([Google](https://blog.google/security/introducing-oss-rebuild-open-source/)).

### Where Nondeterminism Comes From
*Every leak is some piece of the world sneaking into the output. Most come from the toolchain's helpful habits: stamping the time, recording where files were, and iterating containers in memory order.*

| Source | Example | Usual fix |
|---|---|---|
| **Current time** | `__DATE__`/`__TIME__`, archive member mtimes, PE/COFF header timestamps, generated docs | `SOURCE_DATE_EPOCH`, clamping |
| **Build path** | `DW_AT_comp_dir` in DWARF, `__FILE__` in `assert` messages | `-ffile-prefix-map`, Go `-trimpath`, fixed build directory |
| **Filesystem order** | `readdir` order decides link order or archive order | Sort inputs; Debian's `disorderfs` scrambles order to expose it |
| **User and system** | UID/GID and permissions in tarballs, umask, hostname, locale, timezone | Normalize metadata; set `LC_ALL`, `TZ=UTC` |
| **Randomness** | Random temp-file names that end up in output, random symbol suffixes | Seeds (GCC `-frandom-seed`), stable names |
| **Unordered containers** | Hash table keyed by pointer, iterated to emit code or symbols | Ordered containers; LLVM's reverse-iteration builds to find them |
| **Parallelism** | Output order depends on which thread finished first | Merge deterministically |
| **Host machine** | `-march=native`, CPU feature probing, host C library | Pin target flags; cross-compile from a fixed host |
| **Toolchain version** | A newer compiler makes different code | Record the environment; pin tools |
| **Signatures** | An embedded code signature differs per signer and date | Verify the unsigned payload, then the signature separately |

The first two rows cause most failures. When Maven projects set `SOURCE_DATE_EPOCH`, their reproducibility rate rose from 2.1% to 92.6%; timestamps caused 92.4% of failures in that study ([Nesbitt, Feb 2026](https://nesbitt.io/2026/02/24/reproducible-builds-in-language-package-managers.html)). A 2026 study of Nix found "date handling" among the common causes as well ([report, June 2026](https://reproducible-builds.org/reports/2026-06/)).

### Trusting Trust
*A compiler compiles itself, so its binary can contain behaviour that its source does not. Reproducing builds from source only helps if the compiler you rebuilt with was honest.*

Ken Thompson's Turing Award lecture, printed in *Communications of the ACM* in 1984, builds the attack in three steps ([Thompson, 1984](https://www.cl.cam.ac.uk/teaching/2223/R209/Reflections-Trusting-Trust.pdf)):

1. **A program that prints its own source.** A standard exercise, and the trick that lets code carry a copy of itself.
2. **A compiler's knowledge can live only in its binary.** Once a compiler binary knows something (say, what an escape character means), the source can drop that knowledge and the next binary still has it.
3. **Two hidden insertions.** The compiler recognizes `login.c` and inserts a backdoor password; it also recognizes its own source and re-inserts *both* insertions. Delete the trojan from the source, rebuild with the infected binary, and the infected binary comes back.

Thompson's lesson in the paper is that "perhaps it is more important to trust the people who wrote the software". This was not hypothetical. In 2023 Russ Cox obtained Thompson's actual code, `nih.a`, dated to 1974 or 1975: it patched the V6 C preprocessor to accept the password "codenih" in `login` and to re-insert itself into `cc`. It reached Bell Labs' PWB group, which noticed that the compiler grew each time it compiled itself (a bug appended an extra NUL byte per generation) and rebuilt a clean one ([Cox, Oct 2023](https://research.swtch.com/nih)).

The attack defeats naive reproducibility: rebuild an infected compiler from clean source with an infected compiler and you reproduce the infection perfectly. Two answers exist, both covered below: compare against a *different* compiler ([[#Diverse Double-Compiling|DDC]]), or build up from something small enough to read ([[#Bootstrappable Builds - Shrinking the Seed|bootstrappable builds]]).

## ***How We Got Here***
---
*Toolchain vendors made builds deterministic for their own reasons in the 1990s; security projects rediscovered the idea after 2011; Debian turned it into an engineering programme; and by 2026 it is a release gate.*

```mermaid
timeline
    title Reproducible builds
    1974-1975 : Thompson's self-reinserting compiler backdoor (nih.a) at Bell Labs
    1984 : Reflections on Trusting Trust, CACM
    Early 1990s : Cygnus makes GNU tool builds reproducible
    2005-2009 : Wheeler's diverse double-compiling, then his dissertation
    2011 : Gitian for Bitcoin
    2013 : Tor Browser builds reproducibly : DebConf13 kick-off, first Debian rebuild 24%
    2015 : SOURCE_DATE_EPOCH 1.0 : Reproducible World Summit, Athens
    2017 : Debian Policy 4.1.0 mentions reproducibility : SOURCE_DATE_EPOCH 1.1 adds clamping
    2018 : GCC 8 adds -ffile-prefix-map
    2023 : Go 1.21 perfectly reproducible : Guix full-source bootstrap : nih.a published
    2024 : xz backdoor hides in a release tarball
    2025 : Google OSS Rebuild
    2026 : Debian Forky gates testing on reproducibility
```

- **Before the name.** The project's history notes that reproducible builds were implemented for GNU tools by Cygnus in the early 1990s, which the Debian team only learned in 2017; a 2007 proposal to require bit-identical rebuilds in Debian policy was not well received ([history](https://reproducible-builds.org/docs/history/)).
- **Security projects.** Gitian (2011) let Bitcoin users verify release binaries using VMs and Git. In 2013 Mike Perry made the Tor Browser build reproducibly.
- **Debian's programme.** Lunar (Jérémy Bobbio) organized a DebConf13 discussion in July 2013 and wrote the first `dpkg` patches in August. Archive-wide rebuilds measured 24% of 5,240 source packages reproducible in September 2013, 67% of 6,887 in January 2014, and 83% of main by February 2015. Along the way came `.buildinfo` files, `strip-nondeterminism` and daily tests on jenkins.debian.net (September 2014).
- **Cross-project standards.** `SOURCE_DATE_EPOCH` was invented around DebConf15 (spec 1.0, 1 September 2015, by Chris Lamb and Ximin Luo) so every tool could read the same variable; revision 1.1 (November 2017) added clamping ([spec](https://reproducible-builds.org/specs/source-date-epoch)). Arch Linux added `.BUILDINFO` to pacman 5.0.0 (2016) and later rebuilderd (2019 to 2020).
- **Language toolchains.** Go 1.21 (August 2023) became "the first Go toolchain with perfectly reproducible builds" by removing timestamps, user IDs, the host C toolchain (cgo off), source paths (`-trimpath`) and host-architecture differences ([Go blog](https://go.dev/blog/rebuild)).
- **The xz wake-up call.** The March 2024 xz backdoor was not in Git; it was in maintainer-built release tarballs, whose `m4/build-to-host.m4` unpacked a payload from fake test files. Rebuilding that tarball reproduces the backdoor perfectly, so the lesson was that the *source* must also be reproducible from version control ([Malka](https://luj.fr/blog/how-nixos-could-have-detected-xz.html)).

## ***How It Works***
---
*The practice is a set of conventions every tool honours, a few compiler flags, tools that record and compare builds, and, for the trust question, two techniques that go beneath the compiler.*

### A Worked Example - Two Directories, Two Hashes
*The same C file, compiled by GCC 13.3 in two directories two seconds apart, gives two different objects. Two settings make them identical.*

```c
// hello.c
#include <stdio.h>
#include <assert.h>
int main(void) {
    printf("built %s %s\n", __DATE__, __TIME__);
    assert(1 + 1 == 2);
    return 0;
}
```

Compile it in `a/src` and again in `b/src` with `gcc -g -O2 -c hello.c` (run for this note on Nov 28, 2026):

```text
8255758d...dd419f  a/src/hello.o
9556d50b...4c49    b/src/hello.o
113 bytes differ.  Leaked strings: "21:36:14", "Nov 28 2026", ".../a/src"
```

The time and date come from `__DATE__`/`__TIME__`; the path comes from DWARF's `DW_AT_comp_dir` and from `assert`'s use of `__FILE__`. Now pin both:

```bash
SOURCE_DATE_EPOCH=1764288000 gcc -g -O2 -ffile-prefix-map="$PWD/.."=/build -c hello.c
```

```text
a770bd2f...4b66e  a/src/hello2.o
a770bd2f...4b66e  b/src/hello2.o     identical
Strings now: "00:00:00", "Nov 28 2025", "/build/src"
```

`1764288000` is 28 November 2025, 00:00 UTC; in a real build it would be the last commit or changelog date. Clang 18 gave the same result with the same two settings. Linking the fixed object twice also gave identical executables with identical GNU `ld` build IDs, because the default build ID is a hash of the output, not a random value. Note what *did not* need fixing: GCC leaves the prefix-map flag out of the `DW_AT_producer` string it records, precisely so the flag's own value cannot leak the path back in.

### Timestamps - SOURCE_DATE_EPOCH
*One environment variable, read by hundreds of tools, means "pretend it is this time". Clamping keeps genuine source timestamps while capping build-time ones.*

The specification's rules ([spec](https://reproducible-builds.org/specs/source-date-epoch)):

- The value is a UNIX timestamp, "an ASCII representation of an integer with no fractional component".
- "Build processes MUST use this variable for embedded timestamps in place of the 'current' date and time", must not unset it for child processes, and should exit with an error if it is malformed.
- It "SHOULD be set to the last modification time of the source", for example the latest `debian/changelog` entry or the last Git commit.
- **Clamping** (revision 1.1): timestamps that are not "now" but are still specific to the build run, like file mtimes in an archive, "MUST use a timestamp no later than the value of this variable". GNU tar's `--clamp-mtime` does this: older source files keep their times; anything newer is set to the epoch.

The idea scales because it is one convention instead of a flag per tool. GCC uses it for `__DATE__`/`__TIME__` (shown above); Maven's equivalent is `project.build.outputTimestamp`; RubyGems 3.6.7 sets a default epoch itself ([Nesbitt](https://nesbitt.io/2026/02/24/reproducible-builds-in-language-package-managers.html)).

### Paths - Prefix Maps and Debug Info
*Debuggers need to find source files, so compilers record paths. The fix is to record a path that means the same thing on every machine.*

Paths leak in three places in a C or C++ object:

| Leak | Where | Flag |
|---|---|---|
| Compilation directory and file names | DWARF `DW_AT_comp_dir`, `DW_AT_name`, line-table directories | `-fdebug-prefix-map=OLD=NEW` (all GCC, Clang 3.8), or `-fdebug-compilation-dir=.` to pin the directory |
| `__FILE__` and `__builtin_FILE()` | String constants, often from `assert` | `-fmacro-prefix-map=OLD=NEW` (GCC 8, Clang 10) |
| Both | | `-ffile-prefix-map=OLD=NEW`, an alias for both (GCC 8, Clang 10) |

Sources: [build-path docs](https://reproducible-builds.org/docs/build-path/), [MaskRay](https://maskray.me/blog/2022-08-14-dwarf-in-reproducible-builds). Debian's `dpkg` turns the flag on for packages via the `fixfilepath` feature. MaskRay's write-up shows a subtler leak: assembler-generated DWARF for `.s` files with `.loc` directives was not remapped for DWARF 5 until two Clang fixes (D131749 for `DW_AT_comp_dir`, D131848 for `DW_AT_name`). If `-fdebug-compilation-dir` is unset, both compilers fall back to the `PWD` environment variable. Post-processing is a poor substitute: `debugedit` can rewrite a path in place, but "the resulting bytes are still depending on the original build path" ([build-path docs](https://reproducible-builds.org/docs/build-path/)).

Other languages: Go has `-trimpath`; rustc has `--remap-path-prefix`. Cargo's `trim-paths` profile option (RFC 3127) is still unstable as of November 2026 and defaults to `"none"` in every profile ([Cargo unstable docs](https://doc.rust-lang.org/cargo/reference/unstable.html)), even though some write-ups describe it as the release default. The planned [[Debug Information and DWARF]] note covers the formats themselves.

### Nondeterminism Inside the Compiler
*A compiler can be nondeterministic with no help from the environment: iterate a hash table keyed by pointers and the output order depends on where `malloc` put things.*

Pointer values change between runs (address-space layout randomization) and between machines. A pass that walks a `DenseMap<Value*, ...>` or `SmallPtrSet` and emits code, symbols or diagnostics in that order produces different output each run, even though every individual decision is correct. LLVM's response was a reverse-iteration build: configure with `-DLLVM_REVERSE_ITERATION=ON` and the unordered containers iterate backwards, so any test whose output changes has an order dependence ([Grang, llvm-dev, July 2017](https://lists.llvm.org/pipermail/llvm-dev/2017-July/115025.html)). The fix is usually a container with insertion order (`MapVector`, `SetVector`) or a sort before emitting.

```cpp
// Illustrative pattern, not a quote from LLVM's source.
// Nondeterministic: order depends on pointer hashes.
for (GlobalValue *GV : DeadGlobals)        // SmallPtrSet<GlobalValue*>
  emitRemoval(GV);

// Deterministic: insertion order is program order.
for (GlobalValue *GV : DeadGlobalsVec)     // SetVector<GlobalValue*>
  emitRemoval(GV);
```

Other compiler-internal sources: parallel code generation that merges results in completion order; GCC's `-frandom-seed`, which exists because GCC otherwise uses random values for some symbol names that must be unique per file; and link-time optimization, where intermediate files and partitioning add more chances to leak (GCC bug 66305 tracked unreproducible `-ffat-lto-objects`). [[Linking and LTO]] covers the linker side; [[Floating-Point Semantics]] covers the different problem of programs whose *runtime results* vary.

### Recording the Environment and Finding Differences
*Reproducing a build requires knowing exactly what it was built with, and debugging a mismatch requires a diff that understands binary formats.*

- **Build-info files.** Debian's `.buildinfo` and Arch's `.BUILDINFO` list the source, the exact versions of every package in the build environment, the architecture and relevant environment variables, so a rebuilder can recreate the environment ([history](https://reproducible-builds.org/docs/history/)).
- **Rebuilders.** Independent services (rebuilderd for Arch and Debian, reproduce.debian.net) rebuild published packages from their build-info and publish whether the hashes match. A June 2026 demo installs only packages "reproduced by m/n rebuilders" through an APT transport ([report, June 2026](https://reproducible-builds.org/reports/2026-06/)).
- **Variation testing.** `reprotest` builds twice while deliberately changing the path, time, locale, umask, user and file order; `disorderfs` is a FUSE filesystem that returns directory entries shuffled. A build that survives these is robust, not lucky.
- **Diffing.** `diffoscope` does "in-depth comparison of files, archives, and directories": it will "recursively unpack archives of many kinds" and "transform various binary formats into more human-readable form", so a mismatch in a `.deb` becomes a readable diff of a disassembled function or a DWARF attribute ([man page](https://man.archlinux.org/man/diffoscope.1)). Versions 319 to 326 shipped in June and July 2026.
- **Normalizers.** `strip-nondeterminism` rewrites known formats (zip and jar timestamps, gzip headers) after the fact, for tools that cannot yet be fixed.

### Diverse Double-Compiling
*To check a compiler binary against its source, rebuild the compiler twice: once with an unrelated trusted compiler, then with the result. If the final output matches the original binary bit for bit, the binary matches its source.*

Wheeler's procedure, from his 2009 dissertation ([arXiv 1004.5534](https://arxiv.org/abs/1004.5534)), for a compiler binary $A$ with claimed source $s_A$ that compiles itself:

```mermaid
flowchart LR
    T["Trusted, diverse compiler T"] -->|compiles| S1
    SA1["Source s_A"] --> S1["Stage 1 = T(s_A)<br/>(different bits, same behaviour if A is honest)"]
    S1 -->|compiles| S2
    SA2["Source s_A"] --> S2["Stage 2 = Stage1(s_A)"]
    S2 --> CMP{"Stage 2 == A<br/>bit for bit?"}
    A["Binary under test A"] --> CMP
    CMP -->|yes| OK["A corresponds to s_A"]
    CMP -->|no| BAD["Investigate: trojan, or nondeterminism"]
```

Why it works: stage 1 is built by $T$, so it contains no trojan from $A$. If $s_A$ is a correct, deterministic compiler, stage 1 behaves like an honest $A$, so compiling $s_A$ with it must give exactly the bytes an honest $A$ would produce compiling itself. A Thompson-style trojan in $A$ makes $A$ differ from stage 2. The general form uses the compiler's *parent* (the compiler that built $A$) rather than assuming self-compilation.

Two conditions are load-bearing. $T$ must not share an attacker with $A$ (hence "diverse": an attacker would have to subvert both). And **the compiler must be deterministic**, or every comparison fails for boring reasons: DDC is impossible without reproducible builds. Wheeler demonstrated it on a small C compiler, small Lisp compilers (one deliberately corrupted, which DDC caught) and GCC ([arXiv](https://arxiv.org/abs/1004.5534); [dwheeler.com](https://dwheeler.com/trusting-trust)).

### Bootstrappable Builds - Shrinking the Seed
*Every distribution builds its compiler with an earlier binary of itself. Bootstrappable builds replace that opaque binary with a chain that starts from a program small enough to audit by hand.*

Guix's full-source bootstrap, merged in 2023 for x86 and x86-64 Linux, starts from a 357-byte `hex0-seed` and builds upward ([Guix, 2023](https://guix.gnu.org/blog/2023/the-full-source-bootstrap-building-from-source-all-the-way-down/)):

```mermaid
flowchart LR
    H["hex0 seed<br/>357 bytes"] --> S0["hex1, hex2, M0,<br/>cc_x86, M1, M2"]
    S0 --> MP["M2-Planet<br/>(C subset)"]
    MP --> MES["GNU Mes 0.24.2<br/>(Scheme + MesCC)"]
    MES --> TCC["TinyCC 0.9.27"]
    TCC --> G2["Make, binutils, glibc,<br/>GCC 2.95.3"]
    G2 --> G4["GCC 4.9.4"]
    G4 --> MOD["Modern GCC,<br/>then everything else"]
```

Each stage is written in a language the previous stage can compile, which is why the chain passes through GCC 2.95.3 and 4.9.4: GCC 4.8.0 (2013) began requiring C++ to build, and glibc 2.28 (2018) added a Python build dependency. The package graph has more than 22,000 nodes. One binary remains: a 25 MiB static Guile that drives Guix itself, about a tenth of the previous bootstrap binaries. The post argues "the 'trusting trust' attack is only a symptom of an incomplete or missing bootstrap story." ARM and RISC-V are planned, not done.

Bootstrapping and DDC complement each other. A short audited chain gives you a trustworthy $T$ for DDC; DDC lets you check that the bootstrapped GCC and the distribution's usual GCC agree. Both rely on reproducibility at every step. The [[Verified Compilers]] note covers CakeML's different route: bootstrapping a compiler inside a proof assistant.

## ***Where It Is Now***
---
*As of November 2026, Linux distributions treat reproducibility as a release requirement, language registries mostly rely on provenance attestations instead, and the research frontier has moved to verifying builds without rebuilding them.*

**Distributions**

| Project | State (date) | Source |
|---|---|---|
| Debian | Since May 9, 2026, packages that fail the reproducibility check cannot migrate to testing for Debian 14 "Forky", and packages already in testing are blocked if they regress; 98.29% of architecture-independent packages pass (23,731 good, 414 bad) | [It's FOSS, May 2026](https://itsfoss.com/news/debian-makes-reproducible-builds-mandatory.md) |
| Debian sid container | `debian:sid` userland 100% reproducible per reproduce.debian.net (June 11, 2026); the debian-installer upload became reproducible for the first time | [rb-general](https://lists.reproducible-builds.org/pipermail/rb-general/2026-June/004121.html), [report](https://reproducible-builds.org/reports/2026-06/) |
| Nix | Bitwise reproducibility "up to 93% in 2024" over a decade of the package set (Malka, Zacchiroli, Zimmermann) | [report, June 2026](https://reproducible-builds.org/reports/2026-06/) |
| Guix | Full-source bootstrap on x86 Linux since 2023 | [Guix](https://guix.gnu.org/blog/2023/the-full-source-bootstrap-building-from-source-all-the-way-down/) |
| OpenWrt | New rebuilderd page verifying APK packages and firmware images (July 2026) | [report, July 2026](https://reproducible-builds.org/reports/2026-07/) |
| Android (F-Droid, IzzyOnDroid) | 83% of 18,904 previously reproducible F-Droid app versions rebuilt, 94% of those still bitwise identical; IzzyOnDroid covers 66.7% of apps | [July](https://reproducible-builds.org/reports/2026-07/), [June](https://reproducible-builds.org/reports/2026-06/) reports |

**Language ecosystems.** A 2025 ICSE study (4,000 packages per ecosystem) found Cargo and npm 100% reproducible out of the box because their packers hard-code archive metadata, PyPI 12.2%, Maven 2.1% and RubyGems 0%; setting `SOURCE_DATE_EPOCH` or small patches lifted PyPI to 98%, Maven to 92.6% and RubyGems to 99.9% ([Nesbitt, Feb 2026](https://nesbitt.io/2026/02/24/reproducible-builds-in-language-package-managers.html)). "Out of the box" here means the package archive, not compiled code: Rust's `build.rs` scripts, procedural macros and C dependencies still bring nondeterminism. Registries have mostly bet on *provenance* instead (Sigstore attestations, PyPI's PEP 740, trusted publishing), which records how an artifact was built without letting anyone rebuild it.

**Toolchains.** Go publishes nightly results at go.dev/rebuild; Russ Cox rebuilt Ubuntu's Go 1.21 package on a Mac and the binaries matched bit for bit ([Go blog](https://go.dev/blog/rebuild)). Cargo `trim-paths` remains unstable. Fixes keep landing in places like OpenJDK's Javadoc output (JDK-8385738, June 2026).

**Rebuilding at scale.** Google's OSS Rebuild (July 2025) rebuilds PyPI, npm and crates.io packages and attaches SLSA Build Level 3 provenance, comparing normalized artifacts rather than bytes ([Google](https://blog.google/security/introducing-oss-rebuild-open-source/)). A 2026 paper, "No Snake Oil", measured how far that is from bitwise: of 12,180 PyPI releases, only 19.1% of OSS Rebuild's rebuilds were byte-identical, though its `daleq4py` tool established equivalence for 78.9% ([report, July 2026](https://reproducible-builds.org/reports/2026-07/)).

**Research directions (2026).** Attestable build chains that verify a build from observed file accesses without rebuilding; consumer-side reproduction to check SBOMs (the inventory that [[Vulnerability Databases and VEX|vulnerability matching and VEX]] depend on); aligning released packages with their version-control commits (VCAligner) ([June](https://reproducible-builds.org/reports/2026-06/), [July](https://reproducible-builds.org/reports/2026-07/) reports).

## ***Trade-offs & Open Problems***
---
*Reproducibility proves a binary matches its source, nothing more. It costs toolchain discipline and some convenience, and its biggest gaps are the source itself, the compiler at the bottom, and ecosystems that never control the build.*

| Choice | Gain | Cost |
|---|---|---|
| Fixed timestamps | Identical output | "Built on" dates become source dates; tools that use mtimes for staleness need care |
| Path remapping | Location-independent output | Debuggers need source-path substitution rules to find files |
| Pinned, recorded toolchains | Anyone can recreate the environment | Storage and upkeep of old tool versions; security updates change hashes |
| Bitwise comparison | Strongest, simplest check | Fails on harmless differences (compression, signatures) |
| Semantic comparison (OSS Rebuild) | Works on today's registries | Normalizers must be trusted not to hide real changes |
| Provenance attestations | Cheap, no rebuild | Trusts the build service; a compromised builder signs a bad artifact honestly |

Open problems:

- **Reproducible from what?** The xz backdoor sat in a release tarball that differed from Git. Rebuilding the tarball reproduces the backdoor; only building from version control, or reproducibly generating the tarball from it, exposes it ([Malka](https://luj.fr/blog/how-nixos-could-have-detected-xz.html)).
- **The source can be the attack.** A reproducible build of malicious source is reproducibly malicious. Reproducibility moves trust onto code review; it does not replace it.
- **Bottom of the stack.** Full-source bootstrap covers x86 Linux only, and Guix still trusts a 25 MiB Guile binary, the kernel and the hardware. Thompson already pointed out the same trick works in microcode.
- **Counting rebuilders.** "Reproduced by N parties" means little if one operator runs several rebuilders; kpcyrd asked in June 2026 how to report that honestly ([rb-general](https://lists.reproducible-builds.org/pipermail/rb-general/2026-June/004121.html)).
- **Signed artifacts.** macOS and Windows binaries carry signatures that cannot be reproduced; Go's verifier checks the content and ignores the signature, which works but needs a per-format verifier ([Go blog](https://go.dev/blog/rebuild)).
- **Build-time code.** `build.rs`, procedural macros, npm `preinstall` scripts and setuptools hooks run arbitrary code during builds. The last 2% of PyPI packages that stay unreproducible after patches are the ones running arbitrary build hooks ([Nesbitt](https://nesbitt.io/2026/02/24/reproducible-builds-in-language-package-managers.html)).
- **Compiler regressions.** A new optimization that iterates an unordered container silently breaks every downstream user's reproducibility. Reverse-iteration builds and variation testing catch some, not all.

## ***Resources***
---
*Primary specifications and papers first, then the tooling and the best practitioner write-ups.*

**Specifications and project docs**
- Reproducible Builds, "Definitions". <https://reproducible-builds.org/docs/definition/>
- Lamb and Luo, "SOURCE_DATE_EPOCH specification" (rev. 1.0, 2015; rev. 1.1, 2017). <https://reproducible-builds.org/specs/source-date-epoch>
- Reproducible Builds, "Build path". <https://reproducible-builds.org/docs/build-path/>
- Reproducible Builds, "History". <https://reproducible-builds.org/docs/history/>
- Monthly reports, June and July 2026. <https://reproducible-builds.org/reports/2026-06/>, <https://reproducible-builds.org/reports/2026-07/>
- Bazel, "Hermeticity". <https://bazel.build/basics/hermeticity>

**Trust and bootstrapping**
- Ken Thompson, "Reflections on Trusting Trust", CACM 27(8), 1984. <https://www.cl.cam.ac.uk/teaching/2223/R209/Reflections-Trusting-Trust.pdf>
- Russ Cox, "Running the 'Reflections on Trusting Trust' Compiler" (Oct 2023): the real `nih.a`. <https://research.swtch.com/nih>
- David A. Wheeler, "Fully Countering Trusting Trust through Diverse Double-Compiling" (dissertation, 2009). <https://arxiv.org/abs/1004.5534>; overview at <https://dwheeler.com/trusting-trust>
- Guix, "The Full-Source Bootstrap: Building from source all the way down" (2023). <https://guix.gnu.org/blog/2023/the-full-source-bootstrap-building-from-source-all-the-way-down/>

**Toolchains**
- Russ Cox, "Perfectly Reproducible, Verified Go Toolchains" (Aug 2023). <https://go.dev/blog/rebuild>
- Fangrui Song (MaskRay), "DWARF in reproducible builds" (Aug 2022). <https://maskray.me/blog/2022-08-14-dwarf-in-reproducible-builds>
- Mandeep Singh Grang, "Uncovering non-determinism in LLVM - The Next Steps", llvm-dev (Jul 2017). <https://lists.llvm.org/pipermail/llvm-dev/2017-July/115025.html>
- Cargo unstable features: `trim-paths`. <https://doc.rust-lang.org/cargo/reference/unstable.html>
- `diffoscope(1)`. <https://man.archlinux.org/man/diffoscope.1>

**State of practice**
- Andrew Nesbitt, "Reproducible builds in language package managers" (Feb 2026). <https://nesbitt.io/2026/02/24/reproducible-builds-in-language-package-managers.html>
- It's FOSS, Debian makes reproducible builds mandatory for Forky (May 2026). <https://itsfoss.com/news/debian-makes-reproducible-builds-mandatory.md>
- kpcyrd, debian-repro-status 0.4.0 and `debian:sid` at 100% (Jun 2026). <https://lists.reproducible-builds.org/pipermail/rb-general/2026-June/004121.html>
- Google, "Introducing OSS Rebuild" (Jul 2025). <https://blog.google/security/introducing-oss-rebuild-open-source/>
- Julien Malka, "How NixOS could have detected the XZ supply-chain attack" (2024, report 2025). <https://luj.fr/blog/how-nixos-could-have-detected-xz.html>

## ***Related Notes***
---
*Reproducibility sits between the build system, the cache, the debugger's metadata and the question of whether a compiler can be trusted at all.*

- [[Build Systems]] — Hermeticity and constructive traces: the build-system side of determinism.
- [[Persistent Compiler Caches]] — Deterministic outputs are what make cache keys stable and remote hits possible.
- [[C++ Modules]] — BMIs must be deterministic before they can ever be shared or cached.
- [[Linking and LTO]] — Build IDs, archive ordering and LTO partitions, where link steps leak or keep determinism.
- [[Debug Information and DWARF]] — Planned: the formats whose paths `-ffile-prefix-map` rewrites.
- [[Verified Compilers]] — CakeML's bootstrap inside a proof assistant, a different answer to trusting the compiler.
- [[Compiler Testing and Fuzzing]] — Differential testing across compilers, the same "diverse implementations" idea as DDC.
- [[Vulnerability Reachability Analysis]] — The other supply-chain question: whether shipped code can reach a known-vulnerable dependency function.
- [[Vulnerability Databases and VEX]] — Advisory data and "not affected" statements, which only mean something if they are tied to the artifact actually shipped.
- [[Floating-Point Semantics]] — Reproducible *program results*, a neighbouring problem with different causes.
- [[Incremental Computation]] — Early cutoff depends on unchanged inputs producing unchanged outputs.
- [[LLVM]] — Reverse-iteration builds and ordered containers for deterministic codegen.
- [[Compiler Pipeline]] — Where in the pipeline each kind of leak enters.
- [[Boot Process]] — Measured boot records hashes of each stage; reproducible builds let anyone predict those hashes.
- [[Deterministic and Batch-Invariant Kernels]] — Determinism of GPU kernel results, the run-time cousin of build determinism.
- [[Determinism in ML Compilers]] — ML compilers that emit the same code but give batch-dependent numbers.
- [[Relational Verification and Hyperproperties]] — Reproducibility as a statement about two runs, next to determinism, secrecy and timing.
