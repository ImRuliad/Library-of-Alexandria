---
aliases:
  - Interactive Deterministic Transactions
  - One-Shot Transactions
tags:
  - distributed-systems
  - transactions
  - databases
  - determinism
  - concurrency-control
status: complete
sources:
  - https://cacm.acm.org/research/an-overview-of-deterministic-database-systems/
  - https://bibbase.org/network/publication/abadi-faleiro-anoverviewofdeterministicdatabasesystems-2018
  - https://www.cs.princeton.edu/courses/archive/fall19/cos418/papers/calvin.pdf
  - https://vldb.org/pvldb/vol7/p821-ren.pdf
  - https://pages.cs.wisc.edu/~yxy/pubs/aria.pdf
  - https://jepsen.io/analyses/faunadb-2.5.4
  - https://docs.voltactivedata.com/UsingVoltDB/DesignProc.php
  - https://www.dpss.inesc-id.pt/~praminhas/papers/ICDCS2020.pdf
  - https://researchr.org/publication/IssaVRMM020/bibtex
  - https://arxiv.org/html/2508.17375v2
  - https://www.vldb.org/pvldb/vol18/p1376-lu.pdf
  - http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf
  - https://ipads.sjtu.edu.cn/_media/publications/concerto-sigmod22.pdf
  - https://muratbuffalo.blogspot.com/2025/07/morty-scaling-concurrency-control-with.html
  - https://arxiv.org/pdf/2608.27091
  - https://pmcfadin.github.io/cassandra6-docs-workzone/developers/draft/cql/txn-reference.html
  - https://www.instaclustr.com/blog/apache-cassandra-6-accord-transactions-what-you-need-to-know/
  - https://digitalis.io/post/apache-cassandra-6-0-everything-that-changed-in-one-page
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Interactive, One-Shot and Strictly Interactive|Interactive, One-Shot and Strictly Interactive]]
    - [[#What the Scheduler Has to Know|What the Scheduler Has to Know]]
    - [[#Why Round Trips Hurt Twice|Why Round Trips Hurt Twice]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Five Ways Around the Problem|Five Ways Around the Problem]]
    - [[#1. Make the Client Send It All|1. Make the Client Send It All]]
    - [[#Worked Example, a Booking as One Accord Transaction|Worked Example, a Booking as One Accord Transaction]]
    - [[#2. Predict the Access Set|2. Predict the Access Set]]
    - [[#Worked Example, a Prognosticator Profile|Worked Example, a Prognosticator Profile]]
    - [[#3. Execute First, Validate in Order|3. Execute First, Validate in Order]]
    - [[#Worked Example, Fauna-Style Read Validation|Worked Example, Fauna-Style Read Validation]]
    - [[#4. Run Two Engines Side by Side|4. Run Two Engines Side by Side]]
    - [[#5. Keep Interactivity, Re-Execute Instead of Abort|5. Keep Interactivity, Re-Execute Instead of Abort]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A deterministic database fixes the order of transactions before it runs them, so it needs each transaction whole before it starts. Ordinary applications send transactions one statement at a time from client code, and that mismatch is the main thing keeping determinism out of mainstream databases.*

- **The mismatch:** [[Deterministic Transactions|deterministic databases]] (Calvin, Aria, SLOG, Detock) need either the full read and write set or at least the full transaction logic before execution. An **interactive transaction** sends its statements over several client round trips, so neither is available when the order is fixed. The 2018 CACM overview says "all recent implementations have limited or no support for interactive transactions" ([Abadi and Faleiro, CACM 2018](https://cacm.acm.org/research/an-overview-of-deterministic-database-systems/)).
- **What real apps do:** in 111 open-source Django and TypeORM applications, 61% use interactive transactions somewhere, but they are only about 6% of all transactions, and most could be rewritten as one-shot with modest effort. About 20% of applications have **strictly interactive** ones that call out to files, mail or APIs mid-transaction ([Nguyen et al., SIGMOD 2025](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)).
- **Five workarounds:** (1) make the client send it all, as stored procedures (VoltDB, Aria), one query expression (Fauna) or a declared block (Cassandra's Accord); (2) predict the access set by reconnaissance (OLLP), symbolic execution (Prognosticator) or a learned model (ForeSight); (3) execute first and validate deterministically (Aria, Fauna); (4) run a deterministic and a non-deterministic engine side by side (Snapper, HDCC); (5) keep interactivity and re-execute instead of aborting (Morty, not deterministic).
- **Now (Dec 2026):** no shipping deterministic database accepts a classic `BEGIN`, several statements from the client, `COMMIT` session. Cassandra 6.0's Accord transactions, still alpha with Accord off by default, are one declared block. Research has moved to hybrids that route each transaction to whichever engine can run it.

## ***The Problem***
---
*Deterministic scheduling decides who goes first before anyone runs. An interactive client only reveals what it will touch one statement at a time, after seeing earlier results, so the scheduler has nothing to plan with.*

A typical web request with an ORM looks like this: open a transaction, `SELECT` a row, run some application code on the result, maybe call another service, `UPDATE` a row chosen from what was read, `COMMIT`. Each statement is a separate round trip. The Nguyen et al. study defines it exactly that way: in an interactive transaction "each component operation is sent separately to the database system" ([SIGMOD 2025](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)).

A deterministic database needs something different. Its preprocessing layer must have "access to the entire transaction logic prior to execution," and for lock ordering or dependency graphs "the set of data accessed by a transaction must be known prior to processing it" ([Abadi and Faleiro, CACM 2018](https://cacm.acm.org/research/an-overview-of-deterministic-database-systems/)). The usual workaround for unknown keys, OLLP, does not help either: it "can only be used if the entire transaction is submitted to the system at once," and so "cannot be used in conjunction with 'interactive transactions'" (same source). The overview's conclusion is blunt: unless research closes the gap, "database users must accept a stored procedure interface to the system."

| What the application gives | What a deterministic scheduler needs | Gap |
|---|---|---|
| Statement 1 now, statement 2 after the client sees statement 1's result | The full list of keys, or the full code, before the order is fixed | The later statements don't exist yet when ordering happens |
| Application logic in the client process (ORM, business rules, API calls) | Logic that runs on every replica and gives the same answer | Client code is not replayable on replicas |
| Non-database side effects mid-transaction (email, files, HTTP) | A pure function of database state and inputs | Side effects can't be repeated or rolled back |

So the problem isn't only performance. Every replica in a deterministic system executes the transaction itself, so the transaction must be code the database holds and can run, not a conversation with a client ([[Replication]], [[Deterministic Transactions#Replicating Inputs Instead of Effects|replicating inputs]]).

## ***Foundations***
---
*Three ideas carry the rest: the precise meaning of interactive versus one-shot, what counts as "knowing the access set" in practice, and why round trips are a double cost when transactions hold locks.*

### Interactive, One-Shot and Strictly Interactive

*Not every interactive transaction needs to be interactive. The useful line is whether something outside the database sits between a read and a later database operation.*

Definitions from [Nguyen, Niechen, DeCarolis and Abadi (SIGMOD 2025)](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf):

| Kind | Definition | Can a deterministic database run it? |
|---|---|---|
| **One-shot** | Sent "in one round of communication between the client and the server" | Yes, as a stored procedure, query expression or declared block |
| **Interactive** | Several round trips, one per operation | Only after rewriting it as one-shot |
| **Strictly interactive** | Has an external operation (file, email, API call) that depends on a database result and whose result feeds a later database operation | Not without moving the external step out or splitting the transaction |

The paper's own example: a `create_document` function builds a file path from the user's database ID, checks the file and then inserts a row. Because the file step depends on a database read and feeds a database write, it is strictly interactive. Build the path from the user's email (already known to the client) instead, and the file operations "can be performed on the client side," leaving a one-shot database transaction ([SIGMOD 2025](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)).

Measured across 111 applications (78 Django, 33 TypeORM) and over 30,000 transactions ([SIGMOD 2025](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)):

| Finding | Number |
|---|---|
| Applications with no interactive transactions | 39% |
| Applications with at least one | 61% (68 apps) |
| Interactive transactions, share of all | about 6% (2,024 of 33,395) |
| Share within apps that have them | 9.6% on average |
| Apps with strictly interactive transactions | about 20% (22 apps), averaging 2.5% of their transactions |

*In plain terms:* most applications would need some changes to run on a one-shot-only database, but the changes are small for most transactions. The hard core is the 2.5% that mix external calls into the transaction.

### What the Scheduler Has to Know

*"Knowing the read and write set" can mean anything from "which tables" to "which exact rows." The finer the grain, the more parallelism, and the more often the scheduler has to guess.*

The same paper lists four ways to describe a transaction's access set, from coarse to fine ([SIGMOD 2025](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)):

| Definition | What it records | When it fails |
|---|---|---|
| **Relation** | "the union of the set of relations accessed" | Never, but it serializes all transactions on a table |
| **Predicate** | (relation, predicate, read or write) triples | Needs predicate conflict checks, like range locks |
| **CDA-based** | Values of the conflict-detection attribute (CDA), the one attribute per relation used to detect conflicts, such as the primary key | When a predicate isn't on the CDA (a "CDA mismatch") |
| **CDAeq-based** | As CDA-based, but only for equality predicates | Any range or inequality predicate |

When the access set can't be read off the code, the system needs a **fallback**: a reconnaissance query that "partially executes the transaction code" (OLLP), or treating the transaction as touching the whole relation. Fallbacks are needed "when a transaction exhibits Attribute Dependencies," meaning a key comes from a value read earlier. Under the CDA-based definition, 90% of applications have at least 58% of transactions that need no fallback. CDA mismatches are the main reason for fallbacks: they show up in about 97% of applications and average 26.9% of an application's transactions. Non-equality predicates appear in about 80% of applications ([SIGMOD 2025](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)).

This is the [[Deterministic Transactions#The Price, Knowing Your Keys First|keys-first price]] measured on real code: even one-shot transactions often need a guess, and interactive ones can't be guessed at all because the code isn't on the server.

### Why Round Trips Hurt Twice

*Holding locks across client round trips is slow in any database. In a deterministic one it's worse, because the order is fixed and nobody can be aborted to make room.*

In a lock-based database, a contended row can serve at most one writer at a time. If each writer holds the row's lock for $L$ seconds, then

$$
X_{\text{row}} \le \frac{1}{L}, \qquad L_{\text{interactive}} \approx k \cdot r + t_{\text{exec}}, \qquad L_{\text{one-shot}} \approx t_{\text{exec}}
$$

*In words:* throughput on a hot row is capped by how long each transaction holds it. An interactive transaction with $k$ client round trips of length $r$ holds the lock through all of them; a one-shot transaction holds it only while it runs on the server. Calvin's paper makes the same point for 2PC with its ceiling of $1/(C \cdot D)$ for contention index $C$ and lock duration $D$ ([Calvin](https://www.cs.princeton.edu/courses/archive/fall19/cos418/papers/calvin.pdf); [[Deterministic Transactions#The Problem|details]]).

*Worked example (arithmetic, not a measurement):* a checkout transaction reads stock, reads the cart, then updates stock, so $k = 3$ round trips. With an in-region client at $r = 1$ ms and $t_{\text{exec}} = 50\,\mu s$:

| Shape | Lock held $L$ | Ceiling on one hot row |
|---|---|---|
| Interactive | $3 \times 1\text{ ms} + 0.05\text{ ms} \approx 3.05$ ms | about 330 per second |
| One-shot | about 0.05 ms | about 20,000 per second |

A conventional database can at least abort a slow interactive transaction to free the row. A deterministic one has promised every replica the same order, and a stall "clogs" everyone behind it; determinism "significantly lowers throughput relative to traditional schemes when there are long delays" ([Thomson and Abadi, 2010](https://www.cs.umd.edu/~abadi/papers/determinism-vldb10.pdf), cited in [[Deterministic Transactions#How We Got Here|Deterministic Transactions]]). A transaction waiting on a client is exactly such a long delay. That's why every deterministic design wants the whole transaction on the server before it takes a single lock.

## ***How We Got Here***
---
*Main-memory OLTP engines made stored procedures the transaction interface well before Calvin. Calvin then bet on that interface; production systems found their own one-shot forms; and the 2020s brought measurements of real apps and hybrids that stop forcing the choice.*

```mermaid
timeline
    title Interactive transactions and determinism
    2010 : The Case for Determinism, stalls clog the order
    2012 : Calvin, OLLP reconnaissance for dependent keys
    2014 : Ren, Thomson, Abadi measure OLLP halving throughput
    2018 : CACM overview, accept stored procedures or wait for research
    2019 : Jepsen on FaunaDB, each transaction is one query expression
    2020 : Aria, no read and write sets but one-shot only
         : Prognosticator, symbolic execution derives access sets
    2022 : Ad hoc transactions in web apps, 58 percent buggy
         : Snapper, pre-declared and ordinary actor transactions together
    2023 : Morty, re-execution keeps interactive transactions fast
    2025 : HDCC, Calvin and OCC share one engine
         : Nguyen et al. measure interactivity in 111 apps
         : ForeSight preprint, learned conflict prediction
    2026 : Cassandra 6.0 alphas, Accord transactions as declared blocks
         : Sintr (SOSP), interactive transactions against Byzantine clients
```

**Stored procedures first.** VoltDB's documentation states the model plainly: "In VoltDB, a stored procedure and a transaction are one and the same," and procedures "must be deterministic," using the transaction's own time and a seeded random generator instead of system time or I/O ([VoltDB docs](https://docs.voltactivedata.com/UsingVoltDB/DesignProc.php)). Ad hoc SQL is allowed but "should not be used for frequent, repetitive, or complex transactions" (same source). See [[Logging in Main-Memory Databases]] for why determinism also made VoltDB's command logging possible.

**Calvin and OLLP (2012 to 2014).** Calvin required declared read and write sets and added OLLP for keys that depend on data ([[Deterministic Transactions#OLLP, Guessing the Keys and Checking Later|details]]). The 2014 evaluation found that OLLP's extra pass could halve throughput when dependent reads come last ([Ren, Thomson, Abadi, 2014](https://vldb.org/pvldb/vol7/p821-ren.pdf)).

**Production one-shot forms (2018 to 2019).** FaunaDB avoided the question by making every transaction one functional query: "each transaction is a single query expression; there is no concept of an interactive transaction" ([Jepsen, Mar 2019](https://jepsen.io/analyses/faunadb-2.5.4)).

**Execute-first (2020).** Aria removed the need for read and write sets but not for the whole transaction: "Clients interact with the system by calling pre-compiled stored procedures," and the system "does not support multi-round and interactive transactions" ([Aria](https://pages.cs.wisc.edu/~yxy/pubs/aria.pdf)).

**What developers actually do (2022 to 2025).** Studies of web applications found developers routinely build "ad hoc transactions" in application code, partly because ORMs and multi-request flows don't fit database transactions, and that many of them are wrong ([Tang et al., SIGMOD 2022](https://ipads.sjtu.edu.cn/_media/publications/concerto-sigmod22.pdf)). Nguyen et al. then measured how interactive those apps really are ([SIGMOD 2025](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)).

**Hybrids (2022 to 2026).** Snapper, HDCC and others accept that some transactions will stay interactive and route those to a non-deterministic engine (details below).

## ***How It Works***
---
*Every approach either moves the whole transaction to the server ahead of time, guesses what it will touch, checks afterwards, or gives some transactions a different engine. Each pays somewhere: developer effort, wasted work, aborts or lost guarantees.*

### Five Ways Around the Problem

*The approaches differ in what they ask of the client and what they risk at runtime.*

```mermaid
flowchart TD
    T[Transaction arrives] --> Q1{Whole logic on the server?}
    Q1 -- "No, client sends statement by statement" --> H[Hybrid: send to non-deterministic engine, or re-execute like Morty]
    Q1 -- Yes --> Q2{Access set known before ordering?}
    Q2 -- "Yes, declared or derived" --> D[Deterministic locking, Calvin or Snapper PACT]
    Q2 -- "Can be predicted" --> P[Predict with OLLP, symbolic execution or a model, check at run time]
    Q2 -- No --> E[Execute first on a snapshot, validate in order, Aria or Fauna]
```

### 1. Make the Client Send It All

*The simplest answer: change the interface so a transaction arrives in one message. Three production shapes exist, from full code to a tiny declarative block.*

| Shape | Example | What the client writes | Limits |
|---|---|---|---|
| **Stored procedure** | VoltDB; Aria (C++ procedures) | Server-side code called with parameters | Deploy code to the database; procedures must be deterministic ([VoltDB](https://docs.voltactivedata.com/UsingVoltDB/DesignProc.php), [Aria](https://pages.cs.wisc.edu/~yxy/pubs/aria.pdf)) |
| **Single query expression** | FaunaDB's FQL | One functional expression with `let`, `map`, `filter` | No external I/O; the whole transaction is one query ([Jepsen](https://jepsen.io/analyses/faunadb-2.5.4)) |
| **Declared block** | Cassandra 6.0 Accord `BEGIN TRANSACTION … COMMIT TRANSACTION` | Named reads (`LET`), an `IF`, and writes, sent together | Full partition keys, no range reads in `LET`, no `OR`, no aggregates ([draft reference](https://pmcfadin.github.io/cassandra6-docs-workzone/developers/draft/cql/txn-reference.html)) |

The declared block is the most restricted and the most telling. Cassandra's draft reference rejects using a `LET` value as a partition key ("Cannot set partition key column '<col>' to a LET reference value") and requires every `LET` to name a full partition key with equality ([draft reference](https://pmcfadin.github.io/cassandra6-docs-workzone/developers/draft/cql/txn-reference.html)). In the terms of the [[#What the Scheduler Has to Know|access-set table]], that is a CDAeq-only language with no attribute dependencies: the keys are known from the text, so no reconnaissance is ever needed. A September 2026 summary puts it simply: "A transaction declares its reads, conditions and writes up front" ([Digitalis, Sep 2026](https://digitalis.io/post/apache-cassandra-6-0-everything-that-changed-in-one-page)). Accord itself orders transactions per key rather than through a global log; see [[Leaderless Consensus]].

### Worked Example, a Booking as One Accord Transaction

*A seat booking that would be three round trips in an ORM, written as one declared block.*

The interactive version a web app might send: (1) `SELECT available FROM flight_seats …`, client checks it; (2) `SELECT balance FROM loyalty_accounts …`, client checks it; (3) two `UPDATE`s; then `COMMIT`. As one Accord transaction, from Instaclustr's Cassandra 6 article (syntax from the alpha, "may evolve") ([Instaclustr, Apr 2026](https://www.instaclustr.com/blog/apache-cassandra-6-accord-transactions-what-you-need-to-know/)):

```sql
BEGIN TRANSACTION
  LET seat = (SELECT available FROM flight_seats
    WHERE flight_id = 'ZZ101' AND seat_number = '14C');
  LET miles = (SELECT balance FROM loyalty_accounts
    WHERE member_id = 'M-7823');
  IF seat.available = true AND miles.balance >= 25000 THEN
    UPDATE flight_seats SET available = false, booked_by = 'M-7823'
      WHERE flight_id = 'ZZ101' AND seat_number = '14C';
    UPDATE loyalty_accounts SET balance = miles.balance - 25000
      WHERE member_id = 'M-7823';
  END IF
COMMIT TRANSACTION;
```

What makes it fit:
- **Keys are literal.** Both `LET`s name full keys (`'ZZ101'`, `'14C'`, `'M-7823'`), so the touched partitions are known before ordering.
- **Logic is a condition, not code.** The client's two checks became one `IF`, which every replica evaluates identically, a [[Deterministic Transactions#Two Kinds of Abort|logic-induced abort]] with no vote.
- **What can't be expressed.** "Book the cheapest free seat on this flight" needs a range read to pick the seat, which `LET` rejects. That transaction still has to be split: a non-transactional read to choose a seat, then this block, which fails cleanly if the seat was taken in between. That split is OLLP done by hand.

### 2. Predict the Access Set

*If the code is on the server but the keys depend on data, guess the keys ahead of time and check the guess when the transaction runs. The three generations guess by running, by analysis and by learning.*

**Reconnaissance (OLLP, 2012).** Run a cheap, low-isolation read-only version of the transaction to find its keys, sequence the real one with that guess, and have every replica restart it identically if the guess turns out stale ([Calvin](https://www.cs.princeton.edu/courses/archive/fall19/cos418/papers/calvin.pdf); [[Deterministic Transactions#OLLP, Guessing the Keys and Checking Later|full description]]). The cost is running part of every dependent transaction twice, and a round trip from client to server and back for the reconnaissance.

**Symbolic execution (Prognosticator, ICDCS 2020).** Issa, Viegas, Raminhas, Machado, Matos and Romano analyze each Java stored procedure offline with Symbolic PathFinder and build a **transaction profile**: a tree of path conditions, each with the read and write set for that path ([ICDCS 2020](https://www.dpss.inesc-id.pt/~praminhas/papers/ICDCS2020.pdf); [venue](https://researchr.org/publication/IssaVRMM020/bibtex)). It sorts transactions into three classes:

| Class | Keys depend on | Handling |
|---|---|---|
| Read-only | n/a | Spread across worker queues, run without locks |
| Independent (IT) | Only the input parameters | Exact access set computed from the profile |
| Dependent (DT) | Values in the database ("pivots") | Pivots read by the server at batch start; re-checked before running; abort and re-execute on the server if changed |

The improvement over OLLP is that "the reconnaissance phase is performed on the server rather than on the client," and only for the pivot reads. Reported results: up to 5x the throughput of the state of the art on TPC-C with 100 warehouses, though at 1 warehouse (high contention) a simpler baseline was about 30% faster. Limits: path explosion on loops (TPC-C newOrder took an estimated 35 days to analyze without the authors' pruning, under 1 second with it), bounded inputs, a Java key-value interface only, and a single 20-core machine ([ICDCS 2020](https://www.dpss.inesc-id.pt/~praminhas/papers/ICDCS2020.pdf)).

**Learned prediction (ForeSight, 2025 preprint).** ForeSight "accepts general SQL transactions without requiring pre-obtained read/write sets." A learned model estimates which transactions' predicates overlap before execution so the scheduler can defer likely conflicts; after execution an Aria-like dependency check commits or reorders. It reports about 1.06x Aria and 1.40x Calvin on uniform YCSB and keeps about 76% of its throughput at skew 0.999 versus about 34% for Aria. It doesn't show how a multi-round interactive client would use it; it still takes the whole SQL transaction ([arXiv 2508.17375](https://arxiv.org/html/2508.17375v2)).

### Worked Example, a Prognosticator Profile

*How symbolic execution turns "pay a customer by name" into a key set the scheduler can lock.*

A stored procedure `pay(name, amount)` looks up `name` in an index to get a customer ID, and if `amount > 0` adds it to that customer's balance. Symbolic execution explores both branches and records ([approach as described in ICDCS 2020](https://www.dpss.inesc-id.pt/~praminhas/papers/ICDCS2020.pdf)):

| Path condition | Reads | Writes |
|---|---|---|
| `amount > 0` | `idx[name]`, `cust[idx[name]]` | `cust[idx[name]]` |
| `amount <= 0` | none | none |

`cust[idx[name]]` is an indirect key, so `pay` is a dependent transaction with pivot `idx[name]`. In one batch:

1. **t = 0.** The batch holds `pay("Smith", 30)`. The queuer reads the pivot: `idx["Smith"] = 42`. It enqueues the transaction with write set `{cust[42]}`, ahead of independent transactions.
2. **t = 1 ms.** A worker reaches it and re-reads the pivot. Still 42: it runs and adds 30 to customer 42.
3. **Alternative.** Suppose an earlier transaction in the same batch renamed customer 42 so that `idx["Smith"]` now points to 57. The re-check sees 57 ≠ 42, aborts, and re-executes on the server with the new key, sequentially or by re-enqueueing (the paper's two variants). The client never sees a retry.

The same pattern with a client in the loop would need the client to redo step 1 itself, which is OLLP's extra round trip.

### 3. Execute First, Validate in Order

*Run the whole transaction on a snapshot to discover what it touched, then fix the order and let every replica make the same commit-or-abort decision. This removes the need to know keys, not the need to have the whole transaction.*

**Aria (2020)** executes every transaction in a batch against the same snapshot, records write reservations, then applies deterministic commit rules; aborted transactions are "automatically scheduled at the beginning of the next batch" ([Aria](https://pages.cs.wisc.edu/~yxy/pubs/aria.pdf)). The rules and a worked example are in [[Deterministic Transactions#Worked Example, Aria's Commit Rules|Deterministic Transactions]]. The point here is the interface: because the execution phase runs the transaction's code on the server and the commit phase may rerun it in the next batch, Aria needs the code, and it "does not support multi-round and interactive transactions" ([Aria](https://pages.cs.wisc.edu/~yxy/pubs/aria.pdf)).

**FaunaDB** reversed the order of the two halves. A coordinator ran the query's reads at a snapshot **before** sequencing, because Calvin needs read and write sets; the transaction then went into the ordered log with its read timestamps, "allowing executors to identify whether objects have been modified since they were last read," and a conflicted transaction, being pure, "can be retried transparently" ([Jepsen, Mar 2019](https://jepsen.io/analyses/faunadb-2.5.4)). This is optimistic concurrency control with a deterministic validation step ([[MVCC and Version Garbage Collection]]).

### Worked Example, Fauna-Style Read Validation

*Two transfers touching account A, ordered through the log. Positions stand in for log time.*

| Log position | Event |
|---|---|
| 97 | Last committed write to A (A = 100) |
| 100 | Coordinator 1 runs T1 = "move 30 from A to B" at snapshot 100: reads A@97 = 100, B@90 = 0 |
| 101 | Coordinator 2 runs T2 = "move 80 from A to C" at snapshot 100: reads A@97 = 100 |
| 103 | T2 is appended to the log with its reads (A@97) and writes (A = 20, C = 80) |
| 105 | T1 is appended with its reads (A@97, B@90) and writes (A = 70, B = 30) |

Every replica replays the log in order:
- **At 103:** A's latest version is still 97, matching T2's read. Commit: A = 20, C = 80. A's version is now 103.
- **At 105:** T1 read A@97, but A's latest version is 103. Validation fails on every replica, with no messages between them. T1 is pure (no outside effects), so it is re-run at a newer snapshot, now reads A = 20, and its `A ≥ 30` check fails: a logic abort.

If T1 had been interactive, the client would have seen A = 100 and acted on it (shown a confirmation page, called a payment API) before the log decided T1 lost. A transparent retry is only safe because the client never saw the intermediate state, which is why Fauna made every transaction one expression.

### 4. Run Two Engines Side by Side

*Accept that some transactions will be interactive. Give them a conventional engine, give declared ones a deterministic engine, and make the two agree on one serial order.*

**Snapper (SIGMOD 2022)** offers pre-declared actor transactions (PACTs), scheduled deterministically with no conflict aborts, beside ordinary actor transactions (ACTs) that can be written freely ([[Actor-Oriented Databases#Deterministic Actor Transactions (Snapper)|details]]). HDCC's authors describe it as the only earlier system mixing the two and argue its batch-level validation is too coarse ([Hong et al., PVLDB 2025](https://www.vldb.org/pvldb/vol18/p1376-lu.pdf)).

**HDCC (PVLDB 2025)**, from Renmin University and Tencent, runs Calvin and a distributed Silo-style OCC in one shared-nothing in-memory engine. Each transaction is "exclusively scheduled by either Calvin or OCC during its entire execution" ([Hong et al.](https://www.vldb.org/pvldb/vol18/p1376-lu.pdf)). Routing rules:

| Rule | Transaction | Engine |
|---|---|---|
| 1 | No predeclared read and write set (interactive, ad hoc) | OCC |
| 2 | Distributed, with a predeclared set | Calvin |
| 3 | Predeclared set touching a hot partition | Calvin |
| 4 | Everything else | OCC |

How they share data: each record has one lock shared by both engines. Calvin transactions wait for it; an OCC transaction takes exclusive locks at prepare and aborts if a Calvin transaction holds one. To stop cycles across nodes, each OCC transaction computes `gMaxCid`, the largest Calvin transaction ID it depends on, and commits only if every Calvin sub-transaction up to that ID has committed on every node it touched; otherwise it aborts. Recovery replays the Calvin log and the OCC log interleaved by `gMaxCid`. An optimization re-routes an aborted OCC transaction to Calvin, since its access set is now known ([Hong et al.](https://www.vldb.org/pvldb/vol18/p1376-lu.pdf)).

*Small example:* T1 is a predeclared, distributed transfer (rule 2, Calvin, ID 41). T2 is an interactive "update profile" from an ORM (rule 1, OCC) that read a row T1 later writes. At commit, T2's `gMaxCid` is 41; if Calvin transaction 41 has not finished on every node T2 touched, T2 aborts. If T2 aborts that way, its read and write set is now known, so it can be retried under Calvin.

Reported results: up to 3.1x Snapper on YCSB and 2.3x on TPC-C when few transactions are undeclared (Snapper wins on TPC-C once more than 80% are undeclared), about 6.8x OCC and Aria at 100% distributed transactions, and about 2.7% logging overhead ([Hong et al.](https://www.vldb.org/pvldb/vol18/p1376-lu.pdf)).

### 5. Keep Interactivity, Re-Execute Instead of Abort

*Not deterministic, but it borrows the key trick: if the database holds the transaction's continuation, it can redo just the part that saw stale data.*

**Morty (EuroSys 2023)** keeps interactive transactions under serializability by writing them in continuation-passing style: `Get(ctx, key, cont)` reads a key and resumes at `cont`. When a read turns out stale, Morty rewinds only the dependent continuation and reruns it with the new value instead of aborting the whole transaction. Murat Demirbas's summary reports 7.4x Spanner-style TAPIR and 1.7x MVTSO on TPC-C, and 96x TAPIR on high-contention Retwis, and compares it with CockroachDB's read refresh, which restarts the whole transaction when a refresh fails ([Demirbas, Jul 2025](https://muratbuffalo.blogspot.com/2025/07/morty-scaling-concurrency-control-with.html)). The lesson for deterministic designs: the barrier is not interactivity as such but the database not holding the code. Continuations are one way to give it the code while the client still drives.

**Byzantine clients (SOSP 2026).** Sintr shows the security side of the same split. In client-centric BFT databases that allow interactive transactions, replicas only see reads and writes, so they "lose the ability to ensure that state variables are updated only by valid executions"; Sintr makes other clients re-execute a transaction and endorse its outcome before it commits, at 3–16% throughput cost ([Li et al., SOSP 2026](https://arxiv.org/pdf/2608.27091)). Order-then-execute replication ([[Byzantine Fault Tolerance]], [[Replication]]) doesn't have this problem because replicas run the code themselves, which is the same property that rules out interactive clients.

### Side by Side

*What each approach asks of the application, and where it pays.*

| Approach | Client sends | Needs access set? | Interactive clients? | Pays with |
|---|---|---|---|---|
| Calvin + OLLP | Whole stored procedure | Yes, or reconnaissance | No | Extra pass, restarts on stale guesses |
| Prognosticator | Whole Java procedure | Derived offline, pivots re-checked | No | Analysis time, loops, re-execution |
| ForeSight | Whole SQL transaction | No (predicted) | Not shown | Model accuracy, Aria-style aborts |
| Aria | Whole C++ procedure | No | No | Aborts under write conflicts, batch delay |
| FaunaDB (2018–2025) | One query expression | No (pre-read, then validated) | No | Retries; language constraints |
| Accord CQL (Cassandra 6.0 alpha) | One declared block | Yes, literal keys | No | Expressiveness: no ranges, no key from a read |
| Snapper / HDCC | Either | Only for the deterministic path | Yes, via the other engine | Cross-engine aborts; two code paths |
| Morty (not deterministic) | CPS transaction code | No | Yes | Programming model, voting on commit |

## ***Where It Is Now***
---
*As of December 2026, determinism ships only behind one-shot interfaces, and the research frontier is hybrids and better prediction rather than true interactive deterministic transactions.*

- **Accord is the production test, and it's one-shot.** Cassandra 6.0 was at 6.0-alpha3 with no beta or release candidate in September 2026, Cassandra 5.0.9 the current GA, and Accord "disabled, via `accord.enabled: false`" ([Digitalis, Sep 14, 2026](https://digitalis.io/post/apache-cassandra-6-0-everything-that-changed-in-one-page)); a November 2026 source still called 6.0 alpha (see [[Deterministic Transactions#Where It Is Now|Deterministic Transactions]]). Its transactions are declared blocks with literal keys, as above. The CQL reference is still a draft marked "Preview | Unofficial | For review only," with open questions on paging and `mixed_reads` ([draft reference](https://pmcfadin.github.io/cassandra6-docs-workzone/developers/draft/cql/txn-reference.html)).
- **Fauna is gone.** The one commercial database whose interface made every transaction a single pure expression shut its service on May 30, 2025, for business reasons ([[Deterministic Transactions#Where It Is Now|details and sources]]).
- **Measurement replaced assumption.** The SIGMOD 2025 study turned "real apps are interactive" from folklore into numbers: interactivity is common across apps but rare per transaction, and strictly interactive cases are about 2.5% where they occur ([Nguyen et al.](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)). Its authors note that splitting out the isolation-sensitive part "aligns well with the design of deterministic database systems."
- **Hybrids are the active line.** HDCC (PVLDB 2025) is the clearest design that admits interactive transactions next to deterministic ones; it was evaluated on two 18-core servers and up to 12 Tencent Cloud servers ([Hong et al.](https://www.vldb.org/pvldb/vol18/p1376-lu.pdf)). ForeSight's preprint pushes prediction toward plain SQL ([arXiv 2508.17375](https://arxiv.org/html/2508.17375v2)).
- **Neighbouring work keeps interactivity.** Morty's re-execution and Sintr's client re-execution (SOSP 2026) both keep interactive transactions and add re-execution elsewhere, which is the opposite trade from determinism ([Demirbas](https://muratbuffalo.blogspot.com/2025/07/morty-scaling-concurrency-control-with.html), [Sintr](https://arxiv.org/pdf/2608.27091)).
- **ORMs are still the sticking point.** The SIGMOD 2022 study of 8 web applications found 91 ad hoc transactions, every application using them, 53 of 91 with correctness problems, and ORMs among the reasons developers bypass database transactions ([Tang et al.](https://ipads.sjtu.edu.cn/_media/publications/concerto-sigmod22.pdf)). No deterministic system yet plugs into an ORM's session model; see [[Application-Level Isolation Anomalies]] (planned) for the correctness side.

## ***Trade-offs & Open Problems***
---
*The core trade is control versus throughput: letting clients drive transactions is flexible and familiar, while shipping whole transactions to the server is what lets a database order them ahead of time and skip commit votes.*

| Choice | You get | You give up |
|---|---|---|
| One-shot only (stored procedures, expressions, declared blocks) | Full deterministic benefits: no 2PC, no deadlocks, input replication | ORM sessions; external calls inside transactions; developer familiarity |
| Prediction (OLLP, symbolic, learned) | Data-dependent keys without manual declaration | Extra reads, restarts, and analysis that breaks on loops or ranges |
| Execute-first validation | No access sets at all | Aborts under conflict; still needs the whole code |
| Hybrid engines | Interactive and deterministic transactions in one database | Cross-engine aborts and a second concurrency control to maintain |
| Interactive with re-execution (Morty) | Familiar model, fewer aborts | Commit votes return; continuation-passing code |

Open problems:
- **Interactive and deterministic at once.** No published system runs a multi-round client session inside a deterministic order. The CACM overview called for "more research" in 2018, and the gap remained as of 2025 ([Abadi and Faleiro](https://cacm.acm.org/research/an-overview-of-deterministic-database-systems/); [Hong et al.](https://www.vldb.org/pvldb/vol18/p1376-lu.pdf): "deterministic algorithms cannot support interactive transactions").
- **Automatic rewriting.** The SIGMOD 2025 study says most interactive transactions could be made one-shot "with modest effort," but nobody has shown a tool that does it for ORM code at scale ([Nguyen et al.](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf)).
- **Range and inequality predicates.** About 80% of apps use non-equality predicates, which the simplest key-declaration schemes (and Accord's `LET`) can't express ([Nguyen et al.](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf); [draft reference](https://pmcfadin.github.io/cassandra6-docs-workzone/developers/draft/cql/txn-reference.html)).
- **Side effects.** Strictly interactive transactions need an outbox or [[Durable Execution]] around the database, not inside it; see [[Idempotency and Exactly-Once Effects]].
- **Hybrid fairness.** In HDCC an OCC transaction aborts whenever a Calvin transaction holds its lock, so a stream of deterministic work can starve interactive transactions; the paper's mitigation is re-routing to Calvin after an abort ([Hong et al.](https://www.vldb.org/pvldb/vol18/p1376-lu.pdf)).
- **Testing.** Accord's one-shot model will be the first large field test of whether developers accept declared blocks; see [[Isolation Testing]] and [[Verified Database Isolation]] for how such guarantees get checked.

## ***Resources***
---
*Start with the CACM overview for why the interface matters, then the SIGMOD 2025 workload study for what apps really do. Aria and Prognosticator show the two main ways to need less from the client; HDCC is the best current hybrid.*

**Primary papers**
- [An Overview of Deterministic Database Systems](https://cacm.acm.org/research/an-overview-of-deterministic-database-systems/): Abadi and Faleiro, CACM 61(9), Sep 2018 ([citation](https://bibbase.org/network/publication/abadi-faleiro-anoverviewofdeterministicdatabasesystems-2018)).
- [Calvin](https://www.cs.princeton.edu/courses/archive/fall19/cos418/papers/calvin.pdf): Thomson et al., SIGMOD 2012 (OLLP).
- [An Evaluation of the Advantages and Disadvantages of Deterministic Database Systems](https://vldb.org/pvldb/vol7/p821-ren.pdf): Ren, Thomson, Abadi, VLDB 2014.
- [Aria: A Fast and Practical Deterministic OLTP Database](https://pages.cs.wisc.edu/~yxy/pubs/aria.pdf): Lu, Yu, Cao, Madden, VLDB 2020.
- [Exploiting Symbolic Execution to Accelerate Deterministic Databases](https://www.dpss.inesc-id.pt/~praminhas/papers/ICDCS2020.pdf): Issa et al., ICDCS 2020 (Prognosticator).
- [A Hybrid Approach to Integrating Deterministic and Non-deterministic Concurrency Control in Database Systems](https://www.vldb.org/pvldb/vol18/p1376-lu.pdf): Hong, Zhao, Lu, Du, Chen, Pan, Zheng, PVLDB 18(5), 2025 (HDCC).
- [Are Database System Researchers Making Correct Assumptions About Transaction Workloads?](http://www.cs.umd.edu/~abadi/papers/database-workloads.pdf): Nguyen, Niechen, DeCarolis, Abadi, SIGMOD 2025.
- [Ad Hoc Transactions in Web Applications: The Good, the Bad, and the Ugly](https://ipads.sjtu.edu.cn/_media/publications/concerto-sigmod22.pdf): Tang et al., SIGMOD 2022.
- [ForeSight: A Predictive-Scheduling Deterministic Database](https://arxiv.org/html/2508.17375v2): Huang et al., arXiv 2508.17375, 2025 preprint.
- [Sintr: Safe Interactive Transactions in the Presence of Byzantine Clients](https://arxiv.org/pdf/2608.27091): Li, Lee, Alvisi, Crooks, Suri-Payer, SOSP 2026.

**Systems and docs**
- [FaunaDB 2.5.4](https://jepsen.io/analyses/faunadb-2.5.4): Jepsen analysis, Mar 2019, on Fauna's single-expression transactions and pre-read validation.
- [VoltDB: Designing Stored Procedures](https://docs.voltactivedata.com/UsingVoltDB/DesignProc.php): procedures as transactions and determinism rules.
- [CQL Transaction Reference (draft)](https://pmcfadin.github.io/cassandra6-docs-workzone/developers/draft/cql/txn-reference.html): Cassandra 6 `BEGIN TRANSACTION` grammar and restrictions, unofficial preview.
- [Apache Cassandra 6 Accord transactions: what you need to know](https://www.instaclustr.com/blog/apache-cassandra-6-accord-transactions-what-you-need-to-know/): Instaclustr, Apr 2026.
- [Every change in Apache Cassandra 6.0](https://digitalis.io/post/apache-cassandra-6-0-everything-that-changed-in-one-page): Digitalis, Sep 2026.

**Practitioner writing**
- [Morty: Scaling Concurrency Control with Re-Execution](https://muratbuffalo.blogspot.com/2025/07/morty-scaling-concurrency-control-with.html): Murat Demirbas, Jul 2025, on the EuroSys 2023 paper.

## Related Notes

- [[Deterministic Transactions]] — The parent topic: Calvin, OLLP, BOHM, Caracal, Aria, Fauna, SLOG, Detock, with Aria's commit rules worked through.
- [[Distributed Transactions]] — 2PC and the client-driven transactions most databases offer.
- [[Leaderless Consensus]] — Accord's per-key ordering behind Cassandra's declared transactions.
- [[Actor-Oriented Databases]] — Snapper's PACTs and ACTs, an earlier deterministic and non-deterministic hybrid.
- [[MVCC and Version Garbage Collection]] — Snapshots that execute-first and pre-read designs depend on.
- [[Logging in Main-Memory Databases]] — VoltDB's command logging, which relies on deterministic stored procedures.
- [[Replication]] — Why replicas that re-execute need the transaction's code, not a client conversation.
- [[Byzantine Fault Tolerance]] — Order-then-execute replication, and the client-centric alternative Sintr protects.
- [[Secondary Indexes]] — The classic source of data-dependent keys that need OLLP or pivots.
- [[Consistency Models]] — Serializability, which every system here targets.
- [[Isolation Testing]] — Checking the guarantees these designs claim.
- [[Verified Database Isolation]] — Formal side of the same.
- [[Idempotency and Exactly-Once Effects]] — Handling the external side effects that make transactions strictly interactive.
- [[Durable Execution]] — Moving multi-step, side-effecting workflows out of the database transaction.
- [[Application-Level Isolation Anomalies]] — (planned) When ORMs and ad hoc transactions go wrong.
- [[Connection Pooling and Database Proxies]] — (planned) Where client sessions and transaction boundaries meet the database.
