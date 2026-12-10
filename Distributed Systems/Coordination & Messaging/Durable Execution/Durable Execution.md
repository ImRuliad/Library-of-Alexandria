---
tags:
  - distributed-systems
  - durable-execution
  - workflows
  - temporal
  - dbos
  - restate
  - coordination
status: complete
sources:
  - https://docs.temporal.io/encyclopedia/event-history/event-history-go
  - https://docs.temporal.io/workflow-execution/limits
  - https://temporal.io/blog/ga-worker-versioning-public-preview-upgrade-on-continue-as-new
  - https://temporal.io/blog/samars-journey
  - https://temporal.io/blog/temporal-raises-usd550m-series-e-at-usd12-55b-valuation-ai
  - https://thenewstack.io/temporal-replay-2026-news/
  - https://www.uber.com/gb/en/blog/announcing-cadence/
  - https://cadenceworkflow.io/faq/cadence-vs-temporal
  - https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf
  - https://docs.dbos.dev/architecture
  - https://docs.dbos.dev/explanations/system-tables
  - https://dbos.dev/blog/postgres-is-all-you-need-for-durable-execution
  - https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/
  - https://docs.restate.dev/concepts/durable_execution
  - https://restate.dev/blog/announcing-restate-1-6
  - https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-architecture
  - https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-features-concepts/
  - https://azure.github.io/AppService/2017/07/06/Alpha-Preview-for-Durable-Functions.html
  - https://www.microsoft.com/en-us/research/publication/phoenix-making-applications-robust/
  - https://www.microsoft.com/en-us/research/?p=154202
  - https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html
  - https://aws.amazon.com/about-aws/whats-new/2025/12/lambda-durable-multi-step-applications-ai-workflows
  - https://blog.cloudflare.com/workflows-ga-production-ready-durable-execution/
  - https://vercel.com/blog/a-new-programming-model-for-durable-execution
  - https://www.cs.princeton.edu/research/techreps/598
  - https://docs.temporal.io/temporal-service/temporal-server
  - https://docs.temporal.io/temporal-service/persistence
  - https://docs.temporal.io/encyclopedia/architecture/temporal-architecture
  - https://docs.temporal.io/develop/go/workflows/versioning
created: 2026-12-09
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ingredients|Three Ingredients]]
    - [[#The Replay Invariant|The Replay Invariant]]
    - [[#Exactly-Once Is About Results, Not Effects|Exactly-Once Is About Results, Not Effects]]
    - [[#Worked Example: A Checkout That Crashes After the Charge|Worked Example: A Checkout That Crashes After the Charge]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Architecture 1: History Server (Temporal, Cadence)|Architecture 1: History Server (Temporal, Cadence)]]
    - [[#Architecture 2: Library Over Postgres (DBOS)|Architecture 2: Library Over Postgres (DBOS)]]
    - [[#Architecture 3: Log-Centric Engine (Restate)|Architecture 3: Log-Centric Engine (Restate)]]
    - [[#Architecture 4: Workflows on Actors (Dapr, Durable Functions)|Architecture 4: Workflows on Actors (Dapr, Durable Functions)]]
    - [[#Waiting, Timers and Signals|Waiting, Timers and Signals]]
    - [[#Changing Code Under Running Workflows|Changing Code Under Running Workflows]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Durable execution lets you write a long, multi-step process as ordinary code and have it survive crashes: the runtime records the result of every step, and after a failure it re-runs your function while feeding back the recorded results, so it picks up exactly where it stopped. The price is that the code between steps must be deterministic, and every step that touches the outside world must still be idempotent.*

- **The idea.** A workflow function calls *steps* (also called activities or actions). Before or after each step the runtime writes a checkpoint: "Each completed step's output is saved to Postgres, so a failed program can resume from its last completed step" ([DBOS](https://dbos.dev/blog/postgres-is-all-you-need-for-durable-execution)). On recovery, "Commands the Worker creates during Replay are matched against the Event History instead of being issued" ([Temporal docs](https://docs.temporal.io/encyclopedia/event-history/event-history-go)).
- **Why people use it.** It replaces hand-built state machines over [[Message Queues]], retry tables, cron jobs and saga coordinators with one function that can sleep for days, wait for a human, and retry a flaky API, and still finish. AI agents that run for "days to months" made it mainstream in 2026 ([Temporal, Sept 2026](https://temporal.io/blog/temporal-raises-usd550m-series-e-at-usd12-55b-valuation-ai)).
- **Four architectures in late 2026.**
    - *History server* (Temporal, Cadence): a cluster stores an append-only event history per workflow; stateless workers replay it.
    - *Library over a database* (DBOS, Vercel Workflow off-platform): the application checkpoints straight into Postgres tables; no orchestrator.
    - *Log-centric engine* (Restate): a replicated log plus per-partition processors holds each invocation's journal.
    - *Workflows on actors* (Dapr Workflow, Azure Durable Functions): one [[Virtual Actors|virtual actor]] per workflow instance owns its history.
    - Managed serverless versions: AWS Lambda durable functions, Cloudflare Workflows, Vercel Workflows.
- **The catch.** A step that was running when the process died runs again. Durable execution gives *exactly-once recording of results*, not exactly-once *effects*; for that, each external call needs an idempotency key, and only steps that are themselves database transactions in the same database as the checkpoint get true once-and-only-once ([Stonebraker et al., CIDR 2026](https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf)). See [[Idempotency and Exactly-Once Effects]] (planned).

## ***The Problem***
---
*Business processes span many services and much time, but processes crash, deploys restart them, and networks drop replies. Without a runtime that remembers progress, every team rebuilds the same fragile state machine.*

Take "when an order is placed: reserve stock, charge the card, wait up to 3 days for the warehouse to confirm, then email the customer; if the charge fails, release the stock". Written as one function it is ten lines. Run in production it must answer:

| Question | Hand-rolled answer | What goes wrong |
|---|---|---|
| Where did we get to before the crash? | A `status` column updated after each step | Crash between the step and the update: step repeats or is lost |
| How do we wait 3 days? | A cron job scanning for due rows | Polling load, missed or double wakeups |
| How do we retry the payment API? | A retry queue with backoff ([[Reliability Patterns]]) | Retries scattered across code; poison messages |
| How do we undo after a later failure? | Compensating actions ([[Distributed Transactions#Sagas: Giving Up Atomic Isolation\|sagas]]) | Compensations triggered from many places, easy to miss |
| Who owns the order while it runs? | A lock or lease per order ([[Leases and Fencing]]) | Two workers both continue the same order |

Each answer is a small distributed systems problem, and together they turn a ten-line function into a state machine smeared across a database, a queue and a scheduler. Durable execution moves all five answers into a runtime: progress, timers, retries, compensation and ownership.

## ***Foundations***
---
*Everything rests on three ideas: a durable log of step results, deterministic re-execution of the code between steps, and idempotent steps. The guarantee you get is the intersection of the three.*

### Three Ingredients

1. **A journal per workflow.** Every durable action is appended: "Each durable action (steps, state updates, timers, RPCs, promises) is an entry in the invocation's journal" ([Restate, Feb 2025](https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/)). Temporal calls this the Event History; DBOS stores it as rows in `operation_outputs`, keyed by workflow ID and a "monotonically increasing ID of the step" ([DBOS system tables](https://docs.dbos.dev/explanations/system-tables)). This is [[Write-Ahead Logging]] for application code, and recovery from it is a form of [[Checkpointing]].
2. **Deterministic replay.** After a crash, the runtime runs the workflow function again from the start. Each step call first checks the journal: if a result is recorded, it returns the recorded result and does nothing else. DBOS: "Steps that already have checkpoints return their saved output instead of running again" ([architecture](https://docs.dbos.dev/architecture)). For this to land back in the same place, the code between steps must make the same calls in the same order. Temporal defines a deterministic workflow as one that "produces the same Commands in the same sequence given the same input" ([docs](https://docs.temporal.io/encyclopedia/event-history/event-history-go)).
3. **Idempotent steps.** A step interrupted mid-flight has no recorded result, so it runs again. DBOS says steps "should be idempotent" for exactly this reason ([architecture](https://docs.dbos.dev/architecture)).

The split of responsibilities is sharp: anything non-deterministic (time, randomness, network calls, database reads) goes *inside* a step, whose result is recorded; everything *between* steps is pure orchestration logic that can be replayed freely. Dapr's rule is typical: workflows "must not interact with global variables, environment variables, the file system, or make network calls" and must use `context.CurrentUtcDateTime` instead of the clock ([Dapr docs](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-features-concepts/)).

### The Replay Invariant

Write a workflow as a function $W$ of its input $x$ and the results $r_1, \dots, r_k$ of the steps it has seen so far, returning the next command (call step $s$ with arguments $a$, start a timer, complete). A journal is the recorded sequence $\langle (c_1, r_1), (c_2, r_2), \dots, (c_n, r_n) \rangle$. Replay is safe exactly when

$$
\forall\, k < n:\quad W(x,\ r_1, \dots, r_k) \;=\; c_{k+1}
$$

*Reading:* given the same input and the same recorded results, the code asks for the same next command it asked for originally, at every point in the journal. Then replay walks the journal without executing anything, and execution resumes for real at command $n+1$.

*Worked example.* The journal for order 42 holds $c_1 = $ `reserve(sku=7, qty=1)` with $r_1 = $ `ok`, and $c_2 = $ `charge(42, $30)` with $r_2 = $ `ch_91`. A new deploy inserts a fraud check before the charge. Replaying the new code: $W(x) = c_1$ matches; $W(x, \text{ok}) = $ `fraudCheck(42)` but the journal says `charge`. The invariant fails at $k = 1$, and the runtime must stop rather than guess. Temporal treats this as a retried Workflow Task failure, not a failed workflow: "non-deterministic failures do not fail the Workflow Execution by default" ([docs](https://docs.temporal.io/encyclopedia/event-history/event-history-go)). Fixing it is the job of [[#Changing Code Under Running Workflows|versioning]].

### Exactly-Once Is About Results, Not Effects

What a durable runtime can promise for each step $s$ of workflow $w$:

$$
\big|\{\text{recorded results for } (w, s)\}\big| \le 1
\qquad\text{and}\qquad
\#\text{executions}(w, s) \ge 1 \text{ if } w \text{ completes}
$$

*Reading:* a step's result is recorded at most once and the workflow continues with that one result, but the step body may *execute* more than once, because a crash can land after the side effect and before the checkpoint. This is the same gap that makes exactly-once delivery impossible in [[Message Queues]], seen from the producer side.

Three ways to close it, from weakest to strongest:

| Step kind | Technique | Guarantee |
|---|---|---|
| External API (payment, email) | Pass an idempotency key derived from $(w, s)$; the API deduplicates ([[Reliability Patterns#Idempotency Tokens\|idempotency tokens]]) | Effect once, if the API honors keys for long enough |
| Write to another database | Unique constraint or upsert on $(w, s)$ | Effect once for that table |
| Transaction in the *same* Postgres as the checkpoint | Commit the step's writes and its journal row in one transaction | True once-and-only-once: "both the workflow log entry and the application database modifications commit atomically in a single Postgres transaction" ([CIDR 2026](https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf)) |

The CIDR paper is explicit that external calls are different: most platforms assume they are idempotent, and otherwise "defensive programming or human intervention" is needed ([Stonebraker, Zhou, Kraft, Li](https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf)).

### Worked Example: A Checkout That Crashes After the Charge

Workflow `order-42`, three steps, two workers A and B, Temporal-style history (event names from the [Temporal docs](https://docs.temporal.io/encyclopedia/event-history/event-history-go)).

| Time | Who | What happens | History after |
|---|---|---|---|
| t=0.00 s | Client | Start `order-42` | 1 `WorkflowExecutionStarted`, 2 `WorkflowTaskScheduled` |
| t=0.01 s | A | Runs workflow code to the first step; returns command `ScheduleActivityTask(reserve)` | 3 `WorkflowTaskStarted`, 4 `WorkflowTaskCompleted`, 5 `ActivityTaskScheduled(reserve)` |
| t=0.05 s | A | Runs `reserve`, reports `ok` | 6 `ActivityTaskStarted`, 7 `ActivityTaskCompleted(ok)`, then a new workflow task |
| t=0.10 s | A | Workflow code continues; schedules `charge` | ... `ActivityTaskScheduled(charge)` |
| t=0.30 s | A | Calls the payment API with key `order-42/charge`; the card is charged | (nothing recorded yet) |
| t=0.31 s | A | **Crashes** before reporting completion | Still `ActivityTaskScheduled(charge)` |
| t=10.3 s | Service | Activity times out; retry policy schedules attempt 2 | |
| t=10.4 s | B | Picks up attempt 2; calls the payment API again **with the same key**; the API returns the existing charge `ch_91` | `ActivityTaskStarted(attempt=2)`, `ActivityTaskCompleted(ch_91)` |
| t=10.5 s | B | Needs the workflow code in memory, so it **replays**: re-runs from the top, matches `reserve` against event 5 and takes `ok` from event 7, matches `charge` and takes `ch_91`, then schedules `email` for real | ... `ActivityTaskScheduled(email)` |

Three things to notice. The reservation did not run again on B: replay used the recorded result. The charge *did* run twice, and only the idempotency key stopped a double charge. And `ActivityTaskStarted` for attempt 2 is written only when the attempt closes, because it "carries the retry-attempt count" ([Temporal docs](https://docs.temporal.io/encyclopedia/event-history/event-history-go)), so the history never shows the lost attempt 1 as started.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Durable runtime (journal)
    participant A as Worker A
    participant B as Worker B
    participant P as Payment API
    C->>S: start order-42
    S->>A: run workflow
    A->>S: step reserve -> ok (recorded)
    A->>P: charge(key=order-42/charge)
    P-->>A: ch_91
    Note over A: crash before recording
    S->>B: retry step charge (timeout)
    B->>P: charge(key=order-42/charge)
    P-->>B: ch_91 (deduplicated)
    B->>S: record charge -> ch_91
    Note over B: replay: reserve from journal, charge from journal
    B->>S: step email (new)
```

## ***How We Got Here***
---
*The idea of making application code survive crashes by logging its interactions is a database research idea from the late 1990s. It became a product through Amazon SWF and Microsoft's Durable Task Framework, went mainstream with Uber's Cadence and Temporal, and in 2025 to 2026 became a feature of every major serverless platform.*

```mermaid
timeline
    1987 : Sagas for long-lived transactions
    1999 : Phoenix (Barga and Lomet) - applications survive crashes via logged interactions
    2007 : Phoenix/APP - recovery guarantees for component applications
    2012 : Amazon Simple Workflow (SWF) launches
    2017 : Azure Durable Functions alpha on the Durable Task Framework
    2019 : Temporal Technologies founded by Cadence creators
    2020 : Temporal v1.0, MIT licensed
    2025 : Restate log-centric engine design; Cloudflare Workflows GA; Lambda durable functions
    2026 : DBOS CIDR paper; Vercel Workflows GA; Temporal Worker Versioning GA
```

- **Sagas (1987).** Garcia-Molina and Salem split long-lived transactions into steps with compensations ([SAGAS](https://www.cs.princeton.edu/research/techreps/598)). A durable workflow is the natural runtime for a saga: the compensations are just code in a `catch` block that is guaranteed to run. See [[Distributed Transactions]].
- **Phoenix (1999 to 2007).** Barga and Lomet at Microsoft Research aimed to "enable application programs to survive system crashes" by logging the application's interactions with the database and keeping session state in logged tables ([HPTS 1999](https://www.microsoft.com/en-us/research/publication/phoenix-making-applications-robust/)). Phoenix/APP (IEEE IDEAS 2007) generalized this to component-based applications "based on the notion of recovery guarantees" ([paper page](https://www.microsoft.com/en-us/research/?p=154202)). The core move, log nondeterministic inputs and replay deterministic code, is what every engine below does.
- **SWF and Durable Task Framework (2012 to 2017).** Samar Abbas worked on Amazon SWF, "launched in early 2012", then co-built the Azure Durable Task Framework as a hackathon project ([Abbas, 2020](https://temporal.io/blog/samars-journey)). Azure Durable Functions (alpha July 2017) wrapped it so "we let you write orchestrators and activities as Functions", with "Automatic persistence and check-pointing of program state" ([Azure blog](https://azure.github.io/AppService/2017/07/06/Alpha-Preview-for-Durable-Functions.html)).
- **Cadence and Temporal (2015 to 2020).** Abbas and Maxim Fateev joined Uber in 2015 and built Cadence, which "quickly became popular among developers" inside Uber; they left to found Temporal in October 2019, and Temporal v1.0.0 shipped in October 2020 under MIT ([Abbas, 2020](https://temporal.io/blog/samars-journey)). Cadence continued as an Uber-led open-source project; by 2023 Uber described it as "a 6+ year project" used by "over 1000 services" ([Uber, June 2023](https://www.uber.com/gb/en/blog/announcing-cadence/)), and the two have "diverged" since 2019 ([Cadence FAQ](https://cadenceworkflow.io/faq/cadence-vs-temporal)).
- **The database comeback (2024 to 2026).** DBOS, from Stonebraker's group, argued the journal should simply be Postgres rows and the runtime a library. Restate argued the opposite way, for a purpose-built log engine rather than "just use Postgres" ([Restate, Feb 2025](https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/)). Meanwhile cloud platforms shipped built-in versions: Cloudflare Workflows GA April 7, 2025 ([Cloudflare](https://blog.cloudflare.com/workflows-ga-production-ready-durable-execution/)), Lambda durable functions December 2, 2025 ([AWS](https://aws.amazon.com/about-aws/whats-new/2025/12/lambda-durable-multi-step-applications-ai-workflows)), Vercel Workflows GA April 16, 2026 ([Vercel](https://vercel.com/blog/a-new-programming-model-for-durable-execution)).

## ***How It Works***
---
*All engines keep a per-workflow journal and replay code against it; they differ in where the journal lives, who dispatches work, and what owns a workflow while it runs. Those choices set the latency per step, the failure domain and the operational cost.*

### Architecture 1: History Server (Temporal, Cadence)

The Temporal Service is a cluster of independently scaled services over a persistence store: a stateless Frontend gateway, History (each workflow's mutable state, timers and internal queues, split into a fixed number of shards chosen by hashing the Workflow Id and Namespace), Matching (the task queues Workers poll) and an internal Worker service for system workflows ([Temporal Server docs](https://docs.temporal.io/temporal-service/temporal-server)). Production persistence is Cassandra, PostgreSQL or MySQL, with SQLite for development only ([persistence docs](https://docs.temporal.io/temporal-service/persistence)).

```mermaid
flowchart LR
    Client -->|start / signal| FE[Frontend]
    FE --> H[History service<br/>fixed shards, hashed by workflow ID]
    H --> DB[(Persistence:<br/>Cassandra / Postgres / MySQL)]
    H --> M[Matching service<br/>task queues]
    M -->|long poll| W1[Worker 1]
    M -->|long poll| W2[Worker 2]
    W1 -->|RespondWorkflowTaskCompleted<br/>with Commands| FE
```

- **Unit of work.** A *Workflow Task* runs workflow code until it blocks; the worker answers with one `RespondWorkflowTaskCompleted` call carrying *Commands* such as `ScheduleActivityTask`, `StartTimer`, `CompleteWorkflowExecution`. Plain computation sends no command ([Temporal docs](https://docs.temporal.io/encyclopedia/event-history/event-history-go)).
- **Commands become events.** The service turns each command into events in the workflow's history and persists them, so histories survive crashes.
- **Failure detection by timeout.** A workflow task not completed within the Workflow Task Timeout (10 s by default) is treated as a crashed worker: `WorkflowTaskTimedOut` is recorded and a new task scheduled ([docs](https://docs.temporal.io/encyclopedia/event-history/event-history-go)).
- **Workers are stateless and cache-warm.** A worker that still has the workflow in memory only processes new events; a cold worker fetches the whole history and replays.
- **Bounded histories.** A history is limited to "51,200 Events or 50 MB", with warnings at 10,240 events or 10 MB, and by default at most 2,000 pending activities, child workflows, signals or cancellations of each kind ([limits](https://docs.temporal.io/workflow-execution/limits)). Long-lived workflows call *Continue-As-New*, which closes the run and starts a fresh history with carried-over state.

The service owns ownership: each workflow ID maps to one history shard, so only one place appends to a history, the same single-writer-per-key design as [[Partitioning]] plus [[Leases and Fencing]].

### Architecture 2: Library Over Postgres (DBOS)

- **No orchestrator.** DBOS is a library: "There's no separate orchestration server and no infrastructure required besides Postgres" ([architecture](https://docs.dbos.dev/architecture)). The journal is tables in a *system database*: `workflow_status`, `workflow_input`, `workflow_output`, `operation_outputs` (one row per step, keyed by `workflow_uuid` and `function_id`), plus `notifications`, `workflow_events`, `streams`, `queues` ([system tables](https://docs.dbos.dev/explanations/system-tables)).
- **Cost per step.** One database write per step, plus two per workflow (inputs at start, outcome at end) ([architecture](https://docs.dbos.dev/architecture)).
- **Dispatch through the database.** Clients insert a workflow row; "Application servers poll the table for workflows to dequeue and execute", with locking clauses so "each workflow is dequeued by exactly one worker" ([Kraft, 2026](https://dbos.dev/blog/postgres-is-all-you-need-for-durable-execution)). This is the Postgres-as-queue pattern from [[Message Queues]] (`SKIP LOCKED`).
- **Duplicates fenced by constraints.** If two workers run the same workflow at once, Postgres integrity constraints let them "detect the duplicate work on checkpoint and back off" ([Kraft](https://dbos.dev/blog/postgres-is-all-you-need-for-durable-execution)): the unique step key is the fencing token.
- **Recovery.** Find `PENDING` workflows, restart each with its checkpointed inputs, return saved outputs for checkpointed steps, and resume at "the first step without a checkpoint" ([architecture](https://docs.dbos.dev/architecture)). A single node does this at startup; a fleet needs a coordinator (DBOS Conductor, which is "off your workflows orchestration path") to know whose workflows to recover.
- **Throughput.** DBOS reports about 20,000 workflows or steps per second on one 16-vCPU Postgres server in its benchmarks ([architecture](https://docs.dbos.dev/architecture)).
- **Transactional steps.** Because the journal shares a database with application data, a step that is a database transaction commits its effects and its journal row together, the once-and-only-once case above. The CIDR 2026 paper builds on this to argue for database-style correctness in workflows, comparing saga compensation with physical backout: under uniform load with 50 workers backout reached 397.9 orders/s vs 319.0 for sagas but with a 48.8% abort rate, and under skew (Zipf 0.9) sagas won, 67.1 vs 24.8 orders/s ([CIDR 2026](https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf)).

### Architecture 3: Log-Centric Engine (Restate)

- **One binary, log first.** Restate is "a self-contained complete stack, centered around a command log and event-processor, shipping as a single Rust binary" ([Restate, Feb 2025](https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/)). Handlers are ordinary stateless services that the server invokes.
- **Commit = log append.** Events go first to Bifrost, an embedded replicated log ("think of Bifrost as the transaction WAL"); committing a step is one quorum write, one network round trip. Data is snapshotted to object storage ([[Logs and Streaming]], [[Object Storage]]).
- **Partition processors.** Each log partition has a processor that tails it and keeps derived state in RocksDB, rebuildable from the log; leaders dispatch invocations, followers are hot standbys, and "Epoch numbers let a new leader fence out an old one". A Raft-backed metadata store gives the control plane compare-and-swap ([[Raft]], [[Leases and Fencing]]).
- **Keys, not partitions.** Virtual Object keys, workflow IDs and idempotency keys hash to partitions, which applications never see, so the partition count can change ([Restate](https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/)).
- **Virtual Objects.** Keyed handlers with state where "Only one handler can modify state at a time", and state updates "are recorded alongside execution steps for consistency" ([Restate docs](https://docs.restate.dev/concepts/durable_execution)), which is the [[Virtual Actors]] model fused with durable execution. Duplicate requests with the same idempotency key "return the same result as the original request".
- **Suspension.** On FaaS platforms a handler waiting for an event can be suspended entirely, so long waits cost nothing.

### Architecture 4: Workflows on Actors (Dapr, Durable Functions)

- **One actor per workflow.** In Dapr, "A new instance of the workflow actor is activated for every workflow instance", and the engine runs inside the sidecar ([Dapr docs, v1.19](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-architecture)). The actor's single-activation guarantee is what keeps two hosts from advancing the same workflow, so its correctness inherits the duplicate-activation caveats in [[Virtual Actors#Single Activation Is a Lease Problem|Virtual Actors]].
- **History in the actor state store.** "Workflows save their state incrementally by appending to a history log". Activities run on short-lived activity actors that "store no state of their own" and send results back to the workflow actor.
- **Reminders drive progress.** Before running app code, an actor sets a one-shot reminder so that after a host crash "the reminder will reactivate the corresponding actor and the execution will be retried, forever". Dapr notes this makes workflows a poor fit for "latency-sensitive workloads" ([docs](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-architecture)).
- **Replay.** On each completion "the workflow engine schedules the workflow function to run again", completed tasks return stored results ([features](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-features-concepts/)). Azure Durable Functions, on the Durable Task Framework, uses the same orchestrator and activity split.

### Waiting, Timers and Signals

| Need | Primitive | Durable because |
|---|---|---|
| Sleep for 3 days | Durable timer (`StartTimer`, `step.sleep`, DBOS `sleep`) | The wake-up time is a journal entry; any worker fires it |
| Wait for a human or webhook | Signal / external event / `waitForEvent` / durable promise | The event is journaled when it arrives, even before the workflow waits: Dapr saves an early event "in history and consumed when the workflow requests it" ([Dapr](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-features-concepts/)) |
| Fan out 10,000 tasks | Child workflows | Each child has its own history, keeping the parent under history limits |
| Run forever (a subscription, an agent loop) | Continue-As-New | Truncates history while keeping logical identity |

Waiting is where the serverless versions earn their keep: Lambda durable functions "suspend execution without incurring compute charges" for up to one year ([AWS docs](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html)).

### Changing Code Under Running Workflows

Because replay re-runs today's code against yesterday's journal, any change to the order or number of steps breaks in-flight workflows (the fraud-check example above). Three tools:

1. **Patching in code.** `if patched("fraud-check") { ... }`: the patch marker itself is journaled, so old workflows replay down the old branch. Dapr and Temporal both document this ([Dapr](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-features-concepts/); [Temporal Go versioning](https://docs.temporal.io/develop/go/workflows/versioning)).
2. **Pinning workflows to the code they started on.** Temporal Worker Versioning (GA March 30, 2026) sets a behavior per workflow type: `PINNED` ("Workflows stay on the Worker version where they started for their entire lifetime") or `AUTO_UPGRADE` ([Temporal](https://temporal.io/blog/ga-worker-versioning-public-preview-upgrade-on-continue-as-new)). DBOS records `application_versions` in its system database for the same purpose ([system tables](https://docs.dbos.dev/explanations/system-tables)).
3. **Upgrade at a boundary.** Temporal's Upgrade on Continue-As-New (public preview) lets a pinned long-running workflow move to the new version at its next Continue-As-New, so each run stays on one version.

This is the durable-execution version of [[Online Schema Change]]: old data (journals) must stay readable by new code, and [[Safe Configuration Rollout]] style ramping applies to workers.

### The Systems Side by Side

| System | Journal lives in | Who dispatches | Single owner per workflow via | Step commit cost | Notes |
|---|---|---|---|---|---|
| Temporal / Cadence | History service + Cassandra, PostgreSQL or MySQL | Matching service task queues | Fixed history shards, hashed by workflow ID | Worker to service round trip plus persistence write | 51,200-event cap; Continue-As-New |
| DBOS | Your Postgres (`operation_outputs`) | Workers poll Postgres | Row locks and unique `(workflow_uuid, function_id)` | One Postgres write | Transactional steps are once-and-only-once |
| Restate | Bifrost replicated log, snapshots to object store | Partition processor leaders | Partition leader epochs | One log quorum write | Virtual Objects, suspension on FaaS |
| Dapr Workflow | Actor state store | Actor reminders via Scheduler | Workflow actor single activation | State-store write plus reminder | Not for latency-sensitive work |
| AWS Lambda durable functions | Managed checkpoints | Lambda | Managed | Managed | Up to 1 year; no compute while waiting |
| Cloudflare Workflows | Managed per instance | Workers | Managed | Managed | State kept 3 days (Free) or 30 days (Paid) by default |
| Vercel Workflows | Event log (Postgres or in-memory off Vercel) | Platform queues | Managed | Managed | Each step its own function invocation |

## ***Where It Is Now***
---
*As of December 2026, durable execution is a standard building block: Temporal is a large company, every major serverless platform has a built-in version, and the Postgres-library approach has academic backing. The driving workload is long-running AI agents.*

- **Temporal.** Raised a $550M Series E at a $12.55B valuation on September 14, 2026, reporting more than 4,300 paying customers (up 139% year over year), 1.9 trillion billable actions in August, and OpenAI's use growing 60-fold in under a year ([Temporal](https://temporal.io/blog/temporal-raises-usd550m-series-e-at-usd12-55b-valuation-ai)). At Replay 2026 (May) it announced Serverless Workers, where "Temporal invokes the Worker when tasks arrive, and the Worker shuts down when the tasks are done", plus Workflow Streams for streaming LLM tokens and Standalone Activities, both in public preview ([The New Stack, May 7, 2026](https://thenewstack.io/temporal-replay-2026-news/)). Worker Versioning went GA in March 2026 ([Temporal](https://temporal.io/blog/ga-worker-versioning-public-preview-upgrade-on-continue-as-new)).
- **DBOS.** The CIDR 2026 paper (January) by Stonebraker, Zhou, Kraft and Li frames workflows as a database correctness problem ([paper](https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf)); DBOS's "Postgres is all you need" argument was updated in November 2026 ([Kraft](https://dbos.dev/blog/postgres-is-all-you-need-for-durable-execution)).
- **Restate.** 1.6 (February 11, 2026) added manual pause, resume and restart-from-journal-entry for invocations, and snapshots to Azure Blob and Google Cloud Storage ([Restate](https://restate.dev/blog/announcing-restate-1-6)).
- **Dapr.** Workflow docs for v1.19 (current as of December 2026) describe a preview "fast path" that runs activity bodies "without a reminder round trip through the Scheduler" ([Dapr docs](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-architecture)).
- **Cloud platforms.** AWS Lambda durable functions (December 2025, Python and Node.js at launch, now also Java, Go, Rust and .NET SDKs listed in the docs) run up to one year ([AWS docs](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html)); Cloudflare Workflows GA since April 2025; Vercel Workflows GA April 16, 2026, whose pitch is "Workflows eliminates the orchestrator entirely" ([Vercel](https://vercel.com/blog/a-new-programming-model-for-durable-execution)).
- **Convergence.** The lines between durable execution, [[Virtual Actors]] and queues are blurring: Restate Virtual Objects and Dapr Workflow-on-actors are both "keyed single writer plus journal", and agent schedulers in [[Agent-Level Scheduling for LLM Workloads]] increasingly assume a durable runtime underneath.

## ***Trade-offs & Open Problems***
---
*Durable execution trades latency and coding discipline for automatic recovery. The open problems are the edges of that trade: effects that cannot be made idempotent, code that changes under long-lived histories, and where the journal should live.*

- **Latency per step.** Every step pays at least one durable write before the next can start: a Postgres commit (DBOS), a log quorum (Restate), or a worker-to-service round trip plus persistence (Temporal). Batching several calls into one step cuts cost but widens the redo window.
- **Effects are only as idempotent as your APIs.** An email, an SMS, or a third-party API without idempotency keys can still happen twice. The engine narrows the window but cannot close it; see [[Reliability Patterns]] and [[End-to-End Data Integrity]].
- **Determinism is a footgun.** Reading the clock, iterating a hash map, or a library upgrade that changes call order breaks replay. Engines mitigate with SDK sandboxes and replay tests against recorded histories, a cousin of [[Deterministic Simulation Testing]].
- **Versioning long-lived workflows.** A workflow that runs for a year spans many deploys. Patches pile up in code; pinning keeps old code alive. No approach is free.
- **History growth.** Hard caps (Temporal's 51,200 events) force Continue-As-New and child-workflow designs; payloads in the journal grow storage, so DBOS advises storing references to large objects rather than the objects ([architecture](https://docs.dbos.dev/architecture)). Dapr keeps workflow state after completion unless purged ([docs](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-architecture)).
- **Where the journal lives.** Same database as your data (DBOS) gives transactional steps and one failure domain, but couples workflow load to your OLTP database ([[Database Admission Control]]). A separate engine (Temporal, Restate) isolates load but adds a system to run, and cross-system steps need idempotency. This is the open debate between DBOS and Restate.
- **Ownership under partitions.** Every engine needs one owner per workflow; a stale worker must be fenced. Constraints (DBOS), epochs (Restate), shards (Temporal) and actor activation (Dapr) are four forms of [[Leases and Fencing]], with the same failure modes in [[Gray and Fail-Slow Failures]].
- **Isolation between workflows.** Two workflows touching the same account interleave freely, as sagas do. The CIDR 2026 paper argues for database-style isolation and backout in workflows; how far that can go across services is open ([paper](https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf)).

## ***Resources***
---
*Start with Temporal's event-history walkthrough for the mechanics, the DBOS architecture page for the database view, and Restate's first-principles post for the log view; the CIDR 2026 paper is the research framing.*

**Papers**
- [Consistency and Correctness in Data-Oriented Workflow Systems](https://www.vldb.org/cidrdb/papers/2026/p9-stonebraker.pdf): Stonebraker, Zhou, Kraft, Li, CIDR 2026.
- [Phoenix: Making Applications Robust](https://www.microsoft.com/en-us/research/publication/phoenix-making-applications-robust/): Barga and Lomet, HPTS 1999.
- [Persistent Applications via Automatic Recovery](https://www.microsoft.com/en-us/research/?p=154202): Barga, Lomet et al., IDEAS 2007 (Phoenix/APP).
- [SAGAS](https://www.cs.princeton.edu/research/techreps/598): Garcia-Molina and Salem, 1987.

**Engineering posts**
- [The anatomy of a durable execution stack from first principles](https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/): Ewen, Farghal, Rohrmann, Restate, Feb 2025.
- [Postgres is All You Need for Durable Workflows](https://dbos.dev/blog/postgres-is-all-you-need-for-durable-execution): Peter Kraft, DBOS, May 2026 (updated Nov 2026).
- [A journey: Durable Task Framework, Uber, and open source](https://temporal.io/blog/samars-journey): Samar Abbas, Temporal, Oct 2020.
- [Announcing GA for Worker Versioning](https://temporal.io/blog/ga-worker-versioning-public-preview-upgrade-on-continue-as-new): Temporal, Mar 2026.
- [Announcing Cadence 1.0](https://www.uber.com/gb/en/blog/announcing-cadence/): Uber, June 2023.
- [Cloudflare Workflows is now GA](https://blog.cloudflare.com/workflows-ga-production-ready-durable-execution/): Cloudflare, Apr 2025.
- [A new programming model for durable execution](https://vercel.com/blog/a-new-programming-model-for-durable-execution): Vercel, Apr 2026.

**Docs**
- Temporal: [event history walkthrough](https://docs.temporal.io/encyclopedia/event-history/event-history-go), [workflow execution limits](https://docs.temporal.io/workflow-execution/limits).
- DBOS: [architecture](https://docs.dbos.dev/architecture), [system tables](https://docs.dbos.dev/explanations/system-tables).
- Restate: [durable execution concepts](https://docs.restate.dev/concepts/durable_execution), [1.6 release](https://restate.dev/blog/announcing-restate-1-6).
- Dapr: [workflow architecture](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-architecture), [features and concepts](https://docs.dapr.io/developing-applications/building-blocks/workflow/workflow-features-concepts/).
- AWS: [Lambda durable functions](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html).

**News and analysis**
- [Temporal raises $550M Series E](https://temporal.io/blog/temporal-raises-usd550m-series-e-at-usd12-55b-valuation-ai): Sept 2026.
- [Temporal reveals a serverless option](https://thenewstack.io/temporal-replay-2026-news/): The New Stack, May 2026.
- [Cadence vs Temporal](https://cadenceworkflow.io/faq/cadence-vs-temporal): Cadence project FAQ (self-described comparison).

## ***Related Notes***
---
*Durable execution is a write-ahead log for application code; these notes cover the log, the ownership and the retry machinery it is built from.*

- [[Message Queues]] — The task queues durable engines dispatch through, and why exactly-once delivery is impossible.
- [[Virtual Actors]] — Keyed single-writer objects; Restate Virtual Objects and Dapr Workflow are built on the same idea.
- [[Actor-Oriented Databases]] — Transactions and indexing across actors, the database side of the same model.
- [[Distributed Transactions]] — Sagas, which durable workflows make reliable to run.
- [[Reliability Patterns]] — Retries, backoff and idempotency tokens that every step needs.
- [[Idempotency and Exactly-Once Effects]] (planned) — Turning at-least-once step execution into once-only effects.
- [[Checkpointing]] — The same save-progress-and-resume idea for long computations.
- [[Write-Ahead Logging]] — The journal is a WAL whose records are step results.
- [[Logs and Streaming]] — Restate's journal is a replicated log.
- [[Leases and Fencing]] — Keeping one owner per workflow and fencing stale workers.
- [[Partitioning]] — Sharding workflows by ID across history shards or log partitions.
- [[Raft]] — Consensus under Restate's metadata store and many persistence layers.
- [[Online Schema Change]] — Evolving code against old journals is evolving schema against old data.
- [[Deterministic Simulation Testing]] — Testing replay and failure paths deterministically.
- [[Agent-Level Scheduling for LLM Workloads]] — Long-running agents, the workload driving adoption in 2026.
