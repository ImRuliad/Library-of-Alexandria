---
tags:
  - compilers
  - security
  - memory-safety
  - cpp
  - libcxx
  - libstdcxx
  - msvc-stl
  - hardening
  - contracts
  - bounds-checking
  - cpp26
status: complete
sources:
  - https://libcxx.llvm.org/Hardening.html
  - https://releases.llvm.org/18.1.0/projects/libcxx/docs/Hardening.html
  - https://discourse.llvm.org/t/rfc-hardening-in-libc/73925/11
  - https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html
  - https://research.google/pubs/practical-security-in-production-hardening-c-standard-library-at-massive-scale/
  - https://isocpp.org/blog/2025/12/hardening-the-cpp-standard-library-at-massive-scale-dionne-rebert-shavrick
  - https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2025/p3471r4.html
  - https://herbsutter.com/2025/02/
  - https://herbsutter.com/2026/03/29/c26-is-done-trip-report-march-2026-iso-c-standards-meeting-london-croydon-uk/
  - https://train-it.eu/blog/cpp26-contracts-the-ballot-result/
  - https://herecomesthemoon.net/2026/11/cpp26-failed-the-national-bodies/
  - https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/
  - https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_macros.html
  - https://devblogs.microsoft.com/cppblog/whats-new-for-cpp-developers-in-visual-studio-2022-17-14/
  - https://wrocpp.github.io/toolset/hardened-stdlib/
  - https://sandordargo.com/blog/2026/05/13/cpp26-library-hardening
  - https://cppstories.com/2026/hardening-experiments
  - https://clang.llvm.org/docs/SafeBuffers.html
  - https://rocm.docs.amd.com/projects/llvm-project/en/docs-10.1.0/LLVM/clang/html/BoundsSafety.html
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Narrow Contracts and Why They Are UB|Narrow Contracts and Why They Are UB]]
    - [[#What a Hardened Check Covers|What a Hardened Check Covers]]
    - [[#Checks That Need State the Library Does Not Have|Checks That Need State the Library Does Not Have]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Check Itself|The Check Itself]]
    - [[#What the Optimizer Does With It - Measured|What the Optimizer Does With It - Measured]]
    - [[#libc++ - Modes, Categories and Semantics|libc++ - Modes, Categories and Semantics]]
    - [[#Bounded Iterators and the ABI Line|Bounded Iterators and the ABI Line]]
    - [[#libstdc++ and the MSVC STL|libstdc++ and the MSVC STL]]
    - [[#C++26 - Hardened Preconditions as Contract Violations|C++26 - Hardened Preconditions as Contract Violations]]
    - [[#Rolling It Out - Google's Recipe|Rolling It Out - Google's Recipe]]
    - [[#The C Side and the Warnings Side|The C Side and the Warnings Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A hardened standard library turns the most-exploited undefined behavior in C++ (out-of-bounds `operator[]`, `front()` on an empty container, `*` on an empty `optional`) into a cheap check that stops the program. It works because the compiler deletes most of the checks it inserts, and it is the one piece of C++ memory safety that already runs in production at very large scale.*

- **What it is.** The library adds a precondition check to bounded operations such as `vector::operator[]`, `span::subspan` and `optional::operator*`. On failure the program traps or calls a handler instead of reading or writing out of bounds.
- **Three implementations.** libc++ has four modes (`none`, `fast`, `extensive`, `debug`), selected with `_LIBCPP_HARDENING_MODE`; `fast` is the one its docs recommend for production ([libc++ docs](https://libcxx.llvm.org/Hardening.html)). libstdc++ has `_GLIBCXX_ASSERTIONS`, on by default only in unoptimized builds and turned on by GCC's `-fhardened` ([libstdc++ manual](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_macros.html)). The MSVC STL has `_MSVC_STL_HARDENING`, off by default, since Visual Studio 2022 17.14 ([Microsoft, May 2025](https://devblogs.microsoft.com/cppblog/whats-new-for-cpp-developers-in-visual-studio-2022-17-14/)).
- **Cost in practice.** Google turned on hardened libc++ across its server fleet at an average **0.30%** cost, found over 1,000 bugs and cut its baseline production segfault rate by **30%** ([Google, Nov 2024](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html)).
- **Cost in the worst case.** On this machine a loop bounded by a caller's `n` instead of `v.size()` kept its check in the loop body, lost vectorization and ran **1.8x slower**; the same loop written over `span(v).first(n)` checked once and ran at full speed (see [[#What the Optimizer Does With It - Measured|the measurement]]).
- **Standardized in C++26.** P3471R4 makes those preconditions "hardened preconditions" whose violation in a hardened implementation is a contract violation, the first user of C++26 contracts ([P3471R4](https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2025/p3471r4.html)). Whether to be hardened is still implementation-defined.
- **As of November 2026:** all three libraries ship it, Google and Apple run it in production, and C++26 itself is on its second approval ballot after the first failed in October 2026 over contracts, the mechanism hardening is specified in terms of ([Pusz, Oct 2026](https://train-it.eu/blog/cpp26-contracts-the-ballot-result/); [Sutter, Nov 2026](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/)).

## ***The Problem***
---
*C++'s standard containers know their own size and still let you index past it, because the standard says doing so is undefined behavior rather than an error. That one design decision makes the safest-looking C++ code a source of exploitable memory bugs.*

`std::vector` stores its size. `std::optional` stores whether it holds a value. Yet `v[i]` with `i >= v.size()` and `*opt` on an empty optional are both [[Undefined Behavior and Compiler Semantics|undefined behavior]]: the standard places a *precondition* on the caller and promises nothing if it is broken. The checked alternatives (`v.at(i)`, `opt.value()`) exist, but they throw exceptions, many codebases build without exceptions, and the unchecked spelling is the short, idiomatic one.

The cost of that choice is measurable. Google's security team counts spatial bugs (reading or writing outside an object's bounds) at about **40%** of in-the-wild memory-safety exploits over the past decade, from Project Zero data ([Google, 2024](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html)). Alex Gaynor's 2019 essay "Modern C++ Won't Save Us", which the libc++ authors cite as motivation, showed that the vocabulary types C++ programmers are told to prefer, like `std::optional` and `std::span`, produce UB under ordinary use ([Dionne et al., ACM Queue 2025](https://isocpp.org/blog/2025/12/hardening-the-cpp-standard-library-at-massive-scale-dionne-rebert-shavrick)).

Rewriting hundreds of millions of lines in a memory-safe language is not an option this decade. The question hardening answers is narrower: **can the library itself check the preconditions that matter most, cheaply enough to leave on in production, without changing a line of user code?**

## ***Foundations***
---
*Three ideas carry the whole design: a precondition is a contract the caller can break, a check only needs state the library already has, and anything that needs more state costs an ABI break.*

### Narrow Contracts and Why They Are UB

A function has a **wide contract** if it is defined for every input (`v.at(i)` is: it throws for a bad `i`), and a **narrow contract** if some inputs are the caller's fault (`v[i]` is: bad `i` is UB). Narrow contracts exist for speed. Because a violation is UB, the library may skip the check and the optimizer may assume the precondition holds, which lets it, for example, drop a later null or range test that the precondition implies (see [[Undefined Behavior and Compiler Semantics]]).

Hardening keeps the narrow contract in the standard but changes what the implementation does when it is broken: instead of "anything", the program stops. The libc++ RFC put the goal as modes that "turn certain undefined behavior cases into guaranteed program termination" ([LLVM Discourse, 2023](https://discourse.llvm.org/t/rfc-hardening-in-libc/73925/11)).

### What a Hardened Check Covers

| Bug class | Example | Covered by hardening? |
|---|---|---|
| Out-of-bounds element access | `v[v.size()]`, `s.front()` on empty `string`, `sp.subspan(10)` on a 4-element span | **Yes**, in every mode and in C++26 |
| Empty `optional` / wrong `expected` alternative | `*opt` when empty, `e.error()` when it holds a value | **Yes** |
| Invalid input range | `vector(first, last)` with `last` before `first` | libc++ `fast` and up ("valid-input-range") |
| Null pointer passed where non-null required | `string_view(nullptr)` | libc++ `extensive` and up ("non-null") |
| Overlapping ranges, wrong allocator, bad deallocation | `copy` into an overlapping range | libc++ `extensive` and up |
| Strict weak ordering broken by a comparator | `sort` with `<=` | libc++ `debug` only ("semantic-requirement") |
| Use-after-free, dangling iterators | iterator kept across `push_back` | **No**, that is temporal safety: see [[Hardened Allocators and Type Isolation]] and [[Sanitizers]] |

Hardening is about **spatial** safety and a few cheap logic checks. It does not make C++ memory-safe; it removes the most common way of being unsafe.

### Checks That Need State the Library Does Not Have

`v[i]` is easy: the vector holds its own begin and end. A raw iterator is harder. A `vector<int>::iterator` is usually just an `int*`, so `*it` cannot know whether `it` is past the end. Checking it requires a **bounded iterator** that carries the container's begin and end alongside the pointer. That makes the iterator three pointers wide, which changes its size and its ABI: code compiled with and without bounded iterators can no longer pass iterators to each other ([[Calling Conventions and ABIs]]).

This splits hardening into two tiers that recur in every library:

1. **ABI-neutral checks** that only use data the object already stores. These can be turned on per translation unit by a macro.
2. **ABI-changing checks** that need wider objects (bounded iterators, `unique_ptr<T[]>` that remembers its length). These need the whole platform, including the prebuilt library, to agree, so only a vendor can turn them on.

## ***How We Got Here***
---
*Debug-only checked containers are old. What is new since 2022 is the claim that the checks can stay on in production, the deployments that proved it, and a standard that names them.*

```mermaid
timeline
    title Hardened C++ standard libraries
    2019 : Gaynor - Modern C++ Won't Save Us
    2022 : Hardened libc++ deployed in Chrome
    2023 : libc++ RFC names modes fast, extensive, debug
    2024 : LLVM 18 ships libc++ hardening modes : Google turns on hardened libc++ fleet-wide at 0.30%
    2025 : C++26 adopts contracts and library hardening (Feb) : MSVC STL hardening in VS 2022 17.14 (May) : ACM Queue deployment paper
    2026 : C++26 technical work done (Mar) : First DIS ballot fails over contracts (Oct) : Contracts reaffirmed, new ballot (Nov)
```

- **Before 2022: debug modes.** libstdc++ has long had a heavyweight debug mode (`_GLIBCXX_DEBUG`, which changes container layouts) and a lighter `_GLIBCXX_ASSERTIONS` that only adds precondition checks ([libstdc++ manual](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_macros.html)). MSVC had checked iterators. These were used in testing and rarely shipped.
- **2022: Chrome.** Google deployed hardened libc++ in Chrome in 2022 ([Google, 2024](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html)).
- **2023 to 2024: libc++ formalizes modes.** The libc++ RFC first proposed `unchecked`, `hardened`, `debug-lite` and `debug`; in November 2023 they were renamed `none`, `fast`, `extensive` and `debug` ([Discourse](https://discourse.llvm.org/t/rfc-hardening-in-libc/73925/11)), and LLVM 18 shipped them with the hardening documentation ([LLVM 18.1.0 docs](https://releases.llvm.org/18.1.0/projects/libcxx/docs/Hardening.html)).
- **November 2024: Google's fleet.** Hardened libc++ became the default across Google's server-side production systems at 0.30% average cost ([Google](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html)).
- **February 2025: the standard.** At the Hagenberg meeting, "P2900 Contracts was adopted for C++26" and "P3471 Standard Library Hardening (which is also the first use of contracts) was adopted for C++26" ([Sutter, Feb 2025](https://herbsutter.com/2025/02/)). P3471 is by Konstantin Varlamov and Louis Dionne of Apple, the libc++ maintainers.
- **May 2025: MSVC.** Visual Studio 2022 17.14 added `_MSVC_STL_HARDENING` ([Microsoft](https://devblogs.microsoft.com/cppblog/whats-new-for-cpp-developers-in-visual-studio-2022-17-14/)).
- **Late 2025: the write-up.** Dionne, Rebert, Shavrick and Varlamov published the Google and Apple deployment story in ACM Queue 23(5) ([Google Research](https://research.google/pubs/practical-security-in-production-hardening-c-standard-library-at-massive-scale/)).
- **2026: the ballot fight.** C++26's technical work finished in March 2026 at Croydon (114 for, 12 against, 3 abstaining), with contracts and hardening in ([Sutter, Mar 2026](https://herbsutter.com/2026/03/29/c26-is-done-trip-report-march-2026-iso-c-standards-meeting-london-croydon-uk/)). The ISO draft ballot that closed on 23 October 2026 was disapproved, apparently the first C++ draft ever to fail one, with contracts the likely cause ([Pusz](https://train-it.eu/blog/cpp26-contracts-the-ballot-result/)). In November at Búzios the committee kept contracts, added an always-enforced label (P4451R2), and voted 111 to 9 (8 abstaining) to send C++26 out again ([Sutter, Nov 2026](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/)).

## ***How It Works***
---
*A hardened check is an ordinary compare-and-branch in a header, so the compiler sees it and can delete it whenever it can prove the index is in range. Everything else (modes, semantics, ABI options, the C++26 wording) is about which checks to emit and what happens when one fails.*

### The Check Itself

Conceptually, a hardened `operator[]` looks like this (illustrative, not any library's exact source):

```cpp
reference operator[](size_type n) noexcept {
    HARDENING_ASSERT(n < size(), "vector[] index out of bounds");  // [[unlikely]] failure path
    return begin_[n];
}
```

Because the check is in an inline header function, it is fully visible to the optimizer after inlining. Here is what GCC 13.3 emits on this machine for `int at(const vector<int>& v, size_t i) { return v[i]; }` at `-O2`:

```nasm
; -O2                          ; -O2 -D_GLIBCXX_ASSERTIONS
mov  rax, [rdi]                mov  rdx, [rdi]          ; begin
mov  eax, [rax+rsi*4]          mov  rax, [rdi+8]        ; end
ret                            sub  rax, rdx
                               sar  rax, 2              ; size = (end-begin)/4
                               cmp  rsi, rax
                               jnb  .Lfail              ; i >= size -> fail
                               mov  eax, [rdx+rsi*4]
                               ret
                               ; .Lfail: call std::__glibcxx_assert_fail(...)
```

Four extra instructions on the hot path, one of them a branch the predictor will almost always get right. The failure path is out of line. libstdc++ calls a function that prints the failed condition; libc++'s `fast` and `extensive` modes emit a single trap instruction instead, which keeps code size down and, in the docs' words, "provides no additional details other than the stack trace" ([libc++ docs](https://libcxx.llvm.org/Hardening.html)).

### What the Optimizer Does With It - Measured

The 0.30% fleet average hides a spread. Whether a check costs nothing or a lot depends on whether [[Bounds Check Elimination]] can prove it redundant, and whether its presence blocks [[Vectorization]]. Four loops over a `vector<int>` of 4 Mi elements, GCC 13.3 `-O3` on a 4-vCPU Intel Xeon at 2.30 GHz (this sandbox, best of 5 runs of 20 iterations; times per call, run-to-run noise about ±5%):

| Loop | Unhardened | `_GLIBCXX_ASSERTIONS` | Why |
|---|---|---|---|
| `for (i = 0; i < v.size(); ++i) s += v[i];` | 0.65 ms | 0.64 ms | The loop condition proves `i < size()`, so the check is deleted entirely. The assembly is identical. |
| `for (i = 0; i < n; ++i) s += v[i];` (caller's `n`) | 0.66 ms | **1.20 ms** | Nothing proves `n <= size()`. The check stays in the loop, gives it a second exit, and the vectorizer gives up: the hardened build has no vector adds at all. |
| `for (int x : span(v).first(n)) s += x;` | 0.76 ms | 0.74 ms | `first(n)` checks `n <= size()` **once**; the range-for over the span needs no further checks and vectorizes. |
| `s += v[idx[k]]` (random gather, 16 Ki-entry table) | 1.32 ms | 1.32 ms | The check stays, but a well-predicted compare is free next to a dependent load. |

Rows 1 and 4 are where most real code lives, which is why the fleet number is small. Row 2 is the pathology: the hot loop that gets 1.8x slower is a loop whose trip count comes from somewhere the compiler cannot connect to the container. Row 3 is the fix, and it is a source change, not a compiler one: hoist the bound into a single checked operation and iterate over the result. This is the same idea as loop predication and range-check hoisting in JVMs (see [[Bounds Check Elimination]] and [[Loop Optimizations]]), done by hand.

The benchmark source is small enough to reproduce; it is illustrative, from one machine and one compiler version, and is not a substitute for profiling a real workload.

### libc++ - Modes, Categories and Semantics

libc++ tags every internal assertion with a **category**, and a **mode** is a set of categories ([libc++ docs](https://libcxx.llvm.org/Hardening.html)):

| Category | `fast` | `extensive` | `debug` |
|---|---|---|---|
| valid-element-access | ✅ | ✅ | ✅ |
| valid-input-range | ✅ | ✅ | ✅ |
| non-null | | ✅ | ✅ |
| non-overlapping-ranges | | ✅ | ✅ |
| valid-deallocation | | ✅ | ✅ |
| valid-external-api-call | | ✅ | ✅ |
| compatible-allocator | | ✅ | ✅ |
| argument-within-domain | | ✅ | ✅ |
| pedantic | | ✅ | ✅ |
| uncategorized | | ✅ | ✅ |
| semantic-requirement | | | ✅ |
| internal | | | ✅ |

- **`fast`** holds only the security-critical, low-overhead checks: "We recommend most projects adopt this."
- **`extensive`** adds checks for UB that is not directly exploitable; the docs say to benchmark it first.
- **`debug`** adds expensive heuristic and internal checks and makes no performance promise. It is for testing.

Users choose with `-D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_FAST` (or `_NONE`, `_EXTENSIVE`, `_DEBUG`), set before any header is included to avoid ODR problems. Vendors set the default with the CMake option `LIBCXX_HARDENING_MODE`, which also decides how the prebuilt library itself is compiled. The upstream default is `none`.

What happens on failure is a separate axis, the **assertion semantic**, modelled on C++26 contract semantics and still marked experimental:

| Semantic | Behavior | Default for |
|---|---|---|
| `quick-enforce` | Trap "as fast as possible via a trap instruction" | `fast`, `extensive` |
| `enforce` | Log a message, then terminate | `debug` |
| `observe` | Log and **continue**, which "results in undefined behavior"; meant only for an adoption period | none |
| `ignore` | Evaluate the check and do nothing | none |

`observe` is the migration tool: turn checks on in production, collect the violations, fix them, then switch to `enforce`. The docs note that C++26's wording forbids a conforming hardened implementation from using `ignore`, so a libc++ built that way is not "hardened" in the standard's sense ([libc++ docs](https://libcxx.llvm.org/Hardening.html)).

### Bounded Iterators and the ABI Line

"Enabling hardening has no impact on the ABI," the libc++ docs say, but some checks only exist if the vendor also picks ABI-changing options at build time ([libc++ docs](https://libcxx.llvm.org/Hardening.html)):

| ABI macro | What becomes checkable | Layout cost |
|---|---|---|
| `_LIBCPP_ABI_BOUNDED_ITERATORS` | `span` and `string_view` iterators | Iterators carry bounds |
| `_LIBCPP_ABI_BOUNDED_ITERATORS_IN_STRING` | `basic_string` iterators | Changes the iterators' ABI |
| `_LIBCPP_ABI_BOUNDED_ITERATORS_IN_VECTOR` | `vector` iterators (not `vector<bool>`) | Changes the iterators' ABI |
| `_LIBCPP_ABI_BOUNDED_ITERATORS_IN_STD_ARRAY` | `std::array` iterators | Changes `array`'s size and layout |
| `_LIBCPP_ABI_BOUNDED_UNIQUE_PTR` | `unique_ptr<T[]>::operator[]` | Stores the array length |
| `_LIBCPP_ABI_BOUNDED_ITERATORS_IN_OPTIONAL` | `optional` iterators | |

This is the same trade every bounds-safety scheme makes: checking a pointer needs bounds, and bounds need storage. CHERI puts them in hardware capabilities ([[Hardware Memory Safety]]), `-fbounds-safety` puts them in wide local pointers, and libc++ puts them in iterator objects. A platform vendor that controls its whole software stack (Apple, Chrome's bundled libc++, Google's monorepo) can make that choice; a Linux distribution shipping one shared `libc++.so` to everyone mostly cannot.

### libstdc++ and the MSVC STL

| | libc++ | libstdc++ | MSVC STL |
|---|---|---|---|
| Switch | `_LIBCPP_HARDENING_MODE` (4 modes) | `_GLIBCXX_ASSERTIONS` (on/off); `_GLIBCXX_DEBUG` for full debug mode | `_MSVC_STL_HARDENING=1`; per-type macros such as `_MSVC_STL_HARDENING_VECTOR` |
| Default | `none` unless the vendor sets one | On without optimization, off with it | Off |
| One-flag bundle | (vendor default) | `-fhardened` (GCC 14+, GNU/Linux) defines it along with `_FORTIFY_SOURCE=3`, [[Stack Protector and Canaries|stack protector]], `-ftrivial-auto-var-init=zero` and others | (none) |
| On failure | Trap (`fast`/`extensive`) or message + abort (`debug`) | Prints the failed condition, then aborts | `__fastfail()` |
| ABI-changing extras | Bounded iterators, bounded `unique_ptr<T[]>` | `_GLIBCXX_DEBUG` changes layouts; assertions do not | Separate `_MSVC_STL_DESTRUCTOR_TOMBSTONES` for use-after-free |

Sources: [libc++ docs](https://libcxx.llvm.org/Hardening.html), [libstdc++ manual](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_macros.html), [Microsoft](https://devblogs.microsoft.com/cppblog/whats-new-for-cpp-developers-in-visual-studio-2022-17-14/), and wro.cpp's tests on Compiler Explorer, 6 November 2026 ([wro.cpp](https://wrocpp.github.io/toolset/hardened-stdlib/)).

Two details worth knowing:

- **libstdc++'s default trap.** Because `_GLIBCXX_ASSERTIONS` is on at `-O0` and off at `-O2`, the same out-of-bounds bug aborts with a clear message in a debug build and silently corrupts memory in a release build. Bartłomiej Filipek's experiment with GCC 16.1 shows exactly this: assertion at `-O0`, plain segfault at `-O2`, assertion again at `-O2 -D_GLIBCXX_ASSERTIONS` ([C++ Stories, Aug 2026](https://cppstories.com/2026/hardening-experiments)). Release builds need the macro or `-fhardened` explicitly.
- **MSVC's contract hook.** Microsoft says P3471 "uses C++26 contract violations as the mechanism for reporting hardened precondition violations, but since we haven't implemented contracts yet, we default to calling `__fastfail()`" ([Microsoft](https://devblogs.microsoft.com/cppblog/whats-new-for-cpp-developers-in-visual-studio-2022-17-14/)). `_MSVC_STL_DESTRUCTOR_TOMBSTONES`, also off by default, overwrites destroyed objects so a later use-after-free hits a recognizable bad value; that is a temporal-safety measure, outside P3471.

### C++26 - Hardened Preconditions as Contract Violations

P3471R4 does not tell implementations how to check. It defines a new kind of precondition and says what violating it means ([P3471R4](https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2025/p3471r4.html)):

- "It is implementation-defined whether the implementation is a *hardened implementation*." The switch (a flag like `-fhardened`, a macro like `_LIBCPP_HARDENING_MODE`) is left to vendors.
- In a hardened implementation, violating a **hardened precondition** is a **contract violation**, handled through the C++26 contract-violation machinery from P2900. Implementations need not write the checks as `contract_assert`, but must report through that mechanism, and the `ignore` semantic cannot switch them off.
- The hardened preconditions are deliberately limited to memory safety, "lightweight enough" for production:

| Type | Hardened operations |
|---|---|
| `span` | `operator[]`, `front`, `back`, `first`, `last`, `subspan`, extent-checking constructors |
| `string_view` | `operator[]`, `front`, `back`, `remove_prefix`, `remove_suffix` |
| `vector`, `deque`, `list`, `forward_list`, `array`, `inplace_vector`, `basic_string` | `operator[]`, `front`, `back`, `pop_front`/`pop_back` where they exist |
| `mdspan`, `bitset`, `valarray` | `operator[]` (and `mdspan`'s converting constructor) |
| `optional` | `operator*`, `operator->` |
| `expected` | `operator*`, `operator->`, `error()` |

- Left out on purpose: `erase` overloads, associative containers, algorithms and iterator validity, deferred to later papers. Each hardened type gets a feature-test macro such as `__cpp_lib_hardened_vector`.

The design choice to build on contracts is what tied hardening to the C++26 ballot fight. Critics' national-body comments asked for hardening not to depend on contracts; P3878R1 loosened the coupling but, per one account, the wording still assumes contracts ship ([Mond, Nov 2026](https://herecomesthemoon.net/2026/11/cpp26-failed-the-national-bodies/)). The "do not remove contracts" paper P4433R0 argued that removing contracts would mean redesigning how library hardening is specified ([Pusz](https://train-it.eu/blog/cpp26-contracts-the-ballot-result/)).

### Rolling It Out - Google's Recipe

Google's published account is the closest thing to a playbook ([Google, 2024](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html); [Sutter, Mar 2026](https://herbsutter.com/2026/03/29/c26-is-done-trip-report-march-2026-iso-c-standards-meeting-london-croydon-uk/)):

```mermaid
flowchart LR
    A[Enable in tests] -->|hundreds of latent bugs| B[Fix and bake in pre-production]
    B --> C[Small set of production services]
    C -->|months| D[Whole fleet by default]
    D --> E[Reviewed unchecked paths for hot spots]
    D --> F[Opt-out list: five services]
```

1. **Tests first.** Hardening ran in tests for over a year before production and surfaced hundreds of previously undetected bugs.
2. **Production, not just pre-production.** The ACM Queue paper argues for production deployment specifically ([Google Research](https://research.google/pubs/practical-security-in-production-hardening-c-standard-library-at-massive-scale/)): bugs that tests never reach show up there, and a trap is a crash report pointing at the line, where the alternative was silent corruption.
3. **Gradual rollout** over several months from a small set of services to the whole fleet.
4. **Performance work.** Credit goes to the compiler removing redundant checks, an efficient library design, and [[Profile-Guided Optimization]]; one fix alone cut overhead from 0.35% to 0.30%. A few hot paths use explicitly unchecked access that is reviewed.
5. **Opt-outs stay rare.** Only five services opted out entirely, for reliability or performance reasons.

The results: over 1,000 bugs found, 1,000 to 2,000 new bugs a year projected to be prevented, a 30% drop in the baseline segfault rate, one red-team exercise disrupted and another that would have been prevented.

### The C Side and the Warnings Side

Library hardening only checks code that goes through the library. Two Clang features cover the rest:

- **C++ Safe Buffers** (`-Wunsafe-buffer-usage`) warns on raw-pointer indexing, pointer arithmetic, `memcpy` and the two-argument `span(ptr, size)` constructor, pushing code toward `std::span` and containers whose accesses hardening then checks. The docs describe the warnings and the runtime checks as complementary and point to `#pragma clang unsafe_buffer_usage begin/end` for audited exceptions ([Clang docs](https://clang.llvm.org/docs/SafeBuffers.html)).
- **`-fbounds-safety`** for C, from Apple, adds bounds annotations (`__counted_by(n)`, `__sized_by(n)`, `__ended_by(p)`) to ABI-visible pointers, which keep their ordinary representation, and makes local pointers implicitly wide (`__bidi_indexable`). Every dereference gets a check that traps. The design doc says it "has been adopted on millions of lines of production C code" and is still being upstreamed into Clang ([Clang design doc](https://rocm.docs.amd.com/projects/llvm-project/en/docs-10.1.0/LLVM/clang/html/BoundsSafety.html)). The relationship to [[Dependent and Refinement Types]] is close: `__counted_by(n)` is a refinement on the pointer, checked at run time where it cannot be proved.

## ***Where It Is Now***
---
*As of November 2026, hardened standard libraries are shipping, deployed at scale and standardized on paper; what is unsettled is the standard's ballot, the defaults, and the ABI-changing half.*

- **libc++.** Four modes and experimental assertion semantics; the upstream default is still `none`, and the bounded-iterator options are vendor-only ([libc++ docs](https://libcxx.llvm.org/Hardening.html)). wro.cpp's November 2026 tests on libc++ 23.1 saw `fast` and `extensive` exit via `SIGILL` (the trap) and `debug` print a message and abort ([wro.cpp, 6 Nov 2026](https://wrocpp.github.io/toolset/hardened-stdlib/)).
- **libstdc++.** `_GLIBCXX_ASSERTIONS` is still off by default in optimized builds; `-fhardened` turns it on. Of the C++26 feature-test macros, wro.cpp checked only `__cpp_lib_hardened_vector`: libstdc++ trunk defines it (`202502`), while GCC 16.2, libc++ 23.1 and MSVC STL 14.51 did not ([wro.cpp](https://wrocpp.github.io/toolset/hardened-stdlib/)).
- **MSVC STL.** `_MSVC_STL_HARDENING` was still 0 by default on compiler 19.51; wro.cpp reports that the STL's wiki plans to turn it on by default later (not checked against the wiki itself) ([wro.cpp](https://wrocpp.github.io/toolset/hardened-stdlib/)).
- **Deployments.** Google's server fleet and Chrome, and Apple's platforms, run hardened libc++ ([Sutter, Mar 2026](https://herbsutter.com/2026/03/29/c26-is-done-trip-report-march-2026-iso-c-standards-meeting-london-croydon-uk/)).
- **The standard.** C++26 with P3471 failed its first ISO draft ballot (closed 23 October 2026), mostly over contracts. At Búzios (16 to 21 November 2026) a poll to remove contracts did not reach consensus, the committee adopted P4451R2's always-enforced contract label, and it approved a revised C++26 for a second DIS ballot ([Pusz, updated 21 Nov](https://train-it.eu/blog/cpp26-contracts-the-ballot-result/); [Sutter, Nov 2026](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/)). Publication timing is open; national-body comments on the first ballot are due by mid-January 2027 at the latest.
- **Beyond C++26.** P3471 itself says hardening could later become a **profile**, and profiles are C++29 work ([P3471R4](https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2025/p3471r4.html); [Sutter, Mar 2026](https://herbsutter.com/2026/03/29/c26-is-done-trip-report-march-2026-iso-c-standards-meeting-london-croydon-uk/)). Associative containers, algorithms and iterator checks remain for later papers.

## ***Trade-offs & Open Problems***
---
*Hardening is cheap on average and expensive in the wrong loop; it catches spatial bugs and none of the temporal ones; and its strongest form needs an ABI break most platforms cannot take.*

- **Average versus tail cost.** 0.30% is a fleet average with PGO and a few reviewed unchecked paths ([Google](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html)). Individual loops can be far worse: here, a loop over a caller-supplied count lost vectorization and ran 1.8x slower. P3471 cites Google's number as "as low as 0.3%"; wro.cpp calls it a floor from one organisation's workloads ([wro.cpp](https://wrocpp.github.io/toolset/hardened-stdlib/)). Code without PGO, or numeric code dominated by indexed loops, has little public data.
- **Trap versus diagnose.** A single trap instruction is small and gives an attacker nothing to hook, but the crash report has only a stack trace. Verbose handlers help debugging and cost code size. libc++ splits this by mode; MSVC uses `__fastfail`; libstdc++ prints.
- **ABI.** The checks with the most coverage (iterators, `array`, `unique_ptr<T[]>`) change layouts, so they need a vendor that owns the whole stack. Mixed-ABI binaries are an ODR hazard; the libc++ docs warn to set the mode before including any header for the same reason.
- **Temporal safety is out of scope.** Dangling iterators, use-after-free and invalidated references are the other half of memory-safety bugs; hardening does nothing about them. That half belongs to [[Hardened Allocators and Type Isolation]], MiraclePtr-style schemes, [[Sanitizers]] in testing, and in the long run to languages with ownership checking ([[Flow-Sensitive Borrow Checking]]).
- **Coupling to contracts.** Basing hardened preconditions on contract violations gives one mechanism and lets `observe` serve as a migration mode, but it made hardening collateral in the contracts dispute and gave implementers a dependency (MSVC ships hardening without contracts and falls back to `__fastfail`).
- **`observe` is UB by design.** Continuing after a failed bounds check is exactly the behavior hardening exists to prevent; it is safe only as a time-limited rollout step.
- **Release-build defaults.** As long as libstdc++ and MSVC default to off in optimized builds and libc++ to `none`, most programs ship unhardened. Changing defaults is cheap in CPU terms and expensive in "my program crashes now" reports, which is the trade Google chose deliberately.
- **What the compiler could do better.** Row 2 of the measurement is a missed optimization, not a law: a compiler could version the loop (check `n <= size()` once, run a check-free vector loop, fall back otherwise), as JVMs do with loop predication. GCC 13.3 did not here. See [[Bounds Check Elimination]].

## ***Resources***
---
*Primary sources first: the libc++ docs and the P3471 paper for mechanism, Google's posts and the ACM Queue paper for deployment, and the 2026 trip reports for the standard's status.*

**Specifications and docs**
- [libc++ Hardening Modes](https://libcxx.llvm.org/Hardening.html): modes, categories, assertion semantics, ABI options.
- [P3471R4, Standard library hardening](https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2025/p3471r4.html): Varlamov and Dionne, February 2025.
- [libstdc++ macros](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_macros.html): `_GLIBCXX_ASSERTIONS`, `_GLIBCXX_DEBUG`, `_GLIBCXX_NO_ASSERTIONS`.
- [What's new for C++ developers in Visual Studio 2022 17.14](https://devblogs.microsoft.com/cppblog/whats-new-for-cpp-developers-in-visual-studio-2022-17-14/): `_MSVC_STL_HARDENING` and destructor tombstones.
- [C++ Safe Buffers](https://clang.llvm.org/docs/SafeBuffers.html) and [-fbounds-safety design](https://rocm.docs.amd.com/projects/llvm-project/en/docs-10.1.0/LLVM/clang/html/BoundsSafety.html): the Clang side.
- [RFC: Hardening in libc++](https://discourse.llvm.org/t/rfc-hardening-in-libc/73925/11): naming update, November 2023.

**Deployment**
- [Retrofitting spatial safety to hundreds of millions of lines of C++](https://security.googleblog.com/2024/11/retrofitting-spatial-safety-to-hundreds.html): Google Security Blog, November 2024.
- [Practical Security in Production: Hardening the C++ Standard Library at Massive Scale](https://research.google/pubs/practical-security-in-production-hardening-c-standard-library-at-massive-scale/): Dionne, Shavrick, Rebert, Varlamov, ACM Queue 23(5), 2025 ([isocpp.org summary](https://isocpp.org/blog/2025/12/hardening-the-cpp-standard-library-at-massive-scale-dionne-rebert-shavrick)).

**Standardization status**
- [Trip report: February 2025 (Hagenberg)](https://herbsutter.com/2025/02/), [March 2026 (Croydon)](https://herbsutter.com/2026/03/29/c26-is-done-trip-report-march-2026-iso-c-standards-meeting-london-croydon-uk/) and [November 2026 (Búzios)](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/): Herb Sutter.
- [The result of the C++26 DIS ballot](https://train-it.eu/blog/cpp26-contracts-the-ballot-result/): Mateusz Pusz, October 2026, updated 21 November.
- [For the first time, a C++ standard failed to pass the national bodies](https://herecomesthemoon.net/2026/11/cpp26-failed-the-national-bodies/): Mond, November 2026 (an opinionated account; vote figures are second-hand).

**Practitioner write-ups**
- [Hardened standard library, tested](https://wrocpp.github.io/toolset/hardened-stdlib/): wro.cpp, tested on Compiler Explorer 6 November 2026.
- [C++26: Standard library hardening](https://sandordargo.com/blog/2026/05/13/cpp26-library-hardening): Sandor Dargo, May 2026.
- [Hardening experiments](https://cppstories.com/2026/hardening-experiments): Bartłomiej Filipek, C++ Stories, August 2026.

## ***Related Notes***
---
*The optimization that makes hardening cheap, the UB it replaces, and the other layers of the same memory-safety stack.*

- [[Bounds Check Elimination]] — Why most hardened checks cost nothing, and loop predication for the ones that would.
- [[Undefined Behavior and Compiler Semantics]] — Narrow contracts, erroneous behavior and the rest of C++26's UB work.
- [[Vectorization]] — What a check left inside a loop can cost.
- [[Profile-Guided Optimization]] — Part of how Google got to 0.30%.
- [[Sanitizers]] — The testing-time tools for what hardening does not cover, including temporal bugs.
- [[Hardened Allocators and Type Isolation]] — The temporal-safety layer: use-after-free and type confusion at the allocator.
- [[Calling Conventions and ABIs]] — Why bounded iterators are a vendor decision.
- [[Spectre Mitigations in Compilers]] — A bounds check stops architectural overreads, not speculative ones.
- [[Dependent and Refinement Types]] — `__counted_by` as a run-time-checked refinement.
- [[Flow-Sensitive Borrow Checking]] — The compile-time answer to the temporal half.
- [[Loop Optimizations]] — Loop versioning and hoisting that could remove in-loop checks.
- [[Control-Flow Integrity and Shadow Stacks]] — Planned: another production hardening layer in the same `-fhardened` bundle (`-fcf-protection`).
- [[Stack Protector and Canaries]] — `-fstack-protector-strong`, the stack-smashing backstop in the same bundle.
- [[Hardware Memory Safety]] — CHERI and MTE, bounds and tags in hardware.
- [[Kernel Security Hardening]] — The OS-side counterpart, with its own bounds-check and fortify machinery.
- [[LLVM]] — Home of libc++, Safe Buffers and `-fbounds-safety`.
- [[Higher-Order Contracts]] — Where C++26's first-order `pre`/`post` sit among contract systems, and what higher-order ones add.
