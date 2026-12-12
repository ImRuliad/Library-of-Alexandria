---
tags:
  - gpu-programming
  - libraries
  - llm-serving
  - cpu-overhead
  - tokenization
  - scheduling
  - vllm
  - sglang
  - dynamo
status: complete
sources:
  - https://vllm.ai/blog/2024-09-05-perf-update
  - https://vllm.ai/blog/2025-01-27-v1-alpha-release
  - https://vllm.ai/blog/2025-09-05-anatomy-of-vllm
  - https://vllm.ai/blog/2025-10-09-blackwell-inferencemax
  - https://vllm.ai/blog/mrv2
  - https://docs.vllm.ai/en/latest/design/arch_overview/
  - https://docs.vllm.ai/en/latest/design/prefix_caching/
  - https://docs.vllm.ai/en/latest/api/vllm/config/scheduler/
  - https://www.lmsys.org/blog/2024-12-04-sglang-v0-4
  - https://docs.sglang.io/docs/advanced_features/server_arguments
  - https://nvidia.github.io/TensorRT-LLM/1.2.1/torch/features/overlap_scheduler.html
  - https://docs.rs/crate/dynamo-llm/1.0.0/source/README.md
  - https://docs.rs/crate/dynamo-llm/1.0.2/source/src/tokenizers.rs
  - https://docs.nvidia.com/dynamo/latest/components/frontend
  - https://docs.nvidia.com/dynamo/components/frontend/tokenizer
  - https://docs.nvidia.com/dynamo/v1.1.0/user-guides/chat-processors
  - https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization
  - https://arxiv.org/pdf/2610.13325
  - https://arxiv.org/html/2603.22774v3
  - https://arxiv.org/html/2604.07609v1
  - https://icml.cc/virtual/2026/poster/61774
  - https://proceedings.mlr.press/v306/choi26b.html
  - https://inference.net/blog/vllm-tokenization-120x-faster-with-elixir/
  - https://andyluo7.github.io/llm/amd/mi300x/vllm/lmcache/performance/2026/05/14/cpu-gpu-codesign-agentic-inference-mi300x/
  - https://deepsystems.substack.com/p/the-preprocessing-barrier-in-llms
created: 2026-12-09
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Request Path|The Request Path]]
    - [[#Per Request, Per Step, Per Token|Per Request, Per Step, Per Token]]
    - [[#Why Python Makes It Worse|Why Python Makes It Worse]]
    - [[#A Model of GPU Idle Time|A Model of GPU Idle Time]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Splitting the Frontend From the Engine|Splitting the Frontend From the Engine]]
    - [[#Scheduling One Step Ahead|Scheduling One Step Ahead]]
    - [[#Moving Bookkeeping Onto the GPU|Moving Bookkeeping Onto the GPU]]
    - [[#Native Frontends|Native Frontends]]
    - [[#Prefix-Cache Hashing|Prefix-Cache Hashing]]
    - [[#Detokenization and Streaming|Detokenization and Streaming]]
    - [[#Giving the Host Enough CPU|Giving the Host Enough CPU]]
    - [[#Taking the CPU Out Entirely|Taking the CPU Out Entirely]]
    - [[#Worked Example: Where the Milliseconds Go|Worked Example: Where the Milliseconds Go]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An LLM server is a GPU program wrapped in a lot of CPU code: HTTP and JSON, chat templates, tokenization, cache-key hashing, a scheduler that runs every step, detokenization and streaming. As GPUs got faster, that host code became a large share of latency, and the fixes are to split it into processes, overlap it with the GPU, rewrite it natively, give it enough cores, or remove it.*

- **It used to be most of the time.** Profiling vLLM v0.5.3 serving Llama 3 8B on one H100, the vLLM team found the HTTP API server took 33% of execution time, scheduling and input preparation 29%, and GPU execution only 38% ([vLLM v0.6.0 post, Sep 2024](https://vllm.ai/blog/2024-09-05-perf-update)).
- **Five families of fixes.** (1) Run the HTTP/tokenizer frontend in a separate process from the engine loop (vLLM v0.6, V1). (2) Prepare step $N+1$ on the CPU while the GPU runs step $N$: SGLang's zero-overhead scheduler, TensorRT-LLM's overlap scheduler, vLLM's async scheduling. (3) Move per-step bookkeeping into GPU kernels (vLLM Model Runner V2: 16K to 25K output tokens/s for Qwen3-0.6B on one GB200). (4) Rewrite the frontend natively: NVIDIA Dynamo's OpenAI frontend is Rust. (5) Remove the CPU from the loop: Blink runs the frontend on a SmartNIC and the scheduler in persistent GPU kernels.
- **Prefix caching moved the bottleneck to tokenization.** On a cache hit, prefill nearly vanishes and host work is what's left: tokenization alone is 67% of median TTFT for a 130K-token Llama 3.1 8B prompt in vLLM 0.27 on an H100 NVL ([GraphTok](https://arxiv.org/pdf/2610.13325)). The GPU side of that fight is [[GPU Tokenization for LLMs]].
- **Cores matter more than people provision.** Georgia Tech found that going from (#GPUs + 1) CPU cores to a CPU-rich setup cut long-prompt TTFT 1.47 to 7.11× in vLLM, and recommends at least 4 to 8 cores per GPU ([Chung et al., 2026](https://arxiv.org/html/2603.22774v3)). PinTok pins tokenizer cores and memory and reports up to 95% lower average tokenization latency ([ICML 2026](https://icml.cc/virtual/2026/poster/61774)).
- **It depends on the workload.** At concurrency 1, host work was 0.4 to 0.6% of end-to-end time in one MI300X agent study; at concurrency 32 and 100K-token contexts it was 14.9%, almost all scheduling and queue wait ([Luo, May 2026](https://andyluo7.github.io/llm/amd/mi300x/vllm/lmcache/performance/2026/05/14/cpu-gpu-codesign-agentic-inference-mi300x/)). Measure before rewriting.

## ***The Problem***
---
*The GPU can only run what the CPU has prepared. When host work per step or per request is comparable to the GPU's own time, the GPU waits, and faster GPUs make the ratio worse every generation.*

A decode step for a small model is short. The vLLM team uses the example of Llama 8B on an H100, where GPU execution of a step "can be as short as ~5 ms" ([vLLM V1 post, Jan 2025](https://vllm.ai/blog/2025-01-27-v1-alpha-release)). Python bookkeeping for a batch of a few hundred requests (picking who runs, allocating cache blocks, building input tensors, reading back sampled tokens, checking stop conditions) costs the same order of milliseconds. If that work runs *between* GPU steps, the GPU sits idle for it every step, which shows up directly in time per output token (TPOT) and throughput.

Per-request work hits a different metric. Parsing a large JSON body, rendering a chat template and tokenizing a 100K-token prompt all happen before the first GPU kernel, so they add straight to time to first token (TTFT). That used to hide behind prefill. With [[KV Cache|prefix caching]], an agent that resends a 100K-token context with a few hundred new tokens gets prefill almost for free, and the host work becomes the latency.

Three things make it worse:

| Pressure | What happens | Measured example |
|---|---|---|
| Faster GPUs, same CPUs | GPU time per step falls; Python time does not | vLLM V1 calls the CPU overhead "increasingly pronounced" on H100-class GPUs ([vLLM V1](https://vllm.ai/blog/2025-01-27-v1-alpha-release)) |
| Long, cached agent prompts | Re-tokenizing the whole context each turn dominates TTFT | Tokenization "up to roughly 80% of TTFT" in long-sequence, large-batch settings ([Chung et al.](https://arxiv.org/html/2603.22774v3)) |
| Shared or thin CPUs | Other processes or too few cores delay the scheduler and every collective | vLLM v0.13, Llama 3 8B on H100: P99 TTFT went from 150 ms isolated to 6,366 and 20,959 ms under two levels of CPU interference ([Blink, Table 1](https://arxiv.org/html/2604.07609v1)) |

## ***Foundations***
---
*A request passes through a fixed set of host stages, and each stage runs at one of three rates: once per request, once per engine step, or once per generated token. Knowing which rate a stage runs at tells you which latency metric it hurts.*

### The Request Path

```mermaid
flowchart TD
    A["Client: HTTP POST /v1/chat/completions"] --> B["Parse HTTP + JSON body"]
    B --> C["Render chat template<br/>(Jinja: roles, tools, system prompt)"]
    C --> D["Tokenize<br/>(regex split + BPE)"]
    D --> E["Multimodal preprocessing<br/>(decode and resize images)"]
    E --> F["Hash token blocks<br/>(prefix cache lookup, KV-aware routing)"]
    F --> G["Engine queue"]
    G --> H["Every step: schedule batch,<br/>allocate KV blocks, build inputs"]
    H --> I["GPU: forward pass + sampling<br/>(CUDA graph replay)"]
    I --> J["Read back token IDs,<br/>check stop conditions"]
    J --> H
    J --> K["Detokenize incrementally,<br/>match stop strings"]
    K --> L["Serialize JSON chunk,<br/>stream as SSE"]
```

Everything except box I runs on the host. In vLLM V1 the boxes split across processes: an API server process does HTTP, input processing (tokenization, multimodal loading) and output streaming, and an engine core process runs the scheduler and drives the GPU workers ([vLLM architecture overview](https://docs.vllm.ai/en/latest/design/arch_overview/)). The engine core runs three threads: one decodes requests off a socket, the main thread loops on `step()`, and one sends outputs back ([Inside vLLM, Sep 2025](https://vllm.ai/blog/2025-09-05-anatomy-of-vllm)).

### Per Request, Per Step, Per Token

| Stage | Runs | Scales with | Hurts | A measured cost |
|---|---|---|---|---|
| HTTP + JSON parse | Per request | Body size (multi-MB for 1M-token agent contexts) | TTFT, frontend req/s | Sending token IDs instead of raw chat raised SGLang from 31 to 1,031 req/s and vLLM from 43 to 505 req/s at ~37K-token prompts ([inference.net, Nov 2026](https://inference.net/blog/vllm-tokenization-120x-faster-with-elixir/)) |
| Chat template (Jinja) | Per request | Number of turns and tools | TTFT | 0.08 ms for a ~1K-token request; 0.37 ms for a 100-turn ~100K-token conversation (Apple M3 Pro, Llama 3.1 8B template) ([Pratik, Feb 2026](https://deepsystems.substack.com/p/the-preprocessing-barrier-in-llms)) |
| Tokenization | Per request | Prompt length | TTFT | 100K tokens: 149 to 165 ms with HuggingFace on Grace, 6 to 13 ms with `fastokens` ([Crusoe](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)) |
| Block hashing | Per request | Prompt length / block size | TTFT | SHA-256 cache keys: 0.62 ms at 100K tokens in vLLM 0.19 ([Luo](https://andyluo7.github.io/llm/amd/mi300x/vllm/lmcache/performance/2026/05/14/cpu-gpu-codesign-agentic-inference-mi300x/)) |
| Scheduling + input prep | Per step | Batch size, requests in flight | TPOT, throughput | 29% of execution time in vLLM v0.5.3 ([vLLM](https://vllm.ai/blog/2024-09-05-perf-update)) |
| Readback + stop checks | Per step | Batch size | TPOT | Overlapped by every major engine since 2024 (see below) |
| Detokenization | Per token, per request | Tokens generated | Stream smoothness, CPU load | 0.27 ms for 128 output tokens ([Luo](https://andyluo7.github.io/llm/amd/mi300x/vllm/lmcache/performance/2026/05/14/cpu-gpu-codesign-agentic-inference-mi300x/)); a 16 to 56 ms one-time spike on the first step for 32K to 128K prompts in vLLM 0.27 ([GraphTok](https://arxiv.org/pdf/2610.13325)) |
| SSE streaming | Per chunk | Tokens / stream interval | CPU load at high concurrency | 1.9 µs per chunk to parse ([Luo](https://andyluo7.github.io/llm/amd/mi300x/vllm/lmcache/performance/2026/05/14/cpu-gpu-codesign-agentic-inference-mi300x/)) |

The rule of thumb: **per-step costs set a floor under TPOT** for every request in the batch, and **per-request costs add to TTFT** for that request and, if they share a thread with the scheduler, to everyone else's TPOT too. That second effect is why the first fix was always to move per-request work out of the engine loop.

### Why Python Makes It Worse

vLLM, SGLang and the TensorRT-LLM PyTorch backend are orchestrated in Python. Two properties bite:

- **The GIL.** One Python process runs one thread of Python at a time. vLLM's frontend runs each request as an asyncio task, which the vLLM team describes as concurrent, not parallel ([Inside vLLM](https://vllm.ai/blog/2025-09-05-anatomy-of-vllm)). Rendering Jinja templates from 32 threads ran at 0.84× the single-thread speed in one benchmark, which the author attributes to the GIL; tokenization, which releases the GIL inside Rust, sped up 5.72× ([Pratik](https://deepsystems.substack.com/p/the-preprocessing-barrier-in-llms)). The [[Free-Threaded CPython]] build is the long-term fix; processes are the short-term one.
- **Object churn.** Creating Python objects per request per step is slow. vLLM v0.6.0's object cache alone gave 24% more end-to-end throughput, and V1 replaced Python list manipulation with NumPy updates on a persistent batch ([vLLM v0.6.0](https://vllm.ai/blog/2024-09-05-perf-update); [vLLM V1](https://vllm.ai/blog/2025-01-27-v1-alpha-release)).

### A Model of GPU Idle Time

Let $t_g$ be the GPU time of one engine step and $t_c$ the CPU time the engine loop spends per step (scheduling, input preparation, output handling). If the loop is serial (CPU, then GPU, then CPU):

$$
t_{\text{step}} = t_c + t_g, \qquad U_{\text{GPU}} = \frac{t_g}{t_c + t_g}
$$

If the CPU prepares step $N+1$ while the GPU runs step $N$:

$$
t_{\text{step}} = \max(t_c,\ t_g), \qquad U_{\text{GPU}} = \frac{t_g}{\max(t_c,\ t_g)}
$$

*In plain English: without overlap the GPU waits for all of the CPU's work every step; with overlap it waits only for the part of the CPU's work that is longer than its own. Overlap can at best double throughput (when $t_c = t_g$), and it does nothing once the CPU is the slower side.*

Worked example with the vLLM 2024 profile, treating it as one step: GPU 38%, scheduling 29%, API server 33%. Moving the API server to its own process removes its 33 points from the loop, so the step becomes $0.38 + 0.29 = 0.67$ of the old time, a $1/0.67 \approx 1.49\times$ throughput gain if the frontend keeps up. Overlapping scheduling then gives $\max(0.38, 0.29) = 0.38$, another $0.67/0.38 \approx 1.76\times$. The two together bound the gain near $1/0.38 \approx 2.6\times$; vLLM reported 2.7× more throughput for this setup after v0.6.0, which also used multi-step scheduling and other changes, so the model is a sanity check, not a decomposition ([vLLM v0.6.0](https://vllm.ai/blog/2024-09-05-perf-update)).

## ***How We Got Here***
---
*Early serving engines were single Python processes that did everything between GPU steps. From late 2024, each engine pulled the frontend into separate processes and overlapped scheduling with the GPU; 2026 brought native frontends, GPU-side bookkeeping and the first CPU-free design.*

```mermaid
timeline
    title Host overhead in LLM serving
    2024 Sep : vLLM v0.6.0 profiles 62% non-GPU time, splits API server, multi-step and async output processing
    2024 Dec : SGLang v0.4 zero-overhead batch scheduler (one batch ahead)
    2025 Jan : vLLM V1 alpha, isolated EngineCore loop, persistent batch, cheap prefix caching
    2025 : NVIDIA Dynamo with a Rust OpenAI frontend; TensorRT-LLM overlap scheduler
    2025 Oct : vLLM async scheduling gives full overlap on Blackwell
    2026 H1 : vLLM Model Runner V2, fastokens for Dynamo, CPU-induced slowdown study, Blink CPU-free serving
    2026 H2 : PinTok at ICML, TokTier and GraphTok tokenizers, native chat preprocessing (ChatTokenizer)
```

- **Sep 2024, vLLM v0.6.0.** The profile above led to six changes: API server and engine in separate processes talking over ZeroMQ, multi-step scheduling (28% more throughput for Llama 70B on 4×H100), asynchronous output processing (8.7% better TPOT), an object cache (24% more throughput), non-blocking CPU-to-GPU copies and a fast path for simple sampling. Together: 2.7× throughput and 5× faster TPOT for Llama 3 8B on one H100 ([vLLM](https://vllm.ai/blog/2024-09-05-perf-update)).
- **Dec 2024, SGLang v0.4.** "The scheduler runs one batch ahead and prepares all the metadata required for the next batch", using future tokens plus CUDA events to resolve dependencies. An Nsight profile of five decode batches showed "no single idle time on the GPU" with the Triton attention backend. Gains: 1.1× over v0.3, largest on small models and large tensor-parallel sizes ([LMSYS](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4)).
- **Jan 2025, vLLM V1.** An isolated `EngineCore` loop "that focuses exclusively on the scheduler and model executor", with tokenization, multimodal processing, detokenization and streaming outside it; a persistent batch that applies only diffs each step; prefix caching cheap enough to turn on by default (under 1% throughput loss at a 0% hit rate); up to 1.7× V0 throughput ([vLLM V1](https://vllm.ai/blog/2025-01-27-v1-alpha-release)).
- **2025, Dynamo and TensorRT-LLM.** NVIDIA's Dynamo is "Built in Rust for performance and Python for extensibility", with a "High performance OpenAI compatible http api server written in Rust" that does "prompt templating, tokenization, and routing" ([dynamo-llm README](https://docs.rs/crate/dynamo-llm/1.0.0/source/README.md)). TensorRT-LLM's PyTorch backend added an overlap scheduler, on by default ([TensorRT-LLM docs](https://nvidia.github.io/TensorRT-LLM/1.2.1/torch/features/overlap_scheduler.html)).
- **Oct 2025, async scheduling.** vLLM's `--async-scheduling` "now enables full overlap between model execution and host overheads", part of its Blackwell InferenceMAX work ([vLLM](https://vllm.ai/blog/2025-10-09-blackwell-inferencemax)).
- **2026.** vLLM's Model Runner V2 moved input preparation to the GPU (Mar). Crusoe and NVIDIA shipped `fastokens` in Dynamo (Mar). Georgia Tech quantified CPU starvation in multi-GPU vLLM (Mar, revised Aug). KTH's Blink removed the host CPU from steady-state serving (Apr). PinTok (ICML, Jul), TokTier (Jul) and GraphTok (Oct) attacked tokenization, and inference.net moved chat preprocessing to native code (Nov).

## ***How It Works***
---
*Each fix removes host work from the GPU's critical path in a different way: by parallelism across processes, by pipelining across steps, by moving the work to the GPU, by making it cheaper, by isolating it, or by deleting the CPU from the path.*

### Splitting the Frontend From the Engine

The engine loop must never wait on a request's HTTP parsing or tokenization. vLLM's process layout for $N$ GPUs, data-parallel size $DP$ and $A$ API servers is

$$
\text{processes} = A + DP + N \ (+1 \text{ DP coordinator if } DP > 1)
$$

*In plain English: one process per API server, one engine core per data-parallel replica, one worker per GPU.* `vllm serve -tp=2 -dp=4` on 8 GPUs runs 4 API servers, 4 engine cores, 8 workers and 1 coordinator, 17 processes. With data parallelism the API server count scales to the DP size by default, and `--api-server-count` sets it by hand; each API server connects to every engine core over ZeroMQ ([vLLM architecture overview](https://docs.vllm.ai/en/latest/design/arch_overview/)).

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API server process(es)
    participant E as EngineCore process
    participant W as GPU worker(s)
    C->>A: HTTP request
    A->>A: template + tokenize + hash
    A->>E: EngineCoreRequest (ZeroMQ)
    loop every step
        E->>E: schedule, allocate blocks
        E->>W: scheduler output (diffs only)
        W->>W: build inputs, replay CUDA graph, sample
        W-->>E: sampled token IDs
    end
    E-->>A: EngineCoreOutputs (ZeroMQ)
    A->>A: detokenize, stop strings
    A-->>C: SSE chunks
```

SGLang uses the same split with a TokenizerManager and a DetokenizerManager around its scheduler, and lets you run several of each with `--tokenizer-worker-num` and `--detokenizer-worker-num` ([SGLang server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments)). The cost of the split is IPC: requests and outputs are serialized and copied between processes, and in tensor-parallel setups the engine broadcasts each step's work to all workers. Georgia Tech found that broadcast to be the fragile point under CPU pressure (see [[#Giving the Host Enough CPU|below]]).

### Scheduling One Step Ahead

The scheduler for step $N+1$ needs to know which requests are still running, and a request stops when step $N$ samples an end token. A serial loop therefore waits for step $N$'s output. The overlap trick is to schedule step $N+1$ *assuming* every running request continues, with a placeholder for the token it has not sampled yet, and fix up afterwards. SGLang calls the placeholders future tokens ([LMSYS](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4)); TensorRT-LLM "launches GPU computation for step n+1 without waiting for CPU tasks" of step $n$ ([TensorRT-LLM](https://nvidia.github.io/TensorRT-LLM/1.2.1/torch/features/overlap_scheduler.html)).

A sketch of the loop in PyTorch-style Python (illustrative, not any engine's code):

```python
prev_ids, prev_ready = None, None
while True:
    batch = scheduler.schedule()              # plan step N+1; step N's tokens are placeholders
    inputs = prepare_inputs(batch)            # metadata only; token IDs resolved on the GPU
    out = model.execute(inputs)               # enqueue forward + sampling, returns at once
    with torch.cuda.stream(copy_stream):
        copy_stream.wait_stream(torch.cuda.current_stream())
        ids = out.sampled.to("cpu", non_blocking=True)   # pinned host buffer
        ready = torch.cuda.Event(); ready.record()
    if prev_ids is not None:
        prev_ready.synchronize()              # wait for step N's IDs only
        process_outputs(prev_ids)             # stop checks, free blocks, send to detokenizer
    prev_ids, prev_ready = ids, ready
```

Line by line:

- `scheduler.schedule()` runs while the GPU is still busy with the previous step, so its cost hides behind GPU time.
- `prepare_inputs` cannot write step $N$'s sampled token IDs into the input buffer because they don't exist yet. It writes *where* to find them; a tiny GPU gather copies the real IDs from step $N$'s device output into step $N+1$'s input, so no host round trip is needed.
- `model.execute` only enqueues work (usually a [[CUDA Graphs|CUDA graph]] replay) on the compute stream and returns.
- The copy of sampled IDs to the host runs on a side stream into pinned memory, with an event marking completion ([[Streams, Events and Async Execution]]).
- `prev_ready.synchronize()` waits for the *previous* step's tokens. By then the GPU is already running the current step, so the CPU's output processing overlaps it.
- The price is visible in the last line of the loop: a request that sampled its end token at step $N$ was already scheduled into step $N+1$. TensorRT-LLM documents that overlap "introduces one extra decoding step"; the extra token is computed and discarded.

Anything that needs the sampled token *on the CPU* before the next step breaks the overlap: grammar masks for structured output computed on the host, speculative decoding acceptance decided on the host, or logits processors written in Python. Each needs its own path (GPU-side masks, GPU-side acceptance) to stay overlapped; see [[Grammar-Constrained Decoding]], [[Grammar-Constrained Decoding Kernels]] and [[Top-k and Sampling Kernels]].

### Moving Bookkeeping Onto the GPU

Overlap hides CPU work only while $t_c < t_g$. For a tiny model with a huge batch, $t_c$ can exceed $t_g$. vLLM's Model Runner V2 (MRV2, Mar 2026) shrinks $t_c$ itself, with the stated principle "Be GPU-native. Move bookkeeping off the CPU and onto the GPU" ([vLLM MRV2](https://vllm.ai/blog/mrv2)):

- **Stable state table.** "Each live request gets a stable row in a fixed-size state table for its active lifetime." Request state stays on the device.
- **Gather, don't rebuild.** Each step a gather builds the ordered inputs; `input_ids`, `positions`, `query_start_loc` and `seq_lens` are built by Triton kernels on the GPU instead of by Python.
- **Zero synchronization as a goal.** Prep kernels consume rejection-sampling results directly, so speculative decoding and async scheduling work together; outputs move to the host asynchronously on a separate CUDA stream.
- **Result.** Qwen3-0.6B on one GB200: 16K to 25K output tokens/s (+56%). GLM-4.7-FP8 with one MTP token on 4×GB200: 6.3% lower TPOT. Experimental as of v0.18.0, enabled with `VLLM_USE_V2_MODEL_RUNNER=1`.

Kernel launch cost itself is handled by capturing the forward pass as [[CUDA Graphs]] and chaining kernels with [[Programmatic Dependent Launch]]; the per-launch driver work is the subject of [[Kernel Launch Internals and Launch Overhead]].

### Native Frontends

Per-request work is embarrassingly parallel across requests, so the remaining problem is the per-core cost and the GIL. The answer in 2025 to 2026 was to write the frontend in Rust (or another native language) and keep Python for the engine.

- **Dynamo.** The frontend is an OpenAI-compatible HTTP server written in Rust that does templating, tokenization and routing ([README](https://docs.rs/crate/dynamo-llm/1.0.0/source/README.md)). By default its own Rust preprocessor renders the template, tokenizes and parses tool calls, which the docs call the "Lowest latency" option; it can delegate templating to vLLM's or SGLang's Python chat processor for models Dynamo's parsers don't cover yet ([chat processors](https://docs.nvidia.com/dynamo/v1.1.0/user-guides/chat-processors)). Tokenization must happen in the frontend for KV-aware routing, because the frontend "needs token IDs to compute prefix-hash routing keys before the request reaches a worker". Tokenizer backends are HuggingFace `tokenizers` (Rust, default), `fastokens`, and `basetenkenizer`, chosen with `--tokenizer` or `DYN_TOKENIZER` ([Dynamo tokenizer docs](https://docs.nvidia.com/dynamo/components/frontend/tokenizer)).
- **ChatTokenizer.** inference.net found vLLM's per-process preprocessing limited to about one core by the GIL and built an Elixir/Rust preprocessor (Rust chat-template rendering, zero-copy request parsing, image handling) that matched vLLM's token IDs on 100% of benchmarked requests: 53 to 181× the engines' in-process preprocessing throughput across prompt sizes ([inference.net](https://inference.net/blog/vllm-tokenization-120x-faster-with-elixir/)).
- **A caution from GraphTok.** In Dynamo 1.3.0 with simulated GPUs, a stub tokenizer costing 1.4 to 17.6 ms per request sustained almost the same load as GraphTok's GPU tokenizer: past a point a serialized stage elsewhere in the frontend path (parsing multi-megabyte bodies, rendering, hashing, dispatch) sets the limit, not tokenization ([GraphTok](https://arxiv.org/pdf/2610.13325)). Rewriting one stage moves the bottleneck to the next.

### Prefix-Cache Hashing

To find cached KV blocks, the engine hashes the prompt in fixed blocks (16 tokens by default in vLLM) as a chain:

$$
h_i = H\big(h_{i-1},\ \text{tokens}_{16i \ldots 16i+15},\ \text{extras}_i\big)
$$

*In plain English: each block's key covers its own tokens and, through the parent hash, every token before it, so two prompts share block $i$'s key only if they agree on everything up to the end of block $i$.* The extras are LoRA IDs, multimodal input hashes and a per-tenant `cache_salt` mixed into the first block, so tenants with different salts never share blocks ([vLLM prefix caching design](https://docs.vllm.ai/en/latest/design/prefix_caching/)). Only full blocks are hashed.

A 100K-token prompt is $100{,}000 / 16 = 6{,}250$ chained hashes, and the chain is serial within a request. vLLM's choices (`--prefix-caching-hash-algo`):

| Option | Hash | Notes |
|---|---|---|
| `sha256` (default) | SHA-256 over pickle | Default since collision concerns; not reproducible across Python or vLLM versions |
| `sha256_cbor` | SHA-256 over canonical CBOR | Reproducible and cross-language, for sharing caches across processes or engines |
| `xxhash` / `xxhash_cbor` | 128-bit xxHash | Faster, non-cryptographic; the docs warn it raises collision risk, which in multi-tenant serving can leak data |

The data structure around the hashes matters as much as the hash: vLLM V1 keeps free blocks in a doubly linked list embedded in each block so LRU eviction and "moving elements in the middle to the tail" are $O(1)$, and frees a finished request's blocks in reverse so its last, least-shareable block is evicted first. That is what made prefix caching cost under 1% throughput at a 0% hit rate ([vLLM V1](https://vllm.ai/blog/2025-01-27-v1-alpha-release)). In a KV-aware router (Dynamo, llm-d) the frontend computes the same block hashes to pick the worker that already holds the prefix ([[KV Cache Serving as a Distributed Cache]]).

### Detokenization and Streaming

Turning generated IDs back into text looks trivial and isn't, because one token is not one character:

- **Partial UTF-8.** Byte-level BPE can emit half of a multi-byte character; decoding it alone gives a replacement character `�`. Incremental detokenizers keep two offsets into the token list, decode the window from `prefix_offset` to `read_offset` and again to the end, and emit only the new suffix, holding it back while it still ends in `�`. Dynamo's Rust `DecodeStream` does exactly this and notes that decoders "must" convert lossily because the step "relies on the replacement character to detect incomplete" sequences ([dynamo-llm `tokenizers.rs`](https://docs.rs/crate/dynamo-llm/1.0.2/source/src/tokenizers.rs)).
- **Context-dependent spaces.** SentencePiece-style tokenizers attach a leading space marker that decodes differently at the start of a string, so the window must include some earlier tokens; Dynamo starts `prefix_offset` a few tokens before the end of the prompt for this reason.
- **Stop strings.** A user stop string like `"\n\nUser:"` can span several tokens, so text that might be the start of a stop string must be held back until it is confirmed or ruled out. Dynamo calls this a text "jail": matching text "is held until either a match or a divergence", a matched hidden stop string is dropped, and a divergence releases the held text.

This runs per generated token per request, so its cost scales with output throughput, not with the GPU. vLLM V1 moved it out of the engine loop into the frontend process ([vLLM V1](https://vllm.ai/blog/2025-01-27-v1-alpha-release)), and SGLang runs a separate DetokenizerManager. Two measured edge costs:

- **Prompt re-decoding.** In vLLM 0.27, the incremental detokenizer decodes the whole prompt on the first decode step when the tokenizer is a `PreTrainedTokenizerFast`, adding 16, 29 and 56 ms to the first token at 32K, 64K and 128K tokens (Llama 3.1 8B) ([GraphTok §6.7](https://arxiv.org/pdf/2610.13325)).
- **Streaming granularity.** Sending one SSE chunk per token costs a JSON serialization and an asyncio wakeup per token per request. SGLang's `--stream-interval` sends every $k$ tokens ("A smaller value makes streaming smoother, while a larger value makes the throughput higher"), and `--batch-notify-size` "Reduces asyncio wakeup overhead under high concurrency" ([SGLang server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments)).

### Giving the Host Enough CPU

Even perfectly structured host code needs cores. Chung, Jia, Jezghani and Kim (Georgia Tech) ran vLLM 0.21 V1 with CUDA graphs, prefix caching and async scheduling on 8-GPU H100, H200 and RTX Pro 6000 nodes and varied the cores given to the server ([arXiv 2603.22774](https://arxiv.org/html/2603.22774v3)):

| Finding | Number |
|---|---|
| Long-prompt TTFT, (#GPUs + 1) cores vs CPU-rich | 1.47 to 7.11× slower |
| Llama 3.1 8B, TP=4, 114K-token prompts, 5 → 32 cores | Over 5× lower TTFT |
| Compute kernel time, 6 vs 32 cores | Under 1% different |
| Mean collective (all-reduce) duration, starved | 3.47× longer |
| One core delayed 1 ms by the OS | Stalls all GPUs in an 8-GPU collective |
| Per-step broadcast from engine to workers, under load | 2 to 16 ms mean → 46 to 73 ms; P99 0.54 to 1.70 s |
| Faster tokenizer (`fastokens`) on the starved setup | Survived 16 RPS instead of timing out, still 2.13× worse TTFT |

The mechanism is a feedback loop: a saturated CPU delays scheduling, queues grow, more requests need tokenizing, and the CPU saturates further. GPU kernels don't slow down; the GPUs wait in collectives for the one rank whose host thread was late, which `nvidia-smi` still reports as busy because they spin-wait. The authors recommend at least 4 to 8 cores per GPU and note that 16 extra vCPUs on an 8×H100 cloud instance add about 1.5% to its price.

Isolation is the other half. PinTok (Choi, Chin and Ryu, ICML 2026) treats the tokenizer as a network service: pinned cores and memory, no scheduler migrations or context switches, and no duplicate packet copies, reporting up to 95% lower average latency, 87% lower P99 and up to 2,084% higher throughput as a drop-in replacement ([PinTok](https://icml.cc/virtual/2026/poster/61774)). The OS tools behind this are covered in [[CPU Scheduling]] and [[NUMA]]: Georgia Tech saw TTFT get worse again at 64 cores, which it attributes to cross-socket NUMA effects and tokenizer threads over-parallelizing.

### Taking the CPU Out Entirely

Blink (Siavashi, Scazzariello, Maguire, Kostić and Chiesa, KTH and RISE, Apr 2026) asks whether the host needs to be in the loop at all ([arXiv 2604.07609](https://arxiv.org/html/2604.07609v1)):

- **SmartNIC frontend.** The DPU's Arm cores receive requests, tokenize, find a free ring-buffer slot, and write the prompt straight into GPU memory with one-sided RDMA; they read generated tokens back, detokenize and stream ([[GPUDirect RDMA and Storage]]).
- **GPU control plane.** Continuous batching, iteration-level scheduling and paged KV-cache management run in persistent CUDA kernels, "without per-token host interaction" ([[Persistent Kernels and Stream-K]], [[GPU-Resident Task Schedulers]]). The DPU's few cores could not keep up with per-iteration scheduling, which is why scheduling moved to the GPU rather than the NIC.
- **Results.** Against TensorRT-LLM, vLLM and SGLang: up to 8.47× lower pre-saturation P99 TTFT, 3.40× lower P99 TPOT and 2.1× decode throughput in isolation; under CPU interference Blink stayed within experimental variance while baselines degraded by one to two orders of magnitude. Huge pages, core pinning and [[Cache Partitioning and Memory Bandwidth Regulation|Intel CAT cache partitioning]] did not restore the baselines' tail latency.

The mechanics of keeping a serving loop on the device (persistent schedulers, device graph launch, polling) are covered in [[CUDA Dynamic Parallelism and Device Graph Launch]] and [[GPU-Resident Control Loops]].

### Worked Example: Where the Milliseconds Go

A coding agent sends turn 40 of a session: 100,000 tokens of context, 99% already in the prefix cache, Llama 3.1 8B on one H100, vLLM with a stock HuggingFace tokenizer. Using the measurements above as rough per-stage costs (they come from different machines, so this is an order-of-magnitude budget, not a prediction):

| Stage | Cost | Source of the estimate |
|---|---|---|
| Chat template, 40 turns | ~0.2 ms | 0.07 to 0.37 ms for 1 to 100 turns ([Pratik](https://deepsystems.substack.com/p/the-preprocessing-barrier-in-llms)) |
| Tokenize 100K tokens (HF, one core) | ~150 ms | 149 to 165 ms on Grace ([Crusoe](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization)) |
| Hash 6,250 blocks | ~0.6 ms | 0.62 ms at 100K ([Luo](https://andyluo7.github.io/llm/amd/mi300x/vllm/lmcache/performance/2026/05/14/cpu-gpu-codesign-agentic-inference-mi300x/)) |
| Everything else (prefill of ~1,000 uncached tokens, scheduling, transfers) | about half the tokenization time | In GraphTok's 130K-token cache-hit case tokenization was 67% of TTFT, so the rest was $0.33/0.67 \approx 0.5$ of it ([GraphTok](https://arxiv.org/pdf/2610.13325)) |

Tokenization dominates. With Amdahl's law, if tokenization is a fraction $f$ of TTFT and gets $s$ times faster,

$$
\text{TTFT speedup} = \frac{1}{(1-f) + f/s}
$$

*In plain English: the gain is capped by the share you removed.* With $f = 0.67$ and `fastokens`' ~15× ($150 \to 10$ ms), the speedup is $1 / (0.33 + 0.67/15) = 1/0.375 \approx 2.7\times$; an infinitely fast tokenizer gives $1/0.33 \approx 3.0\times$. After that, the remaining host stages (templating, hashing, JSON, scheduling) are what's left, which is the GraphTok-in-Dynamo observation above.

The same request with a cold cache spends hundreds of milliseconds in prefill on the GPU, $f$ drops to about 0.02, and the best possible gain from faster tokenization is 2%. Which is why the low-concurrency MI300X study found host work under 1% of end-to-end time and concluded tokenizer speed was "not worth optimizing" for its workload: the answer depends on cache hit rate, prompt length and concurrency ([Luo](https://andyluo7.github.io/llm/amd/mi300x/vllm/lmcache/performance/2026/05/14/cpu-gpu-codesign-agentic-inference-mi300x/)).

## ***Where It Is Now***
---
*As of December 2026, every major engine runs the frontend outside the engine loop and overlaps scheduling with the GPU by default or with one flag; the open fronts are native preprocessing, enough isolated cores, and GPU- or NIC-resident control.*

- **vLLM.** Process split since v0.6.0; async scheduling exposed in the scheduler config ("Async scheduling helps to avoid gaps in GPU utilization, leading to better latency and throughput"; default `None`, i.e. chosen by vLLM) ([scheduler config](https://docs.vllm.ai/en/latest/api/vllm/config/scheduler/)). Model Runner V2 moves input preparation to GPU kernels and was experimental in v0.18.0 (Mar 2026) with a plan to become the default ([MRV2](https://vllm.ai/blog/mrv2)). Prefix-cache hashing defaults to SHA-256 with xxHash as an opt-in.
- **SGLang.** Overlap scheduler on by default since v0.4; multiple tokenizer and detokenizer workers, `fastokens` as a tokenizer backend, `--skip-tokenizer-init` to accept token IDs directly ([SGLang server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments)).
- **TensorRT-LLM.** Overlap scheduler on by default in the PyTorch backend, at the cost of one extra decode step per finished request ([docs](https://nvidia.github.io/TensorRT-LLM/1.2.1/torch/features/overlap_scheduler.html)).
- **Dynamo.** Rust frontend with Rust preprocessing by default, Python chat processors as a fallback, three tokenizer backends ([Dynamo docs](https://docs.nvidia.com/dynamo/components/frontend/tokenizer)); GraphTok's paper integrates a GPU tokenizer as a further backend ([GraphTok](https://arxiv.org/pdf/2610.13325)).
- **Tokenization.** Fast CPU tokenizers (`fastokens`, Gigatoken), session-incremental tokenizers (TokTier, Delta Tokenizer) and exact GPU tokenizers (GraphTok) are covered in [[GPU Tokenization for LLMs]].
- **Provisioning.** The Georgia Tech study (v3, Aug 2026) is the clearest guidance: at least 4 to 8 cores per GPU, with NUMA-aware placement; its analysis of 4.65 million cluster job records found jobs requesting as little as one core for 4 or 8 GPUs ([arXiv 2603.22774](https://arxiv.org/html/2603.22774v3)).
- **Research.** Blink (CPU-free, SmartNIC + persistent kernels) and PinTok (pinned tokenizer cores) are research systems with open code or papers; neither is part of a mainstream engine as of this note.

## ***Trade-offs & Open Problems***
---
*Each fix trades one cost for another: overlap wastes a step and complicates anything that needs results on the host, native rewrites must match Python's output exactly, cheap hashes risk collisions, and CPU-free designs give up flexibility.*

| Choice | Gain | Cost |
|---|---|---|
| Separate frontend processes | Engine loop never waits on HTTP or tokenization | IPC serialization; another hop of latency; more processes and memory |
| Schedule one step ahead | Hides scheduling behind GPU time | One wasted decode step per finished request; breaks when the host needs sampled tokens (host grammar masks, Python logits processors, host-side speculative acceptance) |
| GPU-side bookkeeping (MRV2) | Shrinks $t_c$ itself, works when $t_c > t_g$ | More custom kernels; features must be re-implemented GPU-side before they work (MRV2 lacked LoRA, EPLB and some spec-decode methods in v0.18.0) |
| Native (Rust) frontend | Multi-core, no GIL, lower per-request cost | Templates, tool-call parsers and tokenizers must match the Python reference exactly; Dynamo keeps Python chat processors for models its Rust parsers don't cover |
| xxHash for prefix keys | Faster hashing | Non-cryptographic; collision risk is a privacy risk across tenants |
| More CPU cores | Cheap: ~1.5% of an 8×H100 instance for 16 vCPUs | Past one socket, NUMA effects and thread over-subscription can make it worse |
| CPU-free (Blink) | Immune to host interference, best tails | Needs a SmartNIC and RDMA path; scheduling policy lives in GPU kernels that are harder to change |

Open problems:

- **The next serialized stage.** GraphTok's Dynamo experiment shows that once tokenization is fast, parsing multi-megabyte JSON bodies and dispatch limit the frontend. Zero-copy request parsing (as in ChatTokenizer) and sending token IDs instead of text are the obvious directions.
- **Re-tokenizing the same context every turn.** The cheapest host work is the work not repeated. Session-aware tokenization (TokTier, Delta Tokenizer) and APIs that accept token IDs remove most per-turn cost, but require state at the frontend and exactness checks.
- **Measuring it.** `nvidia-smi` utilization counts spin-waiting GPUs as busy, so host starvation hides in utilization graphs. Nsight Systems timelines of the engine process and GPU streams are the reliable view ([[Profiling with Nsight Compute and Nsight Systems]], [[Benchmarking GPU Kernels Correctly]]). Simulators that ignore host time mispredict TTFT ([[LLM Inference Performance Simulators]]).
- **Contradictory field reports.** Studies disagree on whether tokenization matters because they measure different regimes: cold vs warm prefix caches, one request vs 32, 8B vs 120B models. A claim about frontend overhead without those three numbers is not comparable.

## ***Resources***
---
*Primary sources first (engine teams and papers), then practitioner measurements.*

**Engine teams**
- [vLLM v0.6.0: 2.7x Throughput Improvement and 5x Latency Reduction](https://vllm.ai/blog/2024-09-05-perf-update): vLLM team, Sep 2024. The 33/29/38% profile and the first round of fixes.
- [vLLM V1: A Major Upgrade to vLLM's Core Architecture](https://vllm.ai/blog/2025-01-27-v1-alpha-release): vLLM team, Jan 2025. EngineCore isolation, persistent batch, cheap prefix caching.
- [Inside vLLM: Anatomy of a High-Throughput LLM Inference System](https://vllm.ai/blog/2025-09-05-anatomy-of-vllm): Sep 2025. Request path, EngineCore threads, block hashing.
- [vLLM and NVIDIA Accelerate Blackwell Inference](https://vllm.ai/blog/2025-10-09-blackwell-inferencemax): Oct 2025. Async scheduling with full overlap.
- [Model Runner V2](https://vllm.ai/blog/mrv2): vLLM team, Mar 2026. GPU-native input preparation.
- [vLLM architecture overview](https://docs.vllm.ai/en/latest/design/arch_overview/), [prefix caching design](https://docs.vllm.ai/en/latest/design/prefix_caching/), [scheduler config](https://docs.vllm.ai/en/latest/api/vllm/config/scheduler/).
- [SGLang v0.4](https://www.lmsys.org/blog/2024-12-04-sglang-v0-4): LMSYS, Dec 2024. Zero-overhead batch scheduler. [SGLang server arguments](https://docs.sglang.io/docs/advanced_features/server_arguments).
- [TensorRT-LLM overlap scheduler](https://nvidia.github.io/TensorRT-LLM/1.2.1/torch/features/overlap_scheduler.html): NVIDIA.
- [dynamo-llm README](https://docs.rs/crate/dynamo-llm/1.0.0/source/README.md), [dynamo-llm `tokenizers.rs`](https://docs.rs/crate/dynamo-llm/1.0.2/source/src/tokenizers.rs) (incremental detokenizer and stop-string jail), [Dynamo frontend](https://docs.nvidia.com/dynamo/latest/components/frontend), [tokenizer backends](https://docs.nvidia.com/dynamo/components/frontend/tokenizer), [chat processors](https://docs.nvidia.com/dynamo/v1.1.0/user-guides/chat-processors): NVIDIA.

**Papers**
- [Characterizing CPU-Induced Slowdowns in Multi-GPU LLM Inference](https://arxiv.org/html/2603.22774v3): Chung, Jia, Jezghani, Kim, Georgia Tech, 2026 (v3 Aug 2026).
- [Blink: CPU-Free LLM Inference by Delegating the Serving Stack to GPU and SmartNIC](https://arxiv.org/html/2604.07609v1): Siavashi et al., KTH and RISE, Apr 2026.
- [PinTok: Tokenizers Deserve Dedicated Pinned CPU-Compute and Memory](https://proceedings.mlr.press/v306/choi26b.html): Choi, Chin, Ryu, ICML 2026 ([poster page](https://icml.cc/virtual/2026/poster/61774)).
- [Taking Tokenization off the Host for Agentic LLM Serving (GraphTok)](https://arxiv.org/pdf/2610.13325): KTH, Oct 2026. Tokenization share of TTFT, detokenizer spike, Dynamo frontend limits.

**Practitioner measurements**
- [Reducing TTFT by CPUMaxxing Tokenization](https://www.crusoe.ai/resources/blog/reducing-ttft-by-cpumaxxing-tokenization): Crusoe, 2026. `fastokens` in Dynamo.
- [vLLM tokenization 120x faster with Elixir](https://inference.net/blog/vllm-tokenization-120x-faster-with-elixir/): inference.net, Nov 2026. GIL-bound preprocessing and ChatTokenizer.
- [CPU-GPU Co-Design for Agentic LLM Inference](https://andyluo7.github.io/llm/amd/mi300x/vllm/lmcache/performance/2026/05/14/cpu-gpu-codesign-agentic-inference-mi300x/): Andy Luo, May 2026. Per-stage host costs on MI300X, a counterpoint where tokenization didn't matter.
- [The Preprocessing Barrier in LLMs](https://deepsystems.substack.com/p/the-preprocessing-barrier-in-llms): Pratik, Feb 2026. Jinja vs tokenizer costs and the GIL.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[GPU Tokenization for LLMs]] — The biggest per-request host stage, and the GPU and CPU tokenizers that attack it.
- [[LLM Serving]] — The scheduling loop and continuous batching this note's host work drives.
- [[KV Cache]] — Prefix caching, the reason per-request host work became visible.
- [[KV Cache Serving as a Distributed Cache]] — KV-aware routing that needs block hashes at the frontend.
- [[Prefill-Decode Disaggregation]] — Where prefill-only workers make TTFT and frontend cost dominant.
- [[CUDA Graphs]] — Removing per-kernel launch cost from each step.
- [[Programmatic Dependent Launch]] — Removing the device-side gaps between kernels.
- [[Kernel Launch Internals and Launch Overhead]] — What a launch costs the driver and the host.
- [[Streams, Events and Async Execution]] — Side streams, events and pinned copies used by overlapped schedulers.
- [[Persistent Kernels and Stream-K]] — Long-running kernels that let the GPU schedule itself.
- [[GPU-Resident Task Schedulers]] — Device-side work queues, the building block of CPU-free serving.
- [[GPU-Resident Control Loops]] — Serving and control loops kept entirely on the GPU (Blink).
- [[CUDA Dynamic Parallelism and Device Graph Launch]] — Device-side launch used by GPU-resident loops.
- [[Megakernels]] — Fusing a whole forward pass into one launch.
- [[GPUDirect RDMA and Storage]] — NIC-to-GPU transfers that let a SmartNIC bypass host memory.
- [[Top-k and Sampling Kernels]] — GPU-side sampling that keeps tokens off the host.
- [[Grammar-Constrained Decoding]] — Token masks that break overlap if computed on the host.
- [[Grammar-Constrained Decoding Kernels]] — Computing those masks on the GPU so the schedule stays overlapped.
- [[Software GPU Schedulers for Multi-Tenant Inference]] — Host-side GPU scheduling for several models.
- [[Multi-GPU Communication - NVLink and NCCL]] — The collectives that stall when one rank's host thread is late.
- [[Profiling with Nsight Compute and Nsight Systems]] — Seeing host gaps on a timeline.
- [[Benchmarking GPU Kernels Correctly]] — Launch-bound kernels and empty queues.
- [[LLM Inference Performance Simulators]] — Why TTFT is hard to simulate without host time.
- [[Coherent CPU-GPU Superchips]] — Grace-class hosts that change the CPU side of the balance.
- [[Free-Threaded CPython]] — Removing the GIL that caps Python frontends.
- [[CPU Scheduling]] — Pinning, isolation and context switches behind PinTok.
- [[NUMA]] — Why adding cores across sockets can make TTFT worse.
- [[Tail Latency and Hedging]] — Why host jitter shows up first in P99.
- [[Speculative Decoding Kernels and Verification]] — Ragged acceptance and the host syncs it can force.
