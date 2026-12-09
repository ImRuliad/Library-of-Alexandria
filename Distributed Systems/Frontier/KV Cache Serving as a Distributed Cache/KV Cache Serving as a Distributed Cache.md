---
tags:
  - distributed-systems
  - frontier
  - caching
  - kv-cache
  - llm-serving
  - prefix-caching
  - load-balancing
  - metastable-failure
  - admission-control
status: complete
sources:
  - https://usenix.org/system/files/fast25-qin.pdf
  - https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html
  - https://arxiv.org/html/2407.00023v2
  - https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/router/router-design
  - https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference
  - https://research.ibm.com/publications/where-the-blocks-live-tier-aware-kv-cache-routing-for-vllm-at-scale
  - https://docs.vllm.ai/en/stable/design/v1/prefix_caching.html
  - https://osv.dev/vulnerability/GHSA-rm76-4mrf-v9r8
  - https://lmsys.org/blog/2025-09-10-sglang-hicache
  - https://arxiv.org/html/2511.02230v2
  - https://arxiv.org/pdf/2611.13412
  - https://arxiv.org/pdf/2611.02543
  - https://arxiv.org/pdf/2611.08902
  - https://arxiv.org/pdf/2610.08378
  - https://www.amd.com/en/developer/resources/technical-articles/2026/rebuilding-agentic-ai-for-amd-gpu.html
  - https://arxiv.org/html/2409.20002v5
  - https://arxiv.org/abs/2405.16444
  - https://platform.claude.com/docs/en/build-with-claude/prompt-caching
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Is Being Cached|What Is Being Cached]]
    - [[#Content-Addressed Block Keys|Content-Addressed Block Keys]]
    - [[#An Unusual Cache|An Unusual Cache]]
    - [[#Locality Versus Load|Locality Versus Load]]
    - [[#Closed-Loop Demand|Closed-Loop Demand]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Global Index|The Global Index]]
    - [[#Routing With a Cost Function|Routing With a Cost Function]]
    - [[#Hot Prefixes and Replication|Hot Prefixes and Replication]]
    - [[#The Shared Pool and Its Tiers|The Shared Pool and Its Tiers]]
    - [[#Eviction, Retention and TTLs|Eviction, Retention and TTLs]]
    - [[#Metastable Collapse and KV-Pool Admission|Metastable Collapse and KV-Pool Admission]]
    - [[#Isolation and Side Channels|Isolation and Side Channels]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Once an LLM service runs on more than one GPU, its prefix cache stops being a memory-management detail and becomes a distributed cache: entries have locations, a router must know where they live, hot entries need replicas, cold ones move to slower tiers, and a burst can push the whole thing into a stable bad state. This note covers that cluster-level view; the per-GPU mechanics are in [[KV Cache]], [[PagedAttention]] and [[LLM Serving]].*

- **The cached object.** The attention keys and values a model computed for a prompt prefix. Reusing them skips prefill, the expensive part of a long-context request. Entries are large (Mooncake's paper works with about 320 KB per token, so a 128K-token context of LLaMA3-70B is about 40 GB), immutable once written, and valid only for the exact token sequence before them ([Qin et al., FAST 2025](https://usenix.org/system/files/fast25-qin.pdf)).
- **Keys are content hashes chained through the prefix.** Each fixed-size block's key hashes its parent's key, its own tokens and extra identity (adapter, image, tenant salt). So a hit on block $i$ implies a hit on every block before it, and "longest cached prefix" is a walk down a chain of keys ([vLLM docs](https://docs.vllm.ai/en/stable/design/v1/prefix_caching.html)).
- **It is an unusual cache.** Nothing ever invalidates an entry (no source of truth changes under it), so the classic [[Caching and Invalidation]] problems vanish. The hard parts move elsewhere: *placement* (which GPU holds which prefix), *routing* (cache locality against load), *capacity* (pooling DRAM and SSD across machines), *retention* (agents pause between turns) and *isolation* (cache timing leaks prompts).
- **Routing is the central decision.** Preble's rule: send a request to the GPU with its longest cached prefix only when the reused part is longer than the new part; otherwise pick the GPU with the lowest combined load, eviction and prefill cost ([Srivatsa et al., ICLR 2025](https://arxiv.org/html/2407.00023v2)). Mooncake's global cache-aware scheduler cut average TTFT to 3.07 s, against 3.58 s with local cache awareness and 5.27 s with plain load balancing.
- **The index is an eventually consistent replica of engine state.** Workers publish `BlockStored`/`BlockRemoved` events; routers fold them into a radix tree and resync from a snapshot when they detect a gap in event IDs ([NVIDIA Dynamo](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/router/router-design); [Red Hat on llm-d](https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference)).
- **Where it is now (Dec 2026).** Shared KV pools (Mooncake Store, SGLang HiCache, Dynamo's block manager, LMCache) and tier-aware routers are standard. The frontier is agent traffic: three November 2026 preprints show a short burst can trap a prefix-cached server in a state where nearly every turn misses, and that admission by session count does not reliably get it out, while bounding the admitted KV working set does ([Huang and Liu](https://arxiv.org/pdf/2611.13412); [Lu et al.](https://arxiv.org/pdf/2611.02543); [Valse and Jannesari](https://arxiv.org/pdf/2611.08902)).

## ***The Problem***
---
*A long prompt costs a lot to process and almost all of it repeats on the next call. Keeping that work on one GPU is easy; keeping it findable, affordable and stable across a fleet is a distributed caching problem with numbers no web cache has had to face.*

An agent resends its whole conversation on every call. On Terminal-Bench prompts the median length was 25.6K tokens and 98.2% of each prompt's tokens repeated the previous call ([Lu et al., Nov 2026](https://arxiv.org/pdf/2611.02543)). Recomputing that prefix every turn wastes most of the GPU; reusing it cuts time to first token (TTFT) by several times. The obstacles appear as soon as there is more than one engine:

| Obstacle | Why it bites | Where it is handled |
|---|---|---|
| The cache is local to a GPU | A turn routed to another engine finds nothing and recomputes | [[#The Global Index\|Global index]], [[#Routing With a Cost Function\|routing]] |
| One prefix is everyone's | A shared system prompt or document makes one engine a [[Hot Keys and Cache Stampedes\|hot key]] | [[#Hot Prefixes and Replication\|Replication]] |
| HBM is small | Mooncake found a ~3M-token local cache (about 1 TB DRAM) stays under half the achievable hit rate; near-full hit rate needs ~50M tokens, about 20 nodes' DRAM ([Qin et al.](https://usenix.org/system/files/fast25-qin.pdf)) | [[#The Shared Pool and Its Tiers\|Pooled tiers]] |
| Agents go quiet between turns | A tool call can last seconds to minutes; LRU evicts the session's prefix just before it returns | [[#Eviction, Retention and TTLs\|Retention and TTLs]] |
| Slow service raises demand | In a closed loop, slower turns keep more sessions alive, which needs more cache, which slows turns further | [[#Metastable Collapse and KV-Pool Admission\|Admission]] |
| Sharing is observable | A hit is faster than a miss, so timing reveals what other users sent | [[#Isolation and Side Channels\|Isolation]] |

## ***Foundations***
---
*Five ideas carry the rest of the note: what a KV block is, how it is named, how this cache differs from a database cache, the locality-versus-load choice, and why agent traffic is closed-loop.*

#### **What Is Being Cached**

During prefill a transformer computes, for every token and every layer, a key vector and a value vector; decode then reads them for every new token (details in [[KV Cache]]). Engines store them in fixed-size blocks so memory can be paged ([[PagedAttention]]). Three properties matter for distribution:

- **Size.** Hundreds of KB per token for large dense models, so a long context is gigabytes. Mooncake's transfer engine moves 40 GB at 87 GB/s over 4×200 Gbps RDMA NICs and 190 GB/s over 8×400 Gbps, about 2.4× and 4.6× TCP, and the authors recommend at least 100 Gbps per node ([Qin et al.](https://usenix.org/system/files/fast25-qin.pdf); see [[RDMA and Datacenter Transports]]).
- **Immutability.** A block computed for a given prefix under given weights never changes. Mooncake Store states that once written an object stays unchanged until removal, and that `Get` "always return[s] correct and complete data" ([Mooncake Store docs](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html)).
- **Prefix dependence.** A block's contents depend on every token before it, not only its own tokens. The same paragraph at a different position in a different prompt has different keys and values. That is why reuse is by *prefix*, and why reusing non-prefix chunks needs approximation: CacheBlend reuses cached chunks for retrieval-augmented prompts by recomputing "a small subset of tokens", for 2.2–3.3× lower TTFT than full recompute ([Yao et al., arXiv 2405.16444](https://arxiv.org/abs/2405.16444)).

#### **Content-Addressed Block Keys**

Blocks are named by what they contain, chained through the prefix. With block size $B$, tokens $t$ and extra identity $x$:

$$k_i = H\big(k_{i-1},\ (t_{iB}, \dots, t_{iB+B-1}),\ x_i\big), \qquad k_{-1} = \text{seed}$$

*In plain words:* block $i$'s key covers its own tokens and, through $k_{i-1}$, every token before it. Two requests share block $i$'s key only if they share the whole prefix through block $i$ (barring a hash collision). vLLM's extra identity $x$ holds LoRA adapter IDs, image hashes for multimodal tokens, and an optional `cache_salt` injected into the first block "so only requests with the same salt can share those blocks" ([vLLM docs](https://docs.vllm.ai/en/stable/design/v1/prefix_caching.html)). Only full blocks are cached.

*Worked example* (block size 4). Prompt A = `[sys sys sys sys | doc doc doc doc | q1 q1 q1 q1]` gives keys $k_0, k_1, k_2^A$. Prompt B = `[sys sys sys sys | doc doc doc doc | q2 q2 q2 q2]` gives $k_0, k_1, k_2^B$. Looking B up walks $k_0$ (hit), $k_1$ (hit), $k_2^B$ (miss): eight tokens reused, four computed. Prompt C = `[doc doc doc doc | ...]` starts with a different first block, so even its `doc` block has a different key; nothing is reused.

Consequences for a distributed system:

- **No coordination to agree on names.** Any engine, router or storage node can compute the key from tokens alone, as long as all use the same hash function, block size and serialization. vLLM's default `sha256` pickles its input and "may not be reproducible across Python or vLLM versions"; `sha256_cbor` exists for "reproducible, cross-language hashes", which a pool shared across engines needs ([vLLM docs](https://docs.vllm.ai/en/stable/design/v1/prefix_caching.html)). Dynamo's router likewise warns Python engines that use `hash()` to set `PYTHONHASHSEED=0` ([Dynamo router design](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/router/router-design)).
- **A collision is a correctness bug, not a miss.** In Python 3.12 `hash(None)` became a predictable constant, so crafted prompts could make vLLM reuse another prompt's cached blocks; fixed in vLLM 0.7.2 (CVE-2025-25183, CVSS 2.6, Feb 2025) ([GHSA-rm76-4mrf-v9r8](https://osv.dev/vulnerability/GHSA-rm76-4mrf-v9r8)). Since v0.11 the default is SHA-256; vLLM warns that faster non-cryptographic hashes "can cause undefined behavior or even leak private information in multi-tenant environments."
- **Model identity must be in the key or the namespace.** Weights change the values for the same tokens, so a pool shared across model versions needs the version in $x$ or separate namespaces. Mooncake Store routes objects by `hash(tenant, key)` ([Mooncake Store docs](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html)).

#### **An Unusual Cache**

| Property | Classic cache (memcache, TAO) | KV prefix cache |
|---|---|---|
| Source of truth | A database whose rows change | None: the value is a pure function of (weights, prefix) |
| Invalidation | The hard problem ([[Caching and Invalidation]]) | Never needed while weights are fixed |
| Entry size | Bytes to KB | MB to GB per prefix |
| Miss cost | One database read, milliseconds | Prefill: seconds of GPU time for long contexts |
| Lookup | Exact key | Longest prefix match over a chain of keys |
| Where entries live | Cache servers chosen by hash | Wherever the request ran, plus pools; placement is a scheduling decision |
| Consumer | Any client | Only the engine that runs the request; data must be in its HBM before compute |

The last row is the root of everything below. In a web cache the client fetches the value from wherever it lives. Here the computation must run where the value is, or pay to move gigabytes first. So the cache and the scheduler cannot be separate systems: choosing an engine *is* choosing which cache to hit. This is [[Locality-Aware Data Placement]] with compute that cannot be moved cheaply to the data except by moving the data.

#### **Locality Versus Load**

Sending every request with a shared prefix to the engine that holds it maximizes reuse and creates a hot spot; spreading requests evenly balances load and recomputes the prefix everywhere. Preble's E2 rule states the trade-off as a comparison of work ([Srivatsa et al., ICLR 2025](https://arxiv.org/html/2407.00023v2)):

$$\text{exploit (go to GPU with longest match)} \iff m > n - m$$

where $n$ is the prompt length and $m$ the longest cached match anywhere. *In plain words:* follow the cache only when the recomputation it saves is larger than the new computation the request brings. Otherwise *explore*: pick the GPU minimizing $L_i + M_i + P_i$, its recent load (over a 3-minute window), the cost of evicting cached data to make room, and the prefill cost of the request's uncached tokens there.

*Worked example.* A 10,000-token prompt whose first 7,000 tokens are cached on GPU 1: $7{,}000 > 3{,}000$, so it goes to GPU 1. If only 4,000 tokens are cached ($4{,}000 < 6{,}000$), the request goes to whichever GPU has the lowest load-plus-eviction-plus-prefill cost, which may be GPU 1 anyway if it is lightly loaded, or another GPU, which then caches the prefix too.

#### **Closed-Loop Demand**

Chat and agent sessions are closed loops: a session sends its next turn only after the last one returns and the user or tool has taken its time. By Little's law the number of sessions in the system is ([Huang and Liu, Nov 2026](https://arxiv.org/pdf/2611.13412); see [[Queueing Theory for Systems]])

$$N = \lambda\, T\, (Z + R)$$

with $\lambda$ session arrivals per second, $T$ turns per session, $Z$ think or tool time per turn and $R$ response time per turn. *In plain words:* if responses slow down, more sessions are alive at once, and each alive session needs its prefix resident to stay fast.

*Worked example.* $\lambda = 0.01$/s, $T = 20$ turns, $Z = 10$ s. With cache hits, $R = 5$ s and $N = 0.01 \times 20 \times 15 = 3$ sessions; at 30K tokens each that is 90K tokens of KV, which fits a 200K-token pool. If a burst pushes $R$ to 60 s (misses), $N = 0.01 \times 20 \times 70 = 14$ sessions needing 420K tokens. The pool can no longer hold them, LRU evicts each prefix before its next turn, every turn misses, and $R$ stays at 60 s. The burst is gone but the overload it caused sustains itself. (Illustrative numbers; the measured version is in [[#Metastable Collapse and KV-Pool Admission|Metastable Collapse]].)

## ***How We Got Here***
---
*Prefix caching started inside one engine, became a cluster-wide pool when Moonshot AI built Kimi's serving around it, and then turned into an infrastructure layer of routers, event streams and storage tiers. Agent traffic in 2025–26 exposed retention, stability and isolation as the open problems.*

```mermaid
timeline
    title KV cache serving becomes a distributed cache
    2023 to 2024 : Paged KV blocks and per-engine prefix caches : vLLM and SGLang
    2024 : Mooncake KV-centric serving for Kimi : Preble distributed prompt scheduling : CacheBlend non-prefix reuse : Timing side channels disclosed
    2025 : Mooncake at FAST : Prefix-cache hash collision CVE in vLLM : llm-d launches : SGLang HiCache with Mooncake and 3FS : Continuum TTL for agent tool calls
    2026 : Dynamo 1.0 with KV-aware router : AMD and Moonshot UMBP pool : llm-d tier-aware routing : HBF placement study : Metastable collapse preprints
```

| When | Step | What it added | Source |
|---|---|---|---|
| 2023–24 | Paged blocks and per-engine prefix caches | Fixed-size blocks that can be hashed, shared and moved | [[PagedAttention]], [[KV Cache]] |
| Jun 2024 (FAST, Feb 2025) | **Mooncake** | Separate prefill and decode clusters around a pooled cache from spare CPU DRAM and SSD; a global scheduler (Conductor) that estimates TTFT per instance including transfer; hot-block replication. Production across "thousands of nodes", over 100 billion tokens a day; 115% and 107% more requests on A800 and H800 clusters than the previous vLLM-based system | [Qin et al.](https://usenix.org/system/files/fast25-qin.pdf) |
| Jul 2024 (ICLR 2025) | **Preble** | First distributed prompt scheduler for prefix sharing: global radix tree, E2 rule, hot-prefix autoscaling. 1.5–14.5× lower average and 2–10× lower p99 latency than round-robin SGLang | [Srivatsa et al.](https://arxiv.org/html/2407.00023v2) |
| May 2024 | **CacheBlend** | Reuse of non-prefix chunks with selective recompute | [Yao et al.](https://arxiv.org/abs/2405.16444) |
| Sep 2024 | **Timing side channels** | Prefix-cache hits leak prompts across users; disclosed to SGLang, OpenAI and Anthropic | [Song et al.](https://arxiv.org/html/2409.20002v5) |
| Feb 2025 | **CVE-2025-25183** | Predictable block hashes allowed cross-prompt cache reuse in vLLM | [GHSA-rm76-4mrf-v9r8](https://osv.dev/vulnerability/GHSA-rm76-4mrf-v9r8) |
| 2025 | **Infrastructure layer** | llm-d (May) with event-driven prefix-aware routing (Oct write-up); SGLang HiCache (Sep) with pluggable Mooncake, 3FS and NIXL storage; LMCache across engines | [Red Hat](https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference); [LMSYS](https://lmsys.org/blog/2025-09-10-sglang-hicache); [[LLM Serving]] |
| Nov–Dec 2025 | **Continuum** | Pin an agent's cache for a chosen TTL across a tool call | [Li et al.](https://arxiv.org/html/2511.02230v2) |
| 2026 | **Tiers, stability, hardware** | Dynamo 1.0 (Mar) and its tier-weighted router; AMD and Moonshot's UMBP pool (Jul); llm-d tier-aware routing (Oct); Lachesis on high-bandwidth flash (Oct); three metastability preprints (Nov) | See [[#Where It Is Now\|Where It Is Now]] |

The arc mirrors database buffer management. A single engine's prefix cache is a buffer pool; Mooncake's pool is a page server shared by many compute nodes, the same move [[Disaggregated Systems]] describe for storage; and the 2026 problems (admission, thrashing, fairness of eviction) are the ones operating systems met when virtual memory first thrashed.

## ***How It Works***
---
*A production deployment has five parts: block keys every component can compute, an index of which engine and tier holds which blocks, a router that scores engines by reuse and load, a shared pool with tiers and leases, and policies that decide what to keep and whom to admit. Isolation cuts across all of them.*

#### **The Global Index**

The router needs a map from block key to the engines (and tiers) that hold it. Engines own the truth, because only they allocate and evict blocks; the index is a replica fed by an event stream, the same pattern as [[Change Data Capture]] feeding a [[Materialized Views and Derived Data|derived view]].

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router (radix-tree index)
    participant W1 as Engine W1
    participant W2 as Engine W2
    W1-->>R: event 41 BlockStored(k0,k1,k2)
    W2-->>R: event 17 BlockStored(k0)
    C->>R: Prompt with keys k0 k1 k2 k3
    Note over R: W1 matches 3 blocks, W2 matches 1, then add load
    R->>W1: Route request
    W1-->>R: event 42 BlockStored(k3)
    W1-->>R: event 44 BlockRemoved(k1)
    Note over R: Gap, 43 missing, so reset W1 and ask for a snapshot
    R->>W1: Request full state
    W1-->>R: Snapshot of resident blocks
```

How the two main open-source routers build it:

- **NVIDIA Dynamo.** Workers publish events "fire-and-forget" over NATS Core or ZMQ, with monotonically increasing event IDs per worker. The indexer is a radix tree whose nodes record which workers hold the block; a concurrent version serializes each worker's events on a sticky thread while lookups run in parallel. If an event arrives with `event_id > last_id + 1` the router resets that worker and requests a snapshot; a new worker's state is dumped and ingested; a removed worker's blocks are dropped. Without events (`--no-router-kv-events`) the router falls back to *approximate* mode, recording its own routing decisions and expiring them by TTL. Multiple router replicas can share active-load estimates (`--router-replica-sync`), but this "does not sync prefix-cache state," its queue drops the newest event when full, and stale entries expire after 300 s by default ([Dynamo router design](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/router/router-design)).
- **llm-d.** vLLM pods publish `BlockStored` and `BlockRemoved` over ZMQ on topic `kv@pod-id@model`; events from one pod are processed in order; the index (`kvblock.Index`) is an in-memory two-level LRU mapping block hashes to pods, and the scorer ranks pods by the longest run of consecutive matching blocks from the start of the prompt ([Red Hat, Oct 2025](https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference)). In 2026 the events also report which tier (GPU, CPU, shared storage) holds each block, because otherwise "offloaded blocks become invisible to routing, requests land on cold engines, and tail TTFT erupts" ([Ye, Bak et al., PyTorch Conference, Oct 2026](https://research.ibm.com/publications/where-the-blocks-live-tier-aware-kv-cache-routing-for-vllm-at-scale)).

What consistency does the index need? Very little, and that is why eventual consistency works. A stale entry only costs performance: the router may pick an engine that just evicted the prefix (a miss and a recompute) or miss an engine that just cached it (lost reuse). Correctness never depends on the index, because the engine looks up its own cache and computes whatever is missing. The design question is how stale is too stale, which is why both routers resync on gaps rather than trusting a lossy stream forever.

#### **Routing With a Cost Function**

Every serious router turns the locality-versus-load trade into a number per engine:

| System | Score per engine | Notes |
|---|---|---|
| Preble | $L_i + M_i + P_i$ when exploring; longest match when $m > n-m$ | Load window 3 min; [Srivatsa et al.](https://arxiv.org/html/2407.00023v2) |
| Mooncake Conductor | Estimated TTFT = KV transfer time + queue time + prefill time; reject with HTTP 429 if the SLO can't be met | [Qin et al.](https://usenix.org/system/files/fast25-qin.pdf) |
| Dynamo (v1.4 docs) | $\text{scale} \times \text{adjusted prefill blocks} + \text{potential decode blocks} + w \times \text{active requests}$ | Overlap credit per tier; optional softmax sampling with a temperature |
| llm-d | Longest consecutive prefix match, weighted by tier, combined with load scorers | "A CPU hit beats a cold engine" ([IBM](https://research.ibm.com/publications/where-the-blocks-live-tier-aware-kv-cache-routing-for-vllm-at-scale)) |

Dynamo's adjusted prefill subtracts each tier's overlap with its own weight ([Dynamo router design](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/router/router-design)):

$$\text{adj} = \max\!\big(0,\ P - c\,O_{\text{gpu}} - w_h O_{\text{host}} - w_d O_{\text{disk}} - w_s O_{\text{shared}}\big)$$

where $P$ is the engine's active prefill blocks plus the request's input blocks, $O$ the matched blocks in each tier, $c$ the device overlap credit (decayed when the engine already has excess prefill load) and $w$ per-tier hit weights. *In plain words:* a cached block counts as work the engine will not have to do, and a block in host memory or on disk counts for less than one already in GPU memory, because it still has to be loaded.

*Worked example* (illustrative values; prefill scale 1, credit 1, active-request weight 0, so cost = adjusted prefill + potential decode blocks, where potential decode = the request's input blocks + the engine's active decode blocks). A 10-block request arrives:

| Engine | Active prefill | Active decode | GPU overlap | Adjusted prefill | Potential decode | Cost |
|---|---|---|---|---|---|---|
| A | 6 | 12 | 8 | $\max(0, 16-8) = 8$ | $10+12 = 22$ | 30 |
| B | 0 | 4 | 0 | 10 | 14 | **24** |
| C | 2 | 8 | 4 | 8 | 18 | 26 |

Engine A holds most of the prefix but is busy, so the idle engine B wins and recomputes. Raise the credit or lower A's decode load and A wins. Tuning these weights is tuning where the system sits between a pure cache-affinity router and a pure load balancer.

Measured value of getting this right: Mooncake's global cache-aware scheduling gave 3.07 s average TTFT against 3.58 s local cache-aware, 5.27 s load balancing and 19.65 s random ([Qin et al.](https://usenix.org/system/files/fast25-qin.pdf)). A Red Hat test of llm-d's precise routing reported 87.4% hits (4,176 of 4,776 queries) and 340 ms warm-hit TTFT against 2,850 ms cold, with 99.92% of traffic landing on one pod; the article gives little workload detail, and that concentration is exactly the hot-spot risk the next section is about ([Red Hat](https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference)).

#### **Hot Prefixes and Replication**

A system prompt used by every request is a [[Hot Keys and Cache Stampedes|hot key]]: pure affinity routing sends everything to one engine. Two answers:

- **Replicate on demand.** Mooncake lets Conductor send a request to a less-loaded instance when fetching the cache is faster than recomputing it; the target pulls the blocks and keeps a local copy. In the conversation and tool-and-agent traces, the top hot keys ended up replicated on nearly every prefill instance ([Qin et al.](https://usenix.org/system/files/fast25-qin.pdf)). Preble replicates a hot prefix onto more GPUs when queueing still grows after rebalancing ([Srivatsa et al.](https://arxiv.org/html/2407.00023v2)).
- **Make the hot prefix cheap everywhere.** A shared pool (next section) turns "not on this GPU" into "a fetch from host or remote memory" instead of a recompute, which flattens the penalty for spreading load.

Replication costs capacity, so the cache holds fewer distinct prefixes. With no invalidation there is no replica-consistency cost, which is why hot-prefix replication is far easier than hot-key replication in a mutable store ([[Replication]], [[Auto-Sharding]]).

A cold-start stampede still exists. Anthropic's API notes that "a cache entry only becomes available after the first response starts," so parallel requests with the same new prefix all miss; the advice is to wait for the first response before sending the rest ([Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). That is request coalescing done by the client.

#### **The Shared Pool and Its Tiers**

```mermaid
flowchart TB
    subgraph E1["Engine 1"]
        H1["GPU HBM blocks"] --> D1["Host DRAM tier"]
    end
    subgraph E2["Engine 2"]
        H2["GPU HBM blocks"] --> D2["Host DRAM tier"]
    end
    subgraph POOL["Cluster KV pool"]
        M["Metadata master (leader elected via etcd)"]
        S1["DRAM segments from many nodes"]
        S2["SSD or shared storage"]
        S1 --> S2
    end
    D1 -- "put / get over RDMA" --> S1
    D2 -- "put / get over RDMA" --> S1
    D1 -. "metadata: where is key k" .-> M
    D2 -. "metadata" .-> M
    RT["Router"] -. "tier-aware index from KV events" .-> E1
    RT -. "events" .-> E2
```

**Mooncake Store** is the most fully documented pool and reads like a classic distributed cache with an object-store control plane ([Mooncake Store docs](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html)):

- **Control and data planes split.** A master tracks segments, allocators and replica state; it "does not take over any data flow." Clients move bytes directly with zero-copy RDMA transfers.
- **Two-phase writes.** `PutStart` returns replica locations, the client transfers, then `PutEnd` commits or `PutRevoke` cancels. Writes that never finish are cleaned up by timeouts (30 s before preemption, 10 min before space is reclaimed), the usual answer to clients that die mid-write.
- **Replicas** of a whole object can be placed on several segments to spread reads, with allocation strategies such as `random`, `free_ratio_first` and `local_first`.
- **Eviction by watermark.** At 90% full (or when a `PutStart` cannot allocate) it evicts 5% of objects, skipping objects under an active read lease (10 s default, extended on reads) or a hard pin; soft-pinned objects (30 min default TTL, up to 7 days) go only as a last resort. These are [[Leases and Fencing|leases]] used to protect readers in flight, not ownership.
- **HA.** One master by default, a single point of failure; in HA mode masters "use etcd to elect a leader," and a new leader must restore state from snapshots and an op log before serving ([[Coordination Services]]). Requests can fail during election and recovery; since the data is a cache, a failure degrades to recompute.
- **Tiers.** DRAM contributed by clients, asynchronous offload to local SSD, and shared NVMe or file-system backends.

**SGLang HiCache** is the engine-side view: a radix tree acting as a page table over GPU and host memory, plus pluggable storage (Mooncake, 3FS, NIXL, or a file) that only needs `get`, `exist` and `set`. Write policies mirror the classic ones: *write-through* ("strongest caching benefits if bandwidth permits"), *write-through-selective* (only blocks with enough hits) and *write-back*. Prefetch from storage can be best-effort, time-boxed so it never delays scheduling, or staged. Reported results: up to 6× throughput and 80% lower TTFT; a coding-agent deployment on 3FS raised its hit rate from 40% to 80% and halved average TTFT ([LMSYS, Sep 2025](https://lmsys.org/blog/2025-09-10-sglang-hicache)).

The pool only pays if loading beats recomputing. Mooncake estimates the minimum loading bandwidth for an 8192-token prefix at about 6 GB/s on an 8×A800 machine and 19 GB/s on 8×H800 ([Qin et al.](https://usenix.org/system/files/fast25-qin.pdf)): faster GPUs recompute faster, so they need faster networks for caching to stay worthwhile.

#### **Eviction, Retention and TTLs**

Inside an engine eviction is LRU with a twist: vLLM frees a request's blocks to the tail of the free queue in reverse order, so the last block (which hashes the most tokens and is least likely to be shared) is evicted first ([vLLM docs](https://docs.vllm.ai/en/stable/design/v1/prefix_caching.html)). Plain LRU is wrong for agents, whose next turn arrives after a tool call of unknown length. Three answers:

- **Pin for a computed TTL.** Continuum keeps a finished request's cache in GPU memory when it emitted a tool call, for the TTL that maximizes expected benefit (avoided reload and queueing) minus the cost of occupying memory, using the empirical distribution of past tool durations. Reported: 1.12–3.66× lower delay and 1.10–3.22× higher throughput, up to 8.18× lower delay on SWE-agent traces ([Li et al., arXiv 2511.02230](https://arxiv.org/html/2511.02230v2)).
- **Place by lifetime.** Lachesis uses the fact that an agent harness discards context in groups whose lifetimes are known up front: short-lived segments go to HBM and long-lived ones to high-bandwidth flash (HBF), stacked NAND with HBM-class read bandwidth and limited write endurance. In simulation it reports 7.61–9.16× throughput and 1.20–4.17× longer flash life than HBM-first placement ([Yang et al., Oct 2026](https://arxiv.org/pdf/2610.08378)).
- **Sell the TTL.** Anthropic's API exposes retention as a priced lease: entries live 5 minutes by default (refreshed for free on each hit) or 1 hour on request; writes cost 1.25× (5 min) or 2× (1 h) the base input price and reads 0.1× for most models; entries are written only at explicit breakpoints and a lookup walks back at most 20 positions ([Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). The client, which knows when the next turn comes, chooses the retention, and pays for it.

#### **Metastable Collapse and KV-Pool Admission**

The worked example under [[#Closed-Loop Demand|Closed-Loop Demand]] is a [[Reliability Patterns|metastable failure]]: a trigger (a burst) moves the system into a bad state that sustains itself after the trigger ends, through a feedback loop (slow turns → more live sessions → larger working set → evictions → misses → slower turns). In November 2026 three independent preprints measured it:

```mermaid
flowchart LR
    B["Burst of new sessions"] --> S["Slower turns (higher R)"]
    S --> N["More live sessions (N = λT(Z+R))"]
    N --> W["KV working set exceeds pool"]
    W --> E["Prefixes evicted before next turn"]
    E --> M["Turns miss and recompute"]
    M --> S
```

| Preprint | Setup | What they found | What got out of it |
|---|---|---|---|
| **Bursts That Outlast Themselves** (Huang, Liu) | Qwen3-8B on vLLM, paired burst/no-burst runs; also SGLang and Qwen3-32B | Hit ratio ~0.95 healthy, ~0.10–0.12 degraded; throughput ~0.4 vs up to 1.27 turns/s; backlog 109–175 sessions. 9 of 12 pairs degraded only with the burst. No collapse with prefix caching off. 128 GiB CPU offload only delayed it (4 of 6 still collapsed) | Admission-only cap: 2 of 8 recovered. A **budgeter** bounding admitted sessions' resident KV demand (thresholds 0.75 and 0.95 of the pool) plus parking: 17 of 17 recovered, hit ratio back to 0.92–0.97; active from the start, 0 collapses |
| **When Cache Pressure Becomes a Trap** (Lu, Zhou, Ustiugov, Lin) | Qwen3.6-35B-A3B on SGLang, prefill/decode disaggregated, H100 and H200 | A 10-minute surge cut goodput ~88% over the next hour (123 → 43 sessions/h); hit rate 0.95 → 0.27; median TTFT ~60 s. A fluid model flagged all 17 "cache-first" deployments of 36 | Killing burst sessions restored service in 2 min. **BASIN**: priority by arrival and predicted peak context, reservation against an adaptive budget, lending idle decode memory to the prefix cache, shedding persistent excess; 1.20–1.70× Continuum's goodput on real H200 deployments |
| **Inside the Trap: A Renewal Law** (Valse, Jannesari) | 7–8B dense models, one GPU per engine | In the all-miss trap the gaps between a session's turns keep growing, at a rate set by a root $z > 1$ of the session cost profile; the trap drains only below the all-miss capacity $\lambda_{\text{miss}} = (\sum_k c_k G_k)^{-1}$. Cutting load to 0.85× the reference rate left all trapped runs trapped at 8,700 s | A session cap rescued 9 of 9 traps without shedding, at 386–569 s average wait per paused session |

Sources: [Huang and Liu](https://arxiv.org/pdf/2611.13412); [Lu et al.](https://arxiv.org/pdf/2611.02543); [Valse and Jannesari](https://arxiv.org/pdf/2611.08902).

The renewal law in plain words: $c_k$ is the GPU cost of a session's $k$-th turn when it misses and $G_k$ the chance a session has at least $k$ turns, so $\sum_k c_k G_k$ is the expected cost of a whole session served with no cache at all. Once trapped, the server must be offered fewer sessions than it can serve *without* the cache, which is far below what it served with the cache. Worse, the throughput measured inside the trap overstates that threshold, because the engine finishes short young sessions first (the authors' "youth premium"). Operators who cut load to "just below current throughput" stay trapped.

The lesson for distributed systems is the one [[Database Admission Control]] and [[Rate Limiting]] teach in other settings: admit by the scarce resource, not by request count. Here the scarce resource is resident KV memory over a session's lifetime, so admission has to reserve working set (the budgeter, BASIN) or cap live sessions, and parking a session is cheaper than letting it thrash. The cost is waiting: in Huang and Liu's runs, sessions arriving after control began had a median arrival-to-completion time of 11.6 minutes under the budgeter, against 3.8 minutes in runs that never collapsed. Agent-aware scheduling of whole programs, rather than single calls, is the subject of [[Agent-Level Scheduling for LLM Workloads]]; fair sharing of the same memory between tenants is in [[Fair LLM Serving]].

#### **Isolation and Side Channels**

A shared prefix cache is shared state, and its hits are visible as lower TTFT. Song et al. built a per-token hit/miss classifier with 99% accuracy against SGLang and recovered prompt tokens with 89.0% accuracy at about 113 queries per token; they disclosed to SGLang, OpenAI and Anthropic in September 2024 ([Song et al., arXiv 2409.20002](https://arxiv.org/html/2409.20002v5)). Defenses are the usual ones for a shared cache:

- **Partition the namespace.** Anthropic says "different organizations never share caches, even if they use identical prompts," and also isolates by workspace on its own API ([Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). vLLM's `cache_salt` does the same per request; Mooncake Store keys by tenant.
- **Coarsen what is observable.** Song et al. suggest sharing only in units of at least $k$ tokens, which raises the attacker's query cost.
- **Use a collision-resistant hash,** so an attacker cannot forge a key ([[#Content-Addressed Block Keys|above]]).

Isolation costs hit rate: every partition is a separate cache for the same text. This is the same trade as [[Multi-Tenant Storage QoS]] and cache partitioning in CPUs.

## ***Where It Is Now***
---
*As of December 2026, the shared KV pool, event-driven tier-aware routing and priced client-chosen retention are standard practice; research has moved to keeping agent serving stable under bursts and to new memory tiers.*

- **Pools are a product category.** Mooncake Store (with etcd-backed HA and lease/pin semantics), SGLang HiCache over Mooncake or 3FS, NVIDIA Dynamo's KV block manager across GPU, CPU, SSD and object storage, and LMCache all provide a cluster KV tier ([Mooncake Store](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html); [LMSYS](https://lmsys.org/blog/2025-09-10-sglang-hicache); engine landscape in [[LLM Serving]]).
- **Routers know about tiers.** Dynamo's v1.4 cost function weights host, disk and shared-storage overlap separately ([Dynamo router design](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/router/router-design)); llm-d's KV events carry the tier and its scorer prefers "a CPU hit" over "a cold engine" (PyTorch Conference, 20 Oct 2026; [IBM](https://research.ibm.com/publications/where-the-blocks-live-tier-aware-kv-cache-routing-for-vllm-at-scale)). The IBM abstract's rule of thumb: CPU offload is "the simpler default," storage offload is for prefix state "shared across pods or [that must] outlive a single pod."
- **Placement-aware pools.** AMD and Moonshot AI's UMBP (July 2026) argues that stores like Mooncake, NIXL and 3FS are "passive byte stores" that don't tell the scheduler placement or fetch cost. On Kimi K2.6 with 8× MI355X nodes, splitting a 96 GB host budget into 64 GB local plus 32 GB pooled with prefetch cut p99 TTFT from 17.3 s to 5.4 s; its router still matches prefixes only, with a full cost model as the next step ([AMD, Jul 2026](https://www.amd.com/en/developer/resources/technical-articles/2026/rebuilding-agentic-ai-for-amd-gpu.html)).
- **Stability is the open front.** The three November 2026 preprints above agree that prefix-cached agent serving has a bad stable state and that admission must budget KV working set; none is peer-reviewed yet, and all use one model family or synthetic sessions.
- **New tiers.** High-bandwidth flash is being studied as a capacity tier with lifetime-aware placement, so far only in simulation ([Lachesis](https://arxiv.org/pdf/2610.08378)); CXL memory is the other candidate ([[CXL Memory Pooling and Sharing]]).
- **Retention as a priced contract.** Public APIs sell 5-minute and 1-hour cache lifetimes with read discounts, which pushes prompt layout onto clients ([Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching); client side in [[Context Engineering and Agent Memory]]).

## ***Trade-offs & Open Problems***
---
*Every knob trades hit rate against something else: load balance, capacity, freshness of the index, latency of admission or isolation. The unsolved parts are stability under agent bursts and choosing these knobs automatically.*

| Choice | Gain | Cost |
|---|---|---|
| Cache-affinity routing | Fewer recomputes, lower TTFT | Hot spots; one engine takes most traffic |
| Replicating hot prefixes | Spreads load | Fewer distinct prefixes fit |
| Event-driven (precise) index | Routes to real hits | Event traffic, gap handling, snapshots on churn |
| Approximate index (own decisions + TTL) | No engine integration | Routes to prefixes already evicted |
| Shared pool in DRAM or SSD | Hit rate beyond one GPU's memory | RDMA bandwidth, a metadata service to run, recompute may still be faster on fast GPUs |
| Longer retention (pins, TTLs) | Agents' next turns hit | Memory held by idle sessions; feeds the collapse loop if unbounded |
| KV-budget admission | Prevents or exits metastable collapse | New sessions wait (median 11.6 min in one study) |
| Per-tenant cache partitions | Blocks timing leaks | Duplicate copies of identical prefixes |
| Cryptographic block hashes | No forged collisions | Hashing cost on every block |

Open problems:

- **Stability guarantees.** The renewal-law paper gives a drain condition for an idealized model but does "not prove that the engine converges to the model." A controller that provably keeps a prefix-cached fleet out of the trap, across replicas and with a shared pool, does not exist yet ([Valse and Jannesari](https://arxiv.org/pdf/2611.08902)).
- **Cluster-level versions of the collapse results.** All three studies ran single engines or one disaggregated deployment. Whether cache-aware routing damps the loop (by spreading sessions) or amplifies it (by concentrating them) is untested.
- **Choosing weights.** Overlap credits, tier weights, TTLs and budget thresholds are hand-tuned; Continuum and BASIN learn some of them from history, others remain configuration.
- **Index scale and consistency.** A cluster-wide radix tree over millions of blocks, fed by lossy pub/sub with snapshot resync, is a replicated state machine nobody has specified formally. Its failure mode is performance only, which is why it has been allowed to stay informal.
- **Non-prefix reuse.** CacheBlend-style reuse of chunks in any position breaks the content-addressed prefix key; indexing and routing for it at cluster scale is open.
- **Who pays for a shared prefix.** Charging, fairness and eviction priority when many tenants share one cached block are unsettled ([[Fair LLM Serving]], [[Resource Fairness]]).

## ***Resources***
---
*Primary papers and system docs first, then the 2026 preprints. The engine-side history is in the [[LLM Serving]] and [[KV Cache]] notes' resources.*

- [Mooncake: Trading More Storage for Less Computation](https://usenix.org/system/files/fast25-qin.pdf): Qin et al. (Moonshot AI, Tsinghua), FAST 2025. KV-centric architecture, Conductor scheduler, hot-block replication, transfer engine, capacity-versus-hit-rate analysis.
- [Mooncake Store design](https://kvcache-ai.github.io/Mooncake/design/store/mooncake-store.html): project docs (read Dec 2026). Master service, two-phase puts, leases and pins, watermark eviction, etcd-based HA, tiers.
- [Preble: Efficient Distributed Prompt Scheduling for LLM Serving](https://arxiv.org/html/2407.00023v2): Srivatsa, He, Abhyankar, Li, Zhang (UCSD), ICLR 2025. E2 rule, global radix tree, hot-prefix autoscaling.
- [NVIDIA Dynamo router design (v1.4)](https://docs.nvidia.com/dynamo/v1.4.0/knowledge-base/modular-components/router/router-design): cost function, KV event plane, radix-tree indexer, gap detection and snapshots, replica sync.
- [Master KV cache aware routing with llm-d](https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference): Red Hat, Oct 2025. Event flow, index structure, a small benchmark.
- [Where the Blocks Live: Tier-Aware KV-Cache Routing for vLLM at Scale](https://research.ibm.com/publications/where-the-blocks-live-tier-aware-kv-cache-routing-for-vllm-at-scale): Ye, Bak et al., PyTorch Conference, Oct 2026 (abstract only, no numbers).
- [vLLM prefix caching design](https://docs.vllm.ai/en/stable/design/v1/prefix_caching.html): block hashing, extra keys, `cache_salt`, hash algorithms, eviction order.
- [GHSA-rm76-4mrf-v9r8 / CVE-2025-25183](https://osv.dev/vulnerability/GHSA-rm76-4mrf-v9r8): predictable prefix-cache hashes in vLLM before 0.7.2.
- [SGLang HiCache](https://lmsys.org/blog/2025-09-10-sglang-hicache): Xie, LMSYS, Sep 2025. Hierarchical cache, write and prefetch policies, Mooncake and 3FS backends.
- [Continuum](https://arxiv.org/html/2511.02230v2): Li et al. (Berkeley and others), preprint, Dec 2025. KV TTLs across agent tool calls.
- [Bursts That Outlast Themselves](https://arxiv.org/pdf/2611.13412): Huang and Liu, preprint, Nov 2026. Persistent degradation in prefix-cached agent serving; the KV budgeter.
- [When Cache Pressure Becomes a Trap](https://arxiv.org/pdf/2611.02543): Lu, Zhou, Ustiugov, Lin (NTU, Harvard), preprint, Nov 2026. Population–cache feedback, fluid model, BASIN.
- [Inside the Trap: A Renewal Law for Prefix-Cache Collapse](https://arxiv.org/pdf/2611.08902): Valse and Jannesari (Iowa State), preprint, Nov 2026. Drain condition and the "youth premium."
- [Lachesis](https://arxiv.org/pdf/2610.08378): Yang et al. (SNU, KAIST, UIUC), preprint, Oct 2026. Lifetime-aware placement across HBM and high-bandwidth flash.
- [Rebuilding Agentic AI from First Principles for AMD GPU](https://www.amd.com/en/developer/resources/technical-articles/2026/rebuilding-agentic-ai-for-amd-gpu.html): AMD with Moonshot AI, Jul 2026. UMBP multi-tier pool and cache-aware routing measurements.
- [The Early Bird Catches the Leak](https://arxiv.org/html/2409.20002v5): Song et al., preprint (v5 Oct 2025). Timing side channels in KV and semantic caches.
- [CacheBlend](https://arxiv.org/abs/2405.16444): Yao et al., preprint. Non-prefix KV reuse with selective recompute.
- [Anthropic prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching): TTLs, prices, breakpoints and lookback, organization and workspace isolation (read Dec 2026).

## ***Related Notes***
---
*The engine-side notes in AI & ML explain the cache itself; the distributed-systems notes explain the caching, placement and overload patterns it now repeats.*

- [[KV Cache]] — What the cached keys and values are, their size, and compression; the per-GPU view of this note.
- [[PagedAttention]] — Fixed-size blocks, block tables and per-engine prefix caching, the unit everything here moves around.
- [[LLM Serving]] — The engines (vLLM, SGLang, TensorRT-LLM) and orchestration layers (Dynamo, llm-d, LMCache) that implement these designs.
- [[Prefill-Decode Disaggregation]] — Shipping the cache between prefill and decode pools, the other big consumer of KV transfer.
- [[Prefix Caching for Hybrid Models]] — Why recurrent layers turn prefix reuse into state checkpointing.
- [[Context Engineering and Agent Memory]] — The client side: keeping prompts append-only so the cache hits.
- [[Caching and Invalidation]] — Classic caches, where invalidation is the hard part this cache doesn't have.
- [[Hot Keys and Cache Stampedes]] — Hot prefixes, cold-start herds and the first note to flag stampede dynamics in LLM serving.
- [[Reliability Patterns]] — Metastable failures, load shedding and the feedback-loop view behind the collapse results.
- [[Queueing Theory for Systems]] — Little's law and why recovery near capacity is slow.
- [[Fair LLM Serving]] — Sharing the same KV memory fairly between tenants; prefix-aware fair schedulers.
- [[Agent-Level Scheduling for LLM Workloads]] — Scheduling whole agent programs rather than single calls.
- [[Database Admission Control]] — Admitting by the scarce resource, the same lesson in databases.
- [[Rate Limiting]] — Token-based limits, including provider limits that treat cache reads differently.
- [[Locality-Aware Data Placement]] — Putting computation near its data, the core of cache-aware routing.
- [[Disaggregated Systems]] — Pooled memory and storage tiers; Mooncake as accelerator disaggregation.
- [[RDMA and Datacenter Transports]] — The one-sided transfers that make a remote KV tier cheaper than recompute.
- [[CXL Memory Pooling and Sharing]] — A candidate memory tier between local DRAM and remote pools.
- [[Change Data Capture]] — Event streams feeding derived state, the pattern behind the KV-event index.
- [[Materialized Views and Derived Data]] — The router's index as derived data that may lag.
- [[Leases and Fencing]] — Read leases and pins in Mooncake Store, and why a cache lease needs no fencing.
- [[Coordination Services]] — etcd leader election for the pool's metadata master.
- [[Replication]] — Hot-prefix replicas, which need no consistency protocol because entries never change.
- [[Auto-Sharding]] — Hot-slice replication in mutable stores, for comparison.
- [[Multi-Tenant Storage QoS]] — Isolation versus sharing in shared storage, the same trade as cache salts.
- [[Resource Fairness]] — Who pays for shared state.
- [[Tail Latency and Hedging]] — Tail TTFT when requests land on cold engines.
- [[GPU Cluster Infrastructure]] — The fleets these caches run on.
- [[In-Network Computing]] — Switch-resident caches for hot keys, another place to put a cache.
- [[SSD Interference and Data Placement]] — Write amplification when KV cache tiers spill to local flash, and LMCache's FDP write-stream RFC.
