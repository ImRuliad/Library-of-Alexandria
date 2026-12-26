---
tags:
  - compilers
  - code-generation
  - integer-arithmetic
  - cryptography
  - instruction-selection
status: complete
sources:
  - https://doi.org/10.1090/S0025-5718-1985-0777282-X
  - https://ia.cr/2017/1057
  - https://en.wikipedia.org/wiki/Montgomery_modular_multiplication
  - https://link.springer.com/content/pdf/10.1007/3-540-48329-2_16.pdf
  - https://www.microsoft.com/en-us/research/?p=158376
  - https://hackmd.io/@gnark/modular_multiplication
  - https://eprint.iacr.org/2022/1400
  - https://en.wikipedia.org/wiki/Karatsuba_algorithm
  - https://gmplib.org/manual/Karatsuba-Multiplication
  - https://en.wikipedia.org/wiki/Intel_ADX
  - https://cdrdv2-public.intel.com/861610/355828-007-intel-apx-spec.pdf
  - https://gmplib.org/list-archives/gmp-devel/2021-September/006013.html
  - https://discourse.llvm.org/t/rfc-keep-the-carry-flag-live-across-addcarry-u64-loop-back-edges-new-late-x86-pass/91267
  - https://github.com/llvm/llvm-project/issues/74493
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180903/585164.html
  - https://github.com/llvm/llvm-project/pull/226403
  - https://discourse.llvm.org/t/rfc-add-support-for-division-of-large-bitint-builtins-selectiondag-globalisel-clang/60329
  - https://discourse.llvm.org/t/rfc-add-int256-uint256-builtin-types-to-clang/90048
  - https://gcc.gnu.org/pipermail/gcc-cvs/2023-June/385278.html
  - https://gnu.googlesource.com/gcc/+/03655cd427b9d8e3b06c950255332eb988b0ade1/gcc/gimple-lower-bitint.cc
  - https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3666r5
  - https://releases.rs/docs/1.91.0/
  - https://github.com/golang/go/issues/80399
  - https://adam.chlipala.net/papers/FiatCryptoSP19/
  - https://dspace.mit.edu/bitstream/handle/1721.1/131080/fiat-crypto.pdf
  - https://github.com/mit-plv/fiat-crypto
  - https://cs.adelaide.edu.au/~yval/pdfs/KuepperEGCSTWCCGWY23.pdf
  - https://github.com/awslabs/s2n-bignum/
  - https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md
  - https://www.amazon.science/blog/formal-verification-makes-rsa-faster-and-faster-to-deploy
  - https://openssl-library.org/news/secadv/20171102.txt
  - https://www.iacr.org/archive/ches2016/98130201/98130201.pdf
  - http://users.ece.cmu.edu/~franzf/papers/2025_CGO_MoMA.pdf
  - https://heir.dev/docs/dialects/modarith/
  - https://github.com/fractalyze/prime-ir/pull/458
  - https://www.usenix.org/system/files/usenixsecurity26-langowski.pdf
  - https://arxiv.org/pdf/2604.21566
  - https://arxiv.org/pdf/2410.18129
  - https://doc.rust-lang.org/std/hint/fn.black_box.html
  - https://github.com/mratsim/constantine/issues/39
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Limbs and Carries|Limbs and Carries]]
    - [[#Where Carries Live on Each Machine|Where Carries Live on Each Machine]]
    - [[#Reducing Without Dividing|Reducing Without Dividing]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Why Compilers Lose the Carry|Why Compilers Lose the Carry]]
    - [[#Multiplying Row by Row|Multiplying Row by Row]]
    - [[#One Flag or Two|One Flag or Two]]
    - [[#Karatsuba|Karatsuba]]
    - [[#Montgomery Multiplication|Montgomery Multiplication]]
    - [[#Montgomery or Barrett|Montgomery or Barrett]]
    - [[#Avoiding Carries Altogether|Avoiding Carries Altogether]]
    - [[#Wide Integers in the Language|Wide Integers in the Language]]
- [[#Worked Example: One Modular Multiply, Eight Ways|Worked Example: One Modular Multiply, Eight Ways]]
- [[#The Last Subtraction Leaks|The Last Subtraction Leaks]]
- [[#Generators and Proofs|Generators and Proofs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Numbers wider than a register are arrays of words plus carries. The words are easy for a compiler. The carries are not, and that is why cryptographic libraries still ship assembly.*

- **The hard part is one bit.** A carry lives in a flag register that almost every other instruction overwrites. Compilers save it to a normal register and restore it, over and over.
- **It costs real time.** For a 256 × 256-bit multiply, hand-ordered assembly took 5.4 ns in my test. The same algorithm in C took 8.4 ns with Clang 18 and about 14 ns with GCC 13.
- **Never write `a * b % m` on wide integers in a hot loop.** With Clang 18's `_BitInt` it was about 100 times slower than Montgomery multiplication.
- **Montgomery's trick:** pick a number system in which the division is by a power of two. That costs a conversion at each end, so it pays when many multiplications share one modulus.
- **The last step is a trap.** "Subtract the modulus if needed" is where secrets leak. Current LLVM turned my carefully branch-free version into [[#The Last Subtraction Leaks|a branch]].
- **The serious answer is generated, proved code:** Fiat Cryptography, CryptOpt, s2n-bignum.

---

## ***The Problem***

---

*C gives you 64-bit integers and no carry. RSA needs 2,048 bits or more. Something has to bridge the two, millions of times per second.*

Who needs this:

| Use | Typical width |
|---|---|
| Elliptic curves (TLS, SSH, passkeys) | 255 to 521 bits |
| RSA | 2,048 to 4,096 bits |
| Zero-knowledge proofs | 254 to 768 bits |
| Fixed-point and decimal types in databases | 128 to 256 bits |
| Computer algebra, π, proof assistants | Unlimited |

Two operations dominate: **multiply**, and **reduce modulo a fixed number** $N$. The second is a division, and division is [[Division by Constants and Strength Reduction|the slowest integer instruction]] even for one word.

If $N$ is known at compile time and has a friendly shape, like $2^{255} - 19$, special shortcuts exist. This note is mostly about the general case, where $N$ is any odd number.

---

## ***Foundations***

---

*Three ideas carry the rest: numbers as arrays of words, where each machine keeps the carry, and how to swap a hard division for an easy one.*

### Limbs and Carries

---

*School arithmetic, with 2⁶⁴ in place of ten.*

A wide number is cut into **limbs**, one per register:

$$
a = a_0 + a_1 \cdot 2^{64} + a_2 \cdot 2^{128} + a_3 \cdot 2^{192}
$$

*In words: four 64-bit digits, lowest first.*

Adding works as on paper: add the lowest digits, carry the 1. On x86-64, `add` writes the carry into a flag called CF, and `adc` adds two numbers plus CF. So 256 bits take four instructions:

```asm
add  rax, [rsi]
adc  rbx, [rsi + 8]
adc  rcx, [rsi + 16]
adc  rdx, [rsi + 24]
```

This is a **carry chain**. Nothing that touches CF may come between two links.

### Where Carries Live on Each Machine

---

*The same addition is four instructions or thirteen, depending on a design choice made decades ago.*

| Machine | Carry | 256-bit add |
|---|---|---|
| **x86-64** | Flag CF. Nearly all arithmetic overwrites it | `add` + 3 `adc` |
| **x86-64 with ADX** (Broadwell, Ryzen and later) | [Two flags](https://en.wikipedia.org/wiki/Intel_ADX): `adcx` uses only CF, `adox` only OF | The same, but two chains can run side by side |
| **AArch64** | Flag C, written only by instructions that ask for it (`adds`, `adcs`) | `adds`, 2 `adcs`, `adc` |
| **RISC-V** | None. Compute it with a comparison: `sltu` | 13 (Clang 18, own test) |

RISC-V has to ask "is the sum smaller than one of the inputs?" after every addition. GMP's lead developer [counted](https://gmplib.org/list-archives/gmp-devel/2021-September/006013.html) seven instructions for a two-word add with carry-out, against two on Arm and x86, and called the design "terrible". He argues that wide hardware can't fix it, since three of the instructions depend on each other. The usual argument for the design is simpler hardware: without flags there is one hidden link fewer between instructions.

Two more x86 details matter below. `mulx` multiplies without touching the flags, so it can sit inside a chain. And `lea`, `dec` and `inc` leave CF alone, so a loop counter *could* too.

### Reducing Without Dividing

---

*You can't avoid the reduction. You can choose what to divide by.*

Two ways to get $T \bmod N$ without a divide instruction:

- **Barrett** works from the top. It estimates the quotient with a precomputed $1/N$, then subtracts. This is the same idea as [[Division by Constants and Strength Reduction#Three Things Called a Correction|dividing by a constant]], with the constant computed at run time.
- **Montgomery** works from the bottom. It *adds* a multiple of $N$ chosen so that the low half becomes zero. Then it drops the zeros.

Try it in decimal, with $N = 97$ and $R = 100$. We want $12 \cdot 34 \bmod 97$.

1. **Convert.** Multiply both by 100, modulo 97: 12 becomes 36, and 34 becomes 5.
2. **Multiply.** $36 \cdot 5 = 180$.
3. **Clear the last two digits.** Add $60 \cdot 97 = 5820$ to get $6000$. Drop the zeros: **60**.
4. **Convert back.** The same step on 60: add $20 \cdot 97 = 1940$, get $2000$, drop the zeros: **20**.

And indeed $408 = 4 \cdot 97 + 20$. At no point did we divide by 97.

Where did the 60 come from? Precompute $N' = -N^{-1} \bmod 100 = 67$. Then $m = 80 \cdot 67 \bmod 100 = 60$: only the last two digits of $T$ are needed.

---

## ***How We Got Here***

---

*The mathematics was finished by 1996. Since then the story is about hardware, compilers and trust.*

```mermaid
timeline
    title From paper arithmetic to proved assembly
    1960 : Karatsuba, three multiplies instead of four
    1985 : Montgomery, reduce from the bottom
    1986 : Barrett, reduce from the top
    1996 : Koç, Acar and Kaliski compare five loop orders
    2013 to 2014 : Intel adds MULX, then ADCX and ADOX
    2018 : LLVM stops emitting ADCX
    2019 : Fiat Cryptography, generated and proved, in Chrome
    2023 : CryptOpt
    2024 : GCC 14 gets _BitInt : Proved RSA assembly in AWS-LC
    2025 : Rust stabilizes carrying_add and carrying_mul
    2026 : LLVM proposal to keep carries across loops
```

- **1985.** [Montgomery's paper](https://doi.org/10.1090/S0025-5718-1985-0777282-X) is three pages long. Its abstract already states the catch: it only pays when many computations share one modulus.
- **1996.** Koç, Acar and Kaliski [compared five ways](https://www.microsoft.com/en-us/research/?p=158376) to order the loops. The winner on their processor, CIOS, is still the usual starting point.
- **2017.** OpenSSL's hand-written Montgomery squaring for ADX chips had [a carry bug](https://openssl-library.org/news/secadv/20171102.txt), found by fuzzing (CVE-2017-3736). The advisory calls it very similar to two earlier ones. Bugs like these are why proofs entered the picture.

---

## ***How It Works***

---

*First why compilers struggle, then the algorithms, then what the languages offer. Timings are my own unless linked; the setup is described in the worked example.*

### Why Compilers Lose the Carry

---

*In a compiler's intermediate code, an instruction returns values. A flag is a side effect. The two don't fit well.*

**Step 1: recognizing it.** C has no carry, so programmers write a comparison:

```c
s = a + b;   c1 = s < a;
t = s + c;   c2 = t < s;
c = c1 | c2;
```

The compiler must see an `adc` in there. LLVM has an intermediate operation for it, `uadd.with.overflow`, which returns the sum *and* the carry as two values. Clang 18 turns the idiom above into a clean four-instruction chain, if the loop is unrolled. GCC learned the pattern [in 2023](https://gcc.gnu.org/pipermail/gcc-cvs/2023-June/385278.html), for GCC 14. GCC 13 produces 36 instructions for the same function.

**Step 2: keeping it.** The carry is now a value in [[SSA Form]], but at the end it must sit in *one* particular place. The [[Register Allocation|register allocator]] can't move a flag to another flag. If anything needs the flags in between, the carry is copied out and back:

```asm
setb  cl             ; carry → register
...
add   cl, -1         ; register → carry
adc   ...
```

**Step 3: loops.** Here it always goes wrong. A loop over `n` limbs needs the carry to survive the counter update and the compare. The July 2026 [proposal for LLVM](https://discourse.llvm.org/t/rfc-keep-the-carry-flag-live-across-addcarry-u64-loop-back-edges-new-late-x86-pass/91267) explains why this isn't a small fix: before register allocation, LLVM doesn't let flags stay live from one basic block to the next.

| Loop adding two long numbers (Coffee Lake, from the proposal) | Cycles per limb |
|---|---|
| Compiled loop, today | 1.15 |
| With the proposed pass | 0.91 |
| GMP's assembly | 0.93 |
| Its author's own assembly | 0.85 |

The fix is a very late pass that rewrites the loop with `lea` for the index and `dec` for the counter, both harmless to CF. It must run last: when it ran earlier, another pass turned the `lea` back into an `add`, because LLVM's model said nobody needed the flags.

The missed optimization was [reported from BoringSSL](https://github.com/llvm/llvm-project/issues/74493) in 2023, which had needed handwritten assembly in places because of it.

### Multiplying Row by Row

---

*Every limb times every limb: n² multiplies, and about twice as many additions with carry.*

For each limb of `a`, multiply it by all limbs of `b` and add that row to the running total. The inner step is

$$
(\text{carry}, t_{i+j}) = a_i \cdot b_j + t_{i+j} + \text{carry}
$$

*In words: one product plus two more words. It always fits in two words, since* $(2^{64}-1)^2 + 2(2^{64}-1) = 2^{128} - 1$.

In C this uses a 128-bit type:

```c
u128 c = (u128)a[i] * b[j] + t[i + j] + carry;
t[i + j] = (u64)c;
carry    = c >> 64;
```

It is correct, and it hides the structure. Each step adds a 128-bit product, so it needs an `add` and an `adc` of its own, and the short chains interrupt each other. Part of Clang 18's output:

```asm
mulx  r15, r11, rbx
setb  r10b               ; save a carry
add   r11, r12
mov   rdx, r8
mulx  rdx, r12, rbx
adc   r15, r13
setb  bpl                ; save another
movzx ebp, bpl
```

For 4 × 4 limbs that makes 118 instructions with 10 `setb`. The hand version has 73 and none.

**Squaring is cheaper.** In $x \cdot x$, most products appear twice, so $n(n+1)/2$ multiplies are enough. LLVM already used that count, but added every product twice. A 2026 patch [adds each once and doubles the sum](https://github.com/llvm/llvm-project/pull/226403), which removes all the saved carries. For six limbs on x86-64 it goes from 215 instructions to 138.

### One Flag or Two

---

*Intel added a second carry flag for exactly this problem. The surprise is how little it mattered here.*

Each product has a low and a high half. They belong to different columns, so a row needs *two* sums. With ADX both run at once:

```asm
xor   ebp, ebp              ; clear CF and OF
mulx  rbx, rax, [rcx]       ; high, low
adcx  r9,  rax              ; low half: chain in CF
adox  r10, rbx              ; high half: chain in OF
mulx  rbx, rax, [rcx + 8]
adcx  r10, rax
adox  r11, rbx
```

**No compiler I found does this by itself.** LLVM dropped its patterns for `adcx` in 2018. The [reasoning](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180903/585164.html): it has a longer encoding and helps only if you need to protect the other flags. LLVM treats all x86 flags as one register, so it can't express that need. The 2026 proposal leaves two chains for later as well.

**But one chain is enough at this size.** I wrote the multiply both ways:

| 4 × 4 limbs | Instructions | ns |
|---|---|---|
| Assembly, one flag: finish a row, then add it | 73 | 5.4 |
| Assembly, two flags | 76 | 5.3 |

They tie. A likely reason is that the multiplier is the limit: 16 multiplies at one per cycle take 4.6 ns at the roughly 3.5 GHz I measured. So what compilers lose here isn't the second flag. It's the order of the instructions. For the full modular multiply other libraries do report gains: the author of Constantine [cites about 20%](https://github.com/mratsim/constantine/issues/39) for `mulx` and both chains in two of them.

### Karatsuba

---

*Trade one multiply for a few additions. It pays only when numbers are long, and carries decide how long.*

Split both numbers in half, $a = a_1 B + a_0$. The product needs $a_1 b_1$, $a_0 b_0$ and a middle part, which normally costs two more multiplies. Instead:

$$
a_1 b_0 + a_0 b_1 = a_1 b_1 + a_0 b_0 - (a_1 - a_0)(b_1 - b_0)
$$

*In words: the middle comes from the two products you already have, and one more.* Three half-size multiplies instead of four. Applied repeatedly, the cost grows like $n^{1.585}$ instead of $n^2$.

| Limbs | Bits | Karatsuba / schoolbook, Clang 18 | GCC 13 |
|---|---|---|---|
| 8 | 512 | 1.39 | 1.25 |
| 16 | 1,024 | **0.87** | 1.10 |
| 32 | 2,048 | 0.74 | **0.92** |
| 64 | 4,096 | 0.69 | 0.71 |

*(One level of splitting, plain C. Below 1 means Karatsuba wins.)* GMP's manual says its threshold can be [as low as 10 limbs](https://gmplib.org/manual/Karatsuba-Multiplication). Better assembly for the basic multiply moves the threshold up; faster additions move it down.

AWS used it for RSA on Arm: for 2,048- and 4,096-bit keys Karatsuba alone gave [31 to 49%](https://www.amazon.science/blog/formal-verification-makes-rsa-faster-and-faster-to-deploy). They kept schoolbook for 3,072 bits.

### Montgomery Multiplication

---

*The decimal trick from above, with R a power of 2⁶⁴. "Drop the zeros" becomes "ignore the low registers".*

Let $N$ be odd with $n$ limbs, $R = 2^{64n}$ and $N' = -N^{-1} \bmod R$. For $T < N \cdot R$:

$$
m = (T \bmod R) \cdot N' \bmod R, \qquad t = \frac{T + m N}{R}
$$

*In words: find the multiple of N that clears the low half, add it, keep the high half.*

- **Why the division is exact:** $m N \equiv -T$ modulo $R$, so the sum ends in zeros.
- **Why one subtraction is enough:** $T + mN < NR + RN$, so $t < 2N$. Subtract $N$ once if $t \ge N$.
- **What you get:** $T \cdot R^{-1} \bmod N$. If both inputs carry a factor $R$, so does the result. That is why you can chain multiplications without converting.
- **Why N must be odd:** otherwise it has no inverse modulo a power of two.

**CIOS: one limb at a time.** You don't need all of $m$ at once. After each row, clear just the lowest limb and shift down by one word:

```text
for each limb b[i]:
    t += a * b[i]
    m  = t[0] * n0            (low 64 bits only)
    t  = (t + m * N) / 2^64   (lowest limb is now 0)
if t >= N: t -= N
```

Now only $n_0 = -N^{-1} \bmod 2^{64}$ is needed, a single word. In total it takes [$2n^2 + n$ multiplies](https://hackmd.io/@gnark/modular_multiplication): 36 for four limbs, against 16 for the plain product.

**Two ways to save more**

- **Leave the top bit free.** If $N$'s highest word is at most $2^{63} - 2$, two of the overflow words in the loop [are always zero](https://hackmd.io/@gnark/modular_multiplication), and $5n + 2$ additions disappear. The gnark authors measured 5 to 18%. I got 10% for four limbs with Clang, 4% with GCC.
- **Don't subtract at all.** If $R > 4N$, inputs below $2N$ give an output below $2N$ again: $(4N^2 + RN)/R < 2N$. Subtract once at the very end.

Both are facts about the *modulus*. A compiler can't know them unless the modulus is a constant and it tracks ranges across the loop. That is the opening for [[#Generators and Proofs|generators]].

### Montgomery or Barrett

---

*Montgomery for long chains with one odd modulus. Barrett for one-off reductions and even moduli.*

| | Montgomery | Barrett |
|---|---|---|
| Multiplies to reduce $2n$ limbs | [$n(n+1)$](https://link.springer.com/content/pdf/10.1007/3-540-48329-2_16.pdf) | $n(n+4)$ |
| Works from | Low end: exact | High end: an estimate |
| Correction | At most one subtraction | One or two |
| Modulus | Odd only | Any |
| Number format | Special; convert in and out | Ordinary |
| Pays from | Many multiplications in a row | The first reduction |

*(Counts from Bosselaers, Govaerts and Vandewalle, 1993, for reduction in a power-of-two base.)*

```mermaid
flowchart TD
    A["a * b mod N"] --> B{"N a compile-time constant?"}
    B -->|"yes, near a power of 2"| C["Fold the high half down<br/>(2^255 - 19 and friends)"]
    B -->|"yes, one word"| D["Compiler does it:<br/>multiply by reciprocal"]
    B -->|"no, or no nice shape"| E{"Many multiplies<br/>with the same N?"}
    E -->|"no"| F["Plain division<br/>or Barrett"]
    E -->|"yes, N odd"| G["Montgomery"]
    E -->|"yes, N even"| F
```

**With a 64-bit modulus** you can feel the difference in a few lines of C. `(u128)a * b % m` calls a library function, `__umodti3`, even when `m` is a constant (GCC 13 and Clang 18).

| 64-bit modular multiply | Independent, ns | Chained, ns |
|---|---|---|
| `(u128)a * b % m` | 3.0 | 6.7 |
| Barrett | 3.0 | 5.8 |
| Montgomery | **1.3** | **4.0** |

Montgomery's core is about ten instructions here:

```c
u128 t = (u128)a * b;
u64  q = (u64)t * n_inv;                 // N^-1 mod 2^64
u64  h = ((u128)q * n) >> 64;
u64  r = (t >> 64) - h;
return (t >> 64) < h ? r + n : r;
```

This variant subtracts instead of adding, so it uses $+N^{-1}$ and never needs to look at the low half.

### Avoiding Carries Altogether

---

*Use only 51 or 52 bits of each 64-bit word. The spare bits collect the carries until you have time for them.*

This is called an **unsaturated** or redundant representation. Additions become plain `add`, in any order, with no flags. The price is more limbs, and a bound to prove: how many additions fit before something overflows?

- **Curve25519** is the classic case, because $2^{255} - 19$ divides evenly into five 51-bit limbs.
- **SIMD needs it.** Vector lanes have no carry flag. AVX-512's IFMA instructions multiply 52-bit pieces and add them into 64-bit lanes, so [12 spare bits](https://arxiv.org/pdf/2410.18129) collect the carries until a final pass. Recent work splits the parallel part from the rare long carry; one 2026 paper gets [1.5 times GMP's assembly](https://arxiv.org/pdf/2604.21566) for addition, though not for multiplication. See [[Vectorization]].
- **Residue number systems** go further: store a number as remainders modulo many small primes, which never interact. VROOM (USENIX Security 2026) reports RSA-4096 verification [about 4 times faster than OpenSSL](https://www.usenix.org/system/files/usenixsecurity26-langowski.pdf) this way.

A compiler won't switch representation for you. It would have to change your data layout and prove the bounds.

### Wide Integers in the Language

---

*Four ways to say "with carry". They differ in how much the compiler still has to guess.*

| Way | Example | What happens |
|---|---|---|
| **Comparison idiom** | `c = s < a` | Pattern matching, may fail |
| **Intrinsic** | `_addcarry_u64`, `__builtin_addcll` | Good in straight-line code; the carry still leaves the flag in loops |
| **Standard function** | Rust `carrying_add`, `carrying_mul` ([stable since 1.91](https://releases.rs/docs/1.91.0/), October 2025); Go `bits.Add64` | The compiler knows the meaning |
| **Wide type** | `unsigned _BitInt(256)` in C23 | The compiler sees the whole operation |

**`_BitInt(N)`** is the most interesting for compilers. You write `a * b` and *legalization* splits it into limbs, so the compiler can pick the order itself. In my test this beat hand-written C loops (7.0 against 8.4 ns). Three things to know:

- **Compilers split differently.** GCC lowers it in its middle end: straight-line code for "large" widths, [loops over the limbs](https://gnu.googlesource.com/gcc/+/03655cd427b9d8e3b06c950255332eb988b0ade1/gcc/gimple-lower-bitint.cc) for "huge" ones. Clang expands everything inline in the code generator.
- **Inline code explodes.** Clang 18, one truncated multiply (x86-64, `-O2`):

| Bits | Instructions | Compile time |
|---|---|---|
| 512 | 229 | 0.04 s |
| 1,024 | 918 | 0.06 s |
| 2,048 | 3,786 | 0.25 s |
| 4,096 | 15,450 | 2.3 s |
| 8,192 | (283 kB of code) | 21 s |

- **Division is terrible.** Clang 18 emits a loop that produces *one bit per round*. Library functions using a proper algorithm were [proposed in 2022](https://discourse.llvm.org/t/rfc-add-support-for-division-of-large-bitint-builtins-selectiondag-globalisel-clang/60329); Clang 18 doesn't call one here.

Maximum widths also differ: [8,388,608 bits in Clang, 65,535 in GCC](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3666r5). Not on every target, though: Clang 18 still refuses more than 128 bits for AArch64 and RISC-V.

---

## ***Worked Example: One Modular Multiply, Eight Ways***

---

*Same modulus, same results, a hundredfold spread. The biggest step is the algorithm, the next one is instruction order.*

A 254-bit prime (the BN254 curve's base field), four limbs. All versions agreed on 200,000 inputs, including values just below $N$.

| Version | Independent, ns | Chained, ns |
|---|---|---|
| `x * y % N` with `_BitInt(512)`, Clang 18 | 2,000 | 1,700 to 2,000 |
| CIOS in C, GCC 13 | 22.2 | 25.9 |
| CIOS, top bit free, GCC 13 | 21.3 | 24.5 |
| CIOS in C, Clang 18 | 19.9 | 23.6 |
| Full product, then Montgomery reduction, `_BitInt`, Clang 18 | 19.8 | 21.8 |
| CIOS, top bit free, Clang 18 | 18.0 | 21.6 |
| CIOS, top bit free, Rust 1.100 (LLVM 23) | 16.9 | 18.2 ⚠️ |
| **CIOS, top bit free, assembly with two carry chains** | **14.0** | **19.2** |

And the plain 256 × 256-bit product:

| Version | Instructions | ns |
|---|---|---|
| C with `__int128`, GCC 13 | 188 | 14 |
| C with `__int128`, Clang 18 | 118 | 8.4 |
| Rust `carrying_mul_add`, LLVM 23 | 118 | 8.4 |
| `_BitInt(256)`, Clang 18 | 118 | 7.0 |
| Assembly, one flag | 73 | 5.4 |
| Assembly, two flags | 76 | 5.3 |

What to read from it:

1. **Algorithm first.** Replacing `%` by Montgomery gives a factor of about 100. Everything after that is worth at most 1.6.
2. **Newer LLVM didn't help the plain product.** Versions 18 (2024) and 23 (2026) emit the same number of instructions and run equally fast.
3. **Same instruction count, different speed.** The three 118s are not the same code. Order matters.
4. **⚠️ The fastest compiled version is cheating.** Its last subtraction became a branch, which the CPU predicts. Next section.

**What was run.** `-O2 -march=native` (`-O` for Rust), best of many runs, 256 random inputs, on a shared cloud VM with an Intel Xeon (model 207) at about 3.5 GHz. Runs differed by up to 10%. Trust the ratios, not the second digit.

---

## ***The Last Subtraction Leaks***

---

*Montgomery multiplication has one step that depends on the data. Attackers have used it, and compilers can bring it back after you remove it.*

"If $t \ge N$, subtract $N$" is called the **extra reduction**. How often it happens depends on the operands, and it is about a third more likely in a squaring than in a multiplication. That is enough to tell the two apart in an RSA key operation. A [CHES 2016 paper](https://www.iacr.org/archive/ches2016/98130201/98130201.pdf) shows how to get key bits from it. In OpenSSL 1.0.1k the authors could always see the extra step in the power trace. In mbedTLS, which does a dummy subtraction instead, they still told real from dummy in about 82% of electromagnetic traces.

The standard defense is to always subtract and then choose with a mask:

```rust
// s = t - N, bo = "it went below zero"
let m = (bo as u64).wrapping_neg();         // all ones or all zeros
for i in 0..4 { s[i] = (t[i] & m) | (s[i] & !m); }
```

No `if` anywhere. What rustc 1.100.1 (LLVM 23.1.5) makes of it at `-O`, for plain x86-64:

```asm
        cmp   rdi, r8
        jb    .LBB0_2          ; jump if the result went below zero
        test  cl, cl
        jne   .LBB0_2
        ret
.LBB0_2:
        movups xmm0, [rsi]     ; copy t back
        ...
```

LLVM recognized the mask as a choice between two arrays, then decided that a jump was cheaper. The code is *correct*. It is also exactly the leak the mask was meant to close. Wrapping the mask in `core::hint::black_box` gave code without jumps here, but Rust's documentation says the function ["does not offer any guarantees for cryptographic or security purposes"](https://doc.rust-lang.org/std/hint/fn.black_box.html).

My C versions had no such jump with GCC 13 and Clang 18. That is luck, not a guarantee. RISC-V has its own variety: Clang 18's 256-bit *addition* for RISC-V contains a conditional branch, because without a carry flag the carry is a comparison. [[Constant-Time Code Generation]] covers the general problem and the defenses.

---

## ***Generators and Proofs***

---

*Nobody wants to write this by hand for every curve and every chip, and nobody should trust it if they do. Three projects show three answers.*

| | [Fiat Cryptography](https://github.com/mit-plv/fiat-crypto) | [CryptOpt](https://cs.adelaide.edu.au/~yval/pdfs/KuepperEGCSTWCCGWY23.pdf) | [s2n-bignum](https://github.com/awslabs/s2n-bignum/) |
|---|---|---|---|
| **Idea** | Prove a general algorithm, then specialize it for one modulus | Random search for faster assembly, then check it | Write assembly by hand, then prove it |
| **Output** | C, Rust, Go, Zig | x86-64 assembly | x86-64 and Arm assembly |
| **Proved in** | Coq | Coq (the checker) | HOL Light |
| **You still trust** | The C compiler | The model of x86 | The model of the CPU |
| **Used in** | BoringSSL, so Chrome and Android | | AWS-LC |

**Fiat Cryptography** is a small [[Verified Compilers|verified compiler]] for one kind of program. It starts from textbook arithmetic, fills in the modulus by [[Partial Evaluation and Self-Specializing Interpreters|partial evaluation]], and works out the range of every intermediate value by [[Abstract Interpretation]]. That last step is what proves when a carry can't happen. It covers [80 prime fields](https://adam.chlipala.net/papers/FiatCryptoSP19/).

Its paper is also the best witness against ordinary compilers. For P-256 its C code took 1,143 to 2,784 cycles for a point addition, depending on the compiler and on how the multiply was spelled. Hand-written assembly took about 550. The authors [saw](https://dspace.mit.edu/bitstream/handle/1721.1/131080/fiat-crypto.pdf) "ample redundant moves of carry flags, perhaps because the compilers do not consider flag registers" during register allocation. And their first test failed because GCC 7.1.1 had miscompiled the proved code.

**CryptOpt** goes after that gap. It changes the instruction order, templates or registers at random, *runs the result on the real CPU*, and keeps it if it is faster. A proved checker then compares the assembly with Fiat's output, using [[E-Graphs and Equality Saturation|a simplified e-graph]]. Average gain over nine primes and eight machines: 1.42 times against GCC 11, 1.19 against Clang 14. It is a cousin of [[Superoptimization]], whose best-known result (STOKE, 2013) was also a Montgomery multiply.

**s2n-bignum** proves the actual bytes of hand-tuned assembly ([[Verified Assembly and Machine-Code Proofs]] explains how). With Karatsuba, SIMD multiplies and careful [[Instruction Scheduling|scheduling]], RSA signing on Graviton2 got [33 to 94% faster](https://www.amazon.science/blog/formal-verification-makes-rsa-faster-and-faster-to-deploy), depending on key size. Since late 2025 there are also [constant-time proofs](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md) for the functions AWS-LC uses.

**Compilers for whole domains** now treat modular arithmetic as a type:

- [HEIR](https://heir.dev/docs/dialects/modarith/), Google's compiler for homomorphic encryption, has an [[MLIR]] dialect `mod_arith` with an operation for Barrett reduction.
- [prime-ir](https://github.com/fractalyze/prime-ir/pull/458), for zero-knowledge proofs, lowers Montgomery multiplication the same way. One fix there shows the risk: with lazy reduction, a shortcut for squaring read a value as signed and gave wrong results for a 64-bit prime.
- [MoMA](http://users.ece.cmu.edu/~franzf/papers/2025_CGO_MoMA.pdf) (CGO 2025) splits wide modular operations into halves by rewrite rules, again and again, until they fit a GPU's words. It reports 13 times the speed of a well-known GPU library for 256-bit transforms. Its Karatsuba results match the pattern above in reverse: better at 128 and 256 bits, worse at 768, on hardware with different costs.

---

## ***Where It Is Now***

---

*As of late December 2026. Languages have finally got words for carries. Code generators are still catching up.*

- **LLVM, loops.** The [proposal of July 10](https://discourse.llvm.org/t/rfc-keep-the-carry-flag-live-across-addcarry-u64-loop-back-edges-new-late-x86-pass/91267) to keep the carry in the flag has working code and friendly comments. I found no pull request. LLVM 23.1.5 still saves and restores it once per round; it unrolls four times to soften the cost (own test with Rust 1.100.1).
- **LLVM, plans after that.** The same author lists two-chain multiplication (estimated 2.1 times faster for the inner loop of a long multiply) and recognizing the plain C idiom in loops (2.3 times). Those are estimates, not measurements.
- **LLVM, squaring.** The [wide-squaring patch](https://github.com/llvm/llvm-project/pull/226403) was in review in the copy I read, dated September 27. I couldn't confirm that it was merged.
- **Go** changed its carry handling for 1.27 to make it easier to match. A July 2026 report says the development version became [slightly slower](https://github.com/golang/go/issues/80399) where a carry feeds normal arithmetic: 2 to 3% on P-521 code generated by Fiat. A maintainer suggested fixing it in 1.28.
- **C++.** `_BitInt` is [proposed for C++29](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3666r5) (revision of October 18). The guaranteed width would stay at 64 bits, as in C. A separate [`__int256` for Clang](https://discourse.llvm.org/t/rfc-add-int256-uint256-builtin-types-to-clang/90048) was withdrawn in March after a day: `_BitInt` is the way.
- **Hardware.** Intel's APX extension gives common instructions a ["no flags" form](https://cdrdv2-public.intel.com/861610/355828-007-intel-apx-spec.pdf): `add`, `sub`, `dec`, `imul` and others can leave the flags alone. That is what AArch64 always had, and it should make carry chains much easier to keep (my inference; I found no measurements).

---

## ***Trade-offs & Open Problems***

---

*The open question isn't how to multiply. It's who should be responsible for the last factor of two, and for the last branch.*

- **Model the flags properly?** Treating CF and OF as separate registers would allow two chains and flag-safe loops. LLVM developers call it the principled fix, and much more painful. A narrow late pass gets most of the loop benefit with far less risk.
- **Portable or fast.** Compiled C runs anywhere and took 30 to 60% longer here. Assembly must be written, or searched for, per CPU family. s2n-bignum already ships two variants of many functions.
- **Speed against secrecy.** The optimizer that finds the shortest code also finds the leaking code. Assembly avoids that by avoiding the optimizer.
- **Tuning goes stale.** ADX was the recommended style for a decade. On my machine a one-flag version ties with it.
- **Proofs stop at the model.** A proof covers the instructions' results as someone wrote them down. Timing, speculation and faults are outside. See [[Spectre Mitigations in Compilers]].
- **Verifying from the outside is hard.** Automatic solvers do badly on wide multiplication, which is why these projects use proof assistants and special checkers. See [[Bit-Vector Solving and Bit-Blasting]] and [[Nonlinear Arithmetic in SMT Solvers]].
- **Post-quantum schemes change the shape.** ML-KEM works modulo 3,329 and ML-DSA modulo 8,380,417. Every number fits in one word, so the carries vanish, and what remains is many small reductions, as in [[Division by Constants and Strength Reduction]].

---

## ***Resources***

---

*Start with the Wikipedia article for the proof, the gnark post for the loop, and the LLVM proposal for the compiler side.*

**Algorithms**

- Montgomery, [Modular Multiplication Without Trial Division](https://doi.org/10.1090/S0025-5718-1985-0777282-X), 1985 (abstract read).
- Bos and Montgomery, [Montgomery Arithmetic from a Software Perspective](https://ia.cr/2017/1057), 2017: the survey, by Montgomery himself (abstract read).
- [Montgomery modular multiplication](https://en.wikipedia.org/wiki/Montgomery_modular_multiplication), Wikipedia: clear proofs of the bounds.
- Koç, Acar, Kaliski, [Analyzing and Comparing Montgomery Multiplication Algorithms](https://www.microsoft.com/en-us/research/?p=158376), 1996 (abstract read).
- Bosselaers, Govaerts, Vandewalle, [Comparison of Three Modular Reduction Functions](https://link.springer.com/content/pdf/10.1007/3-540-48329-2_16.pdf), CRYPTO '93.
- gnark, [Faster big-integer modular multiplication for most moduli](https://hackmd.io/@gnark/modular_multiplication), and El Housni and Botrel, [EdMSM](https://eprint.iacr.org/2022/1400), 2022.
- [Karatsuba in GMP's manual](https://gmplib.org/manual/Karatsuba-Multiplication) and [its history](https://en.wikipedia.org/wiki/Karatsuba_algorithm).

**Compilers**

- LLVM: [carry across loops](https://discourse.llvm.org/t/rfc-keep-the-carry-flag-live-across-addcarry-u64-loop-back-edges-new-late-x86-pass/91267), [the original report](https://github.com/llvm/llvm-project/issues/74493), [dropping ADCX](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180903/585164.html), [wide squaring](https://github.com/llvm/llvm-project/pull/226403), [large division](https://discourse.llvm.org/t/rfc-add-support-for-division-of-large-bitint-builtins-selectiondag-globalisel-clang/60329).
- GCC: [carry pattern](https://gcc.gnu.org/pipermail/gcc-cvs/2023-June/385278.html), [`_BitInt` lowering](https://gnu.googlesource.com/gcc/+/03655cd427b9d8e3b06c950255332eb988b0ade1/gcc/gimple-lower-bitint.cc).
- C++: [P3666R5, Bit-precise integers](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3666r5).

**Generators and proofs**

- Erbsen et al., [Simple High-Level Code for Cryptographic Arithmetic](https://adam.chlipala.net/papers/FiatCryptoSP19/), S&P 2019.
- Kuepper et al., [CryptOpt](https://cs.adelaide.edu.au/~yval/pdfs/KuepperEGCSTWCCGWY23.pdf), PLDI 2023.
- s2n-bignum: [repository](https://github.com/awslabs/s2n-bignum/), [what is and isn't proved](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md), [the RSA story](https://www.amazon.science/blog/formal-verification-makes-rsa-faster-and-faster-to-deploy).
- Zhang and Franchetti, [Multi-word Modular Arithmetic on GPU](http://users.ece.cmu.edu/~franzf/papers/2025_CGO_MoMA.pdf), CGO 2025.

**Security**

- Dugardin et al., [Correlated Extra-Reductions Defeat Blinded Regular Exponentiation](https://www.iacr.org/archive/ches2016/98130201/98130201.pdf), CHES 2016.
- OpenSSL, [advisory of November 2, 2017](https://openssl-library.org/news/secadv/20171102.txt).

---

## ***Related Notes***

---

*Read Constant-Time Code Generation next: it picks up where the leaking subtraction stops.*

- [[Division by Constants and Strength Reduction]]: the one-word version, where the compiler does it all.
- [[Constant-Time Code Generation]]: masks, barriers and why they fail.
- [[CRC and GF(2) Code Generation]]: the same reductions without carries.
- [[Instruction Selection]] and [[Register Allocation]]: where the carry gets lost.
- [[Verified Compilers]]: Fiat Cryptography among its relatives.
- [[Superoptimization]] and [[Exact Logic Synthesis]]: searching for shorter code.
- [[Bit-Vector Solving and Bit-Blasting]]: why wide multiplication is hard to check automatically.
- [[Calling Conventions and ABIs]]: how `_BitInt` values are passed.
- [[Vectorization]]: carries in lanes that can't talk to each other.
- [[GPU Kernel Compilers]]: where multi-word arithmetic meets thousands of threads.
- [[Formally Verified OS Components]]: verified curve arithmetic in the Linux kernel.
- [[Floating-Point Emulation on Tensor Cores]]: wide integers used to build floats on GPUs.
- [[Bit-Slicing Compilers]] (planned): the other classic crypto code style.
- [[Verified Assembly and Machine-Code Proofs]]: how the proofs behind s2n-bignum, CryptOpt and Jasmin work, and what they leave out.
