---
tags:
  - distributed-systems
  - idempotency
  - exactly-once
  - retries
  - messaging
  - api-design
  - coordination
status: complete
sources:
  - https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.txt
  - https://mail.vldb.org/cidrdb/papers/2019/cidr2019_161.pdf
  - https://microsoft.com/en-us/research/wp-content/uploads/2016/02/popl38-ramalingam.pdf
  - https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
  - https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header-09
  - https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/history/
  - https://docs.stripe.com/api/idempotent_requests
  - https://docs.stripe.com/api-v2-overview
  - https://stripe.com/gb/blog/idempotency
  - https://brandur.org/idempotency-keys
  - https://builder.aws.com/content/3Ev0BENTyBr0XxzRk5FDZzgNYos/making-retries-safe-with-idempotent-apis
  - https://docs.aws.amazon.com/powertools/python/2.35.0/utilities/idempotency/
  - https://blog.allegro.tech/2025/12/transactions-arent-enough.html
  - https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html
  - https://learn.microsoft.com/azure/service-bus-messaging/duplicate-detection
  - https://docs.nats.io/reference/jetstream/api/headers
  - https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery
  - https://cloud.google.com/blog/products/data-analytics/cloud-pub-sub-exactly-once-delivery-feature-is-now-ga
  - https://kafka.apache.org/37/configuration/producer-configs/
  - https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging
  - https://cwiki.apache.org/confluence/display/KAFKA/KIP-854+Separate+configuration+for+producer+ID+expiry
  - https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071659/KIP-939+Support+Participation+in+2PC
  - https://cwiki.apache.org/confluence/display/KAFKA/KIP-1269%3A+Configurable+number+of+batches+to+retain+in+broker
  - https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/
  - https://www.confluent.io/blog/transactions-apache-kafka/
  - https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/
  - https://brooker.co.za/blog/2014/11/15/exactly-once/
  - https://arxiv.org/pdf/2611.23353
created: 2026-12-10
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Idempotent Operations vs Idempotent Requests|Idempotent Operations vs Idempotent Requests]]
    - [[#Identity: Knowing It Is the Same Request|Identity: Knowing It Is the Same Request]]
    - [[#The End-to-End Argument for Duplicates|The End-to-End Argument for Duplicates]]
    - [[#Delivery, Processing and Effects|Delivery, Processing and Effects]]
    - [[#How Long to Remember|How Long to Remember]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Idempotency-Key Protocol|The Idempotency-Key Protocol]]
    - [[#Atomic Phases for Foreign Effects|Atomic Phases for Foreign Effects]]
    - [[#Uniqueness Constraints and Inbox Tables|Uniqueness Constraints and Inbox Tables]]
    - [[#Deduplication Inside Brokers|Deduplication Inside Brokers]]
    - [[#Exactly-Once Across Systems|Exactly-Once Across Systems]]
    - [[#Choosing the Key|Choosing the Key]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*No network can promise a message arrives exactly once, so "exactly-once" in practice means an effect that happens once even though the request may arrive many times. You get it by giving every operation a stable identity and having the place where the effect lands remember which identities it has already applied.*

- **The core equation.** Exactly-once *effects* = at-least-once *delivery* + *idempotent* application. Delivery can only be at-most-once or at-least-once ([Treat, 2015](https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/)); what people want "is actually exactly-once processing", and "the simplest [way] is idempotence" ([Brooker, 2014](https://brooker.co.za/blog/2014/11/15/exactly-once/)).
- **Identity comes first.** "You need to understand the identity of the operation to decide if you've done it before" ([Helland, CIDR 2019](https://mail.vldb.org/cidrdb/papers/2019/cidr2019_161.pdf)). The identity is an operation ID or idempotency key, chosen once per *intended* operation and reused on every retry.
- **The endpoint has to do it.** Saltzer, Reed and Clark used duplicate suppression as an example of the end-to-end argument: the application's own retries "look like different messages to the communication system, so it cannot suppress them" ([TOCS 1984](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.txt)).
- **Four tools, used together.**
    - *Idempotency keys at APIs* (Stripe, AWS `ClientToken`, the IETF `Idempotency-Key` header draft).
    - *Uniqueness constraints and inbox tables* in the database that holds the effect.
    - *Producer deduplication in brokers* (Kafka sequence numbers, SQS FIFO, Azure Service Bus, NATS `Nats-Msg-Id`), always inside a bounded window.
    - *Atomic commit of effect and progress* (Kafka transactions, transactional sinks, outbox, durable execution journals).
- **The catch.** Every deduplication memory is finite (Stripe v1 keys can be pruned after 24 hours, SQS FIFO remembers 5 minutes, a Kafka producer ID expires after a day by default), and none of the tools covers an effect in a system that does not take part.

## ***The Problem***
---
*A caller that times out cannot tell "never ran" from "ran, but the answer was lost". Retrying is the only way to make progress, and retrying is exactly what creates duplicates.*

Stripe's 2017 write-up lists the three ways a call to a remote API can fail ([Leach, Stripe, 2017](https://stripe.com/gb/blog/idempotency)):

| Failure | What happened on the server | Is a retry safe without help? |
|---|---|---|
| Connection fails before reaching the server | Nothing | Yes |
| Server fails midway "leaving the work in limbo" | Some of it | Unknown |
| Call succeeds, connection breaks before the reply | All of it | No, it repeats the effect |

From the client's side the last two look the same as the first: a timeout. *Worked example:* a checkout service sends `charge $20 to card C` and waits 10 s. The payment provider charges the card at t = 2 s, but the reply is dropped by a load balancer restart. At t = 10 s the client times out and retries. Without help, the provider sees a second, independent request and charges $20 again. Allegro describes the same trap inside one company: a transactional database "happily accepts the duplicate request" as a separate transaction, so transactions alone do not make a request exactly-once ([Chmura, Allegro, December 2025](https://blog.allegro.tech/2025/12/transactions-arent-enough.html)).

Giving up on retries does not help: then the timeouts in the second and third rows lose work. And because a lost reply and a crashed server look alike from outside ([[Failure Models]]), no protocol can tell the client which case it is in. The only fix is to make the retry *harmless*.

## ***Foundations***
---
*Five ideas carry the topic: what idempotent means for an operation versus a request, why it needs identity, why only the endpoint can enforce it, the difference between delivery and effect, and why the memory of past requests has to end somewhere.*

### Idempotent Operations vs Idempotent Requests

In mathematics a function is idempotent when applying it twice equals applying it once:

$$
f(f(x)) = f(x)
$$

*In words:* once you've done it, doing it again changes nothing. *Example:* `abs(abs(-3)) = abs(-3) = 3`; `SET balance = 50` applied twice leaves 50; `balance = balance - 20` applied twice takes 40.

For requests, HTTP uses a weaker, practical definition. A method is idempotent "if the intended effect on the server of multiple identical requests" is the same as the effect of one; RFC 9110 lists GET, HEAD, OPTIONS, PUT and DELETE as idempotent, while "methods POST and PATCH are not" ([IETF draft-09, citing RFC 9110](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header-09)). Helland's version: "Idempotence is the property that says it's OK to do work more than once" ([CIDR 2019](https://mail.vldb.org/cidrdb/papers/2019/cidr2019_161.pdf)).

Two words in those definitions matter:

- **"Intended."** Logs, metrics and cache warm-up still happen on every retry. They don't count because nobody relies on them.
- **"Identical."** A request is only a duplicate if the server can tell it is the *same* request. That is the next section.

| Operation | Naturally idempotent? | Why |
|---|---|---|
| `PUT /users/7 {name: "Ana"}` | Yes | Sets state to a value |
| `DELETE /orders/9` | Yes (effect), but the second reply may be 404 | The state ends the same |
| `POST /charges {amount: 20}` | No | Creates a new charge each time |
| `UPDATE acct SET bal = bal - 20` | No | Relative change |
| `UPDATE acct SET bal = 30 WHERE version = 4` | Yes | Conditional write; the second attempt matches no row ([[Distributed Transactions]]) |
| Send an email | No, and it cannot be undone | The effect leaves your system |

Most of the work in this note is turning rows like the third and fourth into rows like the first.

### Identity: Knowing It Is the Same Request

"You need to understand the identity of the operation to decide if you've done it before" ([Helland, CIDR 2019](https://mail.vldb.org/cidrdb/papers/2019/cidr2019_161.pdf)). A non-idempotent operation becomes idempotent once it carries a unique ID and the receiver records which IDs it has applied:

$$
\text{apply}(id, op) =
\begin{cases}
\text{stored result}(id) & \text{if } id \in \text{Seen} \\
r \leftarrow op();\ \text{Seen} \leftarrow \text{Seen} \cup \{id\};\ \text{store } r & \text{otherwise}
\end{cases}
$$

*In words:* the first time an ID shows up, do the work and remember the ID together with the answer; any later time, return the remembered answer without doing the work. *Example:* `apply("k1", charge $20)` charges the card and stores `ch_123`. The retry `apply("k1", charge $20)` finds `k1` and returns `ch_123`; the card is charged once. A *new* checkout uses `k2` and is charged separately, as it should be.

Two conditions make this correct, and both are easy to get wrong:

1. **Check, effect and record must be atomic.** If the server records `k1` and crashes before charging, the retry returns a result that never happened; if it charges and crashes before recording, the retry charges again. AWS's Builders' Library requires recording the token and making the change as one atomic operation ([AWS](https://builder.aws.com/content/3Ev0BENTyBr0XxzRk5FDZzgNYos/making-retries-safe-with-idempotent-apis); summarized in [[Reliability Patterns#Idempotency Tokens|Reliability Patterns]]).
2. **The ID must name the intent, not the attempt.** It is created once when the caller *decides* to do the operation, then reused for every retry. A fresh UUID per HTTP attempt deduplicates nothing. See [[#Choosing the Key|Choosing the Key]].

Where IDs come from is its own topic ([[Global ID Generation]]); here the only requirement is that two different intents never share one.

### The End-to-End Argument for Duplicates

Saltzer, Reed and Clark's principle is that a function "can completely and correctly be implemented only with the knowledge and help of the application standing at the endpoints of the communication system" ([TOCS 1984](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.txt)). Duplicate suppression is one of the paper's own examples:

- "even if the network suppresses duplicates, the application itself may accidentally originate duplicate requests, in its own failure/retry procedures."
- "These application level duplications look like different messages to the communication system, so it cannot suppress them; suppression must be accomplished by the application itself with knowledge of how to detect its own duplicates."

The paper's conclusion is that once the application has its own mechanism, that mechanism also handles duplicates created inside the network, so lower-level deduplication is an optimization, not the guarantee. Every broker feature in [[#Deduplication Inside Brokers|Deduplication Inside Brokers]] fits this: each removes duplicates the *broker* can see (a producer resending the same batch), never the ones the application creates when a user double-clicks or a job restarts. [[End-to-End Data Integrity]] applies the same argument to checksums.

### Delivery, Processing and Effects

Three layers are often blurred under one word:

| Layer | Best achievable | Mechanism |
|---|---|---|
| **Delivery** (did the message arrive?) | At-least-once | Retry until acked; a lost ack forces a resend ([[Message Queues]]) |
| **Processing** (was the result recorded once?) | Exactly-once *within one system* | Atomic commit of output and input progress (Kafka transactions, Flink checkpoints, durable execution journals) |
| **Effect** (did the world change once?) | Exactly-once *if the effect's owner deduplicates* | Idempotency key or uniqueness constraint at the system where the effect lands |

$$
\text{exactly-once effect} \;=\; \underbrace{\text{at-least-once delivery}}_{\text{retry}} \;+\; \underbrace{\text{idempotent apply}}_{\text{dedup by } id}
$$

*In words:* keep resending until you know it arrived, and make the receiver ignore copies it has already applied. *Example:* a consumer reads message `m-88` ("ship order 88"), ships it, and crashes before acking. The queue redelivers `m-88`. The shipping service already holds `m-88` in its processed set, so the second delivery does nothing. Two deliveries, one shipment.

[[Durable Execution]] reaches the same conclusion from the other side: its runtime records each step's *result* at most once, but the step body may *execute* twice, so external steps still need keys.

### How Long to Remember

The `Seen` set cannot grow forever. Helland's bank-check example shows the usual escape: a check "must clear in less than one year after written", so the bank only has to remember cleared checks for a year to process each one exactly once ([CIDR 2019](https://mail.vldb.org/cidrdb/papers/2019/cidr2019_161.pdf)). Every real system does the same: it bounds the time (or count) during which a retry can arrive, and forgets IDs older than that.

$$
\text{dedup is correct} \iff t_{\text{last retry}} - t_{\text{first attempt}} < W
$$

*In words:* deduplication works only if every retry arrives before the remembered ID expires after window $W$. *Example:* SQS FIFO's window is 5 minutes. A producer that sends at 12:00:00, loses the reply, and retries at 12:03:00 is deduplicated. If its retry loop backs off until 12:06:00, the second send is a new message. Retry policies ([[Reliability Patterns]]) and dedup windows have to be designed together.

## ***How We Got Here***
---
*The idea is old (1984), the vocabulary came from payments APIs and stream processors in the 2010s, and the 2020s are about standardizing the header and closing the gaps between systems.*

```mermaid
timeline
    title Idempotency and exactly-once effects
    1984 : End-to-end arguments (TOCS), duplicate suppression as an example
    2012 : Helland, "Idempotence Is Not a Medical Condition" (ACM Queue)
    2013 : Ramalingam and Vaswani, Fault Tolerance via Idempotence (POPL)
    2014-2015 : Brooker and Treat, exactly-once delivery is impossible
    2016 : SQS FIFO queues with send deduplication
    2017 : Stripe idempotency write-ups : Kafka idempotent producer and transactions (KIP-98)
    2020-2021 : Idempotency-Key header draft, adopted by IETF HTTPAPI WG (July 2021)
    2022 : Google Pub/Sub exactly-once delivery GA (regional)
    2024-2026 : Jepsen breaks Kafka transactions : KIP-890 and KIP-1228 fixes : Stripe API v2 30-day keys : draft-09
```

- **The principle (1984).** The end-to-end paper, first presented in 1981 and revised for *ACM TOCS* in November 1984, named duplicate suppression as something only the application can finish ([Saltzer, Reed, Clark](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.txt)).
- **Naming it for services (2012 to 2013).** Pat Helland's essay "Idempotence Is Not a Medical Condition" ran in ACM Queue (vol. 10, no. 4, April 2012) and was reprinted in *Communications of the ACM* in May 2012; he returned to the theme in "The I's Have It", where "it's OK to do work more than once" rests on knowing "the identity of the operation" ([CIDR 2019](https://mail.vldb.org/cidrdb/papers/2019/cidr2019_161.pdf)). Ramalingam and Vaswani made it a correctness criterion: "Ensuring correctness in such an environment requires distributed services and applications to be idempotent", and proposed "a monad that automatically ensures failfree idempotence" ([POPL 2013](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/popl38-ramalingam.pdf)).
- **The delivery debate (2014 to 2015).** As brokers began advertising exactly-once, Brooker and Treat set out the distinction this note relies on: delivery is at-most-once or at-least-once, and exactly-once is achieved "by faking it" with idempotence ([Treat](https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/); [Brooker](https://brooker.co.za/blog/2014/11/15/exactly-once/)).
- **Payments make keys mainstream (2017).** Stripe's February 2017 post described the three failure cases and the `Idempotency-Key` header with backoff and jitter ([Leach, 2017](https://stripe.com/gb/blog/idempotency)); the October 2017 follow-up showed how to build Stripe-like keys on Postgres with atomic phases and recovery points ([Leach, 2017](https://brandur.org/idempotency-keys)). The same year Kafka added producer IDs with per-partition sequence numbers and transactions ([KIP-98](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging); [Mehta and Gustafson, 2017](https://www.confluent.io/blog/transactions-apache-kafka/)); see [[Logs and Streaming#Idempotent Producer and Transactions|Idempotent Producer and Transactions]].
- **Standardizing (2020 onward).** An individual draft for an `Idempotency-Key` HTTP header appeared in November 2020 and became the HTTPAPI working group draft on July 1, 2021 ([datatracker history](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/history/)). Google Pub/Sub made exactly-once delivery generally available "within a cloud region" in December 2022 ([Google Cloud, Dec 2022](https://cloud.google.com/blog/products/data-analytics/cloud-pub-sub-exactly-once-delivery-feature-is-now-ga)).

## ***How It Works***
---
*Six building blocks: the server-side key protocol, atomic phases for effects you can't roll back, database constraints, broker deduplication windows, atomic commit across systems, and how to pick the key.*

### The Idempotency-Key Protocol

*The client sends a key it generated for this intent; the server stores the key with a fingerprint of the request and, once done, the response. Retries get the stored response; reuse with a different body is an error; a retry that races the original gets a conflict.*

The IETF draft writes this down for HTTP ([draft-09, Nov 2026](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header-09)):

- The header is a Structured Field whose value "MUST be a String". Keys are compared by value: "two keys are considered the same only if their values match exactly."
- The key "MUST be unique and MUST NOT be reused with another request with a different request payload." The server "MAY compute a fingerprint of the request payload and store it together with the idempotency key."
- The server "SHOULD define such expiration policy" for keys.
- Errors: a missing key on an endpoint that requires one gets **400**; a retry while the original "is still outstanding" gets **409 Conflict**; a reused key with a different payload gets **422**.

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> InProgress: first request, insert key + fingerprint (unique)
    InProgress --> InProgress: retry arrives, reply 409 Conflict
    InProgress --> Completed: effect committed, store status + body
    InProgress --> Absent: failed before execution began, key released
    Completed --> Completed: retry with same fingerprint, replay stored response
    Completed --> Completed: retry with different fingerprint, reply 422
    Completed --> Absent: key expires after window W
```

**Stripe API v1** is the reference implementation: it "saves the status code and body of the first request made with a given idempotency key after endpoint execution begins. Retries with the same key return the saved response, including `500` errors"; keys are up to 255 characters; keys can be removed "after they're at least 24 hours old"; and "the idempotency layer compares incoming parameters to those of the original request and errors if they're not the same." Requests that fail validation or conflict with a concurrent request are not saved and can be retried ([Stripe docs](https://docs.stripe.com/api/idempotent_requests)).

**AWS** uses the same shape under the name `ClientToken`: the SDK generates one if the caller doesn't and reuses it on retries; a retry gets a response that means the same as the first success; reusing a token with different parameters is a validation error ([Builders' Library](https://builder.aws.com/content/3Ev0BENTyBr0XxzRk5FDZzgNYos/making-retries-safe-with-idempotent-apis); diagram in [[Reliability Patterns#Idempotency Tokens|Reliability Patterns]]). **Powertools for AWS Lambda** packages it as a library: the key is a hash of the event or a chosen subset, the record is set to `INPROGRESS` to block concurrent duplicates, records expire "after an hour (3600 seconds)" by default, an in-progress record whose Lambda has timed out is treated as expired, unhandled exceptions delete the record so the retry runs again, and `payload_validation_jmespath` raises `IdempotencyValidationError` when the same key arrives with a changed amount ([Powertools docs](https://docs.aws.amazon.com/powertools/python/2.35.0/utilities/idempotency/)).

*Worked example (three requests, one key):*

| t | Request | Key state before | Server action | Reply |
|---|---|---|---|---|
| 0 ms | `POST /charges {20}` key `k1` | absent | insert `k1` (in progress), charge card | (lost) `200 ch_123` |
| 300 ms | client retry, key `k1` | in progress | none | `409`, try later |
| 2 s | client retry, key `k1` | completed | replay | `200 ch_123` |
| 3 s | bug: `POST /charges {25}` key `k1` | completed | fingerprint mismatch | `422` |

### Atomic Phases for Foreign Effects

*When the effect lives in another system (a card network, an email provider), one database transaction can't cover it. Split the request into phases between foreign calls, each committed with a recovery point, so a retry resumes rather than restarts.*

Brandur Leach's Postgres design ([2017](https://brandur.org/idempotency-keys)):

- An `idempotency_keys` table, unique on `(user_id, idempotency_key)`, with `locked_at` ("whether this idempotency key is actively being worked"), the request parameters, a `recovery_point`, and the final `response_code` and `response_body`.
- "An atomic phase is a set of local state mutations that occur in transactions between foreign state mutations." "A recovery point is a name of a check point that we get to after having successfully executed any atomic phase." A retry resumes at the last recovery point.
- The lock check runs in a serializable transaction; "If two different transactions both try to lock any one key, one of them will be aborted by Postgres", and the loser gets 409.
- A **completer** process finds "requests that look like they never finished" and pushes them through; a **reaper** deletes old keys, with "a threshold of about 72 hours" so a request that failed on Friday can still be recovered after a weekend.
- Follow-up jobs go into a `staged_jobs` table in the same transaction and are enqueued after commit, the pattern now called the transactional outbox ([[Change Data Capture#The Transactional Outbox|Change Data Capture]]).

```mermaid
flowchart LR
    S([started]) -->|"txn: create ride + audit record"| R1[ride_created]
    R1 -->|"foreign call: charge card; txn: store charge id"| R2[charge_created]
    R2 -->|"txn: stage send_ride_receipt job, store response"| F([finished])
    R1 -.->|"crash here: retry resumes at ride_created"| R1
```

*The four recovery points of Brandur's Rocket Rides example ([Leach, 2017](https://brandur.org/idempotency-keys)).*

The foreign call itself has to be idempotent too: if the charge request carries its own key (for example one derived from the ride), resuming at `ride_created` after a crash during the charge does not charge twice. Idempotency composes only if every hop carries a key.

### Uniqueness Constraints and Inbox Tables

*When the effect is a row in your own database, a unique index is the cheapest and strongest idempotency mechanism there is: the database enforces "at most once" for you, atomically with the effect.*

```sql
-- One transaction: record the operation ID and make the change.
BEGIN;
INSERT INTO processed_ops (op_id) VALUES ('m-88');   -- unique key
UPDATE orders SET status = 'shipped' WHERE id = 88;
COMMIT;
-- A redelivery of m-88 violates the unique key, the transaction aborts,
-- and the consumer acks the message without shipping again.
```

Variants: `INSERT ... ON CONFLICT DO NOTHING` (upsert) when the operation *creates* the row, keyed by the operation ID; a conditional write on a version column when it *changes* one. Allegro's fix for duplicate checkouts is this pattern: record each checkout's ID and reject duplicates with a uniqueness constraint ([Chmura, 2025](https://blog.allegro.tech/2025/12/transactions-arent-enough.html)). [[Message Queues#Exactly-Once Processing on Top|Message Queues]] calls the separate table an *inbox*; it works only when the effect is in the same database as the table.

### Deduplication Inside Brokers

*Brokers deduplicate sends from producers, so a producer retry doesn't put two copies in the log. Each does it inside a window, and none can stop a consumer from processing a redelivered message twice.*

| System | Identity | Window | Scope and caveats |
|---|---|---|---|
| **Kafka idempotent producer** | Producer ID + per-partition sequence number | Last 5 batches per producer and partition; producer ID expires after `producer.id.expiration.ms`, default 1 day | On by default; requires `max.in.flight.requests.per.connection` ≤ 5, retries > 0 and `acks=all` ([producer configs](https://kafka.apache.org/37/configuration/producer-configs/)). "When a idempotent producer's ID expires, it silently loses its idempotency guarantees" ([KIP-854](https://cwiki.apache.org/confluence/display/KAFKA/KIP-854+Separate+configuration+for+producer+ID+expiry)) |
| **SQS FIFO** | `MessageDeduplicationId`, or SHA-256 of the body | 5 minutes | Protects sends only ([AWS docs](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html)) |
| **Azure Service Bus** | Application-set `MessageId` (plus partition key when partitioned) | Default 10 minutes, 20 seconds to 7 days | A duplicate send "succeeds" but is "instantly ignored and dropped"; larger windows cost throughput; not in the Basic tier ([Microsoft docs](https://learn.microsoft.com/azure/service-bus-messaging/duplicate-detection)) |
| **NATS JetStream** | `Nats-Msg-Id` header | Stream's deduplication window | Duplicates "within the deduplication window will be rejected"; `Nats-Expected-Last-Sequence` and friends add optimistic concurrency ([NATS docs](https://docs.nats.io/reference/jetstream/api/headers)) |
| **Google Pub/Sub exactly-once delivery** | Message ID + ack ID | While the message is outstanding and after a successful ack | Subscriber side: "No redelivery occurs after the message is successfully acknowledged", only in the same region, pull subscriptions only, "significantly higher publish-to-subscribe latency"; publisher retries still create duplicates with different message IDs ([Pub/Sub docs](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery)) |

The Kafka sequence check is the [[#Identity: Knowing It Is the Same Request|apply-by-identity rule]] with a window of 5 batches; the worked example is in [[Logs and Streaming#Idempotent Producer and Transactions|Logs and Streaming]]. Azure's guidance makes the end-to-end point directly: tie the `MessageId` "to a business process context from which it can be predictably reconstructed when a failure occurs", for example `12345.2017/payment` for purchase order 12345 ([Microsoft docs](https://learn.microsoft.com/azure/service-bus-messaging/duplicate-detection)). A GUID generated at send time protects only against the SDK's own retries.

### Exactly-Once Across Systems

*To make "consume, compute, produce" exactly-once, the output and the record of input progress must commit together. Each technique below is a way of putting both in one atomic commit.*

| Technique | What commits together | Where described |
|---|---|---|
| Kafka transactions | Output records + consumer offsets, via a transaction coordinator running two-phase commit | [[Logs and Streaming#Idempotent Producer and Transactions\|Logs and Streaming]] |
| Transactional or idempotent sinks | Sink writes + the checkpoint (Flink pre-commits per checkpoint) | [[Stream Processing#End-to-End Exactly-Once\|Stream Processing]] |
| Transactional outbox | Business row + event row in one local transaction; a relay publishes at least once | [[Change Data Capture#The Transactional Outbox\|Change Data Capture]] |
| Durable execution in the same database | Step's writes + journal entry in one Postgres transaction | [[Durable Execution#Exactly-Once Is About Results, Not Effects\|Durable Execution]] |
| Event-sourced state | The event append itself is the effect; projections dedup by event position | [[Event Sourcing and CQRS]] |
| Kafka + an external database (KIP-939) | Kafka transaction prepared, its identity stored atomically with the DB update, then committed or aborted on recovery | [KIP-939](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071659/KIP-939+Support+Participation+in+2PC) |

KIP-939 targets the dual write the outbox avoids. Plain dual writes leave "a high likelihood that the log and the database will diverge" after a failure; the KIP lets Kafka act as a two-phase-commit participant with `prepareTransaction()`, `completeTransaction(PreparedTxnState)`, `initTransactions(keepPreparedTxn)` and a `transaction.two.phase.commit.enable` setting, under which prepared transactions are not subject to the usual timeout ([KIP-939](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071659/KIP-939+Support+Participation+in+2PC)). That is [[Distributed Transactions|2PC]] with the database as coordinator, and it inherits 2PC's blocking: a prepared Kafka transaction holds back `read_committed` readers until the database decides.

Anything outside the atomic commit (an email, a call to a payment API) still needs a key that the outside system honors. Every row of the table above ends at that boundary.

### Choosing the Key

*The key decides what counts as "the same". Too narrow and retries aren't recognized; too broad and distinct operations are wrongly merged.*

| Key derived from | Retries recognized? | Distinct operations kept apart? | Use |
|---|---|---|---|
| New UUID per HTTP attempt | No | Yes | Never; it defeats the purpose |
| New UUID per user intent, saved before the first attempt | Yes, within the process that saved it | Yes | Stripe's suggestion: "V4 UUIDs, or another random string with enough entropy" ([Stripe](https://docs.stripe.com/api/idempotent_requests)) |
| Business identity (order 12345 + "payment") | Yes, even after a crash that lost local state | Yes, if the business ID is unique per intent | Azure's recommendation; inbox tables |
| Upstream identity (message ID, workflow ID + step) | Yes | Yes | Consumers and [[Durable Execution]] steps |
| Hash of the payload | Yes | No: two genuine $20 charges collide | Only when identical payloads must mean the same operation (Powertools' default, SQS content-based dedup) |

Stripe also warns to "Avoid using sensitive data (for example, email addresses or personal identifiers) as idempotency keys" ([Stripe](https://docs.stripe.com/api/idempotent_requests)), and both Stripe v2 and Brandur's design scope keys to an account or user, so one tenant's key cannot replay another's response.

## ***Where It Is Now***
---
*As of December 2026: the HTTP header is still an Internet-Draft, payments APIs are moving from "replay the stored answer" to "finish the work", Kafka keeps hardening its transaction protocol, and AI agents have reopened the question of what a retry may repeat.*

- **IETF `Idempotency-Key` header.** Revision -09 was posted on November 21, 2026; it is a working group document on the Standards Track with no IESG review yet ([datatracker](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)). Its implementation list names Stripe, Adyen, Dwolla, Interledger, WorldPay, Yandex, http4s, Finastra and Datatrans, with PayPal, Square, Twilio and others using the same idea under other mechanisms ([draft-09](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header-09)).
- **Stripe API v2 keys last 30 days and finish partial work.** A v2 request is a replay if it has the same key, the same API, the same account or sandbox, and comes "within 30 days". If the first request succeeded the API "skips making new changes and returns an updated response"; if it "failed (or partially failed), the API re-executes the failed requests"; if no replay can succeed it returns an error saying why. All v2 `POST` and `DELETE` requests take keys, and Stripe generates one if none is sent. v1 keeps the 24-hour, replay-the-stored-response model ([API v2 overview](https://docs.stripe.com/api-v2-overview)). This is a real shift: v1 replays a stored `500`; v2 treats the key as the identity of an operation to drive to completion, which is the [[Durable Execution]] model exposed through an API.
- **Kafka.** Kafka 4.2 (February 2026) added KIP-1228, "stricter epoch validation for Transaction Version 2 markers and strengthening exactly-once semantics guarantees" ([4.2 announcement](https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/)), following the KIP-890 work after Jepsen's 2024 findings ([[Logs and Streaming#Idempotent Producer and Transactions|Logs and Streaming]]). KIP-939 (2PC participation) is marked Accepted and depends on KIP-890's transaction version 3; its page names no release ([KIP-939](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071659/KIP-939+Support+Participation+in+2PC)). KIP-1269, under discussion, would let brokers retain more than 5 batches per producer, because "the Kafka broker hardcodes the number of distinct batch sequence numbers it retains in memory for deduplication" and that caps in-flight requests on high-latency links ([KIP-1269](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1269%3A+Configurable+number+of+batches+to+retain+in+broker)).
- **AI agents.** Agents that call tools retry after crashes like any client, but a tool call can send email or move money. A November 2026 single-author preprint (not peer reviewed) injected crashes into an agent runtime: with stable action identities and target-side idempotency it saw 0 of 200 repeated effects versus 117 of 200 for simpler baselines, but found that "Duplicate suppression did not make outcomes knowable" and urged readers "Do not mistake idempotency for recovery" ([Xu, arXiv 2611.23353](https://arxiv.org/pdf/2611.23353)). The point stands independent of the numbers: a key stops the second effect but doesn't tell the caller whether the first one happened.

## ***Trade-offs & Open Problems***
---
*Idempotency moves the problem rather than removing it: the dedup store becomes state to keep correct, bounded and fast, and every system the effect crosses has to cooperate.*

- **Window length vs cost.** Longer windows catch slower retries but store more keys and slow every write; Azure says window size "directly impact[s]" throughput and to keep it "as small as possible" for high-throughput entities ([Microsoft](https://learn.microsoft.com/azure/service-bus-messaging/duplicate-detection)). Kafka's 5-batch limit is the same trade-off in memory ([KIP-1269](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1269%3A+Configurable+number+of+batches+to+retain+in+broker)). Windows range from 5 minutes (SQS FIFO) to 30 days (Stripe v2).
- **Silent expiry.** When the window ends, deduplication stops without an error: Stripe v1 "generate[s] a new request if a key is reused after the original is pruned" ([Stripe](https://docs.stripe.com/api/idempotent_requests)); an expired Kafka producer ID "silently loses its idempotency guarantees" ([KIP-854](https://cwiki.apache.org/confluence/display/KAFKA/KIP-854+Separate+configuration+for+producer+ID+expiry)). Retry policies and queue redelivery limits need an upper bound shorter than the window.
- **Replay vs completion.** Replaying a stored error (Stripe v1) is simple and honest but leaves partial work to the caller; completing it (Stripe v2, Brandur's completer) needs the server to track recovery points for every multi-step operation.
- **Idempotent is not recovered.** A key prevents a second charge; it doesn't tell a crashed client whether the first charge happened. Recovery needs a way to *query* by key (or a replayed response), not only to reject duplicates.
- **Keys don't propagate.** A request may cross an API gateway, a queue, a workflow engine and a payment provider; each has its own key format and window, and there is no standard for carrying one operation identity end to end. The IETF draft covers one HTTP hop.
- **The dedup store is state.** It needs the same durability and replication as the data it protects; a dedup table that loses writes on failover reintroduces duplicates.
- **Ordering interacts with dedup.** Kafka's idempotence requires at most 5 in-flight requests per connection, and within that limit order is preserved ([producer configs](https://kafka.apache.org/37/configuration/producer-configs/)); a batch whose sequence skips ahead is an out-of-sequence error rather than an accepted gap ([[Logs and Streaming#Idempotent Producer and Transactions|Logs and Streaming]]). Raising the limit means raising the broker's dedup memory (KIP-1269).
- **Irreversible effects outside any protocol.** Email, SMS and physical shipments generally can't be deduplicated by the receiver. The options are an outbox with a send-once record, a provider that accepts keys, or accepting an occasional duplicate.

## ***Resources***
---
*The principle (Saltzer, Helland), the HTTP and payments references (IETF draft, Stripe, AWS), and the broker docs that state each system's window.*

**Foundations**
- [Helland, "Idempotence Is Not a Medical Condition" (ACM Queue, April 2012; CACM, May 2012)](https://cacm.acm.org/magazines/2012/5/148570-idempotence-is-not-a-medical-condition/fulltext): the case that every receiver of at-least-once messages must be idempotent (not fetched for this note).
- [Saltzer, Reed, Clark, "End-to-End Arguments in System Design" (TOCS 1984)](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.txt): duplicate message suppression as an end-to-end function.
- [Helland, "The I's Have It" (CIDR 2019)](https://mail.vldb.org/cidrdb/papers/2019/cidr2019_161.pdf): identity, immutability, idempotence and interchangeability; the bank-check window.
- [Ramalingam and Vaswani, "Fault Tolerance via Idempotence" (POPL 2013)](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/popl38-ramalingam.pdf): idempotence as a correctness criterion and a monad that enforces it.
- [Treat, "You Cannot Have Exactly-Once Delivery" (2015)](https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/) and [Brooker, "Exactly-Once Delivery May Not Be What You Want" (2014)](https://brooker.co.za/blog/2014/11/15/exactly-once/).

**APIs**
- [IETF draft-ietf-httpapi-idempotency-key-header-09 (Nov 2026)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header-09) and its [history](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/history/).
- [Stripe, Idempotent requests](https://docs.stripe.com/api/idempotent_requests) and [API v2 overview: Idempotency](https://docs.stripe.com/api-v2-overview).
- [Leach, "Designing robust and predictable APIs with idempotency" (Stripe, Feb 2017)](https://stripe.com/gb/blog/idempotency).
- [Leach, "Implementing Stripe-like Idempotency Keys in Postgres" (Oct 2017)](https://brandur.org/idempotency-keys): atomic phases, recovery points, completer, reaper, staged jobs.
- [AWS Builders' Library, "Making retries safe with idempotent APIs"](https://builder.aws.com/content/3Ev0BENTyBr0XxzRk5FDZzgNYos/making-retries-safe-with-idempotent-apis).
- [Powertools for AWS Lambda (Python), Idempotency utility](https://docs.aws.amazon.com/powertools/python/2.35.0/utilities/idempotency/).
- [Chmura, "Transactions Aren't Enough" (Allegro, Dec 2025)](https://blog.allegro.tech/2025/12/transactions-arent-enough.html).

**Brokers and streams**
- [Kafka KIP-98](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging), [KIP-854](https://cwiki.apache.org/confluence/display/KAFKA/KIP-854+Separate+configuration+for+producer+ID+expiry), [KIP-939](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071659/KIP-939+Support+Participation+in+2PC), [KIP-1269](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1269%3A+Configurable+number+of+batches+to+retain+in+broker), [producer configs](https://kafka.apache.org/37/configuration/producer-configs/), [Kafka 4.2 announcement](https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/).
- [SQS FIFO exactly-once processing](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html), [Azure Service Bus duplicate detection](https://learn.microsoft.com/azure/service-bus-messaging/duplicate-detection), [NATS JetStream headers](https://docs.nats.io/reference/jetstream/api/headers), [Pub/Sub exactly-once delivery](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery) and its [GA post (Dec 2022)](https://cloud.google.com/blog/products/data-analytics/cloud-pub-sub-exactly-once-delivery-feature-is-now-ga).

**Frontier**
- [Xu, "Idempotency Is Not Recovery" (arXiv 2611.23353, Nov 2026, preprint)](https://arxiv.org/pdf/2611.23353): fault injection on agent tool actions.

## ***Related Notes***
---
*Idempotency is the glue between at-least-once machinery and once-only outcomes; these notes cover the machinery on each side.*

- [[Message Queues]] — At-least-once delivery, visibility timeouts and inbox tables at the consumer.
- [[Logs and Streaming]] — Kafka's idempotent producer and transactions in detail.
- [[Stream Processing]] — End-to-end exactly-once with checkpoints and transactional sinks.
- [[Durable Execution]] — Exactly-once results, at-least-once step execution, and step keys.
- [[Change Data Capture]] — The transactional outbox for "publish if and only if commit".
- [[Event Sourcing and CQRS]] — Events as identified, append-only effects.
- [[Reliability Patterns]] — Retries, backoff, jitter and AWS idempotency tokens.
- [[Distributed Transactions]] — Two-phase commit and conditional writes behind atomic commit of effect and progress.
- [[End-to-End Data Integrity]] — The same end-to-end argument applied to checksums.
- [[Global ID Generation]] — Where unique operation IDs come from.
- [[Failure Models]] — Why a lost reply and a crashed server look the same.
- [[Leases and Fencing]] — Epochs that fence zombie producers and workers.
- [[Intent-Based Interop and Solvers]] — Fill and deposit replay prevention in cross-chain intent contracts.
