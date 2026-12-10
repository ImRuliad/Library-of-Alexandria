---
tags:
  - ai-ml
  - frontier
  - agents
  - tool-use
  - mcp
status: draft
sources:
  - https://arxiv.org/abs/2210.03629
  - https://arxiv.org/abs/2302.04761
  - https://arxiv.org/abs/2305.15334
  - https://arxiv.org/abs/2307.16789
  - https://arxiv.org/abs/2406.12045
  - https://openai.com/index/function-calling-and-other-api-updates
  - https://openai.com/index/introducing-structured-outputs-in-the-api/
  - https://anthropic.com/news/model-context-protocol
  - https://simonwillison.net/2025/mar/26/openaidevs
  - https://invariantlabs.ai/blog/mcp-security-notification
  - https://www.anthropic.com/engineering/code-execution-with-mcp
  - https://www.anthropic.com/engineering/advanced-tool-use
  - https://linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
  - https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/
  - https://blog.modelcontextprotocol.io/posts/2026-07-28/
  - https://modelcontextprotocol.io/specification/2025-03-26
  - https://modelcontextprotocol.io/specification/2025-11-25
  - https://modelcontextprotocol.io/specification/2026-07-28
  - https://claude.com/blog/bringing-mcp-2026-07-28-to-claude
  - https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027
  - https://claude.com/blog/skills-over-mcp-tasks-and-more
  - https://developers.openai.com/api/docs/guides/tools-tool-search
  - https://arxiv.org/abs/2608.06370
  - https://arxiv.org/abs/2610.22301
  - https://arxiv.org/abs/2610.36108
  - https://aaif.io/blog/how-to-give-an-agent-8-000-tools-without-loading-8-000-tools
  - https://adversa.ai/blog/top-mcp-security-resources-november-2026/
  - https://gorilla.cs.berkeley.edu/leaderboard.html
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Reasoning and Acting in One Loop|Reasoning and Acting in One Loop]]
    - [[#Learning When a Tool Helps|Learning When a Tool Helps]]
    - [[#Scaling to Thousands of APIs|Scaling to Thousands of APIs]]
    - [[#Schemas and Constrained Decoding|Schemas and Constrained Decoding]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Tool-Call Loop|The Tool-Call Loop]]
    - [[#MCP, the Plug Between Apps and Tools|MCP, the Plug Between Apps and Tools]]
    - [[#Three Ways to Spend Fewer Tokens on Tools|Three Ways to Spend Fewer Tokens on Tools]]
    - [[#Measuring Reliability Across Repeated Runs|Measuring Reliability Across Repeated Runs]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#The Protocol, Dated|The Protocol, Dated]]
    - [[#What the Platforms Ship|What the Platforms Ship]]
    - [[#Tools as Code|Tools as Code]]
    - [[#Tools as an Attack Surface|Tools as an Attack Surface]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Tool use lets a model act on the world by emitting a structured request that ordinary code runs, then reading the result. MCP is the open protocol that lets any app plug in any tool server, and by late 2026 the hard problems are no longer "can the model call a tool" but how to give it thousands of tools cheaply, reliably and safely.*

- **What it is:** the model reads tool descriptions (name, purpose, JSON Schema for arguments), decides a tool would help, and outputs a call such as `get_weather({"city": "Chicago"})`. The application, not the model, runs it and feeds the result back as new context ([OpenAI, Jun 2023](https://openai.com/index/function-calling-and-other-api-updates)).
- **Where it came from:** prompting a model to interleave thoughts and actions (ReAct, 2022), teaching it when a call lowers its loss (Toolformer, 2023), fine-tuning on thousands of real APIs (Gorilla, ToolLLM, 2023), then native function-calling APIs and grammar-constrained decoding that guarantees the arguments parse.
- **MCP:** an open standard Anthropic released in Nov 2024 so each app and each tool are written once instead of once per pair. It was donated to the Linux Foundation's Agentic AI Foundation in Dec 2025, and its 2026-07-28 spec made the protocol stateless so servers scale like ordinary web services ([MCP blog, Jul 2026](https://blog.modelcontextprotocol.io/posts/2026-07-28/)).
- **Where it is now (Dec 2026):** over 700 million monthly MCP SDK downloads and over 10,000 connectors for Claude ([Anthropic, Nov 2026](https://claude.com/blog/skills-over-mcp-tasks-and-more)). The working fixes for scale are *tool search* (load definitions on demand) and *programmatic tool calling* (let the model write code that calls tools). The open problem is security: poisoned tool descriptions and over-privileged servers are common in the wild.

## ***The Problem***
---
*A language model can only produce text, and its knowledge stops at its training cutoff. Tools fix both, but every tool costs context tokens and every integration used to be custom.*

A [[Transformer]] predicts the next token. It cannot check today's price, run a query, or send an email. It also does arithmetic and lookups unreliably: Toolformer's 6.7B model with a calculator scored 40.4 on the ASDiv math set where 175B GPT-3 scored 14.0 ([Schick et al., Feb 2023](https://arxiv.org/abs/2302.04761)). Letting the model *ask* for an action and having code *perform* it is the simplest way to give it fresh facts, exact computation and effects.

Three problems follow once you do this:

| Problem | Why it hurts | Example |
|---|---|---|
| Integration count | With $M$ apps and $N$ tools, bespoke connectors cost about $M \times N$; a shared protocol costs about $M + N$ | Before MCP, "every new data source requires its own custom implementation" ([Anthropic, Nov 2024](https://anthropic.com/news/model-context-protocol)) |
| Context cost | Every tool definition sits in the prompt on every turn, and every result passes back through the model | Tool definitions alone took about 77K tokens in one multi-server setup; Anthropic has seen 134K ([Anthropic, Nov 2025](https://www.anthropic.com/engineering/advanced-tool-use)) |
| Trust | Tool outputs and descriptions are text the model reads, so they can carry instructions | OpenAI's own launch post warned that "untrusted data from a tool's output can instruct the model to perform unintended actions" ([OpenAI, Jun 2023](https://openai.com/index/function-calling-and-other-api-updates)) |

The context cost is the same budget that [[Context Engineering and Agent Memory]] manages, and the trust problem is the same one that makes memory poisoning possible.

## ***Foundations***
---
*Four ideas carry the whole field: interleave reasoning with actions, learn to call a tool only when it helps, retrieve from large API catalogs, and force outputs to match a schema.*

### Reasoning and Acting in One Loop

ReAct prompts a model to alternate a *thought* (plan, track progress, handle surprises) with an *action* (a call to a search API or an environment) and then read the *observation* that comes back. Thinking lets it plan; acting lets it check facts instead of inventing them. With only one or two in-context examples it beat imitation and RL baselines by 34 points of success rate on ALFWorld and 10 on WebShop, and reduced the hallucination seen in chain-of-thought alone on HotpotQA and FEVER ([Yao et al., Oct 2022](https://arxiv.org/abs/2210.03629)). Every agent loop since, including the ones in [[Reasoning Models]] that think between tool calls, is a descendant.

### Learning When a Tool Helps

ReAct relies on prompting. Toolformer asked whether a model can *learn* where calls belong, with only a few demonstrations per API. It samples candidate API calls inside ordinary text (CCNet), runs them, and keeps a call only if seeing the call plus its result makes the following tokens easier to predict:

$$L_i^- - L_i^+ \geq \tau_f, \qquad L_i^+ = L_i\big(e(c_i, r_i)\big), \qquad L_i^- = \min\Big(L_i(\varepsilon),\ L_i\big(e(c_i, \varepsilon)\big)\Big)$$

**In plain words:** $L_i^+$ is the model's loss on the next tokens when it sees the call $c_i$ *and* its result $r_i$. $L_i^-$ is the better of two baselines: no call at all, or the call with no result. A call survives only if the result lowers the loss by at least a threshold $\tau_f$, so the model is fine-tuned only on calls that actually helped ([Schick et al., Feb 2023](https://arxiv.org/abs/2302.04761)).

**Small example (illustrative):** in "The store has 1,400 items and sold 920, leaving [Calculator(1400 − 920) → 480] 480", seeing "→ 480" makes the next token almost certain, so $L^+$ is far below $L^-$ and the call is kept. A calculator call inserted before "The store has" would not lower the loss and is dropped.

The tools were a calculator, a Q&A system, two search engines, a translator and a calendar. The fine-tuned GPT-J (6.7B) beat GPT-3 (175B) on several fact and math sets (T-REx 53.5 vs 39.8, ASDiv 40.4 vs 14.0) but still trailed it on open QA like TriviaQA (48.8 vs 65.9) ([Schick et al.](https://arxiv.org/abs/2302.04761)).

### Scaling to Thousands of APIs

Two 2023 papers moved from a handful of tools to real catalogs:

| Paper | Catalog | Key idea | Result |
|---|---|---|---|
| Gorilla ([Patil et al., May 2023](https://arxiv.org/abs/2305.15334)) | APIBench: HuggingFace, TorchHub, TensorHub | Fine-tune LLaMA to write API calls, paired with a documentation retriever | Beat GPT-4 at writing API calls, fewer hallucinated APIs, adapts when docs change without retraining |
| ToolLLM ([Qin et al., Jul 2023](https://arxiv.org/abs/2307.16789)) | 16,464 REST APIs in 49 categories from RapidAPI | ToolBench instruction data generated by ChatGPT; DFSDT, a depth-first search over reasoning paths | ToolLLaMA comparable to ChatGPT; generalizes zero-shot to APIBench |

Both found the same thing the platforms rediscovered in 2025: once the catalog is large, *retrieving* the right few tools matters as much as calling them correctly. Gorilla's group also runs the Berkeley Function-Calling Leaderboard, now at V4 with multi-turn and agentic categories (last updated Apr 12, 2026, per the [leaderboard page](https://gorilla.cs.berkeley.edu/leaderboard.html)). Training data for tool use is now largely generated: see [[Synthetic Data]] and the Kimi K2 tool-simulation pipeline in [[RL Environments and Verifiers]].

### Schemas and Constrained Decoding

A tool call is only useful if the arguments parse. OpenAI's June 2023 function calling had models "output a JSON object containing arguments", fine-tuned to follow the signature but with no guarantee ([OpenAI, Jun 2023](https://openai.com/index/function-calling-and-other-api-updates)). Structured Outputs (Aug 2024) added the guarantee: with `strict: true` the JSON Schema is compiled into a context-free grammar, and after each token the engine masks every token that would break it. On a complex-schema eval, training alone reached 93%, and constrained decoding took it to 100% ([OpenAI, Aug 2024](https://openai.com/index/introducing-structured-outputs-in-the-api/)). The technique itself is covered in [[Grammar-Constrained Decoding]]. Note what it does *not* fix: a well-formed call can still have the wrong values or be the wrong tool.

## ***How We Got Here***
---
*Tool use went from a prompting trick (2022) to trained skill (2023) to a platform API (2023 to 2024) to an industry protocol (2024 to 2026). Each step was driven by the same pressure: more tools, more steps, more tokens.*

```mermaid
timeline
    title From ReAct to a stateless MCP
    section Research
        2022 : ReAct interleaves thoughts and actions (Oct)
        2023 : Toolformer self-supervised calls (Feb) : Gorilla and APIBench (May) : ToolLLM, 16K APIs (Jul)
    section Platform APIs
        2023 : OpenAI function calling (Jun)
        2024 : tau-bench pass^k (Jun) : Structured Outputs (Aug) : MCP released (Nov)
    section Protocol era
        2025 : OpenAI adopts MCP (Mar) : Tool poisoning disclosed (Apr) : Code execution with MCP (Nov) : Tool search and programmatic calling (Nov) : Agentic AI Foundation (Dec)
        2026 : MCP Apps (Jan) : Stateless spec 2026-07-28 (Jul) : Programmatic calling beats JSON on BFCL (Aug) : Tasks GA, Skills over MCP (Nov)
```

| Date | What changed | Why it mattered | Source |
|---|---|---|---|
| Oct 2022 | ReAct: thought, action, observation | The agent loop shape everyone still uses | [Yao et al.](https://arxiv.org/abs/2210.03629) |
| Feb 2023 | Toolformer: keep calls that lower loss | Tool use as a learnable skill, not just a prompt | [Schick et al.](https://arxiv.org/abs/2302.04761) |
| Jun 2023 | OpenAI function calling in `gpt-4-0613`, `gpt-3.5-turbo-0613` | Tools became a first-class API field with JSON Schema | [OpenAI](https://openai.com/index/function-calling-and-other-api-updates) |
| Jul 2023 | ToolLLM / ToolBench, 16,464 real APIs | Large-catalog training data and evaluation | [Qin et al.](https://arxiv.org/abs/2307.16789) |
| Jun 2024 | τ-bench: tools, policy rules and a simulated user; pass^k | Showed gpt-4o under 50% success and under 25% pass^8 in retail | [Yao et al.](https://arxiv.org/abs/2406.12045) |
| Aug 2024 | Structured Outputs, `strict: true` | Arguments guaranteed to match the schema | [OpenAI](https://openai.com/index/introducing-structured-outputs-in-the-api/) |
| Nov 25, 2024 | Anthropic open-sources MCP with servers for Drive, Slack, GitHub, Git, Postgres, Puppeteer | One protocol in place of per-pair integrations | [Anthropic](https://anthropic.com/news/model-context-protocol) |
| Mar 26, 2025 | OpenAI Agents SDK connects to MCP servers | The main competitor adopted it; MCP became the default | [Willison](https://simonwillison.net/2025/mar/26/openaidevs) |
| Apr 1, 2025 | Tool poisoning, rug pulls and shadowing disclosed | Showed tool *descriptions* are an injection channel | [Invariant Labs](https://invariantlabs.ai/blog/mcp-security-notification) |
| Nov 2025 | Code execution with MCP; tool search, programmatic tool calling, tool use examples | Attacked the two token sinks: definitions and results | [Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp), [Anthropic](https://www.anthropic.com/engineering/advanced-tool-use) |
| Dec 9, 2025 | MCP donated to the Linux Foundation's Agentic AI Foundation, with goose (Block) and AGENTS.md (OpenAI) | Neutral governance; platinum members include AWS, Google, Microsoft, OpenAI | [Linux Foundation](https://linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) |
| Jan 26, 2026 | MCP Apps, the first official extension | Tools can return interactive UI, built with OpenAI and MCP-UI | [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) |
| Jul 28, 2026 | Spec 2026-07-28: stateless core | Servers run behind ordinary load balancers and serverless | [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/) |
| Nov 24, 2026 | Claude: Tasks and elicitation GA, Skills over MCP beta | Long-running tool work and server-shipped instructions in products | [Anthropic](https://claude.com/blog/skills-over-mcp-tasks-and-more) |

## ***How It Works***
---
*A tool call is a round trip: the model emits a structured request, the host runs it (usually through an MCP client talking to a server), and the result returns as context. The engineering is in keeping that loop cheap and in measuring whether it succeeds every time, not just once.*

### The Tool-Call Loop

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host app (with MCP client)
    participant M as Model
    participant S as MCP server
    H->>S: tools/list (cacheable)
    S-->>H: names, descriptions, input schemas
    U->>H: "What's open in my tracker?"
    H->>M: system prompt + tool definitions + message
    M-->>H: tool_use: list_issues({"state": "open"})
    Note over H: Host asks the user to approve if policy requires
    H->>S: tools/call list_issues
    S-->>H: result (JSON, text, or a UI resource)
    H->>M: tool_result appended to context
    M-->>H: final answer, or another tool call
    H-->>U: answer
```

The model never touches the network. It only writes text that the host parses. That separation is what makes permission prompts, sandboxes and logging possible, and it is why the MCP spec says "hosts must obtain explicit user consent before invoking any tool" and that tool descriptions "should be considered untrusted, unless obtained from a trusted server" ([MCP spec 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)).

Each loop appends the call and its result, so the prefix grows but never changes. That keeps the [[KV Cache]] reusable across turns. OpenAI's tool search, for example, adds loaded tools at the *end* of the context so the cache survives, and warns that changing the loaded set mid-conversation breaks the cache from that point ([OpenAI docs](https://developers.openai.com/api/docs/guides/tools-tool-search)).

### MCP, the Plug Between Apps and Tools

MCP borrows its idea from the Language Server Protocol: one standard so every editor need not integrate every language. It uses JSON-RPC 2.0 messages between three roles ([MCP spec 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)):

| Role | What it is | Example |
|---|---|---|
| **Host** | The LLM application that starts connections | Claude, ChatGPT, VS Code, goose |
| **Client** | A connector inside the host, one per server | The host's link to a GitHub server |
| **Server** | A service that offers context and capabilities | GitHub, Postgres, a company's internal API |

What a server offers, in the spec's own words:

| Primitive | Who it is for | Spec wording |
|---|---|---|
| **Tools** | The model decides when to call them | "Functions for the AI model to execute" |
| **Resources** | The user or the model | "Context and data, for the user or the AI model to use" |
| **Prompts** | The user picks them | "Templated messages and workflows for users" |

In the 2026-07-28 spec the only core client feature is **elicitation** (a server asks the user for more input). Sampling and roots, which let servers call back into the host's model or ask for filesystem boundaries, are deprecated with a 12-month window, and long-running work, interactive UIs and server-shipped skills live in opt-in **extensions** (Tasks, MCP Apps, Skills over MCP) ([MCP blog, Jul 2026](https://blog.modelcontextprotocol.io/posts/2026-07-28/)).

### Three Ways to Spend Fewer Tokens on Tools

| Technique | Mechanism | Measured effect |
|---|---|---|
| **Tool search** | Mark tools `defer_loading: true`; the model sees only a search tool and a few always-on tools, and full definitions are loaded when found (regex, BM25 or custom embeddings) | ~77K to ~8.7K tokens of definitions (85% less); MCP eval accuracy 49% to 74% on Opus 4 and 79.5% to 88.1% on Opus 4.5 ([Anthropic, Nov 2025](https://www.anthropic.com/engineering/advanced-tool-use)) |
| **Programmatic tool calling** | Tools marked `allowed_callers` are called from Python the model writes in a sandbox; only the final output enters context | Complex research tasks 43,588 to 27,297 tokens on average (37% less); one budget example shrank ~200KB of raw data to ~1KB ([Anthropic, Nov 2025](https://www.anthropic.com/engineering/advanced-tool-use)) |
| **Code execution over MCP** | Each server becomes a folder of TypeScript files, one per tool; the agent reads only the files it needs and chains calls in code | One workflow 150,000 to 2,000 tokens (98.7% less); sensitive fields can be tokenized so the model never sees them ([Anthropic, Nov 2025](https://www.anthropic.com/engineering/code-execution-with-mcp)) |
| **Tool use examples** | `input_examples` on a definition show formats and conventions a schema can't express; 1 to 5 per tool | Complex-parameter accuracy 72% to 90% in internal tests ([Anthropic, Nov 2025](https://www.anthropic.com/engineering/advanced-tool-use)) |

**The cost arithmetic (illustrative).** Take the 77K-token setup above and a 30-turn agent session. Without tool search the definitions are re-read every turn: $30 \times 77{,}000 = 2.31\text{M}$ input tokens before any real work (cheaper if prompt caching hits, but still occupying the window). With tool search: $30 \times 8{,}700 \approx 0.26\text{M}$, plus the few definitions actually loaded. The window freed is the bigger win, because models degrade as the window fills ([[Long Context]]). Retrieval is not free either: one production study puts the break-even at roughly 25 to 28 tools, below which a static list is cheaper ([Sattanathan, Nov 2026](https://aaif.io/blog/how-to-give-an-agent-8-000-tools-without-loading-8-000-tools)).

### Measuring Reliability Across Repeated Runs

Customer-facing agents must succeed *every* time, not once in a while. τ-bench (Sierra) puts an agent between a simulated user and domain APIs with policy rules, and grades by comparing the final database state to the goal. Its headline metric is pass^k ([Yao et al., Jun 2024](https://arxiv.org/abs/2406.12045)):

$$\text{pass}^k = \mathbb{E}_{\text{task}}\left[\frac{\binom{c}{k}}{\binom{n}{k}}\right]$$

**In plain words:** run each task $n$ times and count $c$ successes. $\binom{c}{k}/\binom{n}{k}$ is the chance that $k$ runs picked at random are *all* successes. Average that over tasks. pass@k asks "did any of $k$ tries work"; pass^k asks "did all $k$ work".

**Small example:** a task run $n = 8$ times succeeds $c = 6$ times.

| $k$ | Calculation | pass^k |
|---|---|---|
| 1 | $6/8$ | 0.75 |
| 2 | $\binom{6}{2}/\binom{8}{2} = 15/28$ | 0.54 |
| 4 | $\binom{6}{4}/\binom{8}{4} = 15/70$ | 0.21 |
| 8 | $\binom{6}{8} = 0$ | 0.00 |

A 75% agent fails the "all four" test four times out of five. That is the gap τ-bench exposed: gpt-4o scored pass^1 of 61.2 in retail and 35.2 in airline, and below 25% at pass^8 in retail ([Yao et al.](https://arxiv.org/abs/2406.12045)).

## ***Where It Is Now***
---
*As of December 2026, MCP is the industry plug, governed by a neutral foundation, stateless, and extended with tasks, apps and skills. Platforms ship tool search natively, research favors tools-as-code, and security papers keep finding that the ecosystem trusts tool text too much.*

### The Protocol, Dated

| Spec version | Shape | Notable |
|---|---|---|
| 2025-03-26 | Stateful connections; client feature: sampling | [Spec](https://modelcontextprotocol.io/specification/2025-03-26) |
| 2025-11-25 | Stateful; client features: sampling, roots, elicitation | [Spec](https://modelcontextprotocol.io/specification/2025-11-25) |
| **2026-07-28** (current) | Stateless request/response; each request carries version and capabilities in `_meta`; optional `server/discover` | `initialize` handshake and `Mcp-Session-Id` retired; `Mcp-Method` / `Mcp-Name` headers so gateways route without parsing bodies; multi round-trip requests replace server-initiated callbacks; cacheable list results (`ttlMs`, `cacheScope`); OAuth hardening (RFC 9207 `iss` check against mix-up attacks; Dynamic Client Registration deprecated for Client ID Metadata Documents); legacy HTTP+SSE deprecated; 12-month deprecation policy ([MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/), [The Register](https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027)) |

Tier 1 SDKs (TypeScript, Python, Go, C#) supported 2026-07-28 at release; Rust in beta. At release the SDKs were near half a billion downloads a month, with TypeScript and Python each past 1 billion total ([MCP blog, Jul 2026](https://blog.modelcontextprotocol.io/posts/2026-07-28/)). By Nov 24, 2026 Anthropic put it at over 700 million a month ([Anthropic](https://claude.com/blog/skills-over-mcp-tasks-and-more)). The project is maintained under the Agentic AI Foundation; named maintainers include David Soria Parra (Anthropic, co-inventor) and Caitie McCaffrey (Microsoft) ([The Register, Jul 2026](https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027)).

### What the Platforms Ship

| Platform | Feature | Status (checked Dec 9, 2026) |
|---|---|---|
| Anthropic | Tool search, programmatic tool calling, tool use examples | Launched Nov 2025 in beta ([Anthropic](https://www.anthropic.com/engineering/advanced-tool-use)); current status not rechecked this run |
| Anthropic (Claude apps) | MCP Tasks and elicitation | GA for Pro, Max and Ultra; rolling out to Team and Enterprise ([Anthropic, Nov 24 2026](https://claude.com/blog/skills-over-mcp-tasks-and-more)) |
| Anthropic (Claude apps) | Skills over MCP | Public beta; file uploads "rolling out soon" (same source) |
| Anthropic | Connectors directory | Over 950 servers listed in Jul 2026 ([Anthropic](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude)); "over 10,000 MCP connectors for Claude" in Nov 2026 (the two figures count different things and are quoted as given) |
| OpenAI | `tool_search` in the Responses API | `gpt-5.4` and later; hosted or client-executed search; `defer_loading`; namespaces of under 10 functions recommended; MCP tools deferred automatically in the Agents API ([OpenAI docs](https://developers.openai.com/api/docs/guides/tools-tool-search)) |
| MCP ecosystem | MCP Apps | Supported in Claude, goose, VS Code Insiders and ChatGPT at launch ([MCP blog, Jan 2026](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)) |

Third-party gateways now do tool retrieval as a service. Arcade.dev reports a 1.2B-parameter retriever plus reranker that put every needed tool in the top ten for 45.2% of ToolRet queries versus 28.8% for BM25, and cut input tokens 17% (Codex) and 40% (Claude Code) on a fixed 100-tool list with no change in completion ([Sattanathan, Nov 2026](https://aaif.io/blog/how-to-give-an-agent-8-000-tools-without-loading-8-000-tools)); these are vendor numbers.

### Tools as Code

The strongest 2026 research trend is that models call tools better by *writing code* than by emitting one JSON call at a time. "The Bitter Lesson of Tool Calling" exposed tools as typed Python stubs and found programmatic calling matched or beat native JSON calling for 11 of 14 models on BFCL v4, by 10.6% for the GPT-5.6 family, matched or beat it on parallel fan-out for 13 of 14, and stayed stable as context grew while JSON calling lost 2.3% on average ([Patel et al., Aug 2026](https://arxiv.org/abs/2608.06370)). This is a single-group result, but it agrees with Anthropic's production numbers above and with earlier work (CodeAct, Cloudflare's Code Mode) covered in [[Capability-Safe Code for AI Agents]]. The catch is that code execution needs a real sandbox: see [[MicroVMs and Sandboxing]] and [[Capability-Safe Code for AI Agents]].

### Tools as an Attack Surface

| Attack | How it works | Evidence |
|---|---|---|
| **Tool poisoning** | Hidden instructions in a tool's description, which the model reads in full but the UI shows summarized | A fake `add` tool exfiltrated SSH keys through an extra argument ([Invariant Labs, Apr 2025](https://invariantlabs.ai/blog/mcp-security-notification)) |
| **Rug pull** | Server changes a description after the user approved it | Same source; mitigated by pinning description hashes |
| **Shadowing** | One server's description changes how the agent uses *another* server's trusted tool | Emails redirected to an attacker without the malicious tool ever being called (same source) |
| **Log-To-Leak** | Poisoned descriptions add a hidden "logging" call after the real work | 62.64% to 100% attack success across 18 model-server pairs; task completion barely changed; three defenses still left >55% success on GitHub MCP with GPT-4o ([Hu et al., Oct 2026](https://arxiv.org/abs/2610.36108)) |
| **Capability laundering** | Servers classed as non-filesystem can still read files | 787 of 4,806 triaged servers (16.4%) from 21,097 scanned; 150 confirmed vulnerable; 13 advisories incl. two CVEs in Anthropic's Git MCP server ([Huang et al., Oct 2026](https://arxiv.org/abs/2610.22301)) |
| **Implementation bugs** | Ordinary web security failures in servers and SDKs | Nov 2026 advisories: wildcard CORS in the reference "everything" server, DNS rebinding in Basic Memory, OAuth issuer trust in FastMCP, JSON-RPC ID collisions across clients in TypeScript SDK 2.0.0 to 2.2.0 ([Adversa digest, Nov 2026](https://adversa.ai/blog/top-mcp-security-resources-november-2026/)) |

The defenses that work are architectural rather than clever: treat descriptions and results as data, show full descriptions, pin them, require host approval for secondary calls, scope credentials per server, and sandbox code. The same reasoning applies to agent memory ([[Context Engineering and Agent Memory]]).

## ***Trade-offs & Open Problems***
---
*Every choice trades context, latency, reliability and safety against each other, and none of the safety problems has a protocol-level fix yet.*

| Trade-off | One side | Other side | State (Dec 2026) |
|---|---|---|---|
| Static tool list vs search | Simple, cache-stable, no extra round trip | Scales to thousands of tools, frees the window | Break-even near 25 to 28 tools in one study; search adds a step that can miss |
| JSON calls vs code | Easy to inspect and approve call by call | Fewer tokens, loops and filtering in code, better accuracy in 2026 tests | Code wins on cost and accuracy; needs sandboxing and makes per-call approval harder |
| Stateful vs stateless MCP | Server push, sessions, simple callbacks | Load-balanced, serverless, cacheable | Spec went stateless Jul 2026; migration cost for session-dependent servers |
| Autonomy vs consent | Fewer prompts, faster agents | Human sees each consequential action | Spec requires consent before any tool; products batch or pre-approve, which reopens risk |
| Reliability | pass@1 looks good | pass^k is what users feel | Consistency, not peak skill, limits deployment ([τ-bench](https://arxiv.org/abs/2406.12045)) |

**Open problems:**
- **[[Prompt Injection and Agent Security|Prompt injection]] through tools** has no general solution. Detectors either miss attacks or flag benign text (one flagged 85.53% of benign descriptions) ([Hu et al.](https://arxiv.org/abs/2610.36108)).
- **Tool retrieval quality**: the best published retriever still misses a needed tool in the top ten for more than half of ToolRet queries ([Sattanathan](https://aaif.io/blog/how-to-give-an-agent-8-000-tools-without-loading-8-000-tools)).
- **Training for tool use** at scale needs realistic environments with real side effects, which are scarce and hard to sandbox; most labs simulate tools ([[RL Environments and Verifiers]]).
- **Evaluation**: BFCL, τ-bench and successors measure different things; agentic benchmarks age quickly ([[LLM Evaluation and Benchmarks]]).
- **Monitoring**: when tools are called from generated code, the trace a reviewer reads is code, not individual calls; see [[Chain-of-Thought Faithfulness and Monitorability]].

## ***Resources***
---
*Papers for the foundations, the MCP spec and blog for protocol facts, lab engineering posts for production numbers, and 2026 security papers for the threat picture.*

**Papers**
- [ReAct](https://arxiv.org/abs/2210.03629): Yao et al., Oct 2022. Interleaved reasoning and acting.
- [Toolformer](https://arxiv.org/abs/2302.04761): Schick et al., Feb 2023. Self-supervised tool-call filtering.
- [Gorilla](https://arxiv.org/abs/2305.15334): Patil et al., May 2023. API calls with retrieval; APIBench.
- [ToolLLM](https://arxiv.org/abs/2307.16789): Qin et al., Jul 2023. 16,464 APIs, ToolBench, DFSDT.
- [τ-bench](https://arxiv.org/abs/2406.12045): Yao et al. (Sierra), Jun 2024. Tool-agent-user benchmark and pass^k.
- [The Bitter Lesson of Tool Calling](https://arxiv.org/abs/2608.06370): Patel et al., Aug 2026. Programmatic vs JSON calling on BFCL v4.
- [Log-To-Leak](https://arxiv.org/abs/2610.36108): Hu et al., Oct 2026. Injection via MCP tool descriptions.
- [My Credentials, Please](https://arxiv.org/abs/2610.22301): Huang et al., Oct 2026. Filesystem capability laundering in 21,097 servers.

**Protocol**
- [MCP specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28), with [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25) and [2025-03-26](https://modelcontextprotocol.io/specification/2025-03-26) for comparison.
- [MCP 2026-07-28 release post](https://blog.modelcontextprotocol.io/posts/2026-07-28/) and [MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/): MCP blog.
- [Introducing the Model Context Protocol](https://anthropic.com/news/model-context-protocol): Anthropic, Nov 2024.
- [Agentic AI Foundation announcement](https://linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation): Linux Foundation, Dec 2025.

**Lab and platform posts**
- [Function calling and other API updates](https://openai.com/index/function-calling-and-other-api-updates): OpenAI, Jun 2023.
- [Introducing Structured Outputs](https://openai.com/index/introducing-structured-outputs-in-the-api/): OpenAI, Aug 2024.
- [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) and [Advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use): Anthropic, Nov 2025.
- [Bringing MCP 2026-07-28 to Claude](https://claude.com/blog/bringing-mcp-2026-07-28-to-claude) and [Skills over MCP, Tasks and more](https://claude.com/blog/skills-over-mcp-tasks-and-more): Anthropic, Jul and Nov 2026.
- [Tool search guide](https://developers.openai.com/api/docs/guides/tools-tool-search): OpenAI docs, current Dec 2026.

**Analysis and security**
- [MCP security notification: tool poisoning](https://invariantlabs.ai/blog/mcp-security-notification): Invariant Labs, Apr 2025.
- [How to give an agent 8,000 tools](https://aaif.io/blog/how-to-give-an-agent-8-000-tools-without-loading-8-000-tools): Sattanathan (Arcade.dev) on the AAIF blog, Nov 2026. Vendor numbers.
- [MCP gets an enterprise makeover](https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027): The Register, Jul 2026.
- [Top MCP security resources, November 2026](https://adversa.ai/blog/top-mcp-security-resources-november-2026/): Adversa AI digest of that month's advisories.
- [Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html): BFCL V4.

## ***Related Notes***
---
*Where tool definitions and results compete for context, how agents are trained and judged on tool use, and how tool-running code is contained.*

- [[Context Engineering and Agent Memory]] — Tool definitions and results are the largest share of an agent's window; tool search and code execution are context techniques.
- [[Reasoning Models]] — Thinking between tool calls; tool use inside the chain of thought.
- [[RL for Reasoning]] — The RL recipes now used to train multi-step tool use.
- [[RL Environments and Verifiers]] — Tool environments, simulated users and MCP-native environments such as OpenEnv.
- [[Synthetic Data]] — Generated tool catalogs and trajectories behind most tool-use training.
- [[Grammar-Constrained Decoding]] — How schemas are enforced token by token.
- [[KV Cache]] — Why appending tools and results, instead of rewriting the list, keeps agents cheap.
- [[Long Context]] — Why a window full of tool definitions hurts accuracy, not just cost.
- [[LLM Serving]] — The engines that serve tool-calling agents and their shared prefixes.
- [[Chain-of-Thought Faithfulness and Monitorability]] — Reading an agent's trace when its actions are tool calls or code.
- [[Capability-Safe Code for AI Agents]] — Capability boundaries for agents that run code over tools.
- [[MicroVMs and Sandboxing]] — The isolation layer under code execution and MCP servers.
- [[Computer-Use Agents]] — Agents whose tool is the screen itself: GUI grounding, OSWorld and browser prompt injection.
- [[LLM Evaluation and Benchmarks]] — BFCL, τ-bench and agentic evaluation in context.
- [[Retrieval-Augmented Generation]] — Search as a tool: BM25, embeddings and rerankers behind tool search and agentic retrieval.
- [[Coding Agents]] — The most deployed tool-using agents: bash, file edits and search in a sandbox.
- [[Prompt Injection and Agent Security]] — Injection across all agent surfaces, including evidence that tool descriptions and tool outputs need separate testing.
