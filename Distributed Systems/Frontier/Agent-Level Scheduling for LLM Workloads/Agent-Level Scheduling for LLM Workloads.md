---
tags:
  - distributed-systems
  - llm-serving
  - agents
  - scheduling
  - kv-cache
  - frontier
status: complete
sources:
  - https://www.usenix.org/conference/osdi24/presentation/lin-chaofan
  - https://arxiv.org/abs/2405.19888
  - https://arxiv.org/pdf/2402.01869
  - https://arxiv.org/html/2407.00326v3
  - https://arxiv.org/html/2502.13965
  - https://www.usenix.org/system/files/conference/nsdi26/nsdi26spring_luo_prepub.pdf
  - https://arxiv.org/html/2507.07400v1
  - https://arxiv.org/abs/2511.02230
  - https://arxiv.org/html/2511.02230v2
  - https://iclr.cc/virtual/2026/10012473
  - https://arxiv.org/html/2602.13692
  - https://icml.cc/virtual/2026/poster/62040
  - https://arxiv.org/html/2605.00528
  - https://arxiv.org/html/2610.37230
  - https://arxiv.org/html/2611.36233
  - https://arxiv.org/pdf/2510.17015
  - https://docs.dynamo.nvidia.com/dynamo/dev/user-guides/agents/agent-hints
  - https://docs.nvidia.com/dynamo/zh-CN/v1.4.0/digest/agentic-inference
  - https://docs.nvidia.com/dynamo/user-guides/agents/thunder-agent-program-scheduler
  - https://vllm.ai/blog/2026-09-08-vllm-agentx
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#An Agent Is a Program, Not a Request|An Agent Is a Program, Not a Request]]
    - [[#What to Optimize, Program Completion Time|What to Optimize, Program Completion Time]]
    - [[#Scheduling Without Knowing Sizes|Scheduling Without Knowing Sizes]]
    - [[#Discard, Preserve or Swap|Discard, Preserve or Swap]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Agent-Aware Stack|The Agent-Aware Stack]]
    - [[#Parrot, Telling the Server About the Program|Parrot, Telling the Server About the Program]]
    - [[#Autellix, Priority by Program Attained Service|Autellix, Priority by Program Attained Service]]
    - [[#Keeping the Cache Through a Tool Call|Keeping the Cache Through a Tool Call]]
    - [[#KVFlow, Evicting by Distance to Next Use|KVFlow, Evicting by Distance to Next Use]]
    - [[#ThunderAgent, Pausing Whole Programs|ThunderAgent, Pausing Whole Programs]]
    - [[#Across a Cluster|Across a Cluster]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An LLM agent is a program: dozens of dependent model calls separated by tool runs. Serving engines built for independent chat requests schedule and cache each call on its own, which makes whole agents slow even when every call is fast. Agent-level scheduling makes the program, not the request, the unit the server orders, caches and places.*

- **Three mismatches.** Per-call schedulers let long programs' later calls cut in front of short programs (program-level head-of-line blocking); they throw away a call's [[KV Cache]] the moment it finishes, so the next turn re-prefills after every tool call; and they don't know which calls a later step depends on, so they can't prioritize the critical path or keep the right prefixes warm.
- **Ordering.** Parrot (OSDI 2024) let applications declare the data flow between calls with *Semantic Variables* and deduced each call's latency or throughput goal. Autellix (2025; NSDI 2026 as Agentix) schedules each call by its program's attained service (PLAS) or critical-path service (ATLAS), with no prior knowledge of the program, for 4 to 15× more program throughput than vLLM at the same latency.
- **State across tool calls.** InferCept (ICML 2024) chose between discarding, preserving or swapping a paused call's cache by memory waste; Continuum (2025) pins it for a time-to-live chosen from the tool's latency history; KVFlow (NeurIPS 2025) evicts by how many steps until each agent runs again and prefetches the next ones; ThunderAgent (ICML 2026) pauses and resumes whole programs when the cache thrashes.
- **Fairness between agents** (Justitia's KV token-time and finish-time ordering) is covered in [[Fair LLM Serving#Justitia, Fairness Between Agents|Fair LLM Serving]]; this note is about making agents fast, and links there for making them fair.
- **In production, December 2026:** NVIDIA Dynamo takes agent hints (`priority`, `strict_priority`, `osl`, `speculative_prefill`) and ships ThunderAgent as an *experimental* program scheduler; vLLM's AgentX work found session-sticky routing beats load-based routing and lists agent hints and programmable KV controls as planned work. TTL pinning, workflow graphs and attained-service ordering are still mostly research.

## ***The Problem***
---
*Serving engines were tuned for chat: one prompt in, one answer out, then forget. Agents spend most of their tokens re-reading a growing transcript between tool calls, so forgetting and reordering at the call level cost the whole program.*

The traffic is now mostly agentic. vLLM's analysis of SemiAnalysis AgentX traces found a median of 43 turns per session, a median input of 142K tokens against a median output of 444, prefix-cache hit rates above 96%, and subagents in about 44% of sessions ([vLLM, Sep 2026](https://vllm.ai/blog/2026-09-08-vllm-agentx)). NVIDIA measured one 42-call Claude Code session reading 891K cached tokens against 76K written, an 11.7× read/write ratio ([Dynamo agentic inference, Mar 2026](https://docs.nvidia.com/dynamo/zh-CN/v1.4.0/digest/agentic-inference)). The KV state is written once and read many times, and the gaps between reads are tool calls.

A request-level engine gets three things wrong:

| Failure | What happens | Evidence |
|---|---|---|
| **Program-level head-of-line blocking** | FCFS makes short calls wait behind long decodes; per-call preemptive schedulers (MLFQ) treat every new call of a long program as a fresh short job, so short programs still wait behind long programs' later calls | In Autellix's example MLFQ incurs the same 18 units of waiting as FCFS ([Luo et al.](https://arxiv.org/html/2502.13965)) |
| **End-of-turn eviction** | When a call stops for a tool, the engine treats it as finished and frees or ages out its cache; the next turn re-prefills the whole transcript or reloads it from CPU | Recomputation after interceptions took 37 to 40% of model forwarding time ([InferCept](https://arxiv.org/pdf/2402.01869)); a 2 to 30 s tool wait is long enough for LRU to evict ([Dynamo](https://docs.nvidia.com/dynamo/zh-CN/v1.4.0/digest/agentic-inference)) |
| **Dependency-blind ordering** | The engine can't see that call C needs calls A and B, or which calls the user is waiting on, so it optimizes each call's latency instead of the program's | Parrot reports up to 11.7× speedup on multi-agent MetaGPT over a latency-centric baseline once the server sees the dependency graph ([Lin et al., OSDI 2024](https://www.cs.princeton.edu/~ravian/COS597_F24/papers/parrot.pdf)) |

Turn delays add up. Continuum's authors point out that each returning turn can also wait in the queue for GPU memory, and that those waits accumulate across tens of turns, so a few hundred milliseconds of extra queueing per turn becomes seconds or minutes per task ([Li et al.](https://arxiv.org/html/2511.02230v2)). This is a distributed-systems problem, not only an engine one: the program spans a router, many engine replicas, a tiered cache and tool sandboxes on other machines, and every layer decides something about it.

## ***Foundations***
---
*Four ideas carry the rest of the note: an agent is a dynamic graph of calls and pauses; the goal is program completion time; the scheduler can't know program sizes in advance; and a paused call's cache can be thrown away, kept or moved, each at a different cost.*

### An Agent Is a Program, Not a Request

*The server sees a stream of chat-completion calls; the agent is the graph that connects them, and that graph usually emerges only at runtime.*

An agentic program alternates two phases ([ThunderAgent](https://arxiv.org/html/2602.13692)):

- **Reasoning:** an LLM call is running (prefill, then decode).
- **Acting:** the program waits on a tool: running code, a search, a web page, a sandboxed shell, a human. Its cache sits idle.

Calls form a directed acyclic graph (DAG). A ReAct-style coding agent is a chain; map-reduce summarization fans out then joins; tree search (LATS) and subagent swarms branch. Autellix stresses that the DAG is *dynamic*: the next call depends on the last output, so the full graph is not known in advance ([Autellix](https://arxiv.org/html/2502.13965)). The tool-call loop itself, and protocols like MCP that carry it, are in [[Tool Use and MCP]]; how agents lay out prompts so the prefix stays cacheable is in [[Context Engineering and Agent Memory]].

```mermaid
stateDiagram-v2
    [*] --> Reasoning: first call admitted
    Reasoning --> Acting: call ends with a tool call
    Acting --> Reasoning: tool returns, next call
    Acting --> Paused: cache under pressure
    Paused --> Reasoning: memory frees, resume
    Reasoning --> Terminated: final answer
    Terminated --> [*]
```

*The program states ThunderAgent tracks (active, paused, terminated) combined with its reasoning and acting phases ([ThunderAgent](https://arxiv.org/html/2602.13692)).*

### What to Optimize, Program Completion Time

*Users wait for the agent's answer, not for any one call, so the metric is job (program) completion time, and per-call metrics can improve while it gets worse.*

For a program $P$ with calls $c_1, \dots, c_n$ on its critical path, completion time is roughly

$$
\text{JCT}(P) = \sum_{j \in \text{critical path}} \big( W_j + S_j \big) + \sum_{\text{tool gaps on that path}} T_{\text{tool}}
$$

*In words:* the agent finishes after the waits $W_j$ and service times $S_j$ of every call on its longest dependency chain, plus the tool time between them. The server controls $W_j$ (queueing, including re-queueing after a tool call) and part of $S_j$ (whether the prefix must be recomputed). *Example:* a 40-turn coding agent whose calls each take 1.5 s of service, with 2 s tools, finishes in about $40 \times 3.5 = 140$ s if nothing waits. If each returning turn waits 0.5 s in the queue and re-prefills its transcript for 0.4 s, that becomes $140 + 40 \times 0.9 = 176$ s, 26% slower, though no single call looks slow. These numbers are illustrative; Continuum reports up to 8.18× lower delay on real SWE-agent traces once these per-turn losses are removed ([Continuum](https://arxiv.org/html/2511.02230v2)).

Different calls in one program also want different things. Parrot's observation is that a call feeding a final answer the user is watching is latency-sensitive, while a batch of parallel map calls only needs the *group* to finish, so it can run in a larger batch for throughput ([Parrot](https://www.cs.princeton.edu/~ravian/COS597_F24/papers/parrot.pdf)).

### Scheduling Without Knowing Sizes

*The scheduler can't know how many calls a program will make or how long each will run. The classical answer is to favor whatever has received the least service so far.*

If job sizes were known, shortest-remaining-processing-time (SRPT) minimizes mean response time; [[Queueing Theory for Systems#Variability, Pollaczek-Khinchine and Kingman|Queueing Theory for Systems]] covers why size-based scheduling matters under high variability. Agent sizes are unknown, so systems either *predict* them (Justitia predicts KV token-time with a small MLP; SAGA estimates remaining work against a deadline) or stay *non-clairvoyant*, ordering by service already received. Autellix takes the second route: a program that has already consumed a lot of GPU time is ranked below one that has consumed little, which approximates "short first" without knowing which programs are short ([Autellix](https://arxiv.org/html/2502.13965)). The risk of any such rule is starvation of long programs, so every system adds an aging or promotion rule.

### Discard, Preserve or Swap

*When a call pauses for a tool, its KV cache can be dropped and recomputed later, held on the GPU, or moved to CPU memory and back. InferCept gave the first cost model for choosing.*

InferCept (Abhyankar, He, Srivatsa, Zhang, Zhang, UCSD, ICML 2024) measures each option as *GPU memory waste*, memory-seconds that do no useful work ([InferCept](https://arxiv.org/pdf/2402.01869)). With $M$ the KV size per token, $C$ the paused request's context, $C_{\text{other}}$ the context of other running requests, and $T_{\text{INT}}$ the interception (tool) time:

$$
\begin{aligned}
\text{Waste}_{\text{discard}} &= T_{\text{fwd}}(C)\cdot C \cdot M + T_{\text{fwd}}(C)\cdot C_{\text{other}} \cdot M \\
\text{Waste}_{\text{preserve}} &= T_{\text{INT}} \cdot C \cdot M \\
\text{Waste}_{\text{swap}} &= 2\,T_{\text{swap}}(C)\cdot C_{\text{batch}} \cdot M
\end{aligned}
$$

*In words:* discarding wastes the memory everyone holds while the GPU recomputes this request's prefix (others are stalled); preserving wastes this request's memory for the whole pause; swapping wastes the batch's memory while the link copies the cache out and back.

*Worked example (illustrative numbers):* Llama-3-8B stores about 128 KiB of KV per token (32 layers × 8 KV heads × 128 dims × 2 for K and V × 2 bytes). A paused request has $C = 8{,}000$ tokens, about 1 GiB of cache; other running requests hold $C_{\text{other}} = 40{,}000$ tokens; re-prefilling 8,000 tokens takes $T_{\text{fwd}} = 0.5$ s.

- Discard: $0.5 \times 48{,}000 \times 128\text{ KiB} \approx 3$ GiB·s.
- Preserve for a 1 s calculator call: $1 \times 1\text{ GiB} = 1$ GiB·s, so keep it.
- Preserve for a 5 s test run: 5 GiB·s, so discard (or swap, if the link has room).
- Break-even pause: $T_{\text{fwd}}(C+C_{\text{other}})/C = 0.5 \times 6 = 3$ s.

InferCept also chunks recomputation into spare GPU capacity and pipelines swaps layer by layer under a per-iteration budget, then picks per request: swap the highest-waste requests within the budget, and preserve or discard the rest by comparing their waste. Against vLLM on a mixed workload of six augmentation types it sustained 1.6 to 2× higher arrival rates at the same normalized latency and completed over 2× more requests per second ([InferCept](https://arxiv.org/pdf/2402.01869)). Every later system in this note is a refinement of this choice: *how long* to preserve (Continuum, TAO, Barter), *whose* cache to keep under pressure (KVFlow, ThunderAgent), and *where* the program should resume (SAGA, ThunderAgent).

## ***How We Got Here***
---
*Agent serving started as "LLM applications" (chains, RAG, map-reduce) in 2024, became multi-turn tool-using agents in 2025, and by 2026 was the workload engines were benchmarked on. The research moved from ordering calls, to keeping state across tool calls, to whole-program pause and placement.*

```mermaid
timeline
    title Agent-level scheduling
    2024 : InferCept (ICML) discard, preserve or swap during tool calls
         : Parrot (OSDI) Semantic Variables and app-centric scheduling
         : Teola primitive-level dataflow graphs
    2025 : Autellix PLAS and ATLAS program-level priorities
         : KVFlow (NeurIPS) agent step graph eviction and prefetch
         : Continuum KV time-to-live across tool calls
    2026 : ThunderAgent (ICML) program pause and resume
         : Dynamo agent hints, then ThunderAgent plugin (experimental)
         : Agentix (Autellix) at NSDI, SAGA workflow-atomic cluster scheduling
         : vLLM AgentX tuning, TAO joint tool and LLM placement, Barter
```

- **2024, applications as graphs.** Parrot (SJTU and Microsoft Research, OSDI 2024) argued that public LLM APIs "lose application-level information" and added Semantic Variables so the service could run data-flow analysis across requests ([USENIX](https://www.usenix.org/conference/osdi24/presentation/lin-chaofan)). InferCept (UCSD, ICML 2024) handled the pause inside a single augmented request. Teola (CUHK, preprint July 2024) went finer, compiling each query's workflow into a primitive-level dataflow graph and batching by graph depth, for up to 2.09× end-to-end speedup over distributed LlamaIndex and AutoGen baselines ([Teola](https://arxiv.org/html/2407.00326v3)).
- **2025, agents as programs.** Autellix (Berkeley, Google DeepMind, SJTU, February 2025) treated each agent as a process with a process table and scheduled calls by program-level statistics ([arXiv 2502.13965](https://arxiv.org/html/2502.13965)). KVFlow (UCSD and AWS, July 2025, NeurIPS 2025) made prefix eviction workflow-aware ([arXiv 2507.07400](https://arxiv.org/html/2507.07400v1)). Continuum (Berkeley, Stanford, Tensormesh, Tsinghua, November 2025) pinned caches across tool calls with a TTL ([arXiv 2511.02230](https://arxiv.org/abs/2511.02230)).
- **2026, the program as the unit everywhere.** ThunderAgent (Georgia Tech, Together AI, CMU, UIUC; ICML 2026 poster) added whole-program pause/resume and tool-resource cleanup and was adopted by SkyRL and NVIDIA Dynamo ([arXiv 2602.13692](https://arxiv.org/html/2602.13692); [ICML](https://icml.cc/virtual/2026/poster/62040)). Justitia (SJTU, March 2026) brought finish-time fairness to agents ([[Fair LLM Serving#Justitia, Fairness Between Agents|Fair LLM Serving]]). Autellix appeared at NSDI 2026 under the name Agentix ([NSDI prepub](https://www.usenix.org/system/files/conference/nsdi26/nsdi26spring_luo_prepub.pdf)). Production engines followed with hints and session-aware routing ([[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*Agent-awareness is added at every layer between the agent harness and the GPU. Read Autellix for ordering and Continuum for state; the rest are variations on those two decisions plus placement.*

### The Agent-Aware Stack

*A turn passes a harness, a frontend, a router, an engine scheduler and a KV cache manager; each can use program identity or ignore it.*

```mermaid
flowchart LR
    H[Agent harness<br/>session id, hints] --> F[Frontend / program scheduler<br/>program table, pause and resume]
    F --> R[Router<br/>session affinity, KV overlap, load]
    R --> E[Engine scheduler<br/>order calls by program priority]
    E --> K[KV manager<br/>TTL pins, workflow-aware eviction, prefetch]
    K -.->|tool call: keep, swap or drop| T[Tool sandbox on CPU nodes]
    T -.->|tool result, next turn| H
```

| Layer | Program-aware decision | Examples |
|---|---|---|
| Harness / API | Tell the server who the program is and what's coming | Parrot Semantic Variables; Dynamo `nvext.agent_hints`; Autellix `start_session` / `end_session`; `X-Dynamo-Session-ID` |
| Frontend | Admit, hold or pause whole programs | ThunderAgent; Dynamo's ThunderAgent plugin |
| Router | Send each turn to the replica holding its prefix | Autellix load balancer; SAGA local schedulers; vLLM AgentX sticky routing |
| Engine | Order waiting calls by program, not arrival | Autellix PLAS/ATLAS; Parrot task groups; Teola topology-aware batching |
| KV manager | Decide whose cache survives a tool call | InferCept; Continuum TTL; KVFlow steps-to-execution; ThunderAgent decay |

### Parrot, Telling the Server About the Program

*If the application says which outputs feed which prompts, and which final output a user is waiting on, the server can deduce every call's objective and batch or share accordingly.*

Parrot (Lin, Han, Zhang, Yang, Yang, Chen, Qiu, OSDI 2024) ([paper](https://www.cs.princeton.edu/~ravian/COS597_F24/papers/parrot.pdf)):

- **Semantic Variables** are named placeholders in a prompt (an instruction, few-shot examples, an input, an output). An output variable of one request can be the input of another, so the server sees a DAG per session. Calls are split into `submit` (register asynchronously) and `get` (fetch an output, optionally with a performance criterion). Values pass between requests through per-variable queues on the server, avoiding a client round-trip per step.
- **Objective deduction.** Criteria are attached to final outputs and propagated backwards. Anything upstream of a throughput-annotated output is throughput-preferred. For latency, Parrot walks the DAG in reverse topological order and marks the requests that directly produce the latency-critical variable, and their immediate predecessors, as latency-sensitive. Parallel requests at the same stage form a **task group** whose *completion* time is optimized, so they can run in a large batch.
- **Sharing.** Prefix hashes are computed at Semantic Variable boundaries, so requests sharing a prefix (even a dynamically generated one) are co-located and forked from one cached context.

Reported results against vLLM and Hugging Face baselines built with LangChain (where each request is independent and latency-sensitive): 2.37× on map-reduce from batching the map task group; 1.8 to 2.4× on shared ~6,000-token Bing Copilot system prompts; up to 11.7× on MetaGPT against a latency-centric baseline and 2.45× against a throughput-centric one; and 12× the sustained request rate for multiple GPTs apps on four engines, which drops to about 3× without affinity scheduling.

The limit is the API: Parrot needs applications to adopt its abstraction. Most later systems infer the program from a session ID instead.

### Autellix, Priority by Program Attained Service

*Autellix ranks each new call by how much service its program has already received, so short programs finish first and a long program's later calls can't jump the queue. It needs nothing from the client but a session and thread ID.*

Autellix (Luo, Shi, Cai, Zhang, Wong, Wang, Wang, Huang, Chen, Gonzalez, Stoica; published at NSDI 2026 as Agentix) keeps a **process table** per program: service time, waiting time, engine IDs, active threads and timestamps ([arXiv](https://arxiv.org/html/2502.13965)).

**PLAS (Program-Level Attained Service)**, for single-threaded programs: the priority of call $c_j$ is the total runtime of the program's earlier completed calls,

$$
p(c_j) = \sum_{\substack{k < j \\ c_k.\text{id} = c_j.\text{id}}} t_k
$$

*In words:* the more GPU time your program has already used, the lower your next call's priority (larger $p$ is lower priority).

*Worked example:* one engine, two programs. Program A has finished two 10 s calls ($p_A = 20$); program B has finished one 1 s call ($p_B = 1$). A's third call (10 s) arrives just before B's second (1 s). FCFS runs A first: B waits 10 s and finishes at 11 s, A at 10 s. PLAS runs B first: B finishes at 1 s and A at 11 s. Mean completion drops from 10.5 s to 6 s, and A, already 20 s in, barely notices the extra second. A per-call MLFQ would put both new calls in the top queue and fall back to arrival order, which is the program-level head-of-line blocking Autellix set out to remove.

**ATLAS (Adaptive Thread-Level Attained Service)**, for multi-threaded DAGs: priority follows the critical path,

$$
p(c_j) = \begin{cases} 0 & c_j \text{ is a root} \\ \max_{c_k \in \mathcal{P}(c_j)} \{\, p(c_k) + t_k \,\} & \text{otherwise} \end{cases}
$$

*In words:* a call's priority is the longest chain of service leading to it. *Example:* root $r$ runs 2 s; two parallel children $c_1$ (3 s) and $c_2$ (5 s) follow; a join $j$ needs both. Then $p(r) = 0$, $p(c_1) = p(c_2) = 2$, and $p(j) = \max(2+3, 2+5) = 7$. In practice each program stores one scalar, its longest observed critical path, which every new call inherits, so a program's parallel calls share a priority and stay together rather than leaving a straggler thread behind.

**Making it practical:**

- **Discretized queues.** Continuous priorities degrade toward round-robin and cause constant KV swapping, so priorities are binned into queues $Q_1 \dots Q_K$; a call enters the queue matching its program's priority, runs FCFS with that queue's quantum, and is demoted when the quantum runs out.
- **Anti-starvation.** A program is promoted back to $Q_1$ when $W_{\text{total}} / T_{\text{total}} \ge \beta$, its total waiting over total service; $\beta$ trades average response time for fairness.
- **Memory.** The scheduler runs every $N$ decode steps rather than every step, and a custom kernel gathers KV blocks into one buffer so a swap is one transfer, not one per block.
- **Load balancing.** Calls of 2,048 tokens or fewer go to the least-used engine, since the shared system prompt hits on any engine; longer calls are pinned to the engine already serving their program, to avoid recomputing its cache.

**Results** (vLLM v0.6.1 with only the scheduler changed, about 5,000 lines): 4 to 15× program throughput at the same latency vs vLLM, up to 8× on ShareGPT chat and BFCL agents, 5× on LATS tree search, up to 15× on a mixed workload, and 2 to 5× over a tuned vLLM; up to 1.4 to 1.5× from the load balancer across engines (the paper gives both figures) ([NSDI prepub](https://www.usenix.org/system/files/conference/nsdi26/nsdi26spring_luo_prepub.pdf)).

### Keeping the Cache Through a Tool Call

*Continuum holds a paused program's cache on the GPU for a time-to-live chosen from how long that tool usually takes, and later systems weigh the held memory against who else could use it.*

Engines default to *end-of-turn eviction*: when decoding stops at a tool call, the request is done and its blocks become evictable. Continuum (Li, Mang, He, Zhang, Mao, Chen, Zhou, Cheung, Gonzalez, Stoica) instead **pins** the cache for a TTL $\tau$ chosen per call ([arXiv v2](https://arxiv.org/html/2511.02230v2)):

$$
\tau^{*} = \arg\max_{\tau}\ \mathcal{P}(\tau, f)\cdot \text{Benefit}(r) \;-\; \frac{\text{MemUsage}(r)}{\mathcal{M}}\cdot \tau
$$

*In words:* $\mathcal{P}(\tau, f)$ is the empirical probability that tool $f$ returns within $\tau$; the benefit of a hit is the re-prefill or reload time saved plus the queueing the turn avoids by not re-entering the line; the cost is the fraction of KV memory $\mathcal{M}$ this request occupies, held for $\tau$. With fewer than 100 records for a tool, it falls back to a default TTL derived from an assumed exponential tool-duration distribution. The scheduler keeps **program-level FCFS** order and gives pinned requests priority within their TTL; when the TTL expires the cache is evicted, which bounds the damage from a hung or very slow tool.

*Worked example (illustrative):* a test-runner tool returns within 2 s half the time, within 4 s 80% of the time, within 8 s 90%, within 16 s 95%. A hit saves 1.5 s of re-prefill and about 2.5 s of queueing, a benefit of 4 s, and the request holds 10% of KV memory. Scores: $\tau = 2$: $0.5 \cdot 4 - 0.1 \cdot 2 = 1.8$; $\tau = 4$: $3.2 - 0.4 = 2.8$; $\tau = 8$: $3.6 - 0.8 = 2.8$; $\tau = 16$: $3.8 - 1.6 = 2.2$. Pin for about 4 to 8 s: long enough to catch most returns, short enough that a stuck test doesn't hold 10% of the GPU for minutes. A request holding 40% of memory would score best at the shortest TTL, which is the behavior you want.

```mermaid
sequenceDiagram
    participant A as Agent harness
    participant E as Engine
    participant K as KV cache
    participant T as Tool
    A->>E: turn n (transcript + new tokens)
    E->>K: prefill suffix, decode
    E-->>A: tool call
    E->>K: pin blocks for TTL tau
    A->>T: run tool
    T-->>A: result after 3 s
    A->>E: turn n+1 within tau
    E->>K: hit, prefill only the tool result
    Note over E,K: if the tool takes longer than tau the pin expires and turn n+1 re-prefills
```

Continuum is built on vLLM and evaluated on SWE-Bench, BFCL agentic web search and OpenHands traces; its arXiv abstract claims more than 8× better average job completion time while improving throughput, and v2 reports 1.12 to 3.66× lower delay and 1.10 to 3.22× higher throughput across three hardware setups ([arXiv](https://arxiv.org/abs/2511.02230)). It was shown as a poster at the ICLR 2026 workshop on Lifelong Agents ([ICLR](https://iclr.cc/virtual/2026/10012473)).

A pin is a **lease** on GPU memory: the holder keeps the resource only until the lease expires, so a crashed or slow holder cannot block others forever. The same reasoning as [[Leases and Fencing]], applied to cache blocks instead of locks.

**Refinements in late 2026:**

- **TAO** (SJTU and Stanford, October 2026) schedules sessions and tool returns jointly across nodes. Cache credit decays with a half-life, $k(t) = k^0 \cdot 2^{-\tau/h}$ with $h = 10$ s; a session counts as ready if its tool has returned or is predicted to return within 1 s (remaining time $\max\{0, \hat{D} - e(t)\}$ from tool history); assignments are solved as a capacity-constrained dynamic program. Against vLLM, Dynamo and ThunderAgent on SWE-bench and Terminal-Bench 2.0, it cut latency by up to 26.8% and mean TTFT by up to 36.3%, but gains were small or negative in some settings, for example 2.5% higher latency than ThunderAgent on one Qwen run ([arXiv 2610.37230](https://arxiv.org/html/2610.37230)).
- **Barter** (Sun Yat-sen University, November 2026) argues that fixing an order and *then* choosing evictions is wrong; it decides jointly which ready request to admit and which retained cache to reclaim, comparing whole admit-and-reclaim actions by a state-cost model. Against Continuum on coding-agent traces it cut P90 job completion time by 3.8 to 19.5% under medium, long or variable tool waits ([arXiv 2611.36233](https://arxiv.org/html/2611.36233)).

### KVFlow, Evicting by Distance to Next Use

*In a fixed multi-agent workflow, the server can compute how many steps away each agent's next run is and evict the furthest first, then prefetch the next agents' prefixes while the current one runs.*

KVFlow (Pan, Patel, Hu, Shen, Guan, Li, Qin, Ding at UCSD; Wang at AWS; NeurIPS 2025) targets workflows where each agent has a large fixed prompt (role, instructions, tools) ([arXiv](https://arxiv.org/html/2507.07400v1)):

- An **Agent Step Graph** has one node per agent invocation and edges for dependencies. Each node aggregates its parents' values: an agent that needs both upstream agents takes $\max(E_1, E_2) + 1$; one that needs either takes $\min(E_1, E_2) + 1$.
- Each agent's **steps-to-execution** is the earliest step at which it could run again. The value is attached to the last node of its fixed prompt in SGLang's radix tree and propagated up; a shared node takes the minimum of its children, so a prefix many agents need is kept.
- Under memory pressure, varying suffixes go first, then fixed prefixes in descending steps-to-execution. Evicted prefixes go to CPU memory, and the KV of the agents likely to run next is **prefetched** in the background while the current agent runs; the scheduler skips requests whose cache is still loading.

*Worked example:* Planner → {Coder, Searcher} → Reviewer, where Reviewer needs both. While Planner runs (step 0), Coder and Searcher are at 1 and Reviewer at $\max(1,1)+1 = 2$. Under pressure, Reviewer's prompt is evicted before Coder's or Searcher's, and those two are prefetched now. LRU would do the opposite if Reviewer ran more recently in the last iteration.

Results on SGLang v0.4.4: up to 1.83× over SGLang with hierarchical cache (HiCache) for single workflows with large prompts and up to 2.19× for many concurrent workflows. The approach assumes the workflow graph is known; it is a reuse-distance policy, the same idea as Bélády's optimal eviction made computable by the graph ([[Caching and Invalidation]]).

### ThunderAgent, Pausing Whole Programs

*When the cache starts thrashing, ThunderAgent pauses whole programs, smallest context first, rather than evicting blocks from everyone; it resumes them when memory frees and cleans up their tool sandboxes when they end.*

ThunderAgent (Kang, Li, Xu, Yang, Chen, Wang, Chen, Krishna, Xu, Arora; ICML 2026) ([arXiv](https://arxiv.org/html/2602.13692)):

- **Program abstraction:** ID, context token count, tool environments, backend placement, phase (reasoning or acting) and status (active, paused, terminated).
- **Decay during tool calls:** an acting program's cache counts toward capacity at a weight that decays with tool time, $f(t) = 2^{-t}$, so long-idle programs are evicted first. *Example:* taking $t$ in seconds (Dynamo's port defaults its decay constant to 1 s), 3 s into a tool call a 60K-token program counts as $60{,}000 / 8 = 7{,}500$ tokens of pressure.
- **Pause and resume:** periodically each backend is checked for thrashing; acting programs are paused (shortest context first, since recomputing it is cheapest) and reasoning programs restored. All nodes share a global waiting queue, so a paused program resumes wherever there is room instead of being pinned to one node.
- **Tool resources:** sandboxes, sockets and slots are reclaimed by hooks when a program ends, and container setup runs while the model is still reasoning.

Results on 8×H100 nodes with GLM-4.6 and Qwen3: 1.48 to 3.58× throughput over vLLM and 1.17 to 3.31× over Continuum on SWE-bench Lite, HLE and ScienceAgentBench; 1.79 to 3.92× faster RL rollouts; up to 4.2× disk saved by tool cleanup. Pausing whole programs is admission control at the program level: like [[Reliability Patterns|load shedding]], it is better to finish some programs promptly than to thrash all of them.

### Across a Cluster

*Across replicas, the main decision is whether a program's next turn goes back to the GPU that holds its cache. The answer from 2026 measurements is usually yes, with escape hatches for imbalance.*

- **Stick unless overloaded.** vLLM's AgentX experiments found session-sticky routing beat policies based on queue depth, running tokens or KV utilization, because short inter-turn gaps mean the prefix is still on the previous GPU and moving a session costs a KV transfer that also eats the destination's capacity ([vLLM](https://vllm.ai/blog/2026-09-08-vllm-agentx)). Dynamo estimates that without cache-aware routing a follow-up turn has about a $1/N$ chance of landing on its prefix's worker ([Dynamo](https://docs.nvidia.com/dynamo/zh-CN/v1.4.0/digest/agentic-inference)).
- **Workflow-atomic placement.** SAGA (Guo, Wu, Yiu) treats the whole workflow as the schedulable unit on 64 A100s: route to the cache-holding worker if its load is under 0.8, otherwise the least-loaded; idle workers (empty for 100 ms) or imbalance over 2× trigger work stealing, migrating the session's KV with Llumnix; a deadline-based *Agent Fair Share* priority preempts a blocking task after 500 ms and migrates its cache rather than dropping it. It reported 1.64× faster task completion than vLLM with prefix caching and affinity routing, and 99.2% vs 67.3% SLO attainment, at about 30% lower peak throughput ([arXiv 2605.00528](https://arxiv.org/html/2605.00528)). Treating a workflow as one unit is the inference-time cousin of [[Gang and Topology-Aware Scheduling|gang scheduling]].
- **Tool placement too.** Tools run on CPU nodes and their return time decides when the next turn needs a GPU, which is why TAO plans LLM placement and tool readiness together.

## ***Where It Is Now***
---
*As of December 9, 2026: production engines expose program identity and hints, route turns back to their cache and ship one experimental program scheduler. Attained-service ordering, TTL pins and workflow-graph eviction are still research results.*

**NVIDIA Dynamo.** Requests can carry `nvext.agent_hints` ([agent hints docs](https://docs.dynamo.nvidia.com/dynamo/dev/user-guides/agents/agent-hints)):

| Hint | Effect |
|---|---|
| `priority` | Soft priority (higher wins): router queue order, and engine scheduling and eviction on supporting backends |
| `strict_priority` | Router-only tier; a higher tier always goes first |
| `osl` | Expected output length, for load balancing when output-block tracking is on |
| `speculative_prefill` | After a turn ends, prefill the predicted prefix of the next turn to warm the cache before the tool returns |

Dynamo's March 2026 agentic-inference post reports up to 63% lower p50 TTFT from priority tagging under moderate memory pressure and 4× lower p50 TTFT with a custom NeMo Agent Toolkit router, and said self-hosted TTL pinning (`cache_control`) was not supported, with retention left as future work ([Dynamo, Mar 2026](https://docs.nvidia.com/dynamo/zh-CN/v1.4.0/digest/agentic-inference)). Since then Dynamo has added a **ThunderAgent program scheduler** plugin, labeled experimental: it pauses sessions waiting on tools when a worker's KV usage passes 0.95 (draining to 0.80), resumes them under a hysteresis margin, holds idle continuing programs for `session_retention_seconds` (default 1,800), and needs a stable `X-Dynamo-Session-ID` per turn plus a final-turn header. It counts logical tokens, not physical blocks, ignores prefix sharing and offloaded capacity, keeps program state per frontend, and has only been exercised with aggregated vLLM workers ([ThunderAgent in Dynamo](https://docs.nvidia.com/dynamo/user-guides/agents/thunder-agent-program-scheduler)).

**vLLM.** The September 2026 AgentX post tuned for agent traces rather than adding a program scheduler: capping long prefills per step (`--long-prefill-token-threshold`) to stop head-of-line blocking, keeping prompt-end checkpoints each turn plus selective retention for prefixes seen twice, offloading to a Mooncake distributed KV pool, and routing sessions stickily. Its planned work is exactly this note's topic: separate routing for first turns and later turns, **agent hints from harnesses**, **programmable KV cache controls**, and prefetching KV during inter-turn gaps ([vLLM](https://vllm.ai/blog/2026-09-08-vllm-agentx)).

**Research, late 2026.** The open questions have moved from "should the server know about programs" (settled: yes) to how to combine retention, ordering and placement under uncertainty about tool times: TAO's joint tool-and-LLM planning (October), Barter's joint admit-and-reclaim (November), SAGA's workflow-atomic cluster scheduling, and Justitia's finish-time fairness. Agent serving is also the RL training problem: ThunderAgent's rollout results and its adoption in SkyRL show the same scheduler serving both.

## ***Trade-offs & Open Problems***
---
*Every agent-aware decision trades GPU memory held idle against recomputation and queueing, or average completion time against fairness. The hard parts are predicting tool times, trusting client hints, and keeping program state consistent across a fleet.*

| Choice | You get | You pay |
|---|---|---|
| Program-level attained service (PLAS/ATLAS) | Short programs finish fast with no prior knowledge | Long programs wait; needs an aging threshold $\beta$ |
| Pin cache across tool calls (TTL) | No re-prefill, no re-queueing on return | Idle GPU memory; a slow tool's pin is wasted |
| Pause whole programs (ThunderAgent) | No thrashing; finished work stays finished | Paused programs' latency; recompute on resume |
| Workflow-graph eviction (KVFlow) | Near-optimal reuse for fixed workflows | Needs the graph; dynamic agents don't have one |
| Sticky routing | Cache hits without transfers | Load imbalance; needs stealing or migration |
| Workflow-atomic, deadline-driven (SAGA) | High SLO attainment | About 30% lower peak throughput in its tests |
| Client hints (priority, output length) | Cheap information the server can't infer | Hints can be wrong or gamed |

**Open problems:**

- **Tool time is the hidden variable.** Continuum, TAO, SAGA and Barter all predict tool durations from history, and each falls back to defaults when history is thin. Tools are heavy-tailed (a test suite can pass in 2 s or hang for minutes), and the right TTL depends on memory pressure that changes every second.
- **Trust.** Hints and session IDs come from clients. A tenant that labels every call high priority, or splits one program into many sessions, gets around both ordering and fairness. As with fairness headers in [[Fair LLM Serving#Where It Is Now|Fair LLM Serving]], identity has to come from authentication, and hints need per-tenant budgets, the job of [[Rate Limiting]].
- **Speed vs fairness.** Attained-service scheduling minimizes mean completion time by making long programs wait; finish-time fairness (Justitia) bounds how late any agent can be. Combining program-aware speed with tenant-level isolation across a shared fleet has no standard answer.
- **Program state across replicas.** Dynamo's ThunderAgent plugin keeps program state per frontend; SAGA uses a global coordinator; ThunderAgent shares one waiting queue. A program table is now distributed state that needs failover and consistency like any other control plane ([[Cluster Metadata and Routing]]).
- **The cache as a distributed cache.** Retention, offload tiers and admission for multi-hour sessions turn the KV pool into a cluster-wide cache with its own stampedes and collapse modes, the subject of [[KV Cache Serving as a Distributed Cache]].
- **Evaluation.** Gains depend heavily on trace shape: TAO is slower than ThunderAgent in some settings, SAGA evaluates one model, and Autellix's headline is against plain vLLM. Agent traces with real tool-time distributions (AgentX, SWE-bench replays) are only now becoming the common benchmark.

## ***Resources***
---
*Start with InferCept's waste model and Autellix's PLAS for the two core decisions, then Continuum and ThunderAgent for state, and the Dynamo and vLLM pages for what has shipped.*

**Papers**
- Abhyankar, He, Srivatsa, Zhang, Zhang, [InferCept: Efficient Intercept Support for Augmented LLM Inference](https://arxiv.org/pdf/2402.01869), ICML 2024.
- Lin et al., [Parrot: Efficient Serving of LLM-based Applications with Semantic Variable](https://www.usenix.org/conference/osdi24/presentation/lin-chaofan), OSDI 2024 ([arXiv](https://arxiv.org/abs/2405.19888)).
- Tan et al., [Teola: Towards End-to-End Optimization of LLM-based Applications](https://arxiv.org/html/2407.00326v3), 2024.
- Luo et al., [Autellix: An Efficient Serving Engine for LLM Agents as General Programs](https://arxiv.org/html/2502.13965), 2025; NSDI 2026 as [Agentix](https://www.usenix.org/system/files/conference/nsdi26/nsdi26spring_luo_prepub.pdf).
- Pan et al., [KVFlow: Efficient Prefix Caching for Accelerating LLM-Based Multi-Agent Workflows](https://arxiv.org/html/2507.07400v1), NeurIPS 2025.
- Li et al., [Continuum: Efficient and Robust Multi-Turn LLM Agent Scheduling with KV Cache Time-to-Live](https://arxiv.org/abs/2511.02230), 2025 to 2026.
- Kang et al., [ThunderAgent: A Fast, Simple, and Program-Aware Agentic Inference System](https://arxiv.org/html/2602.13692), ICML 2026.
- Yang et al., [Justitia](https://arxiv.org/pdf/2510.17015), 2026 (agent fairness; see [[Fair LLM Serving]]).
- Guo, Wu, Yiu, [SAGA: Workflow-Atomic Scheduling for AI Agent Inference on GPU Clusters](https://arxiv.org/html/2605.00528), 2026.
- Li, Ye, Ge, Lin, Ye, [TAO: Tool-Aware Joint Scheduling for LLM-Based Agentic Serving](https://arxiv.org/html/2610.37230), October 2026.
- Yao, Mo, Wu, Li, [Barter: Trading KV Retention for Workflow Progress in Tool-Interleaved LLM Serving](https://arxiv.org/html/2611.36233), November 2026.

**Production**
- NVIDIA Dynamo, [Agent hints](https://docs.dynamo.nvidia.com/dynamo/dev/user-guides/agents/agent-hints), [agentic inference post (Mar 2026)](https://docs.nvidia.com/dynamo/zh-CN/v1.4.0/digest/agentic-inference) and [ThunderAgent program scheduler](https://docs.nvidia.com/dynamo/user-guides/agents/thunder-agent-program-scheduler).
- vLLM, [vLLM x AgentX: Optimizing for Real-World Agentic Serving](https://vllm.ai/blog/2026-09-08-vllm-agentx), Sep 2026.

## ***Related Notes***
---
*This note is the program-level layer on top of LLM serving; fairness between agents and tenants lives in Fair LLM Serving, and the agent side of the loop lives in the AI & ML notes.*

- [[Fair LLM Serving]] — Fairness between tenants and agents, including Justitia's KV token-time and finish-time ordering.
- [[LLM Serving]] — Continuous batching, prefix caching, cache-aware routing and disaggregation, the machinery these schedulers drive.
- [[KV Cache]] — The state whose retention across tool calls is the core decision here.
- [[Context Engineering and Agent Memory]] — The client side: stable, append-only prompts that keep the prefix cacheable.
- [[Tool Use and MCP]] — The tool-call loop that creates the pauses.
- [[Queueing Theory for Systems]] — Size-based scheduling, SRPT and why short-first lowers mean response time.
- [[Leases and Fencing]] — A TTL pin is a lease on GPU memory.
- [[Caching and Invalidation]] — Eviction policies; KVFlow is reuse-distance eviction made computable.
- [[Gang and Topology-Aware Scheduling]] — Scheduling a group as one unit, the training-side analogue of workflow-atomic scheduling.
- [[Cluster Scheduling]] — Placement and preemption for whole jobs.
- [[Reliability Patterns]] — Admission control and shedding; pausing programs is shedding at program granularity.
- [[Cluster Metadata and Routing]] — Where program tables and session affinity become distributed state.
- [[Tail Latency and Hedging]] — Per-turn delays compound into tail completion times.
- [[KV Cache Serving as a Distributed Cache]] — Planned: the KV pool as a cluster-wide cache for agent sessions.
- [[Rate Limiting]] — Planned: per-tenant budgets, including for hints and priorities.
- [[Resource Fairness]] — Max-min fairness and fair queuing behind the fairness side of agent scheduling.
- [[Coding Agents]] — The long tool-call chains of coding harnesses, one of the main workloads being scheduled.
