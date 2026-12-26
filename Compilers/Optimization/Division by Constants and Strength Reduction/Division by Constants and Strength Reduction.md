---
tags:
  - compilers
  - optimization
  - code-generation
  - integer-arithmetic
  - strength-reduction
status: complete
sources:
  - https://gmplib.org/%7Etege/divcnst-pldi94.pdf
  - https://arxiv.org/pdf/2012.12369
  - https://arxiv.org/pdf/1902.01961
  - https://arxiv.org/pdf/2412.03680
  - https://arxiv.org/html/2604.07902
  - https://ridiculousfish.com/blog/posts/labor-of-division-episode-iii.html
  - https://fuchsia.googlesource.com/third_party/github.com/ridiculousfish/libdivide/+/HEAD/doc/divide_by_constants_codegen_reference.c
  - https://lemire.me/blog/2026/10/31/beating-the-compiler-at-signed-32-bit-division/
  - https://zenn.dev/herumi/articles/const-div-revised5?locale=en
  - https://github.com/llvm/llvm-project/pull/181288
  - https://github.com/llvm/llvm-project/pull/240810
  - https://github.com/llvm/llvm-project/pull/189287
  - https://github.com/llvm/llvm-project/issues/238449
  - https://github.com/llvm/llvm-project/issues/232598
  - https://llvm.org/docs/doxygen/DivisionByConstantInfo_8cpp_source.html
  - https://reviews.llvm.org/D70053
  - https://gcc.gnu.org/pipermail/gcc-patches/2026-July/723590.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2026-July/723657.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2026-July/723660.html
  - https://gcc.opensuse.org/gcc-doxygen/expmed_8cc.html
  - https://www.mail-archive.com/gcc-bugs@gcc.gnu.org/msg878557.html
  - https://github.com/golang/go/issues/79780
  - https://github.com/openjdk/jdk/pull/31033
  - https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2025-December/101084.html
  - https://ratatoskr.run/bpf/2026/04/7947322/t
  - https://uops.info/html-instr/DIV_R32.html
  - https://uops.info/html-instr/DIV_R64.html
  - https://bbv.xania.org/202512/04-multiplying-integers
  - https://research.ibm.com/publications/multiplication-by-integer-constants
  - https://compcert.org/doc/html/compcert.backend.SelectDivproof.html
  - https://kyberslash.cr.yp.to/faq.html
  - https://en.wikipedia.org/wiki/Barrett_reduction
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Multiply by a Slightly Wrong Fraction|Multiply by a Slightly Wrong Fraction]]
    - [[#When the Error Is Small Enough|When the Error Is Small Enough]]
    - [[#Three Things Called a Correction|Three Things Called a Correction]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Unsigned Division|Unsigned Division]]
    - [[#The 33-Bit Problem and Four Ways Out|The 33-Bit Problem and Four Ways Out]]
    - [[#Signed Division|Signed Division]]
    - [[#Exact Division and Divisibility|Exact Division and Divisibility]]
    - [[#Remainders|Remainders]]
    - [[#Multiplying by a Constant|Multiplying by a Constant]]
    - [[#Divisors Known Only at Run Time|Divisors Known Only at Run Time]]
- [[#Worked Example: Five Ways to Divide by 7|Worked Example: Five Ways to Divide by 7]]
- [[#What Compilers Do|What Compilers Do]]
- [[#How We Know the Magic Numbers Are Right|How We Know the Magic Numbers Are Right]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Dividing by a known number is multiplying by a rounded version of its inverse. The whole subject is about how much rounding you can afford, and what to do when the constant comes out one bit too long.*

- **The trick.** `x / 10` becomes `(x * 3435973837) >> 35`. It is exact for every 32-bit `x`, not an approximation.
- **Why it is exact.** Rounding the constant up makes the result slightly too big. A quotient only changes if that excess crosses the next whole number, and with enough bits it never does.
- **The snag.** For about 23% of 32-bit divisors, 7 among them, "enough bits" means 33. Compilers spent thirty years patching around the missing bit with extra instructions.
- **2026 fixed that.** On 64-bit CPUs one wide multiply handles all 33 bits. The change is in LLVM and GCC, and halved the latency of `x / 7` in my test.
- **Testing `x % 7 == 0` needs no division at all.** One multiply by an inverse and one compare.
- **Watch the flags.** GCC with `-Os`, and Clang with `-Oz`, may keep the real divide instruction. If `x` is secret, that is a [[Constant-Time Code Generation|timing leak]].

---

## ***The Problem***

---

*Division is the slowest common integer instruction, and programs divide by constants all the time: digits, dates, hash buckets, array strides.*

Measured latencies for unsigned divide, in cycles ([32-bit](https://uops.info/html-instr/DIV_R32.html), [64-bit](https://uops.info/html-instr/DIV_R64.html), uops.info; ranges depend on operands):

| CPU | 32-bit | 64-bit |
|---|---|---|
| Skylake | 23 to 28 | up to 90 |
| Ice Lake, Alder Lake-P | 10 to 15 | 14 to 18 |
| Zen 2 | 8 to 25 | 8 to 41 |
| Zen 4 | 9 to 14 | 9 to 19 |
| Zen 5 | 10 to 13 | 10 to 18 |

A multiply takes [3 or 4](https://bbv.xania.org/202512/04-multiplying-integers). Dividers have become much better, but a chip can still start a multiply every cycle and a divide only every 6 or so.

**Strength reduction** is the general name for swapping an expensive operation for cheaper ones with the same result. This note covers the arithmetic kind, where one operand is a constant. The kind that turns `i * stride` into a running sum is in [[Loop Optimizations#Strength Reduction and LSR|Loop Optimizations]].

Powers of two are easy: `x / 8` is `x >> 3` for unsigned `x`. Everything else needs the rest of this note.

---

## ***Foundations***

---

*You need one inequality. It tells you which constants work, and it is short enough to check by hand.*

### Multiply by a Slightly Wrong Fraction

---

*There is no integer 1/7. There is an integer very close to 2³⁵/7.*

Pick a power of two $2^k$ and round the scaled inverse **up**:

$$
c = \left\lceil \frac{2^k}{d} \right\rceil, \qquad
\left\lfloor \frac{n}{d} \right\rfloor \overset{?}{=} \left\lfloor \frac{c \cdot n}{2^k} \right\rfloor
$$

*In words: multiply by a whole number that is a hair more than $2^k/d$, then shift the $2^k$ away.*

Why not round down? Then exact multiples fall just short. I tried $d = 7$, $c = \lfloor 2^{34}/7 \rfloor$ on all $2^{32}$ inputs. It is wrong 613,566,756 times, and that is exactly the number of positive multiples of 7: 7 / 7 gives 0, 14 / 7 gives 1, and so on.

### When the Error Is Small Enough

---

*The error grows with n. The input that suffers first is the largest one that sits just below a multiple of d.*

Call the rounding error $e = c \cdot d - 2^k$. It lies between 0 and $d - 1$. Write $n = qd + r$. Then

$$
\frac{c \cdot n}{2^k} = q + \frac{r}{d} + \frac{e \cdot n}{d \cdot 2^k}
$$

*In words: the true quotient, plus the remainder part, plus the damage from rounding.* The floor is still $q$ as long as the last two terms stay below 1. The tightest case is $r = d - 1$, which leaves room for only $1/d$. So:

$$
e \cdot n_{\max} < 2^k
$$

where $n_{\max}$ is the largest input with remainder $d - 1$. *In words: the error times the worst input must not reach the power of two.*

This is an exact test, not just a safe one: [if it fails, some input gives a wrong answer](https://arxiv.org/pdf/2012.12369). (I compared it with brute force for all 8-bit divisors and 17,978 constants. No mismatch.) Granlund and Montgomery's original condition, $e \le 2^{k-32}$ for 32-bit inputs, is [simpler and slightly stricter](https://gmplib.org/%7Etege/divcnst-pldi94.pdf). The difference matters [[#What Compilers Do|below]].

**For $d = 7$ and 32-bit inputs:**

| $k$ | $c$ | Bits in $c$ | $e$ | $e \cdot n_{\max} < 2^k$? |
|---|---|---|---|---|
| 32 | 613,566,757 | 30 | 3 | No |
| 33 | 1,227,133,514 | 31 | 6 | No |
| 34 | 2,454,267,027 | 32 | 5 | No |
| 35 | 4,908,534,053 | **33** | 3 | **Yes** |

The $k = 34$ row nearly works. It first fails at $n$ = 3,435,973,841, and on 2.9% of all inputs. "Works on everything I tried" is a real danger here.

### Three Things Called a Correction

---

*Texts say "a correction step is needed" about three different things. Keeping them apart clears up most of the confusion.*

| Correction | Why it is there | Can it be avoided? |
|---|---|---|
| **Bit fix-up** | The constant needs $N+1$ bits, the register has $N$ | Yes, [[#The 33-Bit Problem and Four Ways Out\|four ways]] |
| **Sign fix-up** | C rounds toward zero, shifts round down | Only if `x` can't be negative |
| **Quotient fix-up** (Barrett) | The estimate may be one too small, so subtract $d$ once more if needed | Yes, by choosing a more precise constant |

[Barrett's 1986 method](https://en.wikipedia.org/wiki/Barrett_reduction) for cryptography rounds the constant *down* and ends with "if the remainder is still $\ge d$, subtract $d$". That suits [[Multiword Arithmetic and Montgomery Multiplication|big numbers]], where more precision costs more than one compare. A compiler has a fixed input range, so it picks a constant for which the error can't show.

With polynomials instead of integers there is no error to correct at all. That is the version in [[CRC and GF(2) Code Generation#Barrett: Divide by Multiplying|CRC and GF(2) Code Generation]].

---

## ***How We Got Here***

---

*Special cases in the 1970s, a general method in 1994, and then a long pause until 64-bit machines were taken seriously.*

```mermaid
timeline
    title From special divisors to one multiply
    1973 : Jacobsohn, divisors of 2^k - 1
    1976 : Artzy, Hinds and Saal, divisibility test
    1986 : Bernstein, multiply with shifts and adds : Barrett, for RSA
    1994 : Granlund and Montgomery, any constant : GCC 2.6
    2005 : Robison, round down and add
    About 2010 : ridiculous_fish, same idea, libdivide
    2019 : Lemire, Kaser and Kurz, remainder without quotient
    2021 : Exact bounds for both roundings
    2026 : 33-bit constants in one multiply, LLVM and GCC
```

- **Before 1994** compilers knew some divisors. [Granlund and Montgomery](https://gmplib.org/%7Etege/divcnst-pldi94.pdf) name work at HP (1987) as the foundation of a general approach, which Alverson built for the Tera machine (1991). They also note that IBM's RS/6000 compilers used multiplication for some divisors but never for unsigned division.
- **1994** made it general and put it in GCC 2.6. On whole programs the gain was small: at most about 3% on SPEC'92, up to about 30% where hashing dominated. Converting numbers to decimal got up to 4.6 times faster on the machines of the day (12 times on the Alpha, a figure the authors themselves call artificial).
- **Warren's book** *Hacker's Delight* reworked the search for the constant. [LLVM's code](https://llvm.org/docs/doxygen/DivisionByConstantInfo_8cpp_source.html) names it as its source.
- **2005 to about 2010**: the "round down" variant was found by Robison and, independently, by the blogger [ridiculous_fish](https://ridiculousfish.com/blog/posts/labor-of-division-episode-iii.html), who at the time believed it was new. (His series started in February 2010; the page of this episode shows no date.)
- **2026**: Mitsunari and Hoshino pointed out that the 33-bit fix-up is [a leftover from 32-bit CPUs](https://arxiv.org/html/2604.07902).

---

## ***How It Works***

---

*One recipe per kind of question: quotient, signed quotient, exact quotient, "does it divide?", remainder, and product. All assembly is real output from GCC 13 or Clang 18 unless marked.*

```mermaid
flowchart TD
    A["x op constant d"] --> B{"What is asked?"}
    B -->|"x * d"| M["Shifts, adds, LEA<br/>or just multiply"]
    B -->|"x / d"| C{"d a power of 2?"}
    C -->|yes| D["Shift<br/>(signed: add a bias first)"]
    C -->|no| E{"Constant fits<br/>in N bits?"}
    E -->|yes| F["Multiply high, shift"]
    E -->|no| G["Even d: shift x first<br/>Odd d: wider multiply,<br/>round down, or fix-up"]
    B -->|"x % d == c"| H["Multiply by inverse,<br/>compare"]
    B -->|"x % d"| I["x - d * quotient"]
```

### Unsigned Division

---

*The good case: one multiply, one shift.*

`x / 10` for 32-bit `x`:

```asm
mov   eax, edi
mov   edx, 3435973837      ; ceil(2^35 / 10)
imul  rax, rdx
shr   rax, 35
```

Here $e = 2$, and $2 \cdot n_{\max}$ is far below $2^{35}$.

Now and then even the shift is free. `x / 641` is `(x * 6700417) >> 32`, because $641 \cdot 6700417 = 2^{32} + 1$, so $e = 1$. (That product is Euler's factoring of the fifth Fermat number.) On a machine with a multiply-high instruction it is a single step.

### The 33-Bit Problem and Four Ways Out

---

*Going through all 2,147,483,616 divisors below 2³¹ that aren't powers of two, I count 23.06% that need 33 bits. The 2026 paper has the same figure. Half of them, the odd ones, have no easy way out.*

**1. Shift first (even divisors).** `x / 14` is `(x >> 1) / 7`. After the shift, `x` has only 31 bits, the error has less room to grow, and a 32-bit constant is enough:

```asm
shr   eax                  ; x >> 1
imul  rax, rdx             ; rdx = 2454267027, the k = 34 constant from the table
shr   rax, 34
```

That leaves the odd divisors: 11.5% of all.

**2. The classic fix-up (1994).** Split the 33-bit constant into $2^{32} + m$. Then $c \cdot x = 2^{32}x + m x$. Adding $x$ back could overflow, so the code averages instead:

```asm
mov   eax, edi
imul  rax, rax, 613566757  ; m
shr   rax, 32              ; h = high half of m * x
sub   edi, eax
shr   edi                  ; (x - h) / 2
add   eax, edi             ; = (x + h) / 2, without overflow
shr   eax, 2
```

Seven instructions, nearly all waiting for the one before.

**3. Round down and add one.** Take $c = \lfloor 2^{34}/7 \rfloor$, which has 32 bits, and compute $c \cdot (n + 1)$. The small extra push makes up for rounding down. For every divisor, [at least one of the two roundings fits](https://ridiculousfish.com/blog/posts/labor-of-division-episode-iii.html): the two errors add up to $d$, so they can't both be large. In 64-bit arithmetic it is one multiply and one add:

```c
q = ((uint64_t)x * 2454267026 + 2454267026) >> 34;
```

**4. A wider multiply (2026).** On a 64-bit CPU, 33 bits are nothing special. Shift the constant left in advance, by $64 - k$, so that the quotient lands exactly in the high 64 bits of the product:

$$
\left\lfloor \frac{x \cdot c}{2^{35}} \right\rfloor
= \left\lfloor \frac{x \cdot (c \cdot 2^{29})}{2^{64}} \right\rfloor
$$

*In words: move the shift into the constant, where it costs nothing.* GCC's new output, [from the patch](https://gcc.gnu.org/pipermail/gcc-patches/2026-July/723657.html):

```asm
movabsq $2635249153617166336, %rax   ; 4908534053 << 29
movl    %edi, %edx
mulx    %rax, %rax, %rax             ; keep only the high half
```

Naming the same register twice in `mulx` is legal and [leaves the high half in it](https://zenn.dev/herumi/articles/const-div-revised5?locale=en). On AArch64 the instruction is `umulh`.

**None of this helps for 64-bit `x`.** There the constant can need 65 bits and there is no wider register. `uint64_t / 7` still gets the fix-up.

### Signed Division

---

*C rounds toward zero, so negative numbers need one more step. If your value is never negative, say so in the type.*

**Powers of two are no longer free.** Shifting $-1$ right gives $-1$, but $-1 / 8$ must be 0. So 7 is added first if `x` is negative:

```asm
lea    eax, [rdi + 7]
test   edi, edi
cmovns eax, edi            ; x >= 0: no bias
sar    eax, 3
```

Four instructions, against one `shr` for unsigned.

**Other divisors.** Multiply and shift as before, which rounds down, then add 1 for negative `x`. Compilers do that by subtracting `x >> 31`, which is $-1$ or 0. `x / 3` in GCC:

```asm
movsx rax, edi
sar   edi, 31
imul  rax, rax, 1431655766
shr   rax, 32
sub   eax, edi             ; + 1 if x was negative
```

**A smaller version of the bit problem.** The constant must fit a *signed* register. For 7 it is 2,454,267,027, just over $2^{31}$. Compilers store it as a negative number and add `x` back afterwards. In October 2026 Lemire showed that this step is unnecessary too on 64-bit machines: a 32-bit signed value times a 32-bit unsigned constant always [fits in 64 bits](https://lemire.me/blog/2026/10/31/beating-the-compiler-at-signed-32-bit-division/).

```c
q = ((int64_t)x * 2454267027) >> 34;   // same constant, no fix-up
q -= x >> 31;                          // rounding toward zero
```

He finds that 376 of the 990 divisors from 3 to 1000 are affected. Latency for `x / 7` drops from 10 cycles to 8 on an Intel server chip. I checked the formula for 7 on all $2^{32}$ values.

### Exact Division and Divisibility

---

*If you know there is no remainder, you can multiply by a true inverse. And if you don't know, the same multiply tells you.*

Modulo $2^{32}$, every odd number has an exact inverse. For 7 it is 0xB6DB6DB7, since $7 \cdot 3067833783 = 5 \cdot 2^{32} + 1$. So for multiples of 7, multiplying and keeping the *low* half gives the quotient. No shift, no high half, no fix-up.

**Pointer subtraction is the everyday use.** `p - q` for 12-byte structs divides a byte distance that must be a multiple of 12:

```asm
sub   rsi, rdx
sar   rsi, 2               ; the factor 4
imul  rax, rsi             ; rax = inverse of 3 mod 2^64
```

**Divisibility.** What if `x` is *not* a multiple? Multiplying by an odd number shuffles all $2^{32}$ values without collisions. The multiples of 7 land on 0, 1, 2, … up to 613,566,756, one each. Those places are now taken, so every other `x` must land higher:

```asm
imul  edi, edi, 0xB6DB6DB7
cmp   edi, 613566756
setbe al                   ; x % 7 == 0
```

| Variant | Extra step |
|---|---|
| Even divisor, `x % 10 == 0` | Rotate right by 1 after multiplying by the inverse of 5. An odd `x` puts a 1 in the top bit and fails the compare |
| Other remainder, `x % 10 == 3` | Subtract first |
| Signed `x` | Add an offset, to shift the range up to start at 0 |

Granlund and Montgomery [described the test in 1994](https://gmplib.org/%7Etege/divcnst-pldi94.pdf). LLVM got the general form [in November 2019](https://reviews.llvm.org/D70053). GCC 13 and Clang 18 both use all the variants in this table (own test).

### Remainders

---

*Compilers compute the quotient, multiply back and subtract. There is a direct way, but the two big compilers don't use it.*

The usual `x % 7` is `x - 7 * (x / 7)`: two multiplies and a subtraction. That throws information away. The low bits of $c \cdot x$, which the shift discards, are the *fraction* $r/d$. [Lemire, Kaser and Kurz](https://arxiv.org/pdf/1902.01961) keep them:

```c
uint64_t c = UINT64_MAX / 7 + 1;                 // ceil(2^64 / 7)
uint64_t frac = c * x;                           // fraction part of x / 7
uint32_t r = ((unsigned __int128)frac * 7) >> 64;
```

- **It needs more bits:** the fraction itself must be accurate. For 32-bit `x`, 64 fraction bits are always enough.
- **It brings a divisibility test for free:** `frac < c`. Slightly simpler than the inverse, and the same for even divisors.
- **Gain:** up to about 30% over GCC's and Clang's remainders on Skylake in the paper. On ARM the advantage mostly went away.

### Multiplying by a Constant

---

*The original strength reduction. Once a big win, now a small one, because multipliers got fast.*

On x86, `lea` computes `a + b * {1, 2, 4, 8}` in one instruction, so it multiplies by 3, 5 and 9. The rest are combinations:

| Constant | GCC 13 | Clang 18 |
|---|---|---|
| 7 | `8x - x` | the same |
| 25 | `lea` ×5, `lea` ×5 | the same |
| 28 | `(8x - x) << 2` | `9x`, times 3, plus `x` |
| 45 | `3x`, then `48x - 3x` | `9x`, times 5 |
| 100 | ×5, ×5, `<< 2` | `imul` |
| 522 | `imul` | `imul` |

**How the compiler finds them.** [Bernstein's 1986 paper](https://research.ibm.com/publications/multiplication-by-integer-constants) laid out methods with shifts, adds and subtracts, and a variant ran in IBM's PL.8 compiler. GCC tries [three starting points](https://gcc.opensuse.org/gcc-doxygen/expmed_8cc.html): the constant, its negative, and the constant minus one. It takes the cheapest if it beats the multiply.

**How often it pays.** For all constants from 2 to 1024 at `-O2`, GCC 13 avoids `imul` for 248 of 1,023 and Clang 18 for 83 (own count). The bar is a 3-cycle multiply, so a chain of four simple steps can only tie or lose. If you write out shifts for 522 yourself, the compiler [turns them back into `imul`](https://bbv.xania.org/202512/04-multiplying-integers).

Finding the truly shortest sequence is a search problem, as in [[Superoptimization]].

### Divisors Known Only at Run Time

---

*If the same divisor is used many times, compute the magic number once at run time.*

- **[libdivide](https://fuchsia.googlesource.com/third_party/github.com/ridiculousfish/libdivide/+/HEAD/doc/divide_by_constants_codegen_reference.c)** works out constant, shift and method for a given divisor. Its reference code uses "round down" for odd divisors that would need the extra bit.
- **fastmod** precomputes $2^{64}/d$ and uses the direct remainder method.
- **Compilers don't do this for you**, as far as I found. A loop with a fixed but unknown divisor keeps its divide instruction.

For many multiplications modulo the same odd number, [[Multiword Arithmetic and Montgomery Multiplication#Montgomery or Barrett|Montgomery form]] is faster still: 1.3 ns against 3.0 for a 64-bit modulus in my test.

Working out the constant costs a division or two itself, so it pays only after several uses. The gain is also shrinking. On an Intel server chip Lemire measured 1.72 ns for the divide instruction and 0.77 ns for fastmod. On Apple's M4 it was [0.44 against 0.38](https://lemire.me/blog/2026/10/31/beating-the-compiler-at-signed-32-bit-division/).

---

## ***Worked Example: Five Ways to Divide by 7***

---

*Same function, five programs, all checked on every 32-bit input. The old fix-up costs about a nanosecond more than it has to.*

| Method | Independent divisions (ns each) | Each needs the last (ns each) |
|---|---|---|
| `div` instruction | 1.50 | 3.00 |
| 33-bit fix-up (GCC 13's own output) | 0.53 | 2.25 |
| **Wide multiply (2026)** | **0.36** | **1.25** |
| Round down, add | 0.33 | 1.25 |
| *For comparison: `x / 10`, no fix-up* | *0.38* | *1.25* |
| *Empty loop with one XOR* | *0.25* | *0.25* |

What to read from it:

1. **Dividing by 7 now costs the same as dividing by 10.** The unlucky divisors have caught up.
2. **The gain is mainly in latency.** A wide CPU overlaps independent divisions and hides most of the seven instructions.
3. **"Round down" would have done as well** on a 64-bit machine, at least with GCC. It needs no 64-bit constant either.

And for the remainder:

| Method | Independent | Chained |
|---|---|---|
| `x % 7`: `div` | 1.50 | 4.00 |
| `x % 7`: quotient, multiply back | 0.67 | 3.11 |
| `x % 7`: direct (Lemire and others) | 0.48 | 1.91 |
| `x % 7 == 0`: `div` | 1.50 | 4.70 |
| `x % 7 == 0`: through the quotient | 0.74 | 3.57 |
| `x % 7 == 0`: inverse and compare | 0.40 | 1.90 |

**What was run.** C with GCC 13 at `-O2`, no vectorization, 4,096 random inputs, best of many runs, on a shared cloud VM with an Intel Xeon (model 207). The chained numbers include one XOR. Built with Clang 18, most times came out 20 to 25% higher in the same order, and chained "round down" came out worse, at 1.82. Trust the ratios, not the second digit.

---

## ***What Compilers Do***

---

*Every serious compiler has the 1994 method. They differ in which constants they accept, when they give up, and how much they know about the input.*

| Question | GCC | LLVM |
|---|---|---|
| **Test for a good constant** | [Granlund and Montgomery's](https://arxiv.org/pdf/2012.12369) sufficient condition | [Warren's](https://llvm.org/docs/doxygen/DivisionByConstantInfo_8cpp_source.html), with the worst input $n_{\max}$ |
| **Known small input** | `x <= 60000` was ignored (GCC 13, own test) | Used: it switches to a 16-bit division (Clang 18, own test) |
| **`-Os`** | Real `div`, even `idiv` for `x / 8` (GCC 13) | Still multiplies (Clang 18) |
| **`-Oz`** | | Real `div` |

- **The two tests really do differ.** For 7.6% of 32-bit divisors, the 1994 condition asks for 33 bits where 32 are enough (own count). The smallest odd one is 102,807. There GCC 13 emits the seven-instruction fix-up and Clang 18 a plain multiply and shift.
- **Range information goes further than either takes it.** For 16-bit `x`, `(x * 74899) >> 19` divides by 7 without any fix-up inside a 32-bit register (checked for all 65,536 values). GCC 13 and Clang 18 both emit a 16-bit fix-up sequence anyway. An [open GCC report](https://www.mail-archive.com/gcc-bugs@gcc.gnu.org/msg878557.html) adds that smaller constants are also cheaper to load on Arm.
- **Vectors pay more.** AVX2 has no "high half of 32 × 32" instruction. GCC multiplies the odd and the even lanes separately, blends them, and then still does the fix-up. The 2026 wide multiply is [for scalars only](https://github.com/llvm/llvm-project/pull/181288). See [[Vectorization]].
- **128-bit values** get a pretty trick. `x / 10` is halving plus `/ 5`. To divide by 5, both compilers first get the *remainder*, by adding the two 64-bit halves. That works because $2^{64}$ leaves remainder 1 when divided by 5, so it is "casting out nines" in base $2^{64}$. Subtract the remainder, and the division is exact, so an inverse finishes it.
- **Some targets don't bother.** Clang 18 calls a library routine on Cortex-M0 and AVR, and emits the plain divide for BPF (own test). A patch to do it in Linux's x86 BPF JIT was [turned down in April 2026](https://ratatoskr.run/bpf/2026/04/7947322/t) with "Adding this to JIT is not an option". The maintainer pointed to LLVM as the place for it.

**When to do it is a question too.** Once a division has become multiplies and shifts, later passes can't see that it was one. A 2025 proposal for HotSpot's C2 [delays the rewrite](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2025-December/101084.html), since doing it early hid the value's range from the type analysis. LLVM does it late, in the code generator. It is one more case of the ordering problem that [[E-Graphs and Equality Saturation]] tries to avoid.

---

## ***How We Know the Magic Numbers Are Right***

---

*For 32 bits you can simply try everything. For 64 bits you need the theorem, and there are machine-checked versions of it.*

| Method | Reach |
|---|---|
| **Try all inputs** | One 32-bit divisor takes seconds. All divisors at once, or 64 bits: hopeless |
| **Check the inequality** | One comparison per divisor, any width. This is what a compiler's search does |
| **Machine-checked proof** | [CompCert](https://compcert.org/doc/html/compcert.backend.SelectDivproof.html) proves Granlund and Montgomery's theorems 4.2 (unsigned) and 5.1 (signed) in Coq, and that its own parameter search only returns valid constants. See [[Verified Compilers]] |
| **Solver** | Fine for a *constant* divisor at modest widths, painful otherwise. See [[Bit-Vector Solving and Bit-Blasting]] and [[Translation Validation]] |

CompCert's design is worth copying. The search for the constant is ordinary untrusted code. A small check afterwards tests the inequality, and only the check is proved.

**The theorem doesn't cover the code around it.** Issue titles in LLVM's tracker from 2026 describe a wrong result for a *vector* division in which one lane divides by 1 ([#232598](https://github.com/llvm/llvm-project/issues/232598)). By its title, the cause was a separate pass that misread an undefined shift amount in that lane. I could read only the title, not the discussion.

---

## ***Where It Is Now***

---

*As of late December 2026. A thirty-year-old optimization had its busiest year since 1994.*

- **LLVM, unsigned.** The one-multiply form was merged [by March 10](https://zenn.dev/herumi/articles/const-div-revised5?locale=en) and in the [current source](https://llvm.org/docs/doxygen/DivisionByConstantInfo_8cpp_source.html). The authors measured 1.67 times faster on Sapphire Rapids and 1.98 times on Apple M4. The second instruction selector, GlobalISel, followed [on November 24](https://github.com/llvm/llvm-project/pull/240810).
- **GCC, unsigned.** Both patches [went in on July 12](https://gcc.gnu.org/pipermail/gcc-patches/2026-July/723660.html), so they should ship in GCC 17 (my inference from the date).
- **Signed.** Still open. Lemire's trick is from October 31, and an [LLVM request](https://github.com/llvm/llvm-project/issues/238449) for the same thing followed on November 3. Its author reports 26 to 30% less latency, but also that vectorized loops got slower in an earlier attempt, and that divisors which don't need the fix-up got slower on AArch64. So it should apply only where the constant is "negative", and only to scalars. A smaller x86-64 change, taking the sign from `x` rather than from the product, was [still open](https://github.com/llvm/llvm-project/pull/189287) at that point.
- **Go** has [an issue](https://github.com/golang/go/issues/79780) asking for the same 33-bit improvement, reported against Go 1.26.3. The reporter measured 38% less time for 7, 19 and 107. This is from a copy of the page dated September 27, 2026, which didn't show whether the issue was open or closed.
- **Java.** A rewrite of C2's constant division was [in review](https://github.com/openjdk/jdk/pull/31033) in September. The motive is interesting: C2 wants fast *unsigned* division to compute trip counts of long loops (see [[Loop Bound Analysis]]).
- **MSVC** 19.50 and Clang 18 still had the old sequence [in March 2026](https://arxiv.org/html/2604.07902).

---

## ***Trade-offs & Open Problems***

---

*Mostly a solved problem. What remains is bits, bytes and secrets.*

- **Size against speed.** The multiply version is longer than `div`, and size-optimizing builds may keep the divide.
- **That choice can leak secrets.** [KyberSlash](https://kyberslash.cr.yp.to/faq.html) came from dividing a secret by a public constant. With `gcc -Os` on x86, and on RISC-V even with `-O3`, that was a real divide with data-dependent timing. Don't rely on the optimizer here. Write the multiply yourself. See [[Constant-Time Code Generation]].
- **64-bit values with unlucky divisors** still need the fix-up or "round down", and neither compiler used the latter in my tests.
- **The direct remainder** has been known since 2019. GCC 13 and Clang 18 don't use it. I found no public decision explaining why; the weaker results on ARM may be part of it (my guess).
- **Decompilers have to undo all this**, turning 0x92492493 back into "divide by 7". See [[Binary Lifting and Decompilation]].
- **Practical advice:** use unsigned types for values that can't be negative, make divisors compile-time constants where you can (a constant bucket count, say), and don't write the magic numbers by hand unless the data is secret.

---

## ***Resources***

---

*Start with ridiculous_fish for the intuition, then the 2021 paper for the clean theorem. The 1994 paper is still very readable.*

**Papers**

- Granlund and Montgomery, [Division by Invariant Integers using Multiplication](https://gmplib.org/%7Etege/divcnst-pldi94.pdf), PLDI 1994.
- Lemire, Bartlett, Kaser, [Integer Division by Constants: Optimal Bounds](https://arxiv.org/pdf/2012.12369), 2021: necessary and sufficient conditions for both roundings.
- Lemire, Kaser, Kurz, [Faster Remainder by Direct Computation](https://arxiv.org/pdf/1902.01961), 2019.
- Mitsunari and Hoshino, [Optimization of 32-bit Unsigned Division by Constants on 64-bit Targets](https://arxiv.org/html/2604.07902), 2026, and Mitsunari's [article](https://zenn.dev/herumi/articles/const-div-revised5?locale=en).
- Li, [Classic Round-Up Variant of Fast Unsigned Division by Constants](https://arxiv.org/pdf/2412.03680), 2024: every step of the proof written out.
- Bernstein, [Multiplication by Integer Constants](https://research.ibm.com/publications/multiplication-by-integer-constants), 1986 (abstract read).

**Explanations**

- ridiculous_fish, [Labor of Division, Episode III](https://ridiculousfish.com/blog/posts/labor-of-division-episode-iii.html), and the [libdivide reference code](https://fuchsia.googlesource.com/third_party/github.com/ridiculousfish/libdivide/+/HEAD/doc/divide_by_constants_codegen_reference.c).
- Lemire, [Beating the compiler at signed 32-bit division](https://lemire.me/blog/2026/10/31/beating-the-compiler-at-signed-32-bit-division/), October 2026.
- Godbolt, [Multiplying with a constant](https://bbv.xania.org/202512/04-multiplying-integers), December 2025.

**Compilers**

- LLVM: [DivisionByConstantInfo.cpp](https://llvm.org/docs/doxygen/DivisionByConstantInfo_8cpp_source.html), [wide multiply](https://github.com/llvm/llvm-project/pull/181288), [GlobalISel version](https://github.com/llvm/llvm-project/pull/240810), [divisibility fold](https://reviews.llvm.org/D70053).
- GCC: [expmed.cc](https://gcc.opensuse.org/gcc-doxygen/expmed_8cc.html), [MULX patch](https://gcc.gnu.org/pipermail/gcc-patches/2026-July/723590.html).
- CompCert: [SelectDivproof](https://compcert.org/doc/html/compcert.backend.SelectDivproof.html).

**Timings**

- uops.info: [DIV 32-bit](https://uops.info/html-instr/DIV_R32.html), [DIV 64-bit](https://uops.info/html-instr/DIV_R64.html).

---

## ***Related Notes***

---

*Read the CRC note next: the same idea where rounding can't go wrong.*

- [[CRC and GF(2) Code Generation]]: Barrett reduction for polynomials, and multiplying by sparse constants with shifts and XORs.
- [[Classic Optimizations]]: where this sits among the peephole rewrites.
- [[Loop Optimizations]]: the other strength reduction, for induction variables.
- [[Instruction Selection]]: how `lea` gets picked for arithmetic.
- [[Superoptimization]]: Massalin's search rediscovered the reciprocal trick.
- [[Constant-Time Code Generation]]: KyberSlash in detail.
- [[Bit-Vector Solving and Bit-Blasting]] and [[Nonlinear Arithmetic in SMT Solvers]]: why constants are fine and variables are not.
- [[Verified Compilers]] and [[Translation Validation]]: proving rewrites like these.
- [[Microarchitectural Performance Models]] and [[CPU Microbenchmarking and Instruction Tables]]: latency, throughput, and why dividers are awkward to measure.
- [[Vectorization]]: division in SIMD lanes.
- [[Binary Lifting and Decompilation]]: recovering the division.
- [[Bit Permutation Code Generation]]: rotates, byte swaps and arbitrary bit shuffles, the next piece of bit-level code generation.
- [[Mixed Boolean-Arithmetic Simplification]] (planned): rewriting when additions and bit operations mix.
- [[Multiword Arithmetic and Montgomery Multiplication]]: the same problem with numbers wider than a register, and Montgomery's way to reduce from the bottom.
