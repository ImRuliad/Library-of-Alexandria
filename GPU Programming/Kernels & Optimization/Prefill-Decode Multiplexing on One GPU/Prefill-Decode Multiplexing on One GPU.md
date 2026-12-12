---
tags:
  - gpu-programming
  - kernels
  - llm-serving
  - inference
  - gpu-sharing
  - green-contexts
  - scheduling
  - slo
status: complete
sources:
  - https://arxiv.org/html/2504.14489v3
  - https://www.lmsys.org/blog/2025-09-28-pdmux
  - https://docs.sglang.ai/advanced_features/pd_multiplexing.html
  - https://arxiv.org/html/2507.06608v1
  - https://arxiv.org/html/2507.06608v5
  - https://arxiv.org/html/2504.19516v4
  - https://xianweiz.github.io/doc/papers/26asplos_bullet.pdf
  - https://arxiv.org/html/2504.19867v1
  - https://arxiv.org/html/2511.04791v1
  - https://proceedings.mlr.press/v306/gao26m.html
  - https://arxiv.org/html/2410.18038v2
  - https://arxiv.org/html/2607.18002
  - https://arxiv.org/html/2612.13541
  - https://arxiv.org/abs/2403.02310
  - https://arxiv.org/abs/2401.09670
  - https://proceedings.mlr.press/v235/duan24a.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#Two Phases, Two Bottlenecks|Two Phases, Two Bottlenecks]]
    - [[#What Chunked Prefill and Disaggregation Cost|What Chunked Prefill and Disaggregation Cost]]
- [[#Foundations|Foundations]]
    - [[#Temporal vs Spatial Sharing|Temporal vs Spatial Sharing]]
    - [[#The Partitioning Levers|The Partitioning Levers]]
    - [[#Diminishing Returns per SM|Diminishing Returns per SM]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Multiplex Loop|The Multiplex Loop]]
    - [[#Setting Up the Two Partitions|Setting Up the Two Partitions]]
    - [[#SM-Split Latency Models|SM-Split Latency Models]]
    - [[#Bandwidth Interference and the Contention Guard|Bandwidth Interference and the Contention Guard]]
    - [[#Worked Example - Llama 8B on an H100|Worked Example: Llama 8B on an H100]]
    - [[#Layer-Wise Prefill and Bubbles|Layer-Wise Prefill and Bubbles]]
    - [[#Choosing and Changing the Split|Choosing and Changing the Split]]
    - [[#One KV Pool|One KV Pool]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Prefill-decode multiplexing runs an LLM's prefill and decode phases at the same time on disjoint groups of SMs inside one GPU, sharing one copy of the weights and one KV cache. It aims to get the isolation of [[Prefill-Decode Disaggregation|disaggregation]] without its duplicated memory, and the utilization of [[LLM Serving#Chunked Prefill|chunked prefill]] without its tail-latency penalty.*

- **The idea:** give decode "just enough" SMs to meet its time-between-tokens (TBT) target and give the rest to prefill. Both run concurrently from separate streams ([LMSYS, Sep 2025](https://www.lmsys.org/blog/2025-09-28-pdmux)).
- **The mechanism:** usually [[Green Contexts and SM Partitioning|green contexts]] (MuxWise, Nexus, SGLang's `--enable-pdmux`), sometimes MPS (semi-PD) or libsmctrl SM masks (Bullet, DuetServe), and lately tile-level scheduling inside a [[Persistent Kernels and Stream-K|persistent kernel]] (ExpertPlex).
- **The hard part:** SMs are partitioned but **memory bandwidth and L2 are not**. Prefill traffic slows decode by up to 20% on A100 and 30% on H100 in MuxWise's profiling, so every system leans on an offline-profiled latency model with a safety margin ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)).
- **The second hard part:** a prefill is one long launch and a decode step is short. Systems cut prefill into layers so it fills the gaps between decode steps instead of blocking them.
- **Reported gains:** MuxWise (ASPLOS 2026) reports 2.20x average and up to 3.06x peak throughput under SLOs; Nexus up to 2.2x over vLLM; Bullet (ASPLOS 2026) 1.26x average; DuetServe (ICML 2026) up to 1.3x. These are each authors' own numbers on their own setups.
- **Where it stands (Dec 2026):** a research-backed, opt-in mode in SGLang, the default baseline that newer systems now compare against, and spreading to MoE expert servers and diffusion LLMs.

## ***The Problem***
---
*An LLM request has two phases that want opposite things from the GPU. Every serving design is a way of deciding how they share it, and each common answer wastes something.*

### Two Phases, Two Bottlenecks

- **Prefill** processes the whole prompt in one forward pass. With thousands of tokens per pass, each weight byte is reused thousands of times, so it is **compute-bound** ([[Roofline Model and Arithmetic Intensity]]).
- **Decode** produces one token per request per step. Each step reads every weight and the request's [[KV Cache]] for a handful of tokens, so it is **memory-bound** unless the batch is very large.
- **They are measured differently.** Prefill sets time-to-first-token (TTFT); decode sets time-between-tokens (TBT, also called ITL or TPOT). A server usually has an SLO on both ([[LLM Serving]]).

POD-Attention measured the waste directly: run back to back, prefill attention used under 5% of memory bandwidth and decode attention under 10% of compute ([ASPLOS 2025](https://arxiv.org/html/2410.18038v2)). One phase at a time leaves the other resource idle.

### What Chunked Prefill and Disaggregation Cost

| Approach | How the phases share | What it costs |
|---|---|---|
| Plain continuous batching | Prefill and decode take turns by iteration | A long prompt stalls every running decode for the whole prefill |
| [[LLM Serving#Chunked Prefill\|Chunked prefill]] (Sarathi-Serve, 2024) | Each iteration mixes one prompt chunk with all decodes | Decode now waits for the chunk every step. Small chunks protect TBT but make prefill slow ([Sarathi-Serve](https://arxiv.org/abs/2403.02310)) |
| [[Prefill-Decode Disaggregation\|Disaggregation]] (DistServe, Splitwise, Mooncake) | Separate GPUs or instances per phase | Weights duplicated, KV cache shipped between instances, the P:D ratio is fixed while load shifts ([DistServe](https://arxiv.org/abs/2401.09670)) |

The interference in chunked batches is large. Nexus measured mixed batches averaging 251 ms against 15 ms for decode-only batches, with 94% of iterations mixed, and linear kernels up to 10x slower in mixed batches than in decode-only ones ([arXiv 2507.06608](https://arxiv.org/html/2507.06608v5)). On a single H200 with a 60 ms ITL target, chunked prefill often had to drop its chunk below 1,024 tokens to stay inside the SLO, which slowed prefill ([LMSYS](https://www.lmsys.org/blog/2025-09-28-pdmux)).

Splitting the KV cache across instances also hurts prefix reuse: MuxWise cites a case where static disaggregation dropped the cache-hit rate from 36.6% to 4.2% ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)).

## ***Foundations***
---
*Multiplexing is spatial sharing inside one process. To follow it you need three ideas: the difference between taking turns and splitting the chip, the levers that pin a stream to SMs, and why neither phase needs the whole GPU.*

### Temporal vs Spatial Sharing

- **Temporal:** the phases alternate (separate iterations) or fuse into one batch (chunked prefill). One kernel stream owns the whole GPU at a time.
- **Spatial:** the phases run at the same moment on different SMs. Each phase's kernels see a smaller GPU, but neither waits for the other to finish.
- **Intra-SM:** both phases' thread blocks sit on the same SM. POD-Attention does this inside one fused attention kernel, where each block reads its SM's ID and picks prefill or decode work from per-SM counters ([ASPLOS 2025](https://arxiv.org/html/2410.18038v2)). See [[Kernel Fusion]].

Multiplexing systems choose the spatial form at the SM level because it keeps existing kernels ([[FlashAttention]], [[cuBLAS and cuDNN]] GEMMs) unchanged.

### The Partitioning Levers

| Lever | Scope | Can change the split while running? | Used by |
|---|---|---|---|
| [[Green Contexts and SM Partitioning\|Green contexts]] | Streams inside one process | Switch between pre-made contexts; about one stream sync | MuxWise, Nexus, SGLang pdmux, dLLMSlice |
| [[MIG and MPS - Sharing a GPU\|MPS]] SM percentage | One process per phase | Not for a live process; semi-PD restarts a worker in the background | semi-PD |
| libsmctrl SM mask | Per stream or per launch | Yes, about 4.1 µs per change | Bullet, DuetServe |
| Tile-level scheduling in a persistent kernel | Inside one kernel | Every tile boundary | ExpertPlex |

libsmctrl edits the field in the launch descriptor that lists which TPCs a kernel may run on ([[GPU Host Interface - Channels, Pushbuffers and Runlists]]). Green contexts expose the same idea through a supported CUDA API ([CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)).

### Diminishing Returns per SM

Neither phase scales linearly with SM count. In Nexus's measurements, going from 30% to 40% of SMs cut prefill latency by over 25%, but going from 70% to 80% cut it by only about 10%; decode gained only about 10% from 30% to 40% ([arXiv 2507.06608](https://arxiv.org/html/2507.06608v5)).

Decode flattens early because a memory-bound kernel is limited by DRAM bandwidth, which a fraction of the SMs can already draw. Bullet's SM-scaling roofline model encodes this: compute scales with SMs, while bandwidth scales only up to an inflection point ([arXiv 2504.19516](https://arxiv.org/html/2504.19516v4)). That flat region is the opportunity. The SMs decode cannot use well are worth a lot to prefill.

## ***How We Got Here***
---
*The idea moved from "colocate several models" to "split one model's phases", and then from offline splits to splits that change every few iterations. The enabling step was a supported, in-process way to pin streams to SMs.*

```mermaid
timeline
    2024 : Sarathi-Serve chunked prefill : DistServe disaggregation : MuxServe spatial-temporal colocation
    2025 : POD-Attention fused kernel : CUDA 12.4+ green contexts adopted : PD-Multiplexing, semi-PD, Bullet, Nexus preprints
    2026 : MuxWise and Bullet at ASPLOS : DuetServe at ICML : ExpertPlex tile-level persistent kernel : dLLMSlice for diffusion LLMs
```

| When | What | Why it mattered | Source |
|---|---|---|---|
| 2024 | Sarathi-Serve makes chunked prefill the default way to stop prompts from stalling decodes | Defined the baseline multiplexing tries to beat | [arXiv 2403.02310](https://arxiv.org/abs/2403.02310) |
| 2024 | DistServe moves the phases to separate GPUs | Showed phase isolation pays, at the cost of duplication and KV transfer | [arXiv 2401.09670](https://arxiv.org/abs/2401.09670) |
| 2024 | MuxServe (ICML) colocates several LLMs and separates prefill and decode so they share compute, up to 1.8x throughput | First spatial-temporal sharing of LLM phases | [PMLR](https://proceedings.mlr.press/v235/duan24a.html) |
| Oct 2024, ASPLOS 2025 | POD-Attention fuses prefill and decode attention with SM-aware block scheduling: attention up to 59% faster, end-to-end up to 22% in Sarathi-Serve | Proved the two phases overlap well on the same hardware | [arXiv 2410.18038](https://arxiv.org/html/2410.18038v2) |
| Apr 2025 | PD-Multiplexing preprint (SJTU and NUS) on green contexts, built on SGLang | Gave decode a reserved SM slice with an SLO-driven split | [arXiv 2504.14489v1](https://arxiv.org/html/2504.14489v1) |
| Apr 2025 | semi-PD keeps disaggregated compute but unified memory, using MPS shares and background worker restarts | Showed the memory side can be shared even with process-level partitioning | [arXiv 2504.19867](https://arxiv.org/html/2504.19867v1) |
| Apr 2025 | Bullet uses libsmctrl masks and an SM-scaling roofline model, citing over 700 MB overhead for MPS with green contexts | Made the split adjustable in microseconds | [arXiv 2504.19516](https://arxiv.org/html/2504.19516v4) |
| Jul 2025 | Nexus pre-creates every green-context layout and switches between them with a dead band, through a ~150-line CUDA PyTorch extension | Showed dynamic repartitioning on commodity GPUs (L20) | [arXiv 2507.06608v1](https://arxiv.org/html/2507.06608v1) |
| Sep 2025 | SGLang ships `--enable-pdmux` as a proof of concept; LMSYS reports up to 3.06x goodput over chunked prefill | First open-source serving engine with the mode | [LMSYS](https://www.lmsys.org/blog/2025-09-28-pdmux) |
| Mar 2026 | PD-Multiplexing published at ASPLOS as **MuxWise**; Bullet also at ASPLOS | Peer-reviewed versions with contention models | [arXiv 2504.14489v3](https://arxiv.org/html/2504.14489v3), [Bullet PDF](https://xianweiz.github.io/doc/papers/26asplos_bullet.pdf) |
| Jul 2026 | DuetServe at ICML: stay aggregated, split SMs only when TBT is predicted to fail | Made multiplexing a mode you enter, not a fixed layout | [PMLR](https://proceedings.mlr.press/v306/gao26m.html) |
| Jul 2026 | ExpertPlex multiplexes both phases on MoE expert GPUs inside one persistent kernel, switching at tile boundaries | Moved the split from SMs to tiles | [arXiv 2607.18002](https://arxiv.org/html/2607.18002) |
| Dec 2026 | dLLMSlice applies the same split to diffusion LLMs' Refresh and Reuse steps | Showed the pattern outlives autoregressive decode | [arXiv 2612.13541](https://arxiv.org/html/2612.13541) |

## ***How It Works***
---
*A multiplexing engine has four parts: two streams pinned to SM groups, a latency model that knows how fast each phase runs on a given slice, a contention margin for shared bandwidth, and a scheduler that cuts prefill into pieces that fit between decode steps. MuxWise is the clearest published example, so it is the main thread here.*

### The Multiplex Loop

```mermaid
flowchart TD
    A["New requests and running decodes"] --> B["Dispatcher: pick SM split<br/>(decode gets the smallest slice<br/>that meets TBT, worst case)"]
    B --> C["Decode stream (green context D)<br/>one step as a CUDA Graph"]
    B --> D["Prefill stream (green context P)<br/>N layers of the current prefill"]
    C --> E["Poll events, no blocking sync"]
    D --> E
    E -->|"prefill finished"| F["Merge its requests into<br/>the decode batch"]
    E -->|"decode step done"| B
    F --> B
```

Sources: [MuxWise](https://arxiv.org/html/2504.14489v3), [LMSYS](https://www.lmsys.org/blog/2025-09-28-pdmux). Decode runs as a [[CUDA Graphs|CUDA Graph]] with launch under 0.5 ms; prefill uses piecewise CUDA graphs because launching it eagerly costs about 10 ms for Llama-70B on 8 A100s. When both phases have work, decode is launched first.

A sketch of the scheduling loop (simplified from MuxWise's description; the names are illustrative, not SGLang's code):

```python
while True:
    split = dispatcher.choose_split(decode_batch, prefill_queue)   # 1
    dec_stream, pre_stream = streams[split]                        # 2
    if decode_batch:
        decode_graph[split].replay(stream=dec_stream)              # 3
        dec_done = record_event(dec_stream)
    n = layers_per_window(est_decode_ms, est_prefill_ms, n_layers) # 4
    prefill.launch_layers(n, stream=pre_stream)                    # 5
    pre_done = record_event(pre_stream)
    while not (dec_done.query() or pre_done.query()):              # 6
        pass
    if prefill.finished():
        decode_batch.merge(prefill.requests)                       # 7
```

1. Every time a decode step ends or a prefill batch finishes, the dispatcher picks one of the pre-built SM splits.
2. Each split has its own pair of streams, one per green context, created once at startup.
3. Decode replays a pre-captured graph on its slice's stream. The sketch keeps one captured graph per split; how SGLang organizes its graphs is not described in the sources.
4. Work out how many prefill layers fit in one decode step (formula below).
5. Launch just those layers, so the prefill stream never runs far ahead of decode.
6. Poll CUDA events instead of calling a blocking synchronize, so the CPU can react to whichever phase finishes first. MuxWise calls this query-based synchronization.
7. Finished prefills join the running decode batch without stalling it, because they share one KV pool.

### Setting Up the Two Partitions

The CUDA side is the standard green-context recipe from [[Green Contexts and SM Partitioning]]: get the device's SM resource, split it, make a descriptor and context per group, and create one stream per context. Two points are specific to serving:

- **Make every split up front.** Resources cannot be re-split while contexts use them, so MuxWise, Nexus and SGLang build a menu of layouts at startup and switch streams. MuxWise steps in units of 16 SMs, giving 6 layouts on A100 and 7 on H100, and found finer steps added little ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)).
- **Respect the hardware minimum.** On compute capability 9.0 a green-context group is a multiple of 8 SMs by default ([CUDA Programming Guide 4.6](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html)).

SGLang's config makes the menu explicit. For a 132-SM H200 the documented example is ([SGLang docs](https://docs.sglang.ai/advanced_features/pd_multiplexing.html)):

```yaml
sm_group_num: 8
manual_divisions:            # [prefill_sm, decode_sm, decode_bs_threshold]
  - [112, 20, 1]
  - [104, 28, 5]
  - [96, 36, 10]
  - [80, 52, 15]
  - [64, 68, 20]
  - [56, 76, 25]
split_forward_token_budget: 65536
```

- `sm_group_num: 8`: the GPU is described as 8 SM groups; the docs require exactly `sm_group_num - 2` manual divisions, hence six rows.
- Each row is a layout. Its two SM counts must add up to the GPU's 132 SMs.
- The third number is a decode batch-size threshold: as the decode batch grows past it, the engine moves to a row that gives decode more SMs.
- `split_forward_token_budget` caps how many tokens one prefill piece processes.

Launch with `--enable-pdmux --pdmux-config-path <file>`.

### SM-Split Latency Models

Every system predicts each phase's latency as a function of its SM share. Three published forms:

**MuxWise (token-count regression).** Fitted per model and machine by offline profiling, with maximum error 8.16% for prefill and 8.84% for decode ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)):

$$T_{\text{prefill}} = \theta_1 \sum_i n_i^2 + \theta_2 \sum_i n_i r_i + \theta_3 \sum_i n_i + \theta_4 \qquad T_{\text{decode}} = \theta_1 \sum_i r_i + \theta_2 \cdot bs + \theta_3$$

In words: prefill time grows with the square of new tokens $n_i$ (attention among new tokens), with new tokens times reused cached tokens $r_i$ (attention to the cache), and linearly with new tokens (the GEMMs). Decode time grows with the total cached tokens it must read and with batch size $bs$. One set of $\theta$ is fitted per SM layout.

**Nexus (operator roofline with saturation).** Each operator takes the larger of its compute time and its memory time, and compute time scales as roughly $1/r$ in the SM ratio $r$ until a fitted saturation point $R_{\text{sat}}$, after which extra SMs help less through a decay coefficient ([arXiv 2507.06608](https://arxiv.org/html/2507.06608v5)):

$$T_{\text{phase}}(r) = \sum_{\text{ops}} \max\big(T^{\text{compute}}_i(r),\ T^{\text{mem}}_i\big)$$

**Bullet (SM-scaling roofline).** Compute scales linearly with SMs, bandwidth until an inflection point, with a fitted calibration factor. Its mean absolute error ranged from 5.3% (long prefill) to 10.5% (small decode batches) over 7,360 measurements ([arXiv 2504.19516](https://arxiv.org/html/2504.19516v4)). DuetServe uses a similar attention-aware roofline that costs attention per request from its query and cached lengths ([arXiv 2511.04791](https://arxiv.org/html/2511.04791v1)). See [[Analytical GPU Performance Models]].

### Bandwidth Interference and the Contention Guard

Green contexts split SMs, not DRAM bandwidth or L2 ([[GPU Memory Hierarchy]]). Prefill's attention and weight traffic competes with decode's, and GPUs give no runtime bandwidth counters to react to. The systems handle this in three ways:

- **Worst-case margin (MuxWise).** Profile a grid of token counts (powers of 4 from 2K to 128K), about 20 decode batch sizes and every SM layout, about 7K samples taking roughly 12 hours per model and machine. Record the maximum decode slowdown per cell: up to **20% on A100 and 30% on H100**. At run time, predicted decode time = solo prediction x that cell's slowdown, and the table is refined online. The margin applies only to decode; prefill only has to outlast one decode step ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)).
- **Traffic-weighted bandwidth (Nexus).** Model decode's effective bandwidth as a share of peak, weighted by how much traffic decode and prefill's attention and dense layers generate. Giving decode more SMs slows prefill, which lowers prefill's memory traffic and eases contention. Nexus models contention only for decode attention and conservatively assumes prefill's dense layers use bandwidth the rest of the time ([arXiv 2507.06608](https://arxiv.org/html/2507.06608v5)).
- **Separate contention term (Bullet).** Model memory-subsystem contention as its own factor in the roofline, then check P90 estimates against both SLOs every step ([arXiv 2504.19516](https://arxiv.org/html/2504.19516v4)).

### Worked Example - Llama 8B on an H100

A back-of-envelope sizing, using the H100 SXM's 989 TFLOP/s dense BF16 and 3.35 TB/s ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/); ridge about 295 FLOPs/byte, see [[Roofline Model and Arithmetic Intensity]]). Model: 8B parameters in BF16, about 16 GB of weights. Attention and KV reads are ignored to keep the arithmetic visible.

**Decode step, batch 64.** Each weight byte (2 bytes per parameter) feeds $2 \times 64$ FLOPs, so arithmetic intensity is about $128 / 2 = 64$ FLOPs/byte, well under 295. Memory-bound.

$$T_{\text{mem}} = \frac{16\ \text{GB}}{3.35\ \text{TB/s}} \approx 4.8\ \text{ms} \qquad T_{\text{compute}} = \frac{2 \times 8\times10^9 \times 64}{989\times10^{12}} \approx 1.0\ \text{ms}$$

On the whole GPU, decode is about 4.8 ms. Now give it 36 of 132 SMs (27%). Compute time becomes $1.0 / 0.27 \approx 3.8$ ms, still below the memory time. If those 36 SMs can still pull close to full bandwidth (the flat part of the curve in [[#Diminishing Returns per SM|Diminishing Returns per SM]]; an assumption that has to be profiled), decode stays near 4.8 ms. Apply MuxWise's worst observed H100 contention, 1.3x: about **6.3 ms**, comfortably inside a 50 ms TBT target.

**Prefill, 2,048 tokens.** Intensity is about $2 \times 2048 / 2 = 2048$ FLOPs/byte, far above the ridge. Compute-bound:

$$T_{\text{full}} = \frac{2 \times 8\times10^9 \times 2048}{989\times10^{12}} \approx 33\ \text{ms} \qquad T_{96\ \text{SMs}} \approx \frac{33}{96/132} \approx 45\ \text{ms}$$

So prefill gives up about 27% of its speed, decode gives up close to nothing in this idealized case, and neither phase ever waits for the other. Compare chunked prefill, where every decode step would also carry a share of that 33 ms of prefill work. Real numbers are worse than this sketch, since prefill's attention is also memory-heavy and tensor cores rarely reach peak, which is why the systems above fit their models from measurements.

### Layer-Wise Prefill and Bubbles

If prefill is launched as one long forward pass, the decode stream finishes its step and the CPU cannot start the next prefill piece until the whole pass returns. If prefill is launched too finely, its SMs sit idle between pieces. MuxWise sizes each prefill launch to cover one decode step ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)):

$$N_{PL} = \left\lceil \frac{T_d \times N_T}{T_P} \right\rceil$$

In words: launch as many layers as fit in one decode step, where $T_d$ is the predicted decode step time, $T_P$ the predicted time for the whole prefill and $N_T$ the number of transformer layers. Using the example above: $T_d = 6.3$ ms, $T_P = 45$ ms and $N_T = 32$ layers for Llama 8B give $\lceil 6.3 \times 32 / 45 \rceil = \lceil 4.5 \rceil = 5$ layers per decode step.

```mermaid
gantt
    title One H100, chunked prefill vs multiplexing (illustrative)
    dateFormat x
    axisFormat %L ms
    section Chunked prefill
    decode + chunk 1 :a1, 0, 14ms
    decode + chunk 2 :a2, after a1, 14ms
    decode + chunk 3 :a3, after a2, 14ms
    section Decode, 36 SMs
    step 1 :b1, 0, 6ms
    step 2 :b2, after b1, 6ms
    step 3 :b3, after b2, 6ms
    step 4 :b4, after b3, 6ms
    step 5 :b5, after b4, 6ms
    step 6 :b6, after b5, 6ms
    section Prefill, 96 SMs
    layers 1-5 :c1, 0, 7ms
    layers 6-10 :c2, after c1, 7ms
    layers 11-15 :c3, after c2, 7ms
    layers 16-20 :c4, after c3, 7ms
    layers 21-25 :c5, after c4, 7ms
```

Bullet does the same thing from a different angle: its prefill engine launches a fixed number of layers per step and syncs with the CPU between steps, while decode is a CUDA Graph ([arXiv 2504.19516](https://arxiv.org/html/2504.19516v4)). dLLMSlice splits each diffusion Refresh into single-layer units so it can be paused or resized at layer boundaries, at most 0.2% overhead ([arXiv 2612.13541](https://arxiv.org/html/2612.13541)).

Layer boundaries also make preemption cheap. In MuxWise a newly arrived short prefill may preempt a long one if the long one still meets its own TTFT target ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)).

### Choosing and Changing the Split

| System | Rule |
|---|---|
| MuxWise | Decode gets the best-fit slice that meets TBT under worst-case contention; prefill gets the rest. Re-decided after each decode step and prefill batch |
| Nexus | Two modes picked by KV cache usage: prefill-first when usage is low (minimize prefill time with decode within $\beta$ of its best), decode-first when high (the reverse, with prefill within $\alpha$). Greedy search in 1% steps; changes smaller than a dead band $\delta$ are ignored. Prefill is shortest-prompt-first, decode FCFS |
| Bullet | Check TTFT and TPOT at P90 every step; reorder prefills by predicted latency, cap prefill batches at an arithmetic-intensity limit, pause decode briefly if TPOT still holds, fall back to a balanced split if both SLOs cannot be met |
| semi-PD | Fit TTFT with a queueing term and TPOT as inverse-linear in decode's share; grow whichever share misses its target |
| DuetServe | Run aggregated (chunked prefill) by default; switch to an SM split only when the model predicts a TBT violation, choosing the split that maximizes throughput under the TBT bound |

Sources: [MuxWise](https://arxiv.org/html/2504.14489v3), [Nexus](https://arxiv.org/html/2507.06608v5), [Bullet](https://arxiv.org/html/2504.19516v4), [semi-PD](https://arxiv.org/html/2504.19867v1), [DuetServe](https://arxiv.org/html/2511.04791v1).

### One KV Pool

Sharing memory is the half of the design that makes it more than "disaggregation on one GPU":

- **Same process (green contexts):** both phases allocate from one paged KV pool ([[PagedAttention]]). A finished prefill's blocks become the decode request's blocks with no copy, and prefix-cache hits work across phases ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)).
- **Separate processes (MPS, libsmctrl):** a resident process allocates weights and KV once and shares them by CUDA IPC handles; only metadata moves between engines (ZeroMQ in Bullet). Because two processes allocate from one pool asynchronously, allocation is locked or made atomic ([semi-PD](https://arxiv.org/html/2504.19867v1), [Bullet](https://arxiv.org/html/2504.19516v4)).

### The Systems Side by Side

| System | Venue | Partitioning | Hardware tested | Reported result |
|---|---|---|---|---|
| MuxWise (PD-Multiplexing) | ASPLOS 2026 | Green contexts, 16-SM steps | 8x A100, H100, H200; Llama 8B/70B, Qwen3-235B | 2.20x avg, up to 3.06x throughput under SLO; P99 TTFT 3.57x better than chunked prefill, 1.66x better than SGLang disaggregation |
| Nexus | arXiv 2025 | Green contexts, pre-created layouts | 1-2x L20; Qwen2.5 3B/14B, Llama 3.1 8B | Up to 2.2x throughput, 20x lower TTFT, 2.5x lower TBT vs vLLM; 1.4x vLLM-disaggregated with half the GPUs |
| Bullet | ASPLOS 2026 | libsmctrl masks + MPS, separate processes | A100, H100, H20; Llama 3.1 8B/70B, Qwen3-235B | 1.26x avg, up to 1.55x throughput |
| semi-PD | arXiv 2025 | MPS shares, background restarts | A100, A800, H200; Llama 3 up to 405B, DeepSeek V3 | 1.55-1.72x more requests within SLO |
| DuetServe | ICML 2026 | libsmctrl, only when needed | H100; Qwen3 8B/14B | Up to 1.3x throughput |
| ExpertPlex | arXiv Jul 2026 | Tile-level phases in a persistent kernel (MoE GPUs only) | 8x H800 nodes; MiniMax-M2.7, GLM-5.1 | Up to 1.66x over colocation, 1.41x over SGLang PDMux on one setup |

Sources are the papers linked above. Baselines, models and SLOs differ between papers, so the columns are not comparable with each other ([[Benchmarking GPU Kernels Correctly]]).

## ***Where It Is Now***
---
*As of December 2026, prefill-decode multiplexing is peer-reviewed, available as an opt-in SGLang mode, and the baseline that newer serving designs measure themselves against. The research frontier has moved to finer-grained switching and to new workloads.*

- **In SGLang.** `--enable-pdmux` with a YAML layout file is documented ([SGLang docs](https://docs.sglang.ai/advanced_features/pd_multiplexing.html)). The LMSYS post listed its gaps: speculative decoding and MTP need scheduler changes, results were reproduced only on PyTorch 2.6 (newer versions hit CUDA Graph and NCCL issues), MoE results were preliminary, and full integration was still on the roadmap ([LMSYS](https://www.lmsys.org/blog/2025-09-28-pdmux)). I found no later public statement that these are closed. See [[Speculative Decoding]].
- **Peer-reviewed.** MuxWise and Bullet appeared at ASPLOS 2026 (March, Pittsburgh), DuetServe at ICML 2026 ([MuxWise](https://arxiv.org/html/2504.14489v3), [Bullet](https://xianweiz.github.io/doc/papers/26asplos_bullet.pdf), [PMLR](https://proceedings.mlr.press/v306/gao26m.html)).
- **It is now the baseline.** ExpertPlex (Jul 2026) benchmarks against "SGLang-PDMux" alongside chunked prefill and disaggregation. It reports 1.41x over PDMux on MiniMax-M2.7 with ShareGPT and roughly even results on GLM-5.1 with ShareGPT ([arXiv 2607.18002](https://arxiv.org/html/2607.18002)).
- **Finer switching.** ExpertPlex's microbenchmark reports that its tile-level persistent kernel slows prefill 1.12x with 8% decode overhead, against 3.33x and 4.07x prefill slowdowns under MPS and green contexts, and a 13.79x decode latency increase with CUDA stream priorities alone ([arXiv 2607.18002](https://arxiv.org/html/2607.18002)). This is one paper's setup, but it shows where the next step is going: from fixed SM slices to scheduling inside a kernel ([[Megakernels]], [[GPU-Resident Task Schedulers]]).
- **New workloads.** dLLMSlice (Dec 8, 2026) uses two green contexts for diffusion LLMs' Refresh and Reuse phases on A100 and L40S, reporting 15-45% more goodput than the Sangam baseline under high load ([arXiv 2612.13541](https://arxiv.org/html/2612.13541)).
- **Better CUDA support.** CUDA 13.5 (Nov 2026) added supplemental SMs for localized green contexts and lets MPS partitions lend idle SMs, and FlashInfer and cuda.core expose green contexts from Python, so the ~150-line extension Nexus needed in 2025 is no longer necessary. Details in [[Green Contexts and SM Partitioning#Where It Is Now|Green Contexts and SM Partitioning]].
- **Combined with disaggregation.** LMSYS named using multiplexing inside decode instances that are not running at full batch size as future work ([LMSYS](https://www.lmsys.org/blog/2025-09-28-pdmux)), and semi-PD reports cluster-scale results with NVIDIA Dynamo ([arXiv 2504.19867](https://arxiv.org/html/2504.19867v1)). The two approaches are converging rather than competing ([[Prefill-Decode Disaggregation]], [[Disaggregated Systems]]).

## ***Trade-offs & Open Problems***
---
*Multiplexing trades a coarse, static problem (how many GPUs per phase) for a fine, dynamic one (how many SMs per phase, every few milliseconds). The unsolved part is the resource nobody partitions: memory bandwidth.*

- **Bandwidth is shared and unmeasured.** Every system profiles contention offline and adds a margin. Worst-case margins waste SMs on easy steps; average-case margins break SLOs on hard ones. GPUs offer no runtime bandwidth counter to close the loop.
- **Profiling cost per model and GPU.** MuxWise needs a few hours for its latency model and about 12 hours for its contention table per model and machine ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)). A new model, quantization format or driver means profiling again.
- **Coarse menus.** Green contexts cannot be resized in place, so systems pick from a handful of pre-made layouts (6 on A100, 7 on H100 in MuxWise). Nexus notes switching can briefly underutilize the GPU or stall ([arXiv 2507.06608](https://arxiv.org/html/2507.06608v5)). Mask-based tools switch in microseconds but use an unofficial interface.
- **Prefill gets slower.** Decode's priority means prefill always runs on a partial GPU. That is the right trade for TBT, but MuxWise does not guarantee TTFT directly; it argues that a prefill SLO miss means the instance is over capacity ([arXiv 2504.14489](https://arxiv.org/html/2504.14489v3)).
- **Kernels assume the whole GPU.** Persistent GEMMs and attention kernels size their grids to the SM count ([[Persistent Kernels and Stream-K]]). On a partition they must read the partition's size, and kernels that need large clusters need groups that can co-schedule them ([[Thread Block Clusters and Distributed Shared Memory]]).
- **Tensor parallelism.** Each GPU in a TP group must use the same split at the same time, or the all-reduces wait for the slowest ([[Compute-Communication Overlap for Tensor Parallelism]]). Distributed CUDA graphs were one of SGLang's reported pain points ([LMSYS](https://www.lmsys.org/blog/2025-09-28-pdmux)).
- **Speculative decoding and MTP** change decode from one token per step to a verify step of several, which breaks the simple decode latency model; LMSYS listed support as future work.
- **Memory capacity is still one GPU's.** Multiplexing shares weights and KV but cannot add HBM. At very large models or contexts, disaggregation across GPUs remains necessary ([[KV Cache Serving as a Distributed Cache]]).
- **Determinism.** Running the same request on a different SM count can change kernel choices and reduction order ([[Deterministic and Batch-Invariant Kernels]]); none of the papers above reports how its split interacts with batch-invariant serving.

## ***Resources***
---
*The papers in rough order of usefulness, then the engine docs.*

- [MuxWise: Towards High-Goodput LLM Serving with Prefill-decode Multiplexing](https://arxiv.org/html/2504.14489v3): Chen, Cui, Zhao et al. (SJTU, NUS), ASPLOS 2026. Earlier title: "Optimizing SLO-oriented LLM Serving with PD-Multiplexing" ([v1](https://arxiv.org/html/2504.14489v1)). The most complete design: latency model, contention guard, layer-wise prefill.
- [PD-Multiplexing: Unlocking High-Goodput LLM Serving with GreenContext](https://www.lmsys.org/blog/2025-09-28-pdmux): LMSYS blog, Sep 28, 2025.
- [SGLang PD Multiplexing docs](https://docs.sglang.ai/advanced_features/pd_multiplexing.html): flags and the YAML layout file.
- [Nexus: Proactive Intra-GPU Disaggregation of Prefill and Decode](https://arxiv.org/html/2507.06608v5): Shi, Cai, Du, Jia, 2025 ([v1 with implementation details](https://arxiv.org/html/2507.06608v1)).
- [Bullet: Boosting GPU Utilization for LLM Serving via Dynamic Spatial-Temporal Orchestration](https://arxiv.org/html/2504.19516v4): Lin et al. (Sun Yat-sen), ASPLOS 2026 ([PDF](https://xianweiz.github.io/doc/papers/26asplos_bullet.pdf)).
- [semi-PD: Phase-Wise Disaggregated Computation and Unified Storage](https://arxiv.org/html/2504.19867v1): Hong et al. (Tsinghua, Infinigence-AI, SJTU), 2025.
- [DuetServe: Harmonizing Prefill and Decode via Adaptive GPU Multiplexing](https://arxiv.org/html/2511.04791v1): Gao et al. (USC, UC Riverside, Wisconsin), ICML 2026 ([PMLR](https://proceedings.mlr.press/v306/gao26m.html)).
- [POD-Attention: Unlocking Full Prefill-Decode Overlap](https://arxiv.org/html/2410.18038v2): Kamath et al. (UW, Microsoft Research India), ASPLOS 2025. The intra-SM alternative.
- [ExpertPlex: High-Goodput Disaggregated Serving for MoE LLMs with Adaptive Persistent Kernels](https://arxiv.org/html/2607.18002): Wu et al. (Peking University), 2026.
- [dLLMSlice: Elastic SM Partitioning for Diffusion LLM Serving](https://arxiv.org/html/2612.13541): Moghadampanah et al. (Virginia Tech), Dec 2026.
- Baselines: [Sarathi-Serve](https://arxiv.org/abs/2403.02310) (chunked prefill), [DistServe](https://arxiv.org/abs/2401.09670) (disaggregation), [MuxServe](https://proceedings.mlr.press/v235/duan24a.html) (ICML 2024).
- [CUDA Programming Guide 4.6, Green Contexts](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/green-contexts.html).

## ***Related Notes***
---
*The partitioning mechanisms underneath, the serving designs this competes with, and the kernels that have to cope with a partial GPU.*

- [[Green Contexts and SM Partitioning]] — The API most multiplexing systems use to pin each phase to its SMs.
- [[MIG and MPS - Sharing a GPU]] — MPS SM shares (semi-PD) and why MIG is too static for this.
- [[Software GPU Schedulers for Multi-Tenant Inference]] — Sharing a GPU between tenants rather than between one model's phases.
- [[GPU Host Interface - Channels, Pushbuffers and Runlists]] — The launch descriptor field libsmctrl edits.
- [[LLM Serving]] — Continuous batching and chunked prefill, the baseline.
- [[Prefill-Decode Disaggregation]] — Splitting the phases across GPUs instead of SMs.
- [[KV Cache]] and [[PagedAttention]] — The shared pool that makes one-GPU multiplexing cheaper than disaggregation.
- [[Roofline Model and Arithmetic Intensity]] — Why prefill is compute-bound and decode memory-bound.
- [[Analytical GPU Performance Models]] — The family the SM-split latency models belong to.
- [[GPU Memory Hierarchy]] — The bandwidth and L2 that partitions still share.
- [[Occupancy and Latency Hiding]] — Why a memory-bound kernel saturates bandwidth with few SMs.
- [[CUDA Graphs]] — Decode steps replayed per partition.
- [[Streams, Events and Async Execution]] — Event polling instead of blocking syncs.
- [[Kernel Fusion]] — POD-Attention's intra-SM alternative.
- [[FlashAttention]] — The attention kernels each phase runs unchanged.
- [[Persistent Kernels and Stream-K]] — Grids sized to the SM count, and ExpertPlex's tile-level phase switching.
- [[Megakernels]] and [[GPU-Resident Task Schedulers]] — Scheduling inside one kernel, the direction ExpertPlex points.
- [[Thread Block Clusters and Distributed Shared Memory]] — Why partition sizes must allow co-scheduled clusters.
- [[Compute-Communication Overlap for Tensor Parallelism]] — Keeping TP ranks in step when each is partitioned.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Another use of green contexts to overlap two kinds of work.
- [[Deterministic and Batch-Invariant Kernels]] — What changing SM counts can do to reproducibility.
- [[Speculative Decoding]] — A decode style the current schedulers do not yet handle.
- [[Disaggregated Systems]] and [[KV Cache Serving as a Distributed Cache]] — The cluster-scale side of the same trade.
- [[Benchmarking GPU Kernels Correctly]] — Why cross-paper speedups disagree.
- [[Speculative Decoding Kernels and Verification]] — What a verify step does on the GPU and why its length varies.
- [[Multi-Token Decode Attention Kernels]] — The attention kernels for a verify step, and engines that send small prefill chunks down the decode path.
