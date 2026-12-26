---
tags:
  - gpu-programming
  - foundations
  - cuda
  - floating-point
  - error-analysis
  - computational-geometry
  - robust-predicates
  - determinism
aliases:
  - Certified Floating-Point Decisions
  - Robust Geometric Predicates on GPUs
  - Floating-Point Filters
status: complete
sources:
  - https://www.cs.cmu.edu/~quake/robust.html
  - https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf
  - https://www.tuhh.de/ti3/paper/rump/Ru11.pdf
  - https://www.ams.org/mcom/2013-82-284/S0025-5718-2013-02679-8/
  - https://arxiv.org/abs/cs/9907028
  - https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf
  - https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry
  - https://internationalmeshingroundtable.com/assets/papers/2019/14-Menezes.pdf
  - https://dblp.uni-trier.de/rec/journals/cad/MenezesMOFC22.html
  - https://arxiv.org/abs/2208.00497
  - https://arxiv.org/html/2105.09772v2
  - https://arxiv.org/html/2405.12949v2
  - https://arxiv.org/pdf/2212.08226
  - https://doc.cgal.org/4.8/Kernel_23/classCGAL_1_1Filtered__kernel.html
  - https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__DOUBLE.html
created: 2026-12-13
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Predicate Is the Sign of a Polynomial|A Predicate Is the Sign of a Polynomial]]
    - [[#The Certificate - Value, Bound, One Comparison|The Certificate - Value, Bound, One Comparison]]
    - [[#Static, Semi-Static and Dynamic Filters|Static, Semi-Static and Dynamic Filters]]
    - [[#Error Bounds Worth Knowing|Error Bounds Worth Knowing]]
    - [[#What Exact Means|What Exact Means]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Cascade|The Cascade]]
    - [[#A One-Branch orient2d Filter in CUDA|A One-Branch orient2d Filter in CUDA]]
    - [[#Pinning the Rounding - FMA Contraction and Directed Rounding|Pinning the Rounding - FMA Contraction and Directed Rounding]]
    - [[#Error-Free Transformations - the Exact Stage's Building Blocks|Error-Free Transformations - the Exact Stage's Building Blocks]]
    - [[#Certified Signs of Sums and Dot Products|Certified Signs of Sums and Dot Products]]
    - [[#Kahan's 2x2 Determinant - Certified by Accuracy|Kahan's 2x2 Determinant - Certified by Accuracy]]
    - [[#Splitting Fast and Exact Work Across Kernels|Splitting Fast and Exact Work Across Kernels]]
    - [[#Worked Example - When Does Divergence Pay|Worked Example - When Does Divergence Pay]]
    - [[#Worked Example - How Often Does orient2d Fall Back|Worked Example - How Often Does orient2d Fall Back]]
    - [[#Degenerate Inputs and Simulation of Simplicity|Degenerate Inputs and Simulation of Simplicity]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A certified decision computes a floating-point value and a rigorous bound on its rounding error, and trusts the sign or comparison only when the value is further from the threshold than the bound. The rare cases that are too close to call go to a slower exact path. On a GPU the bound is nearly free; the exact path is what costs, through divergence, registers and memory.*

- **The idea.** A geometric predicate (is this point left of that line, inside that circle?) or a threshold test (is this residual below tau?) is the *sign* of an expression. Rounding can flip the sign when the true value is near zero. Compute the value $\hat v$ and a bound $B$ with $\lvert \hat v - v\rvert \le B$; if $\lvert \hat v\rvert > B$ the sign is the exact-arithmetic sign. Otherwise recompute exactly ([Shewchuk 1997](https://www.cs.cmu.edu/~quake/robust.html)).
- **The bounds are small.** Shewchuk's first-stage bound for 2D orientation is $(3u + 16u^2)$ times the sum of the absolute values of the two products, about $3.3\times10^{-16}$ relative in double ([Ozaki et al. 2016](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf), quoting Shewchuk). Ozaki et al.'s one-branch filter cuts the overhead over plain floating point to 3 to 5% on a 100-million-point convex hull, against 30 to 75% for Shewchuk's.
- **The exact path is heavy.** Expansion arithmetic runs 40 to 100 times slower than plain doubles ([Lévy 2025](https://arxiv.org/html/2405.12949v2)), and a GPU 3D incircle may need up to 14,880 floating-point words of scratch ([GPredicates, Qi et al. 2019](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry)).
- **The GPU pattern.** Run the filter on every thread, compact the ambiguous indices (shared-memory compaction plus one `atomicAdd` per block), and run the exact path in a second kernel on just those. Both gDel3D and GPredicates do this, because one exact lane in a warp otherwise stalls the other 31 ([gDel3D, Cao et al. 2014](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf)).
- **Fallback rates are input-dependent.** GPU interval filters failed on 4 of 224 million orientation tests on real GIS data ([Menezes et al. 2019](https://internationalmeshingroundtable.com/assets/papers/2019/14-Menezes.pdf)); GPredicates reports about 5% (synthetic) and 8% (real) of threads entering the exact check inside Delaunay construction; exactly degenerate inputs (grids, cospherical points) fail the filter every time.
- **GPU specifics.** CUDA has per-instruction directed rounding (`__dadd_ru`, `__dmul_rd`, `__fma_rd`, ...), so interval arithmetic needs no global mode switch; and the `__dadd_rn`/`__dmul_rn` intrinsics "will never be merged into a single multiply-add instruction", which protects error analyses from FMA contraction ([CUDA Math API 13.5](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__DOUBLE.html)).

## ***The Problem***
---
*Algorithms built on comparisons assume the comparisons are consistent. Rounding breaks that assumption exactly where the inputs are nearly degenerate, and the result is not a small error but a wrong structure, an infinite loop or a crash.*

A Delaunay triangulator, a convex hull, a mesh Boolean or a BVH-based intersection test makes thousands of yes/no decisions, each the sign of a small determinant. Each decision is computed in floating point. When the true determinant is "near zero", roundoff "may lead to an incorrect result" ([Shewchuk](https://www.cs.cmu.edu/~quake/robust.html)), and two decisions that should agree (point $p$ is left of edge $ab$; edge $ab$ has $p$ on its left) can disagree. A combinatorial algorithm fed contradictory answers can produce a non-triangulation, flip edges forever, or index out of bounds.

The same issue shows up outside geometry. A stopping test, a top-k boundary or a breakdown check is a comparison on a rounded value, and on GPUs the rounding depends on the reduction order ([[Deterministic Control Flow from Floating-Point Reductions]]). Certified decisions give the decision exact arithmetic would take, for the inputs the kernel actually has.

| Approach | Correct? | Cost | Problem |
|---|---|---|---|
| Plain floating point with an epsilon | No | 1x | No epsilon is right for all scales; still inconsistent near the epsilon |
| Exact arithmetic everywhere (rationals, GMP) | Yes | One to two orders of magnitude slower ([Shewchuk](https://www.cs.cmu.edu/~quake/robust.html)) | Too slow; on GPUs, unbounded memory per thread |
| Filter plus exact fallback | Yes | About 1.03x to 1.75x on typical inputs ([Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf)) | Exact path still needed; cost depends on the input |

The GPU adds two problems the CPU did not have. The exact path is *divergent*: it runs in a few lanes while the rest of the warp waits ([[Warp Divergence and Warp-Level Primitives]]). And it is *large*: expansions need scratch that spills registers and lowers occupancy ([[Register Pressure and Spilling]], [[Occupancy and Latency Hiding]]).

## ***Foundations***
---
*Five ideas: a predicate is the sign of a polynomial in the inputs; a certificate is a computed value plus a computed error bound; filters differ in how much of the bound is precomputed; a few standard bounds cover most cases; and "exact" means exact for the floating-point inputs, not for the real-world object.*

### A Predicate Is the Sign of a Polynomial

The 2D orientation test asks whether $c$ is left of, right of, or on the line through $a$ and $b$. It is the sign of a determinant ([Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf)):

$$\operatorname{orient2d}(a,b,c) = \operatorname{sign}\Big(\underbrace{(a_x-c_x)(b_y-c_y)}_{l} - \underbrace{(a_y-c_y)(b_x-c_x)}_{r}\Big)$$

- **Plain reading:** twice the signed area of triangle $abc$. Positive means $c$ is left of $a \to b$, negative right, zero on the line.
- **Its relatives:** incircle (is $d$ inside the circle through $a, b, c$?) and orient3d / insphere are signs of larger determinants, of higher degree in the coordinates ([Shewchuk](https://www.cs.cmu.edu/~quake/robust.html)). Higher degree means more roundings and a larger relative bound.

The sign is a step function of the inputs. Near zero, an arbitrarily small perturbation, including a single rounding, flips it. That is the whole difficulty.

### The Certificate - Value, Bound, One Comparison

Every certified decision has the same three parts:

$$\lvert \hat v - v \rvert \le B \quad\Longrightarrow\quad \big(\lvert\hat v\rvert > B \;\Rightarrow\; \operatorname{sign}(\hat v) = \operatorname{sign}(v)\big)$$

- **$\hat v$:** the value computed in floating point.
- **$B$:** an upper bound on its rounding error, itself computed in floating point and rounded so that it stays an upper bound.
- **Plain reading:** if the uncertainty interval $[\hat v - B, \hat v + B]$ does not contain zero, every value in it has the same sign, including the true one.

For a threshold test $v < \tau$, replace zero by $\tau$. Shewchuk's predicates do "only as much work as necessary to guarantee a correct result" by making this test the first of several stages ([Shewchuk](https://www.cs.cmu.edu/~quake/robust.html)).

### Static, Semi-Static and Dynamic Filters

Filters differ in when $B$ is computed ([Bartels et al.](https://arxiv.org/abs/2208.00497), [CGAL Filtered_kernel](https://doc.cgal.org/4.8/Kernel_23/classCGAL_1_1Filtered__kernel.html)):

| Filter | Where $B$ comes from | Cost per call | Tightness | Example |
|---|---|---|---|---|
| **Static** | A bound on input magnitudes known in advance; $B$ is one constant | One comparison | Loose for inputs far smaller than the global bound | Ozaki et al.'s static variant |
| **Semi-static** | Constant times magnitudes from this call (e.g. $\lvert l\rvert + \lvert r\rvert$) | A few flops and one comparison | Tight | Shewchuk's stage A; Ozaki et al.; CGAL's static layer; Bartels et al. generate these for any polynomial predicate |
| **Dynamic** | Interval arithmetic carries a lower and upper bound through every operation | Every operation done twice, with directed rounding | Adapts to the actual values at every step | CGAL `Filtered_kernel`, Menezes et al. on GPU |

CGAL layers them: "a few selected important predicates are implemented using the formally proved, semi-static, filtering techniques", with interval arithmetic behind them and an exact kernel behind that ([CGAL](https://doc.cgal.org/4.8/Kernel_23/classCGAL_1_1Filtered__kernel.html)). Bartels et al.'s generated filters "require only a single comparison", so the branch is predictable ([Bartels et al.](https://arxiv.org/abs/2208.00497)).

### Error Bounds Worth Knowing

$u$ is the unit roundoff: $2^{-53}$ for FP64, $2^{-24}$ for FP32 ([[Rounding-Error Analysis for GPU Kernels]]).

| Computation | Bound on $\lvert\hat v - v\rvert$ | Source |
|---|---|---|
| orient2d, Shewchuk stage A | $(3u + 16u^2)\,(\lvert l\rvert + \lvert r\rvert)$ | Shewchuk, as quoted by [Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf) |
| orient2d, Ozaki et al. | $\theta\,(\lvert l + r\rvert + u_N)$, $\theta = 3u - (\varphi - 22)u^2$, $u_N$ = smallest normal number | [Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf) |
| Recursive sum of $n$ terms | $(n-1)\,u \sum \lvert p_i\rvert$, no restriction on $n$ | [Rump 2012](https://www.tuhh.de/ti3/paper/rump/Ru11.pdf), Thm 3.4 |
| Recursive dot product | $(n+2)\,u\,\operatorname{ufp}(\tilde S) + n\eta/2$, $\tilde S$ = computed $\sum\lvert x_iy_i\rvert$, $\eta$ = smallest subnormal | [Rump 2012](https://www.tuhh.de/ti3/paper/rump/Ru11.pdf), Thm 4.3 |
| Tree sum of depth $h$ | $\gamma_h \sum \lvert x_i\rvert$, $\gamma_h = hu/(1-hu)$ | [[Rounding-Error Analysis for GPU Kernels]] |
| $ad - bc$ by Kahan's FMA algorithm | Relative error $\le 2u$ | [Jeannerod, Louvet & Muller 2013](https://www.ams.org/mcom/2013-82-284/S0025-5718-2013-02679-8/) |

- **$\operatorname{ufp}(x)$:** "unit in the first place", the largest power of two not above $\lvert x\rvert$. Using $\tilde S$ itself instead is looser but still safe.
- **Why the Ozaki form uses $\lvert l + r\rvert$:** if $l$ and $r$ have opposite signs, $\lvert l - r\rvert = \lvert l\rvert + \lvert r\rvert \ge \lvert l + r\rvert$, so the test passes at once, which is right because the sign of $l - r$ is then certain. Only same-sign products, where cancellation happens, can fail.
- **Why the $u_N$ term:** Shewchuk's stage A can be fooled by underflow. For $a = (2^{-702}, 2^{-701})$, $b = (2^{-700}, 2^{-700})$, $c = (2^{-699}, 2^{-700})$ it computes zero while the true determinant is $2^{-1401}$ ([Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf)). Adding the smallest normal number to the bound closes that hole and also avoids slow subnormal arithmetic.

### What Exact Means

The certified answer is exact *for the floating-point inputs*. The coordinates were already rounded when they were stored, so a certified orient2d does not tell you the true geometry of a CAD part. What it buys is **consistency**: every decision agrees with one exact model, so the combinatorial algorithm cannot contradict itself. That is enough for termination and validity proofs.

Two consequences:

- **Constructed points break exactness.** An intersection point computed in floating point is a new rounded input. Testing it with an exact predicate certifies the decision about the rounded point, not the true intersection. Attene's *indirect predicates* keep the construction symbolic, as a polynomial fraction $\lambda / d$ of the original inputs, so the predicate stays exact ([Attene](https://arxiv.org/html/2105.09772v2)).
- **Exactly zero still needs a rule.** A filter can never certify a true zero: three collinear points always fail ([Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf)). The exact stage then returns 0, and the algorithm needs a consistent tie-break, usually [[#Degenerate Inputs and Simulation of Simplicity|simulation of simplicity]].

## ***How We Got Here***
---
*Computational geometry built filters and exact fallbacks in the 1990s, numerical analysts tightened the bounds in the 2010s, and GPU geometry codes adopted the pattern by splitting the exact path into its own kernel. The same machinery now underpins reproducibility and certified stopping tests on GPUs.*

```mermaid
timeline
    1990 : Edelsbrunner and Mücke - simulation of simplicity
    1997 : Shewchuk - adaptive predicates with expansion arithmetic
    1999 : Devillers and Preparata - filter failure probability
    2012 : Rump - (n-1)u summation bound
    2013 : Jeannerod, Louvet, Muller - Kahan 2x2 det within 2u
    2014 : gDel3D - fast and exact predicates split into two GPU kernels
    2016 : Ozaki et al. - one-branch orient2d filter
    2019 : GPredicates and Menezes et al. - GPU predicates and interval filters
    2022 : Bartels et al. - generated semi-static filters
    2025 : Attene indirect predicates and Lévy exact mesh CSG
```

| Year | Event | Source |
|---|---|---|
| 1990 | Simulation of simplicity (SoS) removes degeneracies "by determining the effect of adding non-Archimedian infinitesimals of different orders to coordinates"; it needs exact equality tests underneath | [Edelsbrunner & Mücke, via arXiv 2212.08226](https://arxiv.org/pdf/2212.08226) |
| 1997 | Shewchuk's adaptive orientation and incircle predicates: fast floating-point evaluation, then progressively more precise expansion arithmetic only when the determinant is near zero | [Shewchuk](https://www.cs.cmu.edu/~quake/robust.html) |
| 1999 | For regularly distributed points, the insphere value is within $\epsilon$ of zero with probability $O(\epsilon \log 1/\epsilon)$, so filters fail rarely on random input | [Devillers & Preparata](https://arxiv.org/abs/cs/9907028) |
| 2012 | Rump proves the recursive-sum error is at most $(n-1)u\sum\lvert p_i\rvert$ with "no restriction on n", plus computable a posteriori bounds | [Rump](https://www.tuhh.de/ti3/paper/rump/Ru11.pdf) |
| 2013 | Kahan's FMA algorithm for $ad - bc$ has relative error at most $2u$, asymptotically optimal | [Jeannerod et al.](https://www.ams.org/mcom/2013-82-284/S0025-5718-2013-02679-8/) |
| 2014 | gDel3D builds 3D Delaunay triangulations on a GTX 580 with Shewchuk-style predicates, a fast kernel, a separate exact kernel, SoS, and a CPU star-splaying fix-up; 4 to 10x over CGAL 4.2 | [gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf) |
| 2016 | Ozaki, Bünger, Ogita, Oishi and Rump: a one-branch orient2d filter with about $3u$, robust to underflow and overflow | [Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf) |
| 2019 | GPredicates ports Shewchuk's predicates to CUDA: 3 to 4x faster predicates than the C code | [Qi et al.](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry) |
| 2019, 2022 | Menezes et al.: interval filters on the GPU, exact GMP rationals on the CPU for the few failures; journal version in Computer-Aided Design 2022 | [IMR 2019](https://internationalmeshingroundtable.com/assets/papers/2019/14-Menezes.pdf), [dblp](https://dblp.uni-trier.de/rec/journals/cad/MenezesMOFC22.html) |
| 2022 | Bartels, Fisikopoulos and Weiser generate semi-static and static filters for arbitrary polynomial predicates in a Boost.Geometry framework | [Bartels et al.](https://arxiv.org/abs/2208.00497) |
| 2025 | Attene's indirect predicates (v2, Jan 2025) and Lévy's exact mesh CSG (v2, June 2025) extend filtered exactness to constructed points | [Attene](https://arxiv.org/html/2105.09772v2), [Lévy](https://arxiv.org/html/2405.12949v2) |

## ***How It Works***
---
*Run a cheap filter on every query, keep its rounding pinned so the bound stays valid, send only the ambiguous queries to an exact stage built from error-free transformations, and handle exact zeros with a symbolic tie-break. On a GPU, keep the two stages in separate kernels unless the fallback is extremely rare.*

### The Cascade

```mermaid
flowchart LR
    Q["Query<br/>(orient, incircle,<br/>threshold test)"] --> F{"Semi-static filter<br/>|v| > B ?"}
    F -->|"Yes (almost always)"| S["Sign certain"]
    F -->|"No"| I{"Interval or<br/>tighter bound<br/>excludes 0 ?"}
    I -->|"Yes"| S
    I -->|"No"| E["Exact stage<br/>(expansions or<br/>multi-precision)"]
    E -->|"Nonzero"| S
    E -->|"Exactly 0"| P["Symbolic perturbation<br/>(SoS) or caller's rule"]
```

| Stage | What runs | Relative cost | Who uses it |
|---|---|---|---|
| Semi-static filter | A few multiplies, absolute values, one compare | ~1x | Shewchuk A, Ozaki, CGAL, Bartels |
| Interval / dynamic | Every op computed twice with directed rounding | At least 2x the filter | CGAL `Filtered_kernel`, Menezes et al., Attene |
| Expansions | Exact sums of doubles via error-free transformations | 40 to 100x ([Lévy](https://arxiv.org/html/2405.12949v2)) | Shewchuk's later stages, GPredicates, gDel3D, Lévy's PCK |
| Multi-precision rationals | GMP | Much larger; CPU only in practice | Menezes et al. (CPU fallback) |

### A One-Branch orient2d Filter in CUDA

Following Ozaki et al.'s form, with Shewchuk's slightly larger constant so the bound stays safe:

```cuda
// Returns +1 or -1 when the sign is certain, 0 when the filter cannot decide.
__device__ int orient2d_filter(double2 a, double2 b, double2 c) {
  const double u  = 0x1p-53;                       // unit roundoff, FP64
  const double uN = 0x1p-1022;                     // smallest normal double
  const double theta = (3.0 + 16.0 * u) * u;       // >= Ozaki's theta, so still safe
  double l   = __dmul_rn(__dsub_rn(a.x, c.x), __dsub_rn(b.y, c.y));
  double r   = __dmul_rn(__dsub_rn(a.y, c.y), __dsub_rn(b.x, c.x));
  double det = __dsub_rn(l, r);
  double bound = __dmul_rn(theta, __dadd_rn(fabs(__dadd_rn(l, r)), uN));
  if (fabs(det) > bound) return det > 0.0 ? 1 : -1;
  return 0;                                        // ambiguous: needs the exact stage
}
```

- **`theta`:** $3 + 16u$ is exactly representable and multiplying by $u$ (a power of two) is exact, so `theta` is exactly $(3+16u)u$. Ozaki et al.'s $\theta$ is slightly below $3u$; rounding is monotone, so a larger constant gives a larger, still valid bound.
- **`__dsub_rn`, `__dmul_rn`:** round-to-nearest operations that the compiler will not fuse into an FMA ([CUDA Math API](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__DOUBLE.html)). The bound was derived for separately rounded products; see the next section.
- **`fabs(l + r) + uN`:** the magnitude term. Opposite-sign products pass automatically; `uN` covers underflow ([Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf)).
- **One branch:** the result is decided by one comparison, so on random inputs the branch is uniform across the warp.
- **`return 0`:** not "collinear". It means "too close to call in double"; the exact stage decides whether it is really zero.

### Pinning the Rounding - FMA Contraction and Directed Rounding

Error bounds and error-free transformations assume a specific sequence of roundings. Two GPU facts matter:

- **FMA contraction.** By default `nvcc` may contract `x*y - z` into one fused multiply-add. That changes which values are rounded. For a filter it usually makes the error smaller, but for Dekker-style error-free transformations, written assuming each product is rounded, it can break exactness. Shewchuk warned that his code "will not work correctly on a processor that uses extended precision internal floating-point registers" unless set to round to double ([Shewchuk](https://www.cs.cmu.edu/~quake/robust.html)); contraction is the GPU analog. The fix is to write the operations as `__dadd_rn`, `__dsub_rn`, `__dmul_rn` (never merged into FMA) or `__fma_rn` (explicitly fused), or compile the file with `--fmad=false`.
- **Directed rounding per instruction.** CUDA exposes round-down, round-up and round-toward-zero variants of add, subtract, multiply, divide, square root, reciprocal and FMA (`__dadd_rd`, `__dmul_ru`, `__fma_rd`, ...), in CUDA 13.5 as in older versions ([CUDA Math API](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__DOUBLE.html)). Interval arithmetic is therefore stateless on a GPU: the lower end uses `_rd`, the upper end `_ru`. Menezes et al.'s GPU interval class relies on exactly these "rounding modes selectable per instruction" ([Menezes et al.](https://internationalmeshingroundtable.com/assets/papers/2019/14-Menezes.pdf)). CPU code instead switches a global mode, as Attene's interval stage does by setting "towards_infinity" and resetting afterwards ([Attene](https://arxiv.org/html/2105.09772v2)).

An interval product in CUDA, for intervals with positive ends:

```cuda
struct Iv { double lo, hi; };
__device__ Iv mul_pos(Iv a, Iv b) {         // assumes a.lo, b.lo >= 0
  return { __dmul_rd(a.lo, b.lo),            // round the lower end down
           __dmul_ru(a.hi, b.hi) };          // round the upper end up
}
```

- **`__dmul_rd` / `__dmul_ru`:** the true product of any two points in the intervals lies in `[lo, hi]`, whatever rounding the exact product needed. General signs need the four-product min/max.

### Error-Free Transformations - the Exact Stage's Building Blocks

The exact stage represents a value as an **expansion**: a sum of non-overlapping doubles, sorted by magnitude ([GPredicates](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry)). Two primitives build them, each returning the rounded result *and* its exact error:

```cuda
__device__ void two_sum(double a, double b, double &s, double &e) {
  s = __dadd_rn(a, b);
  double bb = __dsub_rn(s, a);
  e = __dadd_rn(__dsub_rn(a, __dsub_rn(s, bb)), __dsub_rn(b, bb));  // a + b == s + e exactly
}
__device__ void two_prod(double a, double b, double &p, double &e) {
  p = __dmul_rn(a, b);
  e = __fma_rn(a, b, -p);                    // a * b == p + e exactly
}
```

- **`two_sum`:** six operations, no branches; `e` is exactly the rounding error of `a + b`.
- **`two_prod`:** the FMA computes $ab - p$ with one rounding, and that difference is exactly representable, so `e` is exact. With an FMA this is 2 instructions instead of 13 ([Lévy](https://arxiv.org/html/2405.12949v2)), and GPUs execute FMA natively.
- **Why expansions are heavy:** each operation can grow the number of terms. Shewchuk's adaptive code computes only as many terms as needed, but the worst case for a 3D incircle needs up to 14,880 floating-point words per thread when preallocated, as GPredicates does ([Qi et al.](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry)). That lives in local memory, not registers.

### Certified Signs of Sums and Dot Products

Outside geometry, the common certified decision is the sign of a sum, or a sum compared with a threshold. Two cases:

| How it was summed | Bound to use | Notes |
|---|---|---|
| One thread, sequential loop | Rump: $(n-1)u\sum\lvert p_i\rvert$ (sum), $(n+2)u\,\operatorname{ufp}(\tilde S) + n\eta/2$ (dot) | Valid for that one order only |
| Tree, warp shuffle, atomics, any order of depth $\le h$ | $\gamma_h\sum\lvert x_i\rvert$ (sum), $\gamma_{h+1}$ for a dot product | Valid for every order of that depth, so the decision is portable; code in [[Deterministic Control Flow from Floating-Point Reductions#Rule 3 - Certify One-Shot Decisions with an Error Bound|Deterministic Control Flow]] |

A per-thread certified dot-product sign, using Rump's computable bound ([Rump](https://www.tuhh.de/ti3/paper/rump/Ru11.pdf), Cor. 4.4):

```cuda
// Sign of x.y for a short per-thread vector, or 0 if not certain. Needs 2(n+2)u <= 1.
__device__ int certified_dot_sign(const double* x, const double* y, int n) {
  const double u = 0x1p-53, realmin = 0x1p-1022;
  double s = 0.0, S = 0.0;
  for (int i = 0; i < n; ++i) {
    double p = __dmul_rn(x[i], y[i]);
    s = __dadd_rn(s, p);                     // the dot product, recursive order
    S = __dadd_rn(S, fabs(p));               // sum of |x_i y_i| in the same loop
  }
  double bound = __dadd_rn(__dmul_rn((double)(n + 2), __dmul_rn(u, S)), realmin);
  if (fabs(s) > bound) return s > 0.0 ? 1 : -1;
  return 0;
}
```

- **`p` and `s`:** separately rounded multiply and add, matching the recursive dot product that Rump's theorem analyzes.
- **`S`:** the computed sum of absolute products. Rump's bound uses $\operatorname{ufp}(\tilde S) \le \tilde S$; using $\tilde S$ gives a slightly larger, still valid bound because rounding is monotone.
- **`realmin`:** covers underflow in the products, as in the corollary.
- **When it returns 0:** recompute with an exact or [[Reproducible Floating-Point Summation|binned]] sum. With heavy cancellation ($S \gg \lvert s\rvert$) this happens often, which is exactly when the plain sign was unreliable.

### Kahan's 2x2 Determinant - Certified by Accuracy

A different route to a certified sign: compute so accurately that the sign cannot be wrong. Kahan's algorithm for $ad - bc$ with an FMA has relative error at most $2u$ ([Jeannerod et al.](https://www.ams.org/mcom/2013-82-284/S0025-5718-2013-02679-8/)):

```cuda
__device__ double kahan_det2(double a, double b, double c, double d) {
  double w = __dmul_rn(b, c);
  double e = __fma_rn(-b, c, w);     // exact error of w:  w - b*c
  double f = __fma_rn(a, d, -w);     // a*d - w, one rounding
  return __dadd_rn(f, e);            // (a*d - w) + (w - b*c) = a*d - b*c
}
```

- **Why the sign is certain:** a relative error below 1 cannot change a sign, and a true zero gives exactly zero, as long as nothing overflows or underflows.
- **The catch for orient2d:** the inputs $a_x - c_x$ etc. are themselves rounded differences. Kahan's algorithm certifies the sign of the determinant *of the rounded differences*, which is not the orient2d of the original points unless those differences are exact (for example by Sterbenz's lemma, or integer coordinates small enough). Shewchuk's exact stage tracks the subtraction tails for that reason.

### Splitting Fast and Exact Work Across Kernels

Both published GPU codes split each predicate into two kernels. gDel3D's reasons, paraphrased: exact computation causes thread divergence, needs much more temporary memory (so fewer threads can run), and would slow the fast-check threads if both ran in one kernel ([gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf)). The ambiguous queries are compacted in shared memory per block, with one thread per block doing an `atomicAdd` for a global offset ([gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf), [GPredicates](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry)).

A warp-aggregated version of the fast kernel:

```cuda
__global__ void orient_fast(const int3* tri, const double2* pt, const int* q, int n,
                            signed char* sign, int* amb, int* n_amb) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  bool need = false;
  if (i < n) {
    int3 t = tri[i];
    int s = orient2d_filter(pt[t.x], pt[t.y], pt[q[i]]);
    sign[i] = (signed char)s;
    need = (s == 0);
  }
  unsigned mask = __ballot_sync(0xffffffffu, need);     // which lanes need exact work
  int lane = threadIdx.x & 31, base = 0;
  if (lane == 0 && mask) base = atomicAdd(n_amb, __popc(mask));  // one atomic per warp
  base = __shfl_sync(0xffffffffu, base, 0);
  if (need) amb[base + __popc(mask & ((1u << lane) - 1))] = i;   // pack the indices
}
```

- **`if (i < n)` instead of an early return:** every lane reaches the `__ballot_sync`, so the full mask is valid ([[Warp Divergence and Warp-Level Primitives]]).
- **`__ballot_sync` / `__popc`:** count and rank the lanes that need the exact path, the same scan idea as [[Parallel Reduction and Scan|stream compaction]].
- **One `atomicAdd` per warp:** reserves space in the ambiguous list; gDel3D and GPredicates do this per block through shared memory.
- **Determinism:** the order of `amb` depends on atomic timing, but the second kernel writes `sign[amb[k]]` by query index, so the output is the same every run ([[Deterministic and Batch-Invariant Kernels]]).

The second kernel launches with `*n_amb` threads (read back, or launched with a device-side count or a [[CUDA Graphs|graph]] conditional) and runs the exact predicate. Because all its threads take the slow path, its warps do not diverge, and its large per-thread scratch only limits occupancy in that kernel.

### Worked Example - When Does Divergence Pay

Let $p$ be the fraction of queries that need the exact path, and suppose the exact path costs $k = 50$ times the filter (inside Lévy's 40 to 100x range). If both paths are in one kernel, a warp pays for the exact path whenever *any* of its 32 lanes needs it:

$$P(\text{warp diverges}) = 1 - (1-p)^{32}$$

| $p$ | Where this rate was seen | $P(\text{warp diverges})$ | Fused kernel, $\approx 1 + k\,P$ | Split kernels, $\approx 1 + k\,p$ |
|---|---|---|---|---|
| $2\times10^{-8}$ | Interval filter, 4 of 224 M tests ([Menezes et al.](https://internationalmeshingroundtable.com/assets/papers/2019/14-Menezes.pdf)) | $6\times10^{-7}$ | 1.00 | 1.00 + second launch |
| $10^{-3}$ | Illustrative | 0.031 | 2.6 | 1.05 + launch |
| 0.05 | GPredicates, synthetic ([Qi et al.](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry)) | 0.81 | 41 | 3.5 + launch |
| 0.08 | GPredicates, real data | 0.93 | 47 | 5.0 + launch |

- **Plain reading:** at 5% fallback, a fused kernel runs the slow path in four warps out of five, about 41x the filter cost; compacting first brings that to about 3.5x. At one in a million, the fused kernel loses nothing and the split only adds a launch.
- **What the model leaves out:** the fused kernel also loses occupancy for *every* warp because the exact path's scratch is allocated for all threads ([[Register Pressure and Spilling]]), which makes splitting even more attractive. These figures are this note's own estimate from the cited rates and cost ratio, not a measurement.

```mermaid
xychart-beta
    title "Share of warps hit by at least one exact lane (32 lanes)"
    x-axis "fallback rate p" ["1e-6", "1e-4", "1e-3", "1e-2", "0.05", "0.08"]
    y-axis "P(warp diverges)" 0 --> 1
    bar [0.00003, 0.0032, 0.031, 0.275, 0.806, 0.931]
```

### Worked Example - How Often Does orient2d Fall Back

Take coordinates of order 1 in double. Then $\lvert l\rvert + \lvert r\rvert \approx 1$ for a typical near-collinear triple and the filter bound is $(3 + 16u)u \approx 3.3\times10^{-16}$.

- **Geometric reading:** orient2d equals twice the triangle area, which is base times height. With a base of length 1, the filter fails only when $c$ is within about $3.3\times10^{-16}$ of the line through $a$ and $b$: within a few ulps.
- **Random inputs:** for points spread over the unit square, landing that close to a line is vanishingly rare, which matches Devillers and Preparata's $O(\epsilon\log 1/\epsilon)$ result for insphere ([Devillers & Preparata](https://arxiv.org/abs/cs/9907028)) and the 3-in-13-million failure rate Menezes et al. measured ([Menezes et al.](https://internationalmeshingroundtable.com/assets/papers/2019/14-Menezes.pdf)).
- **In FP32:** $3u = 3 \cdot 2^{-24} \approx 1.8\times10^{-7}$. For a mesh in meters spanning 1 km, coordinates up to $10^3$ give products up to about $10^6$, so $\lvert l + r\rvert \approx 2\times10^6$ for a near-collinear triple and the bound is about $0.36\ \text{m}^2$: the filter fails for a point within about 0.4 mm of a 1 km edge. FP32 filters are viable only for inputs stored in FP32 and only as a first stage.
- **Structured inputs:** points on a grid have many *exactly* collinear triples, and cospherical inputs make many insphere values exactly zero. The filter fails on all of them, and gDel3D reports that its cospherical sphere input "requires a very large amount of exact computation" ([gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf)).
- **A free exact case (worked out here):** if coordinates are integers with $\lvert x\rvert < 2^{25}$, the differences are below $2^{26}$, the products below $2^{52}$ and their difference below $2^{53}$, so every operation in orient2d is exact in double. Snapping inputs to such a grid makes orient2d exact with no filter; only the exact-zero case remains, for SoS.

### Degenerate Inputs and Simulation of Simplicity

When the exact stage returns zero, the algorithm still needs a decision. Simulation of simplicity "removes geometric degeneracies (special cases) by determining the effect of adding non-Archimedian infinitesimals of different orders to coordinates", and evaluates the modified predicates with ordinary arithmetic ([arXiv 2212.08226](https://arxiv.org/pdf/2212.08226)). Every tie then gets one consistent answer. The cost is "in the derivation of the new logic, not in the execution", but it requires that "computations must be exact", so it sits after the exact stage.

On a GPU this adds load imbalance: gDel3D notes that SoS increases imbalance among threads, on top of the exact computation ([gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf)). gDel3D also delays exact work, "only use[s] exact computation for flipping iterations near the end of the algorithm", and sends the vertices whose stars are still not locally Delaunay to the CPU for star splaying, under 1.5% of input points in its tests ([gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf)).

## ***Where It Is Now***
---
*As of December 2026, certified predicates are mature on the CPU (Shewchuk's code, CGAL, Lévy's PCK, Boost.Geometry filters) and remain research code on the GPU. No vendor GPU library ships robust geometric predicates; GPU codes port Shewchuk's design and add a compaction step.*

| Area | State, December 2026 | Source |
|---|---|---|
| CPU libraries | CGAL filtered kernels (semi-static, then interval, then exact); Shewchuk's public-domain predicates; Lévy's Predicate Construction Kit (PCK), which generates the filter, the expansion code and the symbolic perturbation from an algebraic expression; Bartels et al.'s generated filters for Boost.Geometry | [CGAL](https://doc.cgal.org/4.8/Kernel_23/classCGAL_1_1Filtered__kernel.html), [Lévy](https://arxiv.org/html/2405.12949v2), [Bartels et al.](https://arxiv.org/abs/2208.00497) |
| Filter overhead | Best one-branch orient2d filter: 3 to 5% over unfiltered floating point on a $10^8$-point convex hull; Shewchuk's 30 to 75% | [Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf) |
| GPU predicates | GPredicates (CUDA port of Shewchuk, 3 to 4x faster predicates); gDel3D (fast and exact kernels, SoS); Menezes et al. (GPU interval filter, up to 289x faster predicate evaluation than a sequential interval version, CPU GMP fallback) | [Qi et al.](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry), [gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf), [Menezes et al.](https://internationalmeshingroundtable.com/assets/papers/2019/14-Menezes.pdf) |
| Exactness of constructions | Indirect predicates 3.86 to 11.7x faster than CGAL with the same guarantees; exact mesh CSG up to 6x faster than earlier exact methods on coplanar cases (both CPU) | [Attene](https://arxiv.org/html/2105.09772v2), [Lévy](https://arxiv.org/html/2405.12949v2) |
| GPU primitives | Per-instruction directed rounding and FMA-safe intrinsics in CUDA 13.5 | [CUDA Math API](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__DOUBLE.html) |
| Non-geometric decisions | Certified threshold tests appear as a technique for stopping tests and one-shot decisions, not as a library feature | [[Deterministic Control Flow from Floating-Point Reductions]] |

Two observations from the sources:

- **Predicates are rarely the bottleneck on GPUs.** GPredicates reports predicates under a thousandth of total runtime, so its 3 to 4x predicate speedup gave no explicit end-to-end gain ([Qi et al.](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry)). What matters is that the fallback does not wreck the warps around it.
- **The hard GPU cases are degenerate inputs.** gDel3D's uniform, Gaussian, grid and thin-sphere inputs ran in similar time, while cospherical input was dominated by exact work and CPU star splaying ([gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf)).

## ***Trade-offs & Open Problems***
---
*Filters are cheap and nearly always enough; the open questions are about the rare exact path on SIMT hardware, about constructed values, and about bringing certification to decisions outside geometry.*

| Trade-off | Detail |
|---|---|
| **Tight vs cheap bounds** | Semi-static filters cost a few flops; interval arithmetic is tighter for long expressions but doubles the work. Cascades run the cheap one first. |
| **Fused vs split kernels** | Splitting costs a launch and a compaction; fusing costs warp divergence and occupancy for everyone. Rare fallbacks favor fusing, common ones splitting ([[#Worked Example - When Does Divergence Pay|worked example]]). |
| **Expansion memory** | Worst-case preallocation (14,880 words for 3D incircle in GPredicates) is safe but spills to local memory; adaptive sizing needs dynamic allocation or a bounded fallback to the CPU. |
| **FP64 dependence** | Shewchuk-style filters and expansions are written for double. On GPUs with weak FP64 throughput, the filter is cheap enough but the exact stage becomes slower still; FP64 emulation is a different trade ([[Floating-Point Emulation on Tensor Cores]]). |
| **Exact for inputs, not reality** | Certification guarantees consistency with the stored inputs. Constructed points need indirect predicates or exact constructions ([Attene](https://arxiv.org/html/2105.09772v2)). |
| **Underflow and overflow** | Classical stage-A bounds can fail under underflow ([Ozaki et al.](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf)); robust filters add a $u_N$ term or range checks. |
| **Degenerate inputs** | Structured data (grids, CAD, cospherical points) hits the exact path systematically, and SoS adds load imbalance on GPUs ([gDel3D](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf)). |

Open problems:

- **A GPU predicate library.** Nothing like CGAL's filtered kernel or the PCK targets CUDA or HIP as a maintained library; each GPU geometry code ports its own.
- **Bounded-memory exact stages.** An exact path whose worst-case scratch fits in registers or shared memory, perhaps using fixed-length expansions with a final CPU fallback, would let fused kernels win more often.
- **FP32 first stages.** A cascade of an FP32 filter, an FP64 filter and an exact stage could help on consumer GPUs, but only for inputs stored exactly in FP32; no published GPU code measures this. A one-sided version, where FP32 only rejects and FP64 decides the rest, ships in libuipc's collision detection, also without separate timings ([[Conservative FP32 Rejection Before FP64 Tests]]).
- **Certified decisions beyond geometry.** Stopping tests, top-k boundaries and routing decisions could carry their own bounds and report "certain" or "too close to call" ([[Deterministic Control Flow from Floating-Point Reductions]], [[Top-k and Sampling Kernels]]). Tight bounds for whole iterations, not single sums, are still missing.
- **Compiler support.** Generating filters automatically from a predicate's expression exists on the CPU ([Bartels et al.](https://arxiv.org/abs/2208.00497), [Lévy](https://arxiv.org/html/2405.12949v2)); a GPU code generator that also emits the compaction and second kernel would remove most of the hand work.

## ***Resources***
---
*Primary papers first, then GPU codes, then the library documentation.*

**Foundations and bounds**
- [Shewchuk, Adaptive Precision Floating-Point Arithmetic and Fast Robust Geometric Predicates](https://www.cs.cmu.edu/~quake/robust.html): DCG 1997. The filter-then-exact design and expansion arithmetic. (The `predicates.c` source page refused fetching in this run, so constants are quoted from Ozaki et al.)
- [Ozaki, Bünger, Ogita, Oishi & Rump, Simple floating-point filters for the two-dimensional orientation problem](https://www.tuhh.de/ti3/paper/rump/OzBueOgOiRu15.pdf): BIT 2016. One-branch filter, underflow counterexample, timings.
- [Rump, Error estimation of floating-point summation and dot product](https://www.tuhh.de/ti3/paper/rump/Ru11.pdf): BIT 2012. The $(n-1)u$ sum bound and computable a posteriori bounds.
- [Jeannerod, Louvet & Muller, Further analysis of Kahan's algorithm for the accurate computation of 2x2 determinants](https://www.ams.org/mcom/2013-82-284/S0025-5718-2013-02679-8/): Math. Comp. 2013.
- [Devillers & Preparata, Further results on arithmetic filters for geometric predicates](https://arxiv.org/abs/cs/9907028): 1999. Probability of filter failure.
- [Implementing Simulation of Simplicity for geometric degeneracies](https://arxiv.org/pdf/2212.08226): arXiv 2022, with the Edelsbrunner and Mücke reference.

**GPU implementations**
- [gDel3D: A GPU-accelerated algorithm for 3D Delaunay triangulation](https://www.comp.nus.edu.sg/~tants/gdel3d_files/gDel3D.pdf): Cao, Nanjappa, Gao and Tan, I3D 2014. Two-kernel predicates, SoS, star splaying.
- [GPredicates](https://www.researchgate.net/publication/332459171_GPredicates_GPU_Implementation_of_Robust_and_Adaptive_Floating-Point_Predicates_for_Computational_Geometry): Qi, Yan and Zheng, IEEE Access 2019.
- [Menezes et al., Accelerating the Exact Evaluation of Geometric Predicates with GPUs](https://internationalmeshingroundtable.com/assets/papers/2019/14-Menezes.pdf): IMR 2019; journal version [Fast Parallel Evaluation of Exact Geometric Predicates on GPUs](https://dblp.uni-trier.de/rec/journals/cad/MenezesMOFC22.html), CAD 2022.

**Libraries and recent work**
- [Bartels, Fisikopoulos & Weiser, Fast Floating-Point Filters for Robust Predicates](https://arxiv.org/abs/2208.00497): generated filters for Boost.Geometry.
- [Attene, Indirect predicates for geometric constructions](https://arxiv.org/html/2105.09772v2).
- [Lévy, Exact predicates, exact constructions and combinatorics for mesh CSG](https://arxiv.org/html/2405.12949v2): 2025.
- [CGAL Filtered_kernel](https://doc.cgal.org/4.8/Kernel_23/classCGAL_1_1Filtered__kernel.html).
- [CUDA Math API, double precision intrinsics](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__DOUBLE.html): directed rounding and FMA-safe operations.

## ***Related Notes***
---
*Where the bounds come from, where the decisions are used, and the GPU mechanics of the fallback.*

- [[Rounding-Error Analysis for GPU Kernels]] — Unit roundoff, $\gamma_n$ and the tree-depth bounds used here.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Certified threshold tests for stopping rules and one-shot decisions.
- [[Certified Separating Planes in Float32]] — A float32 sign test on a support gap, with a coordinate-scaled band, used for collision planes.
- [[Reproducible Floating-Point Summation]] — Binned and exact sums for the fallback path.
- [[Deterministic and Batch-Invariant Kernels]] — Why writing results by index keeps a compacted fallback deterministic.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — A search that loses its answer when one formula is rounded in two ways.
- [[Warp Divergence and Warp-Level Primitives]] — Ballot, popc and the cost of a divergent exact path.
- [[Parallel Reduction and Scan]] — Stream compaction of ambiguous queries.
- [[Register Pressure and Spilling]] — Why expansion scratch spills to local memory.
- [[Occupancy and Latency Hiding]] — The occupancy cost of a fused exact path.
- [[CUDA Memory Model and Atomics]] — The atomic offset used to append ambiguous queries.
- [[CUDA Graphs]] — Conditional launch of the exact-stage kernel.
- [[Floating-Point Emulation on Tensor Cores]] — FP64 throughput and emulation on recent GPUs.
- [[Top-k and Sampling Kernels]] — Near-ties at a selection boundary.
- [[Batched Small-Matrix Linear Algebra]] — Determinant signs and pivot decisions in small batched problems.
- [[Stochastic Rounding on GPUs]] — Another way rounding steers decisions.
- [[Correctness Checking for Generated Kernels]] — Tolerance tests versus certified comparisons.
- [[Floating-Point Semantics]] — FMA contraction and evaluation-order rules (Compilers area).
- [[Floating-Point Error Analysis Tools]] — Tools that bound or measure rounding error (Compilers area).
- [[Abstract Interpretation]] — Interval domains as sound over-approximation (Compilers area).
- [[Conservative FP32 Rejection Before FP64 Tests]] — A one-sided float32 filter in front of FP64 geometry, and a form that holds under every way of fusing multiply-adds.
