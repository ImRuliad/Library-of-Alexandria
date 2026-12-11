---
tags:
  - gpu-programming
  - cuda
  - tools
  - testing
  - fuzzing
  - compilers
  - correctness
  - floating-point
status: complete
sources:
  - https://arxiv.org/abs/2603.12485
  - https://research.nvidia.com/publication/2026-03_hunting-cuda-bugs-scale-cufuzz
  - https://i.cs.hku.hk/~tse/Papers/2020s/bjcudaCX.html
  - https://multicore.doc.ic.ac.uk/publications/clsmith-pldi-15.html
  - https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2021/PLDI.pdf
  - https://www.doc.ic.ac.uk/~afd/papers/2017/OOPSLA.pdf
  - https://arxiv.org/abs/2410.09172
  - https://www.pnnl.gov/publications/fttn-feature-targeted-testing-numerical-properties-nvidia-amd-matrix-accelerators
  - https://ar5iv.labs.arxiv.org/html/2201.06589
  - https://arxiv.org/abs/2212.14834v4
  - https://arxiv.org/abs/2304.02014
  - https://ar5iv.labs.arxiv.org/html/2310.06912
  - https://arxiv.org/pdf/2608.11886
  - https://arxiv.org/html/2610.06968v1
  - https://arxiv.org/html/2611.00624
  - https://arxiv.org/html/2606.20128v2
  - https://huggingface.co/papers/2606.27396
  - https://arxiv.org/pdf/2607.02541
  - https://arxiv.org/abs/2609.22220
  - https://github.com/pytorch/pytorch/wiki/OpInfos-FAQ
  - https://github.com/triton-lang/triton/pull/11032
  - https://github.com/triton-lang/triton/issues/12893
created: 2026-12-11
updated: 2026-12-11
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Fuzzing, Differential Testing and Metamorphic Testing|Fuzzing, Differential Testing and Metamorphic Testing]]
    - [[#What Can Be Tested on a GPU Stack|What Can Be Tested on a GPU Stack]]
    - [[#Why GPU Oracles Are Harder|Why GPU Oracles Are Harder]]
    - [[#How Many Tests Is Enough?|How Many Tests Is Enough?]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Testing Loop|The Testing Loop]]
    - [[#Generating Kernel Programs: CLsmith and CUDAsmith|Generating Kernel Programs: CLsmith and CUDAsmith]]
    - [[#EMI on the GPU: Injecting Dead Code|EMI on the GPU: Injecting Dead Code]]
    - [[#Transformation-Based Testing: spirv-fuzz|Transformation-Based Testing: spirv-fuzz]]
    - [[#Coverage-Guided Fuzzing of CUDA Programs: cuFuzz|Coverage-Guided Fuzzing of CUDA Programs: cuFuzz]]
    - [[#Worked Example: The Cost of Device Coverage|Worked Example: The Cost of Device Coverage]]
    - [[#Fuzzing Operator APIs and Tensor Compilers|Fuzzing Operator APIs and Tensor Compilers]]
    - [[#Op-Schema Fuzzing and Boundary Shapes|Op-Schema Fuzzing and Boundary Shapes]]
    - [[#A Boundary-Shape Differential Check in PyTorch|A Boundary-Shape Differential Check in PyTorch]]
    - [[#Cross-Vendor Differential Testing|Cross-Vendor Differential Testing]]
    - [[#Reducing, Deduplicating and Triaging|Reducing, Deduplicating and Triaging]]
    - [[#Testing the Tests: Mutation Analysis|Testing the Tests: Mutation Analysis]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Every layer of the GPU stack (kernel compilers, ptxas, math libraries, operator libraries, tensor compilers) is tested today by generating huge numbers of programs or inputs automatically and comparing results that should agree. The hard part on GPUs is not generating tests but deciding what "wrong" means when floating point, unspecified behavior and closed-source code are involved.*

- **Generate, run two ways, compare.** A fuzzer makes random programs or inputs; an *oracle* flags a bug when two runs that should agree do not (two compilers, two optimization levels, CPU vs GPU, NVIDIA vs AMD, a program and an equivalent variant of it), or when a sanitizer or crash fires.
- **Kernel-language compilers:** CLsmith (OpenCL, PLDI 2015) tested 21 device-compiler configurations; CUDAsmith (2020) produced "thousands of failures" in nvcc and Clang CUDA; GLFuzz found over 60 shader-compiler bugs across all seven major GPU designers; spirv-fuzz reported 74 issues including 14 miscompilations, with 29 distinct bug signatures on NVIDIA's driver alone ([CUDAsmith](https://i.cs.hku.hk/~tse/Papers/2020s/bjcudaCX.html); [spirv-fuzz, PLDI 2021](https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2021/PLDI.pdf)).
- **CUDA programs and closed libraries:** NVIDIA's cuFuzz (OOPSLA 2026) adds device-side coverage with NVBit and runs Compute Sanitizer in separate processes: 43 new bugs in 14 programs, 19 in commercial libraries such as cuDNN and nvJPEG2000, 40 fixed ([Ibn Ziad & Kozyrakis](https://arxiv.org/abs/2603.12485)).
- **Operators and tensor compilers:** API fuzzers (FreeFuzz, TitanFuzz, FuzzGPT) and graph fuzzers (NNSmith, WhiteFox, Reprise) find dozens of bugs each in PyTorch, TVM and Inductor, but a benchmark of 257 known bugs found that 235 were missed by every fuzzer tested ([Harzevili et al.](https://ar5iv.labs.arxiv.org/html/2310.06912)).
- **Shapes matter more than values.** For kernel bugs, sizes that are not multiples of the tile catch tail-mask errors that fixed benchmark shapes never do: a buggy Triton softmax failed 0 of 10 regular-shape tests and 6 of 10 boundary-shape tests ([Sarkar, Jul 2026](https://arxiv.org/html/2606.20128v2)).
- **Where it is now (Dec 2026):** fuzzing has moved into production pipelines (XLA bolts differential checks onto autotuning sweeps and has resolved 142+ compiler bugs), fuzzers now suppress bugs they already know about (Reprise cut duplicate crash reports by 90-94%), and checkers are themselves measured by mutation analysis.

## ***The Problem***
---
*A GPU program passes through more translators than a CPU program, most of them closed source and all of them aggressive optimizers. A bug in any one of them silently changes numbers, and the usual unit test (one shape, one input, one GPU) is almost designed not to see it.*

A Triton kernel, for example, is lowered through several MLIR dialects, emitted as [[PTX and SASS|PTX]], then compiled to SASS by `ptxas`, a closed-source optimizing assembler shipped with every CUDA release. A PyTorch model adds two more layers above that: `torch.compile` generates the Triton code, and operator libraries like [[cuBLAS and cuDNN]] supply hand-tuned kernels picked at run time. Each of these can miscompile or misbehave, and the bug shows up as a wrong number, not a crash.

A real example from 2026: `ptxas` for Blackwell (SM100) at `-O1` and above fused a negate and a max into one `VIMNMX3` instruction and dropped the negation, so `max(abs(x), y)` became `max(x, y)`. It surfaced as a failing end-to-end attention-mask test, was reduced to a Triton kernel and then a standalone CUDA Driver API reproducer, and was pinned down with cuda-gdb and the observation that `-O0` gave correct results. It reproduced with the `ptxas` from CUDA 12.8, 13.0, 13.1 and 13.3 ([triton-lang/triton #11032](https://github.com/triton-lang/triton/pull/11032)). Nobody's unit test for `abs` would have caught it: it needed a particular instruction pattern on a particular architecture.

| Layer | Typical bug | Why ordinary tests miss it |
|---|---|---|
| Kernel-language front end (nvcc, Clang CUDA, Triton, HIP) | Wrong code for rarely used constructs, barriers, atomics, vector types | Tests use the common idioms the compiler was tuned on |
| Back end and assembler (`ptxas`, LLVM AMDGPU) | Peephole fusions, register allocation, per-architecture lowering | Bug exists only on one SM generation and optimization level |
| Math and operator libraries (cuBLAS, cuDNN, nvJPEG, NCCL) | Out-of-bounds reads on odd sizes, races, uninitialized shared memory | Closed source; tested on the shapes the vendor expects |
| Tensor compilers (Inductor, XLA, TVM, TensorRT) | Fusion or rewrite changes semantics; dtype edge cases | Bugs appear only for particular operator combinations |
| Hardware numerics (tensor cores, special functions) | Differences between vendors in rounding, accumulation, subnormals | Each vendor is self-consistent; the difference appears only when porting |

Hand-written tests cannot cover this space. Automated generation can, but only if it can tell a bug from a legitimate difference, which on GPUs is the hard part.

## ***Foundations***
---
*Three testing ideas (fuzzing, differential testing, metamorphic testing) and one probability rule explain almost everything in this area. The GPU twist is that the oracle has to cope with floating point and with behavior that the language leaves unspecified.*

#### **Fuzzing, Differential Testing and Metamorphic Testing**

The general theory is in [[Compiler Testing and Fuzzing]]; here is the short version with GPU examples.

| Idea | What it means in plain words | GPU example |
|---|---|---|
| **Fuzzing** | Produce many random programs or inputs automatically | Random CUDA kernels (CUDAsmith); random image files fed to nvJPEG (cuFuzz) |
| **Generative vs mutational** | Build each test from scratch vs change existing seeds | CLsmith generates OpenCL kernels; cuFuzz mutates seed inputs with AFL++ |
| **Coverage-guided (grey-box)** | Keep inputs that reach new code paths | cuFuzz measures which device basic blocks ran, using NVBit |
| **Differential testing** | Run the same test on two implementations; disagreement means one is wrong | nvcc vs Clang; NVIDIA vs AMD; CPU vs GPU backend of PyTorch |
| **Metamorphic testing / EMI** | Run two *different* programs that must give the same answer on one implementation | A kernel and a copy with never-executed code injected (CLsmith, CUDAsmith) |
| **Crash and sanitizer oracles** | A crash, hang or sanitizer report is a bug with no comparison needed | Compute Sanitizer's memcheck, racecheck and initcheck in cuFuzz |

#### **What Can Be Tested on a GPU Stack**

The thing under test decides what you generate.

- **A compiler** needs *programs*: random kernels in CUDA, OpenCL, SPIR-V or Triton, or random operator graphs for a tensor compiler.
- **A library** needs *inputs*: shapes, strides, dtypes and values for an operator API, or files for a decoder like nvJPEG.
- **Hardware numerics** need *targeted programs*: tests built to reveal one property, like how many extra bits a tensor core keeps when it accumulates (see [[Tensor Core Accumulation Numerics]]).

#### **Why GPU Oracles Are Harder**

On a CPU, a C compiler fuzzer like Csmith can demand bit-identical output because it avoids floating point and undefined behavior. GPU code is mostly floating point, and four things make "should be equal" unreliable:

1. **Different summation orders are legal.** A reduction can be split across warps, blocks or K-slices, so two correct kernels round differently (see [[Rounding-Error Analysis for GPU Kernels]] and [[Deterministic and Batch-Invariant Kernels]]).
2. **Math functions are not correctly rounded.** On an NVIDIA A100 and an AMD MI250X, `sin` and `cos` differed by up to 7 ulps in FP32 and 3 ulps in FP64 ([FTTN, CCGrid 2024](https://www.pnnl.gov/publications/fttn-feature-targeted-testing-numerical-properties-nvidia-amd-matrix-accelerators)). See [[Correctly Rounded Math Libraries]].
3. **Fast-math changes the rules.** With `-ffast-math`, the compiler may reassociate, contract into FMA and drop NaN handling, so differences are expected (see [[Floating-Point Semantics]]).
4. **Concurrency.** Atomics and data races make results depend on scheduling, so a random program must be built to be deterministic before it can be compared.

So every serious GPU fuzzer does one of three things: generates only programs whose result is fully determined (integer arithmetic, deterministic communication), compares one implementation against *itself* (EMI, transformations), or compares against a high-precision reference with a tolerance (the operator fuzzers). The tolerance question is covered in depth in [[Correctness Checking for Generated Kernels]].

#### **How Many Tests Is Enough?**

If one random test exposes a bug with probability $p$, then $k$ independent tests expose it with probability

$$
P_{\text{detect}} = 1 - (1 - p)^k
$$

**In plain English:** each test is a coin flip that comes up "bug" with chance $p$; you miss the bug only if every flip misses.

**Worked example.** Sarkar's buggy Triton softmax has a tail-mask error. With regular shapes only, it failed 0 of 10 cases, so $p \approx 0$ and no number of tests helps. With boundary shapes it failed 6 of 10, so $p \approx 0.6$ ([Sarkar](https://arxiv.org/html/2606.20128v2)). Then:

- $k = 1$: $1 - 0.4 = 60\%$
- $k = 5$: $1 - 0.4^5 = 1 - 0.01024 \approx 99.0\%$

The lesson is that *what* you sample (the distribution, which sets $p$) matters far more than *how much* you sample ($k$). More regular-shape tests never find this bug.

## ***How We Got Here***
---
*GPU compiler testing grew out of C compiler fuzzing: first random kernels with differential checks, then metamorphic tricks to test one vendor alone, then coverage feedback inside the GPU, and now LLM-written tests and fuzzing built into production pipelines.*

```mermaid
timeline
    title Fuzzing the GPU stack
    2011-2014 : Csmith random C programs : EMI testing (equivalence modulo inputs)
    2015 : CLsmith fuzzes 21 OpenCL device-compiler configurations
    2017 : GLFuzz metamorphic shader testing, 60+ bugs across seven GPU designers
    2020 : CUDAsmith fuzzes nvcc and Clang CUDA
    2021 : spirv-fuzz, 74 issues, reduction almost for free
    2022 : FreeFuzz mines PyTorch and TensorFlow API inputs, 49 bugs
    2023 : NNSmith graph fuzzing : TitanFuzz LLM-written API tests, 65 bugs
    2024 : WhiteFox targets Inductor and XLA optimizations : Varity-GPU and FTTN compare NVIDIA with AMD
    2026 : cuFuzz device coverage (Mar) : boundary-shape fuzzing of Triton kernels (Jun) : mutation analysis of checkers (Sep) : XLA correctness at scale (Oct) : Reprise known-bug suppression
```

| Period | What changed | Source |
|---|---|---|
| 2015 | Random differential testing and EMI applied to many-core compilers; new ways to generate deterministic, *communicating* kernels (barriers, atomics) | [CLsmith, PLDI 2015](https://multicore.doc.ic.ac.uk/publications/clsmith-pldi-15.html) |
| 2017 | Metamorphic testing of graphics drivers on one device, because cross-vendor comparison is unreliable when precision is underspecified | [Donaldson et al., OOPSLA 2017](https://www.doc.ic.ac.uk/~afd/papers/2017/OOPSLA.pdf) |
| 2020 | The same recipe for CUDA, against nvcc and Clang | [CUDAsmith, COMPSAC 2020](https://i.cs.hku.hk/~tse/Papers/2020s/bjcudaCX.html) |
| 2021 | Small, independent transformations make reduction and deduplication cheap | [spirv-fuzz, PLDI 2021](https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2021/PLDI.pdf) |
| 2022-2024 | Fuzzing moves up the stack to operator APIs and tensor compilers; LLMs start writing the tests | [FreeFuzz](https://ar5iv.labs.arxiv.org/html/2201.06589); [TitanFuzz](https://arxiv.org/abs/2212.14834v4); [FuzzGPT](https://arxiv.org/abs/2304.02014) |
| 2024 | Systematic NVIDIA-vs-AMD numerical comparison with random programs | [Zahid, Laguna & Le](https://arxiv.org/abs/2410.09172); [FTTN](https://www.pnnl.gov/publications/fttn-feature-targeted-testing-numerical-properties-nvidia-amd-matrix-accelerators) |
| 2026 | Coverage feedback from inside the GPU; fuzzing of LLM-written kernels; fuzzing wired into production compilers | [cuFuzz](https://arxiv.org/abs/2603.12485); [Sarkar](https://arxiv.org/html/2606.20128v2); [XLA](https://arxiv.org/html/2611.00624) |

## ***How It Works***
---
*Every tool here is a variation of one loop: generate, run under several configurations, ask an oracle, then shrink and deduplicate what failed. The differences are in what is generated and which oracle is trusted.*

#### **The Testing Loop**

```mermaid
flowchart LR
    G["Generator<br/>random kernel, graph,<br/>API call or input"] --> C["Build under N configs<br/>compiler, -O level, arch,<br/>vendor, backend"]
    C --> R["Run<br/>optionally under<br/>Compute Sanitizer"]
    R --> O{"Oracle<br/>crash? sanitizer?<br/>outputs disagree<br/>beyond tolerance?"}
    O -- no --> F["Coverage feedback<br/>keep inputs that<br/>reached new code"]
    F --> G
    O -- yes --> D["Reduce<br/>delta debugging"]
    D --> U["Deduplicate<br/>signature or<br/>known-bug pattern"]
    U --> B["Bug report<br/>with minimal repro"]
```

Read left to right: a generator proposes a test; it is built and run under several configurations; the oracle compares them; passing tests may feed coverage back to the generator; failing tests are shrunk to a minimal reproducer and checked against bugs already known before a report is filed.

#### **Generating Kernel Programs: CLsmith and CUDAsmith**

A random *kernel* is harder to generate than a random C function because many threads run it at once. If two threads write the same location without synchronization, the output is nondeterministic and differential testing breaks. CLsmith's contribution was a set of generation modes that keep kernels deterministic while still communicating between threads, for example using barriers in a structured way and atomics whose final result does not depend on order. It ran these against 21 OpenCL (device, compiler) configurations spanning CPUs, GPUs, accelerators, FPGAs and emulators, and found "a significant number" of bugs in commercial implementations ([CLsmith](https://multicore.doc.ic.ac.uk/publications/clsmith-pldi-15.html)).

CUDAsmith carried the idea to CUDA: it generates deterministic, valid kernels with several strategies and uses two oracles, random differential testing between NVCC and Clang, and EMI ([CUDAsmith](https://i.cs.hku.hk/~tse/Papers/2020s/bjcudaCX.html)).

#### **EMI on the GPU: Injecting Dead Code**

EMI ("equivalence modulo inputs") makes a variant of a program that behaves identically *on the inputs you will actually pass*. The classic version deletes code that the test input never executes. Random kernels often have little such code, so CLsmith and CUDAsmith instead *inject* code that is dead by construction:

```cuda
__global__ void k(float* out, const float* in, int n, int dead /* always 0 at run time */) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) {
        float v = in[i] * 2.0f;
        if (dead) {                       // injected block, never taken
            v = v / 3.0f + in[(i * 7) % n];
        }
        out[i] = v;
    }
}
```

- **Line 1:** `dead` is a kernel argument, so the compiler cannot prove it is zero; it must compile the injected block for real.
- **Lines 2-4:** an ordinary elementwise kernel: one thread per element, guarded against running past `n`.
- **Lines 5-7:** the injected block. The host always passes `dead = 0`, so it never runs.
- **Line 8:** the output must therefore be identical, bit for bit, to the version without the block. If it is not, the compiler's handling of the extra code (register pressure, control flow, scheduling) changed the live path: a miscompilation.

The power of EMI is that it needs only **one** compiler and needs **no** tolerance, since both programs run the same floating-point operations in the same order on the live path.

#### **Transformation-Based Testing: spirv-fuzz**

spirv-fuzz, for SPIR-V (the IR underneath Vulkan), generalizes EMI: it applies a random sequence of small, semantics-preserving *transformations* to a working program and compares the two. Because each transformation is small and independent, a failing sequence can be shrunk by ordinary delta debugging (drop transformations while the bug still shows), and the remaining transformation types act as a fingerprint for deduplication ([Donaldson et al., PLDI 2021](https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2021/PLDI.pdf)).

| Target | Distinct bug signatures in the controlled study |
|---|---|
| NVIDIA driver | 29 |
| SwiftShader | 16 |
| Mesa (old / current) | 15 / 10 |
| spirv-opt (old / current) | 15 / 6 |
| Pixel 5 / Pixel 4 | 11 / 10 |
| AMD LLPC | 6 |

In practice the tool reported 74 issues: 14 miscompilations, 49 crashes or internal errors, 7 cases of spirv-opt producing illegal SPIR-V, 3 valid modules wrongly rejected by the validator, and one specification issue; 34 of its tests were accepted into the Vulkan conformance suite ([PLDI 2021](https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2021/PLDI.pdf)).

#### **Coverage-Guided Fuzzing of CUDA Programs: cuFuzz**

Coverage-guided fuzzers like AFL++ only work if they can see which code an input reached. For CUDA programs, the interesting code runs on the device, out of reach of the compiler instrumentation AFL++ uses. NVIDIA's cuFuzz names three obstacles and fixes each ([Ibn Ziad & Kozyrakis, OOPSLA 2026](https://arxiv.org/abs/2603.12485)):

| Obstacle | What goes wrong | cuFuzz's fix |
|---|---|---|
| **Kernel-level fuzzing gives false positives** | Fuzzing kernel arguments directly creates combinations the real program never makes (a null pointer the host code rejects, a grid size the program derives from the image) | Fuzz the **whole program** through its real input (a file, a parameter) |
| **No device-side coverage** | AFL++ cannot instrument closed-source device code | Use [[Binary Instrumentation with NVBit|NVBit]] to patch the first instruction of every device basic block with a jump to a coverage trampoline |
| **Coverage and sanitizers clash** | Running [[Debugging with compute-sanitizer and cuda-gdb|Compute Sanitizer]] and binary instrumentation together is incompatible and slow | Run host (ASan) and device sanitizers in **separate processes** from coverage collection |

Device edges are computed like AFL++'s host edges (previous block and current block hashed into an index) and stored in the upper 32 KB of the 64 KB bitmap so they never collide with host edges. To avoid thousands of threads hammering the same counters, only the first active lane of each warp does one atomic increment for the whole warp. Persistent mode, which reuses one process for many inputs, found 35 of the 43 bugs.

The bugs, found on A40 GPUs with CUDA 12.9 over 8,064 GPU-hours, include invalid global writes in nvJPEG and nvJPEG2000 kernels, shared-memory races and uninitialized reads in nvTIFF, and a shared-memory race in a cuDNN Winograd kernel plus uninitialized reads in two cuDNN convolution kernels. Against kernel-level fuzzing on nine open-source programs, cuFuzz found all 14 device-side bugs (plus 10 host-side) with no false positives; kernel-level fuzzing found 6 of 14 and raised 16 false alarms ([cuFuzz](https://arxiv.org/abs/2603.12485)). The code is open source at github.com/NVlabs/cuFuzz.

#### **Worked Example: The Cost of Device Coverage**

If a harness runs at $r_0$ executions per second uninstrumented and a tool slows it by a fraction $s$, the new rate is

$$
r = r_0 (1 - s)
$$

cuFuzz measured these slowdowns: NVBit device coverage $s = 0.67$; memcheck $0.39$; racecheck $0.66$; initcheck $0.32$ ([cuFuzz](https://arxiv.org/abs/2603.12485)).

Take a harness that runs at $r_0 = 100$ executions per second (an illustrative number):

- With device coverage: $100 \times 0.33 = 33$ per second, or $33 \times 86{,}400 \approx 2.85$ million executions per day.
- If racecheck also had to run in the same loop, it would cut the remaining rate by roughly another two thirds, to on the order of 10 per second.

**In plain English:** device coverage alone costs two thirds of your throughput, and the sanitizers are just as expensive. Keeping them in separate processes means the coverage-guided loop never pays for the sanitizers, which is why the decoupled design matters.

#### **Fuzzing Operator APIs and Tensor Compilers**

One level up, the units under test are operators (`torch.conv2d`, `tf.nn.softmax`) and compiled graphs. The tools differ mainly in where they get valid inputs and which oracle they use.

| Tool | Target | Where valid tests come from | Oracle | Reported result |
|---|---|---|---|---|
| **FreeFuzz** (ICSE 2022) | PyTorch, TensorFlow APIs | Traced from docs, developer tests and GitHub models | Differential across backends and hardware (CPU vs GPU), metamorphic, crash, performance | 1,158 APIs traced; 49 bugs, 38 confirmed new ([paper](https://ar5iv.labs.arxiv.org/html/2201.06589)) |
| **TitanFuzz** (2023) | Same | An LLM writes the API-calling programs | Crashes and inconsistencies | 65 bugs, 41 confirmed new; 50.84% more coverage on PyTorch ([arXiv](https://arxiv.org/abs/2212.14834v4)) |
| **FuzzGPT** (2023-24) | Same | LLM primed with historical bug-triggering programs to write edge cases | Same | 76 bugs, 49 confirmed new, 11 high-priority or security ([arXiv](https://arxiv.org/abs/2304.02014)) |
| **NNSmith** (ASPLOS 2023) | TVM, TensorRT, ONNXRuntime, PyTorch | Valid graphs from operator specs; gradient search for inputs free of NaN and Inf | Differential between compiled and reference | 72 new bugs (see [[Compiler Testing and Fuzzing]]) |
| **WhiteFox** (OOPSLA 2024) | Inductor, XLA, TF Lite | An LLM reads an optimization's source and writes tests that trigger it | Differential, crash | 101 bugs (see [[Compiler Testing and Fuzzing]]) |
| **Reprise** (2026) | TVM, Inductor, ONNX Runtime | Graph synthesis that avoids completing known-bug patterns | Crash, differential | 25 new bugs; duplicate crashes down 90-94% ([arXiv](https://arxiv.org/html/2610.06968v1)) |

A sobering check: applied to 257 real PyTorch and TensorFlow bugs from 2020-2022 that were within their reach, FreeFuzz, DeepREL and DocTer together detected only 22; the best per-library hit rates were 4.55% (FreeFuzz on PyTorch) and 7.3% (DocTer on TensorFlow) ([Harzevili et al.](https://ar5iv.labs.arxiv.org/html/2310.06912)). Bug counts in papers measure what a fuzzer finds, not what it misses.

The CPU-vs-GPU oracle is weaker than it looks. In a 2025-26 cross-framework study, replaying 50 known cross-library discrepancies on both CPU and GPU produced **no** CPU-GPU disagreement at all: the backends of one library often share the same high-level logic, so they share its bugs too ([XAMT](https://arxiv.org/pdf/2608.11886)).

#### **Op-Schema Fuzzing and Boundary Shapes**

For a single GPU kernel (hand-written or LLM-written), the most productive thing to randomize is usually the **shape**, not the values. Tiled kernels have a main path for full tiles and a tail path for the leftover, and the tail is where masks and bounds checks go wrong.

An *op schema* describes an operator's symbolic dimensions and how its inputs share them (matmul uses $M$, $K$, $N$; $A$ is $M \times K$, $B$ is $K \times N$), so the fuzzer samples consistent shapes. Sarkar's fuzzer draws each dimension from a boundary set such as $\{1, 3, 7, 256, 1025\}$, uses fp32, fp16 and bf16, and compares against an fp64 CPU reference rounded to the target dtype ([Sarkar](https://arxiv.org/html/2606.20128v2)).

| Strategy (26 ops, 10 buggy) | Recall on buggy kernels | False positives on correct kernels |
|---|---|---|
| Boundary-only shapes | 78% | 0% |
| Adversarial values (NaN, Inf injected) | 99% | 94% |

Source: [Sarkar, Jun 2026](https://huggingface.co/papers/2606.27396). The adversarial strategy's false alarms came mostly from correct kernels that propagate NaN and a validator that counted any NaN as a failure, a reminder that an oracle needs as much design as a generator.

PyTorch's own test suite encodes the same idea by hand: each operator's **OpInfo** records its dtypes per device and a `sample_inputs` function, and the `ops` decorator generates a test per (device, dtype, operator) comparing against a reference function with `make_tensor` inputs that can be bounded, non-negative or non-contiguous ([OpInfos FAQ](https://github.com/pytorch/pytorch/wiki/OpInfos-FAQ)). That is a hand-curated op-schema fuzzer with a fixed seed set.

Static signals do not replace this. In a companion study, a semantic bug in a Triton softmax compiled to byte-identical PTX, so register and instruction counts could not see it; only running the kernel against a reference could ([Sarkar](https://arxiv.org/pdf/2607.02541)).

#### **A Boundary-Shape Differential Check in PyTorch**

```python
import itertools, torch

BOUNDARY = [1, 3, 7, 127, 128, 129, 1025]

def check(kernel, ref, dtype, atol):
    for rows, cols in itertools.product(BOUNDARY, BOUNDARY):
        x = torch.randn(rows, cols, device="cuda", dtype=dtype)
        got = kernel(x).double().cpu()
        want = ref(x.double().cpu()).to(dtype).double()
        err = (got - want).abs().max().item()
        if not err <= atol:
            return rows, cols, err
    return None
```

- **Line 3:** sizes around a typical tile of 128 (127, 128, 129), tiny sizes that break vectorized loads (1, 3, 7), and an odd large size (1025).
- **Line 5:** `kernel` is the GPU implementation under test; `ref` is the trusted version.
- **Line 6:** every pair of sizes, smallest first, so the first failure found is close to minimal.
- **Line 7:** random normal inputs on the GPU in the target dtype.
- **Line 8:** the kernel's output, widened to float64 on the CPU for comparison.
- **Line 9:** the reference computed in float64 from the *same* rounded inputs, then rounded to the target dtype, the way Sarkar's oracle does it.
- **Lines 10-12:** `not err <= atol` is used instead of `err > atol` so that a NaN error (which fails every comparison) counts as a failure.
- **Line 13:** `None` means no disagreement was found, not that the kernel is correct.

A fixed `atol` is the weakest part of this harness; [[Correctness Checking for Generated Kernels]] shows how to derive the tolerance from the arithmetic instead.

#### **Cross-Vendor Differential Testing**

Porting CUDA code to AMD (see [[ROCm and HIP]]) is a natural differential test: same source, two compilers, two math libraries, two hardware designs. Zahid, Laguna and Le extended Varity, a random floating-point program generator originally built for CUDA, to emit HIP, and ran each test through nvcc on a V100 (CUDA 12.2.2) and hipcc on an MI250X (ROCm 6.1.2) at `-O0` to `-O3` and with fast math ([arXiv 2410.09172](https://arxiv.org/abs/2410.09172)):

| Precision | Runs | Discrepancies |
|---|---|---|
| FP64 | 247,500 | 2,426 (0.98%) |
| FP64 after HIPIFY conversion | 247,500 | 2,716 (1.10%) |
| FP32 | 157,600 | 14,188 (9.00%) |

Nearly all FP32 differences came from fast math: 13,877 at `-O3 -ffast-math` against 45 at `-O0`. The causes they traced were different math-library implementations (`fmod` and `ceil` differ; `ceil(1.5955e-125)` returned 0 on NVIDIA and 1 on AMD, which later caused a division by zero), optimization changing how intermediates are handled, and fast math itself.

FTTN goes after the hardware instead, with tests designed to expose one property each: whether matrix units truncate or round to nearest, whether they keep 3 extra bits internally, and how they treat subnormals, on an A100 and an MI250X ([FTTN](https://www.pnnl.gov/publications/fttn-feature-targeted-testing-numerical-properties-nvidia-amd-matrix-accelerators)). The cross-vendor answer to "who is right?" is often "neither": the difference is legal, and the test's job is to tell the porter where it will appear.

#### **Reducing, Deduplicating and Triaging**

A fuzzer that finds one bug usually finds it thousands of times. Three techniques keep reports useful:

- **Reduction.** Shrink the failing test while it still fails: delta debugging over transformations (spirv-fuzz), over graph nodes, or over input sizes (the boundary harness above returns the smallest failing shape first). Sarkar's buggy softmax reduced to a single `[1, 1, 3]` fp16 case ([Sarkar](https://arxiv.org/html/2606.20128v2)).
- **Deduplication.** Group failures by a signature: the transformation types left after reduction, the crash stack, or the failing fusion. Reprise goes further and *prevents* known bugs: each confirmed defect becomes a graph pattern, and the generator rewrites any node that would complete one ([Reprise](https://arxiv.org/html/2610.06968v1)).
- **Bisection inside the compiled program.** For a wrong answer in a large compiled graph, XLA bisects the graph down to one failing fusion, then inspects intermediate values inside that fused kernel ([XLA, Oct 2026](https://arxiv.org/html/2611.00624)). For a suspected back-end bug, the `ptxas` case above shows the manual version: compare `-O0` against `-O1+`, then find the first wrong instruction with cuda-gdb.

#### **Testing the Tests: Mutation Analysis**

Differential testing assumes the oracle is strong. Mutation analysis measures that by injecting small deliberate faults into known-correct kernels and counting how many the checker catches. On KernelBench, the official check let 16.9% of provably detectable faults through, and two targeted inputs per problem caught 98.0% ([Du et al., Sep 2026](https://arxiv.org/abs/2609.22220)). The full method and numbers are in [[Correctness Checking for Generated Kernels#Measuring the Checker: Mutation Analysis|Correctness Checking for Generated Kernels]]. For a fuzzer, the same technique answers a question bug counts cannot: which classes of fault its generator and oracle can reach at all.

## ***Where It Is Now***
---
*As of December 2026, fuzzing of the GPU stack has three active fronts: vendor tools that see inside the GPU, fuzzers wired into production compiler pipelines, and fuzzers aimed at LLM-written kernels. Wrong-code detection still lags crash detection everywhere.*

- **Vendors fuzz their own closed code.** cuFuzz (NVIDIA Research, OOPSLA 2026, open source) is the first CUDA-oriented coverage-guided fuzzer and has already found bugs in cuDNN, nvJPEG2000 and nvTIFF; 40 of its 43 bugs were fixed. Its oracle is memory safety and races, not numerical correctness ([cuFuzz](https://arxiv.org/abs/2603.12485)).
- **Production pipelines as fuzzers.** Google's XLA team (Oct 2026) combines template-generated programs, "opportunistic" differential checks added to production autotuning sweeps over real fleet graphs, and AI agents that write stress tests and draft fixes. More than 142 compiler bugs resolved and 103 more fixes under review; 43% were in the TPU code emitters and low-level lowering, 25% in high-level graph simplifiers, 14% in precision and emulation rewriters. The target is TPU, but the method (piggyback correctness checks on the autotuner, since it already compiles many variants of real graphs) applies directly to GPU [[GEMM Autotuning and Kernel Selection|autotuners]] ([XLA from the Trenches](https://arxiv.org/html/2611.00624)).
- **Smarter generators for tensor compilers.** LLM-guided generators (WhiteFox) and known-bug suppression (Reprise: TVM duplicate crashes 254 → 25, Inductor 594 → 37, with 25 new bugs) address the two main costs: reaching deep optimizations and drowning in duplicates ([Reprise](https://arxiv.org/html/2610.06968v1)).
- **Fuzzing for LLM-written kernels.** Op-schema fuzzing with boundary shapes caught 10 of 10 seeded "illusions" (kernels that passed a fixed-shape benchmark check) with 16 of 16 correct controls clean, identically on five GPUs from RTX 3060 to H100 ([Sarkar](https://arxiv.org/html/2606.20128v2)). See [[LLM-Written Kernels]].
- **Compilers ship sanitizers that fuzzers can use.** Triton has an instrumentation mode, GlobalSanitizer (`instrumentation_mode="gsan"`), with its own bugs: in November 2026 it emitted `atom.add.bf16.global`, an sm_90+ instruction, for pre-Hopper targets ([triton #12893](https://github.com/triton-lang/triton/issues/12893)).
- **Cross-framework disagreement is common, cross-device is not.** XAMT found 72 discrepancy cases across seven frameworks (25 confirmed, 23 fixed), but none that CPU-vs-GPU comparison would expose ([XAMT](https://arxiv.org/pdf/2608.11886)).

| Front | Representative tool | Oracle | Status, Dec 2026 |
|---|---|---|---|
| CUDA programs and closed libraries | cuFuzz | Compute Sanitizer, crashes | Open source; bugs fixed in NVIDIA libraries |
| Kernel-language compilers | CUDAsmith, CLsmith, spirv-fuzz | Differential, EMI, transformations | Mature for OpenCL and SPIR-V; little public work on Triton or `ptxas` |
| Tensor compilers | NNSmith, WhiteFox, Reprise, XLA pipeline | Differential, crash | Active research; production use at Google |
| Operator APIs | FreeFuzz, TitanFuzz, FuzzGPT, XAMT | Cross-backend, cross-framework, crash | Many bugs found, but most known bugs still missed |
| Single kernels | Op-schema fuzzers with boundary shapes | FP64 reference with tolerance | Used to vet LLM-written kernels |
| Hardware numerics | Varity-GPU, FTTN | Cross-vendor, targeted probes | Characterization data for porting |

## ***Trade-offs & Open Problems***
---
*The central tension is oracle strength against false alarms: every way of catching more bugs also flags more correct code. Behind it sit open gaps in testing Triton and `ptxas`, closed-source coverage, and numerical bugs that no crash oracle can see.*

- **Strength vs validity of the oracle.** Exact comparison (EMI, integer-only generation) has no false alarms but cannot test floating-point paths with legal reordering. Tolerance-based comparison tests them but must choose a tolerance; adversarial values gave 99% recall with 94% false positives ([Sarkar](https://huggingface.co/papers/2606.27396)). Derived bounds help (see [[Correctness Checking for Generated Kernels]]).
- **Who is right?** Two implementations that disagree only tell you that one *might* be wrong. NVIDIA-vs-AMD and cross-framework differences are often both legal ([XAMT](https://arxiv.org/pdf/2608.11886); [Zahid et al.](https://arxiv.org/abs/2410.09172)). Triage needs a higher-precision reference or the specification.
- **Shared-code blind spots.** Differential testing finds nothing when both sides share the bug: CPU and GPU backends of one framework, or two kernels generated by the same compiler pass.
- **Throughput.** Device coverage costs about 67% of throughput and racecheck about 66% ([cuFuzz](https://arxiv.org/abs/2603.12485)); a GPU fuzzing campaign is measured in thousands of GPU-hours.
- **Closed-source back ends.** `ptxas` is a major source of architecture-specific bugs (the SM100 `abs` case), but there is no public generative fuzzer for PTX-to-SASS, and SASS semantics are undocumented beyond opcode lists. Binary instrumentation can measure coverage of libraries but not of the compiler itself.
- **Triton and tile DSLs.** Bugs in Triton and Inductor codegen are found mostly through end-to-end tests and user reports; dedicated random generators for [[Triton]] or [[CUDA Tile and cuTile|tile IRs]] are not yet established in the literature.
- **Concurrency.** Random kernels must be made deterministic to be compared, which keeps them away from the racy, weak-memory code where GPU bugs are subtlest; that area is covered by litmus testing instead ([[GPU Memory Model Testing and Verification]]).
- **Recall is unknown.** Bug-count tables say what was found. The 22-of-257 benchmark result shows how much is not ([Harzevili et al.](https://ar5iv.labs.arxiv.org/html/2310.06912)); mutation analysis is the only systematic way to estimate it.

## ***Resources***
---
*Primary papers first, then the tools and real-world cases worth reading.*

**Kernel and shader compilers**
- [Many-Core Compiler Fuzzing (CLsmith), Lidbury et al., PLDI 2015](https://multicore.doc.ic.ac.uk/publications/clsmith-pldi-15.html)
- [CUDAsmith: A Fuzzer for CUDA Compilers, Jiang et al., COMPSAC 2020](https://i.cs.hku.hk/~tse/Papers/2020s/bjcudaCX.html)
- [Automated Testing of Graphics Shader Compilers (GLFuzz), Donaldson et al., OOPSLA 2017](https://www.doc.ic.ac.uk/~afd/papers/2017/OOPSLA.pdf)
- [Test-Case Reduction and Deduplication Almost for Free with Transformation-Based Compiler Testing (spirv-fuzz), Donaldson et al., PLDI 2021](https://www.doc.ic.ac.uk/~afd/homepages/papers/pdfs/2021/PLDI.pdf)

**CUDA programs and libraries**
- [Hunting CUDA Bugs at Scale with cuFuzz, Ibn Ziad & Kozyrakis, OOPSLA 2026](https://arxiv.org/abs/2603.12485) ([NVIDIA Research page](https://research.nvidia.com/publication/2026-03_hunting-cuda-bugs-scale-cufuzz))

**Operators and tensor compilers**
- [FreeFuzz: Free Lunch for Testing, Wei et al., ICSE 2022](https://ar5iv.labs.arxiv.org/html/2201.06589)
- [TitanFuzz: Large Language Models are Zero-Shot Fuzzers, Deng et al.](https://arxiv.org/abs/2212.14834v4)
- [FuzzGPT: Large Language Models are Edge-Case Fuzzers, Deng et al.](https://arxiv.org/abs/2304.02014)
- [Benchmarking Deep Learning Fuzzers, Harzevili, Pham & Wang](https://ar5iv.labs.arxiv.org/html/2310.06912)
- [XAMT: Testing Deep Learning Library APIs via Cross-Framework Differential Fuzzing, Duan et al.](https://arxiv.org/pdf/2608.11886)
- [Reprise: Pattern-Guided Graph Synthesis for Suppressing Known Defects in DL Compiler Fuzzing, Feng et al., 2026](https://arxiv.org/html/2610.06968v1)
- [XLA from the Trenches: Correctness on TPU Workloads at Scale, Cano et al., Oct 2026](https://arxiv.org/html/2611.00624)
- [PyTorch OpInfos FAQ](https://github.com/pytorch/pytorch/wiki/OpInfos-FAQ)

**Single kernels and LLM-written code**
- [The Correctness Illusion in LLM-Generated GPU Kernels, Sarkar, Jul 2026](https://arxiv.org/html/2606.20128v2)
- [Test-Input Generation for Tensor Programs: What Actually Finds Kernel Bugs, Sarkar, Jun 2026](https://huggingface.co/papers/2606.27396)
- [Static PTX Metrics Track Structural Kernel Regressions but Miss Semantic Ones, Sarkar, 2026](https://arxiv.org/pdf/2607.02541)
- [Measuring the Checker: Mutation Analysis for GPU-Kernel Benchmark Oracles, Du et al., Sep 2026](https://arxiv.org/abs/2609.22220)

**Cross-vendor numerics**
- [Testing GPU Numerics: Finding Numerical Differences Between NVIDIA and AMD GPUs, Zahid, Laguna & Le, 2024](https://arxiv.org/abs/2410.09172)
- [FTTN: Feature-Targeted Testing for Numerical Properties of NVIDIA & AMD Matrix Accelerators, Li et al., CCGrid 2024](https://www.pnnl.gov/publications/fttn-feature-targeted-testing-numerical-properties-nvidia-amd-matrix-accelerators)

**Real-world cases**
- [triton-lang/triton #11032: SM100 `ptxas` integer abs miscompile](https://github.com/triton-lang/triton/pull/11032)
- [triton-lang/triton #12893: GlobalSanitizer emits sm_90 atomics on older targets](https://github.com/triton-lang/triton/issues/12893)

## ***Related Notes***
---
*The general theory lives in the Compilers area; the GPU checking and numerics notes supply the oracles.*

- [[Compiler Testing and Fuzzing]]: Csmith, EMI, YARPGen, LLM fuzzers and MLIR fuzzing in general
- [[Correctness Checking for Generated Kernels]]: tolerances, hardened checkers, mutation analysis
- [[Benchmarking GPU Kernels Correctly]]
- [[Debugging with compute-sanitizer and cuda-gdb]]
- [[Binary Instrumentation with NVBit]]
- [[GPU Memory Model Testing and Verification]]
- [[Rounding-Error Analysis for GPU Kernels]]
- [[Tensor Core Accumulation Numerics]]
- [[Deterministic and Batch-Invariant Kernels]]
- [[Floating-Point Semantics]]
- [[Correctly Rounded Math Libraries]]
- [[PTX and SASS]]
- [[Triton]]
- [[ROCm and HIP]]
- [[cuBLAS and cuDNN]]
- [[GEMM Autotuning and Kernel Selection]]
- [[Sanitizers]]
- [[GPU Kernel Compilers]]
- [[ML Compilers]]
- [[LLM-Written Kernels]]
