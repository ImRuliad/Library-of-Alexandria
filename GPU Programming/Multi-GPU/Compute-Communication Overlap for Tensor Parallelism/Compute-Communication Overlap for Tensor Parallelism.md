---
tags:
  - gpu-programming
  - multi-gpu
  - tensor-parallelism
  - sequence-parallelism
  - communication-overlap
  - kernel-fusion
  - gemm
  - nccl
  - nvshmem
  - symmetric-memory
status: complete
sources:
  - https://arxiv.org/abs/1909.08053
  - https://arxiv.org/abs/2205.05198
  - https://dl.acm.org/doi/10.1145/3567955.3567959
  - https://arxiv.org/abs/2406.06858
  - https://arxiv.org/html/2406.06858v1
  - https://github.com/bytedance/flux
  - https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487
  - https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798
  - https://docs.pytorch.org/docs/main/symmetric_memory.html
  - https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/pytorch/module/base.py
  - https://docs.nvidia.com/nemo-framework/user-guide/26.02/nemotoolkit/features/optimizations/communication_overlap.html
  - https://docs.nvidia.com/nemo/megatron-bridge/latest/skills/nemo-mbridge-perf-tp-dp-comm-overlap/SKILL.html
  - https://docs.nvidia.com/cuda/cublasmp/usage/tp.html
  - https://docs.nvidia.com/cuda/cublasmp/release_notes/index.html
  - https://arxiv.org/html/2503.20313v3
  - https://proceedings.mlsys.org/paper_files/paper/2025/hash/c6ee784cbe46d854843e4c883a3321ef-Abstract-Conference.html
  - https://arxiv.org/abs/2504.19442
  - https://rocm.blogs.amd.com/software-tools-optimization/triton-distributed-c/README.html
  - https://arxiv.org/html/2504.19519v2
  - https://arxiv.org/html/2401.16677v1
  - https://arxiv.org/pdf/2505.11329
  - https://arxiv.org/html/2511.13940v1
  - https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/
  - https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/deviceapi.html
  - https://arxiv.org/pdf/2609.13585
  - https://arxiv.org/pdf/2609.11562
  - https://arxiv.org/html/2610.07098
  - https://arxiv.org/pdf/2606.09200
  - https://arxiv.org/html/2611.32057
  - https://docs.vllm.ai/en/stable/design/fusions/
  - https://arxiv.org/abs/2407.21783
  - https://jax-ml.github.io/scaling-book/sharding
  - https://docs.nvidia.com/nemo-framework/user-guide/24.07/nemotoolkit/features/optimizations/communication_overlap.html
  - https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/common/comm_gemm_overlap/comm_gemm_overlap.cpp
  - https://docs.nvidia.com/nemo/megatron-bridge/0.5.0/apidocs/bridge/bridge.training.comm_overlap.html
created: 2026-11-29
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Collectives Sit in a Tensor-Parallel Layer|Where the Collectives Sit in a Tensor-Parallel Layer]]
    - [[#Dependent vs Independent Communication|Dependent vs Independent Communication]]
    - [[#When Can the Transfer Hide Under the GEMM|When Can the Transfer Hide Under the GEMM]]
    - [[#Three Ways to Move the Bytes|Three Ways to Move the Bytes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Decomposition - Chunked Pipelining Across Kernels|Decomposition - Chunked Pipelining Across Kernels]]
    - [[#Ring Exchange - Transformer Engine Userbuffers|Ring Exchange - Transformer Engine Userbuffers]]
    - [[#Async TP in PyTorch|Async TP in PyTorch]]
    - [[#Fusion - Tile-Level Signals Inside One GEMM|Fusion - Tile-Level Signals Inside One GEMM]]
    - [[#Signaling Without Touching the GEMM|Signaling Without Touching the GEMM]]
    - [[#Compilers and DSLs for Overlapped Kernels|Compilers and DSLs for Overlapped Kernels]]
    - [[#Library Routes - cuBLASMp and the NCCL Device API|Library Routes - cuBLASMp and the NCCL Device API]]
    - [[#Inference - Small Batches and Token Splitting|Inference - Small Batches and Token Splitting]]
    - [[#Choosing a Design|Choosing a Design]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Tensor parallelism splits each big matrix multiply across GPUs and pays for it with an all-gather before and a reduce-scatter (or all-reduce) after. Compute-communication overlap hides that traffic under the GEMM that depends on it, by cutting both into pieces and starting each piece of math the moment its bytes land.*

- **The pattern:** with [[Distributed Training|sequence parallelism]] on, every tensor-parallel (TP) block is **AllGather → column-parallel GEMM → … → row-parallel GEMM → ReduceScatter** ([Korthikanti et al., 2022](https://arxiv.org/abs/2205.05198)). The GEMM needs the gathered input, and the reduce-scatter needs the GEMM's output, so the transfer is *dependent* and cannot simply run on another stream.
- **The trick:** split the dependent collective into $t$ point-to-point steps (or finer tiles) and the GEMM into matching pieces; compute on the shard you already have while the next one travels ([Wang et al., ASPLOS 2023](https://dl.acm.org/doi/10.1145/3567955.3567959)).
- **Two families:**
  1. **Decomposition** (chunked pipelining across several kernels): Transformer Engine's Userbuffers ring exchange, PyTorch async TP, XLA's collective matmul. Easy, works with stock GEMMs, but smaller GEMMs lose efficiency and partial waves add up.
  2. **Fusion** (tile-level signals inside one GEMM kernel): FLUX, TileLink, Triton-distributed, ParallelKittens, mKernel, cuBLASMp. Each thread block waits on a flag for its input tile, or writes its output tile straight into the peer's buffer.
- **When it can work:** a column-parallel GEMM after an all-gather does $\frac{t}{t-1}N_\text{local}$ FLOPs per byte received, and a row-parallel GEMM before a reduce-scatter does $\frac{t}{t-1}K_\text{local}$. If that is below the GPU's FLOPs-to-link-bandwidth ratio (about 2,200 on H100 NVLink, 2,500 on B200), some communication stays exposed however clever the kernel. For Llama-3-70B at TP=8 the MLP GEMMs hide easily and the attention projections do not.
- **Where it is now (Nov 2026):** overlap is standard in training stacks (Transformer Engine Userbuffers, PyTorch async TP, cuBLASMp 0.10 with NCCL symmetric memory). NCCL 2.28+ added a device API and zero-SM copy-engine collectives that make fused kernels easier to build. Inference engines mostly fuse the all-reduce with RMSNorm instead (vLLM, on by default on Hopper and Blackwell). Research has moved to multi-node fused kernels (mKernel), SM-budget tuning (Entwine, T-CCL), and, at the largest scale, to avoiding TP activation traffic altogether (NVIDIA's Generalized Tensor Parallelism, Nov 2026).

## ***The Problem***
---
*Tensor parallelism is the only way to split a single huge GEMM across GPUs, but it puts a collective on the critical path of every layer, twice in the forward pass and twice in the backward. Run naively, the tensor cores idle during every transfer.*

[[Multi-GPU Communication - NVLink and NCCL]] works through the cost: TP over 8 H100s on a layer with hidden size 8,192 and 8,192 tokens moves about 235 MB per GPU per all-reduce, roughly 0.5 ms over NVLink, twice per layer. Over 80 layers that is tens of milliseconds per forward pass of pure waiting. FLUX's authors put it plainly: tensor parallelism shrinks per-device work but adds communication that grows as a share of runtime as GPUs get faster ([FLUX](https://arxiv.org/html/2406.06858v1)).

Why not just put the collective on another stream, as data parallelism does with gradient all-reduce? Because the data is **dependent**:

| Step | Needs | Produces | Can it start early? |
|---|---|---|---|
| AllGather of $X$ (sequence shards) | Each GPU's shard of $X$ | Full $X$ on every GPU | Yes, as soon as the previous layer finishes |
| Column-parallel GEMM $Y = XW_\text{col}$ | **All** of $X$ | $Y$ split by columns | No: waits for the whole gather |
| Row-parallel GEMM $Z_p = Y_p W_\text{row}$ | Local $Y_p$ | Partial sums $Z_p$ on each GPU | Yes |
| ReduceScatter of $Z$ | **Finished** partial sums | Sequence shards of $Z = \sum_p Z_p$ | No: waits for the whole GEMM |

Three costs fall out:

- **Exposed communication.** The GEMM sits idle while the gather runs, and the links sit idle while the GEMM runs.
- **Granularity mismatch.** A collective is one big operation; a GEMM is thousands of independent output tiles. Nothing in a plain library call lets tile 17 start because rows 0 to 511 already arrived.
- **Resource contention.** Even when communication and compute run concurrently, NCCL's kernels occupy SMs and memory bandwidth that the GEMM wanted. PyTorch's team found NCCL send/recv could slow the overlapped matmul "sometimes by more than the SMs they consume" ([async TP post](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487)).

## ***Foundations***
---
*Four ideas carry the rest of the note: where the collectives sit in a Megatron-style layer, the difference between dependent and independent communication, the FLOPs-per-byte test for whether overlap can work at all, and the three hardware paths for moving the bytes.*

### Where the Collectives Sit in a Tensor-Parallel Layer

Megatron-LM's TP splits the first GEMM of each block by **columns** and the second by **rows**, so the pair needs only one collective in each direction ([Shoeybi et al., 2019](https://arxiv.org/abs/1909.08053)). Plain TP uses an all-reduce at the end of each block. Sequence parallelism (SP) splits the norm and dropout regions along the sequence and replaces each all-reduce with a reduce-scatter at the end of a block plus an all-gather at the start of the next, the same bytes but no duplicated activations ([Korthikanti et al., 2022](https://arxiv.org/abs/2205.05198)).

```mermaid
flowchart LR
    subgraph attn["Attention block"]
        AG1["AllGather X<br/>(seq shards → full)"] --> QKV["QKV GEMM<br/>column-parallel"]
        QKV --> ATT["Attention on local heads"]
        ATT --> O["Out-proj GEMM<br/>row-parallel"]
        O --> RS1["ReduceScatter<br/>(partial sums → seq shards)"]
    end
    subgraph mlp["MLP block"]
        AG2["AllGather"] --> FC1["FC1 (gate+up) GEMM<br/>column-parallel"]
        FC1 --> ACT["SwiGLU"]
        ACT --> FC2["FC2 (down) GEMM<br/>row-parallel"]
        FC2 --> RS2["ReduceScatter"]
    end
    RS1 --> NORM["RMSNorm on seq shard"] --> AG2
```

So the forward pass has four overlap pairs per layer, which Transformer Engine names exactly that way ([TE source](https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/pytorch/module/base.py)):

| Pair (TE name) | Collective | GEMM type |
|---|---|---|
| `qkv_fprop` | AllGather before | column-parallel |
| `proj_fprop` | ReduceScatter after | row-parallel |
| `fc1_fprop` | AllGather before | column-parallel |
| `fc2_fprop` | ReduceScatter after | row-parallel |

The backward pass mirrors it: the gradient of a column-parallel GEMM's input needs a reduce-scatter, the gradient of a row-parallel GEMM's input needs an all-gather, and weight-gradient GEMMs need the gathered activations again.

### Dependent vs Independent Communication

- **Independent** communication has no consumer waiting right now: a weight-gradient all-gather in the backward pass can run beside an unrelated GEMM. Overlapping it is a scheduling problem, solved with streams. NeMo calls this **bulk overlap** and turns it on by default ([NeMo docs](https://docs.nvidia.com/nemo-framework/user-guide/26.02/nemotoolkit/features/optimizations/communication_overlap.html)).
- **Dependent** communication feeds the very next kernel. Overlapping it needs **decomposition**: break the collective into steps and the GEMM into pieces whose inputs are those steps. Wang et al. formalized this for XLA: "decompose a collective into fine-grained communication operations paired with dependent computation", with a cost model that switches it on only when it pays ([ASPLOS 2023](https://dl.acm.org/doi/10.1145/3567955.3567959); [summary](https://the-mind-palace.github.io/blog/2023/google-comm-paper-ASPLOS23-spring)).

The decomposition is exact because matrix multiply distributes over row blocks. If $X = [X_0; X_1; \dots; X_{t-1}]$ (stacked by rows, one block per GPU), then

$$XW = [X_0W;\ X_1W;\ \dots;\ X_{t-1}W]$$

so a GPU can compute $X_iW$ as soon as block $X_i$ arrives. For the reduce-scatter side, $Z = \sum_p Y_pW_p$, and the rows of $Z$ that GPU $q$ owns can be accumulated piece by piece as partial results arrive.

### When Can the Transfer Hide Under the GEMM

Overlap can only hide communication if the GEMM takes at least as long as the transfer. Take a GEMM with $M$ rows (tokens), TP degree $t$, peak math rate $P$ and per-direction link bandwidth $B$, in BF16 (2 bytes).

**AllGather + column-parallel GEMM.** Each GPU receives $\frac{t-1}{t}MK$ elements and computes $2MKN_\text{local}$ FLOPs, where $N_\text{local}$ is its share of output columns:

$$I_\text{AG} = \frac{2MKN_\text{local}}{2 \cdot \frac{t-1}{t}MK} = \frac{t}{t-1}\,N_\text{local}\ \text{FLOP/byte}$$

**Row-parallel GEMM + ReduceScatter.** Each GPU computes $2MK_\text{local}N$ FLOPs and sends $\frac{t-1}{t}MN$ partial sums:

$$I_\text{RS} = \frac{t}{t-1}\,K_\text{local}\ \text{FLOP/byte}$$

Overlap can hide all the communication only when $I \ge P/B$. In plain words: each byte that crosses NVLink must buy at least $P/B$ FLOPs of the GEMM it feeds. Notice that $M$ cancels. The token count does not decide whether overlap is possible, only the **local slice of the weight matrix** does. $M$ decides whether there are enough tiles to pipeline at all, which is why small decode batches behave differently (see [[#Inference - Small Batches and Token Splitting|Inference]]).

**Worked example, Llama-3-70B at TP=8.** Shapes from Table 3 of the Llama 3 paper: hidden 8,192, FFN 28,672, 64 query heads and 8 KV heads, so heads of $8{,}192/64 = 128$ ([Llama 3](https://arxiv.org/abs/2407.21783)). Thresholds: H100 SXM $P/B \approx 989\,\text{TFLOP/s} / 450\,\text{GB/s} \approx 2{,}200$; B200 $\approx 2.25\,\text{PFLOP/s} / 900\,\text{GB/s} = 2{,}500$ (dense BF16 peaks, NVLink per direction; [[Blackwell Architecture]]).

| GEMM | Collective | Local dim | $I = \frac{8}{7}\times$ dim | H100 (2,200) | B200 (2,500) |
|---|---|---|---|---|---|
| QKV | AllGather | $N_\text{local} = (8{,}192 + 2 \cdot 1{,}024)/8 = 1{,}280$ | 1,463 | exposed | exposed |
| Out-proj | ReduceScatter | $K_\text{local} = 8{,}192/8 = 1{,}024$ | 1,170 | exposed | exposed |
| FC1 (gate+up) | AllGather | $N_\text{local} = 2 \cdot 28{,}672/8 = 7{,}168$ | 8,192 | hides | hides |
| FC2 (down) | ReduceScatter | $K_\text{local} = 28{,}672/8 = 3{,}584$ | 4,096 | hides | hides |

Reading the out-proj row on H100: the transfer takes about $2{,}200/1{,}170 \approx 1.9\times$ as long as the GEMM, so even perfect overlap leaves roughly $0.9/1.9 \approx 47\%$ of that reduce-scatter exposed. Drop to TP=4 and $K_\text{local}$ doubles: $I = \frac{4}{3}\cdot 2{,}048 \approx 2{,}731$, which clears both thresholds. These are peak-to-peak ratios; real GEMMs run below peak (which helps hiding) and real NVLink transfers run below peak too (which hurts), so treat the table as a first cut, not a prediction.

### Three Ways to Move the Bytes

How the bytes move decides how many SMs the GEMM loses. ParallelKittens measured the three NVLink paths on 1 GB transfers ([PK, Table 1](https://arxiv.org/html/2511.13940v1)):

| Mechanism | H100 | B200 | Granularity | SM cost |
|---|---|---|---|---|
| **Copy engine** (`cudaMemcpyAsync` peer copy) | 368.82 GB/s (82%) | 726.13 GB/s (81%) | Needs very large messages: "at least 256 MB" for over 80% | Zero SMs, host-initiated |
| **TMA** (bulk async copy from one thread) | 350.01 GB/s (78%) | 669.12 GB/s (74%) | Near peak with "only 2 KB messages" | About 15 SMs to saturate NVLink |
| **Register ld/st** (peer pointers, `multimem`) | 342.68 GB/s (76%) | 628.35 GB/s (70%) | 128 B | About 76 SMs; only path with in-switch reduction |

- Copy engines are what PyTorch async TP uses to leave every SM to the GEMM, at the price of coarse chunks ([async TP post](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487)).
- TMA is the sweet spot for fused kernels, and T-CCL builds whole collectives on it: 6.60 active SMs for a 128 MB all-gather versus 23.76 for NCCL ([T-CCL](https://arxiv.org/html/2610.07098); [[TMA and Asynchronous Copies]]).
- Register stores and `multimem` instructions are needed when the network itself should add partial sums (NVLink SHARP), which is why all-reduce-heavy fused kernels still spend SMs on communication ([[Multi-GPU Communication - NVLink and NCCL]]).

## ***How We Got Here***
---
*The idea moved from compilers on TPUs to hand-fused CUDA kernels on GPUs in about two years, then into libraries, compilers and the NCCL API itself.*

```mermaid
timeline
    title Compute-communication overlap for tensor parallelism
    2019 : Megatron-LM tensor parallelism, two all-reduces per layer
    2022 : Sequence parallelism turns all-reduce into reduce-scatter + all-gather
    2023 : Wang et al. (ASPLOS) decompose dependent collectives in XLA
    2024 : T3 hardware track-and-trigger (ASPLOS) : FLUX fuses comm into GEMM tiles : PyTorch async TP : cuBLASMp 0.3 overlapped AG+GEMM and GEMM+RS
    2025 : SymmetricMemory : TileLink, Triton-distributed, FlashOverlap : NCCL 2.28 device API and copy-engine collectives : ParallelKittens
    2026 : cuBLASMp moves to NCCL symmetric memory : TokenWeave (MLSys) : mKernel, Entwine, T-CCL : Generalized Tensor Parallelism
```

| When | What changed | Why it mattered |
|---|---|---|
| 2019 | Megatron-LM: column- then row-parallel GEMMs, one all-reduce per block in each pass ([Shoeybi et al.](https://arxiv.org/abs/1909.08053)) | Defined the communication pattern everyone since has tried to hide. |
| 2022 | Sequence parallelism ([Korthikanti et al.](https://arxiv.org/abs/2205.05198), MLSys 2023) | Turned the all-reduce into AG + RS pairs, each adjacent to a GEMM, which is the shape overlap kernels exploit. |
| 2023 | Wang et al., ASPLOS 2023: decomposition plus a cost model in XLA on TPUs ([ACM](https://dl.acm.org/doi/10.1145/3567955.3567959)) | First general compiler treatment of *dependent* communication; the JAX scaling book calls the algorithm a "collective matmul, first described in Wang et al." ([How To Scale Your Model](https://jax-ml.github.io/scaling-book/sharding)). |
| By mid-2024 | Transformer Engine Userbuffers: bulk, pipelined and ring-exchange overlap, documented in NeMo 24.07 ([NeMo 24.07 docs](https://docs.nvidia.com/nemo-framework/user-guide/24.07/nemotoolkit/features/optimizations/communication_overlap.html)) | Brought decomposition-based overlap to Megatron training on NVIDIA GPUs. |
| Jan 2024 | T3, AMD and UW-Madison, ASPLOS 2024 ([arXiv](https://arxiv.org/html/2401.16677v1)) | Proposed hardware: a memory-controller tracker triggers DMA when a GEMM region is written, with near-memory reduction. Simulated: 30% geomean on communication-heavy sublayers. |
| Jun 2024 | FLUX, ByteDance ([arXiv](https://arxiv.org/abs/2406.06858)) | Showed that fusing communication into GEMM *tiles* beats chunked decomposition on GPUs, by a lot on PCIe. |
| Sep 2024 | PyTorch async TP in torchtitan ([post](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487)) | Decomposition done automatically by `torch.compile`, with copy-engine transfers to avoid SM contention. |
| Nov 2024 | cuBLASMp 0.3.0 adds communication-overlapped AG+GEMM and GEMM+RS ([release notes](https://docs.nvidia.com/cuda/cublasmp/release_notes/index.html)) | NVIDIA's library route. |
| 2025 | TileLink (MLSys 2025), Triton-distributed, FlashOverlap (EuroSys '26) | Generating overlapped kernels instead of hand-writing them; signaling without modifying the GEMM. |
| Nov 2025 | NCCL 2.28 device API and copy-engine collectives ([NVIDIA blog](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/)); ParallelKittens | Fused kernels can call NCCL from device code; communication can use zero SMs. |
| 2026 | cuBLASMp 0.8 replaces NVSHMEM with NCCL symmetric memory (Feb); mKernel and Entwine (Sep); T-CCL (Oct); GTP (Nov 24) | Multi-node fusion, SM budgets, and the first large-scale argument for routing around TP activation traffic. |

## ***How It Works***
---
*The designs differ in one question: at what granularity does the GEMM learn that its input has arrived (or tell the network its output is ready)? Per kernel launch, per chunk on a stream, or per tile through a flag in memory.*

### Decomposition - Chunked Pipelining Across Kernels

The simplest form splits an AllGather + GEMM over $t$ GPUs into $t$ steps. At each step a GPU multiplies the shard it holds while sending that shard to its neighbor and receiving the next one:

```mermaid
sequenceDiagram
    participant G0 as GPU 0
    participant G1 as GPU 1
    participant G2 as GPU 2
    participant G3 as GPU 3
    Note over G0,G3: Step 0: each GPU computes X_own · W while passing X_own to its neighbor
    G0->>G1: X0
    G1->>G2: X1
    G2->>G3: X2
    G3->>G0: X3
    Note over G0,G3: Step 1: compute on the shard just received, forward it on
    G0->>G1: X3
    G1->>G2: X0
    G2->>G3: X1
    G3->>G0: X2
    Note over G0,G3: Steps 2 and 3 repeat; the last step has nothing left to send
```

The GEMM-ReduceScatter direction runs the ring the other way: each GPU computes the partial sum destined for one peer, sends it, and adds what it receives to its next partial sum.

Two things make this harder on GPUs than on paper:

- **Smaller GEMMs.** Each piece has $1/t$ of the rows. FLUX found that splitting produces GEMMs that underutilize SMs, and that stream timing is hard to control; in its measurements TransformerEngine's decomposition averaged *negative* overlap efficiency on A100 (−67% on PCIe, −61% on NVLink), meaning slower than not overlapping, and +20% on H800 ([FLUX](https://arxiv.org/html/2406.06858v1)).
- **Wave quantization.** A GEMM with 132 SMs runs tiles in waves; a piece with 200 tiles runs one full wave and one 68-tile partial wave. Split into $t$ pieces and every piece pays its own partial wave. PyTorch's fix alternates two streams so the partial wave of one sub-GEMM overlaps the start of the next ([async TP post](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487); [[Occupancy and Latency Hiding]]).

### Ring Exchange - Transformer Engine Userbuffers

Transformer Engine (TE), the layer library under Megatron-Core and NeMo, implements overlap with **Userbuffers**: pre-registered buffers mapped into every TP peer, plus small communication kernels or copy engines that move data between them. Each GEMM gets one of four methods, and the defaults (TE `main`, read Nov 2026) are ([TE source](https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/pytorch/module/base.py)):

| Method | What it does | Default GEMMs | Default `num_sm` / `num_splits` |
|---|---|---|---|
| `ring_exchange` | AllGather or ReduceScatter as $t$ P2P ring steps, one GEMM per step | `qkv_fprop`, `fc1_fprop`, `proj_dgrad`, `fc2_dgrad` | 1 / not used |
| `pipeline` | GEMM split into chunks; each chunk's output reduce-scattered while the next computes | `proj_fprop`, `fc2_fprop` | 16 / 4 |
| `bulk` | Independent collective on spare SMs beside an unrelated GEMM | `qkv_dgrad`, `qkv_wgrad`, `fc1_dgrad`, `fc1_wgrad` | 16 / 4 |
| `external` | Overlap driven by a paired GEMM's ring exchange | `proj_wgrad`, `fc2_wgrad` | 16 / 4 |

Other knobs: `cga_size`, `set_sm_margin` (shrink the GEMM's SM count to leave room), `atomic_gemm` (one GEMM that signals chunk completion through atomic counters the communication side waits on, [TE comm_gemm_overlap.cpp](https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/common/comm_gemm_overlap/comm_gemm_overlap.cpp)), `use_ce` (copy engines, on by default) and `fp8_buf`. With `with_cublasmp=True`, TE hands AllGather and ReduceScatter overlap to cuBLASMp, which supports neither `bulk` nor `external`. NeMo's guidance: TP overlap needs `sequence_parallel=True`, and "TP overlap silently disables itself if `sequence_parallel=False` or Transformer Engine is unavailable" ([Megatron Bridge skill doc](https://docs.nvidia.com/nemo/megatron-bridge/latest/skills/nemo-mbridge-perf-tp-dp-comm-overlap/SKILL.html)).

### Async TP in PyTorch

PyTorch's async TP is decomposition with three fixes from the problems above ([post, Sep 2024](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487); [SymmetricMemory post, Feb 2025](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798)):

1. **Copy-engine transfers** through CUDA P2P instead of NCCL send/recv, so no SM is taken from the matmul and there is no two-way handshake.
2. **SymmetricMemory** ([[Symmetric Memory Programming in PyTorch]]): buffers allocated at the same size on every rank, with each rank able to view its peers' buffers and a signal pad for barriers.
3. **Alternating streams** to absorb partial waves.

Turning it on with `torch.compile`:

```python
from torch.distributed._symmetric_memory import enable_symm_mem_for_group

enable_symm_mem_for_group(tp_group.group_name)
torch._inductor.config._micro_pipeline_tp = True
model = torch.compile(model)
```

- **Line 1** imports the helper that sets up symmetric memory.
- **Line 3** allocates and maps symmetric buffers for the tensor-parallel process group, so ranks can copy into each other's memory directly.
- **Line 4** tells Inductor, PyTorch's compiler backend, to look for "all-gather then matmul" and "matmul then reduce-scatter" patterns and rewrite them into micro-pipelined fused ops.
- **Line 5** compiles the model; the rewrite happens during compilation. In eager mode the same ops are `torch.ops.symm_mem.fused_all_gather_matmul` and `torch.ops.symm_mem.fused_matmul_reduce_scatter`.

On 64 H100s with NVSwitch, the post reports up to ~29% forward-pass and ~8% end-to-end speedup on the smaller Llama 3 model and ~20% forward / ~8% end to end on 70B. Its stated limits: "optimized for large matmul problems", best with NVSwitch, intra-node only.

### Fusion - Tile-Level Signals Inside One GEMM

FLUX's argument is that the right unit of overlap is the GEMM **tile**, not a chunk of $1/t$ of the rows ([FLUX](https://arxiv.org/html/2406.06858v1)). It launches one fused kernel and pushes the communication into the GEMM's prologue or epilogue:

- **GEMM + ReduceScatter → epilogue fusion.** When a thread block finishes an output tile, it writes the tile directly into the buffer of the GPU that owns those rows: peer stores inside a node, NVSHMEM across nodes. The reduction is either fused (atomics, or warp-specialized on Hopper) or done as a small local pass afterward.
- **AllGather + GEMM → prologue fusion of the *wait* only.** The host issues the tile transfers asynchronously; each thread block spins on a 32-bit signal in GPU memory until its input rows have arrived. Signals are set from the host with `cuStreamWriteValue`; signals for the local shard are preset so some blocks never wait.
- **Swizzling.** Tile order is rotated by rank so GPUs do not all read from the same peer at once, and so tiles run in the order their data arrives.

A minimal sketch of the consumer side, in the spirit of that prologue (not FLUX's actual code):

```cuda
__global__ void ag_gemm(const bf16* A_gathered, const bf16* B, float* C,
                        const uint32_t* signal, int rows_per_rank, int K) {
  int m_blk = tile_row(blockIdx.x);               // which output tile row this block owns
  int src   = (m_blk * BM) / rows_per_rank;       // which GPU's shard holds those input rows
  if (threadIdx.x == 0) {
    cuda::atomic_ref<const uint32_t, cuda::thread_scope_system> s(signal[src]);
    while (s.load(cuda::memory_order_acquire) == 0) { }   // spin until that shard has landed
  }
  __syncthreads();                                // whole block now sees the arrived rows
  gemm_mainloop(A_gathered + m_blk * BM * K, B, C, m_blk); // ordinary tiled GEMM from here on
}
```

- **Lines 3–4** map the block's output tile to the rows of $A$ it needs and to the rank that sent those rows.
- **Lines 5–8**: one thread spins on that rank's arrival flag with an *acquire* load at system scope, so that once it sees the flag set, the data written before the flag is guaranteed visible ([[CUDA Memory Model and Atomics]]).
- **Line 9** releases the rest of the block.
- **Line 10** is the unchanged GEMM mainloop. A real kernel orders its tiles so the local shard's tiles run first and blocks rarely spin.

Spinning on a flag that another GPU sets only works if the blocks that will eventually be satisfied are not starving the producers; with a host- or copy-engine-driven producer, as here, the risk is small, but fully device-driven designs need the co-residency reasoning in [[Forward Progress and Inter-Block Synchronization]].

**Results.** FLUX averages 72% overlap efficiency on H800 NVLink versus 20% for TransformerEngine; operation-level speedups over TE of 1.10x to 1.51x on H800 and 1.20x to 3.25x on A100 PCIe; up to 1.24x end-to-end training over Megatron-LM on 128 GPUs; up to 1.66x prefill and 1.30x decode over vLLM. It warns that small-$M$ decode cases can be slower than not overlapping ([FLUX](https://arxiv.org/html/2406.06858v1)).

### Signaling Without Touching the GEMM

FlashOverlap (Tsinghua, EuroSys '26) keeps the GEMM mainloop intact and adds a counter table: each finished tile atomically increments its group's counter, and a separate polling kernel on another stream launches a plain NCCL call for a group once its count is full. A reordering step in the epilogue packs finished tiles contiguously so NCCL can send them directly, and the inverse reorder is fused into the next element-wise kernel such as RMSNorm. Grouping is chosen per *wave* by a latency predictor. It reports up to 1.65x at the operator level on PCIe-connected RTX 4090s, smaller gains on NVLink A800s, and 1.05x to 1.13x end to end ([FlashOverlap](https://arxiv.org/html/2504.19519v2)).

Entwine (CAS, 2026) targets GEMM + ReduceScatter: producer blocks interleave tiles across destination partitions so data flows evenly, each tile is reduced as soon as all ranks' contributions exist, and one compute and one communication kernel share the SM pool under a profiled budget. Geomean 1.232x over cuBLAS + NCCL on 8 A800s, and 2.96% to 8.88% lower latency than FLUX, async TP and FlashOverlap ([Entwine](https://arxiv.org/pdf/2609.11562)).

### Compilers and DSLs for Overlapped Kernels

Hand-fused kernels are long: TileLink's authors put FLUX at roughly 2,000 lines of CUDA ([TileLink](https://arxiv.org/html/2503.20313v3)). Three projects generate them instead:

| System | Abstraction | Notable result |
|---|---|---|
| **TileLink** (ByteDance Seed, MLSys 2025) | Tile-centric signal primitives (`producer_tile_notify`, `consumer_tile_wait`, `peer_tile_wait`…) and data primitives (`tile_push_data`, `tile_pull_data`) with release/acquire semantics; separate tile size, order and resource mapping for compute and communication | ~200 lines of Python reaching about 99% of FLUX on AG+GEMM; GEMM+RS 0.504 ms vs FLUX 0.610 ms on a Llama-7B MLP shape on 8 H800s ([TileLink](https://arxiv.org/html/2503.20313v3)) |
| **Triton-distributed** (ByteDance Seed and universities) | OpenSHMEM-style primitives in Triton (`putmem_signal`, `signal_wait_until`, `remote_ptr`) plus `wait`/`consume_token` to make loads depend on a signal | Intra-node AG+GEMM 1.42x over PyTorch+NCCL and 1.09x over FLUX; GEMM+RS 1.28x and 1.30x ([arXiv](https://arxiv.org/abs/2504.19442)); runs on AMD MI308X too ([ROCm blog](https://rocm.blogs.amd.com/software-tools-optimization/triton-distributed-c/README.html)) |
| **ParallelKittens** (Stanford, Nov 2025) | Eight primitives added to [[ThunderKittens and Tile DSLs|ThunderKittens]] and a loader / storer / consumer / communicator template | AG+GEMM and GEMM+RS/AR 1.06x to 1.68x over cuBLAS+NCCL; 0.97x to 2.33x vs FLUX on H100 ([PK](https://arxiv.org/html/2511.13940v1)) |

ParallelKittens also measured *how* to split the work: intra-SM overlap (communication warps beside compute warps, [[Warp Specialization]]) beat inter-SM overlap by 1.2x on GEMM + reduce-scatter, while inter-SM overlap (dedicated communication SMs) won for all-reduce because it can use in-switch reduction. Synchronizing through an SM-local mbarrier cost about 64 ns versus about 832 ns through HBM ([PK](https://arxiv.org/html/2511.13940v1)).

mKernel (Berkeley and others, Sep 2026) extends tile-level fusion across nodes: a persistent kernel splits thread blocks into compute, NVLink, RDMA-send and receive roles, reduces inside the NVSwitch domain before crossing the network, and drives RDMA through a host proxy built on libibverbs rather than NCCL or NVSHMEM. On two 8xH200 nodes at 400 Gb/s per GPU it reports AG+GEMM up to 1.41x and GEMM+AllReduce up to 1.72x over unfused cuBLAS + NCCL ([mKernel](https://arxiv.org/pdf/2609.13585)).

### Library Routes - cuBLASMp and the NCCL Device API

- **cuBLASMp** exposes AllGather + Matmul, Matmul + ReduceScatter (both with overlap since 0.3.0) and Matmul + AllReduce (since 0.4.0) behind `cublasMpMatmul`, with algorithms such as `CUBLASMP_MATMUL_ALGO_TYPE_SPLIT_P2P` and `..._SPLIT_MULTICAST`; multicast variants need Hopper or newer behind NVSwitch ([cuBLASMp TP guide](https://docs.nvidia.com/cuda/cublasmp/usage/tp.html)). Since 0.8.0 (Feb 2026) its workspace lives in NCCL symmetric memory instead of NVSHMEM; 0.10.0 (Jul 13 2026) added a fused Matmul + AllReduce on NVSwitch systems ([release notes](https://docs.nvidia.com/cuda/cublasmp/release_notes/index.html)).
- **NCCL device API** ([[NCCL Device API and GPU-Initiated Networking]], 2.28+): kernels receive an `ncclDevComm` and move data through three modes, LSA (peer loads and stores over NVLink), Multimem (NVLink SHARP multicast) and GIN (GPU-initiated networking, since 2.28.7), on buffers registered as symmetric windows with `ncclCommWindowRegister`. The docs list reduce, copy and reduce-then-copy as "Building Blocks for Computation-Fused Kernels" ([NCCL docs](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/deviceapi.html)). The same release added copy-engine collectives with "zero-SM operation" for AllGather and AlltoAll ([NVIDIA blog](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/)).
- **NVSHMEM** remains the device-side substrate for FLUX and many research kernels ([[GPU-Initiated Communication with NVSHMEM]]).

### Inference - Small Batches and Token Splitting

Decode-time TP is a different regime. $M$ is a few to a few hundred tokens, so a GEMM has few tiles and the all-reduce is latency-bound (microseconds of fixed cost), not bandwidth-bound. There is little GEMM to hide under, and FLUX itself saw small-$M$ decode slow down ([FLUX](https://arxiv.org/html/2406.06858v1)). Inference stacks therefore attack the collective itself:

- **Fuse the all-reduce with what follows.** vLLM's `fuse_allreduce_rms` pass "fuses the tensor-parallel all-reduce collective with the subsequent residual add, RMSNorm, and optionally a quantization step into a single FlashInfer / TRT-LLM communication kernel", on by default at O2 for Hopper/Blackwell with TP > 1, applied only at small token counts, with an indicative 5% to 20% end-to-end gain ([vLLM docs, v0.34](https://docs.vllm.ai/en/stable/design/fusions/)). How those kernels work (Lamport flags, one-shot vs two-shot, quantize patterns): [[Fused AllReduce and Norm Kernels for TP Inference]].
- **Overlap one half of the batch with the other.** TokenWeave (Microsoft Research India, MLSys 2026) splits the tokens into two wave-aware halves so one half's AllReduce + RMSNorm runs while the other half computes, using a multimem-based fused kernel that needs only 2 to 8 SMs on 8 H100s. Up to 1.28x lower latency on Llama-3.3-70B; the authors note that vLLM, SGLang and TensorRT-LLM do not enable TP overlap by default ([TokenWeave](https://arxiv.org/pdf/2505.11329)).

Overlapping two halves of a batch is *independent* overlap again: it sidesteps the dependency rather than decomposing it.

### Choosing a Design

```mermaid
flowchart TD
    A{"Is the communication<br/>dependent on the next GEMM?"} -->|No| B["Bulk overlap on a side stream<br/>(TE bulk, async grads)"]
    A -->|Yes| C{"Is the GEMM large<br/>(many tiles per GPU)?"}
    C -->|"No: decode, small M"| D["Fuse the collective with norm / quant,<br/>or split the batch (TokenWeave)"]
    C -->|Yes| E{"Is I ≥ P/B for this GEMM?"}
    E -->|"No"| F["Overlap hides only part:<br/>lower TP degree, or avoid TP for this layer"]
    E -->|Yes| G{"Can you touch the GEMM kernel?"}
    G -->|"No"| H["Decomposition: TE ring exchange,<br/>PyTorch async TP, FlashOverlap signals"]
    G -->|Yes| I["Tile-level fusion: FLUX, cuBLASMp,<br/>TileLink, Triton-distributed, PK"]
    I --> J{"Crosses nodes?"}
    J -->|Yes| K["Hierarchical: reduce in NVLink domain,<br/>then RDMA (mKernel)"]
```

## ***Where It Is Now***
---
*As of late November 2026, overlap is a default part of large-model training stacks and a research frontier everywhere else: the open questions are SM budgets, multi-node fusion, and whether to keep TP activation traffic at all.*

- **Training stacks.** Transformer Engine ships Userbuffers overlap with per-GEMM defaults (ring exchange for AllGather-side GEMMs, pipelined for the two forward reduce-scatters, bulk for backward independents) and an option to delegate to cuBLASMp ([TE source, read Nov 2026](https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/pytorch/module/base.py)). Megatron Bridge exposes it as `CommOverlapConfig(tp_comm_overlap=True)` ([Megatron Bridge](https://docs.nvidia.com/nemo/megatron-bridge/latest/skills/nemo-mbridge-perf-tp-dp-comm-overlap/SKILL.html)), with per-shape presets for H100 and B200 such as `userbuffers_bf16_b200_h12288_tp4_mbs1_seqlen2048` ([Bridge 0.5.0 API docs](https://docs.nvidia.com/nemo/megatron-bridge/0.5.0/apidocs/bridge/bridge.training.comm_overlap.html)). PyTorch async TP is in torchtitan behind `--experimental.enable_async_tensor_parallel` ([post](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487)).
- **Libraries.** cuBLASMp 0.10.0 (Jul 13 2026) is the current release, now built on NCCL symmetric memory with NVFP4 and Blackwell support ([release notes](https://docs.nvidia.com/cuda/cublasmp/release_notes/index.html)). NCCL's docs (2.32.3) carry the device API with LSA, Multimem and GIN ([NCCL](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/deviceapi.html)). PyTorch's symmetric memory module is still marked "alpha", now with CUDA, NVSHMEM and NCCL backends, and standard `all_gather_into_tensor` uses copy engines when handed symmetric tensors ([PyTorch docs](https://docs.pytorch.org/docs/main/symmetric_memory.html)).
- **Inference.** The default in vLLM (v0.34 docs, Oct 2026) is all-reduce + RMSNorm fusion rather than GEMM-collective overlap ([vLLM](https://docs.vllm.ai/en/stable/design/fusions/)); token-splitting overlap (TokenWeave) was published at MLSys 2026 ([TokenWeave](https://arxiv.org/pdf/2505.11329)).
- **Research in 2026.** mKernel (Sep) brings tile-level fusion across nodes on H200 + 400 Gb/s networks ([mKernel](https://arxiv.org/pdf/2609.13585)); Entwine (Sep) edges out FLUX and async TP on GEMM + RS ([Entwine](https://arxiv.org/pdf/2609.11562)); T-CCL (Oct) frees SMs by building collectives on TMA and lifts FlashOverlap's average speedup over cuBLAS + NCCL from 1.12x to 1.25x at TP=2 ([T-CCL](https://arxiv.org/html/2610.07098)); a Chalmers study shows stream priorities and GEMM tile sizes ("occupancy shaping") can cut overlapped execution time by up to 25.5% without touching NCCL ([Cui and Pericàs](https://arxiv.org/pdf/2606.09200)).
- **The counter-trend.** NVIDIA's Generalized Tensor Parallelism paper (Nov 24 2026) calls TP activation communication "hard to hide" because overlapping it means splitting GEMMs, which lowers arithmetic intensity; its 13.0 model-EFLOP/s run of a 2T-parameter MoE on 12,288 GB300 GPUs leans on per-GEMM-scheduled *parameter* all-gathers, which have no data dependency and can be issued early ([GTP](https://arxiv.org/html/2611.32057)). That is the worked example's lesson at scale: where $I < P/B$, change the parallelism instead of the kernel.

```mermaid
xychart-beta
    title "FLOPs per byte vs the H100 NVLink threshold, Llama-3-70B TP=8"
    x-axis ["Out-proj RS", "QKV AG", "FC2 RS", "FC1 AG"]
    y-axis "FLOP per byte" 0 --> 8500
    bar [1170, 1463, 4096, 8192]
    line [2200, 2200, 2200, 2200]
```

Bars: GEMM intensity from the worked example. Line: H100 dense BF16 peak divided by 450 GB/s NVLink per direction.

## ***Trade-offs & Open Problems***
---
*Overlap trades simplicity, memory and portability for hidden communication, and it can make things slower when the GEMM is small or the SM split is wrong.*

- **Overlap can lose.** Decomposition at small shapes is slower than no overlap: TileLink's Llama-7B shape shows decomposition at 1.301 ms against 0.676 ms non-overlapped for AG+GEMM ([TileLink](https://arxiv.org/html/2503.20313v3)), and FLUX measured negative average overlap efficiency for TE on A100 ([FLUX](https://arxiv.org/html/2406.06858v1)).
- **SM and memory contention.** Communication kernels take SMs, L2 and HBM bandwidth from the GEMM. Copy engines take no SMs but want huge messages; TMA needs ~15 SMs; register paths ~76 ([PK](https://arxiv.org/html/2511.13940v1)). T3 went as far as proposing memory-controller arbitration in hardware ([T3](https://arxiv.org/html/2401.16677v1)); [[Green Contexts and SM Partitioning]] is the software lever.
- **Tuning burden.** SM counts, split counts, tile and wave grouping, stream priority and tile order all move with shape and GPU. FLUX autotunes, FlashOverlap predicts, Entwine profiles offline ([FLUX](https://arxiv.org/html/2406.06858v1); [FlashOverlap](https://arxiv.org/html/2504.19519v2); [Entwine](https://arxiv.org/pdf/2609.11562)). Triton-distributed tuned for H800 sometimes fell below the non-overlapped baseline on H100 ([PK](https://arxiv.org/html/2511.13940v1)).
- **Topology.** Async TP wants NVSwitch and one node; most fused designs assume one NVLink domain. Crossing nodes drops $B$ by roughly 10x, which pushes almost every GEMM below $P/B$ unless reduction happens inside the domain first, as mKernel does ([mKernel](https://arxiv.org/pdf/2609.13585); [[GPU Cluster Infrastructure]]).
- **Memory.** Symmetric buffers and Userbuffers are preallocated per TP group and per quantization mode; FP8 needs scale handling (cuBLASMp requires chunk-packed scales for some split cases) ([cuBLASMp TP guide](https://docs.nvidia.com/cuda/cublasmp/usage/tp.html); [[Low-Precision Formats - FP8, FP4 and MX]]).
- **Numerics.** Tile-ordered or atomic reductions change the order partial sums are added, so results can vary run to run or with TP degree unless the reduction order is fixed ([[Deterministic and Batch-Invariant Kernels]]; [[Tensor-Parallel-Invariant Collectives]]). Megatron's deterministic mode rejects `--tp-comm-overlap` for this reason.
- **Correctness of flags.** Cross-GPU spin-waits need system-scope release/acquire ordering and enough co-resident blocks to avoid deadlock ([[CUDA Memory Model and Atomics]]; [[Forward Progress and Inter-Block Synchronization]]).
- **Portability.** Fused kernels are written per architecture and per interconnect; the compiler approaches (TileLink, Triton-distributed) exist to make that cheaper, and the NCCL device API gives a vendor-supported substrate, but no portable standard spans NVIDIA and AMD yet ([[ROCm and HIP]]).
- **Open question: does TP survive?** With $I = \frac{t}{t-1}K_\text{local}$, higher TP degrees make the attention projections ever harder to hide. Expert parallelism for MoE layers ([[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]), FSDP-style parameter gathers (GTP) and lower TP degrees on bigger GPUs all chip away at the case for wide TP.

## ***Resources***
---
*Start with FLUX for the fused-kernel design, the async TP post for decomposition done well, and TE's source for what production training actually runs.*

**Primary: libraries and docs**
- [Transformer Engine `base.py`](https://github.com/NVIDIA/TransformerEngine/blob/main/transformer_engine/pytorch/module/base.py): Userbuffers methods and per-GEMM defaults.
- [NeMo communication overlap](https://docs.nvidia.com/nemo-framework/user-guide/26.02/nemotoolkit/features/optimizations/communication_overlap.html) and [Megatron Bridge TP/DP/PP overlap](https://docs.nvidia.com/nemo/megatron-bridge/latest/skills/nemo-mbridge-perf-tp-dp-comm-overlap/SKILL.html).
- [cuBLASMp for tensor parallelism](https://docs.nvidia.com/cuda/cublasmp/usage/tp.html) and [release notes](https://docs.nvidia.com/cuda/cublasmp/release_notes/index.html).
- [NCCL device API](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/usage/deviceapi.html); [NVIDIA blog on NCCL 2.28](https://developer.nvidia.com/blog/fusing-communication-and-compute-with-new-device-api-and-copy-engine-collectives-in-nvidia-nccl-2-28/), Nov 2025.
- [PyTorch async TP](https://discuss.pytorch.org/t/distributed-w-torchtitan-introducing-async-tensor-parallelism-in-pytorch/209487), Sep 2024; [SymmetricMemory](https://dev-discuss.pytorch.org/t/pytorch-symmetricmemory-harnessing-nvlink-programmability-with-ease/2798), Feb 2025; [symmetric memory docs](https://docs.pytorch.org/docs/main/symmetric_memory.html).
- [FLUX code](https://github.com/bytedance/flux).
- [vLLM fusion passes](https://docs.vllm.ai/en/stable/design/fusions/).

**Explainers**
- [How To Scale Your Model: sharded matrices](https://jax-ml.github.io/scaling-book/sharding): the JAX scaling book's walkthrough of collective matmul.

**Papers**
- [Megatron-LM](https://arxiv.org/abs/1909.08053): Shoeybi et al., 2019.
- [Reducing Activation Recomputation (sequence parallelism)](https://arxiv.org/abs/2205.05198): Korthikanti et al., 2022.
- [Overlap Communication with Dependent Computation via Decomposition](https://dl.acm.org/doi/10.1145/3567955.3567959): Wang et al., Google, ASPLOS 2023.
- [T3](https://arxiv.org/html/2401.16677v1): Pati et al., UW-Madison and AMD, ASPLOS 2024.
- [FLUX](https://arxiv.org/abs/2406.06858) ([HTML](https://arxiv.org/html/2406.06858v1)): Chang et al., ByteDance, 2024.
- [TileLink](https://arxiv.org/html/2503.20313v3) ([MLSys 2025](https://proceedings.mlsys.org/paper_files/paper/2025/hash/c6ee784cbe46d854843e4c883a3321ef-Abstract-Conference.html)): Zheng et al., ByteDance Seed.
- [Triton-distributed](https://arxiv.org/abs/2504.19442): ByteDance Seed et al., 2025.
- [FlashOverlap](https://arxiv.org/html/2504.19519v2): Hong et al., Tsinghua, EuroSys '26.
- [TokenWeave](https://arxiv.org/pdf/2505.11329): Gond, Kwatra and Ramjee, MLSys 2026.
- [ParallelKittens](https://arxiv.org/html/2511.13940v1): Sul et al., Stanford, Nov 2025.
- [mKernel](https://arxiv.org/pdf/2609.13585): Mao et al., UC Berkeley et al., 2026.
- [Entwine](https://arxiv.org/pdf/2609.11562): Ma et al., CAS, 2026.
- [T-CCL](https://arxiv.org/html/2610.07098): Dadashzadeh et al., Chalmers, 2026.
- [Resource-aware compute-communication overlap](https://arxiv.org/pdf/2606.09200): Cui and Pericàs, Chalmers, 2026.
- [Generalized Tensor Parallelism](https://arxiv.org/html/2611.32057): Fan, Narayanan et al., NVIDIA, Nov 2026.
- [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783): shapes for the worked example.

**Practitioner posts**
- [AMD ROCm blog: Triton-distributed](https://rocm.blogs.amd.com/software-tools-optimization/triton-distributed-c/README.html), May 2025.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — The expert-parallel sibling: the same tile-level overlap applied to all-to-all dispatch and combine.
- [[GPU-Initiated Communication with NVSHMEM]] — Device-side puts and signals under FLUX and many fused kernels.
- [[Multi-GPU Communication - NVLink and NCCL]] — The links, collectives and NVLink SHARP that set $B$.
- [[Tiled Matrix Multiplication (GEMM)]] — The tile loop that fusion hooks into.
- [[CUTLASS and CuTe]] — FLUX's GEMM base and the epilogue machinery.
- [[Persistent Kernels and Stream-K]] — Persistent tile loops and wave quantization.
- [[Kernel Fusion]] — Why folding communication into a GEMM's prologue or epilogue pays.
- [[Megakernels]] — Whole-model persistent kernels that subsume TP collectives.
- [[Warp Specialization]] — Communication warps beside compute warps (intra-SM overlap).
- [[TMA and Asynchronous Copies]] — The copy engine behind T-CCL and SM-light transfers.
- [[Streams, Events and Async Execution]] — Stream-based decomposition and priorities.
- [[Green Contexts and SM Partitioning]] — Reserving SMs for communication.
- [[Occupancy and Latency Hiding]] — Waves, partial waves and why smaller GEMMs hurt.
- [[CUDA Memory Model and Atomics]] — Release/acquire ordering for cross-GPU flags.
- [[Forward Progress and Inter-Block Synchronization]] — When spinning on another block's or GPU's flag is safe.
- [[Triton]] — The base of Triton-distributed and PyTorch's Triton symmetric-memory kernels.
- [[ThunderKittens and Tile DSLs]] — ParallelKittens' base.
- [[cuBLAS and cuDNN]] — cuBLASMp's place among NVIDIA's BLAS variants.
- [[Deterministic and Batch-Invariant Kernels]] — Reduction order across TP ranks.
- [[Tensor-Parallel-Invariant Collectives]] — Fixed-order and tree all-reduces, and why overlap is rejected in deterministic modes.
- [[Low-Precision Formats - FP8, FP4 and MX]] — FP8 buffers and scales in overlapped GEMMs.
- [[Blackwell Architecture]] — NVLink 5 and the B200 numbers in the worked example.
- [[Roofline Model and Arithmetic Intensity]] — The FLOPs-per-byte reasoning behind $I \ge P/B$.
- [[ROCm and HIP]] — Triton-distributed on AMD.
- [[Distributed Training]] — Tensor, sequence and data parallelism in context.
- [[Collective Communication]] — All-gather, reduce-scatter and all-reduce algorithms.
- [[LLM Serving]] — Decode-time TP, where the all-reduce is latency-bound.
- [[GPU Cluster Infrastructure]] — NVLink domains vs scale-out networks.
- [[Symmetric Memory Programming in PyTorch]] — The allocator, rendezvous handle and signal pads that async TP runs on.
- [[NCCL Device API and GPU-Initiated Networking]] — The device API behind in-kernel LSA, multimem and GIN communication.
- [[Fused AllReduce and Norm Kernels for TP Inference]] — The decode-time alternative: fuse the all-reduce with residual add, RMSNorm and quantize instead of overlapping it.
- [[Copy Engines and Zero-SM Collectives]] — Zero-SM collectives on copy engines, TMA collectives (T-CCL) and the SM budget under overlap.
