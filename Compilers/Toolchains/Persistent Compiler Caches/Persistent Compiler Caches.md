---
tags:
  - compilers
  - toolchains
  - caching
  - ccache
  - sccache
  - incremental-compilation
  - content-addressable-storage
  - build-performance
status: complete
sources:
  - https://en.wikipedia.org/wiki/Ccache
  - https://ccache.dev/
  - https://ccache.dev/news.html
  - https://ccache.dev/manual/4.14.3.html
  - https://blog.mozilla.org/ted/2016/11/21/sccache-mozillas-distributed-compiler-cache-now-written-in-rust/
  - https://docs.rs/crate/sccache/0.15.0/source/README.md
  - https://docs.rs/crate/sccache/0.15.0/source/docs/Rust.md
  - https://go.dev/doc/go1.10
  - https://pkg.go.dev/cmd/go/internal/cache
  - https://go.dev/doc/go1.24
  - https://depot.dev/blog/go-remote-cache
  - https://pkg.go.dev/cmd/go/internal/cacheprog
  - https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation-in-detail.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_query_system/dep_graph/dep_node.rs.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_incremental/persist/file_format.rs.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_incremental/persist/fs.rs.html
  - https://doc.rust-lang.org/unstable-book/compiler-flags/cache-proc-macros.html
  - https://docs.rs/crate/salsa/0.26.2/source/tests/persistence.rs
  - https://dcreager.net/languages/rust/salsa/persistence/
  - https://github.com/rust-lang/rust-analyzer/issues/4712
  - https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache
  - https://nextjs.org/blog/next-16-3-turbopack
  - https://discourse.llvm.org/t/rfc-add-an-llvm-cas-library-and-experiment-with-fine-grained-caching-for-builds/59864
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251201/1792078.html
  - https://developer.apple.com/documentation/xcode-release-notes/xcode-26-release-notes
  - https://forums.swift.org/t/pitch-compilation-caching-support-in-swiftpm/88079
  - https://forums.swift.org/t/compile-cache-key-instability-from-non-deterministic-macro-plugin-binaries/86695
  - https://adnanthekhan.com/2024/05/06/the-monsters-in-your-build-cache-github-actions-cache-poisoning/
  - https://www.rapid7.com/db/vulnerabilities/cve-2025-36852/
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Cache Key|The Cache Key]]
    - [[#Two-Level Keys - Hashing What You Cannot See Yet|Two-Level Keys - Hashing What You Cannot See Yet]]
    - [[#Stable Identities Across Processes|Stable Identities Across Processes]]
    - [[#Content-Addressed Storage and the Action Cache|Content-Addressed Storage and the Action Cache]]
    - [[#Toolchain Identity - The Invalidation Everyone Needs|Toolchain Identity - The Invalidation Everyone Needs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Worked Example - ccache Direct Mode|A Worked Example - ccache Direct Mode]]
    - [[#ccache's Three Modes|ccache's Three Modes]]
    - [[#sccache - The Same Idea With Cloud Storage and Rust|sccache - The Same Idea With Cloud Storage and Rust]]
    - [[#Go - A Cache Built Into the Toolchain|Go - A Cache Built Into the Toolchain]]
    - [[#rustc - The On-Disk Incremental Cache|rustc - The On-Disk Incremental Cache]]
    - [[#Persisting a Query Database - salsa and Turbopack|Persisting a Query Database - salsa and Turbopack]]
    - [[#CAS-Based Compiler Caching - LLVM, Clang and Swift|CAS-Based Compiler Caching - LLVM, Clang and Swift]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A persistent compiler cache remembers what a compiler produced last time, on disk or on a server, so the next run (or the next machine) can skip the work. Everything hard about it is in one question: did I capture every input that could change the output?*

- **Two kinds of persistent cache.** *Whole-invocation caches* (ccache, sccache, Go's build cache, Xcode's compilation caching) treat one compiler run as a pure function and store its output under a hash of its inputs. *Internal caches* (rustc's incremental directory, salsa persistence, Turbopack's file-system cache) save the compiler's own memoized query results so a fresh process starts warm. The second kind is [[Incremental Computation]] made to survive a restart.
- **The key is everything.** A cache key must cover the compiler binary, the flags, the relevant environment and the content of every file read. Miss one input and you get a *false hit*: a stale object file that looks fine. ccache's stated default is to give "as few false cache hits as possible" ([ccache manual](https://ccache.dev/manual/4.14.3.html)).
- **Headers and imports are discovered, not declared.** You cannot hash the headers a C file includes before you know which ones it includes. ccache's answer is a two-level lookup through a *manifest*; Go's is an ActionID that maps to an OutputID; LLVM's newer answer is to scan dependencies into a content-addressed store first, so the command line itself becomes a complete key.
- **Internal caches need stable names.** In-memory ids are handed out by counters and shift when code changes. rustc therefore keys its on-disk cache with 128-bit `DefPathHash`es, hashes of an item's path, which survive unrelated edits ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation-in-detail.html)).
- **Toolchain changes wipe the cache.** rustc writes the compiler's git commit hash into every incremental file and silently ignores files from another version ([file_format.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_incremental/persist/file_format.rs.html)); ccache hashes the compiler's mtime and size by default.
- **A shared cache is a supply-chain surface.** Whoever can write the cache can change what trusted builds ship. CVE-2025-36852 (June 2025) describes pull-request contributors poisoning bucket-based remote build caches ([Rapid7](https://www.rapid7.com/db/vulnerabilities/cve-2025-36852/)).
- **As of November 2026,** ccache is at 4.14.3 (8 November 2026) and still does not cache [[C++ Modules|C++20 modules]]; sccache 0.15.0 has partial Clang-only module support; Go's `GOCACHEPROG` (stable since Go 1.24) lets anyone plug in a remote cache; Turbopack's file-system cache became the default for `next build` in Next.js 16.3; Apple shipped CAS-based compilation caching in Xcode 26 and a July 2026 pitch would bring it to SwiftPM.

## ***The Problem***
---
*Most compiles in a developer's life are repeats: the same file, same flags, same compiler, after a branch switch, a clean build or on a CI machine that just booted. Timestamp-based build tools cannot see that, so they redo the work.*

A [[Build Systems|build system]] like Make or Ninja decides what to rebuild by comparing the current tree with the last build *in this directory*. That breaks in exactly the places where developers lose the most time:

| Situation | Why the build system rebuilds | What a persistent cache sees |
|---|---|---|
| `git checkout other-branch`, then back | Timestamps on hundreds of files changed | The same file contents as two hours ago |
| `make clean` or a fresh clone | No previous outputs exist | Outputs for these exact inputs exist in `~/.cache` |
| Ephemeral CI runner | Every job starts with an empty disk | A teammate or the last CI run already compiled this |
| Several worktrees of one repo | Each worktree has its own build directory | Same sources at a different path |
| Restarting a language server or dev server | In-memory memo tables are gone | The last session's query results are on disk |

Apple's release notes put the target plainly: compilation caching helps most "when switching between branches (which ends up re-compiling the same source files again) or when doing clean builds" ([Xcode 26 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-26-release-notes)). The SwiftPM pitch adds multiple git worktrees and clean CI builds as the cases where "timestamp-based incremental builds don't help" ([SwiftPM pitch, July 2026](https://forums.swift.org/t/pitch-compilation-caching-support-in-swiftpm/88079)).

The catch is correctness. A cache that returns an object file for inputs that differ from the ones it was built from produces a binary that does not match its source, and nothing tells you. The classic symptom is a bug that disappears after clearing the cache.

## ***Foundations***
---
*Five ideas explain every design below: what goes into the key, how to key on files you only discover while compiling, how to name things so a later process recognizes them, how to store outputs by content, and when to throw the whole cache away.*

### The Cache Key
*A compile is cacheable only if it is a pure function of things you can hash. The key is the hash of all of them.*

Treat one compiler invocation as a function $f$ from inputs to outputs. A cache stores $f$'s output under a key

$$K = H\big(\,\text{compiler identity} \;\|\; \text{arguments} \;\|\; \text{relevant environment} \;\|\; \text{contents of every input read}\,\big)$$

where $H$ is a cryptographic hash and $\|$ is concatenation.

*In words: if two runs agree on the compiler, the flags, the environment variables that matter and the bytes of every file read, they must produce the same output, so the second run can reuse the first one's result.*

Two failure modes follow directly:

| Mistake | Effect | Example |
|---|---|---|
| **Something in the key that does not affect output** | Needless *misses*; cache hit rate falls | Absolute paths in the key: sccache by default needs "absolute paths to files" to match for a hit ([sccache README](https://docs.rs/crate/sccache/0.15.0/source/README.md)) |
| **Something affects output but is not in the key** | *False hits*; wrong binaries | A procedural macro that reads a file: sccache warns these "may not be cached properly" ([sccache Rust docs](https://docs.rs/crate/sccache/0.15.0/source/docs/Rust.md)) |

The first costs time; the second costs correctness, so tools err toward the first and offer opt-in "sloppiness" to relax it. Go's internal cache documentation gives the most precise definition: an ActionID is "the hash of a complete description of a repeatable computation (command line, environment variables, input file contents, executable contents)" ([cmd/go/internal/cache](https://pkg.go.dev/cmd/go/internal/cache)).

### Two-Level Keys - Hashing What You Cannot See Yet
*The inputs of a C compile include headers that are only known after preprocessing. Two-level keys break that circularity by remembering, per source file, which headers it used last time.*

To key `util.c` you need the contents of every header it includes, transitively. But finding those headers means running the preprocessor, which is a large part of the compile's cost. There are three ways out:

1. **Hash the preprocessed output.** Always correct, but you pay for preprocessing on every hit. This is ccache's *preprocessor mode*.
2. **Remember the last header set.** Hash the source and flags to get a first key $K_1$. Under $K_1$, store a *manifest*: the list of headers last seen and the hash of each. On the next run, re-hash those headers; if they all match, the manifest gives the result key $K_2$. This is ccache's *direct mode*.
3. **Make the compiler report its inputs.** Ask the compiler for its dependency list (`-MD`, `/showIncludes`) on a miss and use it on later lookups (ccache's *depend mode*), or scan dependencies up front into a content-addressed store so that every input is captured before compiling (LLVM's `-fdepscan`).

Option 2 is a lookup function in two steps:

$$K_1 = H(\text{common} \,\|\, \text{source} \,\|\, \text{options}), \qquad \text{manifest}(K_1) = \{(h_1, d_1, K_2^{(1)}), \dots\}$$

$$\text{result} = K_2^{(i)} \text{ for the first entry } i \text{ where } H(\text{current contents of } h_j) = d_j \text{ for every header } h_j$$

*In words: the source file and flags pick a manifest; the manifest lists header sets seen before; if the headers on disk today match one of those sets byte for byte, reuse that set's result.*

The weak spot is a header that *would* be found now but was not before (a new file earlier on the include path). ccache's manual admits that "the direct mode fails to pick up new header files in some rare scenarios" ([ccache manual](https://ccache.dev/manual/4.14.3.html)).

### Stable Identities Across Processes
*An internal cache stores results keyed by things like "the type of function `foo`". In memory, `foo` is a number from a counter; on disk it needs a name that the next process will compute the same way.*

Compilers intern everything: `DefId`, `NodeId`, `Symbol` are small integers assigned in order. rustc's guide warns that IDs "generated from a global, sequential counter" can shift between sessions, and adding code means "there is no guarantee that anything will have the same ID as it had before" ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation-in-detail.html)).

rustc's fix is the `DefPathHash`, "just a 128-bit hash value of the `DefPath`" (the item's path like `my_crate::util::parse`), which stays the same when unrelated code changes. Every dependency node is a `(DepKind, Fingerprint)` pair whose fingerprint "does not depend on anything that is specific to a given compilation session, like an unpredictable interning key (e.g., `NodeId`, `DefId`, `Symbol`) or the numeric value of a pointer", so "a `DepNode` can simply be serialized to disk and loaded in another session" ([dep_node.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_query_system/dep_graph/dep_node.rs.html)). On load, rustc builds a table from every `DefPathHash` in the current crate to its fresh `DefId` and translates.

Values get the same treatment: rustc gives each query result a 128-bit stable hash, and "whenever something is hashed that might change in between compilation sessions (e.g. a `DefId`), we instead hash its stable equivalent" ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation-in-detail.html)). [[Incremental Computation]] explains how these fingerprints drive red-green marking.

### Content-Addressed Storage and the Action Cache
*Store each output under the hash of its bytes, and keep a separate table from "this computation" to "that output". Identical outputs are stored once, and a hit is correct by construction.*

Modern caches split storage in two:

| Table | Maps | Go's names | LLVM CAS RFC's names | Bazel's names |
|---|---|---|---|---|
| **Action cache** | Hash of a computation's inputs → hash of its output | ActionID → OutputID | action cache | Action → ActionResult |
| **Content-addressed store (CAS)** | Hash of bytes → the bytes | OutputID → file on disk | CAS objects (blobs, nodes, trees) | CAS blobs |

Go's cache describes an OutputID as "the hash of an output of a computation" and stores files by it ([cmd/go/internal/cache](https://pkg.go.dev/cmd/go/internal/cache)). The LLVM CAS RFC lists the payoff: "If two objects (or sub-objects) have the same content, then they have the same UUID and are implicitly deduplicated", and because lookups only succeed when inputs match exactly, "there is only a cache hit when it's correct" ([LLVM CAS RFC, Feb 2022](https://discourse.llvm.org/t/rfc-add-an-llvm-cas-library-and-experiment-with-fine-grained-caching-for-builds/59864)). This is the same split Bazel's remote cache uses, covered in [[Build Systems]]; storing CAS blobs in S3 or GCS brings in everything in [[Object Storage]].

### Toolchain Identity - The Invalidation Everyone Needs
*Upgrade the compiler and every cached result may be wrong, both because codegen changed and because the cache's own file format changed. Each tool picks a way to fingerprint the compiler.*

| Tool | How it identifies the compiler | Cost of a mistake |
|---|---|---|
| ccache | By default "the modification time ('mtime') and size of the compiler" go into the hash; `compiler_check` can switch to content or a command's output ([ccache manual](https://ccache.dev/manual/4.14.3.html)) | Two compilers with equal size and mtime would share entries |
| Go | "Executable contents" are part of the ActionID ([cmd/go/internal/cache](https://pkg.go.dev/cmd/go/internal/cache)) | None in principle; costs hashing the toolchain |
| rustc incremental | Header holds the magic `RSIC`, a header version and the compiler's version string, which "encodes the git commit hash of the compiler" ([file_format.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_incremental/persist/file_format.rs.html)) | Files from another version are treated as missing |
| Swift / Clang CAS | The scanner's key covers sources, command line and imported modules, and plugin binaries enter through the scanned include tree ([Swift forums, May 2026](https://forums.swift.org/t/compile-cache-key-instability-from-non-deterministic-macro-plugin-binaries/86695)) | Unstable plugin bytes cause needless misses |

rustc's choice of "exactly the same compiler version" is the conservative extreme: after any `rustup update`, the incremental cache of every project starts cold, and the code calls this header mismatch something that "routinely happen[s] during normal operation" rather than an error.

## ***How We Got Here***
---
*Compiler caches started as wrappers around a C compiler, grew remote storage for CI fleets, moved inside toolchains like Go, and are now moving into compilers themselves as content-addressed stores and persisted query databases.*

```mermaid
timeline
    title Persistent compiler caches
    2002 : ccache released (Andrew Tridgell)
    2010 : Joel Rosdahl takes over ccache
    2016 : sccache rewritten in Rust at Mozilla
    2018 : Go 1.10 build cache
         : rustc on-disk incremental cache (late 2010s)
    2022 : LLVM CAS RFC
    2025 : Go 1.24 GOCACHEPROG
         : Xcode 26 compilation caching
         : Turbopack FS cache default for next dev (16.1)
    2026 : Turbopack FS cache default for next build (16.3)
         : SwiftPM compilation caching pitch
```

| When | What | Why it mattered |
|---|---|---|
| 19 April 2002 | **ccache**, written by Andrew Tridgell (of Samba), first released ([Wikipedia](https://en.wikipedia.org/wiki/Ccache)) | Made "same preprocessed input, same flags, same compiler → same object" a drop-in wrapper for gcc |
| January 2010 | Tridgell announces Joel Rosdahl as ccache's new maintainer ([ccache news](https://ccache.dev/news.html)) | ccache has had a single long-term maintainer since; the current manual's modes and remote storage are his project's work |
| Mid 2010s | **sccache** started in Python by Mike Hommey at Mozilla, adding MSVC support "which ccache lacks" and targeting ephemeral AWS build machines ([Mielczarek, Nov 2016](https://blog.mozilla.org/ted/2016/11/21/sccache-mozillas-distributed-compiler-cache-now-written-in-rust/)) | First widely used *shared* compiler cache for a big CI fleet, and the first on Windows |
| November 2016 | Ted Mielczarek's Rust rewrite of sccache goes to production; configure ran about 40% faster on Linux ([same post](https://blog.mozilla.org/ted/2016/11/21/sccache-mozillas-distributed-compiler-cache-now-written-in-rust/)) | sccache later gained rustc support and many cloud backends |
| February 2018 | **Go 1.10**: `go build` "now maintains a cache of recently built packages" and detects staleness "purely based on the content of source files, specified build flags, and metadata"; "Modification times are no longer consulted" ([Go 1.10 notes](https://go.dev/doc/go1.10)) | A mainstream toolchain with a content-addressed cache built in, plus cached test results |
| Late 2010s | rustc's query system persists its dependency graph and query result cache between sessions ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation-in-detail.html)) | The first widely used *internal* persistent compiler cache |
| February 2022 | Duncan Smith's **LLVM CAS RFC**: a content-addressable store and action cache inside LLVM tools, with `-fdepscan` making the `-cc1` command line a complete cache key; about 23% faster clean Clang builds with a primed cache ([RFC](https://discourse.llvm.org/t/rfc-add-an-llvm-cas-library-and-experiment-with-fine-grained-caching-for-builds/59864)) | Moved caching from wrappers into the compiler, where it can see every input |
| February 2025 | **Go 1.24** makes `GOCACHEPROG` official: the cache "can now be implemented by child processes implementing a JSON protocol" ([Go 1.24 notes](https://go.dev/doc/go1.24)) | Remote and shared caches for Go without forking the toolchain |
| 2025 | **Xcode 26** ships opt-in compilation caching "for Swift and C-family languages" ([release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-26-release-notes)) | CAS-based compiler caching reaches a mass-market IDE |
| 2025 to 2026 | **Turbopack**: file-system cache default for `next dev` in Next.js 16.1 and for `next build` in 16.3 ([Next.js docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache)) | A fine-grained incremental engine persisted wholesale, and used for memory eviction |

## ***How It Works***
---
*A worked ccache lookup first, then each design in order of how much of the compiler it can see: wrapper caches (ccache, sccache), a toolchain cache (Go), internal caches (rustc, salsa, Turbopack) and CAS-based compiler caching (LLVM, Clang, Swift).*

### A Worked Example - ccache Direct Mode
*Two builds of one C file, with one header edit in between, traced through ccache's manifest.*

Set-up: `util.c` includes `util.h` and `<stdio.h>`.

```c
// util.c
#include <stdio.h>
#include "util.h"
int twice(int x) { return 2 * x; }
```

**Build 1 (cold).** `ccache gcc -O2 -c util.c -o util.o`

| Step | What ccache does |
|---|---|
| 1 | Hash the common part: the compiler's mtime and size (default `compiler_check`), the relevant arguments, and the like |
| 2 | Direct-mode key $K_1$ = common ⊕ contents of `util.c` ⊕ options. Look up the manifest under $K_1$: none |
| 3 | Fall back to the preprocessor ("ccache falls back to running the preprocessor"), hash its output into the result key $K_2$. Miss |
| 4 | Run the real compile, store `util.o` under $K_2$ |
| 5 | Write a manifest under $K_1$: `{ /usr/include/stdio.h: d₁, ./util.h: d₂, ... } → K₂` |

**Build 2, after `git checkout` touched every file but changed nothing.** $K_1$ is the same (ccache hashes contents, not timestamps); the manifest's headers re-hash to $d_1, d_2$; result $K_2$ found; `util.o` copied out. No preprocessor, no compiler.

**Build 3, after editing `util.h`.** $K_1$ is the same, but `util.h` now hashes to $d_2' \ne d_2$, so no manifest entry matches. ccache preprocesses, gets a new $K_2'$, misses, compiles, and *adds* a second entry to the manifest. Checking out the old `util.h` again later hits the first entry.

The manifest is exactly the "remember which headers it used last time" idea from [[#Two-Level Keys - Hashing What You Cannot See Yet|Two-Level Keys]].

### ccache's Three Modes
*ccache trades how much work a hit costs against how much it trusts its manifest.*

| Mode | Key built from | Hit costs | Risk |
|---|---|---|---|
| **Preprocessor** | Common info + preprocessor output (`-E`) | One preprocessor run | Lowest: what the compiler sees is what is hashed |
| **Direct** (default) | Common info + source + options, then a manifest of include files and their hashes | Hashing the source and listed headers | A new header shadowing an old one can be missed |
| **Depend** | Direct-mode hash + dependency info from `-MD`/`-MMD` or MSVC `/showIncludes`; "will not use the preprocessor at all" | Like direct, never preprocesses even on a miss | Relies on the compiler's dependency output being complete |

Path handling matters for sharing: `base_dir` makes ccache convert "absolute paths to relative paths" under listed directories before hashing, so two checkouts at different paths can share entries. What ccache refuses to cache is also telling: link steps, several source files in one call, `.incbin` directives (the assembler reads a file ccache cannot see) and, as of the 4.14.3 manual, "standard C++20 modules" ([ccache manual](https://ccache.dev/manual/4.14.3.html)). Modules break the one-file-in, one-object-out model, which [[Build Systems]] discusses under P1689 scanning and [[C++ Modules]] explains in full.

Remote sharing: the 4.14 manual documents file, HTTP and Redis backends plus a CRSH backend that talks to a running storage helper. It marks the built-in HTTP and Redis backends as "deprecated and will be removed in the next non-bug-fix ccache version", with other schemes served by external `ccache-storage-<scheme>` helpers.

### sccache - The Same Idea With Cloud Storage and Rust
*sccache is a ccache-style wrapper built for CI fleets: a local server process, many cloud backends, distributed compilation and support for rustc.*

As of version 0.15.0, sccache handles assembler, C/C++, Rust, CUDA (nvcc and clang) and ROCm HIP, with storage on local disk, S3, R2, Redis, Memcached, Google Cloud Storage, Azure, GitHub Actions, WebDAV, Alibaba OSS and Tencent COS, plus multi-level caching with backfill. It also offers "icecream-style distributed compilation" with authentication and sandboxed compiler execution ([sccache README](https://docs.rs/crate/sccache/0.15.0/source/README.md)).

Rust is where the whole-invocation model strains. Cargo runs `rustc` once per crate, and sccache plugs in with `RUSTC_WRAPPER=sccache`. Its Rust caveats ([sccache Rust docs](https://docs.rs/crate/sccache/0.15.0/source/docs/Rust.md)):

- Only `--emit` values `link`, `metadata` and `dep-info` are supported, and `--crate-name`, `--out-dir` and `--emit` are required.
- "`rustc`'s incremental compilation needs to be disabled." The incremental directory is mutable per-machine state, not a pure output.
- "Crates that invoke the system linker cannot be cached": `bin`, `dylib`, `cdylib` and `proc-macro` crates.
- `env!` values are tracked only on Rust 1.46 and later, and "Procedural macros that read files from the filesystem may not be cached properly."

So for Rust, sccache caches library crates (most of a dependency tree) across machines, while rustc's own incremental cache handles the crate being edited on one machine. The two do not combine.

### Go - A Cache Built Into the Toolchain
*Go's build tool computes the key itself, because it already knows every input of every action, and since Go 1.24 it can hand storage to an external program.*

Because `cmd/go` constructs every compile and link command, it can hash a "complete description" of each action: command line, environment variables, input file contents and executable contents ([cmd/go/internal/cache](https://pkg.go.dev/cmd/go/internal/cache)). Lookup is two-level: ActionID → OutputID (plus size and time), then OutputID → file. The comments warn that finding an OutputID "does not guarantee that the saved file for that output ID is still available", so callers must handle a missing file. Several processes on one machine can share the directory using file locks, but sharing over a network file system is not safe. Trimming keeps recently used entries; the interface suggests "don't trim things used in the last day".

`GOCACHEPROG` replaces the storage layer. The `go` command starts the named program as a long-running child and speaks newline-delimited JSON over stdin and stdout ([Depot, March 2025](https://depot.dev/blog/go-remote-cache); field names from [cmd/go/internal/cacheprog](https://pkg.go.dev/cmd/go/internal/cacheprog)):

```json
{"ID":0,"KnownCommands":["get","put","close"]}
{"ID":1,"Command":"get","ActionID":"<base64>"}
{"ID":1,"OutputID":"<base64>","Size":4096,"Time":"...","DiskPath":"/cache/ab/..."}
```

The first line is the helper announcing its commands. On a `get`, a hit returns the OutputID and a local `DiskPath`; a miss returns `"Miss": true`. A `put` sends the ActionID, OutputID and body; `close` ends the build, and the `go` command waits for the helper to exit, which lets it flush pending remote writes. If the helper answers with `Err`, the `go` command prints it and builds without the cache. The helper decides policy: local disk, S3, a team server.

### rustc - The On-Disk Incremental Cache
*rustc saves its dependency graph, its query result cache and its object files per session, in a directory designed for crash safety and concurrent compiler processes.*

What is saved: at the end of a session "the new graph is serialized out to disk, alongside the query result cache", and both are rewritten in full every time, costing "a few percent of total compilation time" ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation-in-detail.html)). Three kinds of data:

| Data | What it is | Reused when |
|---|---|---|
| **Dependency graph with fingerprints** | Every query node and its 128-bit result hash | Always loaded; drives red-green marking |
| **Query result cache** | Results of queries marked `cache_on_disk` | Their dep node turns green, so they "can be loaded by subsequent sessions" |
| **Work products** | Object and bitcode files per codegen unit | The CGU's dep node is green, so "the corresponding object and bitcode files on disk are still valid" |

Not every query is cached on disk: writes are costly, so "not every tiny piece of information should be actually cached". Before writing the new cache, rustc "will walk all green dep-nodes" and promote their old cached results, so a result that was not needed this session is not lost.

How it is stored safely ([fs.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_incremental/persist/fs.rs.html)):

```mermaid
flowchart TD
    A["Start session"] --> B["Create private dir s-{timestamp}-{random}-working and lock it"]
    B --> C["Take shared lock on newest finalized dir s-{timestamp}-{SVH}"]
    C --> D{"Header magic, format version and rustc version match?"}
    D -- no --> E["Treat as absent: cold build"]
    D -- yes --> F["Load dep graph; mark green/red"]
    F --> G["Hard-link unchanged work products into private dir"]
    E --> H["Compile what is red"]
    G --> H
    H --> I["Write new dep graph and query cache"]
    I --> J["Rename to s-{timestamp}-{SVH} (finalized)"]
    J --> K["Garbage-collect stale and older finalized dirs"]
```

Each session writes only into its own directory, finalized directories are never modified, and readers take a shared lock while a garbage collector needs an exclusive one, so concurrent `rustc` processes on the same crate do not block each other. OS file locks mean a crashed compiler's lock is released automatically, and only directories "older than a few seconds" are collected, to avoid racing a session that is still creating its lock. The scheme needs a file system with "file locking and hard linking".

What it still does not cache: derive proc-macro expansions re-run every time unless you pass the unstable `-Zcache-proc-macros`, which caches them through the incremental system but warns that "the compiler does not currently check whether the proc-macro is actually 'cacheable'" and non-pure macros "can result in stale expansions" ([Unstable Book](https://doc.rust-lang.org/unstable-book/compiler-flags/cache-proc-macros.html)). That is the purity problem from [[#The Cache Key|The Cache Key]], inside the compiler.

### Persisting a Query Database - salsa and Turbopack
*Query-based tools keep their memo tables in memory. Persisting them turns a restart from a cold start into a warm one, and lets a long-running process evict memory to disk.*

**salsa.** salsa was built for a language server and "focuses on *in-memory* persistence and reuse of data"; Astral's ty "would very much like to have salsa query results persist across multiple invocations" ([Creager](https://dcreager.net/languages/rust/salsa/persistence/)). Recent salsa releases have an opt-in `persistence` feature: items are marked with `persist` and the whole database round-trips through serde.

```rust
#[salsa::input(persist)]
struct MyInput { /* ... */ }

#[salsa::tracked(persist)]
fn input_to_tracked(db: &dyn salsa::Database, input: MyInput) -> MyTracked<'_> { /* ... */ }

// save
let s = serde_json::to_string_pretty(&<dyn salsa::Database>::as_serialize(&mut db))?;
// restore into a fresh database
<dyn salsa::Database>::deserialize(&mut db2, &mut serde_json::Deserializer::from_str(&s))?;
```

salsa's test suite checks that after a restore "no structs are recreated and no queries re-execute", that a non-persisted query still keeps its dependency on a persisted input, and that marking a dependency that cannot be saved panics with "must be persistable" ([persistence tests](https://docs.rs/crate/salsa/0.26.2/source/tests/persistence.rs)). Interned and tracked structs are persistable, which is salsa's version of the [[#Stable Identities Across Processes|stable identity]] problem.

rust-analyzer, also built on salsa, still has no persistent cache. Its long-open issue records why: persistence "makes persistence a public API", since on-disk data becomes shared state with the build system and proc-macros, and caches would need validating with a fallback to a cold start ([rust-analyzer #4712](https://github.com/rust-lang/rust-analyzer/issues/4712)). [[Language Servers and IDE Tooling]] covers rust-analyzer's architecture.

**Turbopack.** Turbopack, the Rust bundler in Next.js, saves its incremental task graph and cells under `.next/dev/cache/turbopack` for `next dev` and `.next/cache/turbopack` for `next build` ([Next.js docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache)). Two uses:

- **Warm starts.** "When Turbopack sees the cache at the start of a build, it reads entries from disk before compiling any new changes." Vercel's numbers for `next build` (June 2026): nextjs.org 21 s cold vs 9.2 s cached, vercel.com/home 66 s vs 46 s, vercel.com/geist 30 s vs 5.5 s ([Next.js 16.3 Turbopack](https://nextjs.org/blog/next-16-3-turbopack)).
- **Memory eviction.** With the cache on disk, Turbopack "is able to remove cached results from memory", cutting dev-server memory after compiling 50 routes of the vercel.com dashboard from 21.5 GB to 2 GB in Vercel's measurement. Here a persistent cache is a second tier of memory, not just a restart aid.

A persistent cache only helps if it survives: "Containerized builds start from a clean layer and do not carry `.next/cache` over unless you cache or mount it explicitly." [[Incremental Computation]] explains Turbopack's value cells and aggregation graph.

### CAS-Based Compiler Caching - LLVM, Clang and Swift
*Instead of guessing a compile's inputs from outside, scan them into a content-addressed store first and compile from that store, so the key is complete and outputs are deduplicated.*

The LLVM CAS RFC names the two reasons wrapper caches are fragile: "filesystem inputs are specified by path, which change independently of the input content", and some inputs are discovered implicitly ([RFC](https://discourse.llvm.org/t/rfc-add-an-llvm-cas-library-and-experiment-with-fine-grained-caching-for-builds/59864)). Its design:

```mermaid
flowchart LR
    S["Sources, headers, modules on disk"] --> D["Dependency scan: ingest every input into CAS tree"]
    D --> K["Cache key = hash(canonical command line, CAS tree id)"]
    K --> Q{"Action cache hit?"}
    Q -- yes --> R["Replay outputs from CAS"]
    Q -- no --> C["Compile reading only from CAS tree"]
    C --> W["Store outputs in CAS; record key → output id"]
```

- **Hermetic input view.** The compiler reads from a CAS-backed file system rather than the real one, which "ensures that no input file gets used that was not accounted for as part of the caching key."
- **Prefix maps.** Canonicalizing paths gives "cache hits across worktrees", the problem sccache's `SCCACHE_BASEDIRS` and ccache's `base_dir` attack from outside.
- **Finer grain.** The RFC's experiments also cached raw token streams, TableGen runs and `ld64.lld` link inputs, and stored object files as DAGs of CAS objects so small changes share most bytes.

Apple carried this into its toolchain. Xcode 26 caching "caches the results of compilations that were produced for a set of source file inputs" for Swift and C-family code, behind an "Enable Compilation Caching" build setting ([Xcode 26 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-26-release-notes)). The July 2026 SwiftPM pitch describes the same mechanism for command-line builds: a "content-based cache key derived from its inputs" from dependency scanning, prefix mapping on by default, an LLVM CAS plugin API with an optional gRPC remote cache service, and a fully cached clean debug build of SwiftPM "68% faster" than an empty-cache one on a 12-core machine ([SwiftPM pitch](https://forums.swift.org/t/pitch-compilation-caching-support-in-swiftpm/88079)).

A real-world wrinkle shows how unforgiving complete keys are. In May 2026 a user reported that Swift's per-source key "incorporates the plugin executable's full file content" for macro plugins, so non-reproducible plugin binaries changed thousands of keys even though outputs were about 99.9% identical. Apple's Steven Wu replied that with the linker's `-reproducible` flag the plugin "is not really non-deterministic", flagged code signing as a real problem for distributed caching, and favored hashing plugin *identity* embedded in the plugin itself over a separate sidecar file ([Swift forums](https://forums.swift.org/t/compile-cache-key-instability-from-non-deterministic-macro-plugin-binaries/86695)). Deterministic toolchain outputs are a precondition for good hit rates; see [[Reproducible Builds]].

## ***Where It Is Now***
---
*As of November 2026: wrapper caches are mature and still fighting C++20 modules, Go and Next.js ship persistent caches on by default, and the frontier is CAS-based caching inside compilers plus persisted query databases.*

### Wrapper caches

- **ccache 4.14.3** was released on 8 November 2026, after 4.14 (23 August 2026) and the 4.13 line from March to May 2026 ([ccache news](https://ccache.dev/news.html)). Its manual still says it "does currently not support standard C++20 modules" and is moving remote storage from built-in HTTP and Redis backends to external storage helpers ([manual](https://ccache.dev/manual/4.14.3.html)).
- **sccache 0.15.0** (docs.rs build 23 November 2026) lists partial C++20 named-module support for Clang only; "GCC and MSVC module builds bypass the cache". Its minimum supported Rust is 1.85 ([README](https://docs.rs/crate/sccache/0.15.0/source/README.md)). The Rust limits (no incremental, no linked crate types) are unchanged.

### Toolchain caches

- **Go:** `GOCACHEPROG` has been a supported interface since Go 1.24, and third-party helpers implement S3 and other backends ([Go 1.24 notes](https://go.dev/doc/go1.24); [Depot](https://depot.dev/blog/go-remote-cache)).
- **Turbopack:** the file-system cache is on by default for both `next dev` (since 16.1) and `next build` (since 16.3), and memory eviction depends on it ([Next.js docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache), docs updated October 2026).

### Inside compilers

- **rustc:** the on-disk incremental cache is per machine and per toolchain version; `-Zcache-proc-macros` is unstable (tracking issue #151364). The 2026 Rust goals to share one incremental base between `cargo check` and `cargo build` are in [[Incremental Computation]].
- **salsa:** the `persistence` feature exists with tests; ty is the motivating user; rust-analyzer's persistent-cache issue remains open.
- **LLVM CAS:** upstreaming continues; a December 2025 patch adds `UnifiedOnDiskCache`, an on-disk graph database plus key-value database in one directory with a lock file, recovery validation and bounded growth by chaining the two most recent versioned subdirectories ([llvm-commits, Dec 2025](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251201/1792078.html)). Whether it has merged was not confirmed for this note.
- **Swift:** Xcode 26 compilation caching is opt-in; the SwiftPM pitch (July 2026) awaits formal review.

### Security

The build-cache-as-attack-surface lesson landed in 2024 and 2025. Adnan Khan's GitHub Actions research showed that cache keys are "computed on the client and are not validated by the server", so code running in a default-branch workflow can plant entries that privileged workflows restore, and "Cache poisoning is unique in that it is very hard to detect for someone consuming an artifact" ([Khan, May 2024](https://adnanthekhan.com/2024/05/06/the-monsters-in-your-build-cache-github-actions-cache-poisoning/)). CVE-2025-36852 (CVSS 4.0 score 9.4) generalizes it to "remote cache extensions for common build systems utilizing bucket-based remote cache": anyone with pull-request privileges can win the "first-to-cache wins" race and poison trusted builds, bypassing "encryption, access controls, and checksum validation" ([Rapid7](https://www.rapid7.com/db/vulnerabilities/cve-2025-36852/)). The SwiftPM pitch likewise warns that anyone who can modify the cache can tamper with outputs.

## ***Trade-offs & Open Problems***
---
*Every design picks a point between catching every input and getting hits, between coarse and fine granularity, and between private and shared caches. Sharing buys the most speed and the most risk.*

```mermaid
quadrantChart
    title Granularity vs sharing scope (rough placement)
    x-axis One process or machine --> Team or CI fleet
    y-axis Whole compile --> Per query or object
    quadrant-1 Fine and shared
    quadrant-2 Fine and private
    quadrant-3 Coarse and private
    quadrant-4 Coarse and shared
    rustc incremental: [0.15, 0.8]
    salsa persistence: [0.2, 0.9]
    Turbopack FS cache: [0.35, 0.85]
    ccache local: [0.3, 0.2]
    Go build cache: [0.5, 0.3]
    sccache: [0.85, 0.2]
    Xcode CAS caching: [0.7, 0.55]
    Bazel remote cache: [0.95, 0.15]
```

*The empty top-right corner is the open problem: fine-grained internal caches that are safe to share across machines.*

| Tension | One side | Other side |
|---|---|---|
| **Key completeness vs hit rate** | Hash everything (paths, plugin bytes, compiler binary) and never return a wrong result | Normalize paths and identities for more hits, at the risk of missing a real input |
| **Cost of the key** | Preprocess or scan every time (always correct) | Trust a manifest (fast, with known blind spots) |
| **Granularity** | Whole compiles: simple, shareable, coarse (one header edit invalidates every includer) | Per-query results: fine reuse, but tied to compiler internals and versions |
| **Internal vs external** | Wrappers work with any compiler but see only the command line | In-compiler caches see every input but need stable ids and version handling |
| **Sharing vs trust** | A team or CI cache multiplies hits | Every writer can change what readers ship |

Open problems:

- **Purity is assumed, not checked.** Proc-macros, build scripts and macro plugins can read files or the clock. rustc's `-Zcache-proc-macros` and sccache's proc-macro warning both say so; neither can prove a macro pure.
- **Modules break the one-in, one-out model.** As of November 2026 ccache does not cache C++20 modules and sccache only partly does, for Clang. A module's BMI is both an output and an input to later compiles, which ties caching to the build-graph scanning covered in [[C++ Modules]].
- **Internal caches are not shareable.** rustc's incremental directory, salsa's database and Turbopack's cache are per machine. Sharing them would require deterministic, versioned on-disk formats, and, as rust-analyzer's maintainers noted, that turns the cache format into a public API.
- **Toolchain upgrades are cliffs.** Exact-version keys (rustc's commit hash) mean every upgrade starts cold everywhere at once, the moment CI fleets least want it.
- **Integrity of shared caches.** Practical defenses (separate caches for untrusted pull requests, write access only from trusted branches, signing outputs) are operational advice rather than properties of the cache design; CVE-2025-36852 argues checksums alone do not help because the poisoned artifact is checksummed honestly.
- **Determinism as a prerequisite.** A cache keyed on tool binaries or outputs gets poor hits if compilers, linkers or signers are not reproducible, as the Swift macro-plugin case shows. [[Reproducible Builds]] and caching are two halves of one goal.
- **Eviction and growth.** Go trims old entries, the SwiftPM pitch enforces a size limit by eviction after each build, and LLVM's on-disk cache keeps only two versioned generations. Choosing what to evict without hurting the next branch switch is still heuristic.

## ***Resources***
---
*Primary docs for each cache first, then design discussions and the security write-ups.*

**Wrapper caches**
- [ccache manual 4.14.3](https://ccache.dev/manual/4.14.3.html): direct, preprocessor and depend modes, manifests, `compiler_check`, `base_dir`, remote storage, what cannot be cached.
- [ccache news](https://ccache.dev/news.html) and [ccache.dev](https://ccache.dev/): release history through 4.14.3 (November 2026).
- [Ccache on Wikipedia](https://en.wikipedia.org/wiki/Ccache): original author and first release date.
- [sccache README (0.15.0)](https://docs.rs/crate/sccache/0.15.0/source/README.md) and [sccache Rust docs](https://docs.rs/crate/sccache/0.15.0/source/docs/Rust.md): backends, distributed compilation, Rust caveats.
- [sccache, Mozilla's distributed compiler cache, now written in Rust](https://blog.mozilla.org/ted/2016/11/21/sccache-mozillas-distributed-compiler-cache-now-written-in-rust/): Ted Mielczarek, November 2016.

**Toolchain caches**
- [Go 1.10 release notes](https://go.dev/doc/go1.10): the build and test caches arrive.
- [cmd/go/internal/cache](https://pkg.go.dev/cmd/go/internal/cache): ActionID, OutputID, trimming and sharing rules.
- [cmd/go/internal/cacheprog](https://pkg.go.dev/cmd/go/internal/cacheprog): the `Request` and `Response` structs of the helper protocol.
- [Go 1.24 release notes](https://go.dev/doc/go1.24) and [Go 1.24 remote caching explained](https://depot.dev/blog/go-remote-cache): `GOCACHEPROG` and its JSON protocol (Chris Goller, Depot, March 2025).

**Internal caches**
- [Incremental compilation in detail](https://rustc-dev-guide.rust-lang.org/queries/incremental-compilation-in-detail.html): rustc dev guide; persistence, stable hashing, `DefPathHash`, work products.
- rustc source: [dep_node.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_query_system/dep_graph/dep_node.rs.html), [file_format.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_incremental/persist/file_format.rs.html), [fs.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_incremental/persist/fs.rs.html).
- [`cache-proc-macros`](https://doc.rust-lang.org/unstable-book/compiler-flags/cache-proc-macros.html): Rust Unstable Book.
- [salsa persistence tests](https://docs.rs/crate/salsa/0.26.2/source/tests/persistence.rs) and [Creager on salsa persistence](https://dcreager.net/languages/rust/salsa/persistence/).
- [rust-analyzer #4712: Persistent caches](https://github.com/rust-lang/rust-analyzer/issues/4712): why an IDE cache on disk is hard.
- [Turbopack FileSystem Caching](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache) and [Turbopack in Next.js 16.3](https://nextjs.org/blog/next-16-3-turbopack): Andrew Imm, Vercel, June 2026.

**CAS-based caching**
- [RFC: Add an LLVM CAS library](https://discourse.llvm.org/t/rfc-add-an-llvm-cas-library-and-experiment-with-fine-grained-caching-for-builds/59864): Duncan Smith, February 2022.
- [UnifiedOnDiskCache and OnDiskCAS patch](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251201/1792078.html): llvm-commits, December 2025.
- [Xcode 26 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-26-release-notes): compilation caching.
- [Pitch: Compilation Caching Support in SwiftPM](https://forums.swift.org/t/pitch-compilation-caching-support-in-swiftpm/88079): Owen Voorhees, July 2026.
- [Compile-cache key instability from non-deterministic macro plugin binaries](https://forums.swift.org/t/compile-cache-key-instability-from-non-deterministic-macro-plugin-binaries/86695): Swift forums, May 2026.

**Security**
- [The Monsters in Your Build Cache](https://adnanthekhan.com/2024/05/06/the-monsters-in-your-build-cache-github-actions-cache-poisoning/): Adnan Khan, May 2024.
- [CVE-2025-36852](https://www.rapid7.com/db/vulnerabilities/cve-2025-36852/): remote build cache poisoning, June 2025.

## ***Related Notes***
---
*Where the same ideas show up at other layers of the toolchain and the vault.*

- [[Build Systems]] — The layer above: content-hashed actions, Bazel's remote cache and remote execution, hermeticity.
- [[Incremental Computation]] — The in-memory algorithms (red-green, salsa, Turbopack) whose state these caches persist.
- [[Incremental Datalog and Differential Dataflow]] — Fine-grained reuse for analyses, the next candidates for persisted state.
- [[Language Servers and IDE Tooling]] — rust-analyzer and salsa, and why IDE caches mostly live in memory.
- [[Linking and LTO]] — The step wrapper caches cannot cache, and why linking became the bottleneck.
- [[Compiler Pipeline]] — Where preprocessing, codegen units and object files sit in a compile.
- [[Tiering Policies and Warm-up]] — The runtime cousin: JITs persisting profiles and code across runs.
- [[AOT Caches and Training Runs]] — Leyden's AOT cache, ReadyToRun and shipped profiles: persistent caches for JIT runtimes.
- [[Reproducible Builds]] — Deterministic outputs, the precondition for stable keys and good hit rates.
- [[C++ Modules]] — BMIs, dependency scanning and flag matching: the reasons ccache cannot cache modules yet.
- [[Object Storage]] — S3-style stores that back sccache, Go helpers and Bazel remote caches.
- [[Determinism in ML Compilers]] — Persisted autotuning results as a way to make compiled models reproducible.
