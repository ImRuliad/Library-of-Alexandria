---
tags:
  - compilers
  - code-generation
  - backends
  - bit-manipulation
  - simd
status: complete
sources:
  - https://programming.sirrida.de/bit_perm.html
  - https://www.princeton.edu/~rblee/ELE572Papers/EfficientPermutations_LeeShiYang.pdf
  - https://www.lirmm.fr/arith18/papers/hilewitz-PerformingBitManipulations.pdf
  - https://homepages.inf.ed.ac.uk/rni/comp-arch/Networks/benes.html
  - https://docs.juliahub.com/General/BitPermutations/stable/
  - https://apache.googlesource.com/kudu/+/refs/tags/1.16.0-RC1/src/kudu/common/zp7.cc
  - https://github.com/zwegner/zp7
  - https://uops.info/html-instr/PEXT_R32_R32_M32.html
  - https://documentation-service.arm.com/static/668bc0a369e89f01e39c4668?token=
  - https://docs.riscv.org/reference/isa/v20260120/unpriv/b-st-ext.html
  - https://gist.github.com/Validark/9455d410ccc8e4bfd1c1c5c4fa38f934
  - https://www.felixcloutier.com/x86/vpshufbitqmb
  - https://en.wikichip.org/wiki/x86/avx512_vbmi
  - http://bitmath.blogspot.com/2023/09/permuting-bits-with-gf2p8affineqb.html
  - http://bitmath.blogspot.com/2023/04/not-transposing-16x16-bitmatrix.html
  - https://arxiv.org/html/2403.06898v4
  - https://gcc.gnu.org/legacy-ml/gcc-patches/2009-06/msg00973.html
  - https://gnu.googlesource.com/gcc/+/refs/heads/master/gcc/gimple-ssa-store-merging.cc
  - https://gcc.gnu.org/pipermail/gcc-cvs/2026-May/453959.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2026-August/726901.html
  - https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg419161.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2026-October/733162.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2026-October/736861.html
  - https://reviews.llvm.org/D15118?id=41523
  - https://reviews.llvm.org/D90170
  - https://reviews.llvm.org/D88292
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20200928/837228.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20200914/832208.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20141215/248964.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240415/1342549.html
  - https://discourse.llvm.org/t/llvm-weekly-651-june-22nd-2026/91126
  - https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260907/332363.html
  - https://phoronix.com/news/LLVM-Improve-AMD-PDEP-PEXT
  - https://github.com/llvm/llvm-project/pull/227292
  - https://github.com/llvm/llvm-project/pull/255243
  - https://github.com/llvm/llvm-project/issues/204945
  - https://github.com/llvm/llvm-project/issues/241262
  - https://bugs.openjdk.org/browse/JDK-8373613
  - https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3104r6.html
  - https://github.com/rust-lang/rust/issues/149069
  - https://golang.org/issue/45455
  - https://ratatoskr.run/bpf/2026/04/3539489/t
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Permutation Is a List of Sources|A Permutation Is a List of Sources]]
    - [[#The Delta Swap|The Delta Swap]]
    - [[#Swapping Index Bits|Swapping Index Bits]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Groups: Rotate, Mask, Combine|Groups: Rotate, Mask, Combine]]
    - [[#Networks: Any Permutation in 2 log n - 1 Swaps|Networks: Any Permutation in 2 log n - 1 Swaps]]
    - [[#Compress and Expand|Compress and Expand]]
    - [[#Sheep and Goats: Sorting Bits|Sheep and Goats: Sorting Bits]]
    - [[#Tables|Tables]]
    - [[#Vector Instructions|Vector Instructions]]
    - [[#Letting a Solver Find the Masks|Letting a Solver Find the Masks]]
- [[#Worked Example: One Shuffle, Five Programs|Worked Example: One Shuffle, Five Programs]]
- [[#What the Hardware Offers|What the Hardware Offers]]
- [[#What Compilers Do|What Compilers Do]]
    - [[#Tracking Where Each Bit Came From|Tracking Where Each Bit Came From]]
    - [[#Where They Give Up|Where They Give Up]]
    - [[#One Back End That Goes Further|One Back End That Goes Further]]
    - [[#Slow PEXT: When the Instruction Is a Trap|Slow PEXT: When the Instruction Is a Trap]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Moving bits around inside a word is free in hardware (just wires) and awkward in software. There are five or six standard ways to do it. Compilers know a few special cases and leave the rest to you.*

- **Three cases are easy:** rotate, byte swap and bit reversal. Compilers recognize the usual ways of writing the first two and turn them into one instruction. Bit reversal is recognized by LLVM but not yet by a released GCC, as far as I could find.
- **The general case has no good compiler support on mainstream CPUs.** If you scatter 64 bits in an arbitrary order, GCC and Clang translate your loop or your masks more or less as written.
- **The tools for doing it yourself:**
  - *Delta swaps*: exchange two sets of bits with six operations. 11 of them give any order of 64 bits.
  - *Compress* (x86 `PEXT`): pull chosen bits together. Six rounds of it also give any order.
  - *Tables*: one lookup per byte.
  - *Vector bit shuffles*: one instruction on recent x86 servers.
- **In my test** of one arbitrary 64-bit shuffle, the spread was 80 times: from about 140 cycles for a bit loop to under 2 for a vector bit shuffle.
- **`PEXT` can be a trap.** It takes 3 cycles on Intel and on AMD since Zen 3, but runs as slow microcode on older AMD chips.
- **As of December 2026** LLVM has portable compress and expand operations (since June), GCC has a bit-reverse built-in (since May, for GCC 17), and a proposal aimed at C++29 covers both.

---

## ***The Problem***

---

*Software works on whole words. A bit permutation treats every bit differently. The question is how to group the moves so that one instruction handles many bits.*

Take the plainest version. `P[i]` says which input bit ends up at position `i`:

```c
uint64_t permute(uint64_t x) {
  uint64_t r = 0;
  for (int i = 0; i < 64; i++)
    r |= ((x >> P[i]) & 1) << i;
  return r;
}
```

That is one bit per round, 64 rounds. A circuit would need no gates at all.

**Where it comes up:**

| Job | What moves |
|---|---|
| Network and file formats | Byte swap |
| Ciphers such as DES | Arbitrary fixed shuffles |
| FFTs, [[CRC and GF(2) Code Generation#Two Bit Orders\|reflected CRCs]] | Bit reversal |
| Variable-length integers (varints) | Gather 7 bits from each byte |
| Maps, databases, graphics (Morton codes) | Interleave the bits of x and y |
| Chess programs | Collect the squares that can block a piece |

The [C++ proposal P3104](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3104r6.html) lists most of these, and found about 1,300 files on GitHub that use the x86 compress and expand instructions through their intrinsics.

---

## ***Foundations***

---

*Three ideas cover almost everything: describe a permutation by its sources, swap many pairs at once, and look at the index bits instead of the bits.*

### A Permutation Is a List of Sources

---

*For each output bit, write down which input bit it comes from. That list is the whole function.*

Write $p(i)$ for the source of output bit $i$:

$$
r_i = x_{p(i)}
$$

*In words: output bit $i$ is a copy of input bit $p(i)$.* A real **permutation** uses every input bit once. If we also allow "always 0" and repeated bits, we get **bit selection**, which covers masks and shifts too.

This is a special case of a linear function over GF(2), where each output is an XOR of inputs ([[CRC and GF(2) Code Generation#One Function, Three Pictures|the CRC note]]). Here every output has at most *one* input. That makes some things much easier.

**A cheap test.** Six test words are enough to read off a 64-bit permutation completely. Choose word $j$ so that its bit $i$ equals bit $j$ of the number $i$: `0xAAAA…`, `0xCCCC…`, `0xF0F0…`, `0xFF00…`, and so on. Output bit $i$ then spells out $p(i)$ in binary, across the six results. (Checked on 200 random permutations. It relies on the function being a permutation in the first place.) If two programs are both known to be permutations, comparing them on these six inputs proves them equal.

### The Delta Swap

---

*The workhorse. It exchanges two groups of bits that are the same distance apart, all in one go.*

```c
t = ((x >> d) ^ x) & m;     // where do the two groups differ?
x = x ^ t ^ (t << d);       // flip exactly those bits, on both sides
```

Each bit $i$ set in the mask `m` is swapped with bit $i + d$. It costs six operations (shift, XOR, AND, shift, XOR, XOR), however many pairs there are. The two groups must not overlap.

**Example: transpose an 8x8 bit matrix** stored in 64 bits, one row per byte. Three delta swaps do it:

| Shift $d$ | Mask $m$ | What it swaps |
|---|---|---|
| 7 | `0x00AA00AA00AA00AA` | Within 2x2 blocks |
| 14 | `0x0000CCCC0000CCCC` | 2x2 blocks within 4x4 blocks |
| 28 | `0x00000000F0F0F0F0` | 4x4 blocks |

18 operations for 56 bits that move. (Checked on 1,000 random matrices.)

### Swapping Index Bits

---

*Many useful permutations look messy bit by bit and simple when you write each position in binary. Then they just flip or reorder the index bits.*

A position in a 64-bit word is a 6-bit number, $a_5a_4a_3a_2a_1a_0$. The top three bits say which byte, the bottom three which bit within it.

| Permutation | What happens to the index | Cheap because |
|---|---|---|
| Byte swap | Flip $a_5, a_4, a_3$ | Hardware instruction |
| Reverse the bits of each byte | Flip $a_2, a_1, a_0$ | Three swap steps |
| Reverse all 64 bits | Flip all six | The two rows above, in any order |
| 8x8 transpose | Exchange $a_5a_4a_3$ with $a_2a_1a_0$ | Three delta swaps |
| Interleave two halves (Morton) | Rotate the six index bits by one | Five delta swaps, or two expands |
| Rotate by $k$ | *Add* $k$ to the index. Not in this family | Hardware instruction |

There are only $6! \cdot 2^6 = 46{,}080$ such permutations for 64 bits, against $64! \approx 10^{89}$ in total. For 32 bits it is 3,840, few enough that [Jasper Neumann's permutation calculator](https://programming.sirrida.de/bit_perm.html) simply tries them all as a first step.

It is also why x86 compilers reverse bits as "byte swap, then three small swaps": the flips are independent, and the byte swap does half of them in one instruction.

---

## ***How We Got Here***

---

*Telephone engineers solved the general problem in the 1960s. Cryptographers asked for instructions around 2000. Compilers picked off special cases, and only in 2026 got general operations.*

```mermaid
timeline
    title From switchboards to intrinsics
    1964 : Benes, switching networks that can realize any permutation
    1968 : BESM-6 computer ships with bit pack and unpack
    2001 : Lee, Shi, Yang, permutation instructions for ciphers
    2007 : Hilewitz and Lee, one shifter that also does compress and expand
    2009 : GCC gets a pass for hand-written byte swaps
    2013 : Intel Haswell, PEXT and PDEP
    2015 : LLVM matcher learns bit reversal
    2020 : AMD Zen 3 makes PEXT fast
    2026 : Portable compress and expand in LLVM : bit-reverse built-in in GCC
```

- **[Beneš](https://homepages.inf.ed.ac.uk/rni/comp-arch/Networks/benes.html) (1964)** showed how to build a full $N \times N$ switch from small two-way switches. The same wiring diagram became the recipe for permuting bits.
- **[Lee, Shi and Yang](https://www.princeton.edu/~rblee/ELE572Papers/EfficientPermutations_LeeShiYang.pdf) (2001)** counted what ciphers paid: up to 256 instructions for a 64-bit permutation, or 31 with tables. They proposed three instructions that would each do it in at most 6 steps. One of them, GRP, is the "sheep and goats" operation below.
- **[Hilewitz and Lee](https://www.lirmm.fr/arith18/papers/hilewitz-PerformingBitManipulations.pdf) (2007)** made the hardware case. A butterfly circuit can do all rotates, shifts, compress and expand. It could replace a barrel shifter at about the same speed (15.5 against 15.1 gate delays) and nearly no extra area. Turning an arbitrary mask into control signals takes extra hardware.
- **The [BESM-6](https://gist.github.com/Validark/9455d410ccc8e4bfd1c1c5c4fa38f934)**, a Soviet machine built from 1968, already had both operations.
- **Compilers.** Andreas Krebbel's [GCC pass](https://gcc.gnu.org/legacy-ml/gcc-patches/2009-06/msg00973.html) of June 2009 found byte swaps written with shifts and masks. LLVM's matcher went from bytes to single bits [in December 2015](https://reviews.llvm.org/D15118?id=41523).

---

## ***How It Works***

---

*Six methods. The first is good for tidy permutations, the others for messy ones. Pick by how many different distances the bits travel and by what your CPU has.*

```mermaid
flowchart TD
    A["Fixed bit permutation"] --> B{"Rotate, byte swap<br/>or reversal?"}
    B -->|yes| C["Write it plainly or use the<br/>built-in: 1 to 20 instructions"]
    B -->|no| D{"Few different<br/>shift distances?"}
    D -->|yes| E["Rotate, mask, combine<br/>per group"]
    D -->|no| F{"Many words<br/>at once?"}
    F -->|"yes, on AVX-512"| G["Vector bit shuffle<br/>or byte shuffle plus bit matrix"]
    F -->|"yes, elsewhere"| H["Delta swaps:<br/>auto-vectorize well"]
    F -->|no| I["Tables, or<br/>6 rounds of compress"]
```

### Groups: Rotate, Mask, Combine

---

*Bits that travel the same distance can travel together. This is what most people write by hand.*

For each distance that occurs: rotate the word, mask out the bits that wanted that distance, OR them into the result. The cost is about three operations per *distance*, not per bit.

It is excellent for a few distances and bad for many. A random permutation of 64 bits has about 40 different rotate distances (my average over 2,000 samples; $64(1 - 1/e) \approx 40.5$ is what theory predicts). That is over 100 operations.

**Merging in steps is better when the pattern is regular.** Take the low four bits of each byte of a 32-bit word and pack them:

```c
// One group at a time: 4 distances, 10 operations
r = (x & 0xf) | ((x >> 4) & 0xf0) | ((x >> 8) & 0xf00) | ((x >> 12) & 0xf000);

// Halving steps: 7 operations
x &= 0x0f0f0f0f;                    // 0x12345678 -> 0x02040608
x = (x | x >> 4) & 0x00ff00ff;      //            -> 0x00240068
r = (x | x >> 8) & 0xffff;          //            -> 0x00002468
```

Neither compiler I tried turns the first form into the second. With `PEXT` it is one instruction plus a mask.

### Networks: Any Permutation in 2 log n - 1 Swaps

---

*A Beneš network is a fixed series of delta swaps that can produce any order at all. Only the masks change.*

For 64 bits, use delta swaps with these distances:

$$
32,\ 16,\ 8,\ 4,\ 2,\ 1,\ 2,\ 4,\ 8,\ 16,\ 32
$$

*In words: $2 \log_2 n - 1 = 11$ swaps, down and back up.* That is a butterfly network followed by its mirror image.

**Finding the masks** works from the outside in:

1. The two outermost swaps (both distance 32) decide, for every pair of bits, which one goes through the lower half of the word and which through the upper half.
2. The rule: two inputs that share a pair must take different halves, and so must two outputs that share a pair. Follow the chain from one constraint to the next. It always closes into a loop of even length, so the choices never conflict.
3. What is left is two separate problems of 32 bits. Repeat.

I wrote this in 40 lines of Python, and it matched the bit loop on 300 random permutations of 2 to 64 bits.

**How far from the best is it?** With free choice of distance and mask you can often do better. I computed the true minimum number of delta swaps for *every* permutation of up to 8 bits (breadth-first search):

| Bits | Permutations | Need 0 / 1 / 2 / 3 / 4 swaps | Beneš uses |
|---|---|---|---|
| 4 | 24 | 1 / 8 / 15 / – / – | 3 |
| 6 | 720 | 1 / 31 / 342 / 346 / – | – (needs a power of 2) |
| 8 | 40,320 | 1 / 100 / 4,654 / 34,981 / 584 | 5 |

Every 8-bit permutation needs at most four, and 99% need at most three. Bit reversal needs three. The perfect shuffle needs only two. Allowing rotates as extra steps hardly helps: 192 permutations still need four. For 64 bits, nobody can search like this, and the calculators use heuristics.

### Compress and Expand

---

*Compress takes the bits under a mask and packs them at the bottom. Expand puts them back. Most software needs this more often than a full permutation.*

```text
 x        a b c d e f g h
 mask     0 1 1 0 0 1 0 1
 compress(x, mask)   =  0 0 0 0 b c f h
 expand(…, mask)     =  0 b c 0 0 f 0 h
```

On x86 these are `PEXT` and `PDEP` (from the BMI2 extension). Without them, there is a neat method in six steps:

1. Each selected bit must move down by the number of *zeros* in the mask below it. Call that its distance.
2. Write the distances in binary. In round $k$, move the bits whose distance has bit $k$ set, by $2^k$ places.
3. The catch is computing the distances. "Is the number of zeros below me odd?" is a running XOR over the inverted mask. That takes six shift-and-XOR steps, or one [[CRC and GF(2) Code Generation#Multiplying without Carries|carry-less multiply]] by all ones.

Zach Wegner's [zp7](https://github.com/zwegner/zp7) library uses the carry-less multiply (I read the code in the [copy that Apache Kudu ships](https://apache.googlesource.com/kudu/+/refs/tags/1.16.0-RC1/src/kudu/common/zp7.cc)). **A shorter chain.** After round $k$, every distance still to go is a multiple of $2^{k+1}$. So the next running XOR can take bigger strides and needs one step fewer each time: 6 + 5 + 4 + 3 + 2 + 1 = 21 steps instead of 36. Rust's core library does it this way, and [an open LLVM patch](https://github.com/llvm/llvm-project/pull/227292) wants to make it the default where no compress instruction exists.

**If the mask is known in advance**, the six move masks can be computed once, and each use is six rounds of plain shifts and masks.

| 64-bit compress, mask with 32 bits set | Cycles per word, independent words | Cycles, each waiting for the last |
|---|---|---|
| Loop over the mask bits | 66 | 91 |
| Six rounds, running XOR by shifts | 54 | 56 |
| Six rounds, shorter XOR chains | 40 | 42 |
| Six rounds, carry-less multiply | 26 | 27 |
| Six rounds, masks prepared beforehand | 12 | 22 |
| `PEXT` | 1.0 | 4.0 |

*(My measurements. Setup is described [[#Worked Example: One Shuffle, Five Programs|below]]. The last column includes one addition.)*

**A real use:** the [SFVInt](https://arxiv.org/html/2403.06898v4) varint decoder first compresses the "more bytes follow" bits of a word, jumps on that value to a prepared case, and there compresses out the payloads. Its authors report up to twice the speed of Protobuf and Folly.

### Sheep and Goats: Sorting Bits

---

*Split a word by a mask: one kind of bit to the left, the other to the right, order kept. Do that log n times and you have sorted the bits by destination.*

With compress it is one line:

```c
#define SAG(x, m)  (pext(x, m) | pext(x, ~m) << popcount(m))
```

This is one pass of a **radix sort**. Label every bit with its destination, a 6-bit number. In round $k$, send the bits whose label has a 0 in place $k$ to the bottom and the others to the top. Because each pass keeps the order within a group, six passes put everything where it belongs.

So any 64-bit permutation costs six rounds of two `PEXT`, a shift and an OR: 24 operations, against 66 for the Beneš network. This is the GRP instruction of Lee, Shi and Yang, assembled from two halves.

### Tables

---

*Bits don't interact. So look up where each byte's bits go, and OR the eight results.*

```c
r = T[0][x & 255] | T[1][(x >> 8) & 255] | … | T[7][x >> 56];
```

- **Cost:** eight loads and seven ORs, whatever the permutation. And 16 KB of tables for 64 bits, which is a third to a half of a common L1 data cache (32 or 48 KB).
- **It is hard to beat for one word at a time**, as long as the tables stay in the cache.
- **Not for secrets.** The addresses depend on the data ([[Constant-Time Code Generation]]). That matters, since ciphers are a main customer.

### Vector Instructions

---

*Recent x86 chips can do in one or two instructions what the methods above build from parts.*

| Instruction | What it does | Limit |
|---|---|---|
| `PSHUFB`, `VPERMB`; `TBL` on Arm | Moves whole bytes | Not single bits. Also a [[SIMD Text Search#PSHUFB as a 16-Entry Lookup Table\|small lookup table]] |
| [`GF2P8AFFINEQB`](http://bitmath.blogspot.com/2023/09/permuting-bits-with-gf2p8affineqb.html) | Any permutation of the bits *inside* each byte (more: [[CRC and GF(2) Code Generation#An 8x8 Matrix in One Instruction\|any 8x8 bit matrix]]) | Doesn't cross bytes. I checked all 40,320 permutations on all 256 inputs |
| [`VPMULTISHIFTQB`](https://en.wikichip.org/wiki/x86/avx512_vbmi) | For each output byte, any 8 *neighboring* bits of a 64-bit word | Neighbors only |
| [`VPSHUFBITQMB`](https://www.felixcloutier.com/x86/vpshufbitqmb) | For each output bit, any bit of a 64-bit word | Result lands in a mask register |

The last one is a complete 64-bit permutation in one instruction. Copy the word into all eight lanes of a 512-bit register, use the list $p$ itself as the control bytes, and the 64-bit mask that comes out is the answer:

```c
uint64_t permute(uint64_t x) {
  __m512i copies = _mm512_set1_epi64(x);
  return _mm512_bitshuffle_epi64_mask(copies, _mm512_loadu_si512(P));
}
```

No masks to compute, no network. Repeated bits work too. It needs AVX-512 with BITALG (Intel server chips since Ice Lake, AMD since Zen 4). Julia's [BitPermutations](https://docs.juliahub.com/General/BitPermutations/stable/) library uses AVX-512 bit shuffles where it can, compress next, and a Beneš network otherwise.

### Letting a Solver Find the Masks

---

*Once you fix the sequence of instructions, the constants are a small puzzle. A SAT solver is good at those.*

The blog *Bits, Math and Performance(?)* shows the method for bit-matrix transposes:

1. **Find the shape by thinking about index bits.** For a 512-bit register, a position has three parts: which 64-bit word, which byte, which bit. `VPERMB` can rearrange the first two parts. `GF2P8AFFINEQB` can change the third, and used [with its operands exchanged](http://bitmath.blogspot.com/2023/09/permuting-bits-with-gf2p8affineqb.html) it swaps the second and third. Write the goal in those terms, and the order of instructions follows.
2. **Leave the constants open** and ask a [[CDCL SAT Solving|SAT solver]] for them. "Correct for all inputs" would normally be a hard kind of question. For permutations a few inputs settle it: for a 16x16 transpose [four example words were enough](http://bitmath.blogspot.com/2023/04/not-transposing-16x16-bitmatrix.html). The solver was MiniSat, and the answer has three instructions.

This is [[Program Synthesis#Component-Based Synthesis|component-based synthesis]] in miniature: the parts are given, the solver fills in the numbers. A general [[Superoptimization|superoptimizer]] would have to find step 1 as well.

---

## ***Worked Example: One Shuffle, Five Programs***

---

*The same random 64-bit permutation, five ways. The ranking depends on whether you process one word or a whole array.*

| Method | Operations | Extra memory | Independent words | Each waiting for the last |
|---|---|---|---|---|
| Bit loop | 64 rounds | 64 B | 142 | 147 |
| 11 delta swaps | 66 | – | 24 | 65 |
| 6 rounds of sheep and goats | 24 | – | 12 | 33 |
| 8 byte tables | 15, plus shifts and masks | 16 KB | 5.0 | 15 |
| `VPSHUFBITQMB` | 3 | 64 B | 1.8 | 12.7 |
| *For comparison: reversing 64 bits* | | | | |
| 3 swap steps and a byte swap | 16 | – | 4.5 | 12.9 |
| Bit matrix and a byte swap | 4 | 16 B | 1.7 | 10.8 |

*Cycles per 64-bit word, lower is better.*

What to read from it:

1. **Tables win among the portable methods**, on an idle machine with a warm cache. In a real program the 16 KB compete with everything else.
2. **Sheep and goats halves the cost of the network**, but only where `PEXT` is fast.
3. **Delta swaps vectorize.** They use only shifts, ANDs and XORs. When Clang 18 compiled the same loop for AVX-512, the network dropped from 24 to 5 cycles per word and the reversal to 0.7. The compress version can't follow, since there is no vector `PEXT` on x86.
4. **Even the one-instruction version takes 12 cycles** when you have to wait for it: the word travels to a vector register, through the shuffle, and back through a mask register.

**What was run.** C with intrinsics on a cloud VM with an Intel Xeon (model 207, AVX-512). GCC 13 at `-O2`, vectorizer off except where noted. 4,096 words in cache, best of 400 runs, repeated three times. Time was converted to cycles by timing a chain of 3-cycle multiplies. All versions agreed with the bit loop on 204,800 inputs. A shared VM is a rough instrument: trust the ratios.

---

## ***What the Hardware Offers***

---

*Byte swap, rotate and bit reversal are widely available, in different combinations. Compress and expand are not.*

| | x86-64 | Arm (AArch64) | RISC-V |
|---|---|---|---|
| **Rotate** | Yes | Yes | [`ror`](https://docs.riscv.org/reference/isa/v20260120/unpriv/b-st-ext.html), with Zbb or Zbkb |
| **Byte swap** | `BSWAP`, `MOVBE` | `REV`, also per half-word | `rev8`, with Zbb or Zbkb |
| **Bit reversal** | None for a word. GFNI for vectors of bytes | `RBIT`, [1 cycle on Neoverse V2](https://documentation-service.arm.com/static/668bc0a369e89f01e39c4668?token=) | `brev8` (inside bytes, Zbkb), then `rev8` |
| **Compress, expand** | `PEXT`, `PDEP`. [3 cycles](https://uops.info/html-instr/PEXT_R32_R32_M32.html) on Intel, 3 on Zen 3 and later. Zen 5 starts three per cycle | `BEXT`, `BDEP`, vector registers only, in an optional part of SVE2. 6 cycles, one every 2 cycles on Neoverse V2 | Proposed (Zbe), [never ratified](https://gist.github.com/Validark/9455d410ccc8e4bfd1c1c5c4fa38f934) |
| **Sheep and goats** | Two `PEXT` | `BGRP`, in the same SVE2 option | – |
| **Shuffle by table** | `PSHUFB` and wider | `TBL` | `xperm4`, `xperm8` (Zbkx) for nibbles and bytes in a register |

IBM's Power10 and z17 [have compress and expand too](https://gist.github.com/Validark/9455d410ccc8e4bfd1c1c5c4fa38f934).

On plain RISC-V without these extensions, even a rotate takes three instructions, and Clang 18 needs 32 for a 32-bit bit reversal. With Zbkb it takes three (own test).

---

## ***What Compilers Do***

---

*Both compilers walk back from a result and ask of each piece: where did you come from? If the answers form a known pattern, the whole tree is replaced.*

### Tracking Where Each Bit Came From

---

*This is the list of sources $p(i)$ from above, computed by a small [[Dataflow Analysis|analysis]] over the expression.*

Start at an OR that might be the end of such a pattern, and work backward:

| Operation | Effect on the list |
|---|---|
| `x << k` | $p'(i) = p(i-k)$, and the lowest $k$ entries become "zero" |
| `x & mask` | Entries where the mask is 0 become "zero" |
| `a \| b` | Merge. For each position, one side must be "zero" or both must agree |
| rotate, `bswap`, `bitreverse` | Reorder the list |
| Anything else | This is the source. All bits must come from the *same* source |

Then compare the finished list with the pattern for `bswap` or `bitreverse`.

- **[GCC](https://gnu.googlesource.com/gcc/+/refs/heads/master/gcc/gimple-ssa-store-merging.cc)** keeps one marker per *byte* in what it calls a symbolic number: 0 for zero, FF for unknown, otherwise the index of the source byte. It can also start from separate byte loads and see that they form one big-endian read. The search depth is limited by the number of bytes.
- **LLVM** keeps one entry per *bit*, so the same walk finds bit reversal. It gives up beyond a fixed depth ([48 steps](https://reviews.llvm.org/D90170) as of 2021).
- **Leftover zeros are mostly fine.** If some bits are missing, [LLVM emits the swap and a mask](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20200928/837228.html). It swaps only an even number of bytes, though. That is probably why it missed one case below, where the top byte is dropped and three bytes remain. With a middle or the lowest byte dropped, it found the swap.

**Compile time was the brake.** Byte swaps are common in real code and bit reversals are rare, so LLVM long looked for the latter only [late in the pipeline](https://reviews.llvm.org/D90170). It moved into the main simplifier in May 2021. Even then a reviewer noted that this matcher is among the costlier parts of that pass.

**Rotates** are found separately. LLVM turns `(x << 7) | (x >> 25)` into a *funnel shift*, an operation of its own in the IR. The matcher above [can look through those](https://reviews.llvm.org/D88292).

### Where They Give Up

---

*I wrote each operation in several styles and looked at the output. Spelling matters more than you might expect.*

| How it is written | GCC 13 | Clang 18 |
|---|---|---|
| **Byte swap, 32 bits:** four masked shifts, with OR or with + | ✓ | ✓ |
| … two swap steps (`0x00ff00ff`, then rotate by 16) | ✓ | ✓ |
| … through a union, or four byte loads | ✓ | ✓ |
| … a loop over the 4 bytes | ✗ | ✓ |
| … with delta swaps (XOR style) | ✗ | ✗ |
| … top byte of the result left out | ✓ | ✗ |
| … only inside each half-word | ✗ | ✓ |
| **Rotate** by a constant or variable, with OR or + | ✓ | ✓ |
| **Bit reversal, 32 bits:** five masked swap steps | ✗ | ✓ |
| … bit loop, 8 or 16 rounds | ✗ | ✓ |
| … bit loop, 32 rounds | ✗ | ✗ (✓ if told to unroll fully) |
| … 8 bits with the multiply trick, or a 16-entry table | ✗ | ✗ |
| **Swap neighboring bits twice** (does nothing) | ✗ | ✓ removed |
| … the same with delta swaps | ✗ | ✗ |
| **Gather four nibbles** with masks and shifts, `PEXT` available | ✗ | ✗ |

*x86-64, `-O2`. For the 16-bit loop only Clang was tested. ✓ means the compiler found the short form.*

Three reasons explain most of the ✗:

1. **XOR breaks the bookkeeping.** In a delta swap, the middle value `(x >> d) ^ x` mixes two source bits in one position. The list has room for one source per bit, so the walk stops. The mixture cancels in the end, but seeing that needs [[XOR and Algebraic Reasoning in Solvers|linear algebra over GF(2)]], with a set of sources per bit. (My reading of the design. The tests fit it.)
2. **Loops must be gone first.** The matcher sees straight-line code. A loop counts only after it is [[Loop Optimizations|unrolled]], and the unroller stops at a size limit.
3. **Only named targets.** The analysis knows the full list, and then throws it away if it isn't a byte swap or a reversal. There is no "general bit permutation" operation to produce.

**Practical rule:** write the masked-shift form with OR, not the clever form. Or use the built-ins.

### One Back End That Goes Further

---

*LLVM's PowerPC back end does handle arbitrary bit selections, by the method of groups.*

PowerPC has `rlwimi`: rotate a word, then insert a run of its bits into another register. Hal Finkel's [2014 commit](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20141215/248964.html) made that systematic:

1. Trace every result bit back to its source, through rotates, shifts, ANDs and ORs.
2. For each bit, compute the rotate amount it needs.
3. Join neighboring bits with the same source and amount into groups.
4. Start with the most useful rotated value and insert the remaining groups, one instruction each.

A byte swap comes out as three instructions. No pattern for byte swaps is needed; it falls out of the general method. The nibble gathering from the table takes four with Clang 18. The recognition is all there. What x86 and Arm lack is a cheap "rotate and insert" that would make the same plan pay as often (Arm has a relative, `BFXIL`).

### Slow PEXT: When the Instruction Is a Trap

---

*A CPU can support an instruction and still be bad at it. Feature flags only tell you the first part.*

AMD's Zen, Zen+ and Zen 2 run `PEXT` and `PDEP` as microcode. uops.info measures [about 40 cycles per instruction](https://uops.info/html-instr/PEXT_R32_R32_M32.html) and 70 micro-operations on Zen 2, against one operation on Zen 3. The time also depends on the mask, with [18 to about 300 cycles](https://arxiv.org/html/2403.06898v4) reported.

- **Java found out late.** Since JDK 19, `Long.compress` uses `PEXT` on every CPU that has it. On a Ryzen 7 2700 that was [slower than the plain Java code](https://bugs.openjdk.org/browse/JDK-8373613), 49 against 29 nanoseconds. A fix that checks for *fast* support went to review in February 2026. The report was still unresolved in the copy I could read, which carries no date.
- **LLVM** gave its Zen 1 and Zen 2 models [realistic costs](https://phoronix.com/news/LLVM-Improve-AMD-PDEP-PEXT) in August 2026.
- **With secret masks** a running time that depends on the mask is also a leak. See [[Constant-Time Code Generation#The Hardware Half - DIT, DOIT and Zkt|what CPUs promise]] about timing.

The cost has to come from [[CPU Microbenchmarking and Instruction Tables|measurements]], not from the feature list.

---

## ***Where It Is Now***

---

*As of December 26, 2026. This was the year in which bit permutations got proper names in compilers and languages.*

| Who | State |
|---|---|
| **LLVM IR** | [`llvm.pext` and `llvm.pdep`](https://discourse.llvm.org/t/llvm-weekly-651-june-22nd-2026/91126) since June 2026, for all targets. Clang's x86 intrinsics [now go through them](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260907/332363.html) (September) |
| **LLVM, still open** | A [faster fallback](https://github.com/llvm/llvm-project/pull/227292) for CPUs without the instructions (opened September 29, last updated December 20): its author reports 11.3 → 6.1 ns for compress on Zen 5 with the native instruction left unused. Support in the newer instruction selector, needed by [SPIR-V](https://github.com/llvm/llvm-project/pull/255243) (opened December 22). Obvious cleanups such as [masking twice with the same mask](https://github.com/llvm/llvm-project/issues/204945) (open in a copy from September 27) |
| **Clang** | A bug opened in November: the generic `__builtin_bswapg` and `__builtin_bitreverseg` [evaluate their argument twice](https://github.com/llvm/llvm-project/issues/241262), so `x++` counts double. A fix is proposed |
| **GCC 17** (in development) | [`__builtin_bitreverse8/16/32/64`](https://gcc.gnu.org/pipermail/gcc-cvs/2026-May/453959.html) since May 15. Without a suitable instruction it becomes a byte swap and three swap steps |
| **GCC, proposed** | A [six-patch series](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg419161.html) of September 22 changes the byte-swap pass to track bits, adds rotated and masked variants, and recognizes bit reversal. Richard Biener [queued it for review](https://gcc.gnu.org/pipermail/gcc-patches/2026-October/733162.html). The author [asked again](https://gcc.gnu.org/pipermail/gcc-patches/2026-October/736861.html) on October 29. I found no sign that it has landed |
| **C++** | [P3104R6](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3104r6.html) (June 2026): `bit_reverse`, `bit_repeat`, `bit_compress`, `bit_expand`. Aimed at C++29, with the library wording group |
| **Rust** | `extract_bits` and `deposit_bits`, [experimental](https://github.com/rust-lang/rust/issues/149069), waiting for a compiler with the new LLVM operations (copy from November 1) |
| **Go** | [Declined](https://golang.org/issue/45455) a public version in 2021, as too tied to x86 |
| **Linux** | A [series of April 2026](https://ratatoskr.run/bpf/2026/04/3539489/t) reworks the kernel's bit reversal and adds a RISC-V version with `rev8` and `brev8` |

**On x86 with GFNI**, Clang already uses the bit-matrix instruction for reversing bytes in vectors, and [since a 2024 patch](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240415/1342549.html) for shifting and rotating bytes by constants. In my test, a loop applying some *other* fixed permutation to each byte still became 42 instructions with Clang 18, where one bit-matrix instruction per register would do.

---

## ***Trade-offs & Open Problems***

---

*First ask whether it is one of the easy cases. Then ask how many words you have and which CPUs you must support.*

| Situation | Use | Watch out for |
|---|---|---|
| Byte swap, rotate | Plain masked shifts, or the built-in | XOR-style code isn't recognized |
| Bit reversal | The built-in (Clang; GCC from 17) | GCC 13 keeps the code as written. I didn't test 14 to 16 |
| Gather or scatter, mask known when compiling | `PEXT`, or halving steps | Old AMD chips |
| Gather or scatter, mask known at run time but reused | Prepare the six move masks once | |
| Arbitrary permutation, one word now and then | Byte tables | 16 KB of cache, and leaks for secrets |
| Arbitrary permutation, long arrays | Delta swaps in vectors, or `VPSHUFBITQMB` | |
| Many bits per element, many elements | Bit-slicing: transpose once, then moving bits is just renaming registers | The transposes themselves |

**Open problems**

- **A compiler that takes a permutation and picks the method.** All the pieces exist: the analysis in PowerPC's back end, the networks, the cost tables. LLVM's compress and expand operations cover masks, but no operation says "this is a permutation".
- **Constant masks.** LLVM replaces `PEXT` by a shift and an AND [when the mask is one solid run of ones](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20200914/832208.html). For two or more runs, the 2020 commit left the cost question for later. Clang 18 still emits `PEXT` for them even when told to compile for Zen 2 (own test).
- **Shortest programs.** Even counting only delta swaps, I know of no method that finds the minimum for 64 bits. With real instruction sets the search space is larger still. [[Exact Logic Synthesis]] and [[E-Graphs and Equality Saturation]] would be natural tools. I found no one using them for this.

---

## ***Resources***

---

*Start with Neumann's page for the methods, then the P3104 proposal for why it matters, then the compiler sources.*

**Methods**

- Jasper Neumann, [Bit permutations](https://programming.sirrida.de/bit_perm.html): the most complete practical treatment, with a code generator.
- Lee, Shi, Yang, [Efficient Permutation Instructions for Fast Software Cryptography](https://www.princeton.edu/~rblee/ELE572Papers/EfficientPermutations_LeeShiYang.pdf), IEEE Micro 2001.
- Hilewitz and Lee, [Performing Advanced Bit Manipulations Efficiently in General-Purpose Processors](https://www.lirmm.fr/arith18/papers/hilewitz-PerformingBitManipulations.pdf), ARITH 2007.
- [The Beneš network](https://homepages.inf.ed.ac.uk/rni/comp-arch/Networks/benes.html), University of Edinburgh.
- Knuth, *The Art of Computer Programming* 4A, section 7.1.3, and Warren, *Hacker's Delight*, chapter 7: the standard books on this. I haven't read them for this note.
- [zp7](https://github.com/zwegner/zp7): compress and expand without the instructions.
- [Permuting bits with GF2P8AFFINEQB](http://bitmath.blogspot.com/2023/09/permuting-bits-with-gf2p8affineqb.html) and [(Not) transposing a 16x16 bitmatrix](http://bitmath.blogspot.com/2023/04/not-transposing-16x16-bitmatrix.html).
- [BitPermutations.jl](https://docs.juliahub.com/General/BitPermutations/stable/): one library with three back ends.

**Hardware**

- [uops.info on PEXT](https://uops.info/html-instr/PEXT_R32_R32_M32.html), [Neoverse V2 optimization guide](https://documentation-service.arm.com/static/668bc0a369e89f01e39c4668?token=), [RISC-V bit manipulation](https://docs.riscv.org/reference/isa/v20260120/unpriv/b-st-ext.html), and a [list of which CPUs have compress and expand](https://gist.github.com/Validark/9455d410ccc8e4bfd1c1c5c4fa38f934).
- [`VPSHUFBITQMB`](https://www.felixcloutier.com/x86/vpshufbitqmb), [`VPMULTISHIFTQB` and `VPERMB`](https://en.wikichip.org/wiki/x86/avx512_vbmi).
- [SFVInt](https://arxiv.org/html/2403.06898v4), DaMoN 2024: varint decoding, with numbers for old and new AMD chips.

**Compilers**

- GCC: [the byte-swap pass](https://gnu.googlesource.com/gcc/+/refs/heads/master/gcc/gimple-ssa-store-merging.cc), [its first version](https://gcc.gnu.org/legacy-ml/gcc-patches/2009-06/msg00973.html), [the built-in](https://gcc.gnu.org/pipermail/gcc-cvs/2026-May/453959.html) and [a better expansion](https://gcc.gnu.org/pipermail/gcc-patches/2026-August/726901.html), [the proposed bit-level pass](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg419161.html).
- LLVM: [bit-level matching](https://reviews.llvm.org/D15118?id=41523), [bit reversal in the main simplifier](https://reviews.llvm.org/D90170), [PowerPC's bit permutation selector](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20141215/248964.html), [the faster compress and expand fallback](https://github.com/llvm/llvm-project/pull/227292) (open).

**Languages**

- [P3104R6](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3104r6.html) (C++), [tracking issue](https://github.com/rust-lang/rust/issues/149069) (Rust), [JDK-8373613](https://bugs.openjdk.org/browse/JDK-8373613) (Java), [issue 45455](https://golang.org/issue/45455) (Go).

---

## ***Related Notes***

---

*Read the CRC note next: the same bit matrices, with XOR allowed.*

- [[CRC and GF(2) Code Generation]]: linear functions in general, carry-less multiply, and the 8x8 matrix instruction.
- [[SIMD Text Search]]: byte shuffles as lookup tables.
- [[Instruction Selection]]: how tree patterns become instructions.
- [[Classic Optimizations]]: the peephole rewrites this belongs to.
- [[Loop Optimizations]] and [[Loop Idiom Recognition]] (planned): getting rid of the loop first.
- [[Vectorization]]: why delta swaps do well on arrays.
- [[Dataflow Analysis]]: tracking facts per bit.
- [[Constant-Time Code Generation]]: tables, slow `PEXT` and secrets.
- [[Microarchitectural Performance Models]] and [[CPU Microbenchmarking and Instruction Tables]]: where instruction costs come from.
- [[Superoptimization]], [[Program Synthesis]] and [[Exact Logic Synthesis]]: searching for short programs and their constants.
- [[CDCL SAT Solving]] and [[Bit-Vector Solving and Bit-Blasting]]: the solvers behind that. For them, a fixed permutation costs nothing: it only renames variables.
- [[XOR and Algebraic Reasoning in Solvers]]: what would be needed to see through delta swaps.
- [[Division by Constants and Strength Reduction]]: the other place where one odd-looking constant replaces a slow operation.
- [[Mixed Boolean-Arithmetic Simplification]] (planned): when additions join in.
- [[Multiword Arithmetic and Montgomery Multiplication]]: carry chains and wide products, the arithmetic side of low-level crypto code.
