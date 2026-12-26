---
tags:
  - gpu-programming
  - cuda
  - atomics
  - scatter-add
  - ptx
  - half-precision
  - hopper
aliases:
  - Vector Atomics
  - Vectorized Atomics
  - Packed Atomics
  - float4 atomicAdd
status: complete
sources:
  - https://docs.nvidia.com/cuda/parallel-thread-execution/index.html
  - https://docs.nvidia.com/cuda/archive/12.1.1/parallel-thread-execution/index.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html
  - https://forums.developer.nvidia.com/t/whats-the-point-of-having-float2-support-for-atomicadd/284005
  - https://forums.developer.nvidia.com/t/atomicadd-with-float2-no-api-support-workarounds/25105
  - https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260504/301225.html
  - https://forums.developer.nvidia.com/t/can-float4-be-used-for-atomicadd-efficiently/215692
  - https://forums.developer.nvidia.com/t/does-cuda-support-vectorized-instruction-for-and-atomicadd/287186
  - https://forums.developer.nvidia.com/t/half2-atomics-generate-unused-code/301822
  - https://github.com/ma-gilles/recovar/pull/192
  - https://github.com/pytorch/pytorch/pull/206583
  - https://github.com/Jittor/jittor/pull/18876
  - https://github.com/openxla/xla/pull/54652
  - https://github.com/llvm/llvm-project/pull/233742
  - https://discourse.llvm.org/t/rfc-add-elementwise-modifier-to-atomicrmw/90134
  - https://reviews.llvm.org/D151362
  - https://clang.llvm.org/doxygen/____clang__cuda__intrinsics_8h_source.html
  - https://github.com/JuliaGPU/CUDA.jl/issues/3656
  - https://finufft.readthedocs.io/en/latest/changelog.html
  - https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3111r6.html
  - https://arxiv.org/pdf/2111.00699
  - https://arxiv.org/pdf/2609.21681
  - https://fun3d.larc.nasa.gov/papers/SC21_AMD.pdf
  - https://old.chipsandcheese.com/?p=37649
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What One Instruction Can Add|What One Instruction Can Add]]
    - [[#Atomic per Number, Not per Vector|Atomic per Number, Not per Vector]]
    - [[#Alignment and Where It Works|Alignment and Where It Works]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Reaching It from CUDA C++|Reaching It from CUDA C++]]
    - [[#Adding a 3x3 Block|Adding a 3x3 Block]]
    - [[#Two Traps in the Spare Lane|Two Traps in the Spare Lane]]
    - [[#What It Could Save|What It Could Save]]
    - [[#What Has Been Measured|What Has Been Measured]]
    - [[#A Clang Wrapper That Can Vanish|A Clang Wrapper That Can Vanish]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Since Hopper, one atomic instruction can add up to 16 bytes of floats to global memory: two or four FP32 values, or up to eight half-precision ones. Each number is still atomic on its own. That is all a scatter-add needs, and it cuts the number of atomics by 2 to 8 times.*

- **It is in plain CUDA.** `atomicAdd` takes `float2*` and `float4*` on compute capability 9.0 and later, for global memory only ([CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html)). `__half2` pairs work on older GPUs too.
- **The compiler won't do it for you.** Two scalar `atomicAdd` calls on neighbouring floats stay two instructions ([forum disassembly](https://forums.developer.nvidia.com/t/whats-the-point-of-having-float2-support-for-atomicadd/284005)). You have to ask.
- **Layout decides whether you can.** The numbers must sit next to each other and be aligned to the full vector size. Separate x, y and z arrays rule it out.
- **A $3 \times 3$ block goes from nine atomics to three** if you pad it to three `float4` rows, or shift the writes to 16-byte boundaries.
- **Measured gains are real but smaller than the instruction count suggests.** One H100 code took 9.9% off the loop around its scatter by pairing complex numbers ([recovar PR 192](https://github.com/ma-gilles/recovar/pull/192)). Paired half-precision row scatters gain 2.4 times on average in a PyTorch proposal ([PR 206583](https://github.com/pytorch/pytorch/pull/206583)). No published test of `float4` was found.
- **Watch out with Clang.** Its header version of this function can be deleted by the optimizer when you ignore the return value. This note reproduced it ([[#A Clang Wrapper That Can Vanish|below]]).

## ***The Problem***
---
*Many kernels add small groups of numbers to random places: a force, a complex value, a matrix block, a row of gradients. With scalar atomics, each number in the group pays for its own trip to memory.*

| Kernel | What one contribution adds | Scalar atomics |
|---|---|---|
| Contact or finite-element matrix | A $3 \times 3$ block | 9 |
| Force or gradient per vertex | 3 floats | 3 |
| Fourier gridding, back-projection | 1 complex number | 2 |
| Embedding gradient | A row of 1,000 or more halves | One per element |

These adds must be atomic because two threads can hit the same target ([[CUDA Memory Model and Atomics]]). They are often the busiest traffic in the kernel. In one finite-element code on AMD GPUs, atomics were 87% to 90% of all requests to the L2 cache ([low-order FEM study](https://arxiv.org/pdf/2609.21681)). In a NASA flow solver, one prism cell's Jacobian needs 612 atomic adds ([FUN3D paper](https://fun3d.larc.nasa.gov/papers/SC21_AMD.pdf)).

There are well-known ways to avoid atomics: coloring, sorting, and summing locally first ([[Deterministic Scatter-Adds by Conflict-Free Scheduling]]). This note is about the case where you keep them and want each one to carry more.

## ***Foundations***
---
*Three rules cover the whole feature: which types one instruction can carry, what stays atomic, and where the data has to live.*

### What One Instruction Can Add

PTX has two instructions for this. `atom` returns the old value. `red` ("reduction") returns nothing, which suits a scatter. Both take the same vector shapes ([PTX ISA 9.5, sections 9.7.15.5 and 9.7.15.6](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html)):

| Element | Vector sizes | Bytes | Operations | Needs |
|---|---|---|---|---|
| `.f32` | `.v2`, `.v4` | 8, 16 | add | `sm_90` |
| `.f16`, `.bf16` | `.v2`, `.v4`, `.v8` | 4 to 16 | add, min, max | `sm_90` |
| `.f16x2`, `.bf16x2` (a pair in one register) | `.v2`, `.v4` | 8, 16 | add, min, max | `sm_90` |
| `.f16x2`, no vector | one pair | 4 | add | `sm_60` |
| `.bf16x2`, no vector | one pair | 4 | add | `sm_90` |

What is missing matters too. There is no vector form for FP64 or integers, and FP32 has add only.

> **A disagreement between two NVIDIA documents.** The Programming Guide offers `atomicAdd` on `__nv_bfloat162` from compute capability 8.0. The PTX table says the native instruction needs `sm_90`. Both can be true if the 8.x version is built from compare-and-swap. That is this note's reading, not a statement from NVIDIA.

### Atomic per Number, Not per Vector

The spec is blunt: "the atomicity is guaranteed separately for each of the individual scalar elements; the entire `red` is not guaranteed to be atomic as a single access". The memory model treats a vector operation as a set of scalar ones "executed in an unspecified order" (section 8.2.4).

What that means in practice:

- **Sums are safe.** Addition only needs each number's update to be whole. No contribution is lost.
- **Reading early is not safe.** Another thread can see the new x with the old y. Wait until the kernel ends, or use a barrier.
- **Anything that ties the lanes together is not safe.** An example is storing a minimum and its owner's index side by side. For that you need one 128-bit compare-and-swap or exchange, which `atomicCAS` and `atomicExch` offer from compute capability 9.0 ([Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html)).
- **Run-to-run differences stay.** The order of arrival still varies, so the last bits do too ([[Reproducible Floating-Point Summation]]).

### Alignment and Where It Works

- **Aligned to the access size.** A `float4` add needs a 16-byte boundary and a `float2` add needs 8. If you get it wrong, the behavior is undefined. PTX says the hardware may silently drop the low address bits, which would add your numbers to the wrong place.
- **Global memory only.** The vector forms do not exist for shared memory. A block-local accumulator still takes scalar adds.
- **Tiny values are flushed.** FP32 atomic adds on global memory turn subnormal numbers (below about $1.2 \times 10^{-38}$) into zero. PTX 9.4 added a `.noftz` form that keeps them, on `sm_90` and later. The half-precision forms always keep them.

## ***How We Got Here***
---
*People asked for this on NVIDIA's forum in 2011. Half-precision pairs came first, because two halves fit one 32-bit slot. Wide FP32 vectors arrived with Hopper.*

- **2011.** A developer asks how to `atomicAdd` a `float2`. The answer is two calls ([thread](https://forums.developer.nvidia.com/t/atomicadd-with-float2-no-api-support-workarounds/25105)).
- **PTX 6.2 (`sm_60`).** `red.add.noftz.f16x2` adds two halves at once. PTX 6.3 clarified that each half is atomic separately.
- **May 2022.** NVIDIA's Robert Crovella still answers no for `float4`: "Atomics can work on up to a 64-bit (properly-aligned) quantity at a time" ([thread](https://forums.developer.nvidia.com/t/can-float4-be-used-for-atomicadd-efficiently/215692)).
- **PTX 8.1 (CUDA 12.1).** "Extends atom and red instructions to support vector types" ([PTX ISA 8.1](https://docs.nvidia.com/cuda/archive/12.1.1/parallel-thread-execution/index.html)). Clang added `float2` and `float4` wrappers in May 2023 ([D151362](https://reviews.llvm.org/D151362)).
- **March 2024.** Crovella's answer is now yes, on compute capability 9.x ([thread](https://forums.developer.nvidia.com/t/does-cuda-support-vectorized-instruction-for-and-atomicadd/287186)).
- **September 2024.** cuFINUFFT 2.3.0 ships "SM90 float2 vector atomicAdd where supported" for spreading complex values ([changelog](https://finufft.readthedocs.io/en/latest/changelog.html)).
- **2026.** Compilers catch up. See [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*Pick the widest form your data layout allows, keep the spare lanes harmless, and expect the gain to depend on what was slowing the kernel down.*

### Reaching It from CUDA C++

| You want | Write | Works from |
|---|---|---|
| 2 or 4 FP32 | `atomicAdd(float2*, float2)`, `atomicAdd(float4*, float4)` | 9.0, global memory |
| 2 FP16 | `atomicAdd(__half2*, __half2)` | `sm_60` in PTX |
| 2 BF16 | `atomicAdd(__nv_bfloat162*, __nv_bfloat162)` | 8.0 |
| 4 or 8 halves, vector min or max | Inline PTX | 9.0, global memory |
| A chosen memory order or scope, on a vector | Inline PTX | 9.0, global memory |

The newer `__nv_atomic_fetch_add` builtins list only scalar types.

If you ignore the return value, `nvcc` picks `red`. The forum post shows the machine code: `REDG.E.ADD.F32x2.FTZ.RN.STRONG.GPU` for the pair, against two `REDG.E.ADD.F32` for separate calls ([thread](https://forums.developer.nvidia.com/t/whats-the-point-of-having-float2-support-for-atomicadd/284005)).

For the wider half-precision form you write the PTX yourself:

```cuda
// p must be 16-byte aligned and point to global memory
__device__ inline void redAdd8(__half2* p, unsigned a, unsigned b, unsigned c, unsigned d) {
  asm volatile("red.relaxed.gpu.global.add.noftz.v4.f16x2 [%0], {%1, %2, %3, %4};"
               :: "l"(p), "r"(a), "r"(b), "r"(c), "r"(d) : "memory");
}
```

- **`a` to `d`** each hold two halves as raw bits, so one call adds eight numbers.
- **`.relaxed.gpu`** is the same order and scope as `atomicAdd`.
- **`volatile` and `"memory"`** stop the compiler from deleting or moving it.
- The qualifier order follows the PTX syntax table. This note did not run it through NVIDIA's assembler.

### Adding a 3x3 Block

Nine floats do not fit a power of two, so there are two ways to use wide adds.

**Pad the block.** Store three rows of four floats:

```cuda
struct alignas(16) Block4 { float4 row[3]; };      // 48 bytes, 9 useful floats

__device__ void addBlock(Block4* H, unsigned slot, const float b[9]) {
  for (int r = 0; r < 3; ++r)
    atomicAdd(&H[slot].row[r],
              make_float4(b[3*r], b[3*r + 1], b[3*r + 2], -0.0f));   // spare lane
}
```

- **Three atomics instead of nine**, always aligned.
- **48 bytes instead of 36**, a third more memory for the values.
- **The fourth lane** adds $-0.0$, for a reason explained below.

**Or keep 36 bytes and shift.** Block $k$ starts at float $9k$, which can fall anywhere inside a 16-byte group. Round the start down to a multiple of four floats and write three `float4`s from there. Nine numbers plus at most three of lead-in always fit in twelve. The extra lanes land on the neighbouring blocks, so they must add $-0.0$.

How many instructions each layout needs, averaged over all block positions (this note's count):

| Data | Scalar | Only its own floats | Shifted, with spare lanes |
|---|---|---|---|
| $3 \times 3$, packed | 9 | 3.5 | 3 |
| $3 \times 3$, padded to 12 | 9 | 3 | 3 |
| Symmetric $3 \times 3$ (6 floats) | 6 | 2 | 2 |
| 3-vector, packed | 3 | 2 | 1.5 |
| 3-vector, padded to 4 | 3 | 1 | 1 |
| Complex number | 2 | 1 | 1 |

"Only its own floats" mixes `float4`, `float2` and scalar adds, and the mix depends on the block's position. Lanes of a warp would need different sequences and diverge ([[Warp Divergence and Warp-Level Primitives]]). The shifted version runs the same three instructions in every lane.

This note checked the shifted scheme on a CPU: 20,000 random blocks into 1,000 slots gave the same bits as nine separate adds.

### Two Traps in the Spare Lane

1. **Add $-0.0$, not $0.0$.** In IEEE arithmetic $x + (-0.0) = x$ for every number, but $-0.0 + 0.0 = +0.0$. The second one flips a sign bit in a neighbour that you never meant to touch. It rarely matters, but it breaks bitwise comparisons.
2. **Never keep an integer there.** It is tempting to store the block's column index in the fourth float. Read as a float, any integer from 1 to 8,388,607 is subnormal. The global FP32 add flushes subnormals to zero, so *adding nothing* erases the index. This note checked the arithmetic with the flush emulated on a CPU: 12,345 became 0. The `.noftz` form avoids it.

### What It Could Save

There are three separate costs. Vector atomics help the first two for certain. The third is unknown.

| Cost | Scattered $3 \times 3$ blocks | Wide rows |
|---|---|---|
| Instructions per warp | 9 → 3 | 4x fewer with `float4` |
| Requests to L2 (one per 32-byte sector touched) | About 288 → 96 per warp | About the same, since neighbouring threads already fill sectors |
| Adder work in L2 | 9 → 12 lanes, spare ones included | Unchanged |

The request counts are this note's model: 32 threads hitting random slots among 100,000 ([[Memory Coalescing]] explains sectors).

The last row is why padding could even hurt. B200 sustains just under 512 scalar atomic adds per clock across the chip ([Chips and Cheese](https://old.chipsandcheese.com/?p=37649)). NVIDIA does not publish how a `float4` add counts against that limit, so take both extremes:

$$
\frac{512}{9} \approx 57 \qquad \frac{512}{3} \approx 171 \qquad \frac{512}{12} \approx 43
$$

*In words: scalar adds allow 57 blocks per clock. If a vector counts as one operation, the ceiling triples to 171. If every lane counts, padding lowers it to 43.*

So the range is 0.75 to 3 times, and only a test on your GPU can narrow it. The H100 result below suggests that pairs do not count as two, at least in that kernel.

### What Has Been Measured

**Pairs of FP32, H100.** recovar rebuilds 3D structures from electron-microscope images. Its scatter was limited by L2 atomics: L2 throughput at 87% to 90%, memory at 4% to 6%. The change was one `float2` add in place of two scalar adds ([PR 192, October 2026](https://github.com/ma-gilles/recovar/pull/192)).

| What was timed | Before | After | Saved |
|---|---|---|---|
| Processing loop, warm | 53.84 s | 48.53 s | 9.9% |
| Same loop, cold | 89.60 s | 83.05 s | 7.3% |
| A whole refinement step | 847 s | 825 s | 2.6% |

If pairing halved the scatter time, the scatter was about 20% of that warm loop. If the scatter was a larger share, pairing did less than halve it. The PR does not time the kernel alone.

**Pairs of halves.** These come from the authors' own pull requests:

| Source | GPU | Case | Speedup |
|---|---|---|---|
| [PyTorch PR 206583](https://github.com/pytorch/pytorch/pull/206583) (open) | H200 | 156 `index_add` cases on the new path, geometric mean | 2.39x |
| Same | H200 | BF16, 8,192 rows of 4,096 | 4.20x |
| Same | H200 | BF16, all updates into 8 rows | 79.6x |
| [Jittor PR 18876](https://github.com/Jittor/jittor/pull/18876) (merged December 26, 2026) | RTX 4090 | FP16, 1,024 rows of 4,096 | 4.05x |
| Same | RTX 4090 | BF16, same shape | 1.77x |
| Same | RTX 4090 | Whole BERT or Qwen3 training step | 1.00x, 0.99x |
| [XLA PR 54652](https://github.com/openxla/xla/pull/54652) (approved) | AMD | BF16 embedding gradient, 128,256 × 4,096 | 2.0x |

How to read this:

- **A pair cannot give more than 2 times by itself.** Larger numbers mean the old path was also slow for other reasons. Both the PyTorch and Jittor changes also rewrote the loop, the loads or the reduction around the atomic.
- **The AMD result is the cleanest.** It changes only the pairing, and it lands at 1.98 to 2.06 times on synthetic scatters.
- **BF16 gains less than FP16 on the RTX 4090.** That fits the PTX table, where native BF16 atomics start one generation later. The PR does not give a reason.
- **Whole programs barely move** unless scatters dominate them.

### A Clang Wrapper That Can Vanish

Clang ships its own `atomicAdd(float2*)` and `atomicAdd(float4*)`. They are inline assembly with outputs, but without the word `volatile`:

```cuda
__asm__("atom.add.v4.f32 {%0, %1, %2, %3}, [%4], {%5, %6, %7, %8};" ...);
```

A compiler may delete such a statement when nobody uses its outputs. A scatter never does. This note copied the wrapper into a small file and compiled it with Clang 18.1.3 for `sm_90` at `-O2`:

- **Return value used:** the atomic is there.
- **Return value ignored:** the function body is a single `ret`. The add is gone, with no warning.

The development version's header (24.0.0git) still has the same text ([Clang docs](https://clang.llvm.org/doxygen/____clang__cuda__intrinsics_8h_source.html)). Until it changes, use your own wrapper there:

```cuda
__device__ inline void redAdd4(float4* p, float4 v) {
  asm volatile("red.relaxed.gpu.global.add.v4.f32 [%0], {%1, %2, %3, %4};"
               :: "l"(p), "f"(v.x), "f"(v.y), "f"(v.z), "f"(v.w) : "memory");
}
```

With `volatile`, the same test keeps the instruction. This concerns Clang only. `nvcc` has its own implementation, and the forum disassembly above shows it keeping the add.

## ***Where It Is Now***
---
*As of December 2026 the hardware feature is more than three years old and settled. The movement is in compilers learning to use it without hand-written code.*

- **Spec.** PTX ISA 9.5 is current. The vector shapes are the same as in the table above. The latest change here was FP32 `.noftz` in 9.4.
- **XLA (JAX, TensorFlow)** already turns neighbouring FP32 atomics into vector ones on Hopper and later, in a pass called `VectorizeAtomicRMW`. A reviewer mentions it in the AMD pull request ([PR 54652](https://github.com/openxla/xla/pull/54652)).
- **LLVM** could not express per-element atomicity. A March 2026 proposal added `atomicrmw elementwise` ([RFC](https://discourse.llvm.org/t/rfc-add-elementwise-modifier-to-atomicrmw/90134)), and the [language change](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260504/301225.html) landed in May. Turning it into native `atom` vectors on NVIDIA GPUs is still an open pull request from October ([PR 233742](https://github.com/llvm/llvm-project/pull/233742)).
- **A setback to know about.** LLVM's development branch changed a default in October 2026. A plain FP32 global atomic add becomes a compare-and-swap loop unless the front end says that flushing is fine. A Julia kernel with 111 such adds ran 21% slower ([CUDA.jl issue 3656](https://github.com/JuliaGPU/CUDA.jl/issues/3656)). Clang, MLIR and XLA already set the flag.
- **PyTorch.** Paired adds for half-precision `index_add` are proposed, not merged.
- **Standard C++.** A proposal for C++26 adds atomic adds that return nothing, like `red`. Its authors report about 1.2 times on an H100 histogram just from not fetching the old value ([P3111R6](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3111r6.html)). It covers scalars only.

## ***Trade-offs & Open Problems***
---
*Vector atomics are the cheapest improvement to a scatter that must stay a scatter. If you can remove the atomics, do that first.*

```mermaid
flowchart TD
    A["Scatter-add into<br/>global memory"] --> B{"Many threads hit<br/>the same target?"}
    B -- yes --> C["Reduce first:<br/>warp or block sums"]
    B -- no --> D{"Pattern fixed, or same<br/>bits needed every run?"}
    D -- yes --> E["Color, or gather<br/>by target"]
    D -- no --> F{"Numbers adjacent<br/>and aligned?"}
    F -- no --> G["Change the layout<br/>if you can"]
    F -- yes --> H["Widest vector atomicAdd"]
    C --> F
    G --> H
```

| Choice | You gain | You pay |
|---|---|---|
| `float4` rows for $3 \times 3$ blocks | 3 atomics, simple code | A third more memory, idle lanes |
| Shifted writes on packed blocks | 3 atomics, no extra memory | Register shuffling; neighbours get extra traffic |
| Interleaved x, y, z | Vector atomics | Reads that want one component load all of them |
| Half-precision accumulators | 8 numbers per atomic | Small updates can round away in a large sum |
| Sum in shared memory, then flush | Far fewer global atomics | An extra step, and scalar adds inside the block |

Practical rules:

- **Profile first.** This helps when the L2 atomics are the limit, as in recovar. It does little when the search, the loads or contention are.
- **Contention needs a different fix.** A vector add still queues behind others on the same address. Combine inside the warp first ([[Group-By Aggregation Kernels on GPUs]]).
- **Shared-memory floats can disappoint.** On V100, FP32 adds in shared memory are built from a compare-and-swap loop. One simulation code ran 3 to 5 times faster after moving from shared memory to direct global atomics ([Material Point Method study](https://arxiv.org/pdf/2111.00699)).
- **Guard by architecture.** Use `#if __CUDA_ARCH__ >= 900` with a scalar fallback, as recovar does.
- **Accumulate halves in FP32** where many updates hit one row. Jittor does this to avoid BF16 overflow partway through a sum.

Open questions:

- **How a `float4` add counts in the L2.** No source read here gives the rate per vector width on any GPU. A small benchmark with 1, 2 and 4 lanes, padded and full, would settle the 0.75 to 3 range.
- **No contact or finite-element solver found using it.** The solvers in [[Contact Matrix Assembly on GPUs]] add blocks one float at a time or sort instead.
- **No vector FP64.** Double-precision assembly gets nothing from this.
- **Not confirmed.** The snippets here were not run on a GPU. The Clang result comes from reading generated PTX.

## ***Resources***
---
*Read the PTX section first. It is short and settles most questions. Then look at recovar's change, which is 19 lines.*

**Specs and docs**
- [PTX ISA 9.5](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html): 9.7.15.5 `atom`, 9.7.15.6 `red`, and 8.2.4 on vector types.
- [CUDA Programming Guide, C++ extensions](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html): the `atomicAdd` overloads and their limits.
- [P3111R6, Atomic Reduction Operations](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3111r6.html): Brito Gadeschi, Cooksey and Lustig, 2025.

**Code and measurements**
- [recovar PR 192](https://github.com/ma-gilles/recovar/pull/192): `float2` on H100, with before and after times.
- [PyTorch PR 206583](https://github.com/pytorch/pytorch/pull/206583), [Jittor PR 18876](https://github.com/Jittor/jittor/pull/18876), [XLA PR 54652](https://github.com/openxla/xla/pull/54652): paired half-precision scatters.
- [Low-order FEM study](https://arxiv.org/pdf/2609.21681) and [FUN3D on NVIDIA and AMD](https://fun3d.larc.nasa.gov/papers/SC21_AMD.pdf): how much atomics cost in assembly.
- [Material Point Method on modern GPUs](https://arxiv.org/pdf/2111.00699): shared against global float atomics.

**Compilers and forums**
- [LLVM RFC on elementwise atomics](https://discourse.llvm.org/t/rfc-add-elementwise-modifier-to-atomicrmw/90134) and [PR 233742](https://github.com/llvm/llvm-project/pull/233742).
- [CUDA.jl issue 3656](https://github.com/JuliaGPU/CUDA.jl/issues/3656): native adds turning into loops.
- [float2 atomicAdd: what is the point?](https://forums.developer.nvidia.com/t/whats-the-point-of-having-float2-support-for-atomicadd/284005): PTX and machine code side by side.
- [Half2 atomics generate unused code](https://forums.developer.nvidia.com/t/half2-atomics-generate-unused-code/301822): why a generic pointer adds dead branches, and NVIDIA's inline fix.

## ***Related Notes***
---
*Where the atomics rules come from, the kernels that scatter, and the ways to avoid scattering.*

- [[CUDA Memory Model and Atomics]] — Scopes, orders and where atomics run.
- [[Contact Matrix Assembly on GPUs]] — The $3 \times 3$ block scatter that raised this question.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Removing the atomics and fixing the order.
- [[Incremental Recoloring for Changing Scatter Patterns]] — The same, when the pattern keeps changing.
- [[Group-By Aggregation Kernels on GPUs]] — Contention and combining inside a warp.
- [[Segmented Reductions and Sorts on GPUs]] — Sorting contributions instead of scattering them.
- [[Memory Coalescing]] — How addresses become 32-byte requests.
- [[GNN Message-Passing Kernels]] — Row scatters over edges.
- [[Embedding Tables and Recommender Data Loading on GPUs]] — Rows of gradients with repeated ids.
- [[FFT on GPUs]] — The transform that complex gridding feeds.
- [[Low-Precision Formats - FP8, FP4 and MX]] — What the half formats can hold.
- [[Reproducible Floating-Point Summation]] — When the last bits must match.
- [[PTX and SASS]] — Reading `red` and `REDG` in compiled code.
- [[libNVVM and the NVVM IR]] — The compiler layer that is learning elementwise atomics.
