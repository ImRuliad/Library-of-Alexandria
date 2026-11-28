---
tags:
  - compilers
  - toolchains
  - cpp
  - cpp-modules
  - build-systems
  - bmi
  - dependency-scanning
status: complete
sources:
  - https://LLVM.org/devmtg/2012-11/Gregor-Modules.pdf
  - https://open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0986r0.html
  - https://open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2412r0.pdf
  - https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2465r3.pdf
  - https://isocpp.org/files/papers/P1689R5.html
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/p2898r1.pdf
  - https://isocpp.org/files/papers/P3034R1.html
  - https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2656r4.html
  - https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html
  - https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://gcc.gnu.org/pipermail/gcc/2025-December/247240.html
  - https://cmake.org/cmake/help/v4.2/_sources/manual/cmake-cxxmodules.7.rst.txt
  - https://cmake.org/cmake/help/v4.4/_sources/release/4.4.rst.txt
  - https://cmake.org/cmake/help/v4.4/_sources/prop_tgt/CXX_MODULE_STD.rst.txt
  - https://learn.microsoft.com/cpp/build/compare-inclusion-methods
  - https://devblogs.microsoft.com/cppblog/open-sourcing-ifc-sdk-for-cpp-modules/
  - https://devblogs.microsoft.com/cppblog/c-language-updates-in-msvc-build-tools-v14-50/
  - https://devblogs.microsoft.com/cppblog/msvc-build-tools-preview-updates-november-2026/
  - https://holyblackcat.github.io/blog/2026/03/09/compiling-modules.html
  - https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html
  - https://mropert.github.io/2026/04/13/modules_in_2026
  - https://wrocpp.github.io/posts/modules-2026/
  - https://www.arewemodulesyet.org/
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2019/p1103r3.pdf
  - https://kitware.com/import-cmake-the-experiment-is-over
  - https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Module Units - The Vocabulary|Module Units - The Vocabulary]]
    - [[#Three Ways to Get Declarations Into a File|Three Ways to Get Declarations Into a File]]
    - [[#The BMI - A Compiler-Private Cache File|The BMI - A Compiler-Private Cache File]]
    - [[#Attachment, Macros and the ODR|Attachment, Macros and the ODR]]
    - [[#The Cost Model|The Cost Model]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Worked Example on Three Compilers|A Worked Example on Three Compilers]]
    - [[#One-Phase and Two-Phase Compilation|One-Phase and Two-Phase Compilation]]
    - [[#Scanning Before Compiling - P1689|Scanning Before Compiling - P1689]]
    - [[#Header Units - Why Build Systems Avoid Them|Header Units - Why Build Systems Avoid Them]]
    - [[#import std - The Standard Library as Source|import std - The Standard Library as Source]]
    - [[#The Permissions Debate - Who May Import What|The Permissions Debate - Who May Import What]]
    - [[#What Modules Change in the Generated Code|What Modules Change in the Generated Code]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*C++20 modules replace "paste this header's text into every file" with "compile this interface once and let other files load the result". The language part was settled in 2019; the hard part has been everything around the compiler: build systems, package managers, IDEs and caches.*

- **What changes.** `export module math;` declares a module; `import math;` loads its compiled interface instead of re-parsing text. Macros do not leak out of a named module and import order does not matter.
- **The compiled interface (BMI) is compiler-private.** Clang writes `.pcm`, GCC `.gcm`, MSVC `.ifc`. A BMI only works with the same compiler version and matching language flags, so libraries ship module *sources*, and every project builds its own BMIs ([Clang docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html); [holyblackcat, 2026](https://holyblackcat.github.io/blog/2026/03/09/compiling-modules.html)).
- **Compiles now have an order.** A file that imports `math` cannot start until `math`'s BMI exists, and the build file does not say which source provides `math`. So build tools first *scan* every source and record what it provides and requires in the P1689 JSON format, then schedule ([P1689R5](https://isocpp.org/files/papers/P1689R5.html)). [[Build Systems]] covers the scheduling side.
- **Speed is real but uneven.** Stroustrup measured "hello world" at 0.87 s with `#include <iostream>` and 0.08 s with `import std` on MSVC ([P2412R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2412r0.pdf)); Chuanqi Xu reports 25 to 45% faster builds converting a million-line codebase ([Xu, 2025](https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html)). With optimization on, imported code is processed again for inlining, so gains shrink.
- **Header units are the half-finished part.** `import <vector>;` is in the standard but leaks macros into the importer, so a dependency scanner must emulate the import to know what follows ([P2898R1](https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/p2898r1.pdf)). CMake does not support them.
- **As of November 2026,** named modules work in Clang, GCC and MSVC; Clang 22 made reduced BMIs the default; GCC 16.1 (April 2026) still calls modules experimental behind `-fmodules` but added `--compile-std-module`; CMake builds named modules since 3.28 and with clang-cl since 4.4, but `import std` remains behind an experimental gate; arewemodulesyet.org counts 239 of 2,614 popular projects as module-ready.

## ***The Problem***
---
*`#include` is textual copy-paste, so every file re-parses every header it pulls in, and every header can be changed by whatever macros came before it. Both costs grow with the size of the program, and C++ templates make headers huge.*

The preprocessor's model is simple: `#include <vector>` inserts the file's text. That has three consequences.

| Problem | What happens | Example |
|---|---|---|
| **Repeated work** | Each translation unit re-lexes, re-parses and re-checks every header it includes. | Doug Gregor's 2012 slides measure a C++ "hello world" at 81 units of source against 1,161,033 units of headers ([Gregor, 2012](https://LLVM.org/devmtg/2012-11/Gregor-Modules.pdf)). |
| **Fragility** | A header's meaning depends on macros defined before it. | `#define FILE` in user code can break `<stdio.h>`; Gregor's slides show `import` "ignores preprocessor state within the source file". |
| **No boundary** | Everything in a header is visible to the includer, including helpers and macros. | MSVC's docs note named modules expose `std::vector` but not internal helpers like `_Sort_unchecked` or macros ([Microsoft Learn](https://learn.microsoft.com/cpp/build/compare-inclusion-methods)). |

Workarounds already existed. Precompiled headers (PCH) snapshot one big header per project, and include guards stop double inclusion within one file. But PCH is one per translation unit, project-specific and large: Microsoft's docs give a rough sense of scale, "a 250 MB PCH file might be represented by an 80 MB header unit file, which might be represented by a 25 MB module".

Bjarne Stroustrup's 2021 measurements on MSVC show what is at stake (average of four runs on an Intel i7 laptop) ([P2412R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2412r0.pdf)):

| Program | `#include` needed headers | Header units | `import std` | `#include` all std headers |
|---|---|---|---|---|
| "Hello world" (`<iostream>`) | 0.87 s | 0.32 s | 0.08 s | 3.43 s |
| "Mix" (9 headers) | 2.20 s | 0.77 s | 0.44 s | 3.53 s |

Importing the *entire* standard library is about ten times faster than including just `<iostream>`. That is the promise of modules.

## ***Foundations***
---
*Five ideas carry the rest of the note: the kinds of module unit, the three ways to bring in declarations, the BMI, what a module owns, and why the cost model changes from a product to a sum.*

### Module Units - The Vocabulary
*A named module is a set of source files ("units") with exactly one primary interface; the others either extend the interface or implement it.*

| Unit | Declaration | Role |
|---|---|---|
| Primary module interface unit | `export module math;` | Exactly one per module; what importers see ([Clang docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html)) |
| Interface partition | `export module math:trig;` | Splits a large interface; the primary re-exports it with `export import :trig;` |
| Internal partition | `module math:detail;` | Shared helpers for the module's own units; cannot be re-exported |
| Implementation unit | `module math;` | Function bodies; implicitly imports the primary interface; cannot itself be imported |
| Global module fragment | `module;` ... before the module line | Where old-style `#include`s go; that code belongs to the *global module*, not to `math` |
| Private module fragment | `module :private;` | Lets a single-file module hide its implementation |

```mermaid
flowchart LR
    P1["math:trig<br/>interface partition"] -->|export import| PMI["math<br/>primary interface"]
    P2["math:detail<br/>internal partition"] -->|import| PMI
    P2 -->|import| IMPL["module math;<br/>implementation unit"]
    PMI -->|implicit import| IMPL
    PMI -->|"import math;"| U1["app.cpp"]
    PMI -->|"import math;"| U2["tests.cpp"]
```

Clang expects interface units to end in `.cppm` (also `.ccm`, `.cxxm`); MSVC uses `.ixx` and needs `/interface` for other names; GCC accepts any extension under `-fmodules` ([holyblackcat, 2026](https://holyblackcat.github.io/blog/2026/03/09/compiling-modules.html)).

### Three Ways to Get Declarations Into a File
*Named modules are clean but require code changes; header units are a bridge that keeps macros; `#include` is what everything still supports.*

| | `#include "h.hpp"` | `import "h.hpp";` (header unit) | `import mylib;` (named module) |
|---|---|---|---|
| Compiled once? | No, every TU | Yes, into a BMI | Yes, into a BMI |
| Exports macros? | Yes | Yes | No |
| Affected by importer's macros? | Yes | No, only by flags used to build it | No |
| Order-sensitive? | Yes | Less | No |
| Source changes needed? | None | The header must be "importable" | Write a module interface |
| Build tool support (late 2026) | Universal | Rare; CMake: "not supported" | All three compilers; CMake with Ninja and VS generators |

The standard also allows a compiler to quietly translate an `#include` of an importable header into an `import`, which is what GCC 16 does for the standard library once its header unit is built ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)).

### The BMI - A Compiler-Private Cache File
*A Built Module Interface is the serialized result of compiling a module interface: the compiler's AST, types and templates written to disk so later compiles can load them instead of parsing.*

Clang defines a BMI as "the precompiled result of an importable module unit" ([Clang docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html)). Three facts follow from it being an internal data structure dumped to disk:

- **One format per compiler.** `.pcm` (Clang), `.gcm` in `./gcm.cache` (GCC), `.ifc` (MSVC). Clang's format "has no specification to speak of and is versioned by commit hash" ([Xu, 2025](https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html)). Microsoft published an IFC specification and open-sourced its IFC SDK in October 2023 ([MS C++ blog](https://devblogs.microsoft.com/cppblog/open-sourcing-ifc-sdk-for-cpp-modules/)), but no other compiler reads it.
- **Flags must match.** In Clang, options "related to the language dialect" must be consistent between the BMI and its users; `-std=c++20` versus `-std=c++23` is rejected, while `-O` and `-g` may differ. A `-DNDEBUG` mismatch is "not currently rejected", which is a silent-bug risk ([Clang docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html)).
- **Full vs reduced.** A full BMI holds everything needed to also emit the module's object file. A *reduced* BMI drops what importers do not need, so it changes less often and triggers fewer rebuilds. Clang 22 made reduced BMIs the default ([Clang 22 notes](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html)).

A BMI is, in effect, a persistent cache of the compiler's front-end state, the same idea [[Persistent Compiler Caches]] and [[Incremental Computation]] study, except that the language standard makes it part of the build graph.

### Attachment, Macros and the ODR
*Names declared in a named module belong to that module, which turns some old One Definition Rule mistakes into compile errors and creates a new ABI question for libraries.*

- **Attachment.** A declaration in the module purview (after `export module m;`) is *attached* to module `m`, while code in the global module fragment belongs to the global module. Declaring and defining the same entity in two different modules is undefined behaviour; Clang offers `-Wdecls-in-multiple-modules`, off by default ([Xu, 2025](https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html)).
- **`extern "C++"`** attaches declarations to the global module instead, so a library can be built as a module while keeping the same symbols as its `#include` version. Mathieu Ropert uses this to ship one library that serves both kinds of user ([Ropert, 2026](https://mropert.github.io/2026/04/13/modules_in_2026)).
- **No macros out.** Named modules never export macros. So `import std;` does not give you `assert`, `errno`, `offsetof` or feature-test macros; you still `#include <cassert>` or `<version>` ([P2465R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2465r3.pdf)).
- **No macros in module names.** P3034R1 forbids macro expansion in a module declaration, because otherwise "determining which source file defines a given named module requires preprocessing" ([P3034R1](https://isocpp.org/files/papers/P3034R1.html)). A Clang implementation was opened in April 2024 ([PR #90574](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240429/574206.html)) and GCC tracks it as a C++26 change ([GCC bug 114461](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=114461)).

### The Cost Model
*Headers make total front-end work roughly headers times files; modules make it roughly headers plus files.*

Let $m$ be the number of translation units and $n$ the amount of header code each one needs, with parse cost $c_p$ per unit of header and load cost $c_\ell \ll c_p$ per unit of BMI:

$$
T_{\text{include}} \approx m \cdot n \cdot c_p
\qquad\qquad
T_{\text{modules}} \approx n \cdot c_p + m \cdot n \cdot c_\ell
$$

*In words:* with headers, every file pays to parse everything it includes. With modules, the interface is parsed once and each file pays only the much cheaper cost of loading it. Gregor's 2012 slides phrase this as "M x N" becoming "M + N", and Clang's docs as $O(n \cdot m)$ becoming $O(n + m)$ ([Clang docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html)).

Two caveats are built into the formula. Loading is not free (lazy deserialization keeps $c_\ell$ small but nonzero). And the model only counts the front end: with optimization on, function bodies that importers may inline are still processed in every importer, so "this depends greatly on the optimization level".

## ***How We Got Here***
---
*Modules took about fifteen years from Clang experiment to usable build support. The language design converged in 2019; the decade since has been spent on scanning formats, build tools and the standard library module.*

```mermaid
timeline
    title C++ modules, from experiment to everyday use
    2012 : Clang modules for C and Objective-C (module maps, @import) presented by Doug Gregor
    2018 : Modules TS vs Google's Atom proposal (P0947), compared in P0986
    2019 : Merging Modules (P1103) puts modules in the C++20 draft
    2021 : Stroustrup's P2412 measures import std
    2022 : P2465 adds std and std.compat to C++23 ; P1689R5 fixes the scan format
    2023 : CMake 3.28 ships named modules ; Microsoft open-sources the IFC SDK
    2024 : P3034 bans macros in module names ; CMake 3.30 adds experimental import std ; Ecosystem IS withdrawn
    2025 : GCC 15 ships the std module
    2026 : Clang 22 defaults to reduced BMIs ; GCC 16 adds --compile-std-module ; CMake 4.4 adds clang-cl
```

| Year | Event | Why it mattered | Source |
|---|---|---|---|
| 2012 | Doug Gregor (Apple) presents Clang modules: module maps describe which headers form a module; the compiler builds and caches the module file in a separate instance | Proved the speedup on real headers without changing them; "headers remain the truth" | [Gregor, 2012](https://LLVM.org/devmtg/2012-11/Gregor-Modules.pdf) |
| 2018 | The Modules TS (Microsoft-led) and Richard Smith's Atom proposal disagree over legacy headers, macros and partitions | Atom's "semantic import" of headers became header units; its preamble rule (module line and imports at the top) is what makes scanning feasible | [P0986R0](https://open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0986r0.html) |
| 2019 | The two designs merge (P1103) into C++20 | The language part is done; tools are not | [P1103R3](https://open-std.org/JTC1/SC22/WG21/docs/papers/2019/p1103r3.pdf) |
| 2019 to 2022 | Kitware's Ben Boeckel and Brad King define P1689, a JSON format for scan results | Gives every compiler and build tool one interchange format | [P1689R5](https://isocpp.org/files/papers/P1689R5.html) |
| 2022 | P2465 (Lavavej, Dos Reis, Stroustrup, Wakely) adds `import std;` and `import std.compat;` to C++23 | The one module every program could use on day one; the paper admitted implementation experience was "Not yet" | [P2465R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2465r3.pdf) |
| October 2023 | CMake 3.28 makes named modules non-experimental (Ninja and VS generators) | First mainstream build tool support; see [[Build Systems]] | [Kitware](https://kitware.com/import-cmake-the-experiment-is-over) |
| 2023 | Daniel Ruoso (Bloomberg), P2898: importable headers force the scanner to emulate the import | Explains why header units stalled | [P2898R1](https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/p2898r1.pdf) |
| December 2024 | The C++ Ecosystem International Standard (P2656), meant to standardize tool interop, is withdrawn from WG21 and continued externally | No ISO-level spec for module metadata or BMI distribution | [P2656R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2656r4.html) |

## ***How It Works***
---
*A module build has three new steps compared with a header build: scan every source for what it provides and needs, compile interfaces to BMIs in dependency order, and tell each compile where its BMIs are. Every compiler does each step differently.*

### A Worked Example on Three Compilers
*The same two-file program needs different flags on each compiler, which is exactly why nobody writes module builds by hand.*

```cpp
// a.cppm
export module A;
export int answer() { return 42; }

// 1.cpp
import A;
int main() { return answer(); }
```

Commands from [holyblackcat (March 2026)](https://holyblackcat.github.io/blog/2026/03/09/compiling-modules.html):

```bash
# Clang: one command writes both a.o and the BMI a.pcm
clang++ a.cppm -std=c++20 -fmodules-reduced-bmi -c -o a.o -fmodule-output=a.pcm
# every importer must be told where each BMI is, including indirect ones
clang++ 1.cpp -std=c++20 -fmodule-file=A=a.pcm -c

# GCC: BMIs go to ./gcm.cache automatically; a module mapper overrides paths
g++ a.cppm -fmodules -std=c++20 -c
g++ 1.cpp  -fmodules -std=c++20 -c

# MSVC: /TP because it does not know .cppm; /reference NAME=PATH for imports
cl /nologo /EHsc a.cppm /TP /std:c++20 /interface /c
cl /nologo /EHsc 1.cpp /std:c++20 /c
```

| | Clang | GCC | MSVC |
|---|---|---|---|
| BMI file | `.pcm` | `.gcm` (GCC calls it a CMI) | `.ifc` |
| How importers find BMIs | `-fmodule-file=NAME=PATH` per module, recursively, or `-fprebuilt-module-path` | Default `gcm.cache/`, or a module mapper listing every module | `/reference NAME=PATH`, `/ifcMap`, and always the current directory |
| Scanner emitting P1689 | `clang-scan-deps -format=p1689` ([LLVM, 2023](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20230206/460286.html)) | `-fdeps-format=p1689r5` ([GCC patches, 2023](https://inbox.sourceware.org/gcc/20230616194856.GA24524@farprobe/T/)) | `/scanDependencies` |

### One-Phase and Two-Phase Compilation
*An interface unit produces two outputs, a BMI for importers and an object file for the linker; compilers can make them in one command or two.*

- **One-phase** (`-fmodule-output` in Clang, the default in GCC and MSVC): one compile writes both. Simple, but importers must wait for the whole compile, code generation included.
- **Two-phase** (Clang `--precompile` to get the `.pcm`, then compile the `.pcm` to `.o`): importers can start as soon as the front end finishes, which shortens the critical path. Clang 22's release notes warn that the new reduced-BMI default "may introduce regressions if your build system supports two-phase compilation model but haven't support reduced BMI" ([Clang 22 notes](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html)).

The choice matters because modules convert a flat, embarrassingly parallel set of compiles into a graph with a depth. A deep chain of modules, each waiting on the last, can make a clean build *slower* than headers on a machine with many cores; Xu notes reported slowdowns "due to reduced parallelism" ([Xu, 2025](https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html)).

### Scanning Before Compiling - P1689
*The build tool learns the import graph by running a fast, preprocessor-only pass of the compiler over every source; the output is P1689 JSON.*

The collation and Ninja `dyndep` flow is drawn in [[Build Systems]]. The format itself has more fields than the minimal example there ([P1689R5](https://isocpp.org/files/papers/P1689R5.html)):

| Field | On | Meaning |
|---|---|---|
| `logical-name` | provides, requires | The module name, used to match a requirer to a provider |
| `compiled-module-path` | both | Where the BMI is or will be, if known |
| `source-path` | both | The source file; needed for header units |
| `unique-on-source-path` | both | Identify by path, not name (true for header units) |
| `is-interface` | provides | Whether this unit contributes to the interface (added in R5) |
| `lookup-method` | requires | `by-name`, `include-angle` or `include-quote`: how the source asked for it |

Scanning is the price of modules: Xu estimates it at "roughly one preprocessing pass" per file, and his team wrote a grep-like scanner that skips preprocessing entirely ([Xu, 2025](https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html)). P3034's ban on macros in module names exists to make such shortcuts legal.

### Header Units - Why Build Systems Avoid Them
*A header unit is a header compiled to a BMI, but because it still exports macros, it can change what the importing file's preprocessor sees next. That breaks the clean scan-then-build split.*

Named modules cannot change the importer's preprocessor state, so each file can be scanned alone. Header units can. Ruoso's P2898 lays out the consequence: "Importable headers 'leak' preprocessor state into the importing translation unit," so the scanner must know the full list of importable headers and the flags each was built with, and "the dependency scanning process has to perform a complete emulation of the import process" ([P2898R1](https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/p2898r1.pdf)). Changing that list invalidates every scan in the project.

Identity is the other problem. The same header can be reached as `<x.h>`, `"x.h"` or through a different include path; P1689 handles this by keying header units on `source-path` and noting that "only one header is actually being scanned here, but is consumed by multiple names".

Support today is patchy: Clang calls header units "experimental" and cannot compile one to an object file ([Clang docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html)); CMake says "Header units are not supported" ([cmake-cxxmodules](https://cmake.org/cmake/help/v4.2/_sources/manual/cmake-cxxmodules.7.rst.txt)); MSVC supports them and fixed "various issues preventing Unreal Engine 5 from building with header units" in v14.50 ([MS C++ blog, Sep 2025](https://devblogs.microsoft.com/cppblog/c-language-updates-in-msvc-build-tools-v14-50/)).

### import std - The Standard Library as Source
*There is no prebuilt `std` BMI you can rely on, because a BMI must match your exact compiler and flags; the standard library ships the module's source and your build compiles it.*

`std` exports everything in namespace `std` from the importable C++ headers plus `::operator new`; `std.compat` adds the global C names such as `::fopen` ([P2465R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2465r3.pdf)). Each toolchain tells the build where the source is ([holyblackcat, 2026](https://holyblackcat.github.io/blog/2026/03/09/compiling-modules.html)):

```bash
# GCC: a JSON manifest names std.cc and std.compat.cc
g++ -print-file-name=libstdc++.modules.json
# or, GCC 16+, build everything up front for a quick experiment:
g++ -fmodules -std=c++23 --compile-std-module -c

# Clang (libc++ or libstdc++): find the manifest, compile std to std.pcm
clang++ -print-library-module-manifest-path
clang++ -std=c++23 -xc++-module -Wno-reserved-module-identifier "$MODULE_STD_SRC" -c
clang++ -std=c++23 1.cpp -fmodule-file=std=std.pcm

# MSVC: std.ixx sits in the modules folder next to the STL headers
cl /nologo /EHsc /std:c++latest "$MODULE_STD_DIR/std.ixx" /c
```

This is why `import std` depends so heavily on build tools. CMake has had the `CXX_MODULE_STD` property since 3.30, but it is still "meaningful only when experimental support for `import std;` has been enabled" through the `CMAKE_EXPERIMENTAL_CXX_IMPORT_STD` gate ([CMake 4.4 docs](https://cmake.org/cmake/help/v4.4/_sources/prop_tgt/CXX_MODULE_STD.rst.txt)). Supported pairs are Clang 18.1.2+ with libc++ or libstdc++, MSVC 14.36+, and GCC 15+ ([cmake-cxxmodules](https://cmake.org/cmake/help/v4.2/_sources/manual/cmake-cxxmodules.7.rst.txt)).

### The Permissions Debate - Who May Import What
*Dependency data says which file provides module `b`; it does not say whether this file is allowed to import it. That second question needs a model of libraries and targets that the compiler does not have.*

In December 2025 a proposal on the GCC list asked GCC to emit module dependencies as Make variables, so plain Makefiles could build modules. Ben Boeckel, author of P1689 and of CMake's module support, objected that this supplies dependency information but not permission information: "Just because a module exists does not mean it is allowed to be imported by any given rule" ([gcc list, 23 Dec 2025](https://gcc.gnu.org/pipermail/gcc/2025-December/247240.html)).

His examples:

- **Layering.** If `libb` links against `liba`, then `liba`'s sources must not `import b`. Only a build model that knows `libb` depends on `liba` can reject that; the compiler cannot.
- **Name collisions.** Two test executables can each define `module testing;`. That is fine as separate programs but ambiguous in one global "who provides `testing`" table.

The same gap shows up elsewhere: CMake's Visual Studio generators "do not diagnose use of modules from `PRIVATE` sources in `PUBLIC` module sources" ([cmake-cxxmodules](https://cmake.org/cmake/help/v4.2/_sources/manual/cmake-cxxmodules.7.rst.txt)). With headers, include paths quietly enforced visibility; with modules, the build system must.

### What Modules Change in the Generated Code
*Modules mostly save front-end time, but they also emit each non-inline function once, which shrinks object files.*

- **Non-inline bodies are emitted once,** in the module's object file, not in every importer. In Xu's example the object file dropped from 164K to 144K, and the project's total `.so` size by 12%, partly from smaller debug info ([Xu, 2025](https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html)).
- **Templates are still instantiated in the importer,** but from already-parsed definitions. Xu measured template instantiation time falling from 54,859 µs to 2,596 µs (over 20 times) in a microbenchmark. Instantiation-per-importer is the same model [[Monomorphization]] describes; modules make it cheaper, not shared.
- **Optimization re-processes imported code.** For inlining and other interprocedural work, imported function bodies are deserialized and optimized again in each importer, so gains at `-O2` are smaller than at `-O0` ([Clang docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html)). Xu's wishlist includes storing optimized [[LLVM]] IR in the BMI to avoid repeating that work, which overlaps with what [[Linking and LTO|LTO]] does at link time.
- **Non-cascading changes.** Because a reduced BMI hashes only the exposed interface, editing a function body in an implementation unit need not rebuild importers. This is [[Incremental Computation|early cutoff]] at the module level.

## ***Where It Is Now***
---
*As of November 2026: named modules work on all three big compilers and in CMake; `import std` works but is still gated in CMake; header units, IDE support and library adoption lag far behind.*

| Component | Status (Nov 2026) | Source |
|---|---|---|
| **Clang 22** | Named modules supported; reduced BMI default since 22.x; header units experimental; known issues include `#include` after `import` (#61465) and ODR false positives (#78850) | [Clang docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html), [Clang 22 notes](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html) |
| **GCC 16.1** (30 April 2026) | "C++20 modules support is still experimental and must be enabled by -fmodules"; new `--compile-std-module` builds the `<bits/stdc++.h>` header unit plus `std` and `std.compat`; default dialect moved to `gnu++20`; many bugs fixed by Nathaniel Shead | [GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html) |
| **MSVC 14.5x** (VS 2026) | Named modules, header units and `import std`; the November 2026 preview still lists over a dozen module fixes (ICEs, missing inline-variable exports, partition emission bugs) | [MS C++ blog, 13 Nov 2026](https://devblogs.microsoft.com/cppblog/msvc-build-tools-preview-updates-november-2026/) |
| **CMake 4.4** (July 2026) | Named modules with clang-cl (not VS generators); new `CXX_SCAN_FOR_MODULES` file-set property; module providers may be consumed by targets with different compile features; `import std` still behind `CMAKE_EXPERIMENTAL_CXX_IMPORT_STD`; no header units | [CMake 4.4 notes](https://cmake.org/cmake/help/v4.4/_sources/release/4.4.rst.txt), [CXX_MODULE_STD](https://cmake.org/cmake/help/v4.4/_sources/prop_tgt/CXX_MODULE_STD.rst.txt) |
| **Caches** | ccache 4.14.3 does not cache C++20 modules; sccache 0.15.0 has partial Clang-only support | [[Persistent Compiler Caches]] |
| **IDEs** | VS 2026 IntelliSense still labels modules "experimental"; Ropert wraps imports in `#if defined(__INTELLISENSE__)` as a workaround; clangd support is experimental (see [[Language Servers and IDE Tooling]]) | [Ropert, Apr 2026](https://mropert.github.io/2026/04/13/modules_in_2026) |
| **Libraries** | arewemodulesyet.org: "239 of 2,614 projects complete", with a tongue-in-cheek projected completion of 14 April 2084. Ropert: Boost offers modules "for a few select libraries" and {fmt} is the notable exception | [arewemodulesyet.org](https://www.arewemodulesyet.org/), [Ropert, Apr 2026](https://mropert.github.io/2026/04/13/modules_in_2026) |

Field reports in 2026:

- **Wins on heavy headers.** Ropert saw VulkanHpp's "agonizing 9 seconds" of include time drop to milliseconds with `import` on MSVC ([Ropert, Apr 2026](https://mropert.github.io/2026/04/13/modules_in_2026)).
- **Losses on GCC with reflection.** The Wrocław C++ group's June 2026 survey (AI-written, human-reviewed) cites Vittorio Romeo's March 2026 benchmark where including GCC 16's `<meta>` took 181 ms but importing it took 397 ms, with PCH at 74 ms, and attributes the gap to GCC's current BMI implementation ([wrocpp, 2026](https://wrocpp.github.io/posts/modules-2026/)).
- **The same survey's September update** reports Boost 1.92 shipping modules for six libraries and {fmt} 12.2.0 building a module via `FMT_MODULE`, and notes that single-file `import std;` without build-system help works only on GCC 16 with `--compile-std-module`. Treat these as secondary reports.

## ***Trade-offs & Open Problems***
---
*Modules trade a flat, forgiving build for a faster but ordered and stricter one. The unsolved problems are almost all about distribution and tooling rather than the language.*

| Trade-off | Gain | Cost |
|---|---|---|
| Parse once, load many | Large front-end savings, 10% to 50% in most public reports, more at `-O0` | Scan step on every build; BMIs on the critical path |
| Ordered compiles | Correct dependency tracking, non-cascading rebuilds | Less parallelism; deep chains can make clean builds slower |
| No macro leakage | Order-independent, robust imports | Config-by-macro libraries need restructuring; `assert` etc. still need headers |
| Compiler-private BMIs | Each compiler can optimize its format freely | No prebuilt binary distribution; every consumer rebuilds every BMI |
| Strong ownership | Some ODR violations become errors | Migration exposes old duplicate definitions; checks have false positives |

Open problems:

- **BMI portability.** Xu lists standardizing the BMI format as a top TODO; Microsoft's IFC spec is the only public candidate ([Xu, 2025](https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html); [MS C++ blog](https://devblogs.microsoft.com/cppblog/open-sourcing-ifc-sdk-for-cpp-modules/)). With the Ecosystem IS withdrawn, there is no standards body actively specifying how packages describe their modules ([P2656R4](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2656r4.html)).
- **Mixing `#include` and `import`.** Ropert finds that standard headers must come before `import std` and the library import last; Clang tracks "headers after import" as a known issue. Xu proposes a `[[headers_wrapper]]`-style attribute so a module can stand in for a header without duplicate declarations.
- **"Viral, all-or-nothing" adoption.** One dependency that uses `import std` forces changes down the chain, and a library that supports both `#include` and `import` has two code paths to test ([Ropert, 2026](https://mropert.github.io/2026/04/13/modules_in_2026)). Libraries wait for users and users wait for libraries.
- **Header units.** Specified since C++20, implemented by MSVC, experimental in Clang, unsupported in CMake. P2898's dynamic-discovery idea (a metadata file next to each importable header) has not been standardized.
- **Visibility and layering.** As the permissions debate shows, the build system must now enforce which targets may import which modules, and P1689 has no field for it.
- **Caching and remote execution.** A BMI is both output and input and must match flags exactly, which is why ccache still declines modules. CAS-based approaches that scan inputs first ([[Persistent Compiler Caches]]) fit modules better.
- **Silent mismatches.** Clang does not reject a BMI built with different `-D` macros, so a `-DNDEBUG` mismatch between a library's BMI and its users goes unnoticed.

## ***Resources***
---
*Primary sources first, then the clearest practitioner write-ups.*

**Standards papers**
- Smith and Jones, "Comparison of Modules Proposals" (P0986R0, 2018). <https://open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0986r0.html>
- "Merging Modules" (P1103R3, 2019). <https://open-std.org/JTC1/SC22/WG21/docs/papers/2019/p1103r3.pdf>
- Boeckel and King, "Format for communicating C++ module dependency information" (P1689R5, 2022). <https://isocpp.org/files/papers/P1689R5.html>
- Stroustrup, "Minimal module support for the standard library" (P2412R0, 2021). <https://open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2412r0.pdf>
- Lavavej, Dos Reis, Stroustrup, Wakely, "Standard Library Modules std and std.compat" (P2465R3, 2022). <https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2465r3.pdf>
- Ruoso, "Build System Requirements for Importable Headers" (P2898R1, 2023). <https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/p2898r1.pdf>
- "Module Declarations Shouldn't be Macros" (P3034R1). <https://isocpp.org/files/papers/P3034R1.html>
- "WITHDRAWN: C++ Ecosystem International Standard" (P2656R4, 2024). <https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2656r4.html>

**Compiler and build-tool documentation**
- Clang, "Standard C++ Modules". <https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/LLVM/clang/html/StandardCPlusPlusModules.html>
- Clang 22.1 release notes. <https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html>
- GCC 16 release series changes. <https://gcc.gnu.org/gcc-16/changes.html>
- CMake `cmake-cxxmodules(7)`, 4.4 release notes and `CXX_MODULE_STD`. <https://cmake.org/cmake/help/v4.2/_sources/manual/cmake-cxxmodules.7.rst.txt>, <https://cmake.org/cmake/help/v4.4/_sources/release/4.4.rst.txt>
- Microsoft Learn, "Compare header units, modules, and precompiled headers". <https://learn.microsoft.com/cpp/build/compare-inclusion-methods>
- Microsoft C++ Team Blog, "Open sourcing IFC SDK for C++ Modules" (Oct 2023). <https://devblogs.microsoft.com/cppblog/open-sourcing-ifc-sdk-for-cpp-modules/>

**History and talks**
- Doug Gregor, "Modules" (LLVM Developers' Meeting, Nov 2012). <https://LLVM.org/devmtg/2012-11/Gregor-Modules.pdf>
- Ben Boeckel on module permissions, gcc mailing list (Dec 2025). <https://gcc.gnu.org/pipermail/gcc/2025-December/247240.html>

**Practitioner write-ups**
- holyblackcat, "The compilation procedure for C++20 modules" (Mar 2026): exact commands on all three compilers. <https://holyblackcat.github.io/blog/2026/03/09/compiling-modules.html>
- Chuanqi Xu, "C++20 Modules: Practical Insights, Status and TODOs" (Aug 2025): a Clang modules maintainer's migration numbers. <https://chuanqixu9.github.io/c++/2025/08/14/C++20-Modules.en.html>
- Mathieu Ropert, "Can we finally use C++ Modules in 2026?" (Apr 2026). <https://mropert.github.io/2026/04/13/modules_in_2026>
- Are We Modules Yet? <https://www.arewemodulesyet.org/>

## ***Related Notes***
---
*Where modules meet the build, the cache, the editor and the back end.*

- [[Build Systems]] — P1689 scanning, collation and Ninja `dyndep`: how a build tool schedules ordered compiles.
- [[Persistent Compiler Caches]] — Why ccache still cannot cache modules and how CAS-based caching fits them better.
- [[Incremental Computation]] — Reduced BMIs give module-level early cutoff, the same idea as red-green query caching.
- [[Language Servers and IDE Tooling]] — clangd and IntelliSense, the slowest part of the ecosystem to adopt modules.
- [[Monomorphization]] — Templates are still instantiated per importer; modules make that cheaper but not shared.
- [[Linking and LTO]] — Cross-module inlining still happens per importer or at link time.
- [[LLVM]] — Home of Clang, `clang-scan-deps` and the `.pcm` format.
- [[Lexing and Parsing]] — The front-end work modules avoid repeating, and the preprocessor they sidestep.
- [[Compiler Pipeline]] — The per-file pipeline that a BMI short-circuits after semantic analysis.
- [[Reproducible Builds]] — Planned: deterministic outputs, which BMIs need if they are ever to be shared or cached.
