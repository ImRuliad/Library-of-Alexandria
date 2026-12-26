---
tags:
  - compilers
  - foundations
  - verification
  - smt
  - bit-vectors
  - sat
  - decision-procedures
status: complete
sources:
  - https://bitwuzla.github.io/data/NiemetzP-CAV23.pdf
  - https://yoni206.github.io/cav24.pdf
  - https://ceur-ws.org/Vol-4289/paper6.pdf
  - https://cca.informatik.uni-freiburg.de/papers/FroehlichKovasznaiBiere-CSR13.pdf
  - https://smt-lib.org/theories-FixedSizeBitVectors.shtml
  - https://link.springer.com/content/pdf/10.1007/978-3-540-73368-3_52.pdf
  - https://www.cs.cmu.edu/~bryant/pubdir/tacas07.pdf
  - http://theory.stanford.edu/~barrett/pubs/HBJ+14.pdf
  - https://repositum.tuwien.at/bitstream/20.500.12708/15525/1/29_Ternary%20Propagation-Based%20Local%20Search%20for%20More%20Bit_Precise%20Reasoning.pdf
  - https://arxiv.org/pdf/1804.05025
  - https://cs.stanford.edu/~niemetz/publications/2022/ZoharIMNNPRBT-VMCAI22.pdf
  - https://www.soundandcomplete.org/vstte2024/vstte2024-paper4-pre_conference_version.pdf
  - https://cs.utexas.edu/~hunt/FMCAD/FMCAD17/preprints/s1p3.pdf
  - https://cca.informatik.uni-freiburg.de/papers/KaufmannBiere-STTT23.pdf
  - https://jodevriendt.com/wp-content/uploads/2020/09/multiplier-proofs.pdf
  - https://arxiv.org/pdf/1705.04302
  - https://www.arxiv.org/abs/2402.16314
  - https://www.arxiv.org/abs/1611.10146
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SAT.2024.6
  - https://arxiv.org/abs/1907.00087v2
  - http://theory.stanford.edu/~barrett/pubs/HBR+.pdf
  - https://api.crossref.org/works/10.1145%2F3763167
  - https://api.crossref.org/works/10.1145%2F3763148
  - https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html
  - https://lean-lang.org/doc/api/Init/Data/BitVec/Bitblast.html
  - https://repositum.tuwien.at/handle/20.500.12708/230477
  - https://smt-comp.github.io/2026/results/qf_bv-single-query/
  - https://smt-comp.github.io/2026/participants/
  - https://github.com/bitwuzla/bitwuzla/releases
  - https://releasealert.dev/github/bitwuzla/bitwuzla
  - https://github.com/cvc5/cvc5/blob/main/NEWS.md
  - https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md
  - https://link.springer.com/chapter/10.1007/978-3-032-22752-2_9
  - https://users.cs.utah.edu/~regehr/papers/pldi15.pdf
  - https://arxiv.org/pdf/1211.0557
  - https://www-old.cs.utah.edu/~regehr/alive2-pldi21.pdf
  - https://www.llvm.org/devmtg/2026-04/slides/technical_talk/technical_talk_bhat.pdf
  - https://arxiv.org/pdf/2609.19583
  - https://arxiv.org/pdf/2605.15163
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Bit-Vector Formula Can Say|What a Bit-Vector Formula Can Say]]
    - [[#Decidable, but Not Cheap|Decidable, but Not Cheap]]
    - [[#From a Word to Gates|From a Word to Gates]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline|The Pipeline]]
    - [[#Word-Level Rewriting|Word-Level Rewriting]]
    - [[#Why Multipliers Are Hard for SAT|Why Multipliers Are Hard for SAT]]
    - [[#Abstraction: Leave the Multiplier Out|Abstraction: Leave the Multiplier Out]]
    - [[#Local Search: Guess and Repair|Local Search: Guess and Repair]]
    - [[#Algebra on the Circuit|Algebra on the Circuit]]
    - [[#Staying at the Word Level|Staying at the Word Level]]
    - [[#Proofs|Proofs]]
- [[#What Compiler Tools Do About It|What Compiler Tools Do About It]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A machine integer is a row of bits, so any question about it can be turned into a circuit and handed to a SAT solver. That translation, bit-blasting, is still the best general method. Multiplication is where it hurts, and most new work is about not building the multiplier.*

- **The standard recipe** is: simplify the formula while it still talks about whole words, translate what is left into gates, convert the gates to clauses, run a [[CDCL SAT Solving|SAT solver]].
- **It is exact.** Overflow, shifts and masks mean what the hardware does, which is why [[Translation Validation]] and [[Superoptimization]] tools use bit-vectors and not mathematical integers.
- **Size grows with the operator.** In a plain textbook encoding, a 64-bit addition takes 571 two-input AND gates and a 64-bit multiplication 19,909 (counted for this note).
- **Size is not the main problem.** Multipliers are hard for SAT solvers even when small: in a 2026 study, showing $a \cdot b = b \cdot a$ with the simplest encoding went from 2 seconds at 9 bits to a timeout at 13 ([Biere et al.](https://ceur-ws.org/Vol-4289/paper6.pdf)).
- **The way out is to add the multiplier last.** Bitwuzla replaces wide products by unknowns and adds true facts about multiplication only when a wrong value shows up. In its evaluation, 80% of the solved problems that used this never needed a multiplier circuit ([CAV 2024](https://yoni206.github.io/cav24.pdf)).
- **As of December 2026**, Bitwuzla and its derivatives lead SMT-COMP, and Lean's `bv_decide`, which proves its *unsat* answers with a verified checker, solved 2,401 problems there against Bitwuzla's 2,475.

---

## ***The Problem***

---

*Compilers rewrite arithmetic on fixed-width integers thousands of times per build. A rewrite that is right for mathematical integers can be wrong for machine ones, and the difference is often a single carry.*

Two ways to average two unsigned numbers:

```llvm
; A                              ; B
%s = add i8 %x, %y               %a = and i8 %x, %y
%r = lshr i8 %s, 1               %o = xor i8 %x, %y
                                 %h = lshr i8 %o, 1
                                 %r = add i8 %a, %h
```

Both compute $\lfloor (x+y)/2 \rfloor$ on paper. May a peephole rule replace A by B? Ask a solver whether any input tells them apart:

```lisp
(set-logic QF_BV)
(declare-const x (_ BitVec 8))
(declare-const y (_ BitVec 8))
(assert (not (= (bvlshr (bvadd x y) #x01)
                (bvadd (bvand x y) (bvlshr (bvxor x y) #x01)))))
(check-sat)
```

The answer has to be *sat*. With $x = 1$ and $y = 255$ the sum wraps to 0, so A returns 0 while B returns 128. Trying all 65,536 pairs shows that 32,640 of them, nearly half, disagree. Put `nuw` ("no unsigned wrap") on the `add` and every one of those pairs is excluded, so the rule becomes valid.

At 8 bits a loop over all inputs settles it. At 64 bits there are $2^{128}$ pairs. The solver has to reason about the carry instead of trying values, and that reasoning is the subject of this note.

| Where the queries come from | Typical question |
|---|---|
| [[Translation Validation]], [[Classic Optimizations\|peephole rules]] | Is the optimized code a refinement of the original? |
| [[Superoptimization]], [[Program Synthesis]] | Is this shorter sequence equal on all inputs? |
| [[Bounds Check Elimination]] | Can `base + idx * size` wrap around? |
| [[Verified Compilers]], instruction selection rules | Does this machine sequence implement that IR operation? |
| [[Binary Lifting and Decompilation]] | Which inputs reach this branch? |
| [[Logic Equivalence Checking]] | Is this netlist still the same multiplier? |

---

## ***Foundations***

---

*Three ideas carry the rest: the theory describes hardware arithmetic exactly, it is decidable but the cost depends on how widths are written, and every operator has a circuit.*

### What a Bit-Vector Formula Can Say

---

*Every variable has a fixed width, all arithmetic wraps, and signedness belongs to the operator, not the value. It is LLVM IR's view of integers without undefined behaviour.*

In SMT-LIB's theory ([definition](https://smt-lib.org/theories-FixedSizeBitVectors.shtml)), `bvadd` and `bvmul` are ordinary addition and multiplication modulo $2^w$. The rest is bitwise logic, shifts, comparisons, and cutting (`extract`) or gluing (`concat`) words.

Two details trip up people who come from compilers:

- **Division by zero has a value.** `bvudiv` by 0 returns all ones and `bvurem` by 0 returns the dividend. Before version 2.6 (2017) this was specified differently; the current choice "simplifies solver implementations". A restoring-division circuit gives these values by itself: comparing with 0 always succeeds, so every quotient bit is 1. LLVM's `udiv` by 0 is undefined behaviour, so a validator must add that condition itself.
- **There is no poison or `nsw`.** Overflow has to be asked about explicitly. SMT-LIB 2.7 has predicates such as `bvumulo` ("does this unsigned product overflow?") for it. See [[Undefined Behavior and Compiler Semantics]].

### Decidable, but Not Cheap

---

*A fixed width means finitely many inputs, so an answer always exists. The surprise is that writing the width as a number makes the problem exponentially harder on paper.*

[[Nonlinear Arithmetic in SMT Solvers|Integer multiplication]] is undecidable; bit-vector multiplication is not, because you could try every input. How expensive it is depends on what counts as the size of the input. The formula `x + y = z` on a million-bit vector is short to write but describes a million-bit adder.

| Quantifier-free formulas with | Widths written in unary | Widths written as ordinary numbers |
|---|---|---|
| Bitwise operations and equality only | NP-complete | NP-complete |
| ... plus shift by one, addition, multiplication by a constant, unsigned comparison | NP-complete | PSPACE-complete |
| ... plus shift by any constant, slicing, or general multiplication | NP-complete | NEXPTIME-complete |

Results from [Fröhlich, Kovásznai and Biere](https://cca.informatik.uni-freiburg.de/papers/FroehlichKovasznaiBiere-CSR13.pdf).

*In words: the more a distant pair of bits can influence each other, the worse it gets.* With bitwise operations no bit ever meets its neighbour. A shift by one lets neighbours talk, and a carry works the same way. A shift by 1,000 connects bits that are far apart.

For compiler queries the widths are small constants like 32 or 64, so the first column is the relevant one: translate to a circuit of polynomial size and solve SAT. That is bit-blasting. In complexity terms nothing better can be hoped for; in practice everything depends on the constant factors and on which SAT problems come out.

### From a Word to Gates

---

*Addition is a chain of one-bit adders, multiplication is one addition per bit of the second operand, and division is one subtraction per bit of the result. So addition grows linearly and the other two quadratically.*

**Addition.** Each position adds two bits and the carry from the right:

$$
s_i = x_i \oplus y_i \oplus c_i \qquad\qquad c_{i+1} = (x_i \wedge y_i) \vee (x_i \wedge c_i) \vee (y_i \wedge c_i)
$$

*In words: the sum bit is 1 when an odd number of the three inputs are 1, and a carry goes out when at least two are.* Lean's library proves this exact circuit equal to `+` for every width; the theorem is called `add_eq_adc` and the carry function `atLeastTwo` ([source](https://lean-lang.org/doc/api/Init/Data/BitVec/Bitblast.html)).

**Multiplication** adds a shifted copy of $x$ for each 1 in $y$:

$$
x \cdot y = \sum_{i=0}^{w-1} y_i \cdot (x \ll i) \pmod{2^w}
$$

**Size.** I built the plain circuits as **and-inverter graphs** (AIGs: only two-input AND gates, with free negation) in a short script:

| Width | `x & y` | `x + y` | `x * y` | `x / y` (restoring) | Clauses for `x * y` |
|---|---|---|---|---|---|
| 8 | 8 | 67 | 253 | 722 | 759 |
| 32 | 32 | 283 | 4,837 | 12,098 | 14,511 |
| 64 | 64 | 571 | 19,909 | 48,770 | 59,727 |
| 256 | 256 | 2,299 | 325,381 | 784,898 | 976,143 |

*These are textbook circuits, checked exhaustively at 4 bits. Real solvers use better ones, so expect smaller numbers with the same growth.*

The last column is the **Tseitin encoding**. Each gate $g = a \wedge b$ gets its own Boolean variable and three clauses:

$$
(\neg g \vee a) \wedge (\neg g \vee b) \wedge (g \vee \neg a \vee \neg b)
$$

*In words: if the gate is on, both inputs are on; if both inputs are on, the gate is on.* The formula stays linear in the size of the circuit, and any solution of the clauses can be read back as values for $x$ and $y$.

---

## ***How We Got Here***

---

*The core recipe has been stable since 2007. What changed is how much is done before the SAT solver sees anything, and, since 2024, how much is kept from it.*

```mermaid
timeline
    title Deciding bit-vectors
    2007 : STP, preprocess words then bit-blast everything (CAV)
         : UCLID, shrink the variables, grow them on demand (TACAS)
    2014 : CVC4 compares eager and lazy solving (CAV)
    2015 : Alive checks LLVM peepholes and hits slow multiplications (PLDI)
    2017 : SMT-LIB 2.6 fixes the value of division by zero
    2018 : Invertibility conditions
    2020 : Ternary propagation-based local search (FMCAD)
    2022 : Int-blasting (VMCAI)
    2023 : Bitwuzla system paper (CAV)
    2024 : Abstraction lemmas in Bitwuzla (CAV)
    2025 : bv_decide, a verified bit-blaster in Lean (OOPSLA)
    2026 : Distributed solving on 768 cores (TACAS) : bv_decide enters SMT-COMP
```

- **Eager wins (2007).** STP did all word-level work up front and then called an unmodified SAT solver. Its principle was to "procrastinate when faced with hard problems": put off any transformation that could blow the formula up. It was built for the queries of EXE, a tool that generates tests for C programs ([Ganesh and Dill](https://link.springer.com/content/pdf/10.1007/978-3-540-73368-3_52.pdf)).
- **Shrink, check, grow (2007).** UCLID gave each variable only a few free bits and sign-extended the rest. A solution of the small problem is a solution of the real one. If there is none, the unsat core shows which parts mattered, and the solver checks just those at full width ([Bryant et al.](https://www.cs.cmu.edu/~bryant/pubdir/tacas07.pdf)). The idea that wide problems often have narrow reasons returns below.
- **Eager versus lazy (2014).** A *lazy* solver lets the main search pick a few constraints at a time and tries cheap reasoning on them first: equality, slicing, inequalities, and bit-blasting last. On 3,786 benchmarks CVC4's eager mode solved 2,912, the lazy mode 3,442, and both run side by side 3,549. Eager was better on hardware equivalence, lazy where the word structure mattered ([Hadarean et al.](http://theory.stanford.edu/~barrett/pubs/HBJ+14.pdf)).
- **Eager again.** Today's leading solvers simplify hard, then bit-blast in one go. Bitwuzla, successor of Boolector, bit-blasts "eagerly" but keeps arrays and functions lazy: they are replaced by unknowns, with lemmas added when a model violates them. Floating point is translated eagerly as well, into bit-vectors ([[Floating-Point Decision Procedures|word-blasting]]) ([CAV 2023](https://bitwuzla.github.io/data/NiemetzP-CAV23.pdf)).

---

## ***How It Works***

---

*First the pipeline and the cheap steps, then why multiplication breaks it, then four ways around the multiplier, and finally how an answer can be checked.*

Numbers marked "for this note" come from small scripts written for it, among them a basic SAT solver of about 60 lines ([[CDCL SAT Solving]] explains how one works). None of them is output from an SMT solver.

### The Pipeline

---

*Each stage tries to finish the job or shrink it for the next. The SAT solver is the strongest engine and the last one, because it no longer knows that the bits once formed words.*

```mermaid
flowchart TD
    F[Bit-vector formula] --> R[Rewrite and preprocess words]
    R -->|became true or false| D[Answer]
    R --> P[Local search, limited effort]
    P -->|found a solution| S[sat]
    P -->|gave up| B[Build and-inverter graph, wide products as unknowns]
    B --> C[Convert to clauses, run SAT solver]
    C -->|unsat| U[unsat]
    C -->|model| K{Products correct?}
    K -->|yes| S
    K -->|no: add a lemma| B
```

This is Bitwuzla's design in outline, put together from its [2023](https://bitwuzla.github.io/data/NiemetzP-CAV23.pdf) and [2024](https://yoni206.github.io/cav24.pdf) papers. Local search is optional there. Yices2, cvc5 and Z3 share the spine (rewrite, circuit, clauses, SAT) and differ in the extras. CaDiCaL is Bitwuzla's default SAT solver and the one Yices2 used in the 2026 competition.

### Word-Level Rewriting

---

*One rule applied to whole words can delete thousands of gates. It is the same job as InstCombine, done for a solver instead of a CPU.*

| Before | After | What it saves |
|---|---|---|
| `x + 0`, `x & x` | `x` | an operator |
| `x * 8` | `x << 3` | all the additions |
| `a - b = c` | `b + c = a` | a negation |
| `concat(a, b) = concat(c, d)` | `a = c` and `b = d` | lets each half be simplified alone |
| `3 * x = 7` (8 bits) | `x = 173` | the whole constraint |

**Solving linear equations.** The last row deserves a look. Odd numbers have a multiplicative inverse modulo $2^w$. At 8 bits $3 \cdot 171 = 513 \equiv 1$, so multiplying both sides by 171 gives $x = 7 \cdot 171 \bmod 256 = 173$. An even coefficient loses information instead: $2x = 6$ has two solutions, $3$ and $131$, because the top bit of $x$ is shifted out. STP's linear solver handles both cases in polynomial time and can remove single low bits of a variable ([Ganesh and Dill](https://link.springer.com/content/pdf/10.1007/978-3-540-73368-3_52.pdf)).

**Sharing.** AIGs are built with hash-consing, so the same gate is never created twice; this is value numbering for circuits. Operands are sorted, which gives a small free win and shows its limit at the same time (32 bits, counted for this note):

- `x + y` and `y + x` produce the *same* graph. The equality becomes "true" while the circuit is being built, and no SAT solver runs.
- `x * y` and `y * x` share only the two lowest result bits. The second product adds 4,305 new gates to the first one's 4,837.

**The risk.** Rewriting can also hurt. A rule that looks deep into a term may duplicate something that was shared, so Bitwuzla sorts its rules into levels and warns that deep ones "can potentially destroy sharing of subterms" ([CAV 2023](https://bitwuzla.github.io/data/NiemetzP-CAV23.pdf)). This is the ordering problem that [[E-Graphs and Equality Saturation]] avoids by keeping all versions.

### Why Multipliers Are Hard for SAT

---

*The two circuits for a·b and b·a add the same bits in a different order, so almost nothing inside them matches. A SAT solver works gate by gate and has no notion of "the same sum, regrouped".*

Take the simplest possible question, whether $x \cdot y \ne y \cdot x$ has a solution, with two shift-and-add multipliers. This is what the small SAT solver written for this note needed:

| Width | Conflicts until *unsat* |
|---|---|
| 4 | 96 |
| 5 | 467 |
| 6 | 2,154 |
| 7 | 8,023 |
| 8 | 36,271 |
| 9 | 129,237 |

*In words: every extra bit costs about four times as much work.* For contrast, the same solver proves the 64-bit identity $x + y = (x \oplus y) + 2(x \wedge y)$ with 2,060 conflicts. Chained adders are fine; grids of adders are not.

Good solvers have the same problem further out. Armin Biere wrote in 2016 that no known technique handled this beyond 16 bits when the problem arrives as plain clauses. Beame and Liew then proved that short proofs exist, so the trouble is in finding them ([arXiv 1705.04302](https://arxiv.org/pdf/1705.04302)). Regrouping is worse than swapping: an October 2026 preprint shows that $(a \cdot b) \cdot c = a \cdot (b \cdot c)$ has no polynomial resolution proof for common multiplier circuits ([Liew](https://arxiv.org/html/2610.08988)). See [[Proof Complexity for Solver Builders]].

A 2026 study by Biere, Brain, Kroening, Manthey and Tautschnig takes the proofs apart ([Pragmatics of SAT](https://ceur-ws.org/Vol-4289/paper6.pdf)):

- **Carries are to blame.** Keep the same grid of partial products but drop the carries (multiplication over GF(2), the "carry-less" kind [[CRC and GF(2) Code Generation|used in CRCs]]). At 9 bits the conflicts fall from 940,195 to 3,686.
- **The shape of the adder tree matters little.** For integers, a chain and a parallel tree took nearly the same time at 8 bits (5.65 and 5.78 seconds).
- **Hints helped little.** Telling the solver which partial products correspond did not shorten the search. Restricting it to the strip of the circuit that the known short proof uses cut the conflicts to a third, still 272,390 at 9 bits.
- **The encoding helps.** Counting the ones in each column first and propagating carries in a second pass ("comba-cs") makes the two circuits look alike to CaDiCaL, which can then merge them (the authors infer this; they didn't switch the merging off to test it):

| $a \cdot b = b \cdot a$, CaDiCaL, seconds | 9 bits | 11 bits | 13 bits |
|---|---|---|---|
| Shift and add | 2.19 | 60.8 | over 120 |
| Dadda tree | 0.59 | 3.38 | over 120 |
| comba-cs | 0.16 | 0.95 | 3.21 |

At 16 bits comba-cs needs 5.4 seconds. The same paper is sober about the effect in general: on 66 sampled SMT-COMP problems the old and the new encoding solved the same number, 34.

The merging step relies on **clausal congruence closure**, which recovers gates from the clauses and unifies equal ones inside the SAT solver ([SAT 2024](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SAT.2024.6)). It is the SAT solver rebuilding some of the structure that bit-blasting threw away. [[Logic Equivalence Checking]] does the same on the circuit and calls it SAT sweeping.

### Abstraction: Leave the Multiplier Out

---

*Replace the product by an unknown word. Solve. If the unknown got an impossible value, add a true and cheap fact about multiplication that forbids it. Build the real circuit only if nothing else works.*

This is the loop from [[Nonlinear Arithmetic in SMT Solvers|incremental linearization]], moved to machine arithmetic. For $t = x \cdot s$, Bitwuzla tries four kinds of facts in order ([Niemetz, Preiner, Zohar, CAV 2024](https://yoni206.github.io/cav24.pdf)):

| Step | Fact | Says |
|---|---|---|
| 1. Written by hand | $s = 2^i \Rightarrow t = x \ll i$ | multiplying by a power of two is a shift |
| | $t[0] = x[0] \wedge s[0]$ | odd times odd is odd, anything else is even |
| | $((-s \mid s)\ \&\ t) = t$ | $t$ has at least as many trailing zeros as $s$ |
| 2. Found by a synthesizer | $t \ne (1 \mid (x + s))$ | (true, but nobody would have thought of it) |
| 3. Single values | $x = 3 \wedge s = 6 \Rightarrow t = 18$ | rules out one wrong value |
| 4. Last resort | $t = x \cdot s$, bit-blasted | the full circuit |

**An alignment example.** A compiler knows that `size` is a multiple of 4 and wants to conclude that `n * size` is too, at any width. The negated question is

$$
s \mathbin{\&} 3 = 0 \;\wedge\; t = n \cdot s \;\wedge\; t \mathbin{\&} 3 \ne 0
$$

1. Forget the product. Now $n = 0,\ s = 0,\ t = 1$ is a solution.
2. Check it: $0 \cdot 0 \ne 1$, and the trailing-zeros fact is violated. Add it.
3. $s$ ends in two zeros, so $t$ must as well. That contradicts $t \mathbin{\&} 3 \ne 0$: *unsat*.

At 256 bits the fact costs about 2,550 gates and the multiplier 325,381 (textbook circuits, counted for this note). A SAT solver would find this particular argument in the full circuit too. The gain is that the circuit is never built.

**How good are the facts?** At width 4 there are 4,096 combinations of $x$, $s$, $t$, and 256 of them are correct. The hand-written facts leave 704, so they rule out 88% of the wrong ones; I recomputed that number and it matches the paper. Adding the synthesized ones leaves 490, or 94%. They were found by asking a synthesizer for statements that follow from multiplication at width 4, then checking them up to width 256.

**What it buys.** On 15,000 generated equivalence problems from 16 to 8,192 bits, solved instances went from 11,961 to 14,142. On the general SMT-LIB collection the count barely moved (148,492 to 148,554 of 155,269) and QF_BV got about a third slower, which is why only wide operators are abstracted. The release that turned it on by default uses it from 33 bits up ([0.8.0 notes](https://github.com/bitwuzla/bitwuzla/releases)).

### Local Search: Guess and Repair

---

*Start with random inputs, look at which operator got the wrong value, and work backwards to an input that would fix it. Fast at finding solutions, unable to show there are none.*

SAT solvers can do local search on bits; bit-vector solvers do it on words. Assume the formula must be true and push that wish down one path towards an input. At each operator, ask: *what value should this operand have, given the other one?*

Example at 8 bits: the search needs $x \cdot 6 = 4$ and may change $x$.

- **Is there such an $x$?** The **invertibility condition** for $x \cdot s = t$ is $((-s \mid s)\ \&\ t) = t$. Here $6$ has one trailing zero and $4$ has two, so yes.
- **Pick one:** $x = 86$ or $x = 214$, since $86 \cdot 6 = 516 \equiv 4 \pmod{256}$.
- If the target were $5$, no $x$ would work, because an even factor can't give an odd product. The search then picks a value for $x$ that would work with *some* other $s$, and repairs $s$ later.

The trailing-zeros fact from the previous section is this same condition, reused as a lemma. There are 162 such conditions, one per operator and relation, about half found by a synthesizer ([Niemetz et al.](https://arxiv.org/pdf/1804.05025)). The 2020 version also tracks bits that are already known to be fixed, so it doesn't propose impossible values. Given enough time it finds a solution if one exists, and it can't conclude *unsat* ([FMCAD 2020](https://repositum.tuwien.at/bitstream/20.500.12708/15525/1/29_Ternary%20Propagation-Based%20Local%20Search%20for%20More%20Bit_Precise%20Reasoning.pdf)). So solvers give it a small budget first and then bit-blast. Known-bits tracking is also a compiler analysis; see [[Dataflow Analysis]] and [[Abstract Interpretation]].

### Algebra on the Circuit

---

*Gates can be written as polynomials over the integers. Then "this circuit multiplies" is one polynomial identity, and checking it means substituting and watching terms cancel. Good for clean multipliers, fragile otherwise.*

With variables that are 0 or 1:

$$
u = v \wedge w \;\leadsto\; u = vw \qquad\qquad u = v \oplus w \;\leadsto\; u = v + w - 2vw
$$

A half adder has carry $c = a \wedge b$ and sum $s = a \oplus b$. It should satisfy $2c + s = a + b$. Substitute:

$$
2c + s = 2ab + (a + b - 2ab) = a + b
$$

*In words: the messy product terms of the carry and the sum cancel exactly.* A whole multiplier is a grid of such adders. Start from "output word minus product of input words", substitute gate by gate from outputs to inputs, and the circuit is correct exactly when nothing is left ([Ritirc, Biere, Kauers, FMCAD 2017](https://cs.utexas.edu/~hunt/FMCAD/FMCAD17/preprints/s1p3.pdf)). This is a Gröbner basis computation in which the basis comes for free. How large the polynomial gets on the way depends on the adder in the last stage: [[XOR and Algebraic Reasoning in Solvers#Rewriting a Multiplier to Zero|measured here]].

It scales far beyond SAT: the AMulet2 tool verified all 384 architectures of a 64-bit benchmark set within 300 seconds each, and was tested on simple multipliers of up to 2,048 bits. The catch is the fast adder in the last stage of real multipliers. Its chains of OR gates turn into polynomials with exponentially many terms. AMulet2 cuts that adder out, puts a simple one in, and lets a SAT solver prove the two adders equal, which SAT does well ([Kaufmann and Biere](https://cca.informatik.uni-freiburg.de/papers/KaufmannBiere-STTT23.pdf)).

Counting arguments help in a similar way. Solvers based on pseudo-Boolean constraints can state "these columns have the same sum" in one line. Two of them together proved commutativity of 256-bit array multipliers in 329 seconds, after being told which partial products are equal ([Liew et al.](https://jodevriendt.com/wp-content/uploads/2020/09/multiplier-proofs.pdf)); see [[Pseudo-Boolean Proof Logging]]. Both approaches are for circuits with a multiplier-shaped specification, not for a random mix of masks, shifts and branches.

### Staying at the Word Level

---

*Other solvers never go down to bits, or do so only for a few operators. None beats bit-blasting overall, but each solves problems that bit-blasting can't.*

- **Int-blasting.** Write $x \cdot y$ as $(x \cdot y) \bmod 2^w$ over the integers and use [[Nonlinear Arithmetic in SMT Solvers|integer methods]]. Bitwise operators become the hard part. It solved 24 of 35 smart-contract problems with 256-bit words, against 16 for Bitwuzla at the time, but about 35,000 general benchmarks against 41,220 ([VMCAI 2022](https://cs.stanford.edu/~niemetz/publications/2022/ZoharIMNNPRBT-VMCAI22.pdf)). Available in cvc5 and Z3.
- **Forbidden intervals.** PolySAT, a Z3 plug-in, tracks for each variable which ranges of values are excluded, and reports a conflict when they cover all $2^w$ values. It solved fewer problems than the bit-blasters in total, but 135 that Z3's bit-blaster didn't ([Rath et al., 2024](https://www.soundandcomplete.org/vstte2024/vstte2024-paper4-pre_conference_version.pdf)).
- **Gröbner bases modulo $2^w$** decide systems of polynomial equations without gates ([Song, Fu, Zhang](https://www.arxiv.org/abs/2402.16314)). Lean's `grind` uses related ring reasoning.
- **Recognizing hand-made multipliers.** Code that builds a 64-bit product from four 32-bit ones hides the multiplication. A preprocessing step can find the pattern and state the equality to the plain product ([Chakraborty, Gupta, Jain](https://www.arxiv.org/abs/1611.10146)).
- **All widths at once.** For formulas without general products, automata and induction can prove a rewrite for *every* width. Lean has verified versions; they solved all the Hacker's Delight problems tried but at most 27% of LLVM's peephole rewrites ([OOPSLA 2025](https://api.crossref.org/works/10.1145%2F3763148)).

### Proofs

---

*A SAT solver's proof covers only the clauses. Someone still has to show that the clauses mean the same as the original formula. Two answers exist: verify the translator once, or skip the translation.*

| Part of the pipeline | Who vouches for it |
|---|---|
| Word-level rewriting | A proof step per rule, or a verified simplifier |
| Circuit construction | A proof per gate, or a bit-blaster proved correct once |
| Clauses | Simple, but must be covered too |
| SAT search | DRAT or LRAT proof, checked separately ([[Clausal Proof Checking for SAT]]) |

- **Prove every step.** CVC4 connected each term to its list of bits and added the SAT proof. Logging cost 11 to 22% of solving time, but checking was "an order of magnitude slower than solving" ([Hadarean et al.](http://theory.stanford.edu/~barrett/pubs/HBR+.pdf)). Later work plugged in DRAT proofs from an off-the-shelf SAT solver ([Ozdemir et al.](https://arxiv.org/abs/1907.00087v2)).
- **Verify the translator.** Lean's `bv_decide` simplifies with proved rules, builds the AIG with proved algorithms borrowed from Bitwuzla and Z3, calls CaDiCaL, and checks the LRAT proof with a proved checker ([docs](https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html)). It trusts Lean's compiler as well as the kernel. How this fits with other approaches is in [[Kernel-Checked SMT Proofs in Proof Assistants]].
- **Don't bit-blast.** Roole (FMCAD 2026) assigns each bit 0, 1 or unknown, evaluates the original formula on such words, and splits an unknown bit when the result is unclear. The proof is just the list of splits; 16,169 of 17,486 were under 1 kB. A checker written in Lean replays them. It confirmed 17,433 of 27,758 unsatisfiable benchmarks, with almost no success on families that need equality reasoning, where `bv_decide` stays close to Bitwuzla ([Onderka, Biere, Fleury](https://repositum.tuwien.at/handle/20.500.12708/230477)).

A *sat* answer needs none of this. Plug the values in and evaluate.

---

## ***What Compiler Tools Do About It***

---

*Most compiler queries finish in seconds. The ones that don't nearly always contain a product or a division of two unknowns, and tool authors have collected a small set of workarounds.*

**The pattern in the numbers.** Alive verified most LLVM peephole rules in seconds, but some with multiplication or division took "several hours or longer" at larger widths. The same file was also the buggiest: 6 of its 44 translated rules were wrong ([PLDI 2015](https://users.cs.utah.edu/~regehr/papers/pldi15.pdf)). Hard to verify and easy to get wrong go together here. Alive2 gives Z3 one minute per query because five minutes would add less than 5% more proofs ([PLDI 2021](https://www-old.cs.utah.edu/~regehr/alive2-pldi21.pdf)). A 2026 paper lists a still-open case: Alive2 ran for two hours on `(x /u y) * y <= x` at 32 bits without an answer ([Trivet](https://arxiv.org/pdf/2609.19583)).

| Workaround | What you give up |
|---|---|
| Check at a smaller width (Alive limits operand widths for slow rules) | A proof for the real width; bugs that need many bits |
| Treat the product as an unknown function ([STOKE](https://arxiv.org/pdf/1211.0557) does this for 64-bit multiply) | Rewrites that change the multiplication itself |
| Prove one lemma about the product separately and assume it | Your time |
| Use a ring prover for pure algebra (`grind` in Lean) | Masks, shifts, comparisons |
| Try a second kind of solver (int-blasting for 256-bit words) | Simplicity |
| Let a language model write a Lean proof | Minutes per rule; the kernel still checks the result |

**Constants are fine.** Most multiplications in compiler output are by a constant, and those are far cheaper: 32-bit `x * 0xAB` takes 988 gates in the textbook circuit instead of 4,837. That covers [[Division by Constants and Strength Reduction|strength reduction and division by constants]], such as $\lfloor x/3 \rfloor = (171x) \gg 9$ for 8-bit $x$ computed in 16 bits (checked for all 256 values).

**A width as a variable.** Checking a rule at every combination of widths multiplies the work. In an April 2026 LLVM talk, Bhat, Stefanesco, Rennie, Regehr and Grosser encoded the width itself as a bit-vector and masked every operand to it. One rule about zero- and sign-extension needs about 18.5 hours with Alive, which has to try 262,144 width combinations. With widths as variables such a family is a single Bitwuzla call; the slides show one second for their simplest rule ([slides](https://www.llvm.org/devmtg/2026-04/slides/technical_talk/technical_talk_bhat.pdf)).

---

## ***Where It Is Now***

---

*As of December 25, 2026: bit-blasting still wins, almost every strong entry is built on Bitwuzla, and verified solving has come within a few percent of unverified solving.*

**SMT-COMP 2026, QF_BV, single query, 2,540 problems, 1,200 seconds** ([results](https://smt-comp.github.io/2026/results/qf_bv-single-query/)):

| Solver | Solved | Remark |
|---|---|---|
| Bitwuzla-MachBV | **2,495** | winner; derived from Bitwuzla |
| Bitwuzla | 2,475 | winner of the 24-second category |
| Yices2 | 2,469 | 3 wrong answers, so ranked below every error-free entry |
| bv_decide | 2,401 | every *unsat* checked by a verified checker |
| cvc5 | 2,375 | |
| Z3-GEX | 2,229 | derived from Z3, whose base version solved 2,084 |
| Roole | 677 | no bit-blasting |

- **Verified is nearly free now.** `bv_decide` solved 97% of what Bitwuzla did and more than cvc5. A variant called `bv_decide-nokernel` solved three more. I couldn't open its system description, so what exactly it skips is a guess from the name.
- **MachBV** comes from Shaowei Cai's group and collaborators ([participants](https://smt-comp.github.io/2026/participants/)). I couldn't read its description either, so this note doesn't say what it changes.
- **Bitwuzla** had three feature releases this year. 0.9.0 (March) added interpolation for QF_BV, useful for [[Craig Interpolation in Synthesis and Verification|model checkers]]. 0.10.0 (November) reduced clause output and AIG memory and moved to CaDiCaL 3.0.1 ([notes](https://github.com/bitwuzla/bitwuzla/releases)). 0.11.0 followed on November 21 and a patch, 0.11.1, on December 2 ([dates](https://releasealert.dev/github/bitwuzla/bitwuzla)); their notes weren't readable for this note.
- **The abstraction idea is spreading.** cvc5 1.4.0 added its own refinement for products, division and remainder behind `--bv-abstraction`, and 1.4.2 extended it to products of more than two factors. The same release fixed a rewrite rule for signed comparisons of products that could give a wrong *unsat* ([NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md)).
- **Z3** added a local-search engine as a side process (4.13.4 to 4.15.5) and an int-blasting solver (4.12.5). Versions 5.0.0 and 5.1.0 fixed several bugs in the latter, one of them a soundness bug ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)).
- **More cores.** Bitwuzla connected to the distributed SAT solver Mallob gained a factor of 9.9 on one 48-core machine and 15.6 on 768 cores, averaged over problems that take Bitwuzla at least 300 seconds ([TACAS 2026](https://link.springer.com/chapter/10.1007/978-3-032-22752-2_9)). Useful for one hard proof, wasteful for many small ones.
- **Zero-knowledge circuits** are a new customer. BitModEq turns finite-field equations into bit-vector goals inside Lean and finishes them with `bv_decide`, solving 737 of 1,318 problems from the CirC compiler against 621 for cvc5 ([Pertseva et al., 2026](https://arxiv.org/pdf/2605.15163)).

---

## ***Trade-offs & Open Problems***

---

*There is one general method and a ring of specialists around it. The open questions are when to call which, and how to tell a hopeless query from a slow one.*

| Method | Strong at | Weak at |
|---|---|---|
| Bit-blasting | Mixed logic, masks, widths up to 64, *sat* and *unsat* | Products of unknowns, widths of 256 and up |
| Abstraction lemmas | Wide products whose exact value doesn't matter | Problems that need the full product; small overhead elsewhere |
| Local search | Finding solutions quickly | Can't show *unsat* |
| Int-blasting | Wide words, mostly arithmetic | Bitwise operators |
| Circuit algebra | Showing that a circuit is a multiplier | Anything that isn't |
| Intervals, Gröbner bases modulo $2^w$ | Inequalities; equations | Mixed formulas |
| Verified bit-blasting | Answers you can trust | A few percent of the hardest problems, memory for proofs |

- **Predicting time.** Four extra bits made commutativity go from 2 seconds to a timeout, while a 64-bit adder identity is instant. No solver tells you in advance which kind you have. Timeouts in verifiers are hard to act on for that reason ([[Proof Stability in Auto-Active Verifiers]]).
- **Short proofs that nobody finds.** Commutativity has polynomial-size proofs. Closing the gap between what exists and what search finds is open, and the 2026 attempts to guide the solver with hints gained a factor of three at best.
- **Combining word and bit reasoning.** Local search and bit-blasting run one after the other and share nothing. The PolySAT authors also see a mix as the promising direction.
- **Evidence from benchmarks is narrow.** Encodings and lemmas that give large factors on multiplier problems change almost nothing on the general collection, so both statements "solved" and "irrelevant" can be supported, depending on the benchmark.
- **Proofs for abstraction.** Synthesized lemmas were checked by solvers up to width 256. A proof-producing version needs each one proved for all widths, or for the width in use.

---

## ***Resources***

---

*Start with the two Bitwuzla papers for how a modern solver is put together, then the 2026 encoding study for why multipliers resist.*

**Start here**

- Niemetz and Preiner, [Bitwuzla](https://bitwuzla.github.io/data/NiemetzP-CAV23.pdf), CAV 2023; Niemetz, Preiner, Zohar, [Scalable Bit-Blasting with Abstractions](https://yoni206.github.io/cav24.pdf), CAV 2024.
- Biere, Brain, Kroening, Manthey, Tautschnig, [Proof-Guided SAT Encoding Selection for Bit-Vector Multiplication](https://ceur-ws.org/Vol-4289/paper6.pdf), Pragmatics of SAT 2026.
- [SMT-LIB theory of fixed-size bit-vectors](https://smt-lib.org/theories-FixedSizeBitVectors.shtml).

**Background**

- Ganesh and Dill, [A Decision Procedure for Bit-Vectors and Arrays](https://link.springer.com/content/pdf/10.1007/978-3-540-73368-3_52.pdf), CAV 2007 (STP); Bryant et al., [Deciding Bit-Vector Arithmetic with Abstraction](https://www.cs.cmu.edu/~bryant/pubdir/tacas07.pdf), TACAS 2007.
- Hadarean et al., [A Tale of Two Solvers](http://theory.stanford.edu/~barrett/pubs/HBJ+14.pdf), CAV 2014.
- Fröhlich, Kovásznai, Biere, [complexity of bit-vector logics with binary-encoded widths](https://cca.informatik.uni-freiburg.de/papers/FroehlichKovasznaiBiere-CSR13.pdf), CSR 2013.

**Multipliers**

- Ritirc, Biere, Kauers, [column-wise verification of multipliers with computer algebra](https://cs.utexas.edu/~hunt/FMCAD/FMCAD17/preprints/s1p3.pdf), FMCAD 2017; Kaufmann and Biere, [AMulet2](https://cca.informatik.uni-freiburg.de/papers/KaufmannBiere-STTT23.pdf), STTT 2023.
- Beame and Liew, [Towards Verifying Nonlinear Integer Arithmetic](https://arxiv.org/pdf/1705.04302), 2017; Liew et al., [Verifying Properties of Bit-vector Multiplication Using Cutting Planes Reasoning](https://jodevriendt.com/wp-content/uploads/2020/09/multiplier-proofs.pdf).
- Biere et al., [Clausal Congruence Closure](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SAT.2024.6), SAT 2024 (abstract only).

**Other engines**

- Niemetz et al., [On Solving Quantified Bit-Vectors Using Invertibility Conditions](https://arxiv.org/pdf/1804.05025), 2018; Niemetz and Preiner, [Ternary Propagation-Based Local Search](https://repositum.tuwien.at/bitstream/20.500.12708/15525/1/29_Ternary%20Propagation-Based%20Local%20Search%20for%20More%20Bit_Precise%20Reasoning.pdf), FMCAD 2020.
- Zohar et al., [Bit-Precise Reasoning via Int-Blasting](https://cs.stanford.edu/~niemetz/publications/2022/ZoharIMNNPRBT-VMCAI22.pdf), VMCAI 2022; Rath et al., [PolySAT](https://www.soundandcomplete.org/vstte2024/vstte2024-paper4-pre_conference_version.pdf), 2024.
- Song, Fu, Zhang, [strong Gröbner bases for bit-vectors](https://www.arxiv.org/abs/2402.16314) and Chakraborty, Gupta, Jain, [Matching Multiplications in Bit-Vector Formulas](https://www.arxiv.org/abs/1611.10146) (abstracts only).
- Schreiber, Niemetz, Preiner, [Bitwuzla and Mallob](https://link.springer.com/chapter/10.1007/978-3-032-22752-2_9), TACAS 2026.

**Proofs**

- Böving et al., [Interactive Bitvector Reasoning using Verified Bit-Blasting](https://api.crossref.org/works/10.1145%2F3763167), OOPSLA 2025 (abstract only), with the [`bv_decide` docs](https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html) and the [verified circuits](https://lean-lang.org/doc/api/Init/Data/BitVec/Bitblast.html).
- Onderka, Biere, Fleury, [Lean Certified Bitvector Solving without Bitblasting](https://repositum.tuwien.at/handle/20.500.12708/230477), FMCAD 2026.
- Hadarean et al., [Fine-Grained SMT Proofs for the Theory of Fixed-Width Bit-Vectors](http://theory.stanford.edu/~barrett/pubs/HBR+.pdf); Ozdemir et al., [DRAT-based proofs in CVC4](https://arxiv.org/abs/1907.00087v2), 2019 (abstract only).

**In compilers**

- Lopes et al., [Alive](https://users.cs.utah.edu/~regehr/papers/pldi15.pdf), PLDI 2015, and [Alive2](https://www-old.cs.utah.edu/~regehr/alive2-pldi21.pdf), PLDI 2021.
- Bhat et al., [Toward a More Declarative InstCombine](https://www.llvm.org/devmtg/2026-04/slides/technical_talk/technical_talk_bhat.pdf), EuroLLVM 2026; [Trivet](https://arxiv.org/pdf/2609.19583), 2026.

---

## ***Related Notes***

---

*The tools that ask these questions, the solvers next door, and the proof formats that make the answers checkable.*

- [[CDCL SAT Solving]]: the engine that gets the clauses, and why it learns so little from multipliers.
- [[Translation Validation]], [[Superoptimization]] and [[Program Synthesis]]: the main sources of bit-vector queries in compilers.
- [[Nonlinear Arithmetic in SMT Solvers]]: the same products over the integers, and the lemma loop that abstraction borrows.
- [[Linear Arithmetic in SMT Solvers]]: fast, but blind to wraparound.
- [[Clausal Proof Checking for SAT]]: DRAT and LRAT, the proofs that come out at the bottom.
- [[Kernel-Checked SMT Proofs in Proof Assistants]] and [[Unsat Cores and Proof Production in SMT]]: where `bv_decide` sits among other checked solvers.
- [[Pseudo-Boolean Proof Logging]]: counting arguments, which make multipliers easy.
- [[Logic Equivalence Checking]]: the hardware side, with AIGs and SAT sweeping.
- [[Binary Decision Diagrams]]: the older way to compare circuits.
- [[Verified Compilers]]: verified rewrites that rest on `bv_decide`.
- [[Undefined Behavior and Compiler Semantics]]: what has to be added on top of plain bit-vectors.
- [[E-Graphs and Equality Saturation]]: rewriting without committing to an order.
- [[Craig Interpolation in Synthesis and Verification]] and [[Symbolic Model Checking]]: users of incremental bit-vector solving.
- [[Classic Optimizations]] and [[Bounds Check Elimination]]: the rewrites being checked.
- [[Proof Stability in Auto-Active Verifiers]]: what slow queries do to a verified project.
- [[Floating-Point Decision Procedures]]: floats turned into bit-vector formulas, with a wide product inside every multiplication.
- [[Proof Complexity for Solver Builders]]: why regrouping a product should happen before bit-blasting.
- [[Symmetry Breaking in SAT]]: the preprocessing that helps when a query has many interchangeable parts, which arithmetic identities mostly don't.
- [[XOR and Algebraic Reasoning in Solvers]]: algebra on circuits in more depth: term counts, guess and prove, and proofs in Lean.
- [[CRC and GF(2) Code Generation]]: What carry-less multiplication is used for once it reaches machine code.
- [[Division by Constants and Strength Reduction]]: where constant multiplications come from, and the inequality that proves them right without a solver.
- [[Bit Permutation Code Generation]]: fixed permutations are free for a bit-blaster (renamed variables) and awkward for a CPU.
- [[Multiword Arithmetic and Montgomery Multiplication]]: wide multiplication in real code, proved with proof assistants because solvers struggle with it.
- [[Verified Assembly and Machine-Code Proofs]]: proofs about real instruction sequences, where solvers do the small steps and people or agents the rest.
