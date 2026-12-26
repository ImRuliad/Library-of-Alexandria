---
tags:
  - compilers
  - foundations
  - verification
  - smt
  - floating-point
  - ieee-754
  - decision-procedures
status: complete
sources:
  - https://smt-lib.org/theories-FloatingPoint.shtml
  - https://homepage.cs.uiowa.edu/~tinelli/papers/BraEtAl-ARITH-15.pdf
  - https://ora.ox.ac.uk/objects/uuid:605b2822-0e13-4400-a374-aab6df296ea3/files/m50dba2bc2e9b3fa7c6a7474f02700eb2
  - https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD09/slides/brillout.pdf
  - https://bitwuzla.github.io/data/NiemetzP-CAV23.pdf
  - https://yoni206.github.io/cav24.pdf
  - https://ora.ox.ac.uk/objects/uuid:f163b0c4-e5d2-40e4-8a8b-6815f6619a30
  - https://www.cs.ox.ac.uk/people/leopold.haller/papers/tacas2012.pdf
  - https://colibri.frama-c.com/assets/documents/colibri_2026.pdf
  - https://frama-c.com/download/framaCDay/FCSD17/talk/10_Bobot.pdf
  - https://arxiv.org/pdf/2002.12441
  - https://arxiv.org/pdf/2612.01505
  - https://guillaume.melquiond.fr/doc/17-cav-article.pdf
  - https://arxiv.org/pdf/cs/0701186
  - https://arxiv.org/pdf/1711.08859.pdf
  - https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2019/FSE.pdf
  - https://ssrg.ece.vt.edu/papers/pldi26.pdf
  - https://arxiv.org/pdf/2610.08808
  - https://cs.stanford.edu/~niemetz/publications/2019/BrainNiemetzPreinerReynoldsBarrettTinelli-CAV19.pdf
  - https://people.cs.rutgers.edu/%7Esn349/papers/alive-fp-sas16.pdf
  - https://arxiv.org/pdf/1603.09290
  - https://users.cs.utah.edu/~regehr/alive2-pldi21.pdf
  - https://github.com/AliveToolkit/alive2/pull/1095
  - https://prosys.kaist.ac.kr/optimuzz/posts/wrong-approximation-of-alive2/
  - https://www.llvm.org/devmtg/2026-04/slides/technical_talk/technical_talk_pirog.pdf
  - https://arxiv.org/pdf/2306.00229
  - https://smt-comp.github.io/2026/results/qf_fp-single-query/
  - https://smt-comp.github.io/2026/results/qf_fparith-single-query/
  - https://github.com/bitwuzla/bitwuzla/releases
  - https://releasealert.dev/github/bitwuzla/bitwuzla
  - https://github.com/cvc5/cvc5/pull/13135
  - https://hanielbarbosa.com/papers/2026cav.pdf
  - https://arxiv.org/pdf/2607.23715
  - https://arxiv.org/pdf/2609.19352
created: 2026-12-25
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What the Theory Says a Float Is|What the Theory Says a Float Is]]
    - [[#Two Kinds of Equal|Two Kinds of Equal]]
    - [[#What Rounding Keeps and What It Breaks|What Rounding Keeps and What It Breaks]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Four Families|Four Families]]
    - [[#Word-Blasting: Build the FPU as a Formula|Word-Blasting: Build the FPU as a Formula]]
    - [[#What It Costs|What It Costs]]
    - [[#Intervals: Shrink Boxes Until One Is Empty|Intervals: Shrink Boxes Until One Is Empty]]
    - [[#Learning From Intervals|Learning From Intervals]]
    - [[#Fixing the Dependency Problem|Fixing the Dependency Problem]]
    - [[#Approximate First, Then Repair|Approximate First, Then Repair]]
    - [[#Axioms Over the Reals|Axioms Over the Reals]]
    - [[#Search by Optimization and Fuzzing|Search by Optimization and Fuzzing]]
- [[#Why Compiler Checkers Struggle With Floats|Why Compiler Checkers Struggle With Floats]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A floating-point decision procedure answers yes-or-no questions about code that uses floats, for every input and bit for bit: rounding, NaN, infinities and both zeros included. The main method writes the floating-point unit out as a formula over bits. The main rival reasons with ranges of values.*

- **The question is exact, not approximate.** "Do these two expressions give the same float for every input?" is a job for these solvers. "How far is this result from the real number?" is a job for [[Floating-Point Error Analysis Tools]].
- **Word-blasting** replaces every float operation by integer operations on sign, exponent and significand, then hands the result to a [[Bit-Vector Solving and Bit-Blasting|bit-vector solver]]. It is complete, and it inherits every weakness of bit-blasting: a 64-bit float multiplication took 32,589 gates in a circuit built for this note.
- **Interval solvers** keep a range for each variable and shrink it. They are fast on range questions and weak when the same variable appears twice.
- **Compiler checkers struggle for two separate reasons.** Some queries are too hard for the solver. For others there is nothing to ask, because flags like `reassoc` have no exact definition.
- **As of December 2026**, Bitwuzla (word-blasting) leads the QF_FP division of SMT-COMP with 255 of 275, COLIBRI (intervals) is fastest within 24 seconds, and a December paper reports an interval solver that beats both on its own tests.

---

## ***The Problem***

---

*Rewrites on floats look like school algebra and fail on a handful of special values. Testing misses them because there are so few, and reasoning about real numbers misses them because they don't exist there.*

A loop computes a difference only to look at its sign. A compiler would like to drop the subtraction:

```llvm
; A                                   ; B
%d = fsub float %y, %x                %r = fcmp olt float %x, %y
%r = fcmp ogt float %d, 0.0
```

Minotaur, a [[Superoptimization|superoptimizer]] for LLVM, found this rewrite in the SPEC benchmark 619.lbm (there with the names swapped), where it cuts the cost from seven micro-ops to five ([paper](https://arxiv.org/pdf/2306.00229)). Is it right for every pair of floats? Over the real numbers, of course. Over floats there are reasons to doubt it: could a tiny difference round to zero? What about `inf - inf`?

The question for a solver is whether any input tells A and B apart:

```lisp
(set-logic QF_FP)
(declare-const x Float32)
(declare-const y Float32)
(assert (not (= (fp.gt (fp.sub RNE y x) ((_ to_fp 8 24) RNE 0.0))
                (fp.lt x y))))
(check-sat)
```

The answer has to be *unsat*: the rewrite is right. Two things have to be true for that:

- **No difference is lost.** Two different floats differ by at least the smallest subnormal number, and that number is itself a float. So a nonzero difference never rounds to 0. This is what subnormals are for.
- **The special values agree.** `inf - inf` is NaN, NaN is not greater than 0, and `inf < inf` is also false.

I checked all $2^{32}$ pairs of 16-bit floats: no mismatch. Then I changed one thing and flushed subnormal results to zero, as some fast-math builds and GPU settings do: 6,092,627 pairs now disagree. That is 0.14% of them, and random testing with ordinary numbers would hardly notice. In 32 bits, $x = 2^{-126}$ and $y = 1.5 \cdot 2^{-126}$ are both normal numbers, but their difference is not.

**Neighbouring questions, other notes:**

| Question | Where |
|---|---|
| Which rewrites does IEEE 754 or a flag allow? | [[Floating-Point Semantics]] |
| How large is the rounding error? | [[Floating-Point Error Analysis Tools]] |
| Is the sign of *this one* computed value right at run time? | [[Certified Floating-Point Decisions on GPUs]] (similar name, different subject: a cheap check while the program runs, not a proof about all inputs) |
| Does this formula hold for *every* float? | this note |

---

## ***Foundations***

---

*The theory is a careful definition of what each operation returns. Three facts matter most for solvers: there is one NaN, there are two meanings of "equal", and rounding preserves order but almost nothing else.*

### What the Theory Says a Float Is

---

*Compute in the real numbers, then round. The definition is short, and everything difficult is inside the rounding function.*

SMT-LIB's floating-point theory dates from 2014 ([definition](https://smt-lib.org/theories-FloatingPoint.shtml)). A format has $eb$ exponent bits and $sb$ significand bits, counting the hidden one, so `Float32` is $(8, 24)$. Any other sizes are allowed too. Addition is defined like this ([Brain et al., ARITH 2015](https://homepage.cs.uiowa.edu/~tinelli/papers/BraEtAl-ARITH-15.pdf)):

$$
\mathrm{add}(m, f, g) = \mathrm{rnd}(m,\; v(f) + v(g))
$$

*In words: turn both floats into real numbers with $v$, add them exactly, and round once in mode $m$.* (The full version also says which zero to return when the sum is 0.) A fused multiply-add rounds $v(f) \cdot v(g) + v(h)$ once instead of twice.

Every format has finitely many values, so every question without quantifiers can be decided in principle. For two doubles there are $2^{128}$ inputs, so in practice the method is everything.

Some choices in the standard surprise compiler people:

| The theory says | Why it matters |
|---|---|
| There is exactly **one NaN** | Real NaNs have a sign and payload. Code that moves floats through integers can see them |
| No function turns a float into its bits | With one NaN the answer wouldn't be unique. The workaround: declare a bit-vector $b$ and assert that it converts to $x$ |
| `fp.min(-0, +0)` may be either zero | IEEE 754 allows both, and processors differ |
| Converting NaN or an out-of-range value to an integer is unspecified | The solver may pick any result; a validator must add LLVM's own rule |
| `fp.rem` rounds the quotient to nearest | LLVM's `frem` is C's `fmod`, which doesn't ([Alive2](https://users.cs.utah.edu/~regehr/alive2-pldi21.pdf)) |

### Two Kinds of Equal

---

*`=` asks whether two values are the same object. `fp.eq` asks what `==` in C asks. Picking the wrong one makes a wrong rewrite look right.*

| $x$ | $y$ | `(= x y)` | `(fp.eq x y)` |
|---|---|---|---|
| NaN | NaN | true | false |
| +0 | −0 | **false** | true |
| 1.0 | 1.0 | true | true |

For checking a rewrite, `=` is the right one: the new code must return the same value, and a changed sign of zero shows up later in `1/x`. Asked with `=`, "is `x + 0.0` always `x`?" has the counterexample $x = -0$, since $-0 + 0 = +0$. Asked with `fp.eq`, −0 slips through, and the solver reports NaN instead, where the rewrite is in fact harmless.

### What Rounding Keeps and What It Breaks

---

*Solvers that don't go down to bits live off a few laws that survive rounding. The most useful is that rounding never reverses an order.*

- **Order survives.** If $a \le b$ then $\mathrm{rnd}(a) \le \mathrm{rnd}(b)$. So the range of `x + y` can be computed from the endpoints of the two ranges.
- **Representable numbers are untouched.** Rounding a number that already is a float returns it.
- **Error is bounded.** In the normal range, rounding to nearest moves a number by at most half a unit in its last place.
- **Regrouping fails.** $(10^8 + 1) - 10^8$ is 0 in 32-bit floats.
- **Inverses fail.** I compared `x / 3` with `x * (1.0f/3)` for all 4,278,190,080 finite 32-bit floats: 33.1% differ. For `x / 2` and `x * 0.5` none does, because one half is exact.

---

## ***How We Got Here***

---

*First came circuits that were correct but huge, then two different ways around them (approximation and intervals), then a standard that let the approaches be compared, and finally better circuits that took the lead back.*

```mermaid
timeline
    title Deciding floating-point formulas
    2009 : Mixed abstractions, reduced precision first (FMCAD)
    2012 : Conflict-driven learning on float intervals (TACAS)
    2014 : FP-ACDCL in MathSAT (FMSD)
         : SMT-LIB floating-point theory
    2016 : LifeJacket and Alive-FP check LLVM float peepholes
    2017 : Three-tier axioms in Alt-Ergo (CAV)
    2019 : SymFPU, better word-blasting (TACAS)
         : JFS solves by fuzzing (FSE)
    2023 : Bitwuzla system paper (CAV)
    2024 : Abstraction of wide products helps floats too (CAV)
    2026 : StageSAT, staged optimization (PLDI)
         : RelLens, intervals with Taylor models (arXiv)
```

- **Circuits don't scale (2009).** Brillout, Kroening and Wahl measured the plain encoding inside the CBMC model checker: 2,554 units of formula for a single-precision addition, 6,550 for a multiplication, 25,104 for a double-precision one. Their conclusion was that naive bit-blasting "does not scale", so they started with fewer bits of precision ([slides](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD09/slides/brillout.pdf)).
- **Intervals learn from conflicts (2012 to 2014).** D'Silva, Haller, Kroening and others carried the learning loop of [[CDCL SAT Solving|SAT solvers]] over to ranges of floats. The version built into MathSAT was faster than bit-vector encoding on 80% of its benchmarks, and at least ten times faster on 60% ([FMSD 2014](https://ora.ox.ac.uk/objects/uuid:f163b0c4-e5d2-40e4-8a8b-6815f6619a30)).
- **A shared language (2014 to 2015).** Solvers had disagreed on what operations mean. The SMT-LIB theory and its formal semantics fixed one answer.
- **Better circuits (2019).** SymFPU, a library of encodings by Brain, Schanda and Sun, made CVC4 the best solver "in all but two categories" of its evaluation. Checking it against other solvers and hardware also turned up "tens of thousands of incorrect answers from hundreds of bugs" across existing solvers ([TACAS 2019](https://ora.ox.ac.uk/objects/uuid:605b2822-0e13-4400-a374-aab6df296ea3/files/m50dba2bc2e9b3fa7c6a7474f02700eb2)). Bitwuzla and cvc5 both use SymFPU today.

---

## ***How It Works***

---

*One overview, then the bit-level method and its cost, then the interval family and how it repairs its weak spot, then three supporting ideas: approximation, axioms and pure search.*

Numbers marked "for this note" come from small programs written for it: a floating-point adder and multiplier as and-inverter graphs, and a basic SAT solver. The circuits were compared with exact arithmetic on every input pair of six tiny formats, and on 12.8 million random pairs each for 16 and 32 bits. None of these numbers is output from an SMT solver.

### Four Families

---

*The families differ in what they keep: every bit, a range, a set of theorems, or only a score that says how close a guess is.*

| Family | Represents a float as | Can prove *unsat*? | Tools |
|---|---|---|---|
| **Bit-level** | Sign, exponent and significand bits | Yes | Bitwuzla, cvc5, Z3, MathSAT |
| **Interval** | A range of floats | Yes, given enough splitting | COLIBRI, colibri2, MathSAT's ACDCL mode, OBJCP-FP, RelLens |
| **Axiomatic** | A real number plus a rounding function | Yes, but incomplete | Alt-Ergo, Gappa |
| **Search** | A concrete guess | No | XSat, goSAT, JFS, StageSAT |

The division into four follows [Brain et al.](https://ora.ox.ac.uk/objects/uuid:605b2822-0e13-4400-a374-aab6df296ea3/files/m50dba2bc2e9b3fa7c6a7474f02700eb2)

### Word-Blasting: Build the FPU as a Formula

---

*Every operation becomes four steps on integers: unpack, compute, round, pack. The trick that made it practical is to skip packing and unpacking between operations.*

```mermaid
flowchart LR
    X[x bits] --> U1[Unpack: sign, exponent, significand, flags]
    Y[y bits] --> U2[Unpack]
    U1 --> O[Exact operation, a few extra bits]
    U2 --> O
    O --> R[Round: guard and sticky bit]
    R --> S[Override for NaN, infinity, zero]
    S -->|result used by next operation| O2[Next operation]
    S -->|result compared or stored| P[Pack]
```

**An addition by hand,** with a 4-bit significand. Take $x = 1.101_2 = 1.625$ and $y = 1.011_2 \cdot 2^{-2} = 0.34375$.

1. **Align.** Shift the smaller one right by 2: $0.01011_2$.
2. **Add exactly:** $1.10100_2 + 0.01011_2 = 1.11111_2 = 1.96875$.
3. **Split.** Four bits fit: $1.111$. The first bit that doesn't fit is the **guard** bit, 1. The rest, OR-ed together, is the **sticky** bit, also 1.
4. **Round.** For round-to-nearest-even the rule is

$$
\text{round up} = \text{guard} \wedge (\text{sticky} \vee \text{last kept bit})
$$

*In words: go up if the lost part is more than half a unit, or exactly half and the kept number is odd.* Here it goes up, to $10.000_2 = 2$. The carry runs into the exponent, which is why rounding and packing are tangled together.

The sticky bit is what makes this finite. The alignment shift can be hundreds of places, but one bit remembers whether anything nonzero fell off.

**What is awkward for a solver:**

- **Shifts by an unknown amount.** The alignment distance depends on both exponents, so the formula contains a full barrel shifter.
- **Cancellation.** In $1.0001 - 1.0000$ the leading bits vanish, and the solver has to find the new leading one. SymFPU marks this case as rare so that it can be treated separately.
- **Subnormals** have no hidden bit. SymFPU normalizes them while unpacking. That costs more at the edges and saves a normalization before every rounding.
- **No packing in the middle.** Pack followed by unpack changes nothing, so a chain of operations stays unpacked.

Everything after this is the bit-vector pipeline of [[Bit-Vector Solving and Bit-Blasting]]: rewrite words, build gates, call the SAT solver.

### What It Costs

---

*A float operation costs far more than the integer one of the same width. In multiplication nearly all of it is the integer product hiding inside, so what helps there helps here.*

Gate counts for textbook circuits with rounding fixed to nearest-even, built for this note:

| Format | Add | Multiply | Significand product alone | Less-than | Integer add, same width | Integer multiply, same width |
|---|---|---|---|---|---|---|
| Float16 | 1,244 | 2,085 | 1,056 | 195 | 139 | 1,141 |
| Float32 | 2,725 | 7,710 | 5,424 | 383 | 283 | 4,837 |
| Float64 | 6,128 | 32,589 | 27,348 | 747 | 571 | 19,909 |
| Float128 | 14,048 | 138,379 | 126,108 | 1,467 | 1,147 | 80,773 |

*In words: a float addition is about ten integer additions, because of the two shifters and the rounding. A 64-bit float product needs more gates than a 64-bit integer product even though it multiplies only 53 bits, because it needs all 106 bits of the result to know how to round.*

**What a small SAT solver makes of it** (for this note):

| Claim | Float16 | Float32 | Float64 |
|---|---|---|---|
| `y - x > 0` is `x < y` | 1,139 conflicts | 2,176 | 3,953 |
| `x * 2` is `x + x` | 274 | 870 | 3,832 |
| `x + y` is `y + x` | 29,697 | not tried | not tried |
| `x <= y` implies `x + z <= y + z` (unless NaN) | 199,748 | not tried | not tried |
| `x * y` is `y * x` | no answer in 60 s | not tried | not tried |

- **The rewrite from the start of this note is easy** at every width, about a second for doubles.
- **Order laws are harder than they look.** "Rounding never reverses an order" is one line in a textbook. The SAT solver has to rediscover it through two shifters.
- **Multiplication is the wall,** as with integers. With a 6-bit significand, commutativity took 18,242 conflicts; with 11 bits my solver gave up.
- **False claims fall quickly.** `(x + y) + z = x + (y + z)` was refuted after 247 conflicts, and the flush-to-zero version of the first claim after 83 at 32 bits.

**Leaving the product out.** Bitwuzla's 2024 trick for wide integer products (replace the product by an unknown, add true facts only when needed) applies unchanged, because the significand product *is* a wide integer product. On the pure floating-point logic QF_FP it solved 23 more problems and ran 13% faster on the ones both versions solved; on QF_BVFP it was 45% faster ([CAV 2024](https://yoni206.github.io/cav24.pdf)). On plain bit-vector problems the same trick had cost time.

### Intervals: Shrink Boxes Until One Is Empty

---

*Keep a range for every variable. Use each constraint to cut away values that can't work. If a range becomes empty there is no solution; if nothing shrinks any more, split a range in two and try both.*

This is [[Abstract Interpretation]] with the interval domain, turned into a search. Take $x, y \in [0, 10]$, $z = x + y$ and $z \ge 15$.

- **Forward:** $z \in [0, 20]$, and with the constraint $z \in [15, 20]$.
- **Backward:** $x = z - y \ge 15 - 10$, so $x \in [5, 10]$. The same for $y$.

With floats the endpoints must be computed with rounding in mind. Because rounding keeps order, the endpoints are enough.

**Where it shines.** Let $x, y \in [0, 1]$ and compute $p \leftarrow p \cdot y + x$ four times, starting from $p = x$. Can $p$ exceed 5? Interval reasoning reads off $p \le 1, 2, 3, 4, 5$ and is done after eight operations, at any precision. The circuit has 39,546 gates for 32-bit floats, and my SAT solver needed 7,030 conflicts, growing with each step (413, 1,232, 2,970, 7,030).

**Where it fails.** Let $x \in [0, 1]$ and ask whether $x - x \cdot x$ can exceed 0.3125. The true maximum is 0.25. Interval arithmetic treats the two $x$ as strangers: one could be 1 and the other 0, so the difference could be 1. Only splitting helps:

| Claimed bound on $x - x^2$ | Boxes needed (Float32, for this note) |
|---|---|
| 0.5 | 5 |
| 0.3125 | 19 |
| 0.28125 | 33 |
| 0.2578125 | 77 |

*In words: the closer the claim is to the truth, the more pieces the range has to be cut into.* This is the **dependency problem**. The opening example is worse. There $x$ and $y$ range over all floats, and what decides the answer is how the two relate, which no pair of ranges can express.

### Learning From Intervals

---

*Splitting alone repeats itself. Conflict-driven solvers ask why a box failed and rule out everything that fails for the same reason.*

A SAT solver decides a bit, propagates, hits a conflict and learns a clause. The interval version decides a bound such as $x \ge 0$, propagates ranges, and on a conflict looks for a weaker bound that still causes it. If $x \in [0, 0.1]$ failed and $x \ge 0$ would have failed just as well, then $x < 0$ is learned and holds everywhere ([D'Silva et al., TACAS 2012](https://www.cs.ox.ac.uk/people/leopold.haller/papers/tacas2012.pdf)).

On small C programs with float code, plain interval analysis proved 17 of 33 safe programs. The learning version was on average at least 264 times faster than the bounded model checker CBMC, with no loss of precision on loop-free code. The authors stress that this isn't case splitting: a learned bound is a consequence, not an assumption.

### Fixing the Dependency Problem

---

*Three ways to remember that two quantities are related: a graph of distances, linear equations, and polynomials with an error term.*

- **Distances.** COLIBRI, a constraint solver from CEA, keeps **difference-bound matrices** next to its ranges: tables of facts like $y - x \ge c$, also for floats ([description](https://colibri.frama-c.com/assets/documents/colibri_2026.pdf)). With "$x$ is below $y$" in the table, the opening example no longer depends on ranges. A 2017 talk adds linearization with a simplex solver, and rules for monotonic functions such as square root ([slides](https://frama-c.com/download/framaCDay/FCSD17/talk/10_Bobot.pdf)).
- **Finding repeats first.** OBJCP-FP rebuilds the original expressions from the flattened solver input and shares common parts. $(x+y) \cdot (x+y)$ then becomes a square, which gives tighter ranges. Sharing added about 10 percentage points on 214 benchmarks, and the full solver reached 94% ([Zitoun et al.](https://arxiv.org/pdf/2002.12441)).
- **Taylor models.** RelLens (December 2026) writes each result as a linear polynomial in the inputs plus a small interval that covers rounding and higher-order terms. Shared inputs cancel in the polynomial part. The linear parts of several constraints go to an exact [[Linear Arithmetic in SMT Solvers|simplex solver]], which can find conflicts that no single constraint shows. The same idea drives error bounds in [[Floating-Point Error Analysis Tools|FPTaylor]] ([Li et al.](https://arxiv.org/pdf/2612.01505)).

*For $x - x^2$ around the middle of a box $x = c + r\xi$ with $\xi \in [-1, 1]$, the polynomial is $c - c^2 + (1 - 2c)\,r\,\xi$ and the leftover is $-r^2\xi^2$. At $c = r = 0.5$ this is $0.25 - 0.25\,\xi^2$: the linear terms of the two $x$ have cancelled, and one box shows that the maximum is 0.25 (plus rounding).*

### Approximate First, Then Repair

---

*Solve an easier problem, then try to turn its answer into an answer for the real one. The easier problem can have fewer bits, fixed point, or no rounding at all.*

The 2009 method used two approximations. One keeps only results that are exact at low precision, so any solution it finds is real. The other lets a result be anything between the two nearest low-precision neighbours, so *unsat* is real. Alternating and raising the precision gives a complete procedure ([Brillout et al.](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD09/slides/brillout.pdf)).

UppSAT made this a framework around existing solvers. It solves with small floats, then recomputes the formula from the bottom up in full precision. On 130 satisfiable problems, MathSAT with this wrapper solved 101 instead of 99 and took half the time (8,279 instead of 16,748 seconds). Real arithmetic as the easy problem was "a hit-or-miss approximation" and solved 90 ([Zeljić et al.](https://arxiv.org/pdf/1711.08859.pdf)). See [[Nonlinear Arithmetic in SMT Solvers]] for what that solver does.

### Axioms Over the Reals

---

*Treat rounding as an unknown function that obeys a few theorems. That suits program verifiers, which mix floats with integers, arrays and quantifiers.*

Alt-Ergo's 2017 design has three layers ([Conchon et al.](https://guillaume.melquiond.fr/doc/17-cav-article.pdf)):

1. **Special cases.** If the inputs are finite and nothing overflows, a float addition is $\mathrm{rnd}(a + b)$ over the reals.
2. **Theorems about rnd:** monotonic, unchanged on floats, close to its argument.
3. **A real-arithmetic engine** that supplies bounds.

The interesting part is when to use a theorem. To get from $2 \le a \le 4$ to $2 \le \mathrm{rnd}(a) \le 4$, the solver must instantiate monotonicity with 2 and 4, and no term in the formula says so. Ordinary [[SMT Quantifier Instantiation and Triggers|triggers]] match syntax; these match on the *current bounds* of a term.

On 1,980 conditions from SPARK programs this proved 41%, against 36% for Z3 and 9% for bit-blasting in MathSAT. On the Griggio benchmarks, which are pure float formulas, it proved 2% on its own. **Gappa** works in the same spirit on bounds of rounded expressions, rewrites them to avoid the dependency problem, and writes a proof for Coq or HOL Light. Its authors say plainly that it "is not a complete decision procedure" ([Daumas and Melquiond](https://arxiv.org/pdf/cs/0701186)).

### Search by Optimization and Fuzzing

---

*Turn the formula into a number that is zero exactly at a solution, and minimize it with real hardware floats. Very fast at finding solutions, and silent when there are none.*

- **JFS** compiles the formula to a C++ program that reaches a certain line only for a solution, and lets the fuzzer LibFuzzer look for it. On 160 floating-point problems, none known to be unsolvable, it found 114 solutions, against 125 for MathSAT, 104 for COLIBRI and 102 for Z3 ([FSE 2019](https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2019/FSE.pdf)). See [[Compiler Testing and Fuzzing]].
- **StageSAT** minimizes in three stages: a smooth objective to get close, then distance counted in units in the last place, then single steps between neighbouring floats. On 26 hard satisfiable problems it found 24, Bitwuzla and cvc5 19 each ([PLDI 2026](https://ssrg.ece.vt.edu/papers/pldi26.pdf)).

A result of "no solution" from these tools is a guess. StageSAT says so in its output: `unsat-guess`. For a compiler that means they can find a miscompile but never clear a rewrite.

---

## ***Why Compiler Checkers Struggle With Floats***

---

*Four different obstacles are easily confused: the solver is too slow, the theory differs from the IR, the flag has no definition, or the checker approximates. Only the first gets better with a better solver.*

**1. Hard queries.** LifeJacket (2016) verified 43 LLVM float rewrites, found 8 wrong ones and timed out on 4, with five minutes per query. The authors note that `fdiv` slowed verification down ([paper](https://arxiv.org/pdf/1603.09290)). Alive-FP checked 104 rewrites, found 7 wrong ones, and could not finish 3 at any precision ([SAS 2016](https://people.cs.rutgers.edu/%7Esn349/papers/alive-fp-sas16.pdf)). Small types finish quickly, so a rule can end up confirmed for `half` and nothing else. That is evidence, not a proof for `double`.

**2. The IR is not the theory.** A checker such as [[Translation Validation|Alive2]] has to add everything SMT-LIB leaves out:

| LLVM | SMT-LIB theory | What the checker does |
|---|---|---|
| NaN has bits that a `bitcast` can see | One NaN | Alive2 lets the bits be anything when a NaN is cast to an integer |
| `nnan`, `ninf` | Nothing similar | Result is poison if the promise is broken |
| `nsz` | Nothing similar | Sign of a zero is chosen freely |
| `frem` rounds the quotient toward zero | `fp.rem` rounds it to nearest | Needs its own encoding or an approximation |
| x86 80-bit floats | Not an IEEE format | Not supported in Alive2 |
| Flush-to-zero mode | No such mode | Must be written into the formula by hand |

The rows come from the [Alive2](https://users.cs.utah.edu/~regehr/alive2-pldi21.pdf) and [Alive-FP](https://people.cs.rutgers.edu/%7Esn349/papers/alive-fp-sas16.pdf) papers; the last is my reading of the theory. The `nsz` row hides real bugs. Alive2 caught LLVM folding away an addition of +0 after a multiplication marked `nsz`. The flag lets the product be −0, but adding +0 turns that into +0, so the sum is not free to vary.

**3. Flags without a definition.** `reassoc`, `contract`, `arcp` and `afn` permit a *different* result without saying how different. There is no formula to write. A 2026 LLVM talk sorts the flags exactly this way: value flags "modeled in Alive2", rewrite flags "not well-defined – hard to model" ([Piróg](https://www.llvm.org/devmtg/2026-04/slides/technical_talk/technical_talk_pirog.pdf)). The rewrites that speed up numerical loops need these flags, so the most valuable rewrites are the ones nobody can check. Details are in [[Floating-Point Semantics]].

**4. Approximations in the checker.** If exact reasoning is too expensive, treat `fmul` as an unknown function: equal inputs give equal outputs and nothing more is known. That is enough to check that code was only *moved*, which covers much of what an optimizer does. mlir-tv works this way for tensors ([[Translation Validation]]), and a pull request proposes it for Alive2; it was still open and unreviewed when I read it ([#1095](https://github.com/AliveToolkit/alive2/pull/1095)). Approximations are also code that can be wrong: in March 2025 the authors of Optimuzz found that Alive2's handling of `frem` didn't match LLVM ([post](https://prosys.kaist.ac.kr/optimuzz/posts/wrong-approximation-of-alive2/)).

**What works in practice:**

- **Exact, small rewrites** with comparisons, sign changes, additions or constants. Minotaur checks each candidate through Alive2 with one minute per solver query and still found float rewrites; it reported ten missing float optimizations to LLVM, five of which were implemented by the time of the paper ([Minotaur](https://arxiv.org/pdf/2306.00229)).
- **Constants make products cheap.** In my circuits `x * 2` takes 1,570 gates at 32 bits and `x * (1/3)` 4,284, against 7,710 for a general product.
- **Solving backwards.** For cancelling one unknown there are ready-made conditions: 167 formulas that say when, for instance, $x + s = t$ has a solution $x$ ([CAV 2019](https://cs.stanford.edu/~niemetz/publications/2019/BrainNiemetzPreinerReynoldsBarrettTinelli-CAV19.pdf)). For addition: only if rounding $t - s$ up or down gives an $x$ that works (or $s = t$).

---

## ***Where It Is Now***

---

*As of December 25, 2026: word-blasting leads the competition, intervals are the fastest route to an easy answer, and neither can yet hand over a proof that someone else can check.*

**SMT-COMP 2026, QF_FP, single query, 275 problems** ([results](https://smt-comp.github.io/2026/results/qf_fp-single-query/)):

| Solver | Method | Solved | Of these *unsat* | Solved within 24 s |
|---|---|---|---|---|
| Bitwuzla | word-blasting | **255** | 118 | 193 |
| COLIBRI | intervals and distances | 239 | 104 | **220** |
| cvc5 | word-blasting | 232 | 92 | 164 |
| colibri2 | intervals and distances | 200 | 81 | 174 |
| Z3 (base version of another entry, not competing) | word-blasting | 160 | 67 | 73 |

- **Speed against reach.** COLIBRI's CPU time score is 3,200 seconds, Bitwuzla's 14,223. If you can run two solvers, these two complement each other.
- **With other theories mixed in,** cvc5 moves ahead of COLIBRI: over all quantifier-free float logics (1,476 problems) Bitwuzla solved 1,440, cvc5 1,407 and COLIBRI 1,274 ([results](https://smt-comp.github.io/2026/results/qf_fparith-single-query/)). Compiler queries belong here, since they mix floats with integers and memory.
- **RelLens** did not take part in the competition. In the authors' own runs it solved all 40,651 problems of their SMT-LIB set (Bitwuzla missed 35) and 1,637 of 1,678 problems taken from programs (Bitwuzla 1,615), and its average time, counting a timeout double, was 99% and 45% lower. In the same runs COLIBRI answered *unsat* 15 times where a solution exists. RelLens handles only pure float problems, and `fma`, square root and remainder fall back to plain intervals ([arXiv, December 2026](https://arxiv.org/pdf/2612.01505)).
- **Optimization moves to GPUs.** GradSAT, a single-author preprint from October 2026, runs the first search stage on a GPU and finds as many solutions on the hard set as StageSAT. It doesn't isolate how much its new weighting scheme contributes ([paper](https://arxiv.org/pdf/2610.08808)).
- **A shared component had a bug.** SymFPU produced wrong encodings for some very small, non-standard formats, for example with 2 or 3 exponent bits. Bitwuzla fixed it in 0.10.0 ([November 13](https://releasealert.dev/github/bitwuzla/bitwuzla)) and cvc5 merged the same patches on [November 4](https://github.com/cvc5/cvc5/pull/13135). `Float16`, `Float32`, `Float64` and `Float128` were not affected ([notes](https://github.com/bitwuzla/bitwuzla/releases)). It matters to anyone who tests ideas on toy formats, as this note does (with its own circuits).
- **No proofs yet.** cvc5's 2026 proof format covers every SMT-LIB logic *except* those with floating point. The missing piece is proofs for the SymFPU translation ([CAV 2026](https://hanielbarbosa.com/papers/2026cav.pdf)). RelLens doesn't produce proofs either. See [[Kernel-Checked SMT Proofs in Proof Assistants]].
- **Proof assistants fill part of the gap.** FloatLib for Lean proves its operations correctly rounded and checked 39,994 concrete float test cases in Lean's kernel, but it doesn't search for solutions ([paper](https://arxiv.org/pdf/2609.19352)). A 2026 hardware library verified 32-bit addition for all inputs with an SMT solver. On multiplication and fused multiply-add, Z3, cvc5 and `bv_decide` "all stall", so those were proved by hand-structured Lean proofs that never open the multiplier ([ARCH](https://arxiv.org/pdf/2607.23715)).

---

## ***Trade-offs & Open Problems***

---

*No method is good at both products and ranges. The practical advice is to know which kind of question you have, and the open work is in combining the methods and in proofs.*

| Method | Strong at | Weak at |
|---|---|---|
| Word-blasting | Bit-exact equalities, special values, floats mixed with integers and memory | Products and divisions of unknowns, long chains |
| Intervals | Range questions, long chains, any precision | The same variable twice, equalities, mixed theories |
| Taylor models, distances | Related variables on bounded ranges | Wide ranges, NaN and overflow |
| Axioms | Program verification with quantifiers | Bit-exact puzzles |
| Optimization, fuzzing | Finding a counterexample | Showing there is none |

- **Combining bits and ranges.** A bound like $p \le 5$ is obvious to intervals and expensive for circuits. A sign-of-zero detail is the reverse. Solvers mostly run one or the other.
- **A definition for fast-math.** Until `reassoc` says which results are allowed, no solver can help. One could ask for an error bound instead of equality, which leads to [[Floating-Point Error Analysis Tools|error analysis]], where bit-exact solvers are the wrong tool.
- **Trust.** The word-blasting step is a C++ library that several solvers share, and history shows that such code goes wrong. A verified version, as `bv_decide` has for integers, would close the largest hole. I found no such solver for general float formulas.
- **Small benchmarks.** QF_FP in the competition has 275 problems, and many papers use the same Griggio set of 214. Rankings there say little about peephole rules or numerical kernels.
- **Library functions.** `sin` and `exp` are not in the theory. Their results also differ between libraries ([[Correctly Rounded Math Libraries]]).

---

## ***Resources***

---

*Start with the theory definition and the SymFPU paper. The RelLens paper is the most current overview of the interval side.*

**Start here**

- [SMT-LIB theory of floating-point numbers](https://smt-lib.org/theories-FloatingPoint.shtml), and its semantics: Brain, Tinelli, Rümmer, Wahl, [An Automatable Formal Semantics for IEEE-754](https://homepage.cs.uiowa.edu/~tinelli/papers/BraEtAl-ARITH-15.pdf), ARITH 2015.
- Brain, Schanda, Sun, [Building Better Bit-Blasting for Floating-Point Problems](https://ora.ox.ac.uk/objects/uuid:605b2822-0e13-4400-a374-aab6df296ea3/files/m50dba2bc2e9b3fa7c6a7474f02700eb2), TACAS 2019.

**Bit-level**

- Niemetz and Preiner, [Bitwuzla](https://bitwuzla.github.io/data/NiemetzP-CAV23.pdf), CAV 2023; Niemetz, Preiner, Zohar, [Scalable Bit-Blasting with Abstractions](https://yoni206.github.io/cav24.pdf), CAV 2024.
- Brillout, Kroening, Wahl, [Mixed Abstractions for Floating-Point Arithmetic](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD09/slides/brillout.pdf), FMCAD 2009 (slides); Zeljić et al., [Exploring Approximations using UppSAT](https://arxiv.org/pdf/1711.08859.pdf), 2017.
- Brain et al., [Invertibility Conditions for Floating-Point Formulas](https://cs.stanford.edu/~niemetz/publications/2019/BrainNiemetzPreinerReynoldsBarrettTinelli-CAV19.pdf), CAV 2019.

**Intervals and axioms**

- D'Silva et al., [Numeric Bounds Analysis with Conflict-Driven Learning](https://www.cs.ox.ac.uk/people/leopold.haller/papers/tacas2012.pdf), TACAS 2012; Brain et al., [Deciding Floating-Point Logic with ACDCL](https://ora.ox.ac.uk/objects/uuid:f163b0c4-e5d2-40e4-8a8b-6815f6619a30), FMSD 2014 (abstract only).
- [COLIBRI system description](https://colibri.frama-c.com/assets/documents/colibri_2026.pdf), 2026, and [slides](https://frama-c.com/download/framaCDay/FCSD17/talk/10_Bobot.pdf), 2017; Zitoun et al., [OBJCP-FP](https://arxiv.org/pdf/2002.12441).
- Li et al., [RelLens](https://arxiv.org/pdf/2612.01505), December 2026.
- Conchon et al., [A Three-Tier Strategy for Reasoning About Floating-Point Numbers in SMT](https://guillaume.melquiond.fr/doc/17-cav-article.pdf), CAV 2017; Daumas and Melquiond, [Gappa](https://arxiv.org/pdf/cs/0701186).

**Search**

- Liew et al., [Just Fuzz It](https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2019/FSE.pdf), FSE 2019; Zhang, Fu, Ravindran, [StageSAT](https://ssrg.ece.vt.edu/papers/pldi26.pdf), PLDI 2026; [GradSAT](https://arxiv.org/pdf/2610.08808), 2026.

**In compilers**

- Menendez, Nagarakatte, Gupta, [Alive-FP](https://people.cs.rutgers.edu/%7Esn349/papers/alive-fp-sas16.pdf), SAS 2016; Nötzli and Brown, [LifeJacket](https://arxiv.org/pdf/1603.09290), 2016; Lopes et al., [Alive2](https://users.cs.utah.edu/~regehr/alive2-pldi21.pdf), PLDI 2021; Liu et al., [Minotaur](https://arxiv.org/pdf/2306.00229), OOPSLA 2024.
- Piróg, [fast-math flags in LLVM](https://www.llvm.org/devmtg/2026-04/slides/technical_talk/technical_talk_pirog.pdf), EuroLLVM 2026.

**Results and proofs**

- SMT-COMP 2026: [QF_FP](https://smt-comp.github.io/2026/results/qf_fp-single-query/), [all quantifier-free float logics](https://smt-comp.github.io/2026/results/qf_fparith-single-query/).
- [The Cooperating Proof Calculus](https://hanielbarbosa.com/papers/2026cav.pdf), CAV 2026; George, Adkisson, Anandkumar, [FloatLib](https://arxiv.org/pdf/2609.19352), 2026; [ARCH floating-point types](https://arxiv.org/pdf/2607.23715), 2026.

---

## ***Related Notes***

---

*The rules being checked, the engines underneath, and the tools that ask.*

- [[Floating-Point Semantics]]: which rewrites IEEE 754 and the fast-math flags allow.
- [[Floating-Point Error Analysis Tools]]: how wrong a result can be, the question these solvers don't answer.
- [[Bit-Vector Solving and Bit-Blasting]]: what happens after word-blasting, and why products are hard.
- [[CDCL SAT Solving]]: the learning loop, for bits here and for intervals in ACDCL.
- [[Abstract Interpretation]]: intervals and difference bounds as program analyses.
- [[Nonlinear Arithmetic in SMT Solvers]] and [[Linear Arithmetic in SMT Solvers]]: the real-number engines behind axioms and Taylor models.
- [[SMT Quantifier Instantiation and Triggers]]: how theorems about rounding get used.
- [[Translation Validation]], [[Superoptimization]] and [[Program Synthesis]]: where the compiler queries come from.
- [[Undefined Behavior and Compiler Semantics]]: poison, which `nnan` and `ninf` rely on.
- [[Kernel-Checked SMT Proofs in Proof Assistants]] and [[Unsat Cores and Proof Production in SMT]]: what is missing for floats.
- [[Correctly Rounded Math Libraries]]: proofs about `exp` and `sin`, by other means.
- [[Neural Network Verification]]: usually done over the reals, with this gap left open.
- [[Logic Equivalence Checking]]: the same circuits, checked for hardware.
- [[Compiler Testing and Fuzzing]]: finding wrong float rewrites without a proof.
- [[Certified Floating-Point Decisions on GPUs]]: run-time sign checks, despite the similar name.
- [[Proof Complexity for Solver Builders]]: why swapping the operands of a float addition has short proofs even at bit level.
