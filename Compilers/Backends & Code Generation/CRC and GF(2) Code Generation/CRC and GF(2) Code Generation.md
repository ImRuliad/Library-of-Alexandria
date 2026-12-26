---
tags:
  - compilers
  - code-generation
  - backends
  - crc
  - gf2
  - simd
status: complete
sources:
  - https://docs.kernel.org/staging/crc32.html
  - https://www.researchgate.net/profile/Vinodh-Gopal-2/publication/263424619_Fast_CRC_computation/links/00b4953ac6964b81f5000000/Fast-CRC-computation.pdf
  - http://www.corsix.org/content/alternative-exposition-crc32_4k_pclmulqdq
  - https://arxiv.org/html/2412.16398v1
  - https://lkml.iu.edu/2502.1/02420.html
  - https://gbmc.googlesource.com/linux/+/refs/heads/master/lib/crc/riscv/crc-clmul-template.h
  - https://patchew.org/linux/20250719224938.126512-1-ebiggers@kernel.org/20250719224938.126512-3-ebiggers@kernel.org/
  - https://www.felixcloutier.com/x86/CRC32.html
  - https://uops.info/html-instr/CRC32_R64_R64.html
  - https://developer.arm.com/architectures/instruction-sets/intrinsics/__crc32w
  - https://docs.riscv.org/reference/isa/v20260120/unpriv/b-st-ext.html
  - https://www.felixcloutier.com/x86/GF2P8AFFINEQB
  - https://gist.github.com/animetosho/d3ca95da2131b5813e16b5bb1b137ca0
  - http://bitmath.blogspot.com/2023/09/permuting-bits-with-gf2p8affineqb.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2025-August/693186.html
  - https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/gimple-crc-optimization.cc
  - https://go.mail-archive.com/gcc-cvs@gcc.gnu.org/msg12961.html
  - https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg354091.html
  - https://gcc.gnu.org/onlinedocs/gcc/CRC-Builtins.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2026-October/734125.html
  - https://gcc.gnu.org/pipermail/gcc-cvs/2026-October/463583.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2026-May/716803.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2024-September/664085.html
  - https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/gcc-15-continuously-improving
  - https://archive.fosdem.org/2025/schedule/event/fosdem-2025-5171-crc-detection-and-optimization/
  - https://go.mail-archive.com/gcc-patches@gcc.gnu.org/msg316651.html
  - https://www.mail-archive.com/gcc-bugs@gcc.gnu.org/msg845152.html
  - https://bugzilla.redhat.com/show_bug.cgi?id=2336715
  - https://gnu.googlesource.com/gcc/+/10932131fd133554ecd92f792e48f1015229dac6
  - https://github.com/fortran-lang/fplotlib/issues/146
  - https://github.com/Rust-GCC/gccrs/pull/5156
  - https://community.arm.com/support-forums/f/compilers-and-libraries-forum/57709/bug-unexpected-optimization-strategy-arm-none-eabi-gcc-15/186885
  - https://www.llvm.org/doxygen/HashRecognize_8cpp_source.html
  - https://discourse.llvm.org/t/rfc-new-analysis-for-polynomial-hash-recognition/86268
  - https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260713/316280.html
  - https://github.com/llvm/llvm-project/pull/140301
  - https://github.com/llvm/llvm-project/pull/213080
  - https://github.com/llvm/llvm-project/issues/234272
  - https://github.com/llvm/llvm-project/issues/255193
  - https://lf-rise.atlassian.net/wiki/spaces/HOME/pages/8589463/CT_01_007+-+CRC+Optimization+LLVM
  - https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r7.html
  - https://csrc.nist.gov/pubs/conference/2008/08/29/shortest-linear-straightline-program-for-computing/final
  - https://csrc.nist.gov/pubs/journal/2013/04/logic-minimization-techniques-with-applications-to/final
  - https://eprint.iacr.org/2019/856
  - https://eprint.iacr.org/2019/847
  - https://eprint.iacr.org/2019/833
  - https://eprint.iacr.org/2025/1493
  - https://eprint.iacr.org/2026/3077
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One Function, Three Pictures|One Function, Three Pictures]]
    - [[#Multiplying without Carries|Multiplying without Carries]]
    - [[#Two Bit Orders|Two Bit Orders]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Tables|Tables]]
    - [[#Barrett: Divide by Multiplying|Barrett: Divide by Multiplying]]
    - [[#Folding: Don't Divide Yet|Folding: Don't Divide Yet]]
    - [[#Dedicated Instructions|Dedicated Instructions]]
    - [[#An 8x8 Matrix in One Instruction|An 8x8 Matrix in One Instruction]]
    - [[#Plain XORs and Shifts|Plain XORs and Shifts]]
- [[#Worked Example: One Checksum, Nine Programs|Worked Example: One Checksum, Nine Programs]]
- [[#What Compilers Do|What Compilers Do]]
    - [[#Recognizing the Loop|Recognizing the Loop]]
    - [[#Choosing a Replacement|Choosing a Replacement]]
    - [[#How It Went Wrong|How It Went Wrong]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A CRC is a function made only of XORs and shifts. Such a function can be written as a table, a multiplication, a bit matrix or a dedicated instruction. Which one is best depends mostly on how many bits you handle at a time.*

- **The spread is enormous.** On one server CPU, the same CRC-32 runs at 0.11 GB/s bit by bit and at 110 GB/s with wide carry-less multiplies (measured for this note).
- **Three ideas give the speed:**
  - *Tables* handle a byte, or eight bytes, per step.
  - *Barrett reduction* turns the division into two carry-less multiplies.
  - *Folding* puts the division off until the end, so that long buffers need only multiplies and XORs.
- **Compilers do the first two, not the third.** GCC (since 15) and LLVM (since September 2025) recognize the 8-round loop inside a CRC function and replace that. Neither turns a loop over a buffer into folding. That step is still written by hand.
- **For one byte at a time, the multiply can lose.** In my test it ran at less than half the speed of the table. It wins on size (62 bytes of code against a 1,024-byte table) and on wider steps.
- **As of December 2026** both compilers have had wrong-code bugs here. The newest GCC one turned a CRC loop into an endless loop. `-fno-optimize-crc` is the way out in GCC.

---

## ***The Problem***

---

*Checksums are defined as division, one bit at a time. Most code that computes them is written that way too, and that is the slowest form there is.*

This is the textbook loop, here for CRC-16 with the polynomial 0x1021:

```c
uint16_t step(uint8_t data, uint16_t crc) {
  crc ^= data << 8;
  for (int i = 0; i < 8; i++)
    crc = (crc & 0x8000) ? (crc << 1) ^ 0x1021 : crc << 1;
  return crc;
}
```

It takes eight rounds per byte, and each round needs the result of the one before. A wide CPU can't help: there is nothing to run side by side.

An ordinary optimizer doesn't see a way out either. [[Loop Optimizations|Unrolling]] gives eight copies of the same chain. The fix needs a fact about the *whole* loop: that it is a linear function, and that linear functions can be split up and regrouped freely.

**Does such code matter?** Jeff Law, who helped bring the pass into GCC, says that the CoreMark benchmark started it, and that a test build of Fedora then showed such loops [in real programs as well](https://go.mail-archive.com/gcc-patches@gcc.gnu.org/msg316651.html). In CoreMark, replacing the loop is worth [about 10%](https://lf-rise.atlassian.net/wiki/spaces/HOME/pages/8589463/CT_01_007+-+CRC+Optimization+LLVM) of the score.

---

## ***Foundations***

---

*All you need is arithmetic where 1 + 1 = 0. Then XOR is addition, and a string of bits can be read as a vector or as a polynomial. Each reading suggests its own machine code.*

The number system is GF(2), explained in [[XOR and Algebraic Reasoning in Solvers#Arithmetic with Two Numbers|the XOR note]]. A function $f$ is **linear** if

$$
f(a \oplus b) = f(a) \oplus f(b)
$$

*In words: process the pieces separately, XOR the results.* Everything below is a use of this one line.

### One Function, Three Pictures

---

*The CRC step can be seen as a matrix, a table or a remainder. They are the same function.*

| Picture | What it says | Machine code it suggests |
|---|---|---|
| **Matrix** | Each output bit is the XOR of some input bits. One row of 0s and 1s per output bit | XOR gates, or a bit-matrix instruction |
| **Table** | Split the input into bytes, look up each byte's effect, XOR | Memory lookups |
| **Remainder** | Bits are coefficients of a polynomial, and the CRC is what is left after dividing by a fixed polynomial $G$ | Carry-less multiplies |

The polynomial view, with $n$ for the CRC width and $M$ for the message:

$$
\mathrm{crc}(M) = M \cdot x^{n} \bmod G
$$

*In words: append $n$ zero bits to the message, divide by $G$, keep the remainder.* For 0x1021, $G = x^{16} + x^{12} + x^5 + 1$. The hex constant leaves out the top bit, since it is [always set](https://docs.kernel.org/staging/crc32.html). Real CRCs also start from a fixed value and often flip the result at the end. That adds a constant and changes nothing else here.

### Multiplying without Carries

---

*School multiplication, except that the columns are XORed and nothing is carried. One instruction does it on most modern CPUs.*

```text
      1 0 1 1
  ×   0 0 1 1
  -----------
      1 0 1 1
    1 0 1 1
  -----------
    1 1 1 0 1      (plain multiplication would give 100001)
```

Because nothing carries, the product of two polynomials is exactly this. The [C++ proposal for `std::clmul`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r7.html) lists the hardware:

| CPU | Instruction | Size |
|---|---|---|
| x86 | `PCLMULQDQ` | 64 × 64 → 128 bits |
| x86, vector | `VPCLMULQDQ` | 2 or 4 of those at once |
| Arm | `PMULL`, `PMULL2` | 64 × 64 → 128 |
| RISC-V, Zbc | `clmul`, `clmulh`, `clmulr` | Low half, high half, and a "reversed" form [meant for CRCs](https://docs.riscv.org/reference/isa/v20260120/unpriv/b-st-ext.html) |

It has other uses. Multiplying by all ones gives a running XOR, where each bit becomes the parity of itself and the bits below. JSON parsers use that to find out which characters are inside quotes, a companion to the tricks in [[SIMD Text Search]].

### Two Bit Orders

---

*Some standards send the low bit of each byte first, others the high bit. Mix them up and nothing matches. It is also why the same CRC shows up with different-looking constants.*

- **Forward** (also called MSB-first, big-endian): shift left, test the top bit. CRC-16 with 0x1021 above.
- **Reflected** (LSB-first, little-endian): shift right, test the bottom bit, polynomial written backwards. The CRC-32 of zip and Ethernet is usually coded this way, with 0xEDB88320 in place of 0x04C11DB7.

Both compute the same kind of remainder. A carry-less product of two reversed 64-bit numbers comes out reversed too, but [one bit off](http://www.corsix.org/content/alternative-exposition-crc32_4k_pclmulqdq), since it has 127 bits and not 128. That is why published constants often look shifted by one.

---

## ***How We Got Here***

---

*Each step handles more bits per operation. Compilers joined late: they started doing in 2024 what libraries had done by hand for decades.*

```mermaid
timeline
    title More bits per step
    1988 : Sarwate, one table lookup per byte
    2005 : Several tables, 4 or 8 bytes per step
    2008 : Finding the fewest XORs is shown to be hard
    2009 : Intel's folding with carry-less multiply
    2024 : GCC recognizes CRC loops
    2025 : LLVM follows : Linux gets 512-bit folding
    2026 : Carry-less multiply in both compilers on x86 : wrong-code bugs
```

- **[Sarwate's table](https://docs.kernel.org/staging/crc32.html)** (1988) replaced eight rounds with one lookup.
- **Slicing** ([Kounavis and Berry, 2005](https://arxiv.org/html/2412.16398v1)) uses several tables at once. The lookups can overlap in time, and that is where the gain comes from.
- **Folding.** The [Intel white paper](https://www.researchgate.net/profile/Vinodh-Gopal-2/publication/263424619_Fast_CRC_computation/links/00b4953ac6964b81f5000000/Fast-CRC-computation.pdf) by Gopal and colleagues is still what most fast code is built on. Later work mainly made the vectors wider.
- **Compilers.** GCC's pass went in [in November 2024](https://go.mail-archive.com/gcc-cvs@gcc.gnu.org/msg12961.html), for GCC 15. LLVM's analysis followed in June 2025 and was used by default [from September 2025](https://discourse.llvm.org/t/rfc-new-analysis-for-polynomial-hash-recognition/86268).

---

## ***How It Works***

---

*Six ways to write the same function. For each: the idea, what it costs, and when it is the right one.*

```mermaid
flowchart TD
    A["Linear function on bits"] --> B{"How much data?"}
    B -->|"1 byte or word"| C{"CPU has a matching<br/>CRC instruction?"}
    C -->|yes| D["Use it"]
    C -->|no| E["Table, Barrett,<br/>or shifts and XORs"]
    B -->|"hundreds of bytes or more"| F["Fold with carry-less multiply,<br/>reduce once at the end"]
    B -->|"many separate bytes"| G["Bit-matrix instruction"]
```

### Tables

---

*Work out in advance what every possible byte does. Then a byte costs one lookup and one XOR.*

For the forward CRC-16:

```c
crc = (crc << 8) ^ T[(crc >> 8) ^ data];
```

- **Why it is right:** only the top 8 bits of the CRC decide anything during eight rounds. The other bits just move up. So the effect splits into "top byte" (table) XOR "rest" (shift). That is linearity.
- **Building the table is cheap for the same reason.** LLVM computes the 8 entries with one bit set and gets the rest [by XORing those](https://www.llvm.org/doxygen/HashRecognize_8cpp_source.html).
- **Slicing-by-8** takes 8 bytes, looks each up in its own table and XORs all eight. Four of the bytes don't depend on the previous CRC, so their loads [can start early](https://docs.kernel.org/staging/crc32.html).
- **Cost:** 1 KB for one CRC-32 table, 8 KB for eight. That is space taken from the L1 cache. The index also depends on the data, which matters if the data is secret (see [[Constant-Time Code Generation]]).

### Barrett: Divide by Multiplying

---

*Compilers replace division by a constant with a multiplication by its inverse. The same trick works for polynomials, and it is even simpler, because there are no carries to correct for.*

Take $t$ bits of data at once. Let $a$ be the top $t$ bits of the CRC XORed with the data. We want $a \cdot x^{n} \bmod G$. Compute one constant in advance:

$$
\mu = \left\lfloor \frac{x^{\,n+t}}{G} \right\rfloor
$$

Then two multiplies do the job:

$$
q = \left\lfloor \frac{a \cdot \mu}{x^{t}} \right\rfloor, \qquad
r = (q \cdot G) \bmod x^{n}
$$

*In words: multiply by the "inverse" and drop the low $t$ bits to get the quotient. Multiply back. The low $n$ bits are the remainder.*

- **Exact, always.** With integers, a rounded-down constant can give a quotient that is one too small, so Barrett's method ends with a check. (Compilers avoid the check by choosing a more precise constant: see [[Division by Constants and Strength Reduction#Three Things Called a Correction|the integer note]].) Here the error term has a negative degree, so it can't reach the part that is kept.
- **No subtraction needed.** $a \cdot x^n$ has zeros in its low $n$ bits, so the low bits of $q \cdot G$ [already are the remainder](https://gbmc.googlesource.com/linux/+/refs/heads/master/lib/crc/riscv/crc-clmul-template.h).

**By hand, for CRC-16/0x1021, one byte** (CRC 0, data 0x31):

| Step | Value |
|---|---|
| $G$, $\mu$ | 0x11021, 0x111 |
| $a$ | 0x31 |
| $a \cdot \mu$ | 0x3221 |
| $q$ (drop 8 bits) | 0x32 |
| $q \cdot G$ | 0x312672 |
| Low 16 bits | **0x2672**, same as the loop gives |

In the last product, the part above the low 16 bits is 0x31 again. That is $a \cdot x^{16}$ showing up, as it should.

I checked this formula against the bit loop for all 65,536 CRC values with polynomial 0x1021, and for 3,600 random combinations of polynomial, CRC and data, with CRCs of 8 to 64 bits. No mismatch.

### Folding: Don't Divide Yet

---

*For a long buffer, reducing after every step is wasted work. It is enough to keep a number that has the same remainder. Folding moves a block forward over the next one, cheaply.*

Take a 128-bit block $A$ that sits $T$ bits before the current position. Its contribution is $A \cdot x^T$. Split it into two halves, $A = H \cdot x^{64} + L$:

$$
A \cdot x^{T} \;\equiv\; H \cdot \underbrace{(x^{T+64} \bmod G)}_{k_1} \;\oplus\; L \cdot \underbrace{(x^{T} \bmod G)}_{k_2} \pmod G
$$

*In words: $k_1$ and $k_2$ are small constants. Two multiplies and an XOR turn the old block into something under 128 bits long that can be XORed onto the new data.*

```text
 before:  [ A ][ ........ T bits ........ ][ next block ]
 after:         [ ....................... ][ next block XOR fold(A) ]
```

1. **Several lanes.** Each fold waits a few cycles for its multiplies. So run four or more blocks side by side, each folding over the others (Intel: $T = 512$).
2. **Merge** the lanes into one block, with $T = 128$.
3. **Reduce once**: Barrett, a CRC instruction, or even a table for the last 16 bytes.

For CRC-32 the paper gives $k_1$ = 0x8833794C and $k_2$ = 0xE6228B11 for the four-lane loop. I recomputed both and they match.

**How many lanes?** Enough to cover the multiply's latency. One author puts it at [4 for the Intel chips of the time and 12 for Apple's M1](http://www.corsix.org/content/alternative-exposition-crc32_4k_pclmulqdq). Newer CPUs do it with 512-bit registers, holding four 128-bit blocks each.

**Without a multiply instruction** the same idea still works. Any multiple of $G$ counts as zero. [Chorba](https://arxiv.org/html/2412.16398v1) picks huge multiples with only three to five terms, so that folding becomes a few shifts and XORs. Its author reports twice the throughput of the best earlier software.

### Dedicated Instructions

---

*Some CPUs have the CRC step built in, but only for one or two polynomials. If yours isn't one of them, the instruction is useless to you.*

| CPU | Polynomials | Notes |
|---|---|---|
| x86 (SSE4.2) `CRC32` | [CRC-32C only](https://www.felixcloutier.com/x86/CRC32.html) (0x1EDC6F41, reflected) | Up to 8 bytes, 3 cycles latency on nearly all chips. One per cycle on most, [three on Zen 5](https://uops.info/html-instr/CRC32_R64_R64.html) |
| Arm `CRC32B`…`CRC32X` | [0x04C11DB7](https://developer.arm.com/architectures/instruction-sets/intrinsics/__crc32w), the zip one | The `CRC32C…` forms do 0x1EDC6F41 |
| RISC-V | None in Zbc | Any polynomial, through `clmul` |

With 3 cycles of latency and one start per cycle, a simple loop uses a third of the hardware. Fast code runs three streams and joins them. Since 2025, wide folding beats even that. Linux switched CRC-32C over for buffers of 512 bytes and more, on CPUs where 512-bit code runs well ([Biggers, MB/s](https://patchew.org/linux/20250719224938.126512-1-ebiggers@kernel.org/20250719224938.126512-3-ebiggers@kernel.org/)):

| CPU | 4,096 bytes: three `CRC32` streams | 4,096 bytes: 512-bit folding |
|---|---|---|
| AMD Zen 4 (Genoa) | 19,868 | 28,618 |
| AMD Zen 5 (Turin) | 29,566 | 58,468 |
| Intel Sapphire Rapids | 22,340 | 73,794 |

The generic method outruns the special-purpose instruction.

### An 8x8 Matrix in One Instruction

---

*x86's GFNI extension has an instruction that multiplies every byte of a vector by an 8x8 bit matrix. It was made for ciphers, but any linear function from a byte to a byte fits.*

`GF2P8AFFINEQB` computes, for each output bit, [the parity of (matrix row AND input byte)](https://www.felixcloutier.com/x86/GF2P8AFFINEQB), then XORs a constant byte. The rows are stored upside down: matrix byte 7 is the row for output bit 0.

The CRC-8 step (polynomial 0x07) is such a function. Its matrix, found by running the loop on the eight single-bit inputs:

```text
 input bit      7 6 5 4 3 2 1 0
 output bit 7   1 1 1 0 0 0 0 0
 output bit 6   0 1 1 1 0 0 0 0
 output bit 5   0 0 1 1 1 0 0 0
 output bit 4   0 0 0 1 1 1 0 0
 output bit 3   1 0 0 0 1 1 1 0
 output bit 2   0 1 0 0 0 1 1 1
 output bit 1   0 1 0 0 0 0 1 1
 output bit 0   1 1 0 0 0 0 0 1      as a constant: 0xC143478E1C3870E0
```

One instruction then does the whole loop, for all 64 bytes of a 512-bit register at once. That helps when there are 64 *separate* checksums. (Checked for all 256 inputs.)

**Compilers use it for everyday bit work:**

| Job | Without GFNI | With GFNI |
|---|---|---|
| Reverse the bits in each of 64 bytes | Two table shuffles plus masks and shifts | One instruction. Clang 18 already does this (own test) |
| Shift or rotate bytes by a constant | A 16-bit shift plus a mask | One instruction. [GCC patch, August 2025](https://gcc.gnu.org/pipermail/gcc-patches/2025-August/693186.html) |
| Arbitrary [[Bit Permutation Code Generation\|shuffle of bits]] inside a byte | Lookup | One instruction, any [permutation, copy or parity](https://gist.github.com/animetosho/d3ca95da2131b5813e16b5bb1b137ca0) |

To move bits *between* bytes, combine it with byte shuffles (other methods: [[Bit Permutation Code Generation#How It Works|the bit permutation note]]). One [worked method](http://bitmath.blogspot.com/2023/09/permuting-bits-with-gf2p8affineqb.html): write the wanted move as a mapping of index bits, split it into "within bytes" and "between bytes" steps, and let a [[CDCL SAT Solving|SAT solver]] find the masks. A bit transpose of a whole 512-bit register takes two instructions, the way back three.

### Plain XORs and Shifts

---

*If the constants have few set bits, no multiply is needed. And in hardware or bit-sliced code, the question becomes how few XORs can do the job.*

**Shifts for sparse constants.** In the Barrett example, $\mu$ = 0x111 and $G$ = 0x11021 have three and four set bits. Multiplying by them is a few shifts:

```c
uint16_t q = (crc >> 8) ^ data;                  // a
q ^= q >> 4;                                     // a * 0x111, top part
crc = (crc << 8) ^ (q << 12) ^ (q << 5) ^ q;     // q * 0x11021, low part
```

Ten operations, no table and no special instruction. It agrees with the loop on all 16,777,216 inputs, and in my test it was a little *faster* than the table (0.42 against 0.35 GB/s). It is the polynomial twin of [[Division by Constants and Strength Reduction#Multiplying by a Constant|strength reduction]], where multiplying by 5 becomes a shift and an add. LLVM developers named exactly this as a reason to [have carry-less multiply in the IR](https://github.com/llvm/llvm-project/pull/140301): the optimizer can expand it when the constant allows.

**The fewest XORs.** Now count gates. Given a matrix, find the shortest list of two-input XORs that produces all outputs. Sharing is the point, and *cancelling* is the surprise. Four outputs over $a, b, c, d$:

| Method | Steps | XORs |
|---|---|---|
| Each output by itself | | 8 |
| Share, never cancel | $a{\oplus}b$, then $\oplus c$, then $\oplus d$; and separately $b{\oplus}c$, $\oplus d$ | 5 |
| Allow cancelling | $a{\oplus}b$, $\oplus c$, $\oplus d$, then **XOR $a$ back in** to get $b{\oplus}c{\oplus}d$ | 4 |

[Boyar, Matthews and Peralta](https://csrc.nist.gov/pubs/conference/2008/08/29/shortest-linear-straightline-program-for-computing/final) proved in 2008 that finding the minimum is NP-hard, and that methods that never cancel can need at least 3/2 times the optimum in bad cases. Their heuristic builds one new signal at a time and prefers the one that brings all outputs closest. For the 8-bit part of a CRC step, with my own small implementations:

| Function (8 bits in) | Each output alone | Sharing only (Paar's greedy method) | Boyar-Peralta |
|---|---|---|---|
| CRC-8, 0x07 | 18 | 13 | **12** |
| CRC-16, 0x1021 | 16 | 8 | 8 |
| CRC-16, 0x8005 | 27 | 11 | 11 |
| CRC-32, 0x04C11DB7 | 82 | 37 | **31** |

*(Best of 300 randomized runs each. These are upper bounds, not proven minima.)*

The best-studied matrix is AES MixColumns, 32 by 32. Its record shows how hard the last few gates are: 97 in 2018, then [95](https://eprint.iacr.org/2019/856), [94](https://eprint.iacr.org/2019/847) and [92](https://eprint.iacr.org/2019/833) in 2019, later 91, and [89 in 2025](https://eprint.iacr.org/2025/1493). It is still one matrix at a time. For area, fewest XORs isn't even the right goal, since three- and four-input XOR cells can be smaller, as a [November 2026 paper](https://eprint.iacr.org/2026/3077) uses.

This is the linear corner of [[Exact Logic Synthesis]] and [[Superoptimization]]. I found no compiler that runs such a search on ordinary code.

---

## ***Worked Example: One Checksum, Nine Programs***

---

*The same CRC-32, written nine ways and timed. The interesting lines are the two where the clever method loses.*

| Method | 64 bytes | 1 KB | 64 KB |
|---|---|---|---|
| Bit by bit | 0.11 | 0.11 | 0.11 |
| Table, 1 byte per step | 0.47 | 0.47 | 0.47 |
| 8 tables, 8 bytes per step | 1.90 | 1.90 | 1.90 |
| **Barrett, 1 byte per step** | **0.20** | **0.20** | **0.20** |
| Barrett, 4 bytes per step | 0.73 | 1.14 | 1.18 |
| Folding, 4 × 128 bits | (1.90) | 26.2 | 30.7 |
| Folding, 4 × 512 bits | (1.88) | 37.1 | 110.3 |
| *CRC-32C:* `crc32` instruction, 1 byte | 1.28 | 1.28 | 1.28 |
| *CRC-32C:* `crc32` instruction, 8 bytes | 10.3 | 10.3 | 10.3 |

*GB/s, higher is better. In brackets: too short to fold, so my code falls back to the 8 tables.*

What to read from it:

1. **Bits per step decide.** Every method is a chain in which each step waits for the last. Barrett costs two multiplies and some register moves whether it handles 1 byte or 4. With one byte it loses to the table, with four it wins by 2.5 times.
2. **So "has a carry-less multiply" isn't enough to pick it.** For the usual 8-round loop the multiply is a *size* optimization on this machine: 62 bytes of code and a 16-byte constant, against 26 bytes and a 1,024-byte table.
3. **Folding is in another league**, because it removes the chain. No compiler does it for you.
4. **Short inputs** belong to tables or the CRC instruction.

**What was run.** C with intrinsics, GCC 13 at `-O2`, on a cloud VM with an Intel Xeon that has AVX-512. Best of 15 runs, buffer in cache. Each method was compared with the bit loop on 3,000 random buffers with random offsets and starting values, without a mismatch. A shared VM is a rough instrument: trust the ratios, not the second digit. Other CPUs have faster or slower multiplies, so line 1 against line 2 may come out differently there.

---

## ***What Compilers Do***

---

*Both compilers look for the inner 8-round loop, check that it really is a CRC, and swap in something else. The [[XOR and Algebraic Reasoning in Solvers#Where Compilers Meet It: CRC Loops|XOR note]] covers how the check relates to linear algebra. Here is the code generation side.*

### Recognizing the Loop

---

*The two have opposite styles. GCC runs the loop on symbolic bits. LLVM matches a strict shape.*

| | GCC (`-foptimize-crc`, on from `-O2`) | LLVM (`HashRecognize`) |
|---|---|---|
| **Loop** | [Innermost](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/gimple-crc-optimization.cc), two conditional blocks | [Innermost, one block](https://www.llvm.org/doxygen/HashRecognize_8cpp_source.html), so the "if" must already be a select |
| **Rounds** | Exactly 8, 16, 24, 32 or 64 | Any constant, up to the width of the data |
| **Values carried around the loop** | At most two besides the counter's: CRC and data | The same |
| **Polynomial** | Constant | Constant |
| **Proof** | Symbolic run, compared with a reference shift register after every round | Shape match plus a check that the right bit is tested, and that no instruction in the loop is left unexplained |

Both leave out anything with a polynomial that is only known at run time, tables that are already there, and loops over buffers (they only see the inner loop).

### Choosing a Replacement

---

*First a matching CRC instruction, then a carry-less multiply, then a table. That is the plan. Which targets really have the middle step differs, and changed in 2026.*

| Target | GCC | LLVM |
|---|---|---|
| **x86-64** | Before GCC 17: `crc32` for reflected CRC-32C, [otherwise a table](https://gcc.gnu.org/pipermail/gcc-patches/2026-October/734125.html). GCC 17 (in development): carry-less multiply with `-mpclmul`, and since October 22 [also for 64-bit CRCs](https://gcc.gnu.org/pipermail/gcc-cvs/2026-October/463583.html) | Table. Carry-less multiply [only when optimizing for size](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260713/316280.html) "for the moment" (July 2026) |
| **AArch64** | `crc32` or `pmull` [since GCC 15](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/gcc-15-continuously-improving) | Same as above |
| **RISC-V** | `clmul` with [Zbc or Zbkc](https://gcc.gnu.org/pipermail/gcc-patches/2024-September/664085.html) | Same as above |

- **LLVM's choice looks odd and fits my numbers:** table for speed, multiply for size. That is my reading. The commit message gives no measurements.
- **GCC's reflected tables were clumsy.** It reversed the input bits, used a forward table, and reversed the result. A [patch approved for GCC 17](https://gcc.gnu.org/pipermail/gcc-patches/2026-May/716803.html) builds a reversed table and drops both steps.
- **You can also ask directly.** GCC has [built-ins](https://gcc.gnu.org/onlinedocs/gcc/CRC-Builtins.html) such as `__builtin_rev_crc32_data8(crc, data, polynomial)`. The polynomial must be a constant. This doesn't depend on a loop being recognized.
- **Gains:** GCC's authors report "up to" [91% on i386, 98% on AArch64 and 93% on RISC-V](https://archive.fosdem.org/2025/schedule/event/fosdem-2025-5171-crc-detection-and-optimization/). These are best cases.

### How It Went Wrong

---

*Seven problems. Only one is a plain case of taking the wrong function for a CRC. The rest are in the plumbing around a correct idea.*

| Where | What happened | Kind |
|---|---|---|
| **GCC [117997](https://www.mail-archive.com/gcc-bugs@gcc.gnu.org/msg845152.html)** (before the release of GCC 15) | On AArch64, code with several CRC tables loaded the address of the same table for all of them. A [failing FLAC test](https://bugzilla.redhat.com/show_bug.cgi?id=2336715) in Fedora was suspected to be the same bug | Table address |
| **GCC 15, [size](https://community.arm.com/support-forums/f/compilers-and-libraries-forum/57709/bug-unexpected-optimization-strategy-arm-none-eabi-gcc-15/186885)** | On a small Arm chip, `-Os` gave 44 bytes of code plus a 1,024-byte table, 1,068 in all. `-O3` gave 104. A fix was announced for 15.3 | Wrong goal |
| **GCC [122991](https://gnu.googlesource.com/gcc/+/10932131fd133554ecd92f792e48f1015229dac6)** (December 2025) | The polynomial must be a constant. If another operand happened to have the same value, it could end up in a register. x86 had the same flaw | Back end |
| **GCC [127964](https://github.com/Rust-GCC/gccrs/pull/5156)** (fixed December 4, 2026) | After the CRC is replaced, the old loop is told to stop. The code assumed which way "stop" is. In the other case the loop never ended | Control flow |
| **LLVM [213080](https://github.com/llvm/llvm-project/pull/213080)** | The loop also produced another value that was used later, such as the counter. The check didn't cover that | Leftover use |
| **LLVM [234272](https://github.com/llvm/llvm-project/issues/234272)** (October 2026) | A loop that tests the wrong bit was taken for a CRC, and the data byte was ignored | Wrong function |
| **LLVM [255193](https://github.com/llvm/llvm-project/issues/255193)** (December 22, 2026) | If the input is [[Undefined Behavior and Compiler Semantics\|poison]], the loop only returns poison. The table version reads memory at a poison address, which is undefined behavior | Undefined values |

**The endless loop had a real victim.** With GCC 16.1, saving a PNG from the Fortran library fplotlib [hung at 100% CPU](https://github.com/fortran-lang/fplotlib/issues/146), because the 8-round loop inside its CRC function never ended. The report of December 5 names the pass. The upstream fix, dated the day before, describes the same failure. I couldn't confirm which GCC 16 release will carry it.

**Two lessons for anyone who writes such a pass:**

- *Proving the function right is the easy half.* For linear code, [[XOR and Algebraic Reasoning in Solvers#Where Compilers Meet It: CRC Loops|25 test inputs settle it]] for a CRC-16 byte step. The other bugs are about addresses, exits, uses and poison.
- *Compare the whole loop, not only its result.* A [[Translation Validation|translation validator]] sees the poison case. The endless loop would need a check for termination as well. Running the replaced code in tests finds it at once.

---

## ***Where It Is Now***

---

*As of December 26, 2026. The compilers have the pieces, and the good hand-written libraries are still far ahead for buffers.*

| Who | State |
|---|---|
| **GCC 15, 16** | On from `-O2`. If you build with 16.1 and have hand-written CRC loops, test them, or use `-fno-optimize-crc` |
| **GCC 17** (in development) | Carry-less multiply on x86, 64-bit CRCs, simpler reflected tables |
| **LLVM** (development) | Tables by default, carry-less multiply for size. Issue 255193 was opened four days ago and is open. Issue 234272 was open, with no fix linked, in the copy I could read, dated October 23 |
| **LLVM IR** | A generic [`llvm.clmul`](https://github.com/llvm/llvm-project/pull/140301), with a fallback for targets without the instruction |
| **C++** | [`std::clmul`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r7.html), revision 7 (September 2026), sent on to the library wording group, not yet voted in |
| **Linux** | One [assembly template](https://lkml.iu.edu/2502.1/02420.html) for all x86 CRCs, 128 to 512 bits wide, with constants from a script (2025). RISC-V has a counterpart |

**The gap** in one line: recognizing the inner loop takes my example from 0.11 to 0.47 GB/s. Folding takes it to 110.

---

## ***Trade-offs & Open Problems***

---

*Know your data length and your polynomial. They decide more than the compiler does.*

| Situation | Use | Watch out for |
|---|---|---|
| Long buffers | A library that folds, or the kernel's | On Intel, 512-bit units need [about 2 µs to warm up](https://patchew.org/linux/20250719224938.126512-1-ebiggers@kernel.org/20250719224938.126512-3-ebiggers@kernel.org/). Bad for a rare short message |
| Free choice of polynomial | CRC-32C | Fast on both x86 and Arm |
| Small device, no multiply | Shifts and XORs if the constants are sparse, else a table | `-Os` with early GCC 15 |
| Many short, separate items | CRC instruction, or a bit matrix | GFNI only takes 8 bits at a time |
| Secret data | Not tables | Lookups leak through the cache. A CRC protects against accidents, never against attackers |
| Hardware | An XOR-minimizing tool | Fewest gates isn't smallest area or shortest delay |

**Open:**

- **Folding in the compiler.** It would need to recognize the loop over the *buffer* and handle short lengths, leftovers and wide registers. LLVM and GCC only look at innermost loops today.
- **Choosing by step width.** A 32-round loop should favor the multiply, an 8-round loop perhaps the table. I found no sign that either compiler weighs that.
- **More than CRC.** LLVM's proposal also names [Rabin fingerprints, GHASH and the AES column mix](https://discourse.llvm.org/t/rfc-new-analysis-for-polynomial-hash-recognition/86268). Only CRC is recognized so far.
- **Any linear function.** If a compiler can tell that code is linear, it can extract the matrix and pick *any* implementation. GCC already computes that matrix, bit by bit, and uses it only to say "yes, a CRC".

---

## ***Resources***

---

*For the theory, start with the kernel's tutorial, then the corsix article. For the compiler side, read the GCC pass itself.*

**How CRCs are computed**

- Linux kernel, [Brief tutorial on CRC computation](https://docs.kernel.org/staging/crc32.html): division, bit order, tables.
- Gopal and others, [Fast CRC Computation for Generic Polynomials Using PCLMULQDQ Instruction](https://www.researchgate.net/profile/Vinodh-Gopal-2/publication/263424619_Fast_CRC_computation/links/00b4953ac6964b81f5000000/Fast-CRC-computation.pdf), Intel (author's copy).
- Peter Cawley, [An alternative exposition of crc32_4k_pclmulqdq](http://www.corsix.org/content/alternative-exposition-crc32_4k_pclmulqdq): folding from first principles.
- Russell, [Chorba](https://arxiv.org/html/2412.16398v1), 2024: fast without tables or multiplies.
- Eric Biggers's Linux work: [x86 template](https://lkml.iu.edu/2502.1/02420.html), [RISC-V template](https://gbmc.googlesource.com/linux/+/refs/heads/master/lib/crc/riscv/crc-clmul-template.h), [CRC-32C benchmarks](https://patchew.org/linux/20250719224938.126512-1-ebiggers@kernel.org/20250719224938.126512-3-ebiggers@kernel.org/).

**Instructions**

- x86 [`CRC32`](https://www.felixcloutier.com/x86/CRC32.html) and its [measured timings](https://uops.info/html-instr/CRC32_R64_R64.html), [`GF2P8AFFINEQB`](https://www.felixcloutier.com/x86/GF2P8AFFINEQB), Arm [`CRC32W`](https://developer.arm.com/architectures/instruction-sets/intrinsics/__crc32w), RISC-V [Zbc](https://docs.riscv.org/reference/isa/v20260120/unpriv/b-st-ext.html).
- [Unexpected uses of GF2P8AFFINEQB](https://gist.github.com/animetosho/d3ca95da2131b5813e16b5bb1b137ca0) (a list), and [Permuting bits with GF2P8AFFINEQB](http://bitmath.blogspot.com/2023/09/permuting-bits-with-gf2p8affineqb.html).

**Compilers**

- GCC: [the pass](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/gimple-crc-optimization.cc), [first commit](https://go.mail-archive.com/gcc-cvs@gcc.gnu.org/msg12961.html), [replacing the loop](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg354091.html), [x86 multiply](https://gcc.gnu.org/pipermail/gcc-patches/2026-October/734125.html).
- LLVM: [HashRecognize](https://www.llvm.org/doxygen/HashRecognize_8cpp_source.html), [proposal and status](https://discourse.llvm.org/t/rfc-new-analysis-for-polynomial-hash-recognition/86268), [carry-less multiply commit](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260713/316280.html).

**Fewest XORs**

- Boyar, Matthews, Peralta, [On the Shortest Linear Straight-Line Program for Computing Linear Forms](https://csrc.nist.gov/pubs/conference/2008/08/29/shortest-linear-straightline-program-for-computing/final), 2008, and [Logic Minimization Techniques with Applications to Cryptology](https://csrc.nist.gov/pubs/journal/2013/04/logic-minimization-techniques-with-applications-to/final), 2013 (abstracts read).
- AES MixColumns: [95](https://eprint.iacr.org/2019/856), [94](https://eprint.iacr.org/2019/847), [92](https://eprint.iacr.org/2019/833), [89](https://eprint.iacr.org/2025/1493) XORs (abstracts read).

---

## ***Related Notes***

---

*Read the XOR note for why linear functions are so easy to check. The others are neighbors in code generation and in use.*

- [[XOR and Algebraic Reasoning in Solvers]]: GF(2) from the solver's side, and why 25 inputs prove a CRC step right.
- [[Loop Optimizations]] and [[Loop Idiom Recognition]] (planned): CRC is one of several loops that compilers replace outright.
- [[SIMD Text Search]]: other work with byte shuffles and bit masks.
- [[Instruction Selection]] and [[Microarchitectural Performance Models]]: how a compiler picks between a table and a multiply.
- [[Superoptimization]] and [[Exact Logic Synthesis]]: searching for the shortest program or circuit.
- [[Logic Synthesis with And-Inverter Graphs]]: why XOR-heavy circuits are awkward there.
- [[Translation Validation]] and [[Compiler Testing and Fuzzing]]: how these bugs are found.
- [[Undefined Behavior and Compiler Semantics]]: what poison is.
- [[Constant-Time Code Generation]]: why secret data and tables don't mix.
- [[Hardened Allocators and Type Isolation]]: Scudo puts a CRC-32 based checksum in every chunk header.
- [[End-to-End Data Integrity]] and [[Silent Data Corruption]]: what checksums are for, in storage and distributed systems.
- [[Mixed Boolean-Arithmetic Simplification]] (planned): when XORs and additions are mixed and linearity is gone.
- [[Division by Constants and Strength Reduction]] — the integer version of the Barrett step, where rounding matters.
- [[Bit Permutation Code Generation]]: the special case where every output bit copies one input bit, and the other ways to shuffle bits.
- [[Multiword Arithmetic and Montgomery Multiplication]]: Barrett and Montgomery reduction for ordinary integers, where carries make everything harder.
