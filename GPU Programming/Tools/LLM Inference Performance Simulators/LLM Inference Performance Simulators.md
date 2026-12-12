---
tags:
  - gpu-programming
  - tools
  - simulation
  - performance-models
  - llm-inference
  - llm-serving
  - vidur
  - aiconfigurator
aliases:
  - LLM Serving Simulators
  - LLM Inference Simulators
  - Vidur
  - AIConfigurator
  - Serving Configuration Search
status: complete
sources:
  - https://arxiv.org/html/2405.05465v1
  - https://www.microsoft.com/en-us/research/publication/vidur-a-large-scale-simulation-framework-for-llm-inference/
  - https://arxiv.org/pdf/2312.03134
  - https://arxiv.org/abs/2408.05499
  - https://arxiv.org/html/2602.23036
  - https://arxiv.org/html/2406.01698v3
  - https://arxiv.org/html/2411.17651v2
  - https://arxiv.org/html/2601.06288v1
  - https://developer.nvidia.com/blog/removing-the-guesswork-from-disaggregated-serving
  - https://docs.nvidia.com/dynamo/dev/additional-resources/ai-configurator-reference.md
  - https://arxiv.org/html/2601.00397v1
  - https://arxiv.org/pdf/2605.00616
  - https://arxiv.org/html/2605.21312v2
  - https://arxiv.org/html/2605.07985v2
  - https://arxiv.org/pdf/2605.17164
  - https://arxiv.org/html/2606.28565v2
created: 2026-11-29
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Metrics Being Predicted|The Metrics Being Predicted]]
    - [[#Iteration-Level Batching Makes Time Depend on the Batch|Iteration-Level Batching Makes Time Depend on the Batch]]
    - [[#Two Layers - Step-Time Predictor and Serving Simulator|Two Layers - Step-Time Predictor and Serving Simulator]]
    - [[#Prefill Is Compute-Bound, Decode Is Memory-Bound|Prefill Is Compute-Bound, Decode Is Memory-Bound]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Event Loop|The Event Loop]]
    - [[#Four Ways to Predict a Step|Four Ways to Predict a Step]]
    - [[#Vidur - Profile Operators, Fit a Random Forest|Vidur - Profile Operators, Fit a Random Forest]]
    - [[#KernelSight-LM - Roofline Times a Learned Efficiency|KernelSight-LM - Roofline Times a Learned Efficiency]]
    - [[#AIConfigurator - An Operator Database and a Fast Search|AIConfigurator - An Operator Database and a Fast Search]]
    - [[#Hardware Templates - LLMCompass and GenZ|Hardware Templates - LLMCompass and GenZ]]
    - [[#Emulation - Run the Real Engine on a Fake Clock|Emulation - Run the Real Engine on a Fake Clock]]
    - [[#Worked Example - A Decode Step on an H100|Worked Example - A Decode Step on an H100]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
    - [[#What TTFT and TPOT Predictions Miss|What TTFT and TPOT Predictions Miss]]
    - [[#Other Limits|Other Limits]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An LLM inference performance simulator predicts how a serving deployment (model, GPUs, parallelism, batching policy, disaggregation) will perform on a request trace, without renting the GPUs to try it. It joins a per-step GPU time model to a simulation of the serving engine's scheduler.*

- **The question it answers:** "With this model on these GPUs, which TP/PP/EP split, batch policy and prefill/decode ratio gives the most tokens per second per GPU while keeping time to first token (TTFT) and time per output token (TPOT) under target?" There are thousands of candidate configurations, and each takes hours of GPU time to measure.
- **Two layers:** a **step-time predictor** turns a batch (how many prefill and decode tokens, how much KV cache) into a duration, using profiled kernels, a [[Roofline Model and Arithmetic Intensity|roofline]] scaled by measured efficiency, or a hardware template. A **serving simulator** replays arrivals, runs the engine's scheduler, tracks [[KV Cache]] memory, and advances a clock by each predicted step.
- **The main tools:** **Vidur** (Microsoft Research India and Georgia Tech, MLSys 2024), **LLMCompass** (Princeton, ISCA 2024), **LLMServingSim** (KAIST, 2024; 2.0 in 2026), **GenZ** (Georgia Tech, Intel, Meta, Google), **APEX**, **AIConfigurator** (NVIDIA, inside Dynamo), and in 2026 **Revati**, **Frontier**, **Charon**, **Dooly** and **KernelSight-LM**.
- **Why it pays:** Vidur's authors estimate their config search for LLaMA2-70B at about one CPU-hour ($9.93 on Azure) against about 42K GPU hours (~$218K) to explore by deployment ([Vidur](https://arxiv.org/html/2405.05465v1)). AIConfigurator searches hundreds of configurations in under a second on H100 data ([AIConfigurator](https://arxiv.org/html/2601.06288v1)).
- **How accurate:** published end-to-end errors are mostly 2 to 15%, each on its authors' own testbed. TPOT is predicted better than TTFT in every paper that reports both, and error grows near capacity, where queueing amplifies small step-time mistakes.
- **Now (Nov 2026):** the field is moving from re-implemented schedulers toward reusing or running the real engine (Frontier reuses production scheduler logic; Revati runs unmodified vLLM and SGLang on virtual GPUs). Predicting unreleased GPUs from datasheets alone still roughly triples per-kernel error compared with one microbenchmark sweep on the target (12.1% vs 3.8% in [KernelSight-LM](https://arxiv.org/html/2606.28565v2)).

## ***The Problem***
---
*Serving performance depends on dozens of interacting knobs, and the only exact way to know a configuration's TTFT and throughput is to deploy it and replay traffic. At cluster scale that costs more than the deployment decision is worth.*

The knobs multiply:

| Knob | Typical choices | Why it interacts with the others |
|---|---|---|
| GPU type and count | H100, H200, B200, GB200, MI300X | Bandwidth sets decode speed; memory sets KV capacity and so batch size |
| Parallelism | TP, PP, EP, DP, and their products | TP cuts per-GPU weights but adds an all-reduce per layer ([[Multi-GPU Communication - NVLink and NCCL]]) |
| Batching policy | vLLM, Orca, Sarathi-Serve chunked prefill | Decides how prefill and decode share each step |
| Chunk size, max batch size | Hundreds of values | Trades TTFT against TPOT |
| Serving mode | Aggregated or [[Prefill-Decode Disaggregation\|disaggregated]] (xPyD) | Disaggregation adds KV transfer and a prefill:decode ratio to choose |
| Runtime features | [[CUDA Graphs]], [[Speculative Decoding]], prefix caching, quantization | Each changes step time in workload-dependent ways |
| Workload | Prompt and output length distributions, arrival rate | The best config for chat is not the best for summarization |

Measuring all of this on hardware is the cost the simulators exist to avoid. Revati's authors estimate that evaluating 100 configurations on a 64-GPU cluster takes 12,800 to 25,600 GPU-hours, roughly $32,000 to $179,200 at $2.50 to $7 per H100-hour ([Revati](https://arxiv.org/html/2601.00397v1)). APEX reports that evaluating all parallel plans for its workloads would take about 160 hours on 8 H100s, versus under 2.5 hours on one CPU ([APEX](https://arxiv.org/html/2411.17651v2)).

A pure formula is not enough either. A [[Roofline Model and Arithmetic Intensity|roofline]] gives one step's lower bound, but TTFT depends on how long a request waits in the queue, which depends on every other request's steps, which depend on the batching policy and the free KV memory. That feedback loop is why these tools simulate the scheduler rather than just estimating a forward pass.

## ***Foundations***
---
*Four ideas carry the rest: the latency metrics serving is judged by, why continuous batching makes a step's cost depend on what is in the batch, the split between a step-time model and a serving simulator, and why prefill and decode stress different parts of the GPU.*

### The Metrics Being Predicted

| Metric | Meaning | What dominates it |
|---|---|---|
| **TTFT** (time to first token) | Arrival to first output token | Queueing delay plus the prefill step(s) |
| **TPOT / TBT / ITL** | Time between successive output tokens | Decode step time, slowed when prefill chunks share the step |
| **End-to-end latency** | Arrival to last token | TTFT + (output tokens − 1) × TPOT |
| **Throughput** | Tokens per second, often per GPU | Batch size, which KV memory limits |
| **Goodput** | Throughput counting only requests that meet TTFT and TPOT targets | All of the above |

Deployment tools such as AIConfigurator take TTFT and TPOT targets as inputs and maximize tokens/s/GPU under them ([Dynamo docs](https://docs.nvidia.com/dynamo/dev/additional-resources/ai-configurator-reference.md)).

### Iteration-Level Batching Makes Time Depend on the Batch

Modern engines (see [[LLM Serving]]) batch at the granularity of one forward pass. Every step, the scheduler picks which requests run: some doing prefill (or a chunk of it), the rest decoding one token each. Requests join and leave between steps. So the GPU's work changes every few milliseconds, and the simulator must predict the duration of *this* batch, not a fixed workload. Vidur's authors call this the core difficulty: a request's latency depends on the batches it happened to share ([Vidur](https://arxiv.org/html/2405.05465v1)).

### Two Layers - Step-Time Predictor and Serving Simulator

```mermaid
flowchart LR
    subgraph Workload
        T[Request trace<br/>arrivals, prompt and output lengths]
    end
    subgraph Serving simulator
        R[Router<br/>which replica] --> S[Replica scheduler<br/>batching policy, KV blocks]
        S --> B[Batch descriptor<br/>prefill tokens, decode tokens, KV lengths]
    end
    subgraph Step-time predictor
        P[Per-operator times<br/>GEMM, attention, MoE, collectives] --> D[Step duration]
    end
    T --> R
    B --> P
    D --> C[Advance clock<br/>record TTFT, TPOT, memory]
    C --> S
```

- The **step-time predictor** is the GPU part. It is where this vault's other performance notes plug in: [[Analytical GPU Performance Models]], [[GEMM Autotuning and Kernel Selection|GEMM heuristics]], [[FlashAttention]] cost, [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine|MoE kernels]], collectives.
- The **serving simulator** is a discrete-event simulation of the engine: request routing, the batching policy, KV-cache block allocation, preemption, prefill/decode hand-off. Its behaviour must match the real engine's scheduler, or the batches it predicts will not be the batches that run.

### Prefill Is Compute-Bound, Decode Is Memory-Bound

A dense transformer with $P$ parameters does about $2P$ FLOPs per token. Prefill processes a whole prompt in one step, so it does $2P \cdot L$ FLOPs while reading the weights once: high [[Roofline Model and Arithmetic Intensity|arithmetic intensity]], compute-bound. Decode processes one token per request but must read all the weights and every request's KV cache each step: low intensity, bandwidth-bound. LLMCompass's design study confirms the split: decoding "barely" gains from more compute and is most sensitive to memory bandwidth ([LLMCompass](https://arxiv.org/pdf/2312.03134)).

A first-order decode step model:

$$
t_{\text{decode}} \approx \max\!\left(\frac{W + \sum_{i=1}^{n} L_i \, b_{\text{kv}}}{\mathrm{BW}},\ \frac{2P\,n}{F}\right) + t_{\text{host}}
$$

In plain words: a decode step takes as long as reading the weights $W$ plus every request's KV cache ($L_i$ tokens at $b_{\text{kv}}$ bytes each) at bandwidth $\mathrm{BW}$, or doing $2P$ FLOPs for each of the $n$ requests at throughput $F$, whichever is larger, plus CPU-side time the GPU cannot hide. The [[#Worked Example - A Decode Step on an H100|worked example]] puts numbers on it.

## ***How We Got Here***
---
*Serving simulators appeared once continuous batching made LLM latency a scheduling problem, and grew as serving added chunked prefill, disaggregation, MoE and speculative decoding, each of which the earlier tools could not represent.*

- **2022-2023, the scheduling problem appears.** Iteration-level batching (Orca) and paged KV memory (vLLM) make each request's latency depend on the batches it joins; see [[LLM Serving]].
- **Dec 2023, hardware design for LLMs.** LLMCompass (Princeton, ISCA 2024) describes a chip as a template of cores, buffers and memory, searches tilings per operator, and adds an area and cost model, so architects can ask what an LLM chip should look like ([LLMCompass](https://arxiv.org/pdf/2312.03134)).
- **May 2024, the serving simulator.** Vidur (MLSys 2024) profiles a few operator shapes, fits random forests for the rest, and runs a discrete-event replica of vLLM, Orca, Sarathi-Serve, FasterTransformer and LightLLM schedulers, plus Vidur-Search for configuration search ([Vidur](https://arxiv.org/html/2405.05465v1)).
- **2024, platform studies.** GenZ (Georgia Tech, Intel, Meta, Google) models distributed platforms analytically for future-model questions ([GenZ](https://arxiv.org/html/2406.01698v3)); LLMServingSim (KAIST, IISWC 2024) co-simulates serving with accelerator simulators at under 14.7% error ([LLMServingSim](https://arxiv.org/abs/2408.05499)); APEX (USC, Berkeley, UCLA, Microsoft) searches parallel plans with an iteration-level batching model ([APEX](https://arxiv.org/html/2411.17651v2)).
- **2025, serving outgrows the replica.** Prefill-decode disaggregation, expert parallelism and speculative decoding go mainstream; a single homogeneous replica no longer describes the system.
- **Jan to Mar 2026, vendor tooling and emulation.** NVIDIA publishes AIConfigurator, the configuration search behind Dynamo, with a database of operators measured per GPU and framework ([AIConfigurator](https://arxiv.org/html/2601.06288v1), [NVIDIA blog](https://developer.nvidia.com/blog/removing-the-guesswork-from-disaggregated-serving)). Revati (Georgia Tech) runs unmodified vLLM and SGLang on virtual GPUs with a fast-forwarded clock ([Revati](https://arxiv.org/html/2601.00397v1)). LLMServingSim 2.0 adds disaggregation, MoE, prefix caching and memory tiers ([LLMServingSim 2.0](https://arxiv.org/html/2602.23036)).
- **May to Jul 2026, fidelity and transfer.** Frontier (CUHK) models disaggregated, attention-FFN-split and speculative serving on top of Vidur's modules ([Frontier](https://arxiv.org/html/2605.21312v2)); Charon (ByteDance Seed, UT Austin) unifies training and inference ([Charon](https://arxiv.org/pdf/2605.17164)); Dooly (UT Austin) cuts profiling cost ([Dooly](https://arxiv.org/html/2605.07985v2)); LLM-Emu (Cambridge) emulates inside a vLLM process ([LLM-Emu](https://arxiv.org/pdf/2605.00616)); KernelSight-LM (AWS, BU) predicts an unseen GPU from datasheets ([KernelSight-LM](https://arxiv.org/html/2606.28565v2)).

```mermaid
timeline
    title LLM inference performance simulators
    2023 : LLMCompass (hardware template, cost model)
    2024 : Vidur (profile + random forest + DES)
         : GenZ, LLMServingSim, APEX
    2026 H1 : AIConfigurator (Dynamo), Revati (emulation)
            : LLMServingSim 2.0
    2026 mid : Frontier, Charon, Dooly, LLM-Emu
             : KernelSight-LM (cross-GPU transfer)
```

## ***How It Works***
---
*Every tool is an event loop around a step-time function. They differ in where step times come from (profiling, formulas, learned models, hardware templates) and in how faithfully the loop copies the real engine (re-implemented scheduler, reused scheduler, or the real engine itself).*

### The Event Loop

A minimal serving simulator in Python:

```python
clock = 0.0
pending = ArrivalQueue(trace)                     # requests sorted by arrival time
while pending or sched.has_work():
    for req in pending.pop_until(clock):          # 1
        sched.admit(req)
    batch = sched.next_batch(kv_free=kv.free())   # 2
    if batch is None:
        clock = pending.next_time(); continue     # 3
    clock += predictor.step_time(batch)           # 4
    sched.finish_step(batch, clock)               # 5
```

1. Every request whose arrival time has passed joins the scheduler's waiting queue.
2. The scheduler applies the engine's batching policy (which prefills to start, which decodes to continue, whom to preempt) given the free KV blocks.
3. An idle system jumps straight to the next arrival: this jump is why simulation runs faster than real time.
4. The step-time predictor turns the batch into a duration, and the clock advances by it. All of the GPU modelling lives in this one call.
5. Each request in the batch gets a token; the first token's time gives its TTFT, later ones give TPOT, and finished requests free their KV blocks.

Real simulators add a router across replicas, pipeline stages with micro-batches, KV transfer between prefill and decode pools, and communication events. Vidur's scheduler is three-tier: global (routing), replica (batching and memory) and replica-stage (micro-batches within a pipeline stage) ([Vidur](https://arxiv.org/html/2405.05465v1)).

### Four Ways to Predict a Step

| Approach | Where times come from | Strengths | Weaknesses | Tools |
|---|---|---|---|---|
| **Profile and interpolate** | Run real kernels at a grid of shapes on the target GPU; random forest or interpolation between points | Captures wave quantization, kernel choice, library quirks | Needs the GPU; hours of profiling per model, backend and GPU | Vidur, AIConfigurator, LLMServingSim 2.0, Frontier, Charon, Dooly |
| **Roofline × efficiency** | $\max(\text{FLOPs}/F, \text{bytes}/\mathrm{BW})$ scaled by a measured or learned efficiency | Works for unreleased GPUs from datasheets | Efficiency does not transfer perfectly across generations | KernelSight-LM, GenZ, AIConfigurator's fallback, Charon's analytical engine |
| **Hardware template plus mapper** | Describe cores, buffers and memory; search tilings per operator | Answers "what if the chip were different" | Must be validated against real chips; slower | LLMCompass, LLMServingSim (with accelerator simulators) |
| **Emulation** | Run the real serving engine; replace GPU work with predicted delays | Scheduler is exactly the engine's | Still needs a kernel-time source; tied to one engine's internals | Revati, LLM-Emu |

### Vidur - Profile Operators, Fit a Random Forest

Vidur sorts operators into three groups ([Vidur](https://arxiv.org/html/2405.05465v1)):

- **Token-level operators** (the GEMMs and pointwise ops) depend only on the total tokens in the batch. They are profiled as PyTorch kernels timed with CUPTI. Tensor-parallel shards are generated from the model spec so a multi-GPU configuration can be profiled on one GPU.
- **Sequence-level operators** (attention) also depend on each request's context length. A batch of prefills is approximated by one prefill whose length is the square root of the sum of squared prompt lengths, because prefill attention cost grows with the square of length. Decode attention is modelled by total KV-cache bytes read, since it is memory-bound.
- **Communication operators** (all-reduce, all-gather, send/receive) are profiled once per topology, independent of the model.

Unprofiled shapes are filled in with random-forest regression. The authors rejected polynomial fits because "simple polynomial regression does not capture the non-linear runtime characteristics of CUDA kernels," which come from tile and wave quantization: the same steps that [[Analytical GPU Performance Models]] model explicitly.

Vidur reports under 9% latency error across its range, P95 error up to 3.33% on static workloads, and under 5% on dynamic workloads at 85% of capacity. At 95% of capacity error reaches 12.65% for LLaMA2-7B, which the authors attribute to errors cascading near capacity; the 7B model is also hurt by CPU overhead, which Vidur does not model ([Vidur](https://arxiv.org/html/2405.05465v1)).

### KernelSight-LM - Roofline Times a Learned Efficiency

KernelSight-LM (AWS and Boston University, Jul 2026) replaces Vidur's profiled operator tables with a per-kernel formula, inside Vidur's event loop ([KernelSight-LM](https://arxiv.org/html/2606.28565v2)):

$$
t = \max\!\left(t_{\text{roof}} \cdot \eta,\ t_0\right),\qquad t_{\text{roof}} = \max\!\left(\frac{\text{FLOPs}}{F}\cdot q_{\text{wave}},\ \frac{\text{bytes}}{\mathrm{BW}}\right)
$$

In plain words: a kernel takes its roofline time (compute adjusted for partial waves, or memory, whichever is larger) times an efficiency factor $\eta \ge 1$ that says how far real kernels fall short of the roofline, but never less than a fixed launch floor $t_0$. The floor is applied after $\eta$ so that launch cost is not scaled.

- $\eta$ is learned per kernel family (GEMM, LM head, prefill attention, decode attention, elementwise) from dimensionless features such as arithmetic intensity, wave count and L2 residency.
- **Tier A** uses only datasheet peaks and an $\eta$ trained on other GPUs. **Tier B** adds one microbenchmark sweep on the target.
- Step time is not the sum of kernel times: host-side launch work runs in parallel with the GPU and shows only when it exceeds GPU time. The authors note that an additive model over-counts, "since for small models the host pipeline, not the GPU, bounds the step."
- Per-kernel error, predicting a held-out GB200 from A100, H200-NVL and L40S: 12.1% (Tier A, against 22.0% for a roofline baseline) and 3.8% (Tier B, against 27.7% for what the authors call "a comparable baseline"). End-to-end p50 errors: TTFT 15.4% and 14.3%, TPOT 12.8% and 6.2%, throughput 3.0% and 2.7%.

### AIConfigurator - An Operator Database and a Fast Search

AIConfigurator (NVIDIA, Jan 2026) is built for speed of search rather than detailed scheduling ([AIConfigurator](https://arxiv.org/html/2601.06288v1)):

1. **Database.** Each inference step is split into GEMM, context and generation attention, communication (AllReduce, AllGather, AllToAll, P2P), MoE and embedding. Each is profiled offline on real GPUs per framework, about 30 GPU-hours per platform-framework pair for exhaustive profiling.
2. **Interpolation and fallback.** Unprofiled shapes are interpolated; unprofiled operators fall back to speed-of-light (roofline) bounds. MoE load imbalance is emulated with a power-law token distribution.
3. **Serving modes without full event simulation.** Static batching, aggregated (continuous batching modelled as a mixed phase and a generation-only phase, with an empirical TTFT correction), and disaggregated: prefill and decode workers are swept separately, KV transfer is covered by a TTFT correction factor of 1.8, and "xPyD" pools are rate-matched to maximize throughput per GPU.
4. **Output.** Launch configurations for TensorRT-LLM, vLLM or SGLang, integrated with NVIDIA Dynamo.

On H100 SXM, a full search took 0.52 to 0.84 s for 339 to 506 configurations, about 1.5 ms per configuration. Aggregated TPOT error was 7.8% MAPE overall; TTFT error was 16.9 to 22.1%. Disaggregated DeepSeek V3 on TensorRT-LLM had 25.49% throughput MAPE across all configurations, 13.19% in the 25 to 50 tokens/s/user range ([AIConfigurator](https://arxiv.org/html/2601.06288v1)). NVIDIA's docs call the output "a validated starting point" to benchmark, and say its default predictions assume no cached prefix ([Dynamo docs](https://docs.nvidia.com/dynamo/dev/additional-resources/ai-configurator-reference.md)).

A typical invocation:

```bash
aiconfigurator cli default \
  --model-path Qwen/Qwen3-32B-FP8 \
  --total-gpus 8 --system h200_sxm \
  --backend vllm --backend-version 0.12.0 \
  --isl 4000 --osl 500 \
  --ttft 600 --tpot 16.67
```

Read as: for Qwen3-32B in FP8 on 8 H200s with the vLLM 0.12.0 backend, for 4,000-token prompts and 500-token outputs, find the aggregated and disaggregated configurations that maximize throughput while keeping TTFT under 600 ms and TPOT under 16.67 ms (60 tokens per second per user).

### Hardware Templates - LLMCompass and GenZ

These tools describe hardware rather than measure it, so they can answer questions about chips that do not exist.

- **LLMCompass** describes a device as cores with vector units and systolic arrays, a global buffer and main memory, and simulates each operator tile by tile from memory to buffers to lanes, with a mapper searching tilings ([LLMCompass](https://arxiv.org/pdf/2312.03134)). Operator error averages 10.4% (matmul 9.0%); end-to-end inference error is 4.1% (prefill 0.69%, decode 7.5%) across A100 and TPUv3 nodes. GPT-3 175B on 4 A100s simulates in about 16 minutes. Its area and cost model found that a design with half GA100's compute keeps 95.3% of its performance with 42.1% less die area.
- **GenZ** uses an operator-level roofline with efficiency factors and ASTRA-sim's system layer for collectives, validated to 5.82% geomean error or better across SambaNova SN40L, MI300X and Gaudi2, and under 3% on NVIDIA prefill and decode ([GenZ](https://arxiv.org/html/2406.01698v3)). It is built for platform questions like how much memory a 10-trillion-parameter model with 2M-token context needs.

The cycle-level alternative one level down is [[GPU Architecture Simulators]]: far more detailed per kernel, and months too slow for a serving trace.

### Emulation - Run the Real Engine on a Fake Clock

Re-implemented schedulers drift. Revati's authors count over 2,800 vLLM commits in the first half of 2025 alone ([Revati](https://arxiv.org/html/2601.00397v1)). Emulators keep the engine and fake only the GPU:

```mermaid
sequenceDiagram
    participant E as vLLM / SGLang (unmodified)
    participant I as CUDA interception layer
    participant K as Timekeeper
    E->>I: cudaMalloc, kernel launches, NCCL calls
    I->>I: Virtual device, no kernels run
    I->>K: Predicted step duration
    K->>K: Advance virtual clock (all processes)
    K-->>E: Time has passed, step complete
```

- **Revati** (Georgia Tech, Jan 2026) intercepts CUDA API calls ([[CUDA API Interception and Virtual GPUs]]) to present virtual devices and fast-forwards a shared virtual clock by predicted kernel durations, with a Timekeeper keeping distributed processes causally ordered. It reports under 5% prediction error and runs 5 to 17× faster than real GPU execution for vLLM, 6 to 12× for SGLang ([Revati](https://arxiv.org/html/2601.00397v1)).
- **LLM-Emu** (Cambridge, 2026) is a vLLM plugin that replaces only the forward pass with latencies sampled from offline profiles; it runs in wall-clock time, behind a real HTTP endpoint. TPOT and inter-token latency stay within 4.8%, TTFT within 10.41% ([LLM-Emu](https://arxiv.org/pdf/2605.00616)).
- **Frontier** takes a middle road: a discrete-event simulator that reuses production engines' scheduler logic with only the I/O rewired ([Frontier](https://arxiv.org/html/2605.21312v2)).

The idea echoes [[Deterministic Simulation Testing]] in distributed systems: run the real code against a simulated clock and environment.

### Worked Example - A Decode Step on an H100

Llama 3.1 8B in BF16 on one H100 SXM (3.35 TB/s HBM3, about 989 dense BF16 TFLOPS), 64 requests each with 1,024 tokens of context.

| Quantity | Calculation | Value |
|---|---|---|
| Weights $W$ | 8.0B params × 2 bytes | ≈ 16.1 GB |
| KV bytes per token $b_{\text{kv}}$ | 2 (K and V) × 32 layers × 8 KV heads × 128 dims × 2 bytes | 131,072 B (128 KiB) |
| KV cache read | 64 × 1,024 × 131,072 B | ≈ 8.6 GB |
| Memory time | (16.1 + 8.6) GB ÷ 3.35 TB/s | ≈ 7.4 ms |
| Compute time | 2 × 8.0×10⁹ × 64 FLOPs ÷ 989×10¹² FLOP/s | ≈ 1.0 ms |
| Roofline step | max(7.4, 1.0) | ≈ 7.4 ms |
| If kernels reach ~80% of peak bandwidth ($\eta \approx 1.25$, assumed) | 7.4 × 1.25 | ≈ 9.2 ms |

In plain words: the step is memory-bound by a factor of seven, so TPOT is set by bytes, not FLOPs. The roofline says about 135 tokens per second per user (8,600 aggregate); a realistic efficiency drops that to about 109. Doubling the batch to 128 doubles compute but only adds 8.6 GB of KV reads, so aggregate throughput rises about 1.5× while TPOT rises about a third: the trade-off configuration search explores. What the formula leaves out is exactly what the profiled and learned predictors add: the efficiency factor (kernel choice, [[FlashAttention]] split-KV behaviour, partial waves), the launch floor, and host time that stops being hidden when the GPU step gets this short.

## ***Where It Is Now***
---
*As of November 2026, NVIDIA ships AIConfigurator as Dynamo's deployment planner, academic simulators have caught up with disaggregation and MoE, and the open problems are transfer to new GPUs and keeping pace with the engines. Every accuracy figure below is from its authors' own testbed, so the numbers are not directly comparable.*

| Tool (date) | Step-time source | Engine model | Reported accuracy |
|---|---|---|---|
| Vidur (MLSys 2024) | Profiled operators + random forest | Re-implemented schedulers | <9% latency; P95 ≤3.33% static ([paper](https://arxiv.org/html/2405.05465v1)) |
| LLMCompass (ISCA 2024) | Hardware template + mapper | Single inference, no serving scheduler | 4.1% end to end ([paper](https://arxiv.org/pdf/2312.03134)) |
| APEX (2024) | Profiled operators | Iteration-level batching module | 10.7% average on predicted speedups ([paper](https://arxiv.org/html/2411.17651v2)) |
| AIConfigurator (Jan 2026) | Operator database + interpolation, roofline fallback | Phase formulas with correction factors | TPOT 7.8%, TTFT 16.9 to 22.1% (H100) ([paper](https://arxiv.org/html/2601.06288v1)) |
| Revati (Jan 2026) | Predicted kernel durations | Real vLLM / SGLang | <5% ([paper](https://arxiv.org/html/2601.00397v1)) |
| LLMServingSim 2.0 (Feb 2026) | Operator profiler + modified ASTRA-sim | Re-implemented, multi-instance | 0.95% average across metrics; throughput time series 3.29% on H100 ([paper](https://arxiv.org/html/2602.23036)) |
| Frontier (May 2026) | Linear regression or random forest per operator class; ASTRA-Sim or HTSim for network | Reused production scheduler logic | Throughput <4% on 16 H800s; co-location within 9.37%, PDD within 10.99% ([paper](https://arxiv.org/html/2605.21312v2)) |
| Charon (May 2026) | Profiling, random forest, roofline, fused | Graph passes for parallelism | <5.35% end to end ([paper](https://arxiv.org/pdf/2605.17164)) |
| Dooly (2026) | Deduplicated profiling backend for Vidur-style simulators | vLLM, SGLang | TTFT <5%, TPOT <8% on A100 ([paper](https://arxiv.org/html/2605.07985v2)) |
| KernelSight-LM (Jul 2026) | Roofline × learned η, launch floor | Vidur + re-implemented vLLM v1 scheduler | TPOT 6.2 to 12.8%, TTFT 14.3 to 15.4% p50 ([paper](https://arxiv.org/html/2606.28565v2)) |

- **In production.** NVIDIA's March 2026 post presents AIConfigurator as the way to size Dynamo deployments, with silicon-validated data for H100, H200 and B200, TensorRT-LLM and SGLang, and vLLM on select platforms. Its example: Qwen3-32B in NVFP4 on 64 B200s under a 1,000 ms TTFT and 15 ms TPOT target reached 550 tokens/s/GPU disaggregated, 38% over the best aggregated configuration ([NVIDIA blog](https://developer.nvidia.com/blog/removing-the-guesswork-from-disaggregated-serving)).
- **Serving shapes caught up.** Frontier and LLMServingSim 2.0 model prefill-decode disaggregation with KV transfer, MoE expert routing and prefix caching; Frontier adds attention-FFN disaggregation, CUDA Graph padding and multi-token-prediction speculative decoding.
- **Profiling cost is now a research topic.** Profiling four similar-sized models in Vidur takes 27.7 wall-clock hours on an A100; Dooly removes 56.4% of profiling GPU-hours across 12 models by noticing that many models share operator shapes ([Dooly](https://arxiv.org/html/2605.07985v2)). LLMServingSim 2.0 profiles one Llama 3.1 70B decode block in about 2.1 hours on H100 ([LLMServingSim 2.0](https://arxiv.org/html/2602.23036)).
- **Hardware coverage lags.** AIConfigurator's own paper evaluated on H100 and H200; most academic validation is on A100, H100, H800 and A6000. KernelSight-LM is the clearest public attempt to predict Blackwell (GB200) without profiling it.

## ***Trade-offs & Open Problems***
---
*Simulators predict throughput and decode speed well and TTFT less well, because TTFT is where queueing, scheduler details and host overhead pile up. Their other limits are the cost of profiling, drift from fast-moving engines, and new hardware.*

### What TTFT and TPOT Predictions Miss

**TTFT is the weak metric everywhere.** Every paper that reports both finds TTFT error higher than TPOT error: AIConfigurator (TTFT 16.9 to 22.1% vs TPOT 7.8%), KernelSight-LM (14.3 to 15.4% vs 6.2 to 12.8%), LLM-Emu (10.41% vs 4.8%). LLM-Emu's authors attribute theirs to admission timing, queue state and startup effects ([LLM-Emu](https://arxiv.org/pdf/2605.00616)).

**Queueing amplifies step-time error.** TTFT includes waiting time, and waiting time grows sharply with utilization. As an illustration with the simplest queue (M/M/1, see [[Queueing Theory for Systems]]), mean waiting time scales as $\rho/(1-\rho)$. At $\rho = 0.85$ that factor is 5.67. If the simulator underestimates step time by 5%, the real utilization is $0.85 \times 1.05 \approx 0.89$, where the factor is 8.30: a 5% step-time error becomes about a 46% waiting-time error. That is the mechanism behind Vidur's error rising to 12.65% at 95% of capacity ([Vidur](https://arxiv.org/html/2405.05465v1)).

The specific blind spots, with the evidence for each:

| What is missed | Effect | Evidence |
|---|---|---|
| **Host (CPU) overhead** | Small models and short steps are bound by the scheduler and launch path, not the GPU | Vidur's higher 7B error; KernelSight-LM's overlap model ([Vidur](https://arxiv.org/html/2405.05465v1), [KernelSight-LM](https://arxiv.org/html/2606.28565v2)); Frontier calls its own CPU-overhead prediction not yet robust ([Frontier](https://arxiv.org/html/2605.21312v2)) |
| **Scheduler drift** | A re-implemented scheduler forms different batches than the current engine | 2,800+ vLLM commits in H1 2025 ([Revati](https://arxiv.org/html/2601.00397v1)) |
| **Operator proxies** | Pricing attention or MoE by token count ignores context lengths and expert routing | Token-count proxies (Vidur's predictor) gave 32.6% error on FlashAttention and 21.0% on MoE grouped GEMM; Vidur's attention error was 55.4% p50 and 376.1% p95 in Frontier's tests, vs 3.5% and 14.2% for Frontier ([Frontier](https://arxiv.org/html/2605.21312v2)) |
| **KV-cache budget** | "Total memory minus weights" ignores activations and runtime buffers, so batch sizes are too big | Overestimates KV budget by up to 27.2% and throughput by up to 32.4% ([Frontier](https://arxiv.org/html/2605.21312v2)) |
| **CUDA Graph padding** | Graphs are captured for fixed batch sizes, so real batches are padded up; ignoring it models eager execution | Frontier matches graph decode speedup within 1.7% once modelled ([Frontier](https://arxiv.org/html/2605.21312v2)); see [[CUDA Graphs]] |
| **Speculative decoding** | Acceptance rates vary per request and batch | An analytical multi-token-prediction model was off by 27.2 to 66.6% and got the trend wrong on 4 of 5 low-acceptance batches ([Frontier](https://arxiv.org/html/2605.21312v2)) |
| **Prefix caching** | Cache hits remove prefill work, cutting TTFT | AIConfigurator's defaults assume no cached prefix ([Dynamo docs](https://docs.nvidia.com/dynamo/dev/additional-resources/ai-configurator-reference.md)) |
| **Disaggregated KV transfer** | Transfer time and contention add to TTFT | AIConfigurator uses a fixed 1.8× TTFT correction; Frontier reports AIConfigurator reaching 200.0% end-to-end makespan error on decode-heavy workloads ([AIConfigurator](https://arxiv.org/html/2601.06288v1), [Frontier](https://arxiv.org/html/2605.21312v2)) |
| **MoE load imbalance** | Hot experts make one GPU the straggler each layer | Emulated by a power-law distribution in AIConfigurator; real routing depends on the data ([[Expert Parallelism and MoE Serving]]) |

Note that the large errors attributed to other tools in the table come from a competitor's paper, on that competitor's testbed and engine version.

### Other Limits

- **Profiling is the hidden cost.** Profile-based predictors need hours of GPU time per model, backend and GPU (27.7 hours for four models in Vidur, about 30 GPU-hours per platform-framework pair in AIConfigurator), and must be redone when the backend's kernels change.
- **Transfer to unreleased GPUs.** Datasheet-only prediction (KernelSight-LM Tier A) has about three times the per-kernel error of one microbenchmark sweep on the target, and TTFT error barely improves between tiers. Architects need exactly the datasheet case.
- **Fidelity versus engine coupling.** Emulators get the scheduler exactly right but are tied to one engine's internals and APIs; Revati intercepts CUDA, LLM-Emu patches vLLM 0.18.1. Discrete-event simulators are portable but drift.
- **Things few tools model:** power and thermal throttling (LLMServingSim 2.0 models power, with 1.34% energy error on an A6000; see [[GPU Power, Thermals and Power Smoothing]]), network contention beyond a single collective, failures and restarts ([[GPU Fault Tolerance in Production]]), tokenization and HTTP overhead ([[GPU Tokenization for LLMs]]), and fairness across tenants ([[Fair LLM Serving]]).
- **Validation scale.** Most papers validate on one or two 8-GPU nodes and then simulate hundreds or thousands of GPUs. The large-scale predictions are extrapolations.
- **Low-precision formats.** FP8 and FP4 kernels ([[Low-Precision Formats - FP8, FP4 and MX]]) change both FLOP rates and bytes, so each new format needs new profiles or efficiency fits.

## ***Resources***
---
*Start with Vidur for the two-layer design, AIConfigurator for how a vendor does configuration search, and Frontier for an inventory of what simulators get wrong. KernelSight-LM is the best current treatment of predicting a GPU you cannot profile.*

**Serving simulators**
- [Vidur: A Large-Scale Simulation Framework for LLM Inference](https://arxiv.org/html/2405.05465v1): Agrawal et al. (Georgia Tech, Microsoft Research India), MLSys 2024; [Microsoft Research page](https://www.microsoft.com/en-us/research/publication/vidur-a-large-scale-simulation-framework-for-llm-inference/).
- [LLMServingSim](https://arxiv.org/abs/2408.05499): Cho et al. (KAIST), IISWC 2024.
- [LLMServingSim 2.0](https://arxiv.org/html/2602.23036): Cho, Choi, Heo, Park (KAIST), 2026.
- [APEX](https://arxiv.org/html/2411.17651v2): Lin, Kwon, Pineda, Nina Paravecino (USC, UC Berkeley, UCLA, Microsoft).
- [Frontier: Towards Comprehensive and Accurate LLM Inference Simulation](https://arxiv.org/html/2605.21312v2): Feng et al. (CUHK, Anuttacon, StepFun), 2026.
- [Charon](https://arxiv.org/pdf/2605.17164): ByteDance Seed and UT Austin, May 2026. Training and inference in one simulator.

**Step-time models and profiling**
- [KernelSight-LM: A Kernel-Level LLM Inference Simulator](https://arxiv.org/html/2606.28565v2): Yao et al. (AWS, Boston University), Jul 2026.
- [Dooly](https://arxiv.org/html/2605.07985v2): Kim et al. (UT Austin), 2026. Redundancy-aware profiling.

**Hardware design**
- [LLMCompass](https://arxiv.org/pdf/2312.03134): Zhang, Ning, Prabhakar, Wentzlaff (Princeton), ISCA 2024.
- [GenZ: Demystifying AI Platform Design for Distributed Inference](https://arxiv.org/html/2406.01698v3): Bambhaniya et al. (Georgia Tech, Meta, Intel, Google).

**Emulation**
- [Revati: Transparent GPU-Free Time-Warp Emulation for LLM Serving](https://arxiv.org/html/2601.00397v1): Agrawal et al. (Georgia Tech), Jan 2026.
- [LLM-Emu](https://arxiv.org/pdf/2605.00616): Da and Kalyvianaki (Cambridge), 2026.

**Vendor tooling**
- [AIConfigurator](https://arxiv.org/html/2601.06288v1): Xu et al. (NVIDIA), Jan 2026.
- [Removing the Guesswork from Disaggregated Serving](https://developer.nvidia.com/blog/removing-the-guesswork-from-disaggregated-serving): NVIDIA Technical Blog, Mar 2026.
- [AIConfigurator reference in the Dynamo docs](https://docs.nvidia.com/dynamo/dev/additional-resources/ai-configurator-reference.md).

## ***Related Notes***
---
*These simulators sit on top of kernel-level performance models and underneath serving decisions; the notes below cover both sides.*

- [[Analytical GPU Performance Models]] — Kernel-level formulas that step-time predictors build on.
- [[GPU Architecture Simulators]] — Cycle-level simulation, the detailed and slow end of the spectrum.
- [[Roofline Model and Arithmetic Intensity]] — The bound that roofline-times-efficiency predictors scale.
- [[LLM Serving]] — Continuous batching, paged KV cache and the engines being simulated.
- [[Prefill-Decode Disaggregation]] — The serving shape that broke the single-replica model.
- [[KV Cache]] — The memory budget that limits batch size.
- [[Speculative Decoding]] — Variable acceptance that simple models mispredict.
- [[Expert Parallelism and MoE Serving]] — Expert routing and load imbalance in serving.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — The MoE kernels whose cost predictors must price.
- [[FlashAttention]] — Attention kernels whose cost depends on context lengths, not just token counts.
- [[CUDA Graphs]] — Graph capture and batch padding in decode.
- [[GEMM Autotuning and Kernel Selection]] — Why GEMM time jumps with shape.
- [[Multi-GPU Communication - NVLink and NCCL]] — The collectives every TP and EP configuration pays for.
- [[Compute-Communication Overlap for Tensor Parallelism]] — Overlap that changes how collective time adds to step time.
- [[GPU Microbenchmarking]] — Where measured peaks and efficiency grids come from.
- [[Benchmarking GPU Kernels Correctly]] — How to profile operators so the tables are trustworthy.
- [[Profiling with Nsight Compute and Nsight Systems]] — Measuring host overhead and step timelines.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Formats that change FLOP rates and bytes.
- [[Blackwell Architecture]] — The generation KernelSight-LM predicts from datasheets.
- [[Queueing Theory for Systems]] — Why TTFT error explodes near capacity.
- [[Deterministic Simulation Testing]] — Real code on a simulated clock, in distributed systems.
- [[Fair LLM Serving]] — Multi-tenant scheduling these simulators rarely model.
- [[GPU Cluster Infrastructure]] — The clusters whose sizing these tools inform.
- [[LLM Serving Frontend Overheads on the Host]] — The host stages (tokenization, scheduling, detokenization) that make TTFT hard to simulate.
- [[CUDA API Interception and Virtual GPUs]] — How emulators like Revati, Maya and Phantora fake devices, memory and time.
- [[Speculative Decoding Kernels and Verification]] — Why per-request acceptance makes step shapes and times hard to predict.
- [[Multi-Token Decode Attention Kernels]] — Why verify-step attention cost is flat for GQA but grows with MTP depth for MLA.
