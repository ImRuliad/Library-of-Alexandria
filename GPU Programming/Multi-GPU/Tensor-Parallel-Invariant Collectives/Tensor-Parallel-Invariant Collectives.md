---
tags:
  - gpu-programming
  - multi-gpu
  - nccl
  - all-reduce
  - collectives
  - determinism
  - reproducibility
  - tensor-parallelism
  - batch-invariance
  - floating-point
status: complete
sources:
  - https://arxiv.org/pdf/2511.17826
  - https://arxiv.org/html/2511.17826v1
  - https://arxiv.org/html/2511.17826v2
  - https://raw.githubusercontent.com/vllm-project/vllm/main/csrc/custom_all_reduce.cuh
  - https://raw.githubusercontent.com/vllm-project/vllm/main/csrc/custom_collective_common.cuh
  - https://raw.githubusercontent.com/vllm-project/vllm/main/vllm/distributed/device_communicators/custom_all_reduce.py
  - https://docs.vllm.ai/en/stable/features/batch_invariance/
  - https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/deterministic-training.html
  - https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html
  - https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/
  - https://github.com/NVIDIA/nccl/issues/1055
  - https://github.com/NVIDIA/nccl/issues/1286
  - https://github.com/NVIDIA/nccl/issues/2090
  - https://arxiv.org/pdf/2507.04786
  - https://developer.nvidia.com/blog/understanding-nccl-tuning-to-accelerate-gpu-to-gpu-communication
  - https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html
  - https://arxiv.org/pdf/2504.09014
  - https://arxiv.org/pdf/2611.10611
  - https://arxiv.org/pdf/2608.14376
  - https://intel.com/content/www/us/en/docs/mpi-library/developer-reference-linux/2021-15/i-mpi-adjust-family-environment-variables.html
  - https://bebop.cs.berkeley.edu/reproblas
  - https://publikationen.bibliothek.kit.edu/1000170326/152753632
  - https://sciety.org/articles/activity/10.1101/2025.06.02.656320
  - https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
  - https://proceedings.mlr.press/v306/zhang26ag.html
created: 2026-11-29
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#An All-Reduce Is a Bracketing|An All-Reduce Is a Bracketing]]
    - [[#Five Levels of Collective Determinism|Five Levels of Collective Determinism]]
    - [[#How Each NCCL Algorithm Orders the Sum|How Each NCCL Algorithm Orders the Sum]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Pinning NCCL: Ring Only|Pinning NCCL: Ring Only]]
    - [[#Fixed Rank-Order All-Reduce|Fixed Rank-Order All-Reduce]]
    - [[#Tree All-Reduce That Matches the Matmul (TBIK)|Tree All-Reduce That Matches the Matmul (TBIK)]]
    - [[#Order-Independent Accumulators|Order-Independent Accumulators]]
    - [[#Cost Model and Worked Example|Cost Model and Worked Example]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An all-reduce is a sum, and a floating-point sum's bits depend on the order of its additions. Standard collectives pick that order from message size, buffer offset, channel count, topology and the number of GPUs, so the same tensor can come back with different low bits; invariant collectives fix the order on purpose.*

- **Every all-reduce algorithm is a bracketing.** Ring adds one rank's value at a time to a running total; NCCL's tree uses a chain inside the node and a binary tree across nodes; NVLS adds inside the NVSwitch. Same math, different rounding ([Demystifying NCCL](https://arxiv.org/pdf/2507.04786); [NCCL #1055](https://github.com/NVIDIA/nccl/issues/1055)).
- **Run-to-run is easy, invariance is not.** Megatron's deterministic mode pins `NCCL_ALGO=Ring` because "Ring's reduction order is fixed by topology", but it admits the pin does not fix "the physical ring an allocation receives" ([Megatron Core](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)). Ring's order also changes with where an element sits in the buffer, so it is not batch-invariant ([CoRun](https://arxiv.org/pdf/2608.14376)).
- **Fixed rank-order kernels give batch invariance.** vLLM's custom all-reduce sums every element as rank 0, then 1, 2, ... in FP32, in both its one-shot and two-shot kernels, so all ranks get identical bits and the order never depends on message size ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/main/csrc/custom_all_reduce.cuh)). DETENT's version costs 1.003x stock for one-shot and 1.10 to 1.21x for two-shot ([DETENT](https://arxiv.org/pdf/2611.10611)).
- **Tensor-parallel invariance needs a tree.** Getting the same bits at TP=1, 2, 4 and 8 requires the cross-GPU reduction to be the top levels of the *same* binary tree the matmul uses inside one GPU. TBIK does this with an all-gather plus pairwise summation; on four H20s with NVLink its all-reduce adds at most 10% ([TBIK v2](https://arxiv.org/html/2511.17826v2)).
- **Nov 2026:** NCCL 2.32 has no deterministic mode; one is listed only as "under consideration" on its roadmap ([NCCL #2090](https://github.com/NVIDIA/nccl/issues/2090)). Frameworks pin algorithms or ship their own kernels.

## ***The Problem***
---
*[[Distributed Training|Tensor-parallel]] layers end in an all-reduce, and the all-reduce is the one reduction in the model that the GPU kernel writer does not control. If its order moves, every batch-invariant kernel upstream is wasted.*

In tensor parallelism, a row-parallel layer (the attention output projection or the MLP down projection) gives each GPU a slice of the $K$ dimension. Each GPU computes a partial result, and an all-reduce sums the partials ([[Deterministic and Batch-Invariant Kernels#Across GPUs: Tensor-Parallel Invariance|Deterministic and Batch-Invariant Kernels]]). Four things can change the bits of that sum:

| What changes | Why the order moves | Who it hurts |
|---|---|---|
| **Message size** (batch size) | Libraries switch algorithm and protocol by bytes: ring vs tree vs NVLS, one-shot vs two-shot | Serving: the same prompt gives different tokens depending on who else is in the batch |
| **Buffer offset** | Ring starts each chunk at a different rank, and each channel takes a different path | Serving: a row's bits depend on where it was packed |
| **Topology or allocation** | Ring order follows the physical ring; tree shape follows node placement | Training: a resumed job on new nodes drifts from the original |
| **Number of GPUs (TP size)** | At TP=1 one GPU sums all $K$ terms; at TP=4 the all-reduce adds four partials | RL: the trainer (often TP=1) and the rollout engine (TP=4 or 8) disagree on log-probabilities |

The last row is why the topic got attention in 2025 and 2026. RL for LLMs computes token probabilities twice, once in the inference engine that samples and once in the trainer that updates, and any bit difference turns an on-policy algorithm into a slightly off-policy one. TBIK's GSM8K GRPO run reached Pass@1 0.73 with TP-invariant kernels against 0.60 with plain BF16 ([Zhang et al.](https://arxiv.org/pdf/2511.17826); [[RL for Reasoning]]).

## ***Foundations***
---
*Three ideas carry the note: an all-reduce chooses a bracketing, determinism comes in levels, and each NCCL algorithm brackets differently.*

### An All-Reduce Is a Bracketing

Floating-point addition is not associative: $(a + b) + c$ can round differently from $a + (b + c)$. An all-reduce over $p$ GPUs computes, for every element $i$,

$$
y_i = \sum_{r=0}^{p-1} x_i^{(r)}
$$

*In words:* each output element is the sum of that element from every GPU. The formula hides the bracketing. Four GPUs can give $((x^{(0)} + x^{(1)}) + x^{(2)}) + x^{(3)}$ (sequential), $(x^{(0)} + x^{(1)}) + (x^{(2)} + x^{(3)})$ (tree), or $((x^{(2)} + x^{(3)}) + x^{(0)}) + x^{(1)}$ (a ring that started at rank 2). Each is correct to within rounding and each can produce different low bits.

*Tiny example in BF16 (8 bits of mantissa, so values near 256 are spaced 2 apart):* with partials $256, 1, 1, -256$, sequential order gives $256 + 1 = 256$ (rounds back), $256 + 1 = 256$, $256 - 256 = 0$. Tree order gives $(256 + 1) + (1 - 256)$, where $256 + 1$ again rounds to $256$, so $256 + (-255) = 1$. Same four numbers, answers 0 and 1 (the exact sum is 2).

Precision of the running total matters as much as its order. A kernel that loads BF16 partials, sums them in FP32 and rounds once (as vLLM's does) loses less than one that rounds to BF16 after every hop. NCCL's maintainer notes the accuracy side too: ring "is adding one value to the sum of n values", so small values can be swallowed, while a binary tree adds sums of similar size and is "better in general" ([NCCL #1055](https://github.com/NVIDIA/nccl/issues/1055)).

### Five Levels of Collective Determinism

Each level adds a condition under which the bits must stay the same. In practice each mechanism below reaches the levels above it in the table, but the levels are not strictly nested (Intel MPI's topology-free mode, for example, says nothing about message size).

| Level | Same bits when... | Typical mechanism | Example |
|---|---|---|---|
| **1. Rank-consistent** | ...compared across the ranks of one call | Each element is reduced once and copied, or every rank uses the same order | NCCL ring and tree; vLLM's one-shot comment: "we don't reorder the address so the accumulation order is the same for all ranks" ([vLLM](https://raw.githubusercontent.com/vllm-project/vllm/main/csrc/custom_all_reduce.cuh)) |
| **2. Run-to-run** | ...the same job repeats on the same allocation | Pin the algorithm, protocol and channels | `NCCL_ALGO=Ring` in Megatron; AMD Primus sets the same ([[Deterministic and Batch-Invariant Kernels]]) |
| **3. Batch- or position-invariant** | ...the tensor is larger or smaller, or a row moves within it | Order depends only on rank index, never on size or offset | vLLM batch-invariant mode, DETENT, CoRun |
| **4. Topology-invariant** | ...the job lands on different nodes or a different cluster | Ignore rank placement and topology when choosing the algorithm | Intel MPI `I_MPI_CBWR=2` ([Intel](https://intel.com/content/www/us/en/docs/mpi-library/developer-reference-linux/2021-15/i-mpi-adjust-family-environment-variables.html)) |
| **5. Parallelism-invariant** | ...the number of GPUs changes | A global reduction tree that GPUs cut at different levels, or an order-free accumulator | TBIK; ReproBLAS binned MPI reductions |

Level 1 is not free in hand-written kernels. A one-shot kernel where each rank adds its own value first and then the others would give each rank a different answer, and downstream replicated work (a LayerNorm computed on every rank) would diverge. That is exactly the bug the vLLM comment rules out.

### How Each NCCL Algorithm Orders the Sum

NCCL picks an algorithm and a protocol per call from "GPU, topology, network, and algorithmic properties", including message size, and runs one CUDA block per *channel* ([NVIDIA tuning blog](https://developer.nvidia.com/blog/understanding-nccl-tuning-to-accelerate-gpu-to-gpu-communication); [[Multi-GPU Communication - NVLink and NCCL]]). How each one brackets:

| Algorithm | Reduction pattern | Order depends on | Deterministic status in Megatron |
|---|---|---|---|
| **Ring** | Reduce-scatter: at each of $p-1$ hops the receiver does `recvReduceSend`, adding its segment to the incoming partial; then an all-gather copies the finished segments ([Demystifying NCCL](https://arxiv.org/pdf/2507.04786)) | Ring order (physical topology), which rank starts each segment (offset), channel count | Required default: "bit-exact across runs" within an allocation |
| **Tree** | Double binary tree across nodes; "Inside each node, NCCL links the local GPUs in a simple chain"; reduce up, broadcast down | Chain order inside the node, tree shape across nodes | Rejected: "its reduction order is not user-controllable" |
| **NVLS / NVLSTree** | In-switch reduction through NVLink SHARP, configured by mapping multicast buffer addresses; switch internals are "opaque to the NCCL and CUDA SW stack" ([NCCL #1286](https://github.com/NVIDIA/nccl/issues/1286)) | Not in NCCL's docs; Thinking Machines state in passing that "NVLink-Sharp in-switch reductions are deterministic on Blackwell" ([Thinking Machines](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)) | Not validated; users may ban it with `^NVLS` |
| **CollNet Direct / Chain** | SHARP-capable network switches reduce across nodes | Switch hardware | Listed as accepted values |

Two details make ring order shift even with the algorithm pinned. First, each segment of the buffer starts its trip around the ring at a different rank, so the order for element $i$ depends on which segment $i$ falls in; CoRun names ring all-reduce as one of the operators that "remain position-dependent" ([CoRun](https://arxiv.org/pdf/2608.14376)). Second, "each channel goes through a different path, and therefore performs operations in a different order", and "Changing the number of channels will change which offset uses which path" ([NCCL #1055](https://github.com/NVIDIA/nccl/issues/1055)). NCCL sizes its channel count by message size, using fewer for small messages ([Demystifying NCCL](https://arxiv.org/pdf/2507.04786)).

## ***How We Got Here***
---
*HPC solved run-to-run and core-count reproducibility for MPI years before LLMs needed it; LLM serving rediscovered the problem through batch invariance in 2025 and pushed it to tensor-parallel invariance in 2026.*

```mermaid
timeline
    title Reproducible collectives
    HPC era : Intel MPI conditional bitwise reproducibility (I_MPI_CBWR)
            : ReproBLAS binned sums with MPI reduction operators
    2019 : NCCL 2.4 adds double binary trees
    2022 : Core-count independent reproducible reduce (KIT thesis)
    2025 : ReproRed all-reduce, 13 to 93% over non-reproducible (Jun)
         : Batch invariance in LLM inference (Thinking Machines, Sep)
         : TBIK v1 - tree all-reduce for TP invariance (Nov)
    2026 : TBIK v2 on NVLink, all-reduce at most 10% overhead (May)
         : CoRun names ring all-reduce as position-dependent (Aug)
         : Megatron bitwise-deterministic pretraining at 3,072 GPUs (Oct)
         : DETENT fixed rank-order all-reduce near stock speed (Nov)
```

| Period | What changed | Source |
|---|---|---|
| HPC MPI | Intel MPI's `I_MPI_CBWR` returns "the same floating-point results from run to run in case of the same number of MPI ranks"; mode 1 disables topology-aware collectives, mode 2 also ignores CPU and interconnect "during algorithm selection" so results match "on different clusters" | [Intel MPI reference](https://intel.com/content/www/us/en/docs/mpi-library/developer-reference-linux/2021-15/i-mpi-adjust-family-environment-variables.html) |
| HPC MPI | ReproBLAS's `binnedMPI.h` gives reduction operators that are reproducible "regardless of the reduction tree shape used by MPI", with under 1.2x slowdown for a million doubles on 512+ cores | [ReproBLAS](https://bebop.cs.berkeley.edu/reproblas) |
| 2022 to 2025 | Stelz, Hübner and Stamatakis fix a global binary tree over the data and give each process a subtree, so the order "is fixed and independent of the core-count"; the 2025 ReproRed all-reduces 4.1 million operands on 48 to 768 cores in 19.7 to 48.6 µs, 13 to 93% slower than a non-reproducible all-reduce | [KIT thesis](https://publikationen.bibliothek.kit.edu/1000170326/152753632); [bioRxiv 2025](https://sciety.org/articles/activity/10.1101/2025.06.02.656320) |
| Sep 2025 | Thinking Machines show that varying batch size, not concurrency, causes most LLM inference nondeterminism (they put "Reductions related to parallelism" out of scope); serving engines add batch-invariant modes and fixed-order all-reduces | [Thinking Machines](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/); [vLLM docs](https://docs.vllm.ai/en/stable/features/batch_invariance/) |
| Nov 2025 to May 2026 | TBIK applies the global-tree idea from HPC to GPU matmul plus all-reduce, making outputs identical across TP=1/2/4/8 | [TBIK](https://arxiv.org/pdf/2511.17826) |
| 2026 | Megatron ships a deterministic mode that pins NCCL's algorithm and fails closed on unvalidated choices; DETENT and CoRun cut the cost of serving determinism | [Megatron Core](https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/deterministic-training.html); [DETENT](https://arxiv.org/pdf/2611.10611) |

TBIK and the KIT work share one construction: both make the reduction order a property of the *data* (a fixed tree over element indices) rather than of the *machine* (how many workers there are). Whether TBIK drew on the HPC work was not checked for this note.

## ***How It Works***
---
*Four approaches, from cheapest and weakest to most expensive and strongest: pin NCCL's ring, write a fixed rank-order kernel, make the all-reduce the top of the matmul's tree, or use an accumulator whose result does not depend on order at all.*

### Pinning NCCL: Ring Only

The cheapest step is to stop NCCL from switching. Megatron's `--deterministic-mode` sets `NCCL_ALGO=Ring` if unset, accepts only values from `{Ring, CollnetDirect, CollnetChain, ^NVLS}`, and "fails hard with an assertion" on anything else ([Megatron Core](https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/deterministic-training.html)). It also rejects `--tp-comm-overlap`, because "Overlapped collective ordering is not reproducible" ([op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html); [[Compute-Communication Overlap for Tensor Parallelism]]). Collectives that only move data (all-gather, all-to-all, broadcast) are "deterministic as-is" because they add nothing.

What this buys: level 2. Training repeats bit for bit on the same nodes; NVIDIA reports bitwise-deterministic Nemotron runs at about 1.5 to 2% step-time overhead on 2,432 to 3,072 GPUs, much of the work being fixes to non-collective kernels such as grouped GEMMs ([NVIDIA, Oct 2026](https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/)). What it doesn't: "`NCCL_ALGO=Ring` pins the algorithm but not the physical ring an allocation receives", so a job moved to different nodes is only bit-exact if the topology is identical ([op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)). And ring is still position-dependent, so pinning it does not make serving batch-invariant.

NVIDIA's own tuning guidance warns that `NCCL_ALGO` and `NCCL_PROTO` are process-global, may be cached for the process lifetime, and are "recommended for benchmarking, as opposed to operation"; tuner plugins are the supported way to override choices ([NVIDIA tuning blog](https://developer.nvidia.com/blog/understanding-nccl-tuning-to-accelerate-gpu-to-gpu-communication)). Determinism is the one case where pinning is the point.

### Fixed Rank-Order All-Reduce

Within one NVSwitch node every GPU can read every other GPU's memory directly (CUDA IPC or symmetric memory, see [[GPU-Initiated Communication with NVSHMEM]] and [[Symmetric Memory Programming in PyTorch]]). That lets a kernel choose the order itself. vLLM's custom all-reduce is the clearest public example:

```cuda
// Simplified from vllm/csrc/custom_all_reduce.cuh and custom_collective_common.cuh
template <int ngpus>
__global__ void allreduce_one_shot(const bf16x8* const* ptrs, // ptrs[r]: rank r's buffer
                                   bf16x8* out, int n) {
  barrier_at_start();                                  // every rank's input is ready
  for (int i = blockIdx.x * blockDim.x + threadIdx.x; i < n;
       i += gridDim.x * blockDim.x) {
    float8 acc = upcast(ptrs[0][i]);                   // always start at rank 0
    for (int r = 1; r < ngpus; ++r)
      acc += upcast(ptrs[r][i]);                       // then 1, 2, ..., ngpus-1
    out[i] = downcast_bf16(acc);                       // round to BF16 once
  }
  barrier_at_end();                                    // nobody reuses buffers early
}
```

Line by line:

- `ptrs[r]` points at rank $r$'s input buffer, mapped into this GPU's address space. The array is in absolute rank order and is *not* rotated, so every rank walks it the same way. The source says so: "we don't reorder the address so the accumulation order is the same for all ranks, ensuring bitwise identical results."
- Each thread handles a packed 16-byte vector (eight BF16 values). That packing is why vLLM requires the all-reduce size to be a multiple of 16 bytes; tensors that aren't can fall back to NCCL, which breaks batch invariance for them ([vLLM docs](https://docs.vllm.ai/en/stable/features/batch_invariance/)).
- `upcast` converts to an FP32 accumulator (`using A = array_t<float, 16 / sizeof(T)>`), so there is one rounding to BF16 at the end instead of one per rank ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/main/csrc/custom_collective_common.cuh)).
- The order for element $i$ is $0, 1, \dots, p-1$ whatever the message size or offset. That is level 3.

The **two-shot** kernel splits the buffer into $p$ parts. In stage 1 each rank reduces only its part (a reduce-scatter), in stage 2 it copies the other parts from the peers (an all-gather). vLLM keeps "Absolute rank order (same as 1-stage)" for the stage-1 sums and rotates only the gather, so switching between one-shot and two-shot (by default at 256 KiB for 6 or 8 GPUs, 512 KiB for 4) does not change any bit ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/main/csrc/custom_all_reduce.cuh)). In batch-invariant mode vLLM also routes *every* eligible tensor to this kernel, splitting inputs larger than its 8 MiB buffer into fixed chunks instead of handing them to NCCL, and disables its size-gated reduce-scatter path because "The size gates below would switch backends per batch" ([vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/main/vllm/distributed/device_communicators/custom_all_reduce.py)).

DETENT built its own version ("Our all-reduce kernels sum each element in a fixed rank order") and measured it against stock vLLM and SGLang kernel choices on four H100s: equal time for one-shot push (1.003x), 1.10 to 1.21x for two-shot pull, and 0.6 to 2.8% added GPU time per output token when swapped in with its GEMMs ([DETENT](https://arxiv.org/pdf/2611.10611)).

The limit: sequential order $((x^{(0)} + x^{(1)}) + x^{(2)}) + x^{(3)}$ is not a bracketing that any single-GPU kernel would use for the same $K$ dimension, so the result still changes with TP size.

### Tree All-Reduce That Matches the Matmul (TBIK)

The fix for TP size is to make the whole computation one binary tree over the $K$ dimension. Split $K$ into $T$ tiles and give each of $C$ GPUs a contiguous block of $T/C$ tiles:

```mermaid
flowchart TB
    subgraph G0["GPU 0 (tiles 0-3)"]
        t01["t0+t1"] --> a["(t0+t1)+(t2+t3)"]
        t23["t2+t3"] --> a
    end
    subgraph G1["GPU 1 (tiles 4-7)"]
        t45["t4+t5"] --> b["(t4+t5)+(t6+t7)"]
        t67["t6+t7"] --> b
    end
    a --> root["Cross-GPU level: a + b"]
    b --> root
    root --> y["Output element: identical to one GPU summing tiles 0-7 as a binary tree"]
```

- **Inside each GPU** a Triton matmul keeps a small stack of accumulators (one per tree level) and merges two partial sums whenever a level has a pair, so its local result is exactly the subtree over its tiles ([TBIK v1](https://arxiv.org/html/2511.17826v1)).
- **Across GPUs** the partials are combined by the remaining top levels of the same tree. TBIK does not use NCCL's tree "because NCCL only allows users to specify a tree topology across nodes, while within each node it still defaults to a chain-based reduction." Its Algorithm 2 all-gathers all $W$ partials into a list $R$ and then, for $\log_2 W$ levels, does `R[left] += R[left + 2^(l-1)]`, pairing neighbours, then pairs of pairs (same source).
- **Why a balanced tree:** cutting a balanced binary tree at any level leaves subtrees of equal shape, so TP=1, 2, 4 and 8 produce the same bracketing. A sequential order does not have that property: $((P_0 + P_1) + P_2) + P_3 \neq (P_0 + P_1) + (P_2 + P_3)$. TBIK's Theorem 1 requires the tiles to be "evenly partitioned" and $C$ to be "a power of two"; for tile counts that aren't powers of two it adapts the first-level grouping, which works "as long as TK/(C×Kfirst) ≥ TPmax" ([TBIK v1](https://arxiv.org/html/2511.17826v1)).
- **Precision of the partials** has to match the precision of the tree's internal nodes, or the cross-GPU levels would round where the single-GPU tree doesn't. That follows from the construction; the paper's kernel code is in its appendix D.2, which was not read for this note.

The core of the cross-GPU step, in the same style as the vLLM kernel:

```cuda
// After an all-gather, every rank holds all W partials for element i, in rank order.
float v[8];
for (int r = 0; r < W; ++r) v[r] = partials[r][i];     // FP32 partials
for (int s = 1; s < W; s *= 2)                         // log2(W) levels
  for (int r = 0; r + s < W; r += 2 * s)
    v[r] += v[r + s];                                  // (0+1), (2+3), then (01+23)...
out[i] = __float2bfloat16(v[0]);                       // one rounding at the end
```

- The inner loop pairs index $r$ with $r + s$, which is the pairwise schedule of TBIK's Algorithm 2. Every rank runs the same loop on the same gathered data, so all ranks agree (level 1) and the order depends only on rank index (level 3).
- The all-gather moves every partial to every GPU, which is the same traffic as a one-shot all-reduce. That is the cost discussed below.

**Measured cost.** v1, on four L40S GPUs without NVLink, found the tree all-reduce added "roughly 60% to 180%" over NCCL and accounted for 28 to 50% end-to-end overhead, blamed on "our naive implementation and the absence of NVLink." v2 (29 May 2026) re-measured on "four NVIDIA H20 GPUs with NVLink": Qwen3-8B at TP=4, batch 64, costs 22 to 63% over BF16 in total, of which the all-reduce "incurs a maximum of 10% overhead" and the tree matmul 2 to 25% ([TBIK v1](https://arxiv.org/html/2511.17826v1); [TBIK v2](https://arxiv.org/html/2511.17826v2)). With it, vLLM at TP=4 and FSDP at TP=1 produce bit-identical token probabilities.

### Order-Independent Accumulators

The other route to level 5 removes order from the problem. ReproBLAS splits each value across fixed exponent "bins" so that adds within a bin are exact, and ships MPI reduction operators for those binned types that give the same sum "regardless of the reduction tree shape used by MPI" and "regardless of the number of processors" ([ReproBLAS](https://bebop.cs.berkeley.edu/reproblas)). The price is that a reduced value is several words instead of one, and its default setting "requires approximately 9n floating point operations." For a bandwidth-bound GPU all-reduce, sending a multi-word accumulator per element would multiply the bytes on the wire, which is likely why no LLM framework does this today. It would work for any TP size, powers of two or not. The single-GPU side of this idea, including CCCL's `gpu_to_gpu` mode, belongs to [[Reproducible Floating-Point Summation]].

### Cost Model and Worked Example

A standard latency-bandwidth (alpha-beta) model, per call, for $p$ GPUs, message size $S$ bytes, per-step latency $\alpha$ and per-direction link bandwidth $B$:

$$
T_{\text{ring}} \approx 2(p-1)\,\alpha + \frac{2(p-1)}{p}\cdot\frac{S}{B}
\qquad
T_{\text{2-shot}} \approx 2\alpha + \frac{2(p-1)}{p}\cdot\frac{S}{B}
$$

$$
T_{\text{1-shot}} \approx T_{\text{gather+tree}} \approx \alpha + \frac{(p-1)\,S}{B}
\qquad
T_{\text{NVLS}} \approx 2\alpha + \frac{S}{B}
$$

*In words:* ring and two-shot both move about $2S$ bytes through each GPU, but ring pays latency at every one of its $2(p-1)$ hops while two-shot synchronizes twice. One-shot, and TBIK's gather-then-tree, have every GPU read all $p-1$ peers' full buffers: one sync, but $(p-1)S$ bytes. NVLS sends $S$ once and lets the switch add. The ring and NVLS byte counts match [[Multi-GPU Communication - NVLink and NCCL]]; MSCCL++ describes the same split, calling two-phase "more bandwidth-efficient" and one-phase "suitable for small message sizes" ([MSCCL++](https://arxiv.org/pdf/2504.09014)).

*Worked example* (H100 SXM, $p = 8$, $B = 450$ GB/s per direction; $\alpha = 1$ µs is an illustrative per-step latency, the order of NCCL's LL per-hop latency measured on GH200 in [Demystifying NCCL](https://arxiv.org/pdf/2507.04786)). Hidden size 8,192, BF16:

| Case | $S$ | Ring | Two-shot (fixed order) | One-shot / gather+tree | NVLS |
|---|---|---|---|---|---|
| Decode, 64 tokens | 1.05 MB | $14 + 4.1 \approx 18$ µs | $2 + 4.1 \approx 6$ µs | $1 + 16.3 \approx 17$ µs | $2 + 2.3 \approx 4$ µs |
| Prefill, 8,192 tokens | 134 MB | $\approx 0.52$ ms | $\approx 0.52$ ms | $\approx 2.1$ ms | $\approx 0.30$ ms |

How to read it:

- **Fixed rank order is nearly free.** Two-shot with absolute rank order moves the same bytes as ring, which is why DETENT and vLLM lose little. The one-shot/two-shot crossover in this model is where $\alpha = 5.25\,S/B$, about 86 KB here; vLLM's measured threshold of 256 KiB at 8 GPUs is the same order of magnitude.
- **TP invariance via gather is expensive at prefill.** Moving every partial to every GPU is 4x ring's bytes at $p = 8$ (and 8x if the partials are FP32), which matches TBIK v1's large prefill overhead without NVLink. A tree that reduces as it goes (a reduce-scatter whose per-element order follows the tree, then an all-gather) would cut that to ring's bytes; no public kernel doing that was found for this note.
- **The fastest option gives up control.** NVLS wins on bytes, but its order is decided in switch hardware that NCCL calls opaque. Even where it is run-to-run deterministic (Thinking Machines say so for Blackwell), nobody outside NVIDIA can make its order match a software tree, so it cannot give TP invariance, and Megatron does not validate it.

## ***Where It Is Now***
---
*As of late November 2026, invariance is a framework feature, not a library feature: NCCL offers knobs, and serving and training frameworks build the guarantees on top.*

- **NCCL (2.32.3 docs current).** No deterministic mode. The public roadmap lists "Add a deterministic mode for collectives to improve reproducibility and make debugging large-scale runs easier" under features *under consideration*, with no date; the committed Q2 2026 items are symmetric-memory kernels, Lamport-style low-latency schemes, PAT for NVLS and a cost-model rework ([NCCL #2090](https://github.com/NVIDIA/nccl/issues/2090); [NCCL env docs](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html)).
- **Megatron Core.** Deterministic mode pins Ring, rejects Tree and TP communication overlap, and lists cross-allocation TP all-reduce and DP gradient reduce-scatter as an "open gap" ([op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)). Bitwise-deterministic pretraining is reported at 3,072 GPUs for about 1.5% ([NVIDIA, Oct 2026](https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/)).
- **vLLM.** `VLLM_BATCH_INVARIANT=1` keeps the custom all-reduce with absolute rank order and FP32 accumulation for both stages, sends every eligible tensor through it, and disables FlashInfer, AITER and QuickReduce all-reduces and the multi-node NVLink multimem path ([vLLM docs](https://docs.vllm.ai/en/stable/features/batch_invariance/); [vLLM source](https://raw.githubusercontent.com/vllm-project/vllm/main/vllm/distributed/device_communicators/custom_all_reduce.py)). Its custom kernel supports 2, 4, 6 or 8 GPUs in a fully connected node only.
- **SGLang.** DETENT's measurements describe SGLang's deterministic baseline as an NCCL tree with fixed channels, and vLLM's older deterministic baseline as one channel ([DETENT](https://arxiv.org/pdf/2611.10611)). SGLang's own docs list attention backends, not collective settings.
- **Research.** TBIK (TP invariance, ICML 2026), DETENT (fixed rank-order kernels near stock speed, Nov 2026), CoRun (fixed-tree collectives inside a padding-based design, Aug 2026). None claims reproducibility across GPU generations or library versions; CoRun explicitly "does not claim reproducibility across hardware architectures, kernel versions, numerical formats" ([CoRun](https://arxiv.org/pdf/2608.14376)).

## ***Trade-offs & Open Problems***
---
*Each step up the determinism ladder costs bandwidth, flexibility or speed, and two gaps (in-switch reduction and overlap) have no good answer yet.*

| Approach | Level reached | Costs | Breaks when |
|---|---|---|---|
| Pin `NCCL_ALGO=Ring` | 2 (run-to-run) | Lose tree and NVLS speed at small and large sizes; latency grows with $p$ | Nodes or topology change; batch size changes (position-dependent) |
| Fixed rank-order one-/two-shot | 3 (batch-invariant) | About 1.0 to 1.2x stock in DETENT; needs all-to-all NVLink and buffer registration | TP size changes; tensor not a multiple of 16 bytes (vLLM); more than 8 GPUs or multi-node |
| Global tree (TBIK) | 5 for power-of-two TP | Tree matmul about 63% of cuBLAS BF16 at large batch; gather all-reduce up to 10% (NVLink) or far more (PCIe) | TP size not a power of two; tile count too small for the largest TP |
| Binned accumulators | 5 for any $p$ | Several words per value on the wire; about 9n flops per sum | Bandwidth-bound workloads; not shipped in LLM stacks |

Open problems:

- **In-switch reduction.** NVLS and SHARP are the fastest all-reduce paths on NVSwitch systems, and their reduction order is hidden in hardware. The only statement found that it is fixed is a one-line remark that "NVLink-Sharp in-switch reductions are deterministic on Blackwell" ([Thinking Machines](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)); no NVIDIA document read for this note specifies the order. Run-to-run determinism would not be enough for TP invariance anyway, so invariant modes give these paths up.
- **Overlap.** Splitting an all-reduce into tiles to overlap it with the GEMM ([[Compute-Communication Overlap for Tensor Parallelism]]) changes when and in what grouping partials meet; Megatron simply rejects it in deterministic mode. A tile-overlapped collective with a fixed per-element order is an open engineering problem.
- **A bandwidth-optimal TP-invariant all-reduce.** TBIK's gather moves $(p-1)S$ bytes. A reduce-scatter whose per-element order follows the global tree would move ring's $\approx 2S$; it needs either all-to-all reads (fine inside an NVSwitch node) or a tree-shaped pipeline across nodes.
- **Multi-node.** Every fixed-order kernel above is single-node. Across nodes, Megatron's open gap stands: the physical ring an allocation gets decides the bits. Intel MPI's strict mode shows the fix (ignore topology during algorithm selection), at a performance cost.
- **Accuracy vs reproducibility.** A fixed sequential order is reproducible but adds small partials to a large running total, the pattern NCCL's maintainer calls worse for precision than a tree ([NCCL #1055](https://github.com/NVIDIA/nccl/issues/1055)). FP32 accumulation hides most of this at TP $\le$ 8.
- **Expert parallelism.** All-to-all dispatch and combine only move data and are deterministic as-is; the weighted sum of each token's top-k expert outputs is a reduction whose order matters, and it lives in the combine kernel ([[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]).

## ***Resources***
---
*Primary sources first: the TBIK paper and vLLM's kernel source carry most of the mechanics; Megatron's catalog is the clearest statement of what NCCL can and cannot guarantee.*

**Papers**
- [Deterministic Inference across Tensor Parallel Sizes That Eliminates Training-Inference Mismatch](https://arxiv.org/pdf/2511.17826): Zhang et al., ICML 2026 ([PMLR v306](https://proceedings.mlr.press/v306/zhang26ag.html)). TBIK; [v1](https://arxiv.org/html/2511.17826v1) (L40S, PCIe) and [v2](https://arxiv.org/html/2511.17826v2) (H20, NVLink, 29 May 2026).
- [DETENT: Batch-Invariant LLM Serving and RL Rollouts at Near-Stock Speed](https://arxiv.org/pdf/2611.10611): Xin et al., Nov 2026. Fixed rank-order all-reduce costs.
- [CoRun: Padding is Simple and Efficient for Deterministic LLM Inference](https://arxiv.org/pdf/2608.14376): Zhao et al., Aug 2026. Ring all-reduce as position-dependent.
- [Demystifying NCCL: An In-depth Analysis of GPU Communication Protocols and Algorithms](https://arxiv.org/pdf/2507.04786): ring and tree steps, protocols, channels.
- [MSCCL++: Rethinking GPU Communication Abstractions for AI Inference](https://arxiv.org/pdf/2504.09014): one-phase vs two-phase all-pairs all-reduce.
- [Core-Count Independent Reproducible Reduce](https://publikationen.bibliothek.kit.edu/1000170326/152753632): Stelz, KIT 2022; [ReproRed, bioRxiv 2025](https://sciety.org/articles/activity/10.1101/2025.06.02.656320) (Stelz, Hübner, Stamatakis).

**Docs and code**
- [vLLM custom_all_reduce.cuh](https://raw.githubusercontent.com/vllm-project/vllm/main/csrc/custom_all_reduce.cuh), [custom_collective_common.cuh](https://raw.githubusercontent.com/vllm-project/vllm/main/csrc/custom_collective_common.cuh) and [custom_all_reduce.py](https://raw.githubusercontent.com/vllm-project/vllm/main/vllm/distributed/device_communicators/custom_all_reduce.py); [vLLM batch invariance docs](https://docs.vllm.ai/en/stable/features/batch_invariance/).
- [Megatron Core deterministic training](https://docs.nvidia.com/megatron-core/developer-guide/latest/user-guide/deterministic-training.html) and [determinism op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html).
- [Scale Bitwise-Deterministic Pretraining with NVIDIA Megatron Core](https://developer.nvidia.com/blog/scale-bitwise-deterministic-pretraining-with-nvidia-megatron-core/) (NVIDIA, Oct 2026).
- [Understanding NCCL Tuning](https://developer.nvidia.com/blog/understanding-nccl-tuning-to-accelerate-gpu-to-gpu-communication) (NVIDIA, Jul 2025); [NCCL environment variables](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html); [NCCL roadmap Q2 2026](https://github.com/NVIDIA/nccl/issues/2090).
- NCCL issues: [#1055 ring vs tree precision and channels](https://github.com/NVIDIA/nccl/issues/1055), [#1286 NVLS is handled in switch hardware](https://github.com/NVIDIA/nccl/issues/1286).
- [Intel MPI I_MPI_CBWR](https://intel.com/content/www/us/en/docs/mpi-library/developer-reference-linux/2021-15/i-mpi-adjust-family-environment-variables.html); [ReproBLAS](https://bebop.cs.berkeley.edu/reproblas).

**Background**
- [Defeating Nondeterminism in LLM Inference](https://www.thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) (Thinking Machines, Sep 2025).

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[Deterministic and Batch-Invariant Kernels]] — The single-GPU side: batch-invariant matmul, attention and norms that these collectives complete.
- [[Multi-GPU Communication - NVLink and NCCL]] — NCCL's algorithms, protocols, channels and the NVLink hardware underneath.
- [[Compute-Communication Overlap for Tensor Parallelism]] — Tile-level overlap, the optimization deterministic modes currently reject.
- [[GPU-Initiated Communication with NVSHMEM]] — Symmetric memory and device-side access that custom fixed-order kernels build on.
- [[Parallel Reduction and Scan]] — Reduction trees inside one GPU; the same bracketing question at block scale.
- [[Reproducible Floating-Point Summation]] — Binned and order-independent accumulators.
- [[Tiled Matrix Multiplication (GEMM)]] — The K-loop whose tree TBIK extends across GPUs.
- [[Triton]] — The language TBIK's tree matmul is written in.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Expert-parallel combine, the reduction all-to-all leaves behind.
- [[Collective Communication]] — The distributed-systems view: alpha-beta models and algorithm choice by message size.
- [[GPU Cluster Infrastructure]] — Ring all-reduce math and the topologies that decide ring order.
- [[RL for Reasoning]] — The trainer-vs-rollout mismatch that TP invariance removes.
- [[LLM Serving]] — Dynamic batching, the source of batch-dependent message sizes.
- [[Distributed Training]] — Tensor, data and pipeline parallelism, and where each all-reduce comes from.
- [[NCCL Device API and GPU-Initiated Networking]] — LSA and multimem calls for writing custom all-reduce kernels.
