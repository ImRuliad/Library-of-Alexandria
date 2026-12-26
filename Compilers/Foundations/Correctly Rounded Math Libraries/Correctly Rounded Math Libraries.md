---
tags:
  - compilers
  - foundations
  - floating-point
  - ieee-754
  - libm
  - correct-rounding
  - table-makers-dilemma
  - constant-folding
  - constexpr
  - reproducibility
  - core-math
  - llvm-libc
  - glibc
  - mpfr
status: complete
sources:
  - https://core-math.gitlabpages.inria.fr/
  - https://members.loria.fr/PZimmermann/talks/core-math-raim2022.pdf
  - https://members.loria.fr/PZimmermann/talks/core-math-fpbench2023.pdf
  - https://homepages.loria.fr/PZimmermann/papers/glibc242.pdf
  - https://reliable-computing.org/correctrounding.html
  - https://mirror.its.dal.ca/freebsd/distfiles/crlibm/crlibm-1.0beta3.pdf
  - https://arxiv.org/abs/0801.0523
  - https://arxiv.org/pdf/2007.05344
  - https://arxiv.org/pdf/2111.12852
  - https://arxiv.org/html/2504.07409v2
  - https://arxiv.org/pdf/2605.15547
  - https://arxiv.org/abs/2606.04858
  - https://libc.llvm.org/math
  - https://devblogs.microsoft.com/cppblog/msvc-c23-constexpr-cmath-with-llvm-libc/
  - https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/
  - https://discourse.llvm.org/t/fp-constant-folding-of-floating-point-operations/73138
  - https://discourse.llvm.org/t/rfc-make-clang-builtin-math-functions-constexpr-with-llvm-libc-to-support-c-23-constexpr-math-functions/86450
  - https://lists.llvm.org/pipermail/libc-commits/2026-July/063277.html
  - https://www.gnu.org/s/gcc/gcc-4.3/changes.html
  - https://gcc.gnu.org/pipermail/libc-alpha/2025-January/164378.html
  - https://github.com/kraj/glibc/blob/master/NEWS
  - https://sourceware.org/pipermail/libc-alpha/2026-July/179159.html
  - https://sourceware.org/legacy-ml/libc-alpha/2018-07/msg00208.html
  - https://open-std.org/JTC1/SC22/WG14/www/docs/n2715.htm
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3864r1.html
  - https://discourse.julialang.org/t/msvc-is-experimenting-with-correctly-rounded-math-llvm-libc/139402
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Ulps, Faithful and Correct Rounding|Ulps, Faithful and Correct Rounding]]
    - [[#The Table Maker's Dilemma|The Table Maker's Dilemma]]
    - [[#Worst Cases|Worst Cases]]
    - [[#Ziv's Strategy|Ziv's Strategy]]
    - [[#Rounding Modes and Many Formats|Rounding Modes and Many Formats]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Anatomy of a Correctly Rounded Function|Anatomy of a Correctly Rounded Function]]
    - [[#Measured - Ziv's Strategy over Every Float|Measured - Ziv's Strategy over Every Float]]
    - [[#Worked Example - CORE-MATH's cbrt|Worked Example - CORE-MATH's cbrt]]
    - [[#RLIBM - Approximate the Rounded Result, Not the Real One|RLIBM - Approximate the Rounded Result, Not the Real One]]
    - [[#How They Are Proved|How They Are Proved]]
    - [[#Compilers and libm - Constant Folding|Compilers and libm - Constant Folding]]
    - [[#Measured - Two Compilers, Two Constants|Measured - Two Compilers, Two Constants]]
    - [[#constexpr Math in C++23|constexpr Math in C++23]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*IEEE 754 makes `+`, `*`, `/` and `sqrt` exact-then-rounded, but leaves `exp`, `sin` and `pow` to each library, so the same call returns different bits on different systems. Correctly rounded libraries close that gap at a cost that has fallen from "100x in the worst case" to "about the same on average", and in 2025 and 2026 they started shipping in glibc, LLVM libc and MSVC.*

- **Correct rounding** means returning the floating-point number nearest the exact mathematical result (in the current rounding direction). It is the only accuracy level that is unique, so two correctly rounded libraries always agree, bit for bit ([CORE-MATH, RAIM 2022](https://members.loria.fr/PZimmermann/talks/core-math-raim2022.pdf)).
- **The hard part is the Table Maker's Dilemma.** Sometimes the exact result lies so close to a rounding boundary that you need far more than 53 bits to decide which way to round. For `exp` in double precision, 157 bits always suffice, a number known only because Lefèvre and Muller searched for the worst inputs ([CRlibm docs](https://mirror.its.dal.ca/freebsd/distfiles/crlibm/crlibm-1.0beta3.pdf)).
- **Ziv's strategy makes it cheap on average:** a fast approximation with 10 to 30 spare bits plus a test that decides almost every input; a slow accurate path for the rest. In LLVM libc "over 99.99% of inputs" return from the fast path ([LLVM libc, Sept 2026](https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/)).
- **Measured here (glibc 2.39, x86-64):** glibc's `expf` differs from the correctly rounded result on **170,647** of the 2.24 billion float inputs where `exp` is finite and nonzero; a ten-line Ziv-style `expf` sent only **2** of them to its slow path. On 20,000 random doubles, glibc's `cbrt` differed from the correct result on 9,709 (up to 3 ulps).
- **Compilers are part of this story** because they constant-fold `sin(2.0)`. GCC folds with MPFR (correctly rounded); Clang folds with the host's libm. **Measured:** `exp(367.81631305382007)` compiles to a constant ending in `...485f` under GCC 13.3 and `...485e` under Clang 18.1, and the program's own runtime `exp` agrees with Clang, not GCC.
- **As of November 2026:** glibc has imported dozens of CORE-MATH functions (2.41 to 2.44), LLVM libc targets correct rounding in all rounding modes, MSVC is shipping it experimentally behind `/Zc:cmath` (build tools 14.52), Clang has proof-of-concept `constexpr` `__builtin_exp` built on it, and Intel has published a correctly rounded SIMD float library.

## ***The Problem***
---
*Every libm is accurate to within about one unit in the last place, yet no two of them agree on every input. That breaks reproducibility across machines, makes compile-time and run-time results differ, and leaves standards unable to say what `sin(x)` returns.*

The 2025 survey by Gladman, Innocente, Mather and Zimmermann measures the worst known error of each library. A few rows, in ulps (0.5 means correctly rounded on every input found):

| Function | glibc 2.42 | Intel | AMD | musl | Apple | LLVM libc | CUDA |
|---|---|---|---|---|---|---|---|
| `expf` (binary32) | 0.502 | 0.506 | 0.501 | 0.502 | 0.514 | 0.500 | 1.94 |
| `sinf` (binary32) | 0.561 | 0.546 | 0.530 | 0.501 | 0.846 | 0.500 | 1.50 |
| `exp` (binary64) | 0.511 | 0.530 | 1.01 | 0.511 | 0.521 | 0.500 | 0.928 |
| `pow` (binary64) | 0.523 | 1.73 | 1.00 | 0.525 | 0.757 | Inf | 1.84 |
| `tgamma` (binary64) | 8.68 | 0.519 | large | large | large | large | large |

Source: [Accuracy of Mathematical Functions, August 2025](https://homepages.loria.fr/PZimmermann/papers/glibc242.pdf). Binary32 univariate figures are exhaustive; binary64 figures are lower bounds found by search. "Large" stands for errors the survey reports as far above 1 ulp; `Inf` is the survey's own entry for LLVM libc's double `pow`.

Every library here is "good". The trouble is that 0.502 and 0.511 are not 0.5: on a small fraction of inputs, each library rounds the wrong way, and *which* inputs differs between libraries. That has three consequences:

| Who is hurt | What happens |
|---|---|
| **Reproducibility** (science, finance, lockstep simulation, ML evaluation) | The same binary gives different results after an OS upgrade or a move from x64 to arm64. Microsoft says results under its old CRT could change "quietly and surprisingly" for exactly that reason ([MSVC blog, Sept 2026](https://devblogs.microsoft.com/cppblog/msvc-c23-constexpr-cmath-with-llvm-libc/)). See [[Floating-Point Semantics]] and [[Reproducible Builds]]. |
| **Compilers** | A compiler that folds `sin(2.0)` at compile time must pick *some* answer. If it is not the one the target's libm will return, the program's result depends on whether a value happened to be constant after inlining ([LLVM Discourse, 2023](https://discourse.llvm.org/t/fp-constant-folding-of-floating-point-operations/73138)). |
| **Standards** | C and C++ cannot say what `exp(1.0)` returns, so they cannot make `constexpr std::exp` portable. A template instantiated on a computed constant becomes part of an ABI ([MSVC blog](https://devblogs.microsoft.com/cppblog/msvc-c23-constexpr-cmath-with-llvm-libc/); see [[Calling Conventions and ABIs]]). |

Correct rounding fixes all three at once, because "the nearest float" has exactly one answer. The question this note answers is how that answer is computed and proved, what it costs, and where it now ships.

## ***Foundations***
---
*Five ideas: what an ulp is and the difference between faithful and correct rounding, why some inputs are hard to round, how the hardest ones are found, Ziv's two-phase evaluation, and why supporting every rounding mode and many formats is a separate problem.*

### Ulps, Faithful and Correct Rounding

An **ulp** (unit in the last place) is the gap between adjacent floating-point numbers near a value; in double precision near 1.0 it is $2^{-52}$. Error measured in ulps is what every libm accuracy table reports.

| Level | Error bound | What it means |
|---|---|---|
| **Correctly rounded** | $\le 0.5$ ulp (round-to-nearest) | The nearest float to the true value. Unique. |
| **Faithfully rounded** | $< 1$ ulp | One of the two floats around the true value. Not unique. |
| **Typical libm** | 0.5 to a few ulps | Usually right, sometimes the other neighbour, occasionally worse. |

IEEE 754 already *requires* correct rounding for the basic operations, square root and fused multiply-add ([CORE-MATH, FPTalks 2023](https://members.loria.fr/PZimmermann/talks/core-math-fpbench2023.pdf)). For `exp`, `log`, `sin`, `pow` and the rest (the standard's Table 9.1 functions, as the LLVM discussion calls them) it only *recommends* it, which is why libraries have been free to differ ([LLVM Discourse](https://discourse.llvm.org/t/fp-constant-folding-of-floating-point-operations/73138)).

### The Table Maker's Dilemma

To round $f(x)$ to 53 bits you compute an approximation $y$ with some error $\varepsilon$, and round $y$. This works whenever the whole interval $[y-\varepsilon, y+\varepsilon]$ rounds to the same float:

$$
\circ(y - \varepsilon) = \circ(y + \varepsilon) \implies \circ(y) = \circ(f(x))
$$

*In words: if both ends of the uncertainty interval round to the same number, so does the true value hidden inside it.* The test fails only when a rounding boundary (a midpoint between two floats, for round-to-nearest) falls inside the interval. Then you need a tighter $\varepsilon$, and you cannot know in advance how tight.

The bits of $f(x)$ just after the rounding position can look like `0111111...1` or `1000000...0` for a long run, so the true value sits a hair from the boundary. For transcendental functions the result is never exactly on a midpoint (apart from a few trivial inputs like $e^0$), but it can be arbitrarily close in principle. This is the **Table Maker's Dilemma**, named after the people who once computed printed tables of logarithms ([CORE-MATH, RAIM 2022](https://members.loria.fr/PZimmermann/talks/core-math-raim2022.pdf)).

A binary32 example from the CORE-MATH slides:

```
powf(0x1.46ee2p+67, -0x1.acbb3ap-7) = 0x1.15f75e 00000000000000058b...p-1
                                       ^ 24 bits  ^ 56 zero bits before anything else
```

The result is just above a float, so any approximation with an error larger than about $2^{-80}$ relative cannot tell whether it is above or below.

### Worst Cases

Floating-point formats are finite, so for each function there is a *worst* input: the one whose result comes closest to a rounding boundary. Knowing it bounds the precision the accurate path ever needs.

- **Finding them** is a search over $2^{64}$ inputs that cannot be brute-forced; Lefèvre and Muller's algorithms, and the BaCSeL tool, use the fact that a smooth function is nearly linear (or low-degree polynomial) over small intervals, so it is enough to find integer points close to a line or curve ([reliable-computing.org](https://reliable-computing.org/correctrounding.html); [CORE-MATH, RAIM 2022](https://members.loria.fr/PZimmermann/talks/core-math-raim2022.pdf)).
- **The payoff:** CRlibm's documentation states that 157 bits suffice to correctly round `exp` over its whole double-precision domain ([CRlibm](https://mirror.its.dal.ca/freebsd/distfiles/crlibm/crlibm-1.0beta3.pdf)). LLVM libc reports that intermediate precision "never needs to exceed 128 bits" for its functions ([LLVM libc, Sept 2026](https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/)).
- **Status in 2026:** worst cases are known over the whole binary64 domain for a long list of functions (exp, log, sin, cos, tan, the hyperbolics and inverses), published as CORE-MATH `.wc` files; sin, cos and tan in double were the subject of an ARITH 2026 paper by Lefèvre, Ly and Zimmermann ([reliable-computing.org](https://reliable-computing.org/correctrounding.html)). Bivariate `pow` is much harder: its search space is $2^{128}$.

### Ziv's Strategy

Ziv's "onion peeling" (1991) turns the dilemma into a performance question ([CORE-MATH, RAIM 2022](https://members.loria.fr/PZimmermann/talks/core-math-raim2022.pdf)):

1. **Quick phase.** Compute $y$ with about $n + 10$ or more correct bits ($n$ = target precision) and a proven error bound $\varepsilon$.
2. **Rounding test.** If $\circ(y-\varepsilon) = \circ(y+\varepsilon)$, return it.
3. **Accurate phase.** Otherwise recompute with more precision, enough to cover the known worst cases, and return that.
4. **Exceptions.** Exact cases (like $\sqrt[3]{8}$) and the handful of hardest inputs can be special-cased.

With $k$ spare bits, the chance an input reaches step 3 is about $2^{-k}$. The expected cost is

$$
T_{\text{avg}} = T_1 + p_2 \, T_2
$$

*In words: average time is the fast path's time plus the slow path's time weighted by how often it runs.* CRlibm's design targeted $T_2 \approx 100\,T_1$ and $p_2 = 1/1000$, so the slow path adds under 10% on average ([CRlibm](https://mirror.its.dal.ca/freebsd/distfiles/crlibm/crlibm-1.0beta3.pdf)). The catch is the *worst* case: older multi-precision fallbacks were enormous. In glibc's old IBM-derived libultim, a normal `pow` took about 70 cycles, while its 768-bit fallback could take up to 440,000 ([LLVM libc, Sept 2026](https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/)). Modern libraries bound the slow path using the worst-case lists instead of guessing.

### Rounding Modes and Many Formats

Two complications sit on top:

- **Rounding modes.** IEEE 754 has four directed modes (nearest-even, up, down, toward zero). A library correctly rounded in all four returns a unique bit pattern per input *and mode*. LLVM libc and CORE-MATH aim for all four ([libc.llvm.org/math](https://libc.llvm.org/math)). The constant folder must then know the mode too (see [[#constexpr Math in C++23|constexpr Math in C++23]]).
- **Double rounding.** Rounding a correctly rounded double down to float is *not* always the correctly rounded float, because two roundings can compound. This matters for bfloat16, float16 and custom formats in [[ML Compilers]]. RLIBM's answer is to compute a round-to-odd result in a slightly wider format, which can then be rounded to any narrower format safely ([RLIBM-MultiRound](https://arxiv.org/html/2504.07409v2)).

## ***How We Got Here***
---
*Correct rounding went from a research ideal with a 100x worst-case penalty, through two decades of worst-case searches and proof tools, to a production default once fast paths got good enough that the slow path no longer mattered.*

```mermaid
timeline
    title Correctly rounded elementary functions
    1985 : IEEE 754 requires correct rounding for + - * / sqrt only
    1991 : Ziv's multi-level strategy
    1990s-2000s : IBM Accurate Mathematical Library (libultim) in glibc, multi-precision fallbacks
    2000s : Lefèvre and Muller worst-case searches : CRlibm (ENS Lyon), Gappa proofs
    2008 : IEEE 754-2008 recommends correct rounding for exp log sin pow : GCC 4.3 folds math builtins with MPFR
    2018 : glibc adopts faster exp log pow from Arm, not correctly rounded
    2020-2022 : RLIBM (Rutgers) LP-generated correctly rounded float functions
    2021 : C2x reserves the cr_ prefix (N2715)
    2022 : CORE-MATH project starts (Sibidanov, Zimmermann, Glondu)
    2025 : glibc 2.41 imports 23 CORE-MATH float functions
    2026 : glibc 2.43 and 2.44 import double functions : MSVC adopts LLVM libc : Intel CR SIMD library
```

- **The ideal and its price (1990s to 2009).** IEEE 754 stopped at the basic operations because nobody knew how much precision transcendental rounding needed. Ziv showed how to make it cheap on average; Lefèvre and Muller's worst-case searches showed how much precision was enough. CRlibm (Daramy-Loirat, Defour, de Dinechin, Gallet, Gast, Lauter and Muller; last release documented February 2009) proved its functions with paper proofs and the Gappa tool, and set itself the goal of staying "within a factor 100" of the best faithful libms in the worst case ([CRlibm](https://mirror.its.dal.ca/freebsd/distfiles/crlibm/crlibm-1.0beta3.pdf); [Gappa paper](https://arxiv.org/abs/0801.0523)).
- **Compilers take the oracle route.** GCC 4.3 (2008) began folding math builtins with constant arguments (trig, hyperbolic, exp, log, gamma, Bessel, `pow`, and the `float` and `long double` variants) using the MPFR multi-precision library ([GCC 4.3 changes](https://www.gnu.org/s/gcc/gcc-4.3/changes.html)). MPFR is correctly rounded, so GCC's compile-time answers were correct long before any runtime libm was.
- **Speed wins at runtime (2018).** glibc reviewed an Arm patch set of "Optimized exp, exp2, log, log2, pow, sinf, cosf and sincosf" in July 2018 ([libc-alpha, July 2018](https://sourceware.org/legacy-ml/libc-alpha/2018-07/msg00208.html)). The new routines were faster and within a fraction of an ulp, but not correctly rounded; glibc's double `exp` measures 0.511 ulps worst case today (table above).
- **New techniques (2020 to 2022).** RLIBM (Jay Lim, Santosh Nagarakatte and colleagues, Rutgers) changed the target: approximate the *correctly rounded* result directly and generate the polynomial with linear programming ([RLIBM, 2020](https://arxiv.org/pdf/2007.05344); [RLIBM-PROG](https://arxiv.org/pdf/2111.12852)). CORE-MATH (Sibidanov, Zimmermann, Glondu) aimed at drop-in, MIT-licensed code whose "secret goal" was to be as fast as or faster than existing libms, so they would adopt it ([CORE-MATH, FPTalks 2023](https://members.loria.fr/PZimmermann/talks/core-math-fpbench2023.pdf)). C2x reserved every `cr_` name in `<math.h>` for future correctly rounded functions ([N2715, May 2021](https://open-std.org/JTC1/SC22/WG14/www/docs/n2715.htm)).
- **Adoption (2025 to 2026).** Once correctly rounded `float` functions were as fast as glibc's, glibc imported them; LLVM libc made correct rounding its default goal; MSVC chose LLVM libc for both compile-time and run-time math.

## ***How It Works***
---
*A correctly rounded function is an ordinary libm function with three additions: a proven error bound on its fast path, a rounding test, and a slow path sized by the worst-case list. Compilers meet these libraries in constant folding and `constexpr`.*

### Anatomy of a Correctly Rounded Function

```mermaid
flowchart TD
    X[x] --> S{Special input?<br/>NaN, inf, zero, exact case, known hard case}
    S -->|yes| T[Table or closed form]
    S -->|no| R[Argument reduction<br/>e.g. x = k ln2 + r]
    R --> P[Fast polynomial in double or double-double<br/>~10 to 50 spare bits, proven error eps]
    P --> Q{"round(y - eps) == round(y + eps)?"}
    Q -->|yes, almost always| OUT[Return rounded y]
    Q -->|no| A[Accurate phase<br/>128- or 256-bit fixed point, bounded time]
    A --> OUT
```

- **Argument reduction** shrinks the input to a small interval: `exp` uses $x = k\ln 2 + r$ so $e^x = 2^k e^r$; `sin` subtracts a multiple of $\pi/2$. For huge arguments this needs hundreds of bits of $\pi$ (Payne-Hanek reduction). Hardware once got this wrong: Intel's x87 `FSIN` used a 66-bit $\pi$, and the LLVM libc team cites very large ulp errors from it ([LLVM libc, Sept 2026](https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/)).
- **The fast path** in LLVM libc carries 70 to 106 bits of precision, and "over 99.99%" of inputs pass the rounding test; the fallback uses a fixed 128- or 256-bit integer routine "with a bounded cycle count and no heap allocation" ([LLVM libc, Sept 2026](https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/)).
- **The polynomial** comes from a minimax approximation (Sollya is the standard tool), with its error bounded rigorously; see [[#How They Are Proved|How They Are Proved]].

### Measured - Ziv's Strategy over Every Float

To see how rarely the slow path runs, here is a correctly rounded `expf` built from glibc's own double `exp` (fast phase) and the x87 `expl` (accurate phase), run over **every** binary32 input. It is a teaching sketch: the error bounds (1 double ulp for `exp`, $2^{-62}$ relative for `expl`) are taken from published accuracy tables, not proved, so treat it as illustrative, not a real library.

```c
for (int64_t i = 0; i <= 0xffffffffLL; i++) {        /* every float bit pattern */
    uint32_t u = i; float x; memcpy(&x, &u, 4);
    if (!isfinite(x) || x > 88.72f || x < -103.98f) continue;
    double y = exp((double)x), e = 0x1p-52 * y;      /* fast: ~29 spare bits   */
    float lo = (float)(y - e), hi = (float)(y + e), r;
    if (lo == hi) { fast++; r = lo; }                /* Ziv's rounding test    */
    else {                                           /* accurate: x87 64-bit   */
        slow++;
        long double z = expl((long double)x), ez = 0x1p-62L * z;
        r = (float)(z - ez) == (float)(z + ez) ? (float)(z - ez) : (unresolved++, (float)z);
    }
    if (r != expf(x)) diff_glibc++;
}
```

Result (glibc 2.39, GCC 13.3 `-O2 -fopenmp`, 4 threads, 5.7 s wall):

| Count | Value |
|---|---|
| Inputs with a finite, nonzero result | 2,239,850,089 |
| Decided by the fast path | 2,239,850,087 |
| Sent to the accurate path | **2** |
| Still undecided after the accurate path | 0 |
| Results that differ from glibc's `expf` | **170,647** |

Two readings:

- **Ziv's bet pays off.** With about 29 spare bits, the expected number of slow-path inputs is around $2^{31} \cdot 2^{-28} \approx 8$; two showed up. The accurate path's cost is irrelevant to throughput.
- **glibc 2.39's `expf` is not correctly rounded** on about 1 input in 13,000. To check which side is right, I folded a sample of 22 of the disagreeing inputs with GCC (which uses MPFR, see below): the sketch matched MPFR on all 22, glibc on none. That fits the 0.502-ulp figure in the table above; the error is tiny but real.

### Worked Example - CORE-MATH's cbrt

The CORE-MATH slides walk through double-precision cube root, a good small case because its exact and hard cases can be counted ([CORE-MATH, RAIM 2022](https://members.loria.fr/PZimmermann/talks/core-math-raim2022.pdf)):

| Step | What CORE-MATH found or did |
|---|---|
| **Exact cases** | $y^3 = x$ has 104,032 exact solutions among doubles (the odd mantissa must be at most 208,063). These are special-cased. |
| **Hard cases** | 1,496 inputs whose result has at least 44 identical bits after the round bit, e.g. `cbrt(0x1.9b78223aa307cp+1) = 0x1.79d15d0e8d59b 80000000000000ffc...` |
| **Fast path** | Error below $2^{-76}$ relative, so the accurate path runs with probability below $2^{-24}$. |
| **Accurate path** | One more double-double Newton step, about 104 correct bits; 9 hard results are hard-coded. |
| **Cost** | 51.3 cycles reciprocal throughput on a Ryzen 5 2400G, vs 62.2 for glibc 2.35, 44.2 for AMD and 21.0 for Intel's libm. |

For comparison, glibc's `cbrt` is far from correctly rounded. **Measured here** on 20,000 random doubles in $[-10^{10}, 10^{10}]$ (glibc 2.39 runtime vs GCC's MPFR folding): 9,709 results differ, by up to 3 ulps. Over the same inputs, `exp`, `sin`, `cos`, `tan` and `pow` differed on 16 to 34 inputs each, always by 1 ulp, and `log` on none.

### RLIBM - Approximate the Rounded Result, Not the Real One

RLIBM's observation is that you do not need to approximate $f(x)$ well; you need *any* value that rounds to the right answer. For each input $x_i$, the correctly rounded result defines an interval $[l_i, h_i]$ (in a wider working format) of values that round correctly. A polynomial is acceptable if

$$
l_i \;\le\; c_0 + c_1 x_i + c_2 x_i^2 + \dots + c_d x_i^d \;\le\; h_i \quad \text{for all sampled } x_i
$$

*In words: every input's polynomial value must land inside the window that rounds to the correct answer.* That is a linear program in the coefficients $c_j$, and solving it gives low-degree polynomials, often cheaper than minimax ones ([RLIBM, 2020](https://arxiv.org/pdf/2007.05344); [RLIBM-MultiRound](https://arxiv.org/html/2504.07409v2)). Because binary32 inputs can be enumerated, every input can be checked.

RLIBM's later work targets one implementation for many formats and all rounding modes, using round-to-odd in a 34-bit format to dodge double rounding. Its MultiRound variant avoids switching the processor's rounding mode inside the call (a `fesetround` can cost about 40 cycles) and runs about 1.6x to 2.3x faster than the earlier RLIBM. The same paper reports that CORE-MATH and glibc are not correctly rounded when their float results are rounded again into formats narrower than 32 bits, with over 200 million wrong `sin` results at 31 bits ([RLIBM-MultiRound](https://arxiv.org/html/2504.07409v2)). That is double rounding, not a bug in either library's own format.

### How They Are Proved

Correct rounding is a universal claim over $2^{32}$ or $2^{64}$ inputs (and $2^{64}$ or $2^{128}$ for two-argument functions), so different formats get different evidence:

| Evidence | Used for | How |
|---|---|---|
| **Exhaustive testing** | All binary16 and binary32 one-argument functions | Compare every input against MPFR in each rounding mode. CORE-MATH ships `check.sh --exhaustive`; LLVM libc uses it for "half-precision functions and single-precision univariate functions" ([libc.llvm.org/math](https://libc.llvm.org/math)). |
| **Worst-case lists + error bounds** | binary64 | Prove the fast path's error bound; prove the accurate path's precision exceeds what the worst-case list needs; test the listed hard cases. |
| **Machine-checked bounds** | Parts of the error analysis | Gappa certifies bounds on expressions with rounded operators ([Gappa](https://arxiv.org/abs/0801.0523)); CORE-MATH proved part of `log`'s argument reduction with Gappa and CoqInterval (error below $2^{-68.72}$), and Inria colleagues started a Coq proof of double `pow` ([CORE-MATH, FPTalks 2023](https://members.loria.fr/PZimmermann/talks/core-math-fpbench2023.pdf)). |
| **Cross-validation** | All | LLVM libc, CORE-MATH and RLIBM share hard-to-round test vectors and check each other ([LLVM libc, Sept 2026](https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/)). |

None of this is a full end-to-end machine-checked proof of a compiled library; it is closer to the evidence [[Translation Validation]] gives than to a [[Verified Compilers|verified compiler]]. The C source still goes through a compiler that must not reassociate or contract the carefully ordered double-double arithmetic, which is why these libraries are built without fast-math (see [[Floating-Point Semantics]]).

### Compilers and libm - Constant Folding

When a compiler sees `exp(367.8)` with a constant argument, [[Classic Optimizations|constant folding]] wants to replace it with a number. Three policies exist:

| Policy | Who | What it gives | Risk |
|---|---|---|---|
| **Fold with an exact oracle** | GCC (MPFR, since 4.3) | The correctly rounded result | Differs from a runtime libm that is not correctly rounded |
| **Fold with the host libm** | LLVM's `ConstantFolding` | Whatever the compiler's own machine's libm returns | Differs across hosts and from the target libm; cross-compiling makes it worse |
| **Fold only exact results** | Proposed by Andy Kaylor for LLVM (2023) | `sqrt(4.0)`, `ldexp`, `round` | Leaves performance on the table |

The 2023 LLVM thread laid out the dilemma. Matt Arsenault: "Relying on the host functions as we do now, we can probably only get away with constant folding sqrt and nothing else," and "Ideally we would just use MPFR or equivalent." Kaylor's reply: an exact oracle only helps if the *runtime* library is correctly rounded too. Joshua Cranmer proposed treating the Table 9.1 functions conservatively and folding only those IEEE pins down ([LLVM Discourse, 2023](https://discourse.llvm.org/t/fp-constant-folding-of-floating-point-operations/73138)).

That reply is the key point: **constant folding is only consistent if compile time and run time use the same function, and the only function two parties can independently agree on is the correctly rounded one.** Correctly rounded runtime libraries are what make aggressive folding safe.

### Measured - Two Compilers, Two Constants

One input from the experiment above, compiled with both compilers on the same machine (GCC 13.3, Clang 18.1, glibc 2.39, `-O2`, x86-64):

```c
// one.c
#include <math.h>
double f(void) { return exp(367.81631305382007); }
```

| Build | Constant in `f`'s assembly | Runtime `exp` of the same input |
|---|---|---|
| `gcc -O2` | `0x1.90cf154a2485fp+530` (MPFR, correctly rounded) | `0x1.90cf154a2485ep+530` |
| `clang -O2` | `0x1.90cf154a2485ep+530` (host glibc) | `0x1.90cf154a2485ep+530` |
| `gcc -O2 -frounding-math` | none: `jmp exp@PLT` | same as runtime |

Clang's literal pool shows the host library's answer directly:

```asm
.LCPI0_0:
	.quad	0x61190cf154a2485e    # double 5.5029442531819353E+159
```

So the same source produces different numbers depending on the compiler, and with GCC it also depends on whether the argument is visible as a constant after inlining. Clang agrees with the runtime here only because it was built and run on the same glibc; cross-compile, and it is folding with the wrong library. With `-frounding-math`, GCC declines to fold an inexact result, because the runtime rounding mode is unknown.

### constexpr Math in C++23

C++23 (P0533R9) made many `<cmath>` functions `constexpr`, which turns folding from an optimization into a language requirement: the compiler *must* compute `std::exp(1.0)` at compile time when asked. GCC has had `constexpr` math builtins for years through MPFR ([LLVM RFC, 2025](https://discourse.llvm.org/t/rfc-make-clang-builtin-math-functions-constexpr-with-llvm-libc-to-support-c-23-constexpr-math-functions/86450)). Clang and MSVC took a different route: compile the *same* correctly rounded code into the compiler and into the runtime.

- **Clang.** The RFC (lntue, May 2025) refactors LLVM libc's math into a header-only library (`libc/shared/math.h`), calls it from `APFloat`, and makes the builtins `constexpr` on top. As of the May 2026 status update the header-only refactor was done and `APFloat` plus `constexpr` `__builtin_exp`/`__builtin_expf` were proofs of concept (PRs #199570 and #199808); libc++ was still to do ([LLVM RFC](https://discourse.llvm.org/t/rfc-make-clang-builtin-math-functions-constexpr-with-llvm-libc-to-support-c-23-constexpr-math-functions/86450)). In July 2026 Hubert Tong pointed out that the patch folded `__builtin_exp(1.)` under `-frounding-math` even with `FE_DOWNWARD` set dynamically, so rounding-mode handling was still open ([libc-commits, July 2026](https://lists.llvm.org/pipermail/libc-commits/2026-July/063277.html)). Merge status not checked.
- **MSVC.** "MSVC is using LLVM-libc for compile-time evaluation and runtime execution of math functions when /Zc:cmath is enabled" ([LLVM libc, Sept 2026](https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/)). It is experimental and off by default in the 14.52 build tools (compiler 19.52), needs `/std:c++23` for compile-time evaluation, and does not yet cover functions like `lgamma` ([MSVC blog, Sept 10, 2026](https://devblogs.microsoft.com/cppblog/msvc-c23-constexpr-cmath-with-llvm-libc/)).

This is the cleanest answer to the folding dilemma: if compile time and run time call one correctly rounded implementation, the folded constant and the runtime value cannot differ, on any host.

## ***Where It Is Now***
---
*As of November 2026: correctly rounded single precision is effectively solved and shipping; double precision is shipping function by function; compilers are starting to fold with correctly rounded code; vector and GPU versions are the new front.*

| Library | Status (late 2026) | Source |
|---|---|---|
| **CORE-MATH** | All C23 binary32 and binary64 functions except `compound`, MIT-licensed | [reliable-computing.org](https://reliable-computing.org/correctrounding.html) (updated July 16, 2026) |
| **glibc** | 2.41 (Jan 30, 2025): 23 CORE-MATH float functions incl. `tanf`, `acosf`, `erff`, `lgammaf`, `tgammaf`, `cbrtf`. 2.42 (July 2025): the `-pi` float functions (`sinpif`, `cospif`, ...). 2.43 (Jan 2026): `acosh`, `asinh`, `atanh`, `erf`, `erfc`, `lgamma`, `tgamma`. 2.44 (July 2026): `cosh`, `sinh`, `tanh`. `expf`, `sinf`, `exp`, `sin`, `pow` are not among them. | [2.41 announcement](https://gcc.gnu.org/pipermail/libc-alpha/2025-January/164378.html); [NEWS](https://github.com/kraj/glibc/blob/master/NEWS); [2.44 announcement](https://sourceware.org/pipermail/libc-alpha/2026-July/179159.html) |
| **LLVM libc** | Goal: correctly rounded in all rounding modes. All binary32 C99 functions except `erfc`, a growing set of binary64 (incl. `exp`, `log`, `sin`, `cos`, `tan`), most binary16 and some bfloat16. GPU builds are measured against the host's correctly rounded libc. | [libc.llvm.org/math](https://libc.llvm.org/math); [reliable-computing.org](https://reliable-computing.org/correctrounding.html) |
| **MSVC** | LLVM libc for compile-time and run-time math behind `/Zc:cmath`, experimental in 14.52 | [MSVC blog](https://devblogs.microsoft.com/cppblog/msvc-c23-constexpr-cmath-with-llvm-libc/) |
| **RLIBM** | Correctly rounded binary32 and smaller formats, all rounding modes, from one implementation | [RLIBM-MultiRound](https://arxiv.org/html/2504.07409v2) |
| **Intel** | First correctly rounded SIMD math library: binary32 one-argument functions (19 benchmarked), plus proof-of-concept SIMD double `exp2` and `log`; announced for mid-2026 | [Anderson et al., 2026](https://arxiv.org/pdf/2605.15547) |
| **AMD LibM** | Uses CORE-MATH for `sinhf` and `tanhf` | [Accuracy survey, Aug 2025](https://homepages.loria.fr/PZimmermann/papers/glibc242.pdf) |

Notes on the glibc row: the 2.43 and 2.44 entries come from the NEWS file, which names the functions without the `f` suffix (so the double versions); the Phoronix write-up of 2.43 describes them only as "optimized" CORE-MATH functions, so their correct-rounding status in double is as glibc's NEWS states it.

**Performance is no longer the blocker.**
- CORE-MATH's 2023 numbers had correctly rounded `acosf` at 17 cycles throughput against 30 for glibc 2.36, `erfcf` at 25 against 55; but double `exp` at 18 against glibc's 13, and double `pow` at 66 against 43 (still faster than CRlibm's 211) ([CORE-MATH, FPTalks 2023](https://members.loria.fr/PZimmermann/talks/core-math-fpbench2023.pdf)).
- Microsoft says LLVM libc's performance "often rivaled" the old UCRT's ([MSVC blog](https://devblogs.microsoft.com/cppblog/msvc-c23-constexpr-cmath-with-llvm-libc/)).
- Intel's AVX-512 correctly rounded float functions run 4.65x faster than scalar correctly rounded ones (geomean of 19) and at about 0.42x the speed of their 1-ulp SIMD functions; on GPUs the cost relative to 1-ulp versions varies widely (e.g. `expf` 0.93x on one GPU, 0.24x on another) ([Anderson et al.](https://arxiv.org/pdf/2605.15547)).

**Standards.**
- C reserves `cr_` names in `<math.h>` for correctly rounded functions matching ISO/IEC 60559 operations ([N2715](https://open-std.org/JTC1/SC22/WG14/www/docs/n2715.htm); [P3864R1](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3864r1.html)).
- C++'s P3864R1 (Davidson and Schultke, February 2026) proposes only `cr_add`, `cr_sub`, `cr_mul`, `cr_div` and `cr_sqrt` with round-to-nearest-even; it does not propose `cr_exp` or `cr_sin`. It is an SG6 proposal, not adopted ([P3864R1](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3864r1.html)).
- The CORE-MATH authors' position is that it is "Time for IEEE-754 to require correct rounding!" ([CORE-MATH, RAIM 2022](https://members.loria.fr/PZimmermann/talks/core-math-raim2022.pdf)); the 2026 ACM Computing Surveys paper by Brisebarre, Hanrot, Muller and Zimmermann ("Correctly-rounded evaluation of a function: why, how, and at what cost?") makes the full case ([reliable-computing.org](https://reliable-computing.org/correctrounding.html)).

**Other languages.** Julia's forum discussed adopting correctly rounded functions in September 2026 after Microsoft's announcement; measurements there were mixed (`cr_sinh` faster in float, slower in double; `cbrt` about equal) and no decision was recorded ([Julia Discourse](https://discourse.julialang.org/t/msvc-is-experimenting-with-correctly-rounded-math-llvm-libc/139402)).

**Research front.** Brisebarre and Hanrot's 2026 algorithm for integer points near transcendental curves could make worst-case searches, and so a correctly rounded binary128 library, feasible "at a much lower cost" ([arXiv 2606.04858](https://arxiv.org/abs/2606.04858)). Jean-Michel Muller's ARITH 2026 keynote reviewed 25 years of Table Maker's Dilemma work ([reliable-computing.org](https://reliable-computing.org/correctrounding.html)).

## ***Trade-offs & Open Problems***
---
*Correct rounding is close to free on average but not always free; it is unique only per format and mode; and it does nothing for code that opts out with fast-math. The compiler side, folding and `constexpr`, is the least settled part.*

- **Average cost versus worst case.** The slow path is rare, but a constant-time or real-time system cares about the worst case. Bounded fixed-precision fallbacks (128 or 256 bits) fixed the 440,000-cycle problem, yet a branchy slow path is still awkward for SIMD and GPUs, where one lane on the slow path stalls the vector. Intel's SIMD work measures about 20% throughput loss for double `exp2` when the accurate path is taken ([Anderson et al.](https://arxiv.org/pdf/2605.15547)); see [[Vectorization]] and [[GPU Kernel Compilers]].
- **Not every function is cheap.** Double `pow`, `lgamma` and `tgamma` are hard: `pow` has two arguments (worst cases over $2^{128}$ inputs), and gamma functions have zeros and poles that make relative error blow up. glibc's double `lgamma` measured 11.1 ulps in 2025 ([accuracy survey](https://homepages.loria.fr/PZimmermann/papers/glibc242.pdf)), and LLVM libc did not yet support `lgamma` for MSVC.
- **Unique per format and mode, not across them.** A correctly rounded `float` and a correctly rounded `double` rounded to `float` can differ (double rounding), which is exactly the trap for [[ML Compilers]] that compute in one precision and store in another ([RLIBM-MultiRound](https://arxiv.org/html/2504.07409v2)).
- **Rounding-mode plumbing.** A library correct in all four modes needs the compiler to know the mode at fold time. Clang's `constexpr` prototype got this wrong under `-frounding-math` in July 2026 ([libc-commits](https://lists.llvm.org/pipermail/libc-commits/2026-July/063277.html)); C's `FENV_ROUND` and `FENV_ACCESS` rules are subtle enough that the Clang manual itself was said to misstate them.
- **Fast-math still opts out.** LLVM's `afn` flag permits approximate functions and vectorized math calls through vector math libraries; GPU fast intrinsics trade accuracy for speed. Correct rounding helps only code compiled without those permissions ([[Floating-Point Semantics]]).
- **Folding policy is unresolved in LLVM.** Until Clang folds with LLVM libc's shared code, its `ConstantFolding` still calls the host libm, so cross-compiled binaries can embed constants from the wrong library (the measurement above shows the mechanism on one host).
- **Proof gap.** Exhaustive tests settle binary32; binary64 rests on worst-case lists and error proofs that are only partly machine-checked, and nobody proves that the compiler preserved the source's evaluation order ([[Verified Compilers]], [[Proof Assistant Kernels]]).
- **Correct rounding is not accuracy of the whole program.** It bounds each call to half an ulp; the error of a formula built from many calls still needs analysis or tools like Herbie and FPTaylor ([[Floating-Point Error Analysis Tools]]), and the reduction order of parallel sums is a separate reproducibility problem ([[Deterministic and Batch-Invariant Kernels]]).

## ***Resources***
---
*Start with the CORE-MATH slides for the method, the LLVM libc post for the production view, and the LLVM folding thread for the compiler side.*

**Method and theory**
- [The CORE-MATH project, RAIM 2022 slides](https://members.loria.fr/PZimmermann/talks/core-math-raim2022.pdf) and [FPTalks 2023 progress report](https://members.loria.fr/PZimmermann/talks/core-math-fpbench2023.pdf): Sibidanov and Zimmermann; Ziv's strategy, worst cases, the cbrt walkthrough, cycle counts.
- [Correct Rounding of Elementary Functions in IEEE754 Formats](https://reliable-computing.org/correctrounding.html): resource hub (Brisebarre, Lauter, Muller et al.), updated July 2026; libraries, worst-case lists, tools.
- Brisebarre, Hanrot, Muller and Zimmermann, "Correctly-rounded evaluation of a function: why, how, and at what cost?", ACM Computing Surveys 58(1), 2026.
- [CRlibm 1.0beta3 documentation](https://mirror.its.dal.ca/freebsd/distfiles/crlibm/crlibm-1.0beta3.pdf): Daramy-Loirat et al., 2009; the two-phase design and its proofs.
- [Certifying floating-point implementations using Gappa](https://arxiv.org/abs/0801.0523): de Dinechin, Lauter and Melquiond.
- [Integer points close to a transcendental curve](https://arxiv.org/abs/2606.04858): Brisebarre and Hanrot, 2026; worst-case search.

**Libraries**
- [CORE-MATH](https://core-math.gitlabpages.inria.fr/): the code.
- [LLVM libc math](https://libc.llvm.org/math): goals, testing, GPU accuracy tables.
- [Bringing correctly rounded math to production with LLVM-libc](https://devblogs.microsoft.com/cppblog/bringing-correctly-rounded-math-to-production-with-llvm-libc/): Michael Jones and Tue Ly, September 16, 2026.
- RLIBM: [A Novel Approach to Generate Correctly Rounded Math Libraries](https://arxiv.org/pdf/2007.05344), [RLIBM-PROG](https://arxiv.org/pdf/2111.12852), [RLIBM-MultiRound](https://arxiv.org/html/2504.07409v2) (Nagarakatte's group, Rutgers).
- [Correctly Rounded Functions For Vector Applications](https://arxiv.org/pdf/2605.15547): Anderson, Cornea, Stepin and Panu (Intel), 2026.
- [Accuracy of Mathematical Functions](https://homepages.loria.fr/PZimmermann/papers/glibc242.pdf): Gladman, Innocente, Mather and Zimmermann, August 2025; the comparison every libm is judged by.

**Compilers and standards**
- [\[FP\] Constant folding of floating-point operations](https://discourse.llvm.org/t/fp-constant-folding-of-floating-point-operations/73138): LLVM Discourse, Andy Kaylor, August 2023.
- [\[RFC\] Make clang builtin math functions constexpr with LLVM libc](https://discourse.llvm.org/t/rfc-make-clang-builtin-math-functions-constexpr-with-llvm-libc-to-support-c-23-constexpr-math-functions/86450): lntue, May 2025, status May 2026.
- [MSVC C++23: constexpr cmath with LLVM Libc](https://devblogs.microsoft.com/cppblog/msvc-c23-constexpr-cmath-with-llvm-libc/): Cody Miller, September 10, 2026.
- [GCC 4.3 release notes](https://www.gnu.org/s/gcc/gcc-4.3/changes.html): MPFR folding of math builtins.
- [N2715: reserve the cr_ prefix](https://open-std.org/JTC1/SC22/WG14/www/docs/n2715.htm) (WG14, 2021) and [P3864R1](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3864r1.html) (WG21, 2026).

**Measurements in this note** were made on GCC 13.3, Clang 18.1.3 and glibc 2.39 (Ubuntu 24.04, x86-64) on November 29, 2026, using GCC's MPFR-based folding as the correctly rounded reference.

## ***Related Notes***
---
*The floating-point rules these libraries live under, the compiler passes that fold and vectorize their calls, and the verification and reproducibility work they feed.*

- [[Floating-Point Semantics]] — IEEE 754, fast-math flags and `afn`; this note is the "math library" row of its reproducibility table.
- [[Classic Optimizations]] — Constant folding, where compile-time libm results come from.
- [[LLVM]] — `ConstantFolding`, `APFloat`, and LLVM libc's shared math.
- [[Vectorization]] — Vector math calls and why branchy slow paths are hard to vectorize.
- [[GPU Kernel Compilers]] — Fast intrinsics versus accurate device math; LLVM libc on AMDGPU and CUDA.
- [[ML Compilers]] — Low-precision formats where double rounding bites.
- [[Reproducible Builds]] — Deterministic compiler output; correctly rounded math gives deterministic program output.
- [[Calling Conventions and ABIs]] — Compile-time math values that end up in template arguments become part of an ABI.
- [[Translation Validation]] — Evidence of correctness short of a full proof, the same shape as libm verification.
- [[Verified Compilers]] — What it would take to carry a libm's proof through compilation.
- [[Proof Assistant Kernels]] — Coq, used for parts of CORE-MATH's proofs.
- [[Compiler Testing and Fuzzing]] — Correctly rounded functions give testers an exact oracle instead of a tolerance.
- [[Floating-Point Error Analysis Tools]] — Herbie, FPTaylor, Satire and Daisy: error bounds for whole expressions built from these calls.
- [[Deterministic and Batch-Invariant Kernels]] — The other half of reproducible numerics, reduction order on GPUs.
- [[Determinism in ML Compilers]] — The compiler side of reduction order: autotuning, split reductions and deterministic modes.
- [[Floating-Point Decision Procedures]] — What solvers can decide about floats, and why `sin` and `exp` are outside it.
