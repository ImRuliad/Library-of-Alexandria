---
tags:
  - distributed-systems
  - data-and-storage
  - isolation-testing
  - testing
  - sql
  - predicates
status: draft
sources:
  - https://www.doc.ic.ac.uk/~afd/papers/2024/EuroSys.pdf
  - https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf
  - https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf
  - https://www.usenix.org/conference/osdi23/presentation/jiang
  - https://gaoyu-cn.github.io/paper/2023-icse-troc.pdf
  - https://gaoyu-cn.github.io/paper/2024-icse-txbug.pdf
  - https://www.vldb.org/pvldb/vol18/p2547-cui.pdf
  - https://conf.researchr.org/details/issta-2025/issta-2025-papers/75/Detecting-Isolation-Anomalies-in-Relational-DBMSs
  - https://arxiv.org/html/2511.17377v1
  - https://arxiv.org/pdf/2609.05288
  - https://arxiv.org/pdf/2007.08292.pdf
  - https://jepsen.io/consistency/phenomena/p3
  - https://jepsen.io/analyses/postgresql-12.3
  - https://jepsen.io/analyses/mysql-8.0.34
  - https://jepsen.io/analyses/particledb-1.1.4
  - https://www.postgresql.org/docs/current/transaction-iso.html
  - https://arxiv.org/abs/2003.10554
  - https://arxiv.org/pdf/2604.20587
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Predicate Reads and Phantoms|Predicate Reads and Phantoms]]
    - [[#Version Sets and Predicate Edges|Version Sets and Predicate Edges]]
    - [[#A Cycle Only Predicates Can See, a Worked Example|A Cycle Only Predicates Can See, a Worked Example]]
    - [[#How Databases Stop Phantoms|How Databases Stop Phantoms]]
    - [[#Why the Black Box Is Blind Here|Why the Black Box Is Blind Here]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Four Families of Checkers|Four Families of Checkers]]
    - [[#Gray-Box Version Recovery: Emme and Enne|Gray-Box Version Recovery: Emme and Enne]]
    - [[#SQL Semantics in a Solver: Troubadour|SQL Semantics in a Solver: Troubadour]]
    - [[#A Lost Deposit, a Worked Example|A Lost Deposit, a Worked Example]]
    - [[#Oracle Construction for SQL Engines|Oracle Construction for SQL Engines]]
    - [[#A Blocked Update That Missed a Row, a Worked Example|A Blocked Update That Missed a Row, a Worked Example]]
    - [[#Differential and Metamorphic SQL Testing|Differential and Metamorphic SQL Testing]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most isolation checkers treat a database as a key-value store, so they can't see a `WHERE` clause, and they can't tell repeatable read from serializable. This note covers the tools that close that gap: ones that ask the database for its version order, ones that model SQL in a solver, and ones that build an expected answer for each SQL statement and compare.*

- **The gap:** a predicate read (`SELECT ... WHERE balance < 5`) depends on rows that *don't* match, including rows that don't exist yet. [[Isolation Testing|Elle-style checkers]] see only item reads, so they detect G2-item but not G2, and "cannot distinguish between repeatable read and serializability" ([Kingsbury and Alvaro, 2020](https://arxiv.org/abs/2003.10554)). Jepsen still lists general predicate tests as early research ([Jepsen, MySQL 8.0.34](https://jepsen.io/analyses/mysql-8.0.34)).
- **Gray box (Emme, Enne):** a few hundred lines of per-database code recover the version order and each predicate's version set from change feeds or MVCC internals, then check Adya's full definitions, predicates included. Emme caught PostgreSQL histories with predicate-only anomalies that Elle accepted as serializable ([Clark et al., EuroSys 2024; 2026 journal version](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)).
- **SQL in a solver (Troubadour):** encode what each SQL statement could have returned from some legal committed state, under a chosen level, and ask an SMT solver whether the observations fit. It handles joins, predicates, aggregates and stored procedures, and found two new bugs in an unreleased industrial database ([Pick et al., OOPSLA 2025](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf)).
- **Oracle construction (Troc, TxCheck, WriteCheck, IsoRel, APTrans):** generate small SQL transactions, then derive the expected result from per-statement views, equivalent serial runs or final-state comparison. Dozens of bugs in MySQL, MariaDB, TiDB and others.
- **Where it is now (Nov 2026):** the techniques exist but are not yet routine in shipping test suites. Jepsen's 2026 ParticleDB test used SQL differential testing against PostgreSQL rather than a predicate checker ([Jepsen](https://jepsen.io/analyses/particledb-1.1.4)), and the research tools disagree about each other's false positives.

## ***The Problem***
---
*Real applications use SQL, and SQL means predicates, joins, indexes and blocking. Bugs in those paths are invisible to checkers built around keys and lists, and a large share of real transaction bugs live exactly there.*

The [[Isolation Testing]] overview explains black-box checking: run random transactions, record what clients saw, rebuild Adya's dependency graph, and look for cycles. That works well for item reads and writes. It breaks down in three places.

1. **Predicates depend on absence.** If a query `WHERE balance < 5` returns nothing, it still depended on every row that *could* have matched. A concurrent insert of a matching row is a conflict even though the query never returned it. A client log of returned rows can't show which non-matching versions the query looked at.
2. **The top of the ladder is a predicate distinction.** Adya's PL-2.99 (repeatable read) and PL-3 (serializable) differ only in whether predicate cycles (G2) are banned on top of item cycles (G2-item). Jepsen's MySQL report puts it as PL-2.99 being "distinguished from Serializable only by predicate safety" ([Jepsen](https://jepsen.io/analyses/mysql-8.0.34)). Its PostgreSQL 12.3 report says plainly, "We have thus far punted on how to represent, generate, and verify the correctness of transactions involving predicates" ([Jepsen](https://jepsen.io/analyses/postgresql-12.3)).
3. **SQL engines have their own bugs.** A 2024 study of 140 transaction bugs from MySQL, PostgreSQL, SQLite, MariaDB, CockroachDB and TiDB found 31.4% were isolation violations, 76.4% failed silently, and existing verification and testing approaches could detect only 45.7% of them ([Cui et al., ICSE 2024](https://gaoyu-cn.github.io/paper/2024-icse-txbug.pdf)). A follow-up reported that history checkers (Elle, Cobra, Emme) detected none of 29 critical bugs in its comparison, because many bugs never form a dependency cycle ([Cui et al., PVLDB 2025](https://www.vldb.org/pvldb/vol18/p2547-cui.pdf)); that is the follow-up authors' claim about their own benchmark.

So the questions are: how do you know which versions a predicate looked at, and how do you know what a SQL statement *should* have returned?

## ***Foundations***
---
*You need Adya's version sets, the two predicate edge types they create, and a feel for why a database's phantom protection (predicate locks, gap locks) is exactly the kind of code that goes wrong. Then it is clear why a client log alone isn't enough.*

#### **Predicate Reads and Phantoms**
A **phantom** is the classic predicate anomaly: a transaction's query result set changes under it because another transaction inserted, deleted or updated a matching row. The ANSI-era definitions come in two strengths ([Jepsen P3](https://jepsen.io/consistency/phenomena/p3)):

| Name | Pattern | Reading |
|---|---|---|
| P3 (broad) | $r_1[P] \ldots w_2[y \in P] \ldots$ (any commits or aborts) | Any write into a predicate someone read is suspect |
| A3 (strict) | $r_1[P] \ldots w_2[y \in P] \ldots c_2 \ldots r_1[P] \ldots c_1$ | The same query, run twice, saw a committed insert in between |

Jepsen prefers Adya's **G2** (a dependency cycle containing at least one anti-dependency, item or predicate) because P3 assumes one global sequence of events and also fires when both transactions abort; it calls G2 "what we think the standard meant to say" ([Jepsen P3](https://jepsen.io/consistency/phenomena/p3)). Jepsen also notes that ANSI P3 "only prohibits inserts affecting a predicate, but not updates or deletes" ([Jepsen](https://jepsen.io/analyses/mysql-8.0.34)). See [[Consistency Models]] for the full ladder.

#### **Version Sets and Predicate Edges**
Adya makes predicates precise with a **version set**: for a predicate read $r_i(P)$, $\mathrm{Vset}(P)$ holds one version of *every* object in the table that the predicate was evaluated over, matching or not. Given the version order $\ll$ on each object, Clark et al. state the two predicate edges this way ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)):

$$
\begin{aligned}
x_k \text{ changes the matches of } P &\iff P(x_k) \neq P(x_{k-1})\\[4pt]
T_j \xrightarrow{\text{pred-wr}} T_i &\iff T_j \text{ installs } x_k,\ x_k \text{ changes the matches of } P,\ x_k \le \mathrm{Vset}(P)[x]\\[4pt]
T_i \xrightarrow{\text{pred-rw}} T_j &\iff T_j \text{ installs } x_m,\ \mathrm{Vset}(P)[x] \ll x_m,\ x_m \text{ changes the matches of } P
\end{aligned}
$$

**In plain English:** a write matters to a query only if it flips whether the row matches (an update from 6 to 7 doesn't matter to `< 5`; an update from 4 to 6 does). If the query's snapshot already included a flipping write, the query depends on its writer (pred-wr). If a flipping write came *after* the query's snapshot, the query must be ordered before that writer (pred-rw, the predicate anti-dependency). Inserts and deletes count as writes, with "doesn't exist" as a non-matching version.

Clark et al. add one more check that Adya takes for granted: **result set mismatch**, where a version in the version set matches the predicate but is missing from the rows actually returned, or the reverse ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)). A checker can't assume the query evaluator is correct, because that is one of the things under test.

#### **A Cycle Only Predicates Can See, a Worked Example**
From Clark et al.'s Figure 4 ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)). One row $x$, predicate $P$ = "value < 5".

| Transaction | Operation | Version |
|---|---|---|
| $T_1$ | write $x = 4$ | $x_1$ |
| $T_2$ | write $x = 6$ | $x_2$, with $x_1 \ll x_2$ |
| $T_3$ | predicate read $P$ with $\mathrm{Vset}(P) = \{x_2\}$, result empty | |
| $T_3$ | item read $x = 4$ | reads $x_1$ |

1. $x_2$ changes the matches of $P$ ($4 < 5$ matches, $6 < 5$ doesn't), and $x_2$ is in $T_3$'s version set. So $T_2 \xrightarrow{\text{pred-wr}} T_3$.
2. $T_3$'s item read returned $x_1$, and $T_2$ installed the next version $x_2$. So $T_3 \xrightarrow{rw} T_2$.
3. Cycle $T_2 \to T_3 \to T_2$: not serializable.

Now drop the predicate edge, as an item-only checker must. The remaining edges are $T_1 \xrightarrow{ww} T_2$, $T_1 \xrightarrow{wr} T_3$ and $T_3 \xrightarrow{rw} T_2$, which is acyclic (serial order $T_1, T_3, T_2$ fits). The item-only checker says "serializable". In plain words: $T_3$'s query saw the world after $T_2$ (nothing below 5) while its point read saw the world before $T_2$ ($x = 4$). It looked at two different moments in one transaction, and only the predicate reveals it.

```mermaid
flowchart LR
    T1((T1: x=4)) -- ww --> T2((T2: x=6))
    T1 -- wr --> T3((T3))
    T3 -- "rw: read x=4, T2 overwrote it" --> T2
    T2 -. "pred-wr: query saw x=6, no match" .-> T3
```

The dotted edge is the one a key-value checker never draws.

#### **How Databases Stop Phantoms**
Phantom protection is extra machinery on top of row-level concurrency control, and every implementation approximates.

- **PostgreSQL SSI** keeps non-blocking predicate locks (`SIReadLock` in `pg_locks`) "based on data actually accessed by a transaction". Which locks it takes "will depend on the plan used by the query", fine-grained tuple locks may be merged into page locks, and "a sequential scan will always necessitate a relation-level predicate lock" ([PostgreSQL 19 docs](https://www.postgresql.org/docs/current/transaction-iso.html)). So correctness depends on the query plan and on lock escalation under memory pressure, which ties phantom safety to [[Secondary Indexes|index]] choice.
- **PostgreSQL repeatable read** is snapshot isolation, and its docs mark phantoms as "Allowed, but not in PG" ([PostgreSQL docs](https://www.postgresql.org/docs/current/transaction-iso.html)); it still permits G2-item write skew, which Jepsen observed at about 140 anti-dependency cycles per minute in one history ([Jepsen](https://jepsen.io/analyses/postgresql-12.3)).
- **MySQL InnoDB repeatable read** "appears to prohibit certain phantoms" while allowing G2-item, G-single and lost updates on a single healthy node ([Jepsen](https://jepsen.io/analyses/mysql-8.0.34)).
- **Lock-based engines** decide blocking per row and per index range. Troc models this with "a DBMS-agnostic, row- and index-based lock model, plus predicate checks" ([Dou et al.](https://gaoyu-cn.github.io/paper/2023-icse-troc.pdf)), and WriteCheck's authors judged some reports to be design choices stemming from MySQL's semi-consistent reads and TiDB's lack of gap locks ([Cui et al.](https://www.vldb.org/pvldb/vol18/p2547-cui.pdf)).

The upshot: predicate safety depends on plans, indexes and escalation, so it behaves differently from primary-key safety and has to be tested separately. Jepsen says as much: "we'd like to evaluate MySQL predicate safety and see if it differs from primary-key operations" ([Jepsen](https://jepsen.io/analyses/mysql-8.0.34)).

#### **Why the Black Box Is Blind Here**
For item reads, Elle makes the version order visible by appending unique values to lists ([[Isolation Testing#Making Histories Checkable|Making Histories Checkable]]). For predicate reads, the checker would also need the version set: which version of *every* row, including rows that didn't match and rows that didn't exist, the query evaluated. Nothing in the returned rows says that. A checker could enumerate all possible version sets, but checking serializability and snapshot isolation is already NP-complete for item-only histories ([[Isolation Testing#Why Checking Is Hard|Why Checking Is Hard]]), and adding per-predicate choices makes the search worse. So every practical approach brings in extra information: the database's internals (gray box), a model of SQL semantics (solver), or a second execution to compare against (oracle construction).

## ***How We Got Here***
---
*Predicates were in the isolation definitions from the start, but testing them waited on two developments: SQL-level test generators from the database-fuzzing community (2020 onward) and checkers that could see or model version sets (2023 onward).*

```mermaid
timeline
    title Predicate and SQL isolation checking
    section Definitions
        1995 : Critique of ANSI levels, P3 vs A3 phantoms
        1999 to 2000 : Adya's version sets and G2
    section Key-value era
        2020 : Elle punts on predicates : Jepsen PostgreSQL 12.3 : NoREC for SQL logic bugs
    section SQL-level testing
        2023 : Troc (ICSE) : TxCheck (OSDI) : Jepsen MySQL calls predicate tests early research
        2024 : Emme and Enne (EuroSys) : 140-bug transaction study (ICSE)
        2025 : IsoRel (ISSTA) : WriteCheck (PVLDB) : Troubadour (OOPSLA) : APTrans preprint
        2026 : Emme and Enne journal version : Jepsen ParticleDB SQL differential : Augur (OOPSLA)
```

| Year | Step | Problem it answered | Source |
|---|---|---|---|
| 1999 to 2000 | **Adya's predicate model.** Version sets and predicate dependencies make phantoms a cycle shape (G2). | Lock-based phantom definitions didn't fit multi-version systems. | [Jepsen P3](https://jepsen.io/consistency/phenomena/p3) |
| 2020 | **Elle** detects every Adya anomaly except predicate ones. | Scaling item-level checks; predicates explicitly left out. | [Kingsbury and Alvaro](https://arxiv.org/abs/2003.10554) |
| 2020 | **NoREC.** Compare an optimized query with a rewrite the optimizer can't touch; 159 new bugs, 141 fixed, across SQLite, MariaDB, PostgreSQL and CockroachDB. | Finding wrong query results (logic bugs) without a reference engine. | [Rigger and Su, ESEC/FSE 2020](https://arxiv.org/pdf/2007.08292.pdf) |
| 2023 | **Troc.** Split concurrent transactions into statements and run each on a constructed view of the visible versions; 5 previously unknown isolation bugs in MySQL, MariaDB and TiDB. | Single-statement oracles can't see concurrency. | [Dou et al., ICSE 2023](https://gaoyu-cn.github.io/paper/2023-icse-troc.pdf) |
| 2023 | **TxCheck.** Statement-level dependency graphs build semantically equivalent test cases; 56 bugs in TiDB, MySQL and MariaDB, 52 confirmed, 18 fixed. | Oracles for complex SQL and predicates. | [Jiang et al., OSDI 2023](https://www.usenix.org/conference/osdi23/presentation/jiang) |
| 2024 | **Emme and Enne.** Recover version order and version sets from the database; first general-purpose checker for predicate histories, per its authors. | Black-box checkers can't see predicates. | [Clark et al., EuroSys 2024](https://www.doc.ic.ac.uk/~afd/papers/2024/EuroSys.pdf) |
| 2024 | **Transaction bug study.** 140 bugs; 93.6% need at most 3 transactions, 94.3% are deterministic. | What real transaction bugs look like, so generators can target them. | [Cui et al., ICSE 2024](https://gaoyu-cn.github.io/paper/2024-icse-txbug.pdf) |
| 2025 | **IsoRel.** Two auxiliary columns per table record which rows each statement touched; dependency graph plus pattern matching; 48 unique Adya anomalies across MySQL, PostgreSQL, MariaDB, CockroachDB and TiDB. | Black-box checking that works on real SQL engines. | [Yang et al., ISSTA 2025](https://conf.researchr.org/details/issta-2025/issta-2025-papers/75/Detecting-Isolation-Anomalies-in-Relational-DBMSs) |
| 2025 | **WriteCheck.** Write-specific serializability: compare final database state with inferred serial runs; 13 critical bugs confirmed, 11 new. | Many bugs never show up as a cycle. | [Cui et al., PVLDB 2025](https://www.vldb.org/pvldb/vol18/p2547-cui.pdf) |
| 2025 | **Troubadour.** Observational correctness of SQL histories via SMT. | Checking semantics and isolation together for real SQL. | [Pick et al., OOPSLA 2025](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf) |
| 2026 | **Augur.** Predicts unserializable executions of SQL applications under weaker levels, with predicates encoded in SMT. | Finding which application code is unsafe at RC or RR. | [Geng et al., OOPSLA 2026](https://arxiv.org/pdf/2609.05288) |

## ***How It Works***
---
*Every approach answers the same two questions differently: where does the version information come from, and where does the expected answer come from? Pick the family by what access you have to the database and what kind of bug you're hunting.*

### Four Families of Checkers

```mermaid
flowchart TB
    Q{What do you have?}
    Q -->|Hooks into the database's internals| GB[Gray box: Emme, Enne]
    Q -->|Only client logs, plus a SQL model| SMT[SQL semantics in SMT: Troubadour]
    Q -->|A test generator and the engine itself| OC[Oracle construction: Troc, TxCheck, WriteCheck, IsoRel, APTrans]
    Q -->|A second implementation or rewrite| DIFF[Differential and metamorphic: NoREC, DT2, Jepsen vs PostgreSQL]
    GB --> V1[Version order and version sets from CDC or MVCC]
    SMT --> V2[Search for any legal committed state that explains each result]
    OC --> V3[Expected result from views, serial replays or final state]
    DIFF --> V4[Expected result from the other implementation]
```

### Gray-Box Version Recovery: Emme and Enne
**Emme** takes a **version certificate** from the database: an expected version order (a total order of committed writes per object) and an expected version set for each predicate read. The certificate is derived from the concurrency-control protocol's own invariants; for a timestamp-ordering protocol, version order follows timestamps. Emme then builds Adya's graph with predicate edges and checks it. It also rejects histories that are acceptable only by coincidence: if the history happens to be serializable but violates the protocol's invariant, that is still a bug ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)).

How each database gives up its certificate, without modifying the database ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)):

| Database | Version order from | Version sets from | Integration size |
|---|---|---|---|
| CockroachDB v21.2.17 | `CHANGEFEED` ([[Change Data Capture]]) | Transaction timestamps | About 200 lines of Python |
| TiDB 5.3.0 | Scanning the MVCC store through an HTTP debugging API | `start_ts` (optimistic) or `for_update_ts` (pessimistic) | About 150 lines |
| PostgreSQL 13.3 | Debezium CDC over logical replication | `pg_current_snapshot()` plus a "shadow transaction" sharing that snapshot | Just over 300 lines |

To decide whether each version in a version set matches the predicate, Emme uses a **matches oracle**: either load the version set back into the database and run the predicate there (simple, but trusts the evaluator), or run it through a small SQL interpreter (about 100 lines of Python in their prototype). Predicate checking costs grow with predicates times writes, $O(P \cdot W)$ ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)).

**Why the certificate catches more.** In their Figure 3, $T_1$ writes $x = 1$, $T_2$ writes $y = 2$, and $T_3$ runs "$> 0$" whose expected version set is $\{x, y\}$, yet returns only $x$. A black-box checker accepts the serial order $T_1, T_3, T_2$. Emme rejects it because under multi-version timestamp ordering $T_3$'s snapshot should have included $y$ ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)).

**Enne** skips version sets. It takes an **expected serialization order** (for CockroachDB, transaction timestamps), replays transactions in that order against a current state, and checks every read and predicate result against it. That makes it much faster but serializability-only, and it needs a protocol that has such an order; the paper notes PostgreSQL's SSI does not by default ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)).

| Measurement | Result | Source |
|---|---|---|
| Emme vs Elle | 1.2 to 3.6x faster | [EuroSys 2024](https://www.doc.ic.ac.uk/~afd/papers/2024/EuroSys.pdf) |
| 100,000 item-only transactions, CockroachDB | Enne 1.7 s, Emme 98.3 s, Elle 184.2 s | [TOCS 2026](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf) |
| 2,500 transactions with predicates | Enne 0.6 s, Emme 76.2 s | [TOCS 2026](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf) |
| Bugs | Known PostgreSQL 12.3 serializable bug; all three bugs a CockroachDB engineer planted blind | [TOCS 2026](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf) |
| Predicate-only anomalies | PostgreSQL read committed histories that Elle accepted as serializable, rejected by Emme | [TOCS 2026](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf) |

The catch is trust in the recovery path: a bug in the CDC pipeline or a wrong invariant can produce false alarms or misses. CockroachDB and TiDB report only a transaction's final write per object, so the authors allowed predicate updates only in transactions with no other writes ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)). They name Histex as the only other tool that can check predicate histories, limited to single-version locking systems.

### SQL Semantics in a Solver: Troubadour
Troubadour stays black box. It needs client logs of each statement's response, commit or abort, and start and commit times, not the internal version order. A database claiming level $I$ is **observationally correct** if some sequence of states exists in which every statement's output matches what was observed and the sequence obeys both SQL semantics and $I$ ([Pick et al.](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf)).

How it encodes this ([Pick et al.](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf)):
- **Version-aware semantics:** a transaction may read each key from any committed state, named by a symbolic state identifier, and always sees its own writes. Isolation levels then constrain which states are allowed.
- **Partly symbolic state:** values stay concrete where possible and become SMT expressions only where the choice of state matters, so most statements execute directly instead of producing constraints.
- **One constraint per transaction:** "symbolic result equals observed result" for each statement, conjoined across the history and checked prefix by prefix, which localizes the first failing transaction.
- **SQL covered:** `SELECT`, `UPDATE`, `INSERT`, `DELETE`, joins, `WHERE` predicates, stored procedures, cursors, loops, conditionals, `ORDER BY` and `SUM`/`MAX`/`MIN`. No views.

Each level becomes a condition on which states a transaction may read, adapted from Crooks et al.'s client-centric definitions ([Pick et al.](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf)):

| Level | Condition |
|---|---|
| Serializable | Read the most recent state (RMR) |
| Strict serializable | RMR, plus states ordered by real time |
| Snapshot isolation | One snapshot (ROS), no future reads (NFR), no write conflict (NWC) |
| Serializable snapshot isolation | RMR relative to start time, plus NWC |
| Read committed | No future reads only |

### A Lost Deposit, a Worked Example
From Troubadour's §2 ([Pick et al.](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf)). Account 1 holds 100, account 2 holds 300, under serializable snapshot isolation. Four transactions commit: a transfer, a deposit of 100, a second transfer, and a balance check that returns **420**.

1. Under every allowed ordering of committed states, the balance check could only have returned 410, 400, 310 or 300. 420 isn't among them, so the semantic constraint is unsatisfiable.
2. Separately, the second transfer overwrote the balance the deposit had just written, which no write conflict (NWC) forbids, so the isolation constraint is unsatisfiable too.

Troubadour reports both, and because it checks prefixes it points at the first transaction where no explanation exists. Note what it needed: the SQL text, the results and the commit timestamps, nothing from inside the database.

Performance is the price. In five minutes it checked 2,860 serializable transactions on Twitter, 451 on RUBiS and 445 on TPC-C, and 496, 311 and 121 at read committed. On 100 read-committed key-value logs, Elle averaged 2.9 s and called only 47 correct (the rest "unknown"), while Troubadour averaged 9.3 s and proved all 100 correct. On an unreleased industrial database it checked 1,096,548 bank transactions in 1.76 hours and found two new bugs: an index that returned no rows after a table was created and filled in the same transaction, and a primary-key lookup returning several rows ([Pick et al.](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf)).

**Augur** (OOPSLA 2026) turns the same SMT-over-SQL idea around: given one observed serializable run of an application, it predicts a feasible *unserializable* run under read committed or repeatable read, reporting only view-serializability violations. It found such runs for most Smallbank, Voter and TPC-C executions on MySQL repeatable read, but its largest case took about 17 hours, so its authors see it as practical for windows of roughly a thousand statements ([Geng et al.](https://arxiv.org/pdf/2609.05288)). It tests the application's choice of level, not the database.

### Oracle Construction for SQL Engines
The database-testing community attacks the engine directly: generate small random schemas and SQL transactions (often with SQLancer), run them concurrently in a chosen interleaving, and build an expected answer to compare against. The 2024 bug study is why small cases work: 93.6% of bugs need at most three transactions, 89.3% at most one initial table, and 86.8% of initial tables have five rows or fewer ([Cui et al.](https://gaoyu-cn.github.io/paper/2024-icse-txbug.pdf)).

| Tool | Where the expected answer comes from | Result | Source |
|---|---|---|---|
| **Troc** (ICSE 2023) | Each statement runs on a view built from row versions visible under the level; a row-and-index lock model predicts blocking | 12 unique bugs, 5 new isolation bugs in MySQL 8.0.25, MariaDB 10.5.12, TiDB 5.2.0 | [Dou et al.](https://gaoyu-cn.github.io/paper/2023-icse-troc.pdf) |
| **TxCheck** (OSDI 2023) | Statement-dependency graphs, captured by SQL instrumentation, yield semantically equivalent test cases | 56 bugs, 52 confirmed, 18 fixed in TiDB, MySQL, MariaDB | [Jiang et al.](https://www.usenix.org/conference/osdi23/presentation/jiang) |
| **IsoRel** (ISSTA 2025) | Two auxiliary columns per table record the rows each statement accessed; dependency graph plus anomaly patterns | 48 unique Adya anomalies in MySQL, PostgreSQL, MariaDB, CockroachDB, TiDB | [Yang et al.](https://conf.researchr.org/details/issta-2025/issta-2025-papers/75/Detecting-Isolation-Anomalies-in-Relational-DBMSs) |
| **WriteCheck** (PVLDB 2025) | Infer serial schedules from the observed one, replay them, compare final database state (write-specific serializability) | 22 unique violations, 13 confirmed critical, 11 new | [Cui et al.](https://www.vldb.org/pvldb/vol18/p2547-cui.pdf) |
| **APTrans** (arXiv Nov 2025) | Generate transactions from anomaly patterns (dirty write, lost update, write skew, 40 new ones), align `WHERE` clauses so they hit the same rows, match the dependency graph against banned patterns | 13 unique bugs, 11 confirmed in MySQL, MariaDB, OceanBase | [Liu et al.](https://arxiv.org/html/2511.17377v1) |

**Write-specific serializability** is worth spelling out, because it skips the dependency graph entirely. Let $S$ be the concurrent schedule and $D_0$ the initial database:

$$
\mathrm{WSS}(S) \iff \exists \text{ serial order } \sigma \text{ of the committed transactions such that } \mathrm{state}(S, D_0) = \mathrm{state}(\sigma, D_0)
$$

**In plain English:** ignore what reads returned; just ask whether the final tables could have come from running the transactions one at a time. WriteCheck found that 32 of 35 critical bugs it studied (91.4%) violate WSS, and that it caught all 29 critical bugs in its comparison set, against 23 for DT2, 14 for Troc and 16 for TxCheck ([Cui et al.](https://www.vldb.org/pvldb/vol18/p2547-cui.pdf)). The weakness is the mirror image: a bug that returns a wrong read but leaves the right final state passes.

### A Blocked Update That Missed a Row, a Worked Example
MySQL bug #104833, found by Troc ([Dou et al.](https://gaoyu-cn.github.io/paper/2023-icse-troc.pdf)). Read committed. A table with column `c1` (some rows null) and `c2` (all 0).

| Step | tx1 | tx2 |
|---|---|---|
| 1 | `UPDATE t SET c1 = 10` | |
| 2 | | `UPDATE t SET c2 = 20 WHERE c1 IS NOT NULL` (blocks on tx1's row locks) |
| 3 | `COMMIT` | |
| 4 | | (unblocks, finishes) `COMMIT` |

Troc's per-statement view for tx2's update, taken after tx1 commits, has `c1 = 10` on every row, so every row matches the predicate and every `c2` should be 20. MySQL left the first row's `c2` at 0. A predicate re-evaluated after blocking used a stale version for one row. No item-level history would show this: there is no read result to compare, and the anomaly is in which rows a `WHERE` clause selected.

### Differential and Metamorphic SQL Testing
When there is no model of the right answer, compare against something that should agree. The idea comes from compilers ([[Compiler Testing and Fuzzing]]).

- **Against a rewrite (metamorphic):** NoREC runs `SELECT * FROM t WHERE p` and also `SELECT (p IS TRUE) FROM t`, which forces evaluation on every row; the row count must equal the number of TRUEs ([Rigger and Su](https://arxiv.org/pdf/2007.08292.pdf)). It targets single-statement logic bugs, which sit underneath every predicate checker: if the `WHERE` evaluator is wrong, isolation results are meaningless.
- **Against other engines:** DT2 runs the same transactional tests on several MySQL-compatible systems and compares; later papers note it is limited to MySQL-compatible engines and that its reports include compatibility differences ([Cui et al.](https://www.vldb.org/pvldb/vol18/p2547-cui.pdf), [Liu et al.](https://arxiv.org/html/2511.17377v1)).
- **Against PostgreSQL, in Jepsen:** the October 2026 ParticleDB analysis generated random tables and SQL and compared results with PostgreSQL, alongside Elle's list-append and register workloads, and surfaced predicate bugs such as `SELECT ... WHERE FALSE` returning rows ([Jepsen](https://jepsen.io/analyses/particledb-1.1.4)).

### Side by Side

| Approach | Needs | Predicates | Levels | Speed | Main risk |
|---|---|---|---|---|---|
| Emme | Per-database recovery code (150 to 300 lines) | Yes, full Adya | SER, SI | Thousands of predicate transactions in minutes | Recovery bug; trusts reported order |
| Enne | Expected serialization order | Yes, by replay | SER only | Sub-second for thousands | Needs a protocol with such an order |
| Troubadour | Client logs and timestamps | Yes, plus joins, aggregates, procedures | RC to strict SER | Hundreds to thousands of transactions per 5 min on OLTP benchmarks | Clock drift in commit order; SQL fragment only |
| Troc, TxCheck, IsoRel, APTrans | A generator and the engine | Yes, via views or row tracking | Engine's levels | Fast per case | Disputed false positives |
| WriteCheck | Engine plus serial replay | Implicitly, through final state | Serializable (write-only view) | Fast | Misses wrong reads with right final state |
| Differential (NoREC, DT2, vs PostgreSQL) | Another engine or rewrite | Single-statement | None directly | Fast | Legitimate differences look like bugs |

## ***Where It Is Now***
---
*As of November 2026, every piece needed to test predicate isolation exists in research, but none is yet a standard part of how databases ship. The field is converging on small generated SQL cases plus some help from the database, and arguing about precision.*

- **Gray box matured.** The 2026 journal version of Emme and Enne adds King Cobra (Cobra given the recovered version order), and concludes that version certificates can be defined and recovered for TiDB, PostgreSQL and CockroachDB ([Clark et al.](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf)). The prototypes target old releases (PostgreSQL 13.3, TiDB 5.3.0, CockroachDB v21.2.17), so integrating with current versions is open work.
- **Jepsen still tests SQL by difference, not by predicate checker.** Its 2023 MySQL report called general predicate tests "still early" research ([Jepsen](https://jepsen.io/analyses/mysql-8.0.34)), and its 2026 ParticleDB analysis relied on SQL differential testing for predicate correctness ([Jepsen](https://jepsen.io/analyses/particledb-1.1.4)). I found no 2025 to 2026 Jepsen report that checks G2 with predicates directly.
- **Item checkers are widening.** Boomslang (arXiv, April 2026) supports range queries and iterators in a modular black-box checker ([Zhang, Mu and Tan](https://arxiv.org/pdf/2604.20587)), a step toward predicates without database hooks; see [[Isolation Testing#Where It Is Now|Isolation Testing]].
- **SQL engine testers disagree.** APTrans reported that in its 72-hour comparison every TxCheck and Troc report on MySQL, MariaDB and OceanBase was a false positive, while all of its own were true positives ([Liu et al.](https://arxiv.org/html/2511.17377v1)); WriteCheck reported that Elle, Cobra and Emme caught none of its 29 critical bugs ([Cui et al.](https://www.vldb.org/pvldb/vol18/p2547-cui.pdf)). These are each team's claims about benchmarks they chose; no independent comparison exists yet.
- **Testing the application's level, too.** Augur (OOPSLA, October 2026) predicts real unserializable behaviour for SQL applications run at read committed or repeatable read, including all five checkout benchmarks of the Spree e-commerce app ([Geng et al.](https://arxiv.org/pdf/2609.05288)).
- **Proof as an alternative.** Work on proving implementations meet RC or SI (see [[Verified Database Isolation]]) sidesteps sampling entirely, but so far for key-value interfaces, not SQL.

## ***Trade-offs & Open Problems***
---
*The more the checker knows about the database, the more it can check and the more it has to trust. Every approach here buys predicate coverage by trusting something: a change feed, a SQL model, a lock model or another engine.*

| Choice | Gain | Cost |
|---|---|---|
| Gray box (version certificates) | Full Adya with predicates; catches "correct by coincidence" histories | Per-database code; trusts CDC and the chosen invariant |
| Black box + SQL model in SMT | No database changes; checks semantics as well as isolation | Slow on read-heavy, nondeterministic workloads; SQL subset; needs good timestamps |
| Generated SQL + constructed oracle | Finds engine bugs in blocking, locking and predicate re-evaluation | Lock and visibility models must match each engine; false positives |
| Final-state comparison (WSS) | Simple, no graph, catches acyclic bugs | Blind to wrong reads that leave correct state |
| Differential | Cheap; catches evaluator bugs | Engines legitimately differ (NULL handling, locking choices) |

Open problems:
- **Black-box predicate checking at scale.** No tool yet checks G2 from client logs alone at Elle-like scale; Troubadour is complete but checks hundreds to thousands of OLTP transactions in five minutes ([Pick et al.](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf)).
- **Distributed SQL under faults.** Most SQL-level tools run single-node or healthy clusters. Predicate bugs during failover and [[Clock Synchronization|clock trouble]], the cases Jepsen's nemesis targets, are largely untested.
- **Plan-dependent safety.** Because PostgreSQL's predicate locks depend on the query plan ([PostgreSQL docs](https://www.postgresql.org/docs/current/transaction-iso.html)), a test suite needs to force different plans (index scans, sequential scans, lock escalation) to cover phantom protection; generators don't systematically do this.
- **Trusting the oracle.** The precision dispute between Troc, TxCheck and APTrans shows that a constructed oracle is itself a model of the engine that can be wrong. A neutral benchmark of known transaction bugs would settle a lot.
- **Testing absence.** As with all isolation testing, a clean run shows no anomaly was observed, not that none exists ([[Isolation Testing#Trade-offs & Open Problems|Isolation Testing]]).

## ***Resources***
---
*Start with Clark et al. for how predicates fit Adya's graph, then Troubadour for the black-box alternative, then the 2024 bug study to see what real transaction bugs look like.*

**Primary papers**
- [Validating Database System Isolation Level Implementations with Version Certificate Recovery (Emme)](https://www.doc.ic.ac.uk/~afd/papers/2024/EuroSys.pdf): Clark, Donaldson, Wickerson and Rigger, EuroSys 2024.
- [Bringing Order to Practical Validation of Database Isolation Levels (Emme, Enne, King Cobra)](https://www.doc.ic.ac.uk/~afd/papers/2026/TOCS.pdf): Clark, Rigger, Wickerson and Donaldson, 2026 journal version.
- [Checking Observational Correctness of Database Systems (Troubadour)](https://pages.cs.wisc.edu/~aws/papers/oopsla25b.pdf): Pick, Xu, Desai, Seshia and Albarghouthi, OOPSLA 2025.
- [Detecting Transactional Bugs in Database Engines via Graph-Based Oracle Construction (TxCheck)](https://www.usenix.org/conference/osdi23/presentation/jiang): Jiang, Liu, Rigger and Su, OSDI 2023.
- [Detecting Isolation Bugs via Transaction Oracle Construction (Troc)](https://gaoyu-cn.github.io/paper/2023-icse-troc.pdf): Dou et al., ICSE 2023.
- [Understanding Transaction Bugs in Database Systems](https://gaoyu-cn.github.io/paper/2024-icse-txbug.pdf): Cui et al., ICSE 2024.
- [Detecting Isolation Anomalies in Relational DBMSs (IsoRel)](https://conf.researchr.org/details/issta-2025/issta-2025-papers/75/Detecting-Isolation-Anomalies-in-Relational-DBMSs): Yang et al., ISSTA 2025.
- [Simple Testing Can Expose Most Critical Transaction Bugs (WriteCheck)](https://www.vldb.org/pvldb/vol18/p2547-cui.pdf): Cui et al., PVLDB 18(8), 2025.
- [Anomaly Pattern-guided Transaction Bug Testing in Relational Databases (APTrans)](https://arxiv.org/html/2511.17377v1): Liu et al., arXiv Nov 2025.
- [Augur: Predicting View Serializability Violations in Relational Data Store Applications](https://arxiv.org/pdf/2609.05288): Geng, Charlton, Blanas, Bond and Wang, OOPSLA 2026.
- [Detecting Optimization Bugs in Database Engines via Non-Optimizing Reference Engine Construction (NoREC)](https://arxiv.org/pdf/2007.08292.pdf): Rigger and Su, ESEC/FSE 2020.
- [Elle](https://arxiv.org/abs/2003.10554): Kingsbury and Alvaro, PVLDB 2020, for what key-value checkers can and can't see.

**Reference and analysis**
- [Jepsen: P3 phantom](https://jepsen.io/consistency/phenomena/p3): P3 vs A3 vs G2.
- [Jepsen: PostgreSQL 12.3](https://jepsen.io/analyses/postgresql-12.3): Jun 2020, the serializable G2-item bug and the predicate gap.
- [Jepsen: MySQL 8.0.34](https://jepsen.io/analyses/mysql-8.0.34): Dec 2023, predicate safety as future work.
- [Jepsen: ParticleDB 1.1.4](https://jepsen.io/analyses/particledb-1.1.4): Oct 2026, SQL differential testing in practice.
- [PostgreSQL: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html): predicate locks and their plan dependence.

## ***Related Notes***
---
*The overview of history checking comes first; the rest explain the models and machinery being checked.*

- [[Isolation Testing]] — The parent note: Adya's graph, Elle and the item-level checkers.
- [[Consistency Models]] — Where phantoms, repeatable read and serializable sit on the ladder.
- [[MVCC and Version Garbage Collection]] — The version order and snapshots that Emme recovers.
- [[Distributed Transactions]] — How distributed SQL engines implement the levels being tested.
- [[Distributed SQL]] — CockroachDB and TiDB, two of the most-tested systems here.
- [[Secondary Indexes]] — Index ranges are what predicate and gap locks actually lock.
- [[Change Data Capture]] — The change feeds Emme uses to recover version order.
- [[Compiler Testing and Fuzzing]] — Differential and metamorphic testing, the ideas NoREC and DT2 borrow.
- [[Formal Methods in Practice]] — Solvers and proofs, the other side of Troubadour and verified isolation.
- [[Verified Database Isolation]] — Proving rather than testing isolation; every proof so far uses key-value interfaces, not SQL.
- [[Deterministic Simulation Testing]] — Reproducible concurrency and faults, which SQL-level testers mostly lack.
