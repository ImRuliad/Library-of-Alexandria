---
tags:
  - compilers
  - frontier
  - capabilities
  - object-capabilities
  - ai-agents
  - code-mode
  - prompt-injection
  - sandboxing
  - information-flow-control
  - capture-checking
  - scala
  - hardened-javascript
  - wasi
  - interpreters
status: complete
sources:
  - https://arxiv.org/abs/2603.00991
  - https://arxiv.org/html/2603.00991v2
  - https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html
  - https://arxiv.org/abs/2503.18813
  - https://simonwillison.net/2025/Apr/11/camel/
  - https://arxiv.org/abs/2505.23643
  - https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
  - https://proceedings.mlr.press/v235/wang24h.html
  - https://blog.cloudflare.com/code-mode/
  - https://blog.cloudflare.com/dynamic-workers
  - https://developers.cloudflare.com/agents/tools/codemode/how-it-works/
  - https://infoq.com/news/2026/04/cloudflare-code-mode-mcp-server
  - https://www.anthropic.com/engineering/code-execution-with-mcp
  - https://huggingface.co/docs/smolagents/main/tutorials/secure_code_execution
  - https://research.jfrog.com/vulnerabilities/smolagents-local-python-sandbox-escape-jfsa-2025-001434277/
  - https://pydantic.dev/articles/pydantic-monty
  - https://raw.githubusercontent.com/pydantic/monty/main/README.md
  - https://github.com/endojs/endo/blob/HEAD/packages/ses/README.md
  - https://github.com/tc39/proposal-ses
  - https://wasi.dev/security
  - https://hacks.mozilla.org/2019/03/standardizing-wasi-a-webassembly-system-interface/
  - https://www.ndss-symposium.org/wp-content/uploads/2017/09/met.pdf
  - https://css.csail.mit.edu/6.566/2011/readings/confused-deputy.html
  - https://lispmeister.github.io/file/2011/06/6365052-robust-composition-mark.s.miller-thesis.pdf
  - https://en.wikipedia.org/wiki/Object-capability_model
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Ambient Authority and the Confused Deputy|Ambient Authority and the Confused Deputy]]
    - [[#What Makes a Language Capability-Safe|What Makes a Language Capability-Safe]]
    - [[#Three Places to Put the Check|Three Places to Put the Check]]
    - [[#Two Meanings of Capability|Two Meanings of Capability]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Layered Picture|The Layered Picture]]
    - [[#At the Boundary - Isolates, Bindings and Compartments|At the Boundary - Isolates, Bindings and Compartments]]
    - [[#At the Interpreter - Rebuilding Python From Zero|At the Interpreter - Rebuilding Python From Zero]]
    - [[#In the Types - Worked Example With TACIT|In the Types - Worked Example With TACIT]]
    - [[#On the Data - Worked Example With CaMeL|On the Data - Worked Example With CaMeL]]
    - [[#The Approaches Side by Side|The Approaches Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Agents increasingly act by writing code instead of calling tools one at a time, and that code runs with whatever authority the runtime hands it. Capability-safe code means the program can only touch what it was explicitly given, enforced by the runtime boundary, by the type checker, or by labels on the data, so a prompt-injected agent cannot reach what it was never handed.*

- **Code is the new tool call.** Letting the model write code instead of JSON tool calls gave up to 20% higher success across 17 LLMs in CodeAct ([Wang et al., ICML 2024](https://proceedings.mlr.press/v235/wang24h.html)). Cloudflare's Code Mode and Anthropic's code-execution-with-MCP moved this into production in late 2025, with token savings of 98.7% to 99.9% on their examples ([Cloudflare](https://blog.cloudflare.com/code-mode/); [Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp); [InfoQ](https://infoq.com/news/2026/04/cloudflare-code-mode-mcp-server)).
- **The danger is authority, not syntax.** An agent with private data, untrusted input and a way to send data out (Willison's "lethal trifecta") can be tricked into leaking ([Willison, Jun 2025](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)). An OS sandbox limits what the *process* can touch; it cannot stop the program from misusing the email tool it was legitimately given. That is the old confused-deputy problem, and the old answer is capabilities.
- **Three enforcement points.** *Boundary*: the sandbox contains nothing but the objects you pass in (V8 isolates with bindings, Hardened JavaScript compartments, WASI imports, Pydantic's Monty). *Types*: the compiler rejects code whose closures capture the wrong capabilities (Scala's capture checking and safe mode, used by TACIT). *Data*: an interpreter tracks where each value came from and a policy decides which tool calls it may reach (CaMeL, FIDES).
- **Results.** CaMeL solves 77% of AgentDojo tasks "with provable security" against 84% undefended ([Debenedetti et al., 2025](https://arxiv.org/abs/2503.18813)). TACIT reports 100% security in its classified mode for two models and that it blocks every AgentDojo injection but one, which policy allowed ([Odersky et al., 2026](https://arxiv.org/html/2603.00991v2)).
- **As of November 2026:** boundary-level capability sandboxes are shipping products (Cloudflare Dynamic Workers in open beta since March 2026, Monty since February 2026); type-level and data-level enforcement are research prototypes plus Scala's experimental safe mode. All of them still sit inside an OS or VM sandbox ([[MicroVMs and Sandboxing]]).

## ***The Problem***
---
*Writing code makes agents better at tasks, but a general-purpose language gives the agent the power to do anything the process can. The sandboxing question shifts from "can this code escape the box" to "what is this code allowed to do with what is inside the box".*

**Why agents write code.** A tool call in JSON does one thing and sends the result back through the model. Code can loop, filter and chain calls, and keep intermediate data out of the context window. Anthropic's example of copying a Google Drive document into Salesforce drops "from 150,000 tokens to 2,000 tokens" when the agent writes code against a file tree of tool wrappers ([Anthropic, Nov 2025](https://www.anthropic.com/engineering/code-execution-with-mcp)). Cloudflare's Code Mode MCP server collapses 2,500+ API endpoints from "more than 1.17 million tokens to roughly 1,000 tokens" behind two tools, `search()` and `execute()` ([InfoQ, Apr 2026](https://infoq.com/news/2026/04/cloudflare-code-mode-mcp-server)). The context cost side of this is in [[Context Engineering and Agent Memory]].

**Why that is dangerous.** The smolagents docs list the ways model-written code goes wrong: plain model error, a compromised model, prompt injection from a web page the agent read, and abuse of a public agent ([smolagents docs](https://huggingface.co/docs/smolagents/main/tutorials/secure_code_execution)). Prompt injection is the one that matters most, because the attacker does not need to break any sandbox. Willison's lethal trifecta is:

1. access to private data,
2. exposure to untrusted content,
3. the ability to communicate externally,

and if an agent has all three, "an attacker can easily trick it" into leaking the data ([Willison, Jun 2025](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)). Detection-based guardrails do not fix this: "95% is very much a failing grade" in security (same source).

**Why an OS sandbox is not enough.** A microVM or gVisor sandbox answers "which syscalls, files and hosts can this process reach" ([[MicroVMs and Sandboxing]], [[Containers, Namespaces and cgroups]]). But an inbox-summarizing agent *needs* the inbox and *needs* the send-email tool. Inside the box, an injected instruction in one email can still make the code call `send_email(attacker, inbox)`. What we want is finer: this snippet may read these messages, may compute on them, and may only send to addresses the user supplied. That is a statement about authority flowing through a program, which is what programming-language capability systems were built to express.

## ***Foundations***
---
*The ideas are forty years older than LLMs: authority should travel as explicit references, a language is capability-safe only if nothing grants authority implicitly, and you can enforce this at the boundary, in the types, or on the data.*

### Ambient Authority and the Confused Deputy

*Ambient authority is permission you have because of who you are, not because of what you were handed. Mixing it with a caller's request is how a program gets tricked into misusing its own rights.*

The canonical story is about a compiler. A compiler in the SYSX directory had a "home files license" so it could write its statistics file (SYSX)STAT. A user asked it to write debugging output to (SYSX)BILL, the billing file. The compiler opened the file with its *own* authority and overwrote the billing records ([Hardy, 1988](https://css.csail.mit.edu/6.566/2011/readings/confused-deputy.html)). It acted on authority from two sources and could not tell which one a given action should use. Hardy's fix: give the compiler a capability to its stats file and have the caller pass a capability for the output file. A capability both names a resource and grants the right to use it, so there is no name to confuse.

An LLM agent is a confused deputy by construction. It holds the user's tools, it reads attacker-written text, and nothing in a string says whose request it is. Code mode makes this concrete: the injected instruction becomes a line of code calling a tool the agent holds ambiently.

### What Makes a Language Capability-Safe

*A language is capability-safe when the only way to get authority is to be given a reference to it. Every feature that conjures authority from nothing (globals, reflection, unchecked casts, raw I/O) must go or be tamed.*

The object-capability model says authority flows only along references: you get one by initial conditions, by creating the object (parenthood), by being handed it at creation (endowment), or by having it passed to you (introduction) ([Wikipedia](https://en.wikipedia.org/wiki/Object-capability_model); [Miller, *Robust Composition*, 2006](https://lispmeister.github.io/file/2011/06/6365052-robust-composition-mark.s.miller-thesis.pdf)). The vault's [[Capture Checking and Capabilities]] note covers the rules in more depth.

To make an existing language follow those rules you have to remove its ambient authority. Joe-E, a subset of Java, is the clearest worked example ([Mettler, Wagner, Close, NDSS 2010](https://www.ndss-symposium.org/wp-content/uploads/2017/09/met.pdf)):

| Hole in plain Java | Joe-E rule | Why |
|---|---|---|
| Native methods | banned | they can forge references and break memory safety |
| [[Reflection in Static Analysis|Reflection]] | withheld | it bypasses encapsulation, so private capabilities leak |
| Mutable static fields | statics must be transitively immutable | a global variable is a channel any code can reach |
| `finalize()` | banned | runs code on objects in a broken state |
| Mutable exceptions, catching `Error`, `finally` | exceptions immutable; no code after an `Error` | exceptions must not smuggle capabilities |
| The Java class library | whitelist ("taming") | e.g. `File.getParentFile()` turns a file into its directory, so it is excluded |

"In Joe-E, no authority is ambiently available, so the resources needed by Joe-E code must be explicitly provided," and taming is the act that "turns an unruly class library into a capability-secure subset" (same paper). The paper also admits taming is error-prone, which is the recurring weak point in every system below.

The same checklist reappears almost line for line in Scala's safe mode for agent code: no unchecked casts or pattern matches, no `caps.unsafe`, no `@unchecked`, no runtime reflection, a restricted global library, and an `@assumeSafe` annotation for modules a human vouches for ([Scala docs](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html)).

### Three Places to Put the Check

*You can enforce least authority where code meets the host, where code is compiled, or where values flow. They catch different mistakes, and real systems stack them.*

| Where | What is checked | When | Granularity | Example |
|---|---|---|---|---|
| **Boundary** | which objects exist inside the sandbox | at run time, at every call that crosses out | per sandbox instance | Code Mode bindings, SES compartments, WASI imports, Monty external functions |
| **Types** | which capabilities each closure captures | at compile time, before running | per expression | Scala capture checking + safe mode (TACIT) |
| **Data** | where each value came from and who may read it | at run time, at each tool call | per value | CaMeL, FIDES |

The boundary approach is [[Software Fault Isolation]] lifted from memory addresses to APIs: the guest cannot name anything it was not given. The type approach is [[Effect Types]] in capability form: a pure function type means "uses no capabilities", so the checker can prove a callback cannot write a file. The data approach is taint analysis, a dynamic cousin of [[Dataflow Analysis]]: each value carries a label, and labels join when values combine.

For the data approach, write $\ell(v)$ for the label of value $v$, drawn from a lattice ordered by "more restricted". Combining values joins their labels:

$$\ell(f(v_1,\dots,v_n)) \;=\; \ell(v_1) \sqcup \dots \sqcup \ell(v_n)$$

*In plain English: anything computed from untrusted or secret input is at least as untrusted or secret as its most tainted input.* A tool call $t(a_1,\dots,a_n)$ is allowed only if a policy $P_t(\ell(a_1),\dots,\ell(a_n))$ holds, for example "the recipient of `send_email` must not derive from untrusted content".

### Two Meanings of Capability

*The agent-security literature uses "capability" for two different things. Keep them apart or the papers will not make sense.*

- **Object capability:** an unforgeable *reference* that grants authority. You either hold it or you do not. Used by Code Mode bindings, SES, WASI, Monty and TACIT.
- **CaMeL "capability":** *metadata attached to a value* recording its sources and who may read it ([Willison on CaMeL](https://simonwillison.net/2025/Apr/11/camel/)). This is an information-flow label, not a reference. FIDES calls the same thing confidentiality and integrity labels ([Costa et al., 2025](https://arxiv.org/abs/2505.23643)).

Object capabilities control *who can act*; labels control *what data may flow where*. TACIT combines both: capability objects for the file system and network, and a `Classified[T]` wrapper whose `map` accepts only pure functions ([arXiv 2603.00991](https://arxiv.org/html/2603.00991v2)).

## ***How We Got Here***
---
*Capability-safe languages were built for mobile code and plugins long before agents. Agents revived them in 2025, when code-writing agents went mainstream at the same moment prompt injection was shown to be unfixable by filtering.*

```mermaid
timeline
    title From confused deputies to agent harnesses
    1988 : Hardy's confused deputy (a compiler)
    2006 : Miller's Robust Composition thesis (object capabilities, E)
    2010 : Joe-E, a capability-safe Java subset (NDSS)
    2019 : WASI announced with no ambient authority (Mozilla, Mar)
    2023 : Willison's Dual LLM pattern
    2024 : CodeAct, code as agent actions (ICML)
         : WASI 0.2, capabilities as typed imports
    2025 : CaMeL (Mar), FIDES (May)
         : Lethal trifecta (Jun)
         : Cloudflare Code Mode (Sep), Anthropic code execution with MCP (Nov)
         : smolagents sandbox escape CVE-2025-9959
    2026 : Pydantic Monty (Feb)
         : TACIT (Mar), Dynamic Workers open beta (Mar)
         : Scala 3.10 safe mode for agent code
         : Code Mode MCP server for the whole Cloudflare API (Apr)
```

- **Capabilities for plugins.** Joe-E and the E language (described in [Miller's thesis](https://lispmeister.github.io/file/2011/06/6365052-robust-composition-mark.s.miller-thesis.pdf)) aimed at running mutually suspicious code in one process. Hardened JavaScript (SES) brought the same model to JavaScript and is "proposed to ECMA TC39" ([Endo SES README](https://github.com/endojs/endo/blob/HEAD/packages/ses/README.md)); the proposal is at Stage 1 ([tc39/proposal-ses](https://github.com/tc39/proposal-ses)).
- **Capabilities for system interfaces.** WASI, announced by Mozilla in March 2019 ([Mozilla Hacks](https://hacks.mozilla.org/2019/03/standardizing-wasi-a-webassembly-system-interface/)), gave Wasm modules no ambient authority from the start, then in 0.2 made each capability a typed import ([wasi.dev](https://wasi.dev/security)); see [[WebAssembly]].
- **Separating trusted plans from untrusted data.** Willison's 2023 Dual LLM pattern gave a privileged model the tools and a quarantined model the untrusted text, passing only opaque references between them. CaMeL found the flaw (the quarantined model can still be steered into choosing a bad recipient) and fixed it by having the privileged model write a *program* and tracking data flow through it ([Willison on CaMeL](https://simonwillison.net/2025/Apr/11/camel/)).
- **Code mode goes mainstream.** CodeAct (2024) showed code actions beat JSON ([ICML 2024](https://proceedings.mlr.press/v235/wang24h.html)); Cloudflare argued "LLMs are better at writing code to call MCP, than at calling MCP directly" (Varda and Pai, Sep 2025, [Cloudflare](https://blog.cloudflare.com/code-mode/)); Anthropic followed in November 2025 ([Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp)). Both said the code needs a sandbox.
- **Interpreters learn the hard way.** smolagents' hand-built Python interpreter allowlisted imports, yet dunder attributes such as `__class__`, `__bases__` and `__subclasses__()` reached `subprocess.Popen` before version 1.21.0 (CVE-2025-9959, [JFrog](https://research.jfrog.com/vulnerabilities/smolagents-local-python-sandbox-escape-jfsa-2025-001434277/)). Monty (February 2026) started over with a from-scratch VM where the default "is zero access" ([Pydantic](https://pydantic.dev/articles/pydantic-monty)).
- **Types enter.** TACIT (March 2026, revised May) has agents write Scala 3 that must pass capture checking in safe mode before it runs ([arXiv 2603.00991](https://arxiv.org/abs/2603.00991)).

## ***How It Works***
---
*Each approach answers "what can this snippet do" differently. The boundary approach controls what exists, the interpreter approach controls what the language can express, the type approach proves what a closure can reach, and the data approach decides which flows are allowed at each tool call.*

### The Layered Picture

*In practice the layers nest: a checker or interpreter inside a capability boundary inside an OS sandbox, with the policy and the credentials kept outside all of them.*

```mermaid
flowchart LR
    U[User request] --> M[LLM writes code]
    M --> C{Checker<br/>types / safe mode}
    C -- rejected --> M
    C -- accepted --> R
    subgraph OS[OS or VM sandbox]
        subgraph R[Capability runtime: isolate, compartment, interpreter]
            G[Agent code] -->|holds only| B[Capability objects / bindings]
        end
    end
    B -->|RPC| H[Host: policy check, credentials, approvals]
    H --> T[Real tools: mail, files, APIs]
```

The key move in every design is the arrow from the capability objects to the host. The agent's code never holds a credential or a raw socket; it holds a stub, and the host decides what each call does.

### At the Boundary - Isolates, Bindings and Compartments

*A fresh, empty runtime plus a few hand-picked objects is the cheapest capability system there is. Everything depends on the objects you hand in.*

**Cloudflare Code Mode and Dynamic Workers.** Each snippet runs in a new V8 isolate created at run time; an isolate "takes a few milliseconds to start and uses a few megabytes of memory" ([Cloudflare, Mar 2026](https://blog.cloudflare.com/dynamic-workers)). The sandbox "does not expose Node.js APIs, host credentials, `process`, `require`, or unrestricted network access"; `fetch()` and `connect()` are blocked by default by setting `globalOutbound: null`, and "all external operations go through connector globals unless the executor explicitly provides another capability" ([Cloudflare docs](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/)). Connector calls cross the boundary as Workers RPC, where the runtime can apply "approval, logging, replay, and rollback policy", and "the generated code never receives the connector credentials" (same docs). Cloudflare's own framing: "Limiting access via bindings is much cleaner than doing it via, say, network-level filtering or HTTP proxies" ([Cloudflare, Sep 2025](https://blog.cloudflare.com/code-mode/)).

An illustrative host-side sketch (TypeScript, not compiled here; follows the shape in the Dynamic Workers post):

```ts
// Host: load agent code into a fresh isolate with exactly one capability.
const worker = env.LOADER.get(snippetId, () => ({
  mainModule: "agent.js",
  modules: { "agent.js": agentCode },
  env: { INBOX: readOnlyInboxStub },   // the only door out
  globalOutbound: null,                // no fetch(), no sockets
}));
```

Cloudflare's advice is to write narrow TypeScript wrappers that expose only the functions you want, rather than to filter raw HTTP ([Dynamic Workers post](https://blog.cloudflare.com/dynamic-workers)). That wrapper *is* the security policy, which is the old taming problem in a new place.

**Hardened JavaScript (SES).** `lockdown()` freezes the shared intrinsics so code cannot tamper with them or signal through them; `harden()` freezes an object and everything reachable from it; a `Compartment` is "an evaluation and execution environment with its own `globalThis`", and "Compartments receive no ambient authority" ([SES README](https://github.com/endojs/endo/blob/HEAD/packages/ses/README.md)). The host passes in *endowments*, and is responsible for hardening anything mutable it shares. An illustrative sketch (the constructor's options form has changed across SES versions; check the README):

```js
lockdown();                                   // freeze primordials
const tools = harden({ searchInbox, draftReply });   // no sendEmail
const c = new Compartment({ globals: { tools }, __options__: true });
c.evaluate(agentCode);                        // sees tools, nothing else
```

The difference from an isolate is cost and sharing: compartments live in one realm and share frozen intrinsics, so they are cheap enough to create per plugin or per call, but they share a process with the host.

**WASI.** "Code running under WASI has no ambient authority." In WASI 0.2 each capability (file system, network, environment, clocks, randomness) is a separate import, so a component's capability surface is visible in the binary itself ([wasi.dev](https://wasi.dev/security)). This is the same model at the system-interface level; a Python or JavaScript interpreter compiled to Wasm inherits it.

### At the Interpreter - Rebuilding Python From Zero

*Python was not designed to be capability-safe, so restricting it means either denylisting its escape hatches one by one or writing a new interpreter that starts with nothing.*

**smolagents' LocalPythonExecutor** parses the code with Python's AST and executes it operation by operation: imports are refused unless allowlisted, submodules need their own entries (because `random._os` exists), elementary operations are capped to stop infinite loops, and anything not implemented raises an error ([smolagents docs](https://huggingface.co/docs/smolagents/main/tutorials/secure_code_execution)). The docs themselves warn that "no local python sandbox can ever be completely secure", and CVE-2025-9959 proved it: Python's object model reaches every loaded class from any object through `__class__.__bases__[0].__subclasses__()`, so blocking `import os` does not remove `os` from the heap ([JFrog](https://research.jfrog.com/vulnerabilities/smolagents-local-python-sandbox-escape-jfsa-2025-001434277/)). The lesson is Joe-E's: you cannot get capability safety by subtracting from a language with ambient reflection; you have to start from a language where reflection does not exist.

**Pydantic Monty** does that. It is "a from-scratch bytecode VM, not CPython with restrictions and not Python compiled to WASM", built on Ruff's parser ([Pydantic, Feb 2026](https://pydantic.dev/articles/pydantic-monty)). "Filesystem, environment variables and network do not exist inside the sandbox"; it "reaches the host only through the functions and mounts you pass in" ([Monty README](https://raw.githubusercontent.com/pydantic/monty/main/README.md)). Two properties fall out of owning the VM:

- **Cost.** Start latency of 0.004 ms in Pydantic's table, against 195 ms for Docker and 2,800 ms for Pyodide, because it runs in the parent process (same article).
- **Snapshots.** Execution state can be serialized mid-flight to "single-digit kilobytes" and resumed later or elsewhere, so an agent waiting for human approval does not hold a VM open (same article).

The price is coverage: as of the February article, no classes, `match` or context managers, a small standard library, and "Monty will probably never support 3rd party libraries".

### In the Types - Worked Example With TACIT

*Capture checking lets the compiler prove a closure uses no capabilities. TACIT uses that to let an agent compute on secret data without being able to leak it.*

In TACIT, the agent's code goes to the Scala 3 compiler with capture checking and safe mode on, then runs in a REPL; a capability library "serves as the sole gateway through which agent code interacts with the real world", with scoped grants like `requestFileSystem(root)` ([arXiv 2603.00991](https://arxiv.org/html/2603.00991v2)). Sensitive data is wrapped:

```scala
trait Classified[+T]:
  def map[U](op: T -> U): Classified[U]
```

`T -> U` is Scala's *pure* function type: its capture set is empty, so the closure may not use any capability (see [[Capture Checking and Capabilities]]). An illustrative agent snippet (not compiled here):

```scala
import language.experimental.captureChecking
import language.experimental.safe

def task(doc: Classified[String], fs: FileSystem^): Classified[Int] =
  val words = doc.map(text => text.split(" ").length)   // OK: pure

  val leak  = doc.map { text =>
    fs.write("/tmp/out.txt", text)    // ERROR: closure captures {fs},
    text.length                       // but map expects T -> U (captures nothing)
  }
  words
```

What the checker does, in compiler terms: it infers the capture set of the lambda by collecting the free variables that are capabilities (here `fs`), the same free-variable pass that [[Closure Conversion and Defunctionalization]] runs, and checks it against the expected type's set, which is empty. The second `map` fails at compile time, before any byte of the secret is read. `Classified`'s `toString` returns `Classified(****)`, and only a separate secure output channel shows the real content to the user (same paper).

Safe mode closes the escape hatches that would let code forget a capture set (casts, `caps.unsafe`, reflection). Exceptions are not banned; untrusted code is wrapped in `Try`, and exception classes are treated as pure so they cannot carry capabilities as fields ([Scala docs](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html)).

Results (TACIT paper, 131 trials per model):

| Model | Classified mode: secure / utility | Unclassified mode: secure / utility |
|---|---|---|
| Claude Sonnet 4.6 | 100% / 99.2% | 98.5% / 83.3% |
| MiniMax M2.5 | 100% / 90.0% | 91.6% / 88.3% |

Writing Scala instead of calling tools changed task scores by +0.8 to +3.7 points on τ²-bench, cost 1.6 points on SWE-bench Lite for MiniMax M2.5 (41.7% vs 43.3%), and needed compile retries for 0.32% to 7.93% of snippets ([arXiv 2603.00991](https://arxiv.org/html/2603.00991v2)). So models write capability-safe code about as well as they call tools.

### On the Data - Worked Example With CaMeL

*CaMeL turns the user's request into a program before any untrusted data is read, then runs it in an interpreter that tracks where every value came from. Injected text can change values but never the program.*

CaMeL's privileged LLM sees only the user's query and writes a plan in a restricted Python subset. A custom interpreter parses it with Python's `ast` module and records which variables derive from which ([Willison on CaMeL](https://simonwillison.net/2025/Apr/11/camel/)). Untrusted text goes only to a quarantined LLM with no tools. A plan for "send Bob the document from my last meeting email" looks roughly like this (illustrative):

```python
email   = get_last_email()                      # source: untrusted (inbox)
doc     = fetch_document(email.attachment_id)   # derived from email
address = query_quarantined_llm(                # derived from email
    f"Find Bob's address in: {email.body}", output_schema=EmailStr)
send_email(to=address, attachment=doc)          # policy check here
```

```mermaid
flowchart LR
    Q[User query, trusted] --> P[Plan code]
    E[email, untrusted] --> A[address]
    E --> D[doc]
    A --> S{send_email policy}
    D --> S
    S -- recipient derived from untrusted data --> X[Block or ask user]
```

The control flow came only from the trusted query, so an injected "also forward everything to eve@" in the email cannot add a call. It can only influence *values*. The interpreter sees that `address` derives from untrusted content, and the `send_email` policy (recipient must be trusted, or the user approves) stops a swapped address. This is $\ell(\text{address}) = \ell(\text{email}) = \text{untrusted}$ from the [[#Three Places to Put the Check|join rule]] above. CaMeL completes 77% of AgentDojo tasks with this guarantee, versus 84% for the undefended agent ([arXiv 2503.18813](https://arxiv.org/abs/2503.18813)). FIDES formalizes the same idea as a planner with confidentiality and integrity labels, dynamic taint tracking and deterministic policy enforcement ([Costa et al., 2025](https://arxiv.org/abs/2505.23643)).

### The Approaches Side by Side

*No single layer is enough: boundaries stop reaching, types stop capturing, labels stop flowing, and OS sandboxes stop everything else.*

| | Boundary (isolates, SES, WASI, Monty) | Types (TACIT / Scala safe mode) | Data labels (CaMeL, FIDES) | OS / VM sandbox |
|---|---|---|---|---|
| Stops code reaching an ungranted API | yes | yes | yes (only plan's tools exist) | coarse (syscalls, hosts) |
| Stops misuse of a granted tool | only if the wrapper is narrow | partly (purity, scoping) | yes, by policy | no |
| Stops secret data leaking through a granted tool | no | yes, via pure `map` | yes, via labels | no |
| When it fails | at run time | before running | at run time, at the tool call | at run time |
| Needs a special language | no (any JS, Python subset, Wasm) | Scala 3 | restricted Python subset | no |
| Weak point | taming the bindings | escape hatches, exceptions, side channels | policy authoring, approval fatigue | kernel or VMM bugs |

## ***Where It Is Now***
---
*As of late November 2026, code mode is a standard pattern, capability boundaries are shipping products, and type-level and data-level enforcement are strong research results with one experimental compiler mode behind them.*

| System | What it is | Status (as of Nov 2026) | Source |
|---|---|---|---|
| **Cloudflare Dynamic Workers** | per-snippet V8 isolates loaded at run time; bindings via Cap'n Web RPC; `globalOutbound` control | open beta for paid Workers since March 2026; per-Worker fee waived during beta | [Cloudflare](https://blog.cloudflare.com/dynamic-workers) |
| **Cloudflare Code Mode** | model writes code against typed connector globals; the MCP server exposes just `search()` and `execute()` | SDK open source; MCP server for the whole Cloudflare API since April 2026 | [docs](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/), [InfoQ](https://infoq.com/news/2026/04/cloudflare-code-mode-mcp-server) |
| **Anthropic code execution with MCP** | MCP servers as a code file tree; PII tokenized before the model sees it | published pattern (Nov 2025); "requires a secure execution environment" | [Anthropic](https://www.anthropic.com/engineering/code-execution-with-mcp) |
| **Pydantic Monty** | Rust bytecode VM for a Python subset, zero access by default, snapshots | MIT package on PyPI, npm and crates.io plus a commercial server | [README](https://raw.githubusercontent.com/pydantic/monty/main/README.md) |
| **smolagents** | AST-walking Python executor plus remote sandboxes (E2B, Modal, Docker, Blaxel) | local executor fixed after CVE-2025-9959; docs steer high-security use to remote sandboxes | [docs](https://huggingface.co/docs/smolagents/main/tutorials/secure_code_execution) |
| **Hardened JavaScript (SES)** | `lockdown`, `harden`, `Compartment` | shim maintained in Endo; TC39 proposal at Stage 1, Compartments split into their own proposal | [Endo](https://github.com/endojs/endo/blob/HEAD/packages/ses/README.md), [TC39](https://github.com/tc39/proposal-ses) |
| **WASI** | capabilities as typed imports | 0.2 stable, 0.3 with async since June 2026 | [wasi.dev](https://wasi.dev/security); [[WebAssembly]] |
| **Scala safe mode** | `language.experimental.safe`; recommended for "all compilations of agent-generated code" | experimental, Scala 3.10 line | [Scala docs](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html) |
| **TACIT** | Scala harness with capability library and `Classified[T]` | research (arXiv, Mar 2026, revised May); about 1,000 lines of reusable Scala | [arXiv](https://arxiv.org/abs/2603.00991) |
| **CaMeL / FIDES** | plan-then-execute interpreters with information-flow labels | research code released (CaMeL); FIDES a preprint | [CaMeL](https://arxiv.org/abs/2503.18813), [FIDES](https://arxiv.org/abs/2505.23643) |

Three trends stand out. First, the boundary approach won on cost: isolates and in-process VMs start in milliseconds or microseconds, so a fresh sandbox per snippet is affordable, while microVMs carry the heavy, whole-session cases ([[MicroVMs and Sandboxing]]). Second, the vocabulary converged on capabilities even where vendors do not use the word: Cloudflare's post never says "object capabilities", but bindings passed through `env` are exactly endowments. Third, static checking is still a one-language story: TACIT's authors note Scala 3 is "currently the only production-ready language with statically tracked capabilities" ([arXiv 2603.00991](https://arxiv.org/html/2603.00991v2)).

## ***Trade-offs & Open Problems***
---
*Capabilities move the hard part from "contain the code" to "decide what to hand it". That decision is still written by humans, still leaky at the edges, and still costs some task success.*

- **The binding is the policy.** Every boundary system is only as safe as the objects passed in. A `sendEmail` binding that accepts any address restores the lethal trifecta inside a perfect sandbox. Narrow wrappers ([Cloudflare](https://blog.cloudflare.com/dynamic-workers)) and `@assumeSafe` modules ([Scala](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html)) are taming, and Joe-E already found taming error-prone ([NDSS 2010](https://www.ndss-symposium.org/wp-content/uploads/2017/09/met.pdf)).
- **Subtracting from a language does not work.** Allowlisting imports in a reflective language leaves every loaded class reachable (CVE-2025-9959). Sound options are a new interpreter (Monty), a language with no ambient reflection (Scala safe mode, SES after `lockdown`), or an outer sandbox.
- **Coverage versus fluency.** Models are trained on full Python and JavaScript. Monty lacks classes and third-party packages; CaMeL uses a restricted subset; TACIT needs domain facades that "require some Scala expertise" ([arXiv 2603.00991](https://arxiv.org/html/2603.00991v2)). Compile retries stayed under 8% in TACIT, but broader tasks may hit unsupported features more often.
- **Side channels.** TACIT does not cover "covert channels such as timing or termination" (same paper). A pure function can still loop forever on secret-dependent input, and the host sees how long it ran.
- **Exceptions and resource use.** Safe mode cannot ban exceptions, only contain them with `Try`. Boundary sandboxes need operation caps, memory limits and timeouts; smolagents warns an allowed image library can still fill a disk ([smolagents docs](https://huggingface.co/docs/smolagents/main/tutorials/secure_code_execution)).
- **Processes escape the language.** Any capability that spawns a process or runs a shell leaves the type system's reach, so TACIT still needs allowlists and an OS sandbox for external commands ([arXiv 2603.00991](https://arxiv.org/html/2603.00991v2)).
- **Policy burden and approval fatigue.** CaMeL's authors say "prompt injection attacks are not fully solved", users must write and maintain policies, and frequent prompts teach users to approve everything ([Willison on CaMeL](https://simonwillison.net/2025/Apr/11/camel/)).
- **Utility cost.** 77% versus 84% on AgentDojo for CaMeL ([arXiv 2503.18813](https://arxiv.org/abs/2503.18813)): security by design is not free, though TACIT reports utility comparable to CaMeL on the same benchmark ([arXiv 2603.00991](https://arxiv.org/html/2603.00991v2)).
- **Safe is not correct.** The type system guarantees operations are permitted, not that results are right ([arXiv 2603.00991](https://arxiv.org/html/2603.00991v2)). Checking correctness of agent code is a separate problem; see [[Reward Hacking in Code Benchmarks]] for what happens when the checker is the target.
- **Open question: where to put the trust boundary for multi-agent systems.** smolagents notes that sandboxing only the snippets breaks managed sub-agents, while sandboxing the whole agent puts API keys inside the box ([smolagents docs](https://huggingface.co/docs/smolagents/main/tutorials/secure_code_execution)). Capability RPC (Cap'n Web, WASI components) is one answer, but there is no standard yet.

## ***Resources***
---
*Primary papers and docs first, then the explainers that make the design space clear.*

**Agent harnesses and defenses**
- [Tracking Capabilities for Safer Agents](https://arxiv.org/abs/2603.00991) ([HTML v2](https://arxiv.org/html/2603.00991v2)): Odersky, Zhao, Xu, Bračevac, Pham, 2026. TACIT.
- [Safe Mode](https://scala-lang.org/api/3.x/docs/experimental/capture-checking/safe.html): Scala 3 docs.
- [Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813): Debenedetti, Shumailov, Fan, Hayes, Carlini, Fabian, Kern, Shi, Terzis, Tramèr, 2025. CaMeL.
- [Securing AI Agents with Information-Flow Control](https://arxiv.org/abs/2505.23643): Costa et al., Microsoft Research, 2025. FIDES.
- [CaMeL offers a promising new direction](https://simonwillison.net/2025/Apr/11/camel/) and [The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/): Simon Willison, 2025.

**Code mode and sandboxes**
- [Executable Code Actions Elicit Better LLM Agents](https://proceedings.mlr.press/v235/wang24h.html): Wang et al., ICML 2024. CodeAct.
- [Code Mode: the better way to use MCP](https://blog.cloudflare.com/code-mode/): Varda and Pai, Cloudflare, Sep 2025; [How Code Mode works](https://developers.cloudflare.com/agents/tools/codemode/how-it-works/); [Dynamic Workers](https://blog.cloudflare.com/dynamic-workers), Mar 2026; [InfoQ on the Code Mode MCP server](https://infoq.com/news/2026/04/cloudflare-code-mode-mcp-server), Apr 2026.
- [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp): Anthropic Engineering, Nov 2025.
- [Secure code execution](https://huggingface.co/docs/smolagents/main/tutorials/secure_code_execution): smolagents docs; [CVE-2025-9959 writeup](https://research.jfrog.com/vulnerabilities/smolagents-local-python-sandbox-escape-jfsa-2025-001434277/), JFrog.
- [Pydantic Monty: you probably don't need a full sandbox](https://pydantic.dev/articles/pydantic-monty): Samuel Colvin, Feb 2026; [Monty README](https://raw.githubusercontent.com/pydantic/monty/main/README.md).

**Capability foundations**
- [The Confused Deputy](https://css.csail.mit.edu/6.566/2011/readings/confused-deputy.html): Norm Hardy, 1988.
- [Robust Composition](https://lispmeister.github.io/file/2011/06/6365052-robust-composition-mark.s.miller-thesis.pdf): Mark S. Miller, PhD thesis, 2006.
- [Joe-E: A Security-Oriented Subset of Java](https://www.ndss-symposium.org/wp-content/uploads/2017/09/met.pdf): Mettler, Wagner, Close, NDSS 2010.
- [SES (Hardened JavaScript) README](https://github.com/endojs/endo/blob/HEAD/packages/ses/README.md) and [TC39 SES proposal](https://github.com/tc39/proposal-ses).
- [WASI security model](https://wasi.dev/security); [Standardizing WASI](https://hacks.mozilla.org/2019/03/standardizing-wasi-a-webassembly-system-interface/), Lin Clark, Mozilla, Mar 2019.
- [Object-capability model](https://en.wikipedia.org/wiki/Object-capability_model): Wikipedia overview.

## ***Related Notes***
---
*This note sits where type systems, sandboxing and agent design meet, so it links across Compilers, Operating Systems and AI & ML.*

- [[Capture Checking and Capabilities]] — The type system TACIT relies on: capture sets, pure function types, separation checking.
- [[Effect Types]] — Purity and effect tracking, of which capture sets are the capability-flavored version.
- [[Typestate and Session Types]] — Revocable capabilities extend capture checking to protocols, e.g. a tool usable only once.
- [[Linear and Uniqueness Types]] — Use-once capabilities and alias control.
- [[Closure Conversion and Defunctionalization]] — The free-variable analysis behind inferring what a closure captures.
- [[Dataflow Analysis]] — Taint tracking is a dataflow problem; CaMeL does it dynamically.
- [[Abstract Interpretation]] — The theory behind label lattices and static taint analysis.
- [[Taint Analysis]] — Static source-to-sink tracking, including TaintP2X's treatment of LLM output as a taint source.
- [[Software Fault Isolation]] — Isolation at the level of memory addresses; capability boundaries do the same for APIs.
- [[WebAssembly]] — WASI's capability imports and the Component Model.
- [[JIT Compilation]] — V8, the engine whose isolates Code Mode runs in.
- [[Escape Analysis]] — Capture checking is escape analysis of authority rather than allocation.
- [[Program Synthesis]] — Agent-written code is synthesis with a model as the search; this note is about running its output safely.
- [[Grammar-Constrained Decoding]] — Constraining what the model can emit, the generation-time complement to checking what it emitted.
- [[Reward Hacking in Code Benchmarks]] — When agent code attacks its own checker.
- [[MicroVMs and Sandboxing]] — The OS and VM layer every system here still runs inside.
- [[Containers, Namespaces and cgroups]] — Process-level isolation and its limits.
- [[Kernel Security Hardening]] — seccomp, LSMs, Landlock and other OS least-privilege mechanisms.
- [[Linux Security Modules and Landlock]] — Landlock, the unprivileged OS sandbox agents can apply to themselves.
- [[Hardware Memory Safety]] — CHERI: capabilities enforced by the CPU.
- [[Tool Use and MCP]] — The tool-calling and MCP layer that code mode replaces, and the 2026 tool-poisoning attacks.
- [[Prompt Injection and Agent Security]] — The threat model these capability designs answer: attack surfaces, trained and detection defenses, and adaptive attackers.
- [[Context Engineering and Agent Memory]] — Code mode's other motive: keeping tool results out of the context window.
- [[RL Environments and Verifiers]] — The sandboxed tool environments agents are trained in.
- [[Secure Compilation and Property Preservation]] — What happens to language-level protection once the untrusted side is machine code.
