---
tags:
  - gpu-programming
  - cuda
  - kernels
  - memory-hierarchy
  - read-only-cache
  - ldg
  - cache-hints
  - l2-cache
  - ptx
status: complete
sources:
  - https://docs.nvidia.com/cuda/archive/9.0/kepler-tuning-guide/index.html
  - https://docs.nvidia.com/cuda/archive/13.2.2/volta-tuning-guide/index.html
  - https://docs.nvidia.com/cuda/archive/13.4.3/ampere-tuning-guide/index.html
  - https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/l2-cache-control.html
  - https://docs.nvidia.com/cuda/parallel-thread-execution/contents.html
  - https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/ld.html
  - https://nvidia.github.io/cccl/unstable/libcudacxx/extended_api/memory_access_properties/access_property.html
  - https://nvidia.github.io/cccl/unstable/libcudacxx/extended_api/memory_access_properties/annotated_ptr.html
  - https://developer.nvidia.com/blog/nvidia-ampere-architecture-in-depth
  - https://triton-lang.org/main/python-api/generated/triton.language.load.html
  - https://nvidia.github.io/numba-cuda/reference/cache_hints.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260202/1843684.html
  - https://github.com/flashinfer-ai/flashinfer/pull/5609
  - https://arxiv.org/pdf/2611.23022
  - https://arxiv.org/pdf/2608.15764
  - https://arxiv.org/html/2507.10789v2
  - https://researchr.org/publication/WangHG025
  - https://codeplay.com/portal/blogs/2023/09/11/nvidia-texture-cache-in-sycl
  - https://leimao.github.io/blog/CUDA-Constant-Memory
  - https://forums.developer.nvidia.com/t/maxwell-sm-50-instruction-ldg-e/39123
  - https://forums.developer.nvidia.com/t/how-does-cuda-global-memorys-l1-caching-work/299470
  - https://forums.developer.nvidia.com/t/what-is-the-benefit-from-ldg-or-ldg128/277460
  - https://forums.developer.nvidia.com/t/cache-operators/43318
  - https://forums.developer.nvidia.com/t/how-to-use-createpolicy-ptx-instruction-well-in-cuda-are-there-any-practical-examples-as-reference/247592
  - https://forums.developer.nvidia.com/t/l2-cache-residency-control-ptx-instruction/340814
  - https://accelerated-computing.academy/fall24/resources/errata/l1-cache/
  - https://discourse.julialang.org/t/improving-cache-behavior-with-ldg/33628
  - https://celeritas-project.github.io/celeritas/dev/dd/dce/ldg.html
  - https://max.modular.com/api/mojo/max/gpu/memory/memory/CacheEviction/
  - https://rocm.docs.amd.com/projects/rocPRIM/en/latest/thread_ops/thread_load.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Read Data That Never Changes|Three Ways to Read Data That Never Changes]]
    - [[#Coherent and Non-Coherent Loads|Coherent and Non-Coherent Loads]]
    - [[#Cache Operators and Eviction Priorities|Cache Operators and Eviction Priorities]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#const __restrict__ and __ldg|const __restrict__ and __ldg]]
    - [[#Worked Example - Per-Thread Lookup Table|Worked Example: Per-Thread Lookup Table]]
    - [[#Streaming Hints - __ldcs, __ldcg and Friends|Streaming Hints: __ldcs, __ldcg and Friends]]
    - [[#L2 Eviction Priority - Windows, Policies and Pointers|L2 Eviction Priority: Windows, Policies and Pointers]]
    - [[#Worked Example - Keeping FP4 Weights From Flushing L2|Worked Example: Keeping FP4 Weights From Flushing L2]]
    - [[#Choosing a Path|Choosing a Path]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A global load can carry a promise ("this data will not change during the kernel") and hints ("keep this", "throw this away first"). Since Volta the promise no longer buys a separate cache, but it still frees the compiler, and the hints decide what survives in L1 and L2 when a kernel streams more data than the caches hold.*

- **The read-only path.** `__ldg()` "performs a read-only L1/Tex cache load", and loads through `const __restrict__` kernel pointers "are compiled as read-only cache loads", like PTX `ld.global.nc` ([CUDA C++ Language Extensions, 13.2](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html)). The data must be read-only for the whole kernel, because that cache is "incoherent with respect to writes" ([Kepler Tuning Guide](https://docs.nvidia.com/cuda/archive/9.0/kepler-tuning-guide/index.html)).
- **Why it mattered, and why it matters less.** On Kepler, global loads skipped L1 and the read-only cache was the only on-SM cache for them. Maxwell unified L1 and texture, and from Volta on the L1 data cache, texture cache and shared memory are one SRAM (128 KB on V100, 192 KB on A100, 256 KB on H100) that caches ordinary global loads by default ([Volta](https://docs.nvidia.com/cuda/archive/13.2.2/volta-tuning-guide/index.html) and [Ampere](https://docs.nvidia.com/cuda/archive/13.4.3/ampere-tuning-guide/index.html) tuning guides; [Jarmusch et al. 2025](https://arxiv.org/html/2507.10789v2); [forum, 2024](https://forums.developer.nvidia.com/t/how-does-cuda-global-memorys-l1-caching-work/299470)).
- **Cache operators** pick where a load allocates: `.ca` caches at all levels (the default), `.cg` caches in L2 but not L1, `.cs` marks data as streaming with evict-first priority, `.lu` marks a last use, `.cv` does not cache and fetches again ([Triton docs](https://triton-lang.org/main/python-api/generated/triton.language.load.html); [forum quoting PTX](https://forums.developer.nvidia.com/t/cache-operators/43318); [Numba-CUDA](https://nvidia.github.io/numba-cuda/reference/cache_hints.html)). CUDA exposes them as `__ldca`, `__ldcg`, `__ldcs`, `__ldlu`, `__ldcv` and the store versions.
- **Eviction priorities** go further: `.L1::evict_first/last/normal/unchanged/no_allocate` on sm_70+, and a 64-bit **L2 cache policy** built with `createpolicy` and passed through `.L2::cache_hint` on sm_80+ ([CCCL `cuda::ptx::ld`](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/ld.html); [LLVM PR #175901, Feb 2026](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260202/1843684.html)). The stream-level version is the L2 **access policy window** (set-aside, `hitRatio`, persisting/streaming) ([L2 Cache Control, CUDA 13.4](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/l2-cache-control.html)).
- **Numbers that frame it.** On H100, an L1 hit costs about 17 ns with `.ca`, and the same 8 KB chase with `.cg` costs 147 ns because it goes to L2 ([Manjunath and Ramachandra, Aug 2026](https://arxiv.org/pdf/2608.15764)). On B200 and GB300, marking streamed FP4 weights `evict_first` lifted small-batch GEMM rows from about 1.0x to 1.04 to 1.24x ([FlashInfer PR #5609, Sep 2026](https://github.com/flashinfer-ai/flashinfer/pull/5609)).
- **Versus constant memory.** For per-thread indices into a table, the L1/read-only path wins by a wide margin: random reads were about 8x slower from constant memory than from global memory on an RTX 3090 ([Lei Mao, 2023](https://leimao.github.io/blog/CUDA-Constant-Memory); [[Constant Memory and the Constant Caches]]).

## ***The Problem***
---
*Most kernels read some data that never changes while they run (weights, lookup tables, graph structure, the input of an elementwise op) and some data they touch once and never again. The hardware cannot tell the two apart, so by default it caches both the same way.*

Two different kinds of waste follow.

**Missed reuse.** A gather kernel reads `table[idx[i]]` with a different index in every lane. The table is small and hot, so it should stay on-chip. But the compiler cannot prove that nothing in the kernel writes to `table` through another pointer, so it must treat every load as coherent and keep them in program order. On Kepler that meant the loads did not use the SM's L1 at all ([Kepler Tuning Guide](https://docs.nvidia.com/cuda/archive/9.0/kepler-tuning-guide/index.html)).

**Cache pollution.** A layer streams a 100 MB weight matrix through an L2 that holds about as much. Under an LRU-like policy, each weight line evicts something, so the small activation tiles and scale factors that every block re-reads get pushed out and come back from HBM ([FlashInfer PR #5609](https://github.com/flashinfer-ai/flashinfer/pull/5609)). The weights themselves gain nothing from being cached, because each is read once per pass.

What the kernel author knows, and the hardware does not, is the lifetime and reuse of each buffer. Read-only loads, cache operators and eviction priorities are the three ways to tell it.

## ***Foundations***
---
*Three ideas: the paths a read-only value can take, what "non-coherent" means and why it is a correctness promise, and the vocabulary of cache operators and eviction priorities.*

### Three Ways to Read Data That Never Changes

| Path | How you reach it | Best access pattern | Size | Notes |
|---|---|---|---|---|
| Constant cache | `__constant__`, kernel parameters | Every lane reads the **same** address | 64 KB per device | Serializes on divergent addresses ([[Constant Memory and the Constant Caches]]) |
| Read-only / L1-texture path | `__ldg()`, `const __restrict__`, `ld.global.nc` | Any pattern, coalesced is best | All of global memory | Data must not change during the kernel |
| Plain global load | `ld.global` (`.ca` by default) | Coalesced ([[Memory Coalescing]]) | All of global memory | Coherent; L1-cached by default since CC 7.0 |

NVIDIA's own description of the first two, from the Kepler Tuning Guide: constant data "must be relatively small and must be accessed uniformly for good performance", whereas data loaded through the read-only data cache "can be much larger and can be accessed in a non-uniform pattern", and "these two data paths can be used simultaneously for different data" ([Kepler Tuning Guide](https://docs.nvidia.com/cuda/archive/9.0/kepler-tuning-guide/index.html)).

Since Volta, the second and third rows share the same SRAM. In Volta "the L1 cache, texture cache, and shared memory are backed by a combined 128 KB data cache" ([Volta Tuning Guide](https://docs.nvidia.com/cuda/archive/13.2.2/volta-tuning-guide/index.html)); A100 raised it to 192 KB ([Ampere Tuning Guide](https://docs.nvidia.com/cuda/archive/13.4.3/ampere-tuning-guide/index.html)), H100 to 256 KB, and the consumer Blackwell GB203 has 128 KB ([Jarmusch et al. 2025](https://arxiv.org/html/2507.10789v2)). An NVIDIA forum moderator summarized it as "Compute Capability 7.x+ (Volta, Turing, Ampere, Ada, Hopper) unified the L1 Data Cache, Texture Cache" and shared memory ([forum, Jan 2024](https://forums.developer.nvidia.com/t/what-is-the-benefit-from-ldg-or-ldg128/277460)). A 2026 reverse-engineering study of the load/store unit on V100, A100 and H100 confirms the one SRAM "also serves the texture pipeline" ([Han and Talbot 2026](https://arxiv.org/pdf/2611.23022)).

```mermaid
block-beta
  columns 3
  block:sm:3
    columns 3
    lsu["Load/store unit\n(address calc, 4 tag-lookup units)"]:3
    l1["Unified SRAM: L1 data + texture + shared\n128 KB (V100), 192 KB (A100), 256 KB (H100)"]:2
    cc["Constant caches\n(separate, 2 KiB L1)"]:1
  end
  l2["L2 (50 MB H100, 126 MB GB200): eviction priorities and persisting set-aside live here"]:3
  hbm["HBM"]:3
```

### Coherent and Non-Coherent Loads

A **coherent** load sees writes made earlier in the same kernel (subject to the [[CUDA Memory Model and Atomics|memory model]]). A **non-coherent** load (`ld.global.nc`, `__ldg`) may be served from a copy that is never updated if someone writes the line. The Kepler guide is explicit: the data "must be guaranteed read-only for the duration of the kernel, as the read-only data cache is incoherent with respect to writes" ([Kepler Tuning Guide](https://docs.nvidia.com/cuda/archive/9.0/kepler-tuning-guide/index.html)). Codeplay's write-up puts it the same way: the texture cache "has no mechanism to update the data already loaded into it" ([Codeplay, Sep 2023](https://codeplay.com/portal/blogs/2023/09/11/nvidia-texture-cache-in-sycl)).

Norbert Juffa listed the two conditions on the NVIDIA forums ([2015](https://forums.developer.nvidia.com/t/maxwell-sm-50-instruction-ldg-e/39123)):

1. "The data object accessed must be read only, for the entire duration of the kernel."
2. "No writable data object may be aliased, in whole or partially, to the read-only object, anywhere in the kernel."

So `__ldg` is not a performance hint. It is a **promise**, and breaking it is a correctness bug. Julia's CUDA.jl maintainer warns that using it on memory that is written "*will* result in corruption" ([Julia Discourse, 2020](https://discourse.julialang.org/t/improving-cache-behavior-with-ldg/33628)).

### Cache Operators and Eviction Priorities

PTX gives loads and stores two kinds of qualifiers, documented in the PTX ISA's "Cache Operators" and "Cache Eviction Priority Hints" sections ([PTX ISA 9.4, sections 9.7.10.1 and 9.7.10.2](https://docs.nvidia.com/cuda/parallel-thread-execution/contents.html)).

**Cache operators** (one per instruction):

| Operator | Meaning | CUDA intrinsic |
|---|---|---|
| `.ca` | "cache at all levels" (default for loads) | `__ldca` |
| `.cg` | "cache at global level (cache in L2 and below, not L1)" | `__ldcg` |
| `.cs` | "Cache streaming, likely to be accessed once"; allocates "with evict-first policy in L1 and L2" | `__ldcs` |
| `.lu` | Last use: the line is unlikely to be needed again | `__ldlu` |
| `.cv` | "don't cache and fetch again" (volatile-style re-read) | `__ldcv` |
| Stores: `.wb`, `.cg`, `.cs`, `.wt` | write-back (default), L2 only, streaming, write-through | `__stwb`, `__stcg`, `__stcs`, `__stwt` |

Sources: `.ca/.cg/.cv` wording from the [Triton `tl.load` docs](https://triton-lang.org/main/python-api/generated/triton.language.load.html); `.cs` from the PTX text quoted on the [NVIDIA forums](https://forums.developer.nvidia.com/t/cache-operators/43318); `.lu` and the store operators from [Numba-CUDA's cache hints page](https://nvidia.github.io/numba-cuda/reference/cache_hints.html); intrinsic names from the [CUDA C++ Language Extensions](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html). No operator bypasses L2: "it's not possible to disable or bypass L2" (Robert Crovella, [forum, 2016](https://forums.developer.nvidia.com/t/cache-operators/43318)).

**Eviction priorities** (finer-grained, newer):

| Qualifier | Meaning | Since |
|---|---|---|
| `.L1::evict_normal` | Default replacement | sm_70 |
| `.L1::evict_first` | First candidate to evict | sm_70 |
| `.L1::evict_last` | Last candidate to evict | sm_70 |
| `.L1::evict_unchanged` | Keep the line's existing priority | sm_70 |
| `.L1::no_allocate` | Do not allocate in L1 | sm_70 |
| `.L2::cache_hint` + 64-bit policy | L2 priority from a `createpolicy` value | sm_80 |
| `.L2::64B/128B/256B` | L2 prefetch size | 64B/128B sm_75, 256B sm_80 |

Sources: [LLVM PR #175901](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260202/1843684.html) (SM requirements); [CCCL `cuda::ptx::ld`](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/ld.html) (PTX ISA 7.4 for the L1 and L2 hint forms); plain-language meanings as summarized in [Modular's `CacheEviction` docs](https://max.modular.com/api/mojo/max/gpu/memory/memory/CacheEviction/). Every one of these is a hint: the hardware may ignore it, and the LLVM patch drops hints silently on targets that do not support them.

## ***How We Got Here***
---
*The read-only cache started as the texture unit borrowed for compute, became a named feature on Kepler, then dissolved into a unified L1. Fine-grained hints grew in its place as L2 became the cache that matters.*

```mermaid
timeline
  title Read-only loads and cache hints on NVIDIA GPUs
  2012-2013 : Kepler GK110 exposes the texture path as a read-only data cache through const __restrict__ and __ldg : global loads otherwise skip L1 (L2 only)
  2014-2016 : Maxwell and Pascal unify L1 and texture : ld.global.nc shows up as LDG.E.CI in SASS
  2017 : Volta merges L1, texture and shared memory into one 128 KB SRAM : ordinary global loads are L1-cached by default
  2020 : A100 grows it to 192 KB and adds a 40 MB L2 with residency controls : access policy windows and the L2 cache_hint qualifier arrive with sm_80
  2022-2025 : H100 has 256 KB of L1 and shared memory and a 50 MB L2 : MICRO 2025 studies the security of eviction hints
  2026 : LLVM proposes mem.cache_hint metadata : B200 GEMMs pass createpolicy L2 policies to TMA loads : LSU and L1 latency models published for V100 to H100
```

- **Kepler (GK110, 2012 onward).** "GK110 adds the ability for read-only data in global memory to be loaded through the same cache used by the texture pipeline via a standard pointer without the need to bind a texture beforehand." Because it had "a separate memory pipe and with relaxed memory coalescing rules", it helped bandwidth-limited kernels. At the same time, "L1 caching in Kepler GPUs is reserved only for local memory accesses", and "global loads are cached in L2 only (or in the Read-Only Data Cache)"; GK110B and GK210 parts could opt in to L1 caching with `-Xptxas -dlcm=ca` ([Kepler Tuning Guide](https://docs.nvidia.com/cuda/archive/9.0/kepler-tuning-guide/index.html)).
- **Maxwell and Pascal.** "Maxwell unifies L1 and tex", general global loads were "only cached in L2", and read-only loads were "cached in L1"; `ld.global.nc` "appears to always map to LDG.CI" (cache incoherent) in SASS ([forum thread, Aug 2015](https://forums.developer.nvidia.com/t/maxwell-sm-50-instruction-ldg-e/39123)). This is the era when sprinkling `__ldg` paid off most.
- **Volta (2017).** One 128 KB SRAM for L1, texture and shared memory, with lower latency and higher bandwidth than Pascal ([Volta Tuning Guide](https://docs.nvidia.com/cuda/archive/13.2.2/volta-tuning-guide/index.html)). "Since cc7.0 ... L1 caching is enabled by default for global loads" (Robert Crovella, [forum, Jul 2024](https://forums.developer.nvidia.com/t/how-does-cuda-global-memorys-l1-caching-work/299470)). The separate-cache advantage of `__ldg` largely disappeared here.
- **Ampere (2020).** 192 KB of combined L1/texture/shared memory, 40 MB of L2, and "L2 cache residency controls for you to manage data to keep or evict from the cache" ([NVIDIA blog, May 2020](https://developer.nvidia.com/blog/nvidia-ampere-architecture-in-depth)). Asynchronous copies "can also bypass the L1 cache" ([Ampere Tuning Guide](https://docs.nvidia.com/cuda/archive/13.4.3/ampere-tuning-guide/index.html); [[TMA and Asynchronous Copies]]). NVIDIA's whitepaper use cases for residency control are inference ping-pong buffers, producer-consumer chains in training and LSTM recurrent weights ([forum pointer to the A100 whitepaper, 2023](https://forums.developer.nvidia.com/t/how-to-use-createpolicy-ptx-instruction-well-in-cuda-are-there-any-practical-examples-as-reference/247592)).

## ***How It Works***
---
*In practice: when the compiler emits read-only loads on its own and when to force them, how streaming hints keep one-pass data from evicting reused data, and the three ways to set L2 priority.*

### const __restrict__ and __ldg

```cuda
// Gather: out[i] = table[idx[i]] * scale[i]
__global__ void gather(const float* __restrict__ table,   // read-only, never aliased
                       const int*   __restrict__ idx,
                       const float* __restrict__ scale,
                       float*       __restrict__ out, int n) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= n) return;
  int j = idx[i];                          // coalesced read-only load
  float t = __ldg(&table[j]);              // forced read-only load, divergent address
  out[i] = t * scale[i];                   // plain store
}
```

Line by line:

- `const float* __restrict__ table` promises two things: the kernel does not write through `table`, and no other pointer in the kernel reaches the same memory. CUDA says such loads "are compiled as read-only cache loads", similar to `ld.global.nc` ([CUDA C++ Language Extensions](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html)).
- The qualifiers are "a necessary (but not always sufficient) condition": in complicated code the compiler may still fail to prove safety ([Kepler Tuning Guide](https://docs.nvidia.com/cuda/archive/9.0/kepler-tuning-guide/index.html)), and Juffa adds that the qualifiers are not a "hint" to generate LDG ([forum, 2015](https://forums.developer.nvidia.com/t/maxwell-sm-50-instruction-ldg-e/39123)).
- `idx[i]` and `scale[i]` are consecutive per lane, so they coalesce into a few 32-byte sectors ([[Memory Coalescing]]).
- `__ldg(&table[j])` forces the read-only path whatever the compiler could prove. It accepts "all C++ fundamental types, CUDA vector types (except x3 components), and extended floating-point types" ([CUDA C++ Language Extensions](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html)). If anything in the kernel wrote to `table`, this line could return stale data.
- `out` is `__restrict__` too, which also lets the compiler keep loads and stores in registers without re-reading after every store. The Kepler guide notes these qualifiers "can improve code generation quality via other mechanisms" beyond the cache path.

Why this still matters after Volta, when the read-only path and plain loads share one L1:

- **Scheduling freedom.** A non-coherent load cannot be invalidated by a store in the same kernel, so the compiler can hoist and batch loads across stores to other arrays, which raises memory-level parallelism ([[Occupancy and Latency Hiding]]).
- **Measured effect is workload-dependent.** In SYCL on an A100, routing loads through `ldg` (which lowers to `ld.global.nc`) improved some benchmarks by up to 40% and slowed others by about 2%, and some benchmarks that had gained over 200% on older GeForce cards gained less than 50% on newer GPUs ([Codeplay, 2023](https://codeplay.com/portal/blogs/2023/09/11/nvidia-texture-cache-in-sycl)). A Julia user saw no difference on a non-coalesced kernel, where the access pattern, not the cache path, was the bottleneck ([Julia Discourse, 2020](https://discourse.julialang.org/t/improving-cache-behavior-with-ldg/33628)).
- **Libraries still wrap it.** The Celeritas physics code returns `LdgSpan` views whose iterators call `__ldg` on every element of read-only "Params" data, and falls back to plain loads on the host ([Celeritas docs](https://celeritas-project.github.io/celeritas/dev/dd/dce/ldg.html)).

### Worked Example: Per-Thread Lookup Table

A 256-entry `float` table (1 KiB), indexed by each lane's 8-bit pixel value, uniformly at random. Compare the constant cache with the L1/read-only path on an A100 or H100.

**Constant cache.** Its cost is the number of distinct addresses in the warp, $U$ ([[Constant Memory and the Constant Caches#The Broadcast Rule|The Broadcast Rule]]):

$$
E[U] = n\left(1 - \left(1 - \tfrac{1}{n}\right)^{32}\right) = 256\left(1 - \left(\tfrac{255}{256}\right)^{32}\right) \approx 30.1
$$

About 30 requests, one after another, for every warp-wide lookup.

**L1/read-only path.** Han and Talbot model an L1-hit global load on A100 and H100 as ([2026](https://arxiv.org/pdf/2611.23022)):

$$
\text{latency} \approx \text{base} + (T - 1) + 2\,(b_f - 1)
$$

where base is 32 cycles for a 4-byte load, $T$ is the number of 128-byte lines handled by the busiest of the SM's four tag-lookup units, and $b_f$ is the worst bank-conflict depth across the 32 four-byte banks.

- The 1 KiB table spans 8 lines. A simulation of random indices touches 7.9 lines on average, about 2 per tag unit if the hash spreads them evenly, so $T \approx 2$.
- Entry $k$ sits in bank $k \bmod 32$, so each bank holds 8 entries. The same simulation gives an average worst-bank depth of $b_f \approx 3.2$ distinct addresses.
- So latency $\approx 32 + 1 + 2 \times 2.2 \approx 37$ cycles for the whole warp, not 30 serialized requests.

*In plain English: the constant cache pays per distinct address; the L1 pays per cache line and per bank conflict, which for a small random table is only a few extra cycles.* This is an estimate from a published model, not a measurement: H100's tag hash "follow[s] no simple pattern", so $T$ may differ. The direction matches measurement: on an RTX 3090, pseudo-random reads from constant memory took 1.293 ms against 0.160 ms from global memory, about 8x slower ([Lei Mao, 2023](https://leimao.github.io/blog/CUDA-Constant-Memory)). Staging the table in shared memory is the third option ([[Shared Memory and Bank Conflicts]]); it has the same 32-bank behaviour plus a copy per block.

### Streaming Hints: __ldcs, __ldcg and Friends

```cuda
// y = a * x + y over a huge array, plus a small bias table every block re-reads
__global__ void saxpy_bias(int n, float a,
                           const float* __restrict__ x,
                           float* __restrict__ y,
                           const float* __restrict__ bias, int nb) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= n) return;
  float xi = __ldcs(&x[i]);                // read once: evict-first
  float yi = __ldcs(&y[i]);
  float b  = __ldg(&bias[i % nb]);         // small, hot, read-only
  __stcs(&y[i], a * xi + yi + b);          // write once: streaming store
}
```

Line by line:

- `__ldcs(&x[i])` loads with `.cs`, which allocates "with evict-first policy in L1 and L2" ([forum quoting PTX](https://forums.developer.nvidia.com/t/cache-operators/43318)). Each element of `x` is used once, so there is no point in it displacing anything.
- `__ldcs(&y[i])` does the same for `y`, which is read once and written once.
- `__ldg(&bias[i % nb])` reads a small table that every block re-reads; under normal priority it now competes only with lines that were marked evict-first.
- `__stcs` stores with the streaming operator, so the written lines are also first in line for eviction ([Numba-CUDA](https://nvidia.github.io/numba-cuda/reference/cache_hints.html)).

The other operators:

- **`.cg` / `__ldcg`** skips L1. Use it when a value may have been written by another block, because L1 is per SM and not kept coherent with other SMs; L2 is the point every SM shares ([[CUDA Memory Model and Atomics]], [[Forward Progress and Inter-Block Synchronization]]). It is also how microbenchmarks isolate L2: on H100 an 8 KB pointer chase took about 17 ns with `.ca` and 147 ns with `.cg` ([Manjunath and Ramachandra, 2026](https://arxiv.org/pdf/2608.15764); [[GPU Microbenchmarking]]).
- **`.cv` / `__ldcv`** re-fetches on every load, for polling a flag another agent writes. Proper acquire loads from the [[CUDA Memory Model and Atomics|memory model]] are the modern way to express that intent.
- **`.lu` / `__ldlu`** marks the last read of a line, for example the final pass over a temporary buffer.
- **`-Xptxas -dlcm=cg`** applies the L1 bypass to a whole compilation unit; `-dlcm=ca` enables L1 caching. These flags act at PTX-to-SASS time, and in PTX a load without a hint behaves as if `.ca` were written ([forum, 2024](https://forums.developer.nvidia.com/t/how-does-cuda-global-memorys-l1-caching-work/299470)).

```mermaid
flowchart TD
  A["Global load in a kernel"] --> B{"Read-only for the whole kernel\nand not aliased?"}
  B -->|"yes"| C["ld.global.nc (__ldg, const __restrict__)\nnon-coherent, compiler may reorder"]
  B -->|"no"| D{"Written by other blocks\nduring the kernel?"}
  D -->|"yes"| E[".cg (L2 only) or acquire load\nnever .nc"]
  D -->|"no"| F["plain ld.global (.ca default)"]
  C --> G{"Reused?"}
  F --> G
  G -->|"once"| H[".cs / L1::evict_first / L1::no_allocate\nL2 evict_first policy"]
  G -->|"many times"| I["default, or L2 evict_last /\npersisting window for a hot buffer"]
```

### L2 Eviction Priority: Windows, Policies and Pointers

Three interfaces set L2 priority, from coarse to fine.

**1. Access policy window (runtime, per stream or graph node).** A part of L2 is set aside with `cudaDeviceSetLimit(cudaLimitPersistingL2CacheSize, size)`, capped at `cudaDeviceProp::persistingL2CacheMaxSize`. A window (`base_ptr`, `num_bytes`, `hitRatio`, `hitProp`, `missProp`) is attached to a stream or graph kernel node. `Persisting` lines are kept preferentially in the set-aside part, `Streaming` lines "are less likely to persist", and `Normal` "forcibly resets previously applied persisting access property". Reset everything with `cudaCtxResetPersistingL2Cache()`. Under MIG the set-aside is disabled, and under MPS its size is fixed at server start with `CUDA_DEVICE_DEFAULT_PERSISTING_L2_CACHE_PERCENTAGE_LIMIT` ([L2 Cache Control, CUDA 13.4](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/l2-cache-control.html); [[MIG and MPS - Sharing a GPU]]).

The guide's `hitRatio` example: with a 16 KB set-aside and a 32 KB window, `hitRatio = 0.5` makes the hardware pick a random 16 KB of the window to persist; `hitRatio = 1.0` tries to keep all 32 KB, so only the most recently used 16 KB survives and the lines thrash. Lowering the ratio helps when several streams share the set-aside.

**2. Per-instruction policy (PTX).** `createpolicy` builds a 64-bit policy value; loads, stores and copies take it through `.L2::cache_hint`:

```cuda
__device__ float load_evict_first(const float* p) {
  unsigned long long pol;
  asm volatile("createpolicy.fractional.L2::evict_first.b64 %0, 1.0;" : "=l"(pol));
  float v;
  asm volatile("ld.global.L2::cache_hint.f32 %0, [%1], %2;"
               : "=f"(v) : "l"(p), "l"(pol));
  return v;
}
```

Line by line:

- `createpolicy.fractional.L2::evict_first.b64 %0, 1.0` makes a policy that applies evict-first to a fraction 1.0 (all) of the accesses that use it. A fraction below 1.0 applies it to that share of accesses, the per-instruction counterpart of `hitRatio`. The full grammar, including the address-range form and a secondary priority, is in the PTX ISA's `createpolicy` section ([PTX ISA 9.4, 9.7.10.21](https://docs.nvidia.com/cuda/parallel-thread-execution/contents.html)).
- `"=l"(pol)` puts the 64-bit policy in a register. It can be created once and reused for every load in the loop.
- `ld.global.L2::cache_hint.f32 ... , %2` is the load with the policy as an extra operand, matching CCCL's `ld.space.L2::cache_hint.b8 dest, [addr], cache_policy; // PTX ISA 74, SM_80` ([CCCL](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/ld.html)).
- TMA bulk copies take the same policy value, which is how Hopper and Blackwell GEMMs apply it to whole tiles ([[TMA and Asynchronous Copies]]).

**3. `cuda::annotated_ptr` (libcu++).** A pointer type carrying a `cuda::access_property` (`normal`, `streaming`, `persisting`, plus interleaved-fraction and range forms) that "*may* be applied to its memory operations". The documentation frames every property as a request: range properties are applied "**approximately**" ([CCCL `access_property`](https://nvidia.github.io/cccl/unstable/libcudacxx/extended_api/memory_access_properties/access_property.html)). Its example wraps the same arrays as `persisting` for one launch and `streaming` for the next ([CCCL `annotated_ptr`](https://nvidia.github.io/cccl/unstable/libcudacxx/extended_api/memory_access_properties/annotated_ptr.html)):

```cuda
cuda::annotated_ptr<const int, cuda::access_property::persisting> a_p{a}, b_p{b};
cuda::annotated_ptr<int, cuda::access_property::streaming>        x_s{x};
update_template<<<grid, block>>>(x_s, a_p, b_p, N);
```

- `a_p` and `b_p` mark the coefficient arrays as reused, so their lines should outlive others.
- `x_s` marks the large array as streamed.
- A dynamic `cuda::access_property` doubles the pointer's size to two words; a static one keeps it at one.

### Worked Example: Keeping FP4 Weights From Flushing L2

A small-batch FP4 GEMM on B200 with a 28,672 x 8,192 weight matrix, one of the shapes in FlashInfer's PR ([PR #5609, Sep 2026](https://github.com/flashinfer-ai/flashinfer/pull/5609)).

- **Weight bytes.** NVFP4 stores 4-bit values with one 8-bit scale per 16 values ([[Low-Precision Formats - FP8, FP4 and MX]]):

$$
28672 \times 8192 \times \left(0.5 + \tfrac{1}{16}\right) \text{ bytes} \approx 117.4 + 14.7 \approx 132 \text{ MB}
$$

- **L2.** GB200 has 126 MB of L2 ([[GPU Memory Hierarchy]]). The weights alone are larger than the cache.
- **What happens by default.** Each token tile streams the full weight matrix once. With normal priority every weight line evicts some other line, including the activation tiles and scale factors that every CTA re-reads. The PR's rationale says exactly this: the weight matrix "can flush the token tiles and scale factors that every CTA re-reads from L2".
- **The fix.** The TMA producer builds `createpolicy.fractional.L2::evict_first` and `evict_last` policies at run time. With at most two token tiles, the weight operand is loaded `evict_first`; with more, both operands are loaded `evict_last`.
- **Result (author's measurements on B200 and GB300).** `evict_first` on weights moved small-M rows (M ≤ 32) from 0.99 to 1.02x to 1.04 to 1.20x, and M = 130 to 512 rows to 1.08 to 1.24x. `evict_last` on both operands added about 0.1 to 10% at M = 2048 and 8192. Marking only one operand `evict_last` was mixed.

*In plain English: when the stream is bigger than the cache, tell the cache which data is the stream. The math does not change; the share of re-reads that hit L2 does.*

### Choosing a Path

| Data | Best choice | Why |
|---|---|---|
| Value every lane reads at once (coefficients, sizes) | `__constant__` or a kernel parameter | Broadcast ([[Constant Memory and the Constant Caches]]) |
| Read-only table, per-thread index, fits in L1 | `const __restrict__` / `__ldg`, or shared memory | L1 serves many lines per request |
| Read-only input read once (elementwise op) | `const __restrict__` plus `.cs` / `L1::no_allocate` | Freedom to reorder, no pollution |
| Data written by other blocks this kernel | `.cg` or acquire loads, never `.nc` | L1 is not coherent across SMs |
| Large stream that would flush L2 | `L2::evict_first` policy, streaming window | Protects reused data |
| Small hot buffer reused across kernels | Persisting window or `L2::evict_last` | Keeps it in L2 between launches |
| Tiles moved by TMA | Cache policy on the TMA copy | Bypasses L1; L2 hint still applies ([[TMA and Asynchronous Copies]]) |

On AMD, rocPRIM exposes a similar menu for HIP code: `load_ca`, `load_cg`, `load_nontemporal` ("Cache streaming"), `load_cv`, `load_volatile` and `load_ldg` ("Cache as texture") ([rocPRIM `thread_load`](https://rocm.docs.amd.com/projects/rocPRIM/en/latest/thread_ops/thread_load.html); [[ROCm and HIP]]). The page does not say how each maps to AMD's caches.

## ***Where It Is Now***
---
*As of December 2026 the API surface is stable and documented, compilers are making hints composable, and the active work is in L2 policies for Blackwell GEMMs and in measuring what the hints actually do.*

- **Documentation.** The CUDA 13.2 language extensions still define `__ldg` as "a read-only L1/Tex cache load" and list the five cache-hint loads and four stores ([CUDA C++ Language Extensions](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html)). CUDA 13.4 documents L2 set-aside and access policy windows in section 4.14 ([L2 Cache Control](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/l2-cache-control.html)). PTX ISA 9.4 keeps separate sections for cache operators, eviction priority hints, `ld.global.nc`, `createpolicy`, `applypriority` and `discard` ([PTX ISA contents](https://docs.nvidia.com/cuda/parallel-thread-execution/contents.html)).
- **Compilers.** NVIDIA engineer Fei Peng posted an LLVM NVPTX patch (Feb 2026) that attaches `!mem.cache_hint` metadata to loads, stores and memcpy and lowers it to L1/L2 eviction priorities, prefetch sizes and `.L2::cache_hint`, dropping hints the target does not support ([LLVM PR #175901](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260202/1843684.html)). Its merge status was not checked for this note. In Triton, `tl.load` takes `cache_modifier` (`.ca`, `.cg`, `.cv`) and `eviction_policy` ([Triton docs](https://triton-lang.org/main/python-api/generated/triton.language.load.html); [[Triton]]).
- **Kernels.** Blackwell GEMMs in CuTe DSL apply `createpolicy` L2 policies to TMA loads, with measured gains for small-batch FP4 inference ([FlashInfer PR #5609, Sep 2026](https://github.com/flashinfer-ai/flashinfer/pull/5609); [[CUTLASS and CuTe]]).
- **Measurements.** 2026 microbenchmarks model the L1-hit global load on A100 and H100 (32 cycles base for 4-byte loads, 4 tag-lookup units, 2 cycles per bank-conflict way) ([Han and Talbot](https://arxiv.org/pdf/2611.23022)), and measure H100 L1, L2 and HBM chases at about 17, 145 and 353 ns ([Manjunath and Ramachandra, Aug 2026](https://arxiv.org/pdf/2608.15764)). Jarmusch et al. measure 30 to 40 cycle L1 hits on both GH100 and consumer Blackwell GB203, with L2 hits at about 273 and 358 cycles ([2025](https://arxiv.org/html/2507.10789v2)). No public 2026 study found for this note isolates `ld.global.nc` from plain loads on Hopper or Blackwell.
- **Security.** Eviction priority hints are now an attack surface. Wang, Huang, Guo and Xu studied their security and performance at MICRO 2025 ([researchr entry](https://researchr.org/publication/WangHG025)); Han and Talbot describe that work as using `evict_last` to pin L2 lines and push a victim's working set to DRAM ([2026](https://arxiv.org/pdf/2611.23022)). This matters on GPUs shared through MPS ([[MIG and MPS - Sharing a GPU]]).
- **Verification is still hard.** A 2025 forum user applied a 3 MB persisting window to a SpMSpV kernel and saw no change, and the thread has no answer ([forum, Jul 2025](https://forums.developer.nvidia.com/t/l2-cache-residency-control-ptx-instruction/340814)). The usual check is L2 hit rate in [[Profiling with Nsight Compute and Nsight Systems|Nsight Compute]] before and after.

```mermaid
xychart-beta
  title "H100 pointer-chase latency by level (ns, Manjunath and Ramachandra 2026)"
  x-axis ["L1 hit (.ca)", "L2 hit", "HBM"]
  y-axis "ns" 0 --> 400
  bar [17, 145, 353]
```

## ***Trade-offs & Open Problems***
---
*Every tool here trades a guarantee or a resource for a hint the hardware may ignore. The open problems are about knowing whether a hint helped and not breaking correctness.*

| Choice | Gains | Costs |
|---|---|---|
| `const __restrict__` | Read-only loads where safe, better scheduling | A false promise is undefined behaviour; may still not produce `.nc` |
| `__ldg` | Forces the read-only path | Stale reads if anything writes the data during the kernel |
| `.cs` / `L1::evict_first` | Protects reused lines from one-pass data | Wrong if the data is in fact reused soon |
| `.cg` | Coherent across SMs at L2; isolates L2 in benchmarks | Loses L1 reuse |
| Persisting window | Keeps a hot buffer in L2 across kernels | Less L2 for everyone else; off under MIG, fixed under MPS; needs reset |
| `createpolicy` + `L2::cache_hint` | Per-instruction, per-tile control | Inline PTX, sm_80+, one more 64-bit register per policy |
| `cuda::annotated_ptr` | Typed, portable C++ | Not a drop-in pointer (no iterator traits); hints only |

Open problems:

- **Hints are unobservable.** None of these are guaranteed to be honored, and NVIDIA does not publish the L1 or L2 replacement policy. The only evidence is counters and timing ([[Benchmarking GPU Kernels Correctly]]).
- **What `.nc` buys on Volta and later.** NVIDIA describes the unified L1 but does not say whether non-coherent loads still allocate or prioritize differently in it; the SASS forms (`LDG.E.CI` on Maxwell, a `.CONSTANT` modifier on newer LDG per the 6.S894 Fall 2024 course erratum) are undocumented ([accelerated-computing erratum](https://accelerated-computing.academy/fall24/resources/errata/l1-cache/)).
- **Sharing.** Pinning lines with `evict_last` helps one kernel and can hurt or spy on a neighbour on the same GPU ([MICRO 2025](https://researchr.org/publication/WangHG025)).
- **Portability.** AMD's modifiers are named the same but their mapping is not documented in rocPRIM; Triton exposes only a subset; LLVM's metadata proposal is the first attempt at a vendor-neutral layer.
- **Multi-die L2.** On two-die Blackwell parts, which die's L2 holds a pinned line affects latency, and none of these interfaces say anything about placement ([[Multi-Die GPUs and Locality Domains]]).

## ***Resources***
---
*Primary documentation first, then measurements and practitioner write-ups.*

**NVIDIA documentation**
- [CUDA C++ Language Extensions (13.2)](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html): `__restrict__`, `__ldg`, `__ldc*` and `__st*` intrinsics.
- [L2 Cache Control (CUDA 13.4)](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/l2-cache-control.html): set-aside, access policy windows, MIG/MPS limits.
- [PTX ISA 9.4 contents](https://docs.nvidia.com/cuda/parallel-thread-execution/contents.html): cache operators, eviction priority hints, `ld.global.nc`, `createpolicy`.
- [Kepler Tuning Guide](https://docs.nvidia.com/cuda/archive/9.0/kepler-tuning-guide/index.html): origin of the read-only data cache and its rules.
- [Volta Tuning Guide](https://docs.nvidia.com/cuda/archive/13.2.2/volta-tuning-guide/index.html) and [Ampere Tuning Guide](https://docs.nvidia.com/cuda/archive/13.4.3/ampere-tuning-guide/index.html): unified L1/texture/shared memory, L2 residency.
- [NVIDIA Ampere Architecture In-Depth (2020)](https://developer.nvidia.com/blog/nvidia-ampere-architecture-in-depth): L2 residency controls, 40 MB L2.
- [CCCL `cuda::ptx::ld`](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/ld.html), [`access_property`](https://nvidia.github.io/cccl/unstable/libcudacxx/extended_api/memory_access_properties/access_property.html), [`annotated_ptr`](https://nvidia.github.io/cccl/unstable/libcudacxx/extended_api/memory_access_properties/annotated_ptr.html).

**Measurements and papers**
- [Han and Talbot, Dissecting the GPU Load/Store Unit (2026)](https://arxiv.org/pdf/2611.23022): L1 latency model for V100, A100, H100.
- [Manjunath and Ramachandra, Concurrency Response of Plain Global Loads on H100 (Aug 2026)](https://arxiv.org/pdf/2608.15764): `.ca` vs `.cg` latency.
- [Jarmusch, Graddon, Chandrasekaran, Dissecting Blackwell (2025)](https://arxiv.org/html/2507.10789v2): L1 and L2 on GB203 and GH100.
- [Wang et al., Security and Performance Implications of GPU Cache Eviction Priority Hints (MICRO 2025)](https://researchr.org/publication/WangHG025).

**Practitioners and tools**
- [FlashInfer PR #5609 (Sep 2026)](https://github.com/flashinfer-ai/flashinfer/pull/5609): L2 policies on TMA loads, B200/GB300 numbers.
- [LLVM PR #175901 (Feb 2026)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260202/1843684.html): `!mem.cache_hint` metadata.
- [Triton `tl.load`](https://triton-lang.org/main/python-api/generated/triton.language.load.html), [Numba-CUDA cache hints](https://nvidia.github.io/numba-cuda/reference/cache_hints.html), [Modular `CacheEviction`](https://max.modular.com/api/mojo/max/gpu/memory/memory/CacheEviction/), [rocPRIM `thread_load`](https://rocm.docs.amd.com/projects/rocPRIM/en/latest/thread_ops/thread_load.html).
- [Codeplay, NVIDIA Texture Cache in SYCL (2023)](https://codeplay.com/portal/blogs/2023/09/11/nvidia-texture-cache-in-sycl); [Celeritas `ldg`](https://celeritas-project.github.io/celeritas/dev/dd/dce/ldg.html); [Lei Mao, CUDA Constant Memory (2023)](https://leimao.github.io/blog/CUDA-Constant-Memory).
- NVIDIA forum threads: [Maxwell LDG.E (2015)](https://forums.developer.nvidia.com/t/maxwell-sm-50-instruction-ldg-e/39123), [cache operators (2016)](https://forums.developer.nvidia.com/t/cache-operators/43318), [L1 caching of global loads (2024)](https://forums.developer.nvidia.com/t/how-does-cuda-global-memorys-l1-caching-work/299470), [benefit of LDG (2024)](https://forums.developer.nvidia.com/t/what-is-the-benefit-from-ldg-or-ldg128/277460), [createpolicy examples (2023)](https://forums.developer.nvidia.com/t/how-to-use-createpolicy-ptx-instruction-well-in-cuda-are-there-any-practical-examples-as-reference/247592), [L2 residency in practice (2025)](https://forums.developer.nvidia.com/t/l2-cache-residency-control-ptx-instruction/340814); [accelerated-computing L1 erratum](https://accelerated-computing.academy/fall24/resources/errata/l1-cache/); [Julia Discourse on ldg (2020)](https://discourse.julialang.org/t/improving-cache-behavior-with-ldg/33628).

## ***Related Notes***
---
*Where these loads sit in the hierarchy, and the notes that use them.*

- [[GPU Memory Hierarchy]] — L1, L2 and the persisting window in context.
- [[Constant Memory and the Constant Caches]] — The other read-only path, for uniform access.
- [[Memory Coalescing]] — The access pattern every global load still wants.
- [[Shared Memory and Bank Conflicts]] — The staged alternative for small random tables.
- [[CUDA Memory Model and Atomics]] — Why `.nc` is unsafe for data written during the kernel.
- [[Forward Progress and Inter-Block Synchronization]] — Inter-block flags and why they need L2-coherent loads.
- [[TMA and Asynchronous Copies]] — Bulk copies that bypass L1 and take L2 cache policies.
- [[PTX and SASS]] — Where the qualifiers live and how they show up in SASS.
- [[Triton]] — `cache_modifier` and `eviction_policy` on `tl.load`.
- [[CUTLASS and CuTe]] — L2 policies on TMA loads in Blackwell GEMMs.
- [[Low-Precision Formats - FP8, FP4 and MX]] — The FP4 weights in the worked example.
- [[GPU Microbenchmarking]] — Using `.ca`, `.cg` and `.cv` to isolate cache levels.
- [[Benchmarking GPU Kernels Correctly]] — L2 state between runs decides whether a hint looks useful.
- [[Profiling with Nsight Compute and Nsight Systems]] — L1 and L2 hit rates to check a hint.
- [[MIG and MPS - Sharing a GPU]] — Set-aside limits and cross-tenant cache effects.
- [[Multi-Die GPUs and Locality Domains]] — L2 split across dies.
- [[Embedding Tables and Recommender Data Loading on GPUs]] — Large read-only gathers.
- [[Sparse Linear Algebra on GPUs]] — Read-only index and value arrays with irregular access.
- [[Uniform Registers and the Uniform Datapath]] — How warp-uniform constants reach instructions instead.
- [[Occupancy and Latency Hiding]] — Why reordering loads raises memory-level parallelism.
- [[ROCm and HIP]] — AMD's cache modifiers.
