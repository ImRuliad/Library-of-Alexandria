---
tags:
  - distributed-systems
  - consensus
  - replication
  - state-machine-replication
  - parallelism
  - multi-core
  - determinism
status: complete
sources:
  - https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf
  - https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf
  - https://arxiv.org/pdf/1311.6183
  - https://www.microsoft.com/en-us/research/?p=236793
  - https://arxiv.org/pdf/1404.6721
  - https://microsoft.com/en-us/research/?p=166605
  - https://www.cs.columbia.edu/~junfeng/papers/crane-sosp15.pdf
  - https://arxiv.org/pdf/1805.05152
  - https://search.usi.ch/en/publications/36351
  - https://repositorio.pucrs.br/dspace/bitstream/10923/18687/2/Boosting_Concurrency_in_Parallel_State_Machine_Replication.pdf
  - https://arxiv.org/pdf/1801.10228
  - https://blog.acolyer.org/2018/06/04/hyperledger-fabric-a-distributed-operating-system-for-permissioned-blockchains/
  - https://par.nsf.gov/servlets/purl/10326876
  - https://arxiv.org/pdf/2203.06871
  - https://ppopp23.sigplan.org/details/PPoPP-2023-papers/18/Block-STM-Scaling-Blockchain-Execution-by-Turning-Ordering-Curse-to-a-Performance-Bl
  - https://www.vldb.org/pvldb/vol16/p1-helt.pdf
  - https://arxiv.org/pdf/2207.02746
  - https://www.usenix.org/biblio/all-about-eve-execute-verify-replication-multi-core-servers
  - https://www.inf.usi.ch/pedone/Paper/2014/2014ICDCS.pdf
  - https://www.inf.usi.ch/pedone/Paper/2014/2014TRb.pdf
  - https://scofield626.github.io/doradd.pdf
  - https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster-replication-mta.html
  - https://dev.mysql.com/doc/refman/8.4/en/replication-features-transaction-inconsistencies.html
  - https://dev.mysql.com/doc/mysqld-version-reference/en/optvar-changes-8-4.html
  - https://commitfest.postgresql.org/patch/6267/
  - https://ethereum.org/roadmap/glamsterdam/
  - https://docs.cosmos.network/sdk/latest/experimental/blockstm.md
  - https://www.diariobitcoin.com/blockchain/aptos-presenta-block-stm-v2-para-escalar-la-ejecucion-paralela/
  - https://arxiv.org/html/2611.05882
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why Replicas Must Be Deterministic|Why Replicas Must Be Deterministic]]
    - [[#Conflicts and Commutativity|Conflicts and Commutativity]]
    - [[#Where the Order Comes From|Where the Order Comes From]]
    - [[#Pessimistic or Optimistic|Pessimistic or Optimistic]]
    - [[#How Much Parallelism Is There|How Much Parallelism Is There]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Scheduler and a Dependency Graph: CBASE|A Scheduler and a Dependency Graph: CBASE]]
    - [[#Worked Example: Five Commands, Two Workers|Worked Example: Five Commands, Two Workers]]
    - [[#When the Graph Is the Bottleneck|When the Graph Is the Bottleneck]]
    - [[#No Scheduler: P-SMR|No Scheduler: P-SMR]]
    - [[#Early Scheduling: Classes Mapped to Threads|Early Scheduling: Classes Mapped to Threads]]
    - [[#Guess and Check: Optimistic P-SMR|Guess and Check: Optimistic P-SMR]]
    - [[#Execute, Then Verify: Eve|Execute, Then Verify: Eve]]
    - [[#Execute, Order, Validate: Hyperledger Fabric|Execute, Order, Validate: Hyperledger Fabric]]
    - [[#Record and Replay: Rex and Crane|Record and Replay: Rex and Crane]]
    - [[#Execute, Replicate, Replay: Rolis|Execute, Replicate, Replay: Rolis]]
    - [[#The Order as a Gift: Block-STM and DORADD|The Order as a Gift: Block-STM and DORADD]]
    - [[#Keeping Backups Caught Up: MySQL and C5|Keeping Backups Caught Up: MySQL and C5]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Classic state machine replication runs every command one at a time on every replica, so a 32-core replica uses one core. Parallel SMR keeps the replicas identical while running non-conflicting commands at the same time, either by working out the conflicts before execution, by executing first and checking afterwards, or by recording one replica's choices and replaying them on the others.*

- **The bottleneck:** once ordering is fast (see [[Scaling Replicated State Machines]]), the single execution thread on each replica becomes the limit. Multithreading naively breaks replication, because thread timing makes replicas diverge.
- **The key fact:** commands that touch different data commute. Any order gives the same result, so only *conflicting* commands need a fixed order.
- **Three families:**
    1. **Order, then execute in parallel:** agree on a total order, then a scheduler (CBASE, early scheduling), a set of multicast groups (P-SMR) or the preset order itself (Block-STM, DORADD) lets independent commands run together.
    2. **Execute, then verify:** replicas run batches in parallel however they like, then compare hashes of the resulting state and roll back if they differ (Eve, and Hyperledger Fabric's execute-order-validate).
    3. **Execute on one, replay on the rest:** the leader runs transactions on all cores and replicates what happened, and followers replay it in parallel (Rex, Rolis, MySQL's multithreaded replica, C5).
- **Results:** Eve reached 6.5× over sequential execution on TPC-W with 16 threads; Rolis replicated 1.03 million TPC-C transactions per second on 32 cores; Block-STM ran up to 170k transactions per second, 17× its sequential baseline ([Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf), [Rolis](https://par.nsf.gov/servlets/purl/10326876), [Block-STM](https://arxiv.org/pdf/2203.06871)).
- **In production** (November 2026): parallel replay on database replicas is standard (MySQL 8.4 replicas are multithreaded by default), Block-STM runs in Aptos and is an opt-in executor in the Cosmos SDK, and Ethereum's Glamsterdam upgrade, in testing, adds block-level access lists to enable parallel execution.

## ***The Problem***
---
*Replication copies one machine's work onto several machines. If that work is single-threaded, every replica is single-threaded too, no matter how many cores it has. Making it multi-threaded without losing agreement is the whole problem.*

[[Replication|State machine replication]] says: start every replica in the same state, feed every replica the same commands in the same order, and require each command to be deterministic. Then every replica ends in the same state ([P-SMR](https://arxiv.org/pdf/1311.6183)). The easiest way to make execution deterministic is to run one command at a time.

That is fine while ordering is the slow part. Batching, pipelining, proxy leaders and multi-leader logs ([[Scaling Replicated State Machines]]) have made ordering fast, so sequential execution is often what's left:

| What happened | Number | Source |
|---|---|---|
| TPC-W on the H2 database, 16 threads, unreplicated | 7.5× the throughput of sequential execution | [Eve, OSDI 2012](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf) |
| A key-value store with only independent reads | Parallel execution on 8 threads gave about 3.15× sequential SMR | [P-SMR, ICDCS 2014](https://arxiv.org/pdf/1311.6183) |
| One Paxos stream feeding a multi-core in-memory database | Plateaued at about 0.42M transactions/s after about 10 threads; enqueueing into the stream took 68.7% of CPU at 30 threads | [Rolis, EuroSys 2022](https://par.nsf.gov/servlets/purl/10326876) |
| Meta MyRocks backups replaying a multi-threaded primary | Replication lag had reached "over two hours" | [C5, PVLDB 16](https://www.vldb.org/pvldb/vol16/p1-helt.pdf) |

Simply running commands on several threads doesn't work. Which thread grabs a lock first depends on timing, so two replicas given the same commands can interleave them differently and end in different states. [[Deterministic Transactions]] covers the database version of this problem across shards; this note is about using the cores *inside* each replica, and about keeping backup replicas from falling behind a multi-core primary.

## ***Foundations***
---
*Four ideas carry the topic: why determinism matters, which commands can safely run together, who decides the order, and whether you check conflicts before or after running.*

### Why Replicas Must Be Deterministic

*Replicas agree only on their inputs. If execution can take different paths from the same inputs, the replicas silently diverge.*

Sources of nondeterminism inside one server:

- **Thread interleaving:** which thread takes a lock first, which write lands last.
- **Data-structure order:** iterating a hash table whose layout depends on insertion timing. Eve had to wrap Java's `Hashtable` and `HashSet` so element order wouldn't create false divergence ([Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)).
- **Environment:** clocks, random numbers, file handles assigned by the OS. CBASE treats NFS create and delete as always dependent so file-handle assignment stays deterministic ([CBASE](https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf)).
- **Bugs:** data races. Eve found an H2 concurrency bug that showed up 73 times in 750,000 requests under unreplicated parallel execution ([Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)).

There are three ways to cope: prevent divergence (schedule so that conflicting commands never race), detect it (compare state afterwards), or remove the choice (record the one replica's interleaving and make the others follow it). Those three are the three families in the [[#TL;DR|TL;DR]].

### Conflicts and Commutativity

*Two commands conflict if one writes something the other reads or writes. Non-conflicting commands give the same result in either order, so they can run at the same time.*

Let $R_a$ and $W_a$ be the sets of objects command $a$ reads and writes. Following CBASE's and Eve's definitions ([CBASE](https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf), [Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)):

$$
\text{conflict}(a, b) \iff W_a \cap (R_b \cup W_b) \neq \varnothing \;\;\lor\;\; W_b \cap R_a \neq \varnothing
$$

$$
\neg\,\text{conflict}(a,b) \;\Rightarrow\; b(a(S)) = a(b(S)) \quad \text{for every state } S
$$

**In plain English:** two commands clash only if one of them writes something the other touches. If they don't clash, running $a$ then $b$ leaves the same state (and the same replies) as $b$ then $a$, so a replica may run them in either order, or at the same time.

**Worked example.** A key-value store, commands in agreed order:

| # | Command | Reads | Writes |
|---|---|---|---|
| 1 | `put(x, 5)` | — | x |
| 2 | `get(y)` | y | — |
| 3 | `put(y, 7)` | — | y |
| 4 | `get(x)` | x | — |

- 1 and 2: no overlap, so they commute. Run together.
- 2 and 3: 3 writes y, 2 reads y. Conflict. `get(y)` must see the old y on every replica, so 2 runs before 3.
- 1 and 4: conflict on x, so 4 runs after 1 and returns 5 everywhere.
- 3 and 4: no overlap. Run together.

A valid parallel schedule is: {1, 2} together, then {3, 4} together. Two steps instead of four, and every replica gets the same replies.

The catch is that $R$ and $W$ are often unknown until the command runs. A transfer that reads a balance and then decides which account to debit only knows its write set halfway through. That is the root of the pessimistic/optimistic split below.

### Where the Order Comes From

*Every approach still needs one order that all replicas respect for conflicting commands. They differ in when that order is fixed and by whom.*

```mermaid
flowchart LR
    subgraph OE["Order, then execute"]
        A1[Consensus orders commands] --> A2[Scheduler or groups find independent ones] --> A3[Workers run them in parallel]
    end
    subgraph EV["Execute, then verify"]
        B1[Batch agreed] --> B2[Each replica runs batch in parallel its own way] --> B3[Compare state hashes] --> B4{Match?}
        B4 -- yes --> B5[Commit]
        B4 -- no --> B6[Roll back, rerun sequentially]
    end
    subgraph ER["Execute, then replay"]
        C1[Leader runs on all cores] --> C2[Replicate what it did, in order] --> C3[Followers replay in parallel]
    end
```

| Family | Order fixed | Who executes first | Examples |
|---|---|---|---|
| Order-execute | Before execution, by consensus | All replicas, after ordering | CBASE, P-SMR, early scheduling, Block-STM, DORADD |
| Execute-verify | After execution, by comparing results | All replicas, speculatively | Eve, Hyperledger Fabric (execute-order-validate) |
| Execute-replay | During execution, on the leader | Leader only; followers replay | Rex, Crane, Rolis, MySQL multithreaded replica, C5 |

### Pessimistic or Optimistic

*You can declare conflicts up front and never be wrong, or guess and pay to fix mistakes. Most systems mix the two.*

- **Pessimistic (declared):** the application says which commands may conflict, usually by type and arguments. CBASE's default treats every pair as dependent, then lets the developer relax it with an operator matrix ([CBASE](https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf)). Being too cautious costs parallelism but never correctness.
- **Optimistic (checked):** run as if there are no conflicts, then detect them. Block-STM re-executes a transaction whose reads turn out stale ([Block-STM](https://arxiv.org/pdf/2203.06871)); Eve rolls a batch back if replicas disagree ([Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)).

The same idea appears in single-node concurrency control: locking versus optimistic validation ([[MVCC and Version Garbage Collection]], [[Distributed Transactions]]). The difference here is that the *outcome* must be identical on every replica, not just serializable.

### How Much Parallelism Is There

*Dependent commands force waiting, so their share caps the speedup. In practice they also cost synchronization, so the real ceiling is lower than the textbook one.*

Amdahl's law gives the upper bound. If a fraction $s$ of the work must run serially and the rest spreads over $k$ threads:

$$
\text{speedup} \;\le\; \frac{1}{s + \dfrac{1-s}{k}}
$$

**In plain English:** the serial part runs at one-thread speed no matter how many threads you add.

**Worked example (illustrative):** with 10% dependent commands ($s = 0.1$) and 8 threads, the bound is $1 / (0.1 + 0.9/8) = 1/0.2125 \approx 4.7\times$. The measured result for P-SMR at about that mix was much worse: it beat plain sequential SMR only up to about 10% dependent commands, because each dependent command made threads stop and synchronize ([P-SMR](https://arxiv.org/pdf/1311.6183)). Synchronization cost, not just serial work, is what most of the designs below try to cut.

## ***How We Got Here***
---
*The idea started in BFT systems in 2004, split into the three families around 2012 to 2015, and moved into blockchains and production databases from 2018 on.*

```mermaid
timeline
    title Parallel execution under replication
    2004 : CBASE adds a parallelizer between agreement and execution
    2012 : Eve executes first and verifies after
    2014 : P-SMR removes the scheduler with multicast groups
         : Optimistic P-SMR guesses dependencies and checks
         : Rex replicates one replica's lock order
    2015 : Crane uses deterministic multithreading under Paxos
    2018 : Hyperledger Fabric ships execute-order-validate
         : Early scheduling maps command classes to threads
    2019 : Lock-free dependency graph removes the scheduler lock
    2022 : Rolis replicates per-core Paxos streams
    2023 : Block-STM published, already running at Aptos
         : C5 keeps MyRocks backups caught up at Meta
    2025 : DORADD streams deterministic execution without epochs
    2026 : Ethereum schedules block-level access lists
```

**Agreement separated from execution (2004).** Kotla and Dahlin's CBASE inserted "a general parallelizer module" between the agreement stage and execution in a BFT system, turning the total order into a partial order using application-supplied rules ([DSN 2004](https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf)). See [[Byzantine Fault Tolerance]] for the agreement side.

**Three answers to nondeterminism (2012 to 2015).** Eve (OSDI 2012) dropped the need to predict conflicts exactly by checking results after the fact ([Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)). P-SMR (ICDCS 2014) removed the central scheduler entirely ([P-SMR](https://arxiv.org/pdf/1311.6183), [venue](https://www.microsoft.com/en-us/research/?p=236793)). Rex (EuroSys 2014) ran consensus on "partial-order traces" of one replica's nondeterministic decisions so the others could follow ([Rex](https://microsoft.com/en-us/research/?p=166605)), and Crane (SOSP 2015) made unmodified multithreaded servers deterministic instead ([Crane](https://www.cs.columbia.edu/~junfeng/papers/crane-sosp15.pdf)).

**Faster schedulers (2018 to 2022).** The Pedone group found that CBASE's single-lock dependency graph "rapidly becomes a bottleneck," and responded with early scheduling ([arXiv 2018](https://arxiv.org/pdf/1805.05152); extended in [JPDC 2022](https://search.usi.ch/en/publications/36351)) and a lock-free graph ([Middleware 2019](https://repositorio.pucrs.br/dspace/bitstream/10923/18687/2/Boosting_Concurrency_in_Parallel_State_Machine_Replication.pdf)).

**Blockchains and databases (2018 on).** Hyperledger Fabric (EuroSys 2018) built a permissioned blockchain on execute-order-validate ([Fabric](https://arxiv.org/pdf/1801.10228), [venue](https://blog.acolyer.org/2018/06/04/hyperledger-fabric-a-distributed-operating-system-for-permissioned-blockchains/)). Block-STM (PPoPP 2023) turned the block's fixed order into an advantage for optimistic execution ([Block-STM](https://arxiv.org/pdf/2203.06871), [venue](https://ppopp23.sigplan.org/details/PPoPP-2023-papers/18/Block-STM-Scaling-Blockchain-Execution-by-Turning-Ordering-Curse-to-a-Performance-Bl)). On the database side, Rolis (EuroSys 2022) and C5 (PVLDB 16) attacked replication of multi-core transaction engines ([Rolis](https://par.nsf.gov/servlets/purl/10326876), [C5](https://www.vldb.org/pvldb/vol16/p1-helt.pdf)).

## ***How It Works***
---
*Each design below answers the same question differently: how do replicas run many commands at once and still end up identical?*

### A Scheduler and a Dependency Graph: CBASE

*One scheduler thread takes commands in agreed order and builds a graph of who must wait for whom. Workers take any command whose predecessors are done.*

CBASE keeps BFT agreement unchanged. Committed requests go into the parallelizer, which keeps a DAG in which "vertices represent requests and directed edges represent dependencies" ([CBASE](https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf)):

- `insert()`: agreement adds the next committed request, with edges to every earlier, unfinished request it conflicts with.
- `next_request()`: a worker takes a request with no incoming edges.
- `remove_request()`: on completion, the request leaves the graph and its dependents may become ready.

Conflict rules come from the application. An operator concurrency matrix says which operation types conflict; an operator-plus-argument matrix refines it, for example `read(file A)` against `write(file B)`. The default treats all requests as dependent, which makes CBASE behave like sequential BASE, so a developer can start safe and refine.

Results: with 128 simulated disks, throughput rose to about 4,700 requests/s against about 50 for sequential BASE; on the IOZone file benchmarks, CBASE-FS reached about twice BASE-FS's throughput on modest hardware. On the sequential, client-bound Andrew-100 benchmark, BASE was about 4% faster ([CBASE](https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf)).

Why it stays correct: every replica builds the same graph from the same ordered input, and conflicting commands always run in the order of their graph edges. Non-conflicting ones may finish in different orders on different replicas, which is fine because they commute.

### Worked Example: Five Commands, Two Workers

*A dependency graph turns a sequence into a partial order. Here is the same input running on two workers.*

Agreed order: $c_1$ `put(a)`, $c_2$ `put(b)`, $c_3$ `get(a)`, $c_4$ `put(c)`, $c_5$ `get(b)`. Each takes one time unit.

Edges: $c_1 \to c_3$ (both touch a), $c_2 \to c_5$ (both touch b). $c_4$ has no edges.

| Time | Worker 1 | Worker 2 | Ready after this step |
|---|---|---|---|
| 1 | $c_1$ | $c_2$ | $c_3$, $c_4$, $c_5$ |
| 2 | $c_3$ | $c_4$ | $c_5$ |
| 3 | $c_5$ | idle | done |

Three time units instead of five. A second replica might run $c_4$ at time 2 on worker 1 instead, and $c_3$ on worker 2; the state and every reply are the same, because the only orderings that matter ($c_1$ before $c_3$, $c_2$ before $c_5$) are forced by the edges.

### When the Graph Is the Bottleneck

*A single lock on the shared graph serializes the scheduler and every worker. Lock-free graphs fix that; dropping the graph fixes it too.*

In CBASE's design the scheduler and all workers touch one graph under one lock. Alchieri, Dotti and Pedone found "the shared dependency graph rapidly becomes a bottleneck and performance does not increase with additional workers" ([early scheduling](https://arxiv.org/pdf/1805.05152)).

Escobar, Dotti, Alchieri and Pedone (Middleware 2019) treated the graph as an abstract type, the Conflict-Ordered Set (insert, get, remove), and compared three implementations ([Boosting concurrency](https://repositorio.pucrs.br/dspace/bitstream/10923/18687/2/Boosting_Concurrency_in_Parallel_State_Machine_Replication.pdf)):

| Implementation | Result |
|---|---|
| One coarse lock (CBASE-style) | Baseline |
| Fine-grained, hand-over-hand locking | Usually *slower* than coarse |
| Lock-free with lazy removal | Best in all scenarios; scaled with threads, linearly up to 64 in some cases; "more than 2.5×" over the earlier algorithms in some cases |

The techniques behind the lock-free version (atomic compare-and-swap, logical then physical deletion) are covered in [[Lock-Free Data Structures and Memory Ordering]].

### No Scheduler: P-SMR

*Instead of one ordered stream and a scheduler, P-SMR gives each worker thread its own ordered stream. Clients send independent commands to different streams and dependent ones to several.*

P-SMR (Marandi, Bezerra and Pedone, ICDCS 2014) parallelizes delivery as well as execution, so "no component plays a centralizing role in the execution of independent commands" ([P-SMR](https://arxiv.org/pdf/1311.6183)):

- Each of $k$ worker threads $t_i$ subscribes to its own multicast group $g_i$; all threads also share $g_{all}$.
- The client proxy applies a **command-to-group (C-G) function**, derived from the service's list of command dependencies, to choose which groups get each command.
- **Parallel mode:** a command sent to one group runs on that group's thread alone, which replies to the client.
- **Synchronous mode:** a command sent to several groups makes those threads meet. One designated thread waits for signals from the others, executes, replies, and releases them.

Atomic multicast guarantees that any two commands sharing a group are delivered in the same relative order at every replica, which is what keeps conflicting commands ordered. The prototype built atomic multicast from parallel Paxos instances.

```mermaid
sequenceDiagram
    participant C as Client proxy
    participant T1 as Thread 1 (g1)
    participant T2 as Thread 2 (g2)
    C->>T1: put(k1) to g1
    C->>T2: put(k2) to g2
    Note over T1,T2: Parallel mode: each runs alone
    C->>T1: scan(all) to g_all
    C->>T2: scan(all) to g_all
    T2->>T1: signal "reached scan"
    T1->>T1: execute scan
    T1->>C: reply
    T1->>T2: signal "continue"
```

Results reported by the paper:

- Independent reads on a key-value store: 8 threads gave about 3.15× sequential SMR and 2.75× the scheduler-based alternative, whose scheduler became CPU-bound.
- A replicated file system: about 3× SMR for reads and writes, where the scheduler-based version managed 1.1× to 1.2×.
- Dependent commands: sequential SMR stayed fastest at about 842K commands/s; P-SMR led only up to about 10% dependent commands.
- Skewed (Zipfian) load: P-SMR is limited by its busiest group, because the C-G mapping is static.

### Early Scheduling: Classes Mapped to Threads

*Decide ahead of time which threads handle which kinds of command. At run time the scheduler only drops each command into the right queues.*

Early scheduling ([Alchieri, Dotti, Pedone](https://arxiv.org/pdf/1805.05152)) groups commands into **classes** (for example "reads on shard 1", "writes on shard 1") and declares which classes conflict. An offline optimizer, solved with AMPL and KNITRO in the paper, assigns threads to classes:

- Every class gets at least one thread.
- A class that conflicts with itself is **sequential**: all its threads see every command and synchronize with a barrier.
- A class that doesn't is **concurrent**: its commands go round-robin to one of its threads.
- Two conflicting classes must share threads, and at least one of them must be sequential.

The scheduler then has no graph to maintain. On BFT-SMaRt with 3 replicas, early scheduling gave more than twice the late (graph-based) scheduler's throughput on read-only work, and under a skewed two-shard load reached 179 Kops/s against 22 Kops/s with 4 workers, because the late scheduler's shared graph let the hot shard slow the other one ([early scheduling](https://arxiv.org/pdf/1805.05152)). The trade is less freedom: a command can only run on its class's threads even when others are idle. An extended version appeared in JPDC 2022 as "Early scheduling on steroids" ([USI record](https://search.usi.ch/en/publications/36351)).

### Guess and Check: Optimistic P-SMR

*Clients can't see the state, so they over-declare dependencies. Optimistic P-SMR routes a command as if it were independent and checks, at the replica, whether that was safe.*

In a B+-tree, an insert usually changes one leaf but sometimes splits nodes up the tree. P-SMR's clients can't tell which, so they "conservatively assume that insert and delete are dependent" and send them to every thread ([opt-PSMR](https://arxiv.org/pdf/1404.6721)). Most of that serialization is wasted.

Optimistic P-SMR (Marandi and Pedone, arXiv 2014) uses two mappings:

- **Optimistic C-G:** route insert and delete by key, like reads.
- **Safety check at delivery:** the thread checks the command against current state, for example "will this insert split a node?" If not, it runs in parallel. If so, the command is resent with the conservative mapping as a dependent command.

For the B+-tree, splits are detectable before execution, so "rollbacks are never needed." With a mixed read, insert and delete workload, "opt-PSMR outperforms P-SMR by a factor of 2.4 times," and it stayed above sequential SMR even at 100% dependent commands, where plain P-SMR fell below SMR at about 50% ([opt-PSMR](https://arxiv.org/pdf/1404.6721)). The check is application-specific code the developer must write.

### Execute, Then Verify: Eve

*Let replicas run batches in parallel without trying to make them identical, then check whether they are. Divergence is caught, rolled back and rerun sequentially.*

Eve (Kapritsos, Wang, Quéma, Clement, Alvisi, Dahlin; OSDI 2012) reverses agree-then-execute ([Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)):

1. **Batch.** A primary groups requests into a batch with a sequence number.
2. **Mix.** Every replica runs the same deterministic **mixer**, which splits the batch into an ordered list of "parallelBatches" of requests unlikely to conflict, using read- and write-key tables. For TPC-W on H2, the keys were table names, because H2 lacked row-level locking.
3. **Execute.** Each parallelBatch runs on many threads with ordinary locking. Replicas don't need identical interleavings.
4. **Hash.** Application state lives in a copy-on-write Merkle tree. Each replica sends a token: the root hash, the outputs, the sequence number and the previous batch's hash.
5. **Verify.** Verification replicas run a PBFT-style agreement on tokens. Enough matching tokens commit the batch. A replica that diverged but is in the agreed view fetches only changed state through the Merkle tree. If no agreement forms, replicas roll back to the last committed batch and "re-execute the batch sequentially to guarantee progress."

A bad mixer can't break correctness: "a good mixer is just a performance optimization." It only causes rollbacks.

Eve takes two failure parameters, $u$ (failures of any kind) and $r$ (commission failures, i.e. wrong results). For the asynchronous configuration:

$$
n_E = u + \max(u, r) + 1, \qquad n_V = 2u + r + 1
$$

**In plain English:** $n_E$ replicas execute and $n_V$ take part in verification. More tolerance for wrong answers means more of each.

**Worked example:** for Byzantine tolerance with $u = r = f = 1$: $n_E = 1 + 1 + 1 = 3$ executors and $n_V = 2 + 1 + 1 = 4$ verifiers, matching [[Byzantine Fault Tolerance|PBFT's]] $3f + 1$. For crash-only with $u = 1, r = 0$: $n_E = 1 + 1 + 1 = 3$ and $n_V = 3$. In the paper's concurrency-bug mode ($r = 0$, $n_E = 2u + 1$), Eve claims to stay "safe, live, and correct despite up to u concurrency or omission faults," because a replica that hit a race produces a minority hash.

Results ([Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)):

| Measurement | Result |
|---|---|
| TPC-W on H2, 16 threads | 6.5× over sequential, near the unreplicated server's 7.5× |
| Against Remus primary-backup on Xen | 1,225 vs 235 requests/s (4.7×) |
| 1% conflicts and 1% mixer false negatives | 2.6× over sequential, about one rollback per 7 parallelBatches |
| H2 concurrency bug | Standard mixer: no manifestations; deliberately aggressive mixer: 82% of manifestations masked |

### Execute, Order, Validate: Hyperledger Fabric

*Fabric applies execute-first at the scale of a blockchain: some peers simulate transactions, a separate service orders them, and every peer validates them with a version check.*

Fabric (Androulaki et al., EuroSys 2018) rejected order-execute because sequential execution limits throughput and because "only one non-deterministic contract created with malicious intent is enough to bring the whole blockchain to a halt" ([Fabric](https://arxiv.org/pdf/1801.10228)):

1. **Execute.** Endorsing peers simulate a transaction against local state, without coordination, producing a **readset** (keys and versions read) and **writeset**, and sign it.
2. **Order.** The ordering service puts endorsed transactions into blocks. It is "entirely unaware of the application state."
3. **Validate.** Every peer, deterministically and in block order, checks the endorsement policy, then runs an MVCC check: if any version in the readset is no longer current, the transaction is invalid. Valid writesets are applied. Invalid transactions stay in the ledger, marked invalid.

The difference from Eve: Fabric doesn't roll back and retry. A conflicting transaction simply fails and the client resubmits. The paper reported over 3,500 transactions per second end-to-end in "certain popular deployment configurations" ([Fabric](https://arxiv.org/pdf/1801.10228)).

### Record and Replay: Rex and Crane

*If one replica's thread interleaving is the source of disagreement, agree on that interleaving instead of trying to avoid it.*

- **Rex** (Guo et al., EuroSys 2014) lets a primary execute freely and records its nondeterministic decisions as "partial-order traces." Consensus runs on those traces, and the other replicas replay them. On 12-core machines it reported up to 16× the throughput of standard replicated state machines ([Rex](https://microsoft.com/en-us/research/?p=166605)).
- **Crane** (Cui et al., SOSP 2015) aims at unmodified servers. It runs Paxos on incoming socket calls and uses the PARROT deterministic multithreading scheduler so synchronization happens in the same order everywhere. "Time bubbling" agrees on deterministic waits between bursts of requests. Across Apache, Mongoose, ClamAV, MediaTomb and MySQL, mean overhead was 34.19% over unreplicated execution, mostly from deterministic scheduling ([Crane](https://www.cs.columbia.edu/~junfeng/papers/crane-sosp15.pdf)).

### Execute, Replicate, Replay: Rolis

*Rolis runs one Paxos stream per CPU core, so replication scales with execution. A watermark across streams tells everyone which transactions are safe.*

Rolis (Shen, Khanna, Angel, Sen, Mu; EuroSys 2022) targets multi-core in-memory transaction engines ([Rolis](https://par.nsf.gov/servlets/purl/10326876)):

1. **Execute.** The leader runs transactions speculatively on Silo, an in-memory optimistic database. Each committed transaction gets a timestamp from the CPU's `rdtscp` counter.
2. **Replicate.** Each worker thread has its own Paxos stream and batches its transactions (1,000 per log entry for TPC-C). Streams don't coordinate.
3. **Watermark.** Every 0.5 ms each replica computes
$$
W = \min_{s \,\in\, \text{streams}} \; \text{latest durable timestamp}(s)
$$
4. **Release and replay.** Transactions below the watermark are safe: the leader releases their results to clients, and followers replay them in parallel, using compare-and-swap on `<epoch, timestamp>` so the newest write to each record wins.

**In plain English:** each stream is in timestamp order, so once every stream is durable past some time $W$, nothing older than $W$ can still be missing from any stream.

**Worked example:** three streams are durable up to timestamps 105, 98 and 110. Then $W = 98$. A transaction on stream 3 with timestamp 104 is already durable but not released, because stream 2 might still deliver a transaction at timestamp 99 to 104 that it must be ordered after. Once stream 2 reaches 106, $W$ becomes 105 and the timestamp-104 transaction is released.

**Failover:** the new leader commits no-ops to end the old epoch, replays up to the old epoch's watermark, and discards transactions above it, which were never released. Recovery took about 1.5 to 2 seconds with a 1-second heartbeat timeout.

**Results** (3 replicas, 32-core Azure VMs): 1.03M TPC-C transactions/s at 32 cores, 68.8% of unreplicated Silo, with median latency 49.41 ms; up to 10.3M transactions/s on YCSB++, 77.3% of Silo. Median YCSB++ latency was 70.06 ms against 83.01 ms for Calvin and 21.48 ms for two-phase locking. The authors note "the major limitation of Rolis is that it does not (yet) support sharding" ([Rolis](https://par.nsf.gov/servlets/purl/10326876)).

### The Order as a Gift: Block-STM and DORADD

*When the total order is already fixed before execution, it tells every thread exactly which earlier writes each read should see. That makes optimistic execution deterministic.*

**Block-STM** (Gelashvili, Spiegelman, Xiang, Danezis, Li, Malkhi, Xia, Zhou; PPoPP 2023) executes a block of transactions whose order is fixed and must produce the same result as running them one by one in that order ([Block-STM](https://arxiv.org/pdf/2203.06871)):

- **Multi-version memory:** a read by transaction $i$ returns the write from the highest-indexed transaction below $i$ that wrote that key.
- **Optimistic execution and validation:** threads run transactions speculatively, then validate that their reads are still what multi-version memory would return. A failed validation aborts that incarnation and re-validates later transactions.
- **ESTIMATE markers:** when a transaction aborts, its previous writes are marked as estimates. A later transaction that reads one knows it depends on the aborted one and waits, so no dependency graph is computed in advance.
- **Collaborative scheduler:** threads share atomic counters for the lowest pending execution and validation task.

Results: up to 110k tps on Diem benchmarks and 170k tps on Aptos benchmarks with 32 threads, 20× and 17× the sequential baseline; under high contention up to 50k and 80k tps; on a fully sequential workload, overhead was "at most 30%." It runs in production at Aptos ([Block-STM](https://arxiv.org/pdf/2203.06871)).

**DORADD** (Liu, Unal, Parkinson, Kogias; PPoPP 2025) is a deterministic parallel runtime that sits behind an external sequencer such as [[Raft]] or [[Paxos]] ([DORADD](https://scofield626.github.io/doradd.pdf)):

- Each procedure declares its resource set up front.
- A single logical dispatcher, pipelined across cores, builds a dependency DAG and puts ready procedures in a runnable set; workers that finish a procedure release its dependents themselves.
- Unlike Calvin's epochs and Caracal's batches ([[Deterministic Transactions]]), requests stream through without epochs, and workers never busy-wait.

It reported up to 2.5× Caracal's throughput with far lower tail latency. Replicated behind an active primary-backup sequencer, where the primary doesn't wait for the backup to execute, it reached 1.28M requests/s against 1.31M unreplicated; the prototype doesn't implement durable logging ([DORADD](https://scofield626.github.io/doradd.pdf)).

### Keeping Backups Caught Up: MySQL and C5

*In primary-backup replication the primary runs on many cores and the backups replay its log. If replay is coarser than the primary's concurrency control, backups fall behind without limit.*

**MySQL's multithreaded replica.** The source tracks each transaction's **writeset**, the rows it wrote; two transactions writing the same row "are considered to be dependent, and must be applied in order." Dependencies go into the binary log as a "logical clock": each transaction carries a `sequence_number` and the `last_committed` sequence number it depends on ([MySQL 8.4 manual](https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster-replication-mta.html)).

**Worked example:**

| Transaction | Rows written | `sequence_number` | `last_committed` | Replica can start when |
|---|---|---|---|---|
| T1 | r1 | 1 | 0 | Immediately |
| T2 | r2 | 2 | 0 | Immediately, beside T1 |
| T3 | r1 | 3 | 1 | T1 has committed; may run beside T2 |
| T4 | r2, r3 | 4 | 2 | T2 has committed |

DDL, binary log rotation, foreign-key writes and writeset history limits force extra dependencies ([MySQL 8.4 manual](https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster-replication-mta.html)).

**C5** (Helt, Sharma, Abadi, Lloyd, Faleiro; PVLDB 16) proves that replaying at transaction granularity cannot keep up with a two-phase-locking primary that has enough cores, and that page granularity has the same problem ([C5](https://www.vldb.org/pvldb/vol16/p1-helt.pdf)). Its fix:

- **Row granularity:** a scheduler keeps a FIFO queue per row in log order. A write runs once it reaches the head of its row's queue; writes to different rows run in parallel. This "never imposes more ordering constraints" than the primary did.
- **Snapshots for readers:** per-row order alone could expose half-applied transactions, so read-only queries read a snapshot that is always a complete prefix of the log (monotonic prefix consistency; see [[Consistency Models]]).

At Meta, backup lag on MyRocks had reached "over two hours" with the earlier protocols; "C5-MyRocks eradicated the issue, keeping lag below three seconds." On an optimized TPC-C Payment workload, the transaction-granularity KuaFu protocol peaked at 6,889 transactions/s while the primary ran 9,105, and C5 kept up ([C5](https://www.vldb.org/pvldb/vol16/p1-helt.pdf)). Getting the log to backups is covered in [[Change Data Capture]] and [[Write-Ahead Logging]].

### Side by Side

*The designs differ in what the application must declare, who pays when a guess is wrong, and whether replicas can detect wrong answers.*

| System | Family | Conflicts known how | Wrong guess costs | Catches divergence? |
|---|---|---|---|---|
| CBASE (2004) | Order-execute | Declared rules | Lost parallelism | No |
| P-SMR (2014) | Order-execute | Declared C-G function | Lost parallelism | No |
| Optimistic P-SMR (2014) | Order-execute | Optimistic route + safety check | Resend as dependent | No |
| Early scheduling (2018) | Order-execute | Declared classes | Idle threads | No |
| Eve (2012) | Execute-verify | Mixer guess, verified | Rollback and sequential rerun | Yes, by state hash |
| Fabric (2018) | Execute-order-validate | Readset versions | Transaction marked invalid | No; validation checks the endorsement policy and versions |
| Rex (2014), Crane (2015) | Execute-replay | Recorded or forced interleaving | Nothing to guess | No |
| Rolis (2022) | Execute-replay | Leader's OCC | Leader-side abort | No |
| Block-STM (2023) | Order-execute (optimistic) | Discovered at run time | Re-execution | No |
| DORADD (2025) | Order-execute | Declared footprints | Lost parallelism | No |
| MySQL MTA, C5 | Execute-replay (primary-backup) | Writesets / per-row log | Lost parallelism (MySQL) | No |

## ***Where It Is Now***
---
*As of November 2026, parallel replay on database replicas is standard, optimistic parallel execution is in production in several blockchains, and research is moving to streaming deterministic runtimes and verified determinism. Execute-verify for crash-tolerant databases remains mostly a research design.*

**Databases.**

- **MySQL 8.4:** replicas are "multithreaded by default," with 4 worker threads, `replica_parallel_type=LOGICAL_CLOCK` and `replica_preserve_commit_order=ON` as defaults, and writeset-based dependency detection ([MTA docs](https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster-replication-mta.html), [inconsistencies docs](https://dev.mysql.com/doc/refman/8.4/en/replication-features-transaction-inconsistencies.html)). The `binlog_transaction_dependency_tracking` setting was removed in 8.4.0 ([variable changes](https://dev.mysql.com/doc/mysqld-version-reference/en/optvar-changes-8-4.html)).
- **PostgreSQL:** a patch series to apply non-streaming logical replication transactions in parallel (Kuroda and Hou) is in the PG20-Drafts commitfest as "Needs review," with discussion active in November 2026; it was moved from the PG19 cycle ([commitfest 6267](https://commitfest.postgresql.org/patch/6267/)).
- **Meta:** C5-MyRocks was reported as deployed in the 2023 paper ([C5](https://www.vldb.org/pvldb/vol16/p1-helt.pdf)).
- I found no public documentation of a production crash-tolerant database using Eve-style execute-verify. That is a search result, not proof.

**Blockchains.**

- **Aptos:** Block-STM runs in production ([Block-STM](https://arxiv.org/pdf/2203.06871)). A press report dated October 15, 2026 says Aptos made a "Block-STM v2" its default engine, but notes Aptos's public documentation doesn't confirm that, and the only throughput figures it cites are from the 2022 version ([DiarioBitcoin](https://www.diariobitcoin.com/blockchain/aptos-presenta-block-stm-v2-para-escalar-la-ejecucion-paralela/)). Treat v2's status as unconfirmed.
- **Cosmos SDK:** Block-STM is available as an opt-in block executor (`block-executor = "block-stm"` in `app.toml`), integrated only into `FinalizeBlock`, "expected to produce identical results to serial execution," with CosmWasm support not validated and a phased rollout recommended ([Cosmos docs](https://docs.cosmos.network/sdk/latest/experimental/blockstm.md)).
- **Ethereum:** Block-level access lists (EIP-7928) are "scheduled for inclusion" in the Glamsterdam upgrade. They give "an upfront map of all transaction dependencies," which is the declared-footprint approach applied to a whole block. Glamsterdam was "testing on testnets" with "mainnet date not yet set" ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/), site updated November 26, 2026).

**Research, 2025 to 2026.**

- **Streaming deterministic runtimes:** DORADD (PPoPP 2025) drops epochs and batching from deterministic execution and plugs in behind any sequencer ([DORADD](https://scofield626.github.io/doradd.pdf)).
- **Deterministic concurrency control across regions:** Quirinus (Mao, Zhang, Zhang, Jacobsen; arXiv November 2026) models 2PL, OCC and deterministic concurrency control under geo-replication, finds the deterministic kind wins when round trips dominate execution, and reports up to 6.2× Tiga's TPC-C peak throughput ([arXiv 2611.05882](https://arxiv.org/html/2611.05882)). Details belong with [[Deterministic Transactions]].

## ***Trade-offs & Open Problems***
---
*Every design trades parallelism against something: developer effort, wasted work, latency or the ability to detect bad replicas. Hot data and skew still defeat all of them.*

| Approach | Buys | Costs |
|---|---|---|
| Declared conflicts (CBASE, P-SMR, early scheduling, DORADD) | No wasted work; simple correctness argument | Developer must write rules; over-declaring loses parallelism; static mappings suffer under skew |
| Optimistic with checks (opt-PSMR, Block-STM) | Finds parallelism nobody declared | Re-execution under contention; Block-STM up to 30% slower on fully sequential load |
| Execute-verify (Eve) | No exact conflict knowledge needed; masks some concurrency bugs and Byzantine replicas | Merkle hashing of all state; rollbacks; extra verification round |
| Execute-order-validate (Fabric) | No re-execution at peers | Conflicting transactions simply fail and clients retry |
| Record-replay (Rex, Crane) | Unmodified or lightly modified programs | Trace overhead (Crane: 34% mean); follower depends on leader's trace |
| Execute-replicate-replay (Rolis) | Replication scales with cores | Followers trust the leader's execution; no sharding yet |
| Row-granularity replay (C5) | Provably keeps up with the primary | Readers need snapshots; scheduler work per row |

Open problems:

- **Writing the conflict rules.** CBASE names application-specific rules as its "main limitation," and opt-PSMR's safety checks are also hand-written ([CBASE](https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf), [opt-PSMR](https://arxiv.org/pdf/1404.6721)). Ethereum's access lists move the job to block builders instead.
- **Hot keys.** When one object is in most commands, every design serializes on it ([[Hot Keys and Cache Stampedes]]). DORADD regained throughput on contended TPC-C only by splitting the warehouse update into a separate sub-transaction ([DORADD](https://scofield626.github.io/doradd.pdf)).
- **Trusting the leader's execution.** Execute-replay designs replicate what the leader did, so a bug or [[Silent Data Corruption|corrupted computation]] on the leader is copied faithfully. Eve's state hashes catch this; most production systems don't check ([[End-to-End Data Integrity]]).
- **Composing with sharding.** Rolis doesn't yet shard, and Calvin-style systems that do shard bring cross-shard coordination ([[Partitioning]], [[Distributed Transactions]]).
- **Proving determinism.** A replica that is only "expected to produce identical results" (Cosmos SDK's wording) can still diverge through state kept outside the tracked store. Testing that, for example with [[Deterministic Simulation Testing]], is left to each team.

## ***Resources***
---
*Read CBASE for the basic architecture, Eve for execute-verify, P-SMR for the scheduler-free design, then Rolis and C5 for databases and Block-STM for blockchains.*

**Papers**

- [High Throughput Byzantine Fault Tolerance (CBASE)](https://www.cs.utexas.edu/users/dahlin/papers/2004-DSN-HTBFT.pdf): Kotla and Dahlin, DSN 2004.
- [All about Eve: Execute-Verify Replication for Multi-Core Servers](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf): Kapritsos, Wang, Quéma, Clement, Alvisi, Dahlin; OSDI 2012.
- [Rethinking State-Machine Replication for Parallelism (P-SMR)](https://arxiv.org/pdf/1311.6183): Marandi, Bezerra, Pedone; ICDCS 2014 ([venue](https://www.microsoft.com/en-us/research/?p=236793)).
- [Optimistic Parallel State-Machine Replication](https://arxiv.org/pdf/1404.6721): Marandi and Pedone, arXiv 2014.
- [Rex: Replication at the Speed of Multi-core](https://microsoft.com/en-us/research/?p=166605): Guo, Hong, Yang, Zhou, Zhou, Zhuang; EuroSys 2014.
- [Paxos Made Transparent (Crane)](https://www.cs.columbia.edu/~junfeng/papers/crane-sosp15.pdf): Cui, Gu, Liu, Chen, Yang; SOSP 2015.
- [Early Scheduling in Parallel State Machine Replication](https://arxiv.org/pdf/1805.05152): Alchieri, Dotti, Pedone; arXiv 2018, extended in JPDC 2022 ([record](https://search.usi.ch/en/publications/36351)).
- [Boosting Concurrency in Parallel State Machine Replication](https://repositorio.pucrs.br/dspace/bitstream/10923/18687/2/Boosting_Concurrency_in_Parallel_State_Machine_Replication.pdf): Escobar, Dotti, Alchieri, Pedone; Middleware 2019.
- [Hyperledger Fabric: A Distributed Operating System for Permissioned Blockchains](https://arxiv.org/pdf/1801.10228): Androulaki et al., EuroSys 2018.
- [Rolis: A Software Approach to Efficiently Replicating Multi-Core Transactions](https://par.nsf.gov/servlets/purl/10326876): Shen, Khanna, Angel, Sen, Mu; EuroSys 2022.
- [Block-STM](https://arxiv.org/pdf/2203.06871): Gelashvili et al., PPoPP 2023.
- [C5: Cloned Concurrency Control That Always Keeps Up](https://www.vldb.org/pvldb/vol16/p1-helt.pdf): Helt, Sharma, Abadi, Lloyd, Faleiro; PVLDB 16 ([arXiv](https://arxiv.org/pdf/2207.02746)).
- [DORADD: Deterministic Parallel Execution in the Era of Microsecond-Scale Computing](https://scofield626.github.io/doradd.pdf): Liu, Unal, Parkinson, Kogias; PPoPP 2025.
- [Optimizing Geo-replicated Deterministic Databases](https://arxiv.org/html/2611.05882): Mao, Zhang, Zhang, Jacobsen; arXiv 2026.

**Production documentation**

- [MySQL 8.4: multithreaded replica dependencies](https://dev.mysql.com/doc/refman/8.4/en/mysql-cluster-replication-mta.html) and [commit order on replicas](https://dev.mysql.com/doc/refman/8.4/en/replication-features-transaction-inconsistencies.html).
- [PostgreSQL commitfest: Parallel apply](https://commitfest.postgresql.org/patch/6267/).
- [Cosmos SDK: Block-STM](https://docs.cosmos.network/sdk/latest/experimental/blockstm.md).
- [Ethereum Glamsterdam roadmap](https://ethereum.org/roadmap/glamsterdam/).

## ***Related Notes***
---
*This note covers execution inside each replica; the notes below cover ordering, transactions across shards and the concurrency tools it borrows.*

- [[Scaling Replicated State Machines]] — Making ordering fast, which is what exposes the execution bottleneck.
- [[Replication]] — State machine replication and primary-backup in general.
- [[Paxos]] — The ordering layer under P-SMR, Rolis and Crane.
- [[Raft]] — A common sequencer in front of deterministic runtimes.
- [[Byzantine Fault Tolerance]] — PBFT and BASE, where CBASE and Eve started.
- [[Deterministic Transactions]] — Calvin, BOHM, Caracal and Aria: the same idea for sharded databases.
- [[Distributed Transactions]] — What sharding adds when commands span replicated groups.
- [[MVCC and Version Garbage Collection]] — Multi-version reads, as in Block-STM and Fabric's version checks.
- [[Consistency Models]] — Monotonic prefix consistency for C5's backup reads.
- [[Change Data Capture]] — Shipping a primary's change log to followers.
- [[Write-Ahead Logging]] — The log that replicas replay.
- [[Partitioning]] — Splitting state so each part has its own replicated log.
- [[Hot Keys and Cache Stampedes]] — Why skew defeats parallel execution.
- [[Silent Data Corruption]] — Why a replica might compute a wrong answer that execute-verify would catch.
- [[End-to-End Data Integrity]] — Checking results end to end rather than trusting one machine.
- [[Deterministic Simulation Testing]] — Testing for hidden nondeterminism.
- [[Lock-Free Data Structures and Memory Ordering]] — The techniques behind the lock-free dependency graph.
- [[Locks and Synchronization]] — Why thread interleavings are nondeterministic.
- [[Logging in Main-Memory Databases]] — Parallel replay of value and command logs (SiloR, PACMAN, Taurus) when recovering an in-memory database.
