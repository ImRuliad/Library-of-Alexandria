---
tags:
  - gpu-programming
  - cuda
  - tools
  - microbenchmarking
  - memory-hierarchy
  - performance
  - methodology
status: complete
sources:
  - https://hgpu.org/?p=2165
  - https://www.eecg.utoronto.ca/~moshovos/CUDA08/arx/microbenchmark_report.pdf
  - https://arxiv.org/abs/1509.02308
  - https://arxiv.org/abs/1804.06826
  - https://arxiv.org/abs/1903.07486
  - https://research.spec.org/icpe_proceedings/2022/proceedings/p77.pdf
  - https://arxiv.org/abs/2208.11174
  - https://arxiv.org/abs/2206.02874
  - https://arxiv.org/abs/2402.13499
  - https://arxiv.org/abs/2501.12084
  - https://arxiv.org/abs/2507.10789
  - https://arxiv.org/abs/2512.02189
  - https://crpl.cis.udel.edu/news/ipdps2026/
  - https://arxiv.org/abs/2605.04178
  - https://arxiv.org/abs/2607.19922
  - https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor
  - https://old.chipsandcheese.com/2021/04/16/measuring-gpu-memory-latency/
  - https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/
  - https://github.com/RRZE-HPC/gpu-benches
  - https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/special_registers.html
  - https://forums.developer.nvidia.com/t/questions-about-globaltimer-functionality-accessing-and-configuring/304268
  - https://rocm.docs.amd.com/projects/HIP/en/docs-6.1.2/reference/kernel_language.html
  - https://rocm.docs.amd.com/projects/HIP/en/latest/understand/hardware_implementation.html
  - https://src.rcs.uwaterloo.ca/xref/llvm-project/libc/benchmarks/gpu/timing/amdgpu/timing.h
created: 2026-11-28
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Microbenchmark Versus Benchmark|Microbenchmark Versus Benchmark]]
    - [[#Latency Versus Throughput|Latency Versus Throughput]]
    - [[#The Clocks Inside a Kernel|The Clocks Inside a Kernel]]
    - [[#The Compiler Is the First Adversary|The Compiler Is the First Adversary]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Pointer Chasing for Latency|Pointer Chasing for Latency]]
    - [[#Reading the Latency Curve|Reading the Latency Curve]]
    - [[#Fine-Grained Pointer Chasing for Cache Geometry|Fine-Grained Pointer Chasing for Cache Geometry]]
    - [[#Instruction Latency and Throughput|Instruction Latency and Throughput]]
    - [[#Bandwidth and Little's Law|Bandwidth and Little's Law]]
    - [[#Worked Example: Bytes in Flight on a B200|Worked Example: Bytes in Flight on a B200]]
    - [[#Topology: Which SM Is Near Which Cache|Topology: Which SM Is Near Which Cache]]
    - [[#AMD GPUs: Scalar Caches, Wall Clocks and Small Pages|AMD GPUs: Scalar Caches, Wall Clocks and Small Pages]]
    - [[#How the Big Studies Are Built|How the Big Studies Are Built]]
    - [[#Pitfalls That Produce Wrong Numbers|Pitfalls That Produce Wrong Numbers]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Vendors publish peaks; microbenchmarks reveal the latencies, cache geometries, instruction timings and topology that they don't. Nearly every number a GPU performance model or a hand-tuned kernel relies on, beyond the datasheet, came from someone timing a tiny kernel built to exercise exactly one piece of hardware.*

- **What it is.** A microbenchmark is a kernel so small and so controlled that its run time depends on one hardware property: the latency of one cache level, the issue rate of one instruction, the bandwidth of one path. It measures the machine, not your code ([[Benchmarking GPU Kernels Correctly]] covers timing real kernels).
- **The core tool is pointer chasing.** Each load reads the address of the next load, so loads cannot overlap and the time per step is the latency. Sweeping the array size makes each cache level show up as a plateau; sweeping the stride exposes line sizes and TLB pages. The fine-grained version records every single access and reveals set counts, associativity and non-LRU replacement ([Mei & Chu](https://arxiv.org/abs/1509.02308)).
- **Latency and throughput are two experiments.** A dependent chain on one thread gives latency; many independent operations across warps give throughput. Little's law ties them together: bandwidth equals bytes in flight divided by latency.
- **The compiler and the clock lie unless checked.** `ptxas` can delete or reorder the code you meant to time, so serious studies write PTX or SASS and read the disassembly. `%clock64` counts SM cycles and is not synchronized across SMs; `%globaltimer` is synchronized but updates only about once a microsecond by default ([NVIDIA forums](https://forums.developer.nvidia.com/t/questions-about-globaltimer-functionality-accessing-and-configuring/304268)).
- **The canon.** Wong et al. on GT200 (ISPASS 2010), Mei and Chu's fine-grained P-chase (2014-2016), Citadel's Volta and Turing reports (2018-2019), HKUST's Hopper studies (2024-2025), Delaware's Blackwell papers (2025-2026), Chips and Cheese for AMD and consumer parts, and SemiAnalysis's open B200 suite (Mar 2026).
- **Where it is now (Nov 2026):** B200 is the best-measured data-center GPU (Delaware at IPDPS 2026, SemiAnalysis's open code); DGNA (Jul 2026) mapped the L2 and DRAM NUMA structure inside H100; and microbenchmarks are now the calibration input for analytical GPU models ([[Analytical GPU Performance Models]]).

## ***The Problem***
---
*A programmer or a model needs numbers the vendor never states: how many cycles an L2 hit costs from this SM, how big the L1 really is, how many independent MMAs keep a tensor core busy. The only way to get them is to build an experiment that isolates the one thing you want.*

NVIDIA's programming guide gives sizes and peak rates, but not, for example, the latency of an L2 hit, the L2's replacement policy, the TLB reach, how many SMs share each L2 partition, or how many cycles a `wgmma` takes to complete. Those numbers decide real design choices:

- **Kernel writers** size pipelines from latency. How many stages of [[TMA and Asynchronous Copies|asynchronous copies]] to keep in flight, or how many warps hide a load ([[Occupancy and Latency Hiding]]), follows from load latency and bandwidth.
- **Performance models** need per-level latencies and bandwidths as coefficients ([[Analytical GPU Performance Models]]); simulators need them to match real hardware ([[GPU Architecture Simulators]]).
- **Compiler writers and assembler hackers** need instruction latencies to schedule code and avoid register bank conflicts ([[PTX and SASS]]).
- **Buyers** need achievable, not datasheet, numbers. A B200's STREAM Triad reached about 4.14 TB/s in one study, roughly 52% of its 8 TB/s peak ([Jarmusch & Chandrasekaran](https://arxiv.org/abs/2512.02189)).

The difficulty is that a GPU is built to *hide* exactly these quantities. Thousands of threads overlap their latencies, caches prefetch and hash addresses, clocks change with power, and the compiler rewrites what you wrote. A microbenchmark has to defeat all of that on purpose, then show that it did.

## ***Foundations***
---
*Four ideas carry the rest: a microbenchmark measures hardware rather than code, latency and throughput need different experiments, the in-kernel clocks have specific meanings, and the compiler must be prevented from optimizing your experiment away.*

#### **Microbenchmark Versus Benchmark**

| | Kernel benchmark | Microbenchmark |
|---|---|---|
| Question | How fast is *this kernel*? | What is *this hardware property*? |
| Timer | CUDA events, CUPTI, profilers, outside the kernel | Usually `clock64` inside the kernel, around a few instructions |
| Threads | As many as the real workload uses | Often one thread, then scaled up deliberately |
| Output | A time distribution | A latency in cycles, a rate in bytes or ops per cycle, a size, a policy |
| Main enemy | Cache state, clocks, launch overhead ([[Benchmarking GPU Kernels Correctly]]) | Compiler rewrites, overlap you did not intend, hidden structure (TLB, partitions) |

#### **Latency Versus Throughput**

- **Latency** is how long one operation takes from issue to result. To see it you must stop the hardware from overlapping operations, which means making each one depend on the last.
- **Throughput** is how many operations complete per cycle when nothing waits. To see it you must give the hardware enough independent work: several independent chains per thread (instruction-level parallelism, ILP) and enough warps per SM (thread-level parallelism).

The same instruction gives two answers. On Ampere, a dependent `add.u32` takes 4 cycles but independent ones issue every 2 ([Abdelkhalik et al.](https://arxiv.org/abs/2208.11174)). Delaware's Blackwell paper reports the same split as "true" (dependent) and "completion" (independent) latency ([Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789)).

#### **The Clocks Inside a Kernel**

| Clock | What it counts | Good for | Watch out for |
|---|---|---|---|
| `%clock` / `clock()` | 32-bit SM cycle counter | Short intervals | Wraps around; on GT200 it ticked at half the shader clock and was per-TPC ([Wong et al. report](https://www.eecg.utoronto.ca/~moshovos/CUDA08/arx/microbenchmark_report.pdf)) |
| `%clock64` / `clock64()` | 64-bit SM cycle counter (sm_35+) ([CCCL](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/special_registers.html)) | Latencies in cycles | Not synchronized across SMs; cycles change length when the clock changes |
| `%globaltimer` | Nanosecond timer shared by all SMs (sm_35+) | Ordering events across SMs | Default "resolution is 32ns with update every µs"; profilers force updates every 32 ns ([NVIDIA forums](https://forums.developer.nvidia.com/t/questions-about-globaltimer-functionality-accessing-and-configuring/304268)) |
| HIP `clock64()` | AMD shader cycle counter | Cycles on AMD | Documented as not working properly on RDNA3 ([HIP docs](https://rocm.docs.amd.com/projects/HIP/en/docs-6.1.2/reference/kernel_language.html)) |
| HIP `wall_clock64()` | AMD constant-frequency counter | Time on AMD | Rate is per device; read `hipDeviceAttributeWallClockRate` (kHz) ([HIP docs](https://rocm.docs.amd.com/projects/HIP/en/docs-6.1.2/reference/kernel_language.html)) |

Reading the clock is itself an instruction with a cost. Studies measure it and subtract it: about 28 cycles on GT200 ([Wong et al. report](https://www.eecg.utoronto.ca/~moshovos/CUDA08/arx/microbenchmark_report.pdf)), about 2 on Ampere ([Abdelkhalik et al.](https://arxiv.org/abs/2208.11174)), 2 on H100 and 1 on the RTX 5080 ([Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789)).

To turn cycles into time, divide by the SM clock in GHz:

$$t_{\text{ns}} = \frac{\text{cycles}}{f_{\text{GHz}}}$$

*In plain words: a cycle count only becomes nanoseconds once you know the clock it was counted at.* For example, 656 cycles at an SM clock of 1.6 GHz is $656 / 1.6 = 410$ ns, but the same 656 cycles at 1.98 GHz is 331 ns. Cycle counts compare architectures fairly at the hardware level; nanoseconds are what a program actually waits. Chips and Cheese reports nanoseconds; most academic papers report cycles.

#### **The Compiler Is the First Adversary**

A loop that loads a value and never uses it will be deleted. A timer read can be moved past the load it was meant to bracket. Independent instructions you meant to time back to back can be interleaved with others. The standard defenses:

- **Make results observable.** Write the final value to global memory, so the chain cannot be dropped.
- **Create true dependencies.** Each operation consumes the previous result (pointer chasing does this for loads).
- **Write at a lower level.** Delaware writes its Blackwell microbenchmarks in PTX "to prevent compile-time optimization" and then checks that the SASS still matches ([Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789)); Citadel went further and read and rewrote SASS directly ([Jia et al., 2018](https://arxiv.org/abs/1804.06826)).
- **Read the disassembly.** `cuobjdump -sass` or `nvdisasm` shows what actually runs. Abdelkhalik et al. traced SASS at run time to confirm the compiler added no instructions to their timed region ([Abdelkhalik et al.](https://arxiv.org/abs/2208.11174)).

LLVM's GPU libc benchmarks show the same care on AMD: a `volatile` input so the compiler "will not constant propagate it and remove the profiling region", an empty `asm` that pins the start timestamp, an instruction that consumes the result so the region cannot close early, and `noinline` because inlining "will disturb the very delicate balance of hard-coded dependencies" ([LLVM libc timing.h](https://src.rcs.uwaterloo.ca/xref/llvm-project/libc/benchmarks/gpu/timing/amdgpu/timing.h)).

## ***How We Got Here***
---
*GPU microbenchmarking borrowed the pointer chase from CPU research, then had to reinvent it because GPU caches break the CPU's assumptions. Each new NVIDIA generation since Volta has had its own "dissecting" paper, and since 2024 the frontier has moved to async units, tensor memory and on-chip NUMA.*

```mermaid
timeline
    title GPU microbenchmarking
    section CPU roots
        1992 : Saavedra-style pointer chase infers cache size and line from average latency
    section First GPU studies
        2010 : Wong et al. dissect GT200 at ISPASS, TLBs, constant and instruction caches
        2014-2016 : Mei and Chu fine-grained P-chase, Fermi, Kepler, Maxwell
    section Dissecting reports
        2018 : Citadel dissects Volta, SASS encoding and register banks
        2019 : Citadel dissects Turing
        2021 : Chips and Cheese OpenCL latency tests across vendors
        2022 : Ampere instruction latencies, tensor core PTX mma, ICPE parallelism-aware suite
    section Async era
        2024 : HKUST dissects Hopper, wgmma, DSM, TMA
        2024 : Chips and Cheese tests MI300X
        2025 : Delaware dissects consumer Blackwell
    section Blackwell and NUMA
        Mar 2026 : SemiAnalysis open B200 suite, tcgen05 and TMA sweeps
        May 2026 : Delaware B200 paper at IPDPS 2026
        Jul 2026 : DGNA maps L2 and DRAM NUMA inside H100
```

- **CPU roots.** The classic method infers cache parameters from *average* latency over many accesses at a given size and stride. It assumes equal-sized sets, address bits that pick the set directly, and LRU replacement ([Mei & Chu](https://arxiv.org/abs/1509.02308), describing Saavedra 1992 and Wong 2010).
- **GT200 (2010).** Henry Wong and colleagues at Toronto built a CUDA suite for the GTX 280 that exposed "undocumented features that impact program performance and correctness" ([ISPASS 2010 abstract](https://hgpu.org/?p=2165)): three levels of constant and instruction cache, two TLB levels with 512 KB pages, about 441-cycle global loads, and shared-memory loads near 38 cycles where the documentation implied about 2 ([report](https://www.eecg.utoronto.ca/~moshovos/CUDA08/arx/microbenchmark_report.pdf)).
- **Fine-grained P-chase (2014-2016).** On Kepler's texture cache, two classic methods disagreed about the line size (128 bytes vs 32). Xinxin Mei and Xiaowen Chu concluded that averages mislead on GPU caches and timed every access instead. They found non-LRU L1 and L2 replacement, L2 TLBs with unequal sets (one set of 17 entries plus six of 8), and texture caches indexed for 2D locality ([Mei & Chu](https://arxiv.org/abs/1509.02308)).
- **Citadel's reports (2018-2019).** Zhe Jia, Marco Maggioni and colleagues on Citadel's HPC team decoded Volta's instruction encoding, measured every cache level and TLB, and showed register bank conflicts by rewriting machine code ([Jia et al., 2018](https://arxiv.org/abs/1804.06826)), then repeated the study for Turing ([Jia et al., 2019](https://arxiv.org/abs/1903.07486)).
- **Ampere and tensor cores (2022).** Abdelkhalik et al. measured per-instruction latencies through PTX ([arXiv 2208.11174](https://arxiv.org/abs/2208.11174)); Sun et al. measured tensor cores through the PTX `mma` interface rather than WMMA, including their numerical behavior ([arXiv 2206.02874](https://arxiv.org/abs/2206.02874)); van Stigt et al. scaled single-thread tests up to SMs and whole GPUs to isolate contention and scheduling ([ICPE '22](https://research.spec.org/icpe_proceedings/2022/proceedings/p77.pdf)).
- **Hopper (2024-2025).** HKUST's group benchmarked Hopper against Ada and Ampere, covering DPX instructions, distributed shared memory and FP8 tensor cores ([Luo et al., 2024](https://arxiv.org/abs/2402.13499)), then extended it with `wgmma`, TMA and partitioned-L2 latency ([Luo et al., 2025](https://arxiv.org/abs/2501.12084)).
- **Blackwell and beyond (2025-2026).** See [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*Every microbenchmark follows one pattern: pick one hardware property, write a kernel whose time depends only on it, sweep a parameter until the property shows up as a step or a plateau, and check the disassembly and the clock before believing the number.*

```mermaid
flowchart LR
    Q["Pick one property<br/>(L2 latency, MMA rate, line size)"] --> K["Write the kernel<br/>dependent chain or independent work"]
    K --> S["Check SASS<br/>nothing removed or reordered"]
    S --> W["Sweep a parameter<br/>size, stride, ILP, warps, SMs"]
    W --> T["Time with clock64<br/>subtract timer overhead"]
    T --> C["Plot the curve<br/>find steps and plateaus"]
    C --> I["Infer the property<br/>and cross-check against specs"]
    I -. surprise .-> K
```

#### **Pointer Chasing for Latency**

The host fills an array so that each element holds the index of the next one to visit. The kernel follows the chain:

```cuda
__global__ void chase(const uint32_t* __restrict__ next, int steps,
                      uint64_t* out_cycles, uint32_t* out_sink) {
    uint32_t j = 0;
    for (int i = 0; i < steps; ++i) j = next[j];   // warm-up lap
    uint64_t t0 = clock64();
    for (int i = 0; i < steps; ++i) j = next[j];   // timed lap
    uint64_t t1 = clock64();
    *out_cycles = t1 - t0;
    *out_sink   = j;                                // keep the chain alive
}
// launch: chase<<<1, 1>>>(d_next, steps, d_cycles, d_sink);
```

- **Line 1-2:** one array of indices, a step count, and two outputs: the cycle count and the final index.
- **Line 3:** start at element 0.
- **Line 4:** one untimed lap. It brings the working set into whatever cache can hold it, so the timed lap sees the steady state (Wong et al. discard the first iteration for the same reason).
- **Line 5 and 7:** read the SM cycle counter before and after.
- **Line 6:** the timed lap. The address of each load *is* the result of the previous load, so the hardware cannot start load $i+1$ until load $i$ returns. Time per step is the latency.
- **Line 9:** writing `j` out makes the chain observable, so the compiler cannot delete it.
- **Launch:** one block of one thread. No other warp exists to hide latency or contend for the cache.

The latency per access is then

$$L = \frac{(t_1 - t_0) - c_{\text{clock}}}{\text{steps}}$$

*In plain words: total cycles, minus the cost of reading the clock, divided by the number of loads.* With 1,000,000 steps and 656,000,000 cycles, $L \approx 656$ cycles; subtracting a 2-cycle clock read changes nothing at this scale, which is why long chains are preferred over short ones.

Two knobs shape what the chain measures:

- **Array size** chooses the level. An array that fits in L1 measures L1; one bigger than L2 measures DRAM.
- **Stride and order** choose what the hardware can guess. A fixed stride lets prefetchers help and gives line-size information; a random permutation defeats prefetching but scatters accesses across pages, adding TLB misses. Chips and Cheese used a 4 KB stride on MI300X and noted it did not fill L1 and L2 because of conflict misses ([Chips and Cheese, 2024](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/)).

Cache operators pick the path on NVIDIA: `ld.ca` caches in L1, `ld.cg` caches only in L2, `ld.cv` bypasses caches ([[Read-Only Data Cache and Load Cache Hints]]); Abdelkhalik et al. used exactly these to isolate L1, L2 and DRAM on Ampere ([arXiv 2208.11174](https://arxiv.org/abs/2208.11174)). They are not foolproof: the DGNA authors argue intrinsics such as `__ldcg` can mislead on A100 and instead warm L2 from one SM and measure from another, since each SM's L1 is private ([Liu et al., 2026](https://arxiv.org/abs/2607.19922)).

#### **Reading the Latency Curve**

Plot latency against array size and the hierarchy appears as plateaus. Measured load-to-use latencies on an H800 PCIe (Hopper), in cycles, from HKUST's study ([Luo et al., 2025](https://arxiv.org/abs/2501.12084)):

```mermaid
xychart-beta
    title "H800 PCIe load latency by level (cycles)"
    x-axis ["Shared", "L1", "L2 near hit", "L2 far hit", "Global (avg)", "L2 far miss"]
    y-axis "Cycles" 0 --> 800
    bar [29, 32, 258, 414, 656, 744]
```

The same kind of measurement across generations:

| GPU | L1 hit | L2 hit | Beyond L2 | Source |
|---|---|---|---|---|
| GTX 280 (GT200, 2008) | no data cache | no data cache | ~441 | [Wong et al. report](https://www.eecg.utoronto.ca/~moshovos/CUDA08/arx/microbenchmark_report.pdf) |
| V100 (Volta) | ~28 | ~193 | ~375 (TLB hit), ~1029 (TLB miss) | [Jia et al., 2018](https://arxiv.org/abs/1804.06826) |
| A100 (Ampere) | ~33 | ~200 | ~290 | [Abdelkhalik et al.](https://arxiv.org/abs/2208.11174) |
| H800 PCIe (Hopper) | ~32 | ~265-502 | ~656 | [Luo et al., 2025](https://arxiv.org/abs/2501.12084) |
| H100 PCIe (Hopper) | ~30-40 | ~273 | ~659 | [Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789) |
| RTX 5080 (GB203) | ~30-40 | ~358 | ~877 | [Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789) |

What the table teaches is as much about method as hardware:

- **L1 has stayed near 30 cycles since Volta**, while L2 and DRAM latency have grown as chips and L2s got bigger.
- **"L2 latency" is not one number on partitioned L2s.** HKUST's average-based chase gave a wide range on A100 and H800; the fine-grained version with K-means clustering separated near hits, far hits, near misses and far misses (on H800: about 258, 414, 556 and 744 cycles) ([Luo et al., 2025](https://arxiv.org/abs/2501.12084)).
- **Different studies of "the same" GPU differ** because of the variant (PCIe vs SXM, H100 vs H800), the access path, the stride, and whether TLB misses are included. Compare numbers within one study, not across them.
- **The TLB is a level too.** On V100 an L2 miss costs about 375 cycles if the TLB hits and about 1,029 if it misses ([Jia et al., 2018](https://arxiv.org/abs/1804.06826)). A chase that walks across many pages measures TLB reach as much as DRAM.

#### **Fine-Grained Pointer Chasing for Cache Geometry**

Averages hide structure. Mei and Chu's fix was to keep every access's latency ([Mei & Chu](https://arxiv.org/abs/1509.02308)):

```cuda
__shared__ uint32_t s_idx[N];
__shared__ uint32_t s_lat[N];
uint32_t j = start;
for (int i = 0; i < N; ++i) {
    uint32_t t0 = clock();
    j = next[j];
    s_idx[i] = j;          // uses j, so the load must finish before t1
    uint32_t t1 = clock();
    s_lat[i] = t1 - t0;
}
// afterwards, copy s_idx and s_lat to global memory
```

- **Lines 1-2:** results go to shared memory, which does not pass through the data cache under test, so recording does not disturb it.
- **Lines 5-9:** each iteration times exactly one load. Storing `j` before reading the second clock forces the load to complete first; without that dependency, the clock could be read while the load is still in flight.
- **After the loop:** each entry is now labeled hit or miss by its latency.

From the per-access record they infer each parameter by a targeted sweep ([Mei & Chu](https://arxiv.org/abs/1509.02308)):

| Parameter | Experiment | Signal |
|---|---|---|
| Capacity | Grow the array with a one-element stride | Largest size where every access hits |
| Line size | Grow one element past capacity | Where the miss count jumps |
| Sets and ways | Stride of one line, grow one line at a time | Pattern of which accesses miss |
| Replacement | Overflow one set by one line | If misses don't repeat periodically, not LRU |
| TLB | Page-sized strides, grow the page count | Piecewise rise reveals unequal sets |

Their findings show why the method matters: Fermi's L1 is non-LRU with one way replaced about three times as often as the others; the L2 TLB has one 17-entry set and six 8-entry sets; L2 prefetches from DRAM ([Mei & Chu](https://arxiv.org/abs/1509.02308)). None of that is visible in an average. Citadel used the same fine-grained chase for Volta's caches and TLBs ([Jia et al., 2018](https://arxiv.org/abs/1804.06826)).

#### **Instruction Latency and Throughput**

For an arithmetic instruction, build a dependent chain for latency and independent chains for throughput:

```cuda
__global__ void fma_latency(float* out, float a, float b, int n, uint64_t* cyc) {
    float x = out[threadIdx.x];
    uint64_t t0 = clock64();
    #pragma unroll 64
    for (int i = 0; i < n; ++i) x = fmaf(x, a, b);   // each FMA waits for the last
    uint64_t t1 = clock64();
    out[threadIdx.x] = x;  cyc[threadIdx.x] = t1 - t0;
}
```

- **Line 2:** load `x` from memory so the compiler cannot compute the chain at compile time.
- **Line 5:** each `fmaf` uses the previous `x`, so cycles divided by `n` is the dependent latency. The unroll removes loop overhead from the timed region.
- **Line 7:** storing `x` keeps the chain alive.
- **For throughput,** keep 4 to 8 independent accumulators per thread (ILP) and launch many warps per SM, then count operations per cycle per SM. Check the SASS for a clean run of `FFMA` with nothing else in the loop.

Fixed-latency instructions can also be timed by removing stall cycles until the result becomes wrong: Citadel lowered the producer's encoded stall count until the consumer read a stale value, which gives the exact pipeline depth ([Jia et al., 2018](https://arxiv.org/abs/1804.06826)).

Tensor-core instructions need both sweeps, because one warp cannot saturate them. On A100, `mma.m16n8k16` has about 25 cycles of completion latency and reaches about 1,000 FMA per cycle per SM (the vendor figure is 1,024) only with about 8 warps at ILP 2 or more, or 4 warps at ILP 3 ([Sun et al.](https://arxiv.org/abs/2206.02874)). Hopper's `wgmma` m64n256k16 takes about 128 cycles at N = 256, and dense FP16 reached about 728 TFLOPS on H800 with zero-filled inputs; random inputs pushed power to the 350 W limit and lowered the clock ([Luo et al., 2025](https://arxiv.org/abs/2501.12084)). On B200, Delaware measured single `tcgen05.mma` latency of about 11.0-11.4 cycles across tile sizes ([Jarmusch & Chandrasekaran](https://arxiv.org/abs/2512.02189)), while SemiAnalysis found four in-flight MMAs reach only 78-80% of speed-of-light, M = 64 tiles at most 50% of peak on one SM, and M = 128 near 100% ([Chen & Patel](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)). For an asynchronous instruction issued by one thread, "latency" depends on exactly which completion event you wait for, so compare such numbers only within a study. Because throughput depends on clocks, HKUST computed tensor throughput from wall-clock time rather than cycles ([Luo et al., 2025](https://arxiv.org/abs/2501.12084)).

#### **Bandwidth and Little's Law**

Bandwidth microbenchmarks invert the latency experiment: many threads, independent and coalesced loads ([[Memory Coalescing]]), wide vector types (`float4`), and a buffer sized to the level under test. RRZE's `gpu-cache` grows a buffer to target L1 and then L2; `gpu-l2-cache` excludes L1; `gpu-stream` measures DRAM across occupancy levels ([gpu-benches](https://github.com/RRZE-HPC/gpu-benches)).

How much parallelism is "enough" follows from Little's law:

$$\text{bytes in flight} = \text{bandwidth} \times \text{latency}$$

*In plain words: to keep a pipe full, you need as much data travelling through it as the pipe delivers during one round trip.* A bandwidth sweep that plots throughput against bytes in flight per SM rises linearly, then flattens. The knee tells you the latency under load; the plateau is the achievable bandwidth. Latency also grows as the pipe fills, so the knee is softer than the formula suggests.

#### **Worked Example: Bytes in Flight on a B200**

SemiAnalysis measured `cp.async` (LDGSTS) copies on a B200: plotting "throughput versus bytes-in-flight per SM", throughput saturates "at around 6.6 TB/s at 32 KiB in flight", with "a baseline latency of ~600 nanoseconds" that "nearly doubles after 8 KiB in flight" ([Chen & Patel](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)). Their tentative floorsweeping map (one GPC split is "still just a guess") gives 39 + 35 = 74 enabled TPCs, so 148 SMs.

With 32 KiB in flight on each of 148 SMs, Little's law gives the latency at the plateau:

$$L = \frac{148 \times 32{,}768\ \text{B}}{6.6 \times 10^{12}\ \text{B/s}} = \frac{4.85\ \text{MB}}{6.6\ \text{TB/s}} \approx 735\ \text{ns}$$

That is about 1.2 times the unloaded 600 ns, consistent with latency rising as queues fill. Turned around, it is the design rule a kernel writer uses: with about 600-700 ns of latency, an SM needs roughly 25-32 KiB of loads in flight to share a 6.6 TB/s pipe, which is why Blackwell kernels run deep multistage pipelines through [[TMA and Asynchronous Copies|TMA]] and [[Warp Specialization|producer warps]] rather than relying on occupancy alone. (This cross-check is ours, built on SemiAnalysis's numbers; their full write-up is partly paywalled.)

#### **Topology: Which SM Is Near Which Cache**

Large GPUs are not uniform. Two techniques map their layout:

- **Pin the measurement to an SM.** Launch many single-warp blocks, read `%smid` in each, and keep only the measurement from the SM you want ([Liu et al., 2026](https://arxiv.org/abs/2607.19922)). SemiAnalysis read `%smid` from clusters of different sizes to infer which SMs share a GPC, and built an SM-to-L2 latency matrix with pointer chases ([Chen & Patel](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)).
- **Separate data placement from access.** Warm the data from one SM, read it from another. DGNA used this, plus Gaussian-mixture filtering of outliers (DRAM refresh, TLB misses) and K-means clustering of latency vectors, to group SMs by the L2 and DRAM nodes they are near ([Liu et al., 2026](https://arxiv.org/abs/2607.19922)).

What those maps found ([Liu et al., 2026](https://arxiv.org/abs/2607.19922); [Chen & Patel](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)):

| GPU | Local L2 hit | Remote L2 hit | Local DRAM | Remote DRAM | Other |
|---|---|---|---|---|---|
| A100 | 218 | 379 | 385 | 546 | SMs split unevenly, 46 and 62, across DRAM nodes |
| H100 SXM5 | 295 | 470 | 554 | 728 | ~32-cycle sub-NUMA gap; even 66/66 split |
| RTX 5090 | one L2 partition | | ~922 | | no NUMA split |
| B200 | | ~300 cycles extra across dies | | | GPC map suggests uneven floorsweeping per die |

All in cycles. DGNA also found that L2 nodes behave like first-touch: the latency you see depends on which SM touched the data first, so a microbenchmark that warms and reads from the same SM measures the best case ([Liu et al., 2026](https://arxiv.org/abs/2607.19922)).

#### **AMD GPUs: Scalar Caches, Wall Clocks and Small Pages**

The method carries over to AMD with different traps:

- **Timers.** `clock64()` counts shader cycles; `wall_clock64()` counts at a constant, per-device frequency read through `hipDeviceAttributeWallClockRate` ([HIP docs](https://rocm.docs.amd.com/projects/HIP/en/docs-6.1.2/reference/kernel_language.html)). Use the wall clock for time, the cycle counter for pipeline depth.
- **Two load paths.** Each CU has a vector L1 for per-lane loads, while a scalar data cache shared by several CUs "caches data that is uniform across a warp" (kernel arguments, uniform constants) ([HIP hardware implementation](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/hardware_implementation.html)). A pointer chase run by one lane can be compiled to scalar loads, so check the ISA (`s_load` versus `global_load`) to know which cache you measured.
- **TLB reach.** MI300X uses 4 KB pages in Chips and Cheese's tests; a latency jump at 64 MB suggested about 16,384 TLB entries per XCD, and a TLB miss cost about 47.1 ns. They split the chase across workgroups to widen TLB coverage before measuring Infinity Cache, which came out around 218 ns, with 11.9 TB/s measured against 17 TB/s theoretical ([Chips and Cheese, 2024](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/)).
- **Portable suites.** RRZE's `gpu-` benchmarks build for HIP through `hipify-perl` and report results for MI100, MI210 and MI300X next to V100, A100 and H100 ([gpu-benches](https://github.com/RRZE-HPC/gpu-benches)).

See [[ROCm and HIP]] and [[AMD MI300A and APU Programming]] for the programming side.

#### **How the Big Studies Are Built**

| Study | Level written at | Timer | Strengths | Limits |
|---|---|---|---|---|
| Wong et al. (Toronto, 2010) | CUDA, checked with the `decuda` disassembler | `clock()` | First full map of a GPU; constant and instruction caches | One GPU; average-based chase |
| Mei & Chu (HKBU, 2014-2016) | CUDA, single thread | `clock()` per access | Cache sets, replacement, TLB structure | Fermi to Maxwell |
| Citadel (2018-2019) | SASS, read and rewritten | `CS2R` clock reads | Encoding, stall counts, register banks | Two generations; manual effort |
| HKUST (2024-2025) | CUDA and PTX, SASS checked | `clock64`, wall time for tensor throughput | `wgmma`, TMA, DSM, partitioned L2 | Hopper H800 (PCIe), not H100 SXM |
| Delaware (2025-2026) | PTX, SASS checked | `%clock64` | Consumer and B200 Blackwell, tcgen05, decompression engine | Code withheld during review; table inconsistencies noted below |
| Chips and Cheese (2021-) | Mostly OpenCL | Wall time, ns | Cross-vendor, consumer and data-center | Cannot reach every cache path (OpenCL skips Nvidia's texture L1 on Maxwell and Pascal) |
| SemiAnalysis (2026) | PTX, SASS checked, NCU | Cycles and wall time | Open B200 code; parameter sweeps after real kernels | Partly paywalled write-up |

Sources: [Wong et al. report](https://www.eecg.utoronto.ca/~moshovos/CUDA08/arx/microbenchmark_report.pdf), [Mei & Chu](https://arxiv.org/abs/1509.02308), [Jia et al., 2018](https://arxiv.org/abs/1804.06826), [Luo et al., 2025](https://arxiv.org/abs/2501.12084), [Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789), [Jarmusch & Chandrasekaran](https://arxiv.org/abs/2512.02189), [Chips and Cheese, 2021](https://old.chipsandcheese.com/2021/04/16/measuring-gpu-memory-latency/), [Chen & Patel](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor).

#### **Pitfalls That Produce Wrong Numbers**

| Pitfall | Symptom | Defense |
|---|---|---|
| Compiler removes or reorders the timed code | Impossibly low latency | Dependencies, observable results, PTX or SASS, read the disassembly |
| Timer overhead not subtracted | Short chains look slow | Time an empty region; use long chains |
| Cycles mistaken for time | Wrong cross-GPU comparisons | Record the clock; report both units |
| First-run effects | One run much slower | Warm-up lap; Delaware excluded first runs on GB203 ([Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789)) |
| TLB misses mixed into cache latency | Extra step that moves with stride, not size | Page-aware strides; separate TLB sweeps |
| Prefetchers | Latency too low for large arrays | Random permutations within the working set |
| Partitioned L2 and NUMA | Bimodal latencies averaged into a meaningless middle | Fine-grained timing, clustering, per-SM pinning |
| Input values and power | Tensor throughput drops with random data | Report data distribution and clocks ([Luo et al., 2025](https://arxiv.org/abs/2501.12084)) |
| Wrong instruction actually ran | e.g. FP4 MMA fell back to a different SASS op unless block scaling with ue8m0 was used ([Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789)) | Read the SASS for every variant |
| Unexplained derived numbers | Fractional cycle counts, mismatched tables | Publish code and raw data; cross-check against peaks |

The last row is not hypothetical. The Delaware B200 paper reports FP4 throughput as 3,850 TFLOPS in one table and 7,700 in another, and the consumer-Blackwell paper gives MMA "completion latency" values like 1.21 cycles without saying how they were derived ([Jarmusch & Chandrasekaran](https://arxiv.org/abs/2512.02189); [Jarmusch et al., 2025](https://arxiv.org/abs/2507.10789)). Numbers from papers whose code is not public are best treated as leads to re-measure.

## ***Where It Is Now***
---
*As of November 2026, B200 is the most thoroughly microbenchmarked data-center GPU, NUMA inside a single GPU has been mapped for the first time, and microbenchmarks have become the calibration layer for performance models rather than an end in themselves.*

- **B200 in the peer-reviewed literature.** Delaware's "Microbenchmarking NVIDIA's Blackwell Architecture" was presented at IPDPS 2026 in May ([UD CRPL](https://crpl.cis.udel.edu/news/ipdps2026/)). It measures tcgen05 latency (about 11 cycles against 32-128 for Hopper `wgmma`), throughput by precision, TMEM organization (256 KB per SM, 512 columns by 128 lanes) and the decompression engine, but leaves cross-die latency to future work and had not released code as of its March 2026 revision ([arXiv 2512.02189](https://arxiv.org/abs/2512.02189)).
- **B200 in open code.** SemiAnalysis's March 2026 study is the most detailed public sweep of TMA versus `cp.async`, TMA multicast, DSMEM, 1-SM versus 2-SM `tcgen05` MMAs, and the GPC map, and its benchmarks are released as `SemiAnalysisAI/microbench-blackwell` ([Chen & Patel](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)). It measured about 300 extra cycles of L2 latency across the two dies.
- **NUMA inside one GPU.** DGNA (NUS and HKUST-GZ, July 2026) is, by its authors' account, the first detailed map of the GPU memory subsystem's NUMA structure: A100 and H100 have L2 and DRAM NUMA gaps of about 160-175 cycles, H100 adds a sub-NUMA layer, and L2 placement looks first-touch. The authors say DGNA will be open-sourced ([arXiv 2607.19922](https://arxiv.org/abs/2607.19922)).
- **Microbenchmarks feed models.** Delaware's May 2026 analytical models tie each coefficient to a microbenchmark (TMEM bandwidth, TMA latency versus tile size, mbarrier latency on B200; cache bandwidths and MFMA throughput on MI300A), reaching 1.33% mean error on 21 B200 kernels against 96.1% for a naive roofline, but much larger errors on full applications and when ported to other GPUs by parameters alone ([arXiv 2605.04178](https://arxiv.org/abs/2605.04178)). See [[Analytical GPU Performance Models]].
- **AMD's newest parts lag in public data.** Detailed public microbenchmarks still center on MI300X and MI300A ([Chips and Cheese, 2024](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/)); in this run's search, 2026 comparisons of MI355X against B200 were inference-level studies rather than cache and instruction microbenchmarks.
- **Suites.** RRZE's `gpu-benches` remains the most convenient portable baseline for NVIDIA and AMD data-center GPUs (last indexed push February 2025) ([gpu-benches](https://github.com/RRZE-HPC/gpu-benches)).

## ***Trade-offs & Open Problems***
---
*A microbenchmark buys precision by giving up realism, and the hardware is moving faster than the people measuring it. The open problems are about async units, multi-die chips, reproducibility, and how far isolated numbers transfer to real kernels.*

- **Isolation versus interaction.** One thread chasing pointers measures an idle machine. Real kernels load L2 from 148 SMs at once, and latency under load can be double the unloaded figure ([Chen & Patel](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)). van Stigt et al. found contention on Turing and Ampere with as few as two blocks ([ICPE '22](https://research.spec.org/icpe_proceedings/2022/proceedings/p77.pdf)).
- **Async units resist simple definitions.** `wgmma`, TMA and `tcgen05` are issued once and complete later through barriers. "Latency" depends on what you wait for (issue, commit, mbarrier arrival), so studies disagree for reasons of definition, not hardware.
- **Multi-die and NUMA.** B200 has two dies; DGNA shows NUMA even inside a single H100 die. A latency without "from which SM, to which data, first touched by whom" is incomplete ([Liu et al., 2026](https://arxiv.org/abs/2607.19922)). The published B200/B300 die-crossing numbers, and why they disagree, are collected in [[Multi-Die GPUs and Locality Domains]].
- **Reproducibility.** Several 2025-2026 papers withheld code during double-blind review, and some contain inconsistent tables. Open suites (SemiAnalysis, RRZE) and raw-data releases are what let others check.
- **Every generation starts from zero.** Undocumented structure has to be rediscovered for each architecture, and simulators lack machine descriptions for new GPUs until someone does ([[GPU Architecture Simulators]]).
- **Clocks and power.** Cycle counts are stable across clocks, wall time is not, and tensor throughput depends on input data through power ([Luo et al., 2025](https://arxiv.org/abs/2501.12084); [[GPU Power, Thermals and Power Smoothing]]).
- **Transfer to real kernels.** Models built from microbenchmarks fit the microbenchmarks far better than full applications ([arXiv 2605.04178](https://arxiv.org/abs/2605.04178)). The missing pieces are usually overlap, contention and scheduling, which isolated tests deliberately remove.

## ***Resources***
---
*Read Wong et al. and Mei and Chu for the method, Citadel for how far careful work can go, then the HKUST, Delaware and SemiAnalysis studies for current hardware. RRZE's gpu-benches is the easiest code to start from.*

**Foundational papers**
- [Demystifying GPU Microarchitecture through Microbenchmarking](https://hgpu.org/?p=2165): Wong, Papadopoulou, Sadooghi-Alvandi, Moshovos (Toronto), ISPASS 2010; full [technical report](https://www.eecg.utoronto.ca/~moshovos/CUDA08/arx/microbenchmark_report.pdf).
- [Dissecting GPU Memory Hierarchy through Microbenchmarking](https://arxiv.org/abs/1509.02308): Mei and Chu (HKBU), 2014-2016. The fine-grained P-chase.
- [Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking](https://arxiv.org/abs/1804.06826): Jia, Maggioni, Staiger, Scarpazza (Citadel), Apr 2018.
- [Dissecting the NVidia Turing T4 GPU via Microbenchmarking](https://arxiv.org/abs/1903.07486): Jia, Maggioni, Smith, Scarpazza (Citadel), Mar 2019.

**Generation studies**
- [Demystifying the Nvidia Ampere Architecture through Microbenchmarking and Instruction-level Analysis](https://arxiv.org/abs/2208.11174): Abdelkhalik et al. (NMSU, LANL), 2022.
- [Dissecting Tensor Cores via Microbenchmarks](https://arxiv.org/abs/2206.02874): Sun et al. (TU Eindhoven, PNNL), 2022.
- [Isolating GPU Architectural Features Using Parallelism-Aware Microbenchmarks](https://research.spec.org/icpe_proceedings/2022/proceedings/p77.pdf): van Stigt, Swatman, Varbanescu (Amsterdam), ICPE '22.
- [Benchmarking and Dissecting the Nvidia Hopper GPU Architecture](https://arxiv.org/abs/2402.13499): Luo et al. (HKUST-GZ), Feb 2024.
- [Dissecting the NVIDIA Hopper Architecture through Microbenchmarking and Multiple Level Analysis](https://arxiv.org/abs/2501.12084): Luo et al., Jan 2025.
- [Dissecting the NVIDIA Blackwell Architecture with Microbenchmarks](https://arxiv.org/abs/2507.10789): Jarmusch, Graddon, Chandrasekaran (Delaware), Jul 2025. RTX 5080 vs H100.
- [Microbenchmarking NVIDIA's Blackwell Architecture](https://arxiv.org/abs/2512.02189): Jarmusch and Chandrasekaran (Delaware), IPDPS 2026. B200 vs H200.
- [DGNA: Dissecting GPU NUMA Architecture through Microbenchmarking and Data Analysis](https://arxiv.org/abs/2607.19922): Liu, Chen, Carlson, Jul 2026.
- [Microbenchmark-Driven Analytical Performance Modeling Across Modern GPU Architectures](https://arxiv.org/abs/2605.04178): Jarmusch and Chandrasekaran, 2026.

**Practitioner write-ups**
- [Dissecting Nvidia Blackwell: Tensor Cores, PTX Instructions, SASS](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor): Chen and Patel (SemiAnalysis), Mar 2026. Partly paywalled; code released.
- [Measuring GPU Memory Latency](https://old.chipsandcheese.com/2021/04/16/measuring-gpu-memory-latency/): clamchowder (Chips and Cheese), Apr 2021.
- [Testing AMD's Giant MI300X](https://old.chipsandcheese.com/2024/06/25/testing-amds-giant-mi300x/): Chips and Cheese, Jun 2024.

**Tools and reference**
- [RRZE-HPC gpu-benches](https://github.com/RRZE-HPC/gpu-benches): latency, cache, stride, STREAM, launch-overhead and roofline benchmarks for CUDA and HIP.
- [CCCL PTX special registers](https://nvidia.github.io/cccl/unstable/libcudacxx/ptx/instructions/special_registers.html): `%clock`, `%clock64`, `%globaltimer`.
- [NVIDIA forum on `%globaltimer`](https://forums.developer.nvidia.com/t/questions-about-globaltimer-functionality-accessing-and-configuring/304268): update rate and resolution.
- [HIP C++ language extensions](https://rocm.docs.amd.com/projects/HIP/en/docs-6.1.2/reference/kernel_language.html): `clock64` and `wall_clock64`.
- [HIP hardware implementation](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/hardware_implementation.html): AMD scalar and vector L1 caches.
- [LLVM libc GPU timing (AMDGPU)](https://src.rcs.uwaterloo.ca/xref/llvm-project/libc/benchmarks/gpu/timing/amdgpu/timing.h): keeping the compiler from moving a timed region.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[Benchmarking GPU Kernels Correctly]] — Timing real kernels; this note measures the hardware underneath them.
- [[Analytical GPU Performance Models]] — The biggest consumer of microbenchmark numbers.
- [[GPU Architecture Simulators]] — Simulators whose machine descriptions come from microbenchmarks.
- [[GPU Memory Hierarchy]] — The levels that pointer chases measure.
- [[PTX and SASS]] — Why serious microbenchmarks are written in PTX and checked in SASS.
- [[Occupancy and Latency Hiding]] — How measured latency turns into the warps needed to hide it.
- [[Memory Coalescing]] — What bandwidth tests must get right.
- [[Shared Memory and Bank Conflicts]] — Stride tests that expose banks.
- [[Constant Memory and the Constant Caches]] — Caches first mapped by microbenchmarks.
- [[Instruction Cache and Code Size on GPUs]] — Instruction-cache levels found by sweeping code size.
- [[Tensor Cores]] — MMA latency and the ILP-times-warps sweep.
- [[TMA and Asynchronous Copies]] — Async copies, bytes in flight and Little's law.
- [[Warp Specialization]] — Producer warps that keep enough loads in flight.
- [[Thread Block Clusters and Distributed Shared Memory]] — DSMEM throughput versus local shared memory.
- [[Blackwell Architecture]] — The generation now being dissected.
- [[Roofline Model and Arithmetic Intensity]] — The peaks microbenchmarks check against.
- [[Profiling with Nsight Compute and Nsight Systems]] — Counters that confirm what a microbenchmark exercised.
- [[ROCm and HIP]] — Porting microbenchmarks to AMD.
- [[AMD MI300A and APU Programming]] — Measured AMD cache and memory behavior.
- [[GPU Power, Thermals and Power Smoothing]] — Why cycles and seconds diverge.
- [[GPU Energy Measurement and Telemetry]] — Power and energy as measured quantities, and why on-board sensors are too slow for single kernels.
- [[GPU Memory Model Testing and Verification]] — A different kind of hardware probing: litmus tests for ordering, not speed.
- [[Microarchitectural Performance Models]] — The CPU-side counterpart, where measured instruction tables drive compiler cost models.
- [[Multi-Die GPUs and Locality Domains]] — Near and far latencies on multi-die GPUs, and why the studies disagree.
- [[GPU TLBs, Page Size and Huge Pages]] — What the TLB sweeps found, Kepler to Volta and MI300X, and what the numbers mean for kernels.
- [[Register File, Operand Collectors and Compiler Control Bits]] — What the register-bank and control-bit measurements add up to on Ampere.
