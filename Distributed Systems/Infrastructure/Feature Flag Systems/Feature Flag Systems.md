---
tags:
  - distributed-systems
  - feature-flags
  - configuration
  - deployment
  - experimentation
  - infrastructure
status: complete
sources:
  - https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf
  - https://www.martinfowler.com/articles/feature-toggles.html
  - https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks
  - https://launchdarkly.com/docs/tutorials/ld-arch-deep-dive
  - https://launchdarkly.com/blog/launchdarklys-evolution-from-polling-to-streaming/
  - https://launchdarkly.com/blog/what-happened-what-we-learned-and-how-were-improving/
  - https://spacecamp.launchdarkly.com/lesson-3/how-percentage-rollouts-work
  - https://docs.getunleash.io/concepts/stickiness
  - https://developers.cloudflare.com/flagship/targeting/percentage-rollouts/
  - https://openfeature.dev/docs/reference/other-technologies/ofrep/
  - https://openfeature.dev/docs/reference/other-technologies/ofrep/openapi
  - https://openfeature.dev/blog/openfeature-mid-2026-update
  - https://posthog.com/handbook/company/post-mortems/2025-09-29-flags-is-down.md
  - https://www.uber.com/blog/piranha/
  - https://2020.icse-conferences.org/details/icse-2020-Software-Engineering-in-Practice/16/Piranha-Reducing-Feature-Flag-Debt-at-Uber
  - https://www.sec.gov/news/press-release/2013-222
  - https://research.google/pubs/overlapping-experiment-infrastructure-more-better-faster-experimentation/
  - https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW
  - https://www.cncf.io/blog/2023/12/19/openfeature-becomes-a-cncf-incubating-project/
created: 2026-12-10
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Flag Is a Function, Not a Boolean|A Flag Is a Function, Not a Boolean]]
    - [[#Where the Function Runs|Where the Function Runs]]
    - [[#Sticky Bucketing|Sticky Bucketing]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Authoring and Validating a Flag Change|Authoring and Validating a Flag Change]]
    - [[#Compiling Rules for the Hot Path|Compiling Rules for the Hot Path]]
    - [[#Delivering Changes to Every Process|Delivering Changes to Every Process]]
    - [[#Bucketing Users Consistently|Bucketing Users Consistently]]
    - [[#Failing Static When the Flag Service Is Down|Failing Static When the Flag Service Is Down]]
    - [[#Paying Down Flag Debt|Paying Down Flag Debt]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A feature flag system is a global configuration service whose values are read on almost every request. Building one well means evaluating rules locally in microseconds, pushing changes to every process in seconds to minutes, bucketing users the same way everywhere, and serving the last known values when the service itself fails.*

- **What it is:** a store of named rules ("on for 10% of users in the EU on app version ≥ 5") plus SDKs that evaluate those rules inside each service. Meta's Gatekeeper ran "billions of checks per second" in 2015 ([Tang et al.](https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf)); Databricks' SAFE peaks at "over 300 million evaluations per second" with a p95 of about 10 μs ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)).
- **The core design choice:** evaluate **locally** (ship rules to the process, evaluate in memory) on servers, and evaluate **remotely** (ship only results) to phones and browsers, which you don't control and shouldn't send your targeting rules to ([LaunchDarkly](https://launchdarkly.com/blog/launchdarklys-evolution-from-polling-to-streaming/)).
- **The core invariant:** the same user gets the same answer for the same flag on every server, and a ramp from 10% to 25% only adds users. That comes from hashing the user ID with a per-flag salt into a fixed bucket.
- **The core failure rule:** fail static. If delivery breaks, keep serving the last snapshot; if a rule won't parse, fall back to the default written in code.
- **Where it is now (Dec 2026):** OpenFeature, the CNCF vendor-neutral flag API, shipped spec v0.9.0 in August 2026, and its remote protocol (OFREP) added server-sent events for push updates; Datadog, Vercel, Cloudflare, Google Cloud, Mixpanel and Octopus launched flag services on it ([OpenFeature](https://openfeature.dev/blog/openfeature-mid-2026-update)). The October 2025 us-east-1 outage showed that flag delivery itself needs multi-region failover ([LaunchDarkly](https://launchdarkly.com/blog/what-happened-what-we-learned-and-how-were-improving/)).

## ***The Problem***
---
*Teams want to separate deploying code from releasing it, and to change behavior in production without a deploy. That turns every conditional in the code into a remote control, which raises three hard questions: how fast does a change reach every process, how do all processes agree, and what happens when the remote goes silent.*

- **Volume and latency.** A flag check sits inside request handling, often many times per request. At Meta, Gatekeeper "consumes a significant percentage of the total CPU of the frontend clusters" ([Tang et al.](https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf)). A network call per check is out of the question.
- **Change rate.** Databricks runs about 25,000 active flags and about 4,000 flag flips per week ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)). Each flip is a production change; see [[Change Risk and Deployment Analytics]].
- **Blast radius.** A flag store is read by every service, so it is global config. A bad value or a dead store can hit everything at once; [[Safe Configuration Rollout]] covers the incidents where flags and kill switches skipped the stages.
- **Unused code paths.** Knight Capital's August 1, 2012 loss started when new code was deployed to a router still holding a defective function that "was not meant to be used"; it sent "more than 4 million orders" while trying to fill 212 customer orders in 45 minutes and lost "more than $460 million" ([SEC](https://www.sec.gov/news/press-release/2013-222)). Dead code behind a flag is not harmless.

## ***Foundations***
---
*Three ideas carry the rest: a flag is a rule evaluated against a context, the rule can run in your process or on the vendor's server, and percentage rollouts must be deterministic per user.*

### A Flag Is a Function, Not a Boolean

A flag is a function from an **evaluation context** (user ID, country, app version, server region, tenant) to a **variant** (on/off, a string, a JSON blob). Pete Hodgson's taxonomy ([martinfowler.com](https://www.martinfowler.com/articles/feature-toggles.html)) sorts flags by how long they live and how dynamic they are:

| Flag type | Lifetime | Who changes it | Typical rule |
|---|---|---|---|
| Release | Days to weeks | The team shipping the feature | Off, then a % ramp, then 100%, then delete |
| Experiment | Weeks | Product and data teams | Split users into arms for an A/B test |
| Ops (kill switch) | Months to forever | On-call | On, flipped off in an incident |
| Permission | Long | Sales, support | On for paying or beta tenants |

Meta's Gatekeeper shows what a rule looks like at scale: a project is "a series of if-then-else statements", each condition is an AND of **restraints** (is employee, country, device, new user), every restraint can be negated, and once a branch matches it passes the user with a configured probability ([Tang et al.](https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf)). With negation that is as expressive as disjunctive normal form. "Hundreds of restraints" composed "tens of thousands of Gatekeeper projects" (ibid.).

### Where the Function Runs

| Mode | What the SDK receives | Evaluation cost | Good for | Risk |
|---|---|---|---|---|
| Local (server-side) | All rules for an environment | Microseconds, in memory | Backends, high QPS | Rules must reach every process; stale until updated |
| Remote, per call | One result per call | A network round trip | Rarely used for hot paths | Latency and an availability dependency |
| Remote, per context (client-side) | All results for one user or session | Local after one fetch | Browsers, mobile | Results must be refetched when the context changes |
| Edge | Rules at a CDN or Worker node | Local to the edge | Edge routing, static sites | Another delivery tier to keep in sync |

LaunchDarkly's client SDKs moved to streams of **already-evaluated** flags per user so that "targeting rules" don't go to devices outside the customer's control ([LaunchDarkly](https://launchdarkly.com/blog/launchdarklys-evolution-from-polling-to-streaming/)). OpenFeature's OFREP names the same split: a **dynamic-context** paradigm where each evaluation sends its own context, and a **static-context** paradigm where one call evaluates every flag for a user and later checks run against that cache ([OpenFeature](https://openfeature.dev/docs/reference/other-technologies/ofrep/)).

### Sticky Bucketing

A "10% rollout" must not mean "a coin flip per request", or a user would see the feature flicker. Systems hash a stable attribute into a bucket:

$$
\text{bucket}(u, f) = H(\text{salt}_f \,\Vert\, \text{key}_f \,\Vert\, \text{id}_u) \bmod N, \qquad \text{on}(u) \iff \text{bucket}(u,f) < p \cdot N
$$

*Plain English:* hash the flag's own salt and key together with the user's ID, map it to one of $N$ buckets, and turn the feature on if the bucket is below the rollout percentage $p$. Because the hash depends only on the flag and the user, every server computes the same answer with no coordination. Because the threshold only grows, raising $p$ adds users and never removes them. Because the salt is per flag, the 10% who get flag A are not the same 10% who get flag B.

Products differ in details: Unleash hashes the context field with the strategy's `groupId` using MurmurHash into 0 to 100 ([Unleash](https://docs.getunleash.io/concepts/stickiness)); LaunchDarkly hashes the context key, the flag key and "a hidden salt attribute stored in the feature flag" ([LaunchDarkly](https://spacecamp.launchdarkly.com/lesson-3/how-percentage-rollouts-work)); Cloudflare Flagship keeps buckets "independent across accounts and flags" ([Cloudflare](https://developers.cloudflare.com/flagship/targeting/percentage-rollouts/)). All three fall back to a random bucket when the attribute is missing, so anonymous traffic is not sticky.

## ***How We Got Here***
---
*Flags began as if-statements reading a config file, became company-wide platforms at Google and Facebook in the late 2000s, became a SaaS category in the 2010s, and are now converging on one open API.*

```mermaid
timeline
    title Feature flag systems
    2010 : Google overlapping experiment infrastructure (KDD)
    2012 : Knight Capital loses more than 460 million dollars to a dormant code path
    2015 : Facebook Gatekeeper and Configerator (SOSP) - restraints, billions of checks per second
    2016 : Hodgson's feature toggle taxonomy
    2017-2020 : LaunchDarkly moves from polling to streaming : Uber Piranha deletes stale flags
    2023 : OpenFeature becomes CNCF incubating
    2025 : PostHog and LaunchDarkly flag delivery outages
    2026 : Databricks SAFE post (Jan) : OpenFeature spec v0.9.0 and OFREP push (Aug)
```

- **2010, flags for experiments.** Google described its overlapping experiment infrastructure, which let many experiments run on the same traffic at once ([Agarwal, Tang et al., KDD 2010](https://research.google/pubs/overlapping-experiment-infrastructure-more-better-faster-experimentation/)). Experiment assignment and feature gating have shared machinery ever since.
- **2015, flags as config.** Facebook's SOSP paper put Gatekeeper's rules in Configerator as JSON and delivered them through Zeus, its ZooKeeper-based distribution tree ([Tang et al.](https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf)). The flag system became a client of the general config system; see [[Coordination Services]].
- **2016 to 2020, flags as a product.** Hodgson's article gave the field its vocabulary ([martinfowler.com](https://www.martinfowler.com/articles/feature-toggles.html)). LaunchDarkly started with polling, moved to "ping" streams that told clients to refetch (which caused thundering-herd refetches from a million clients), then to personalized streams of evaluated flags, and added a relay proxy to fold many SDK connections into one ([LaunchDarkly](https://launchdarkly.com/blog/launchdarklys-evolution-from-polling-to-streaming/)). It reported "over 3 trillion" flag evaluations a day in 2020 (ibid.).
- **2017 to 2020, flag debt gets tools.** Uber's Piranha generated deletion diffs for stale flags ([ICSE-SEIP 2020](https://2020.icse-conferences.org/details/icse-2020-Software-Engineering-in-Practice/16/Piranha-Reducing-Feature-Flag-Debt-at-Uber)).
- **2023 to 2026, a standard.** OpenFeature, which defines one SDK API with pluggable providers, became a CNCF incubating project in December 2023 ([CNCF](https://www.cncf.io/blog/2023/12/19/openfeature-becomes-a-cncf-incubating-project/)), and in 2026 vendors began building flag services on it ([OpenFeature](https://openfeature.dev/blog/openfeature-mid-2026-update)).

## ***How It Works***
---
*A flag change travels the same path as any config change: author, validate, compile, distribute, apply atomically. What is special is that the reader runs on the hot path, so evaluation must be cheap and must never block or throw.*

```mermaid
flowchart LR
    UI[Flag UI or API] --> PR[Change as code review]
    PR --> V[Validators]
    V --> B[Flag backend compiles bundle]
    B --> G[Global distribution]
    G --> R1[Region A cache]
    G --> R2[Region B cache]
    R1 --> S1[Service SDK snapshot]
    R1 --> RP[Relay proxy]
    RP --> S2[Many SDKs]
    R2 --> S3[Service SDK snapshot]
    B -.-> CS[Cold-start bundle in artifact store]
    CS -.-> S3
```

### Authoring and Validating a Flag Change

- **Change as code.** At Databricks, the source of truth for SAFE is a Jsonnet file in the monorepo; edits made in the UI become pull requests that need another reviewer and pass "dozens of pre-merge validators" ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)). Facebook did the same with Configerator ([Tang et al.](https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf)).
- **Rollout templates.** Databricks has engineers pick a gradual rollout template when they register a flag, so the safe ramp is the easy path ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)). The ramp itself is a staged change, as in [[Safe Configuration Rollout]].
- **Defaults in code.** Every evaluation call carries a fallback value written next to the call site. Google's June 2025 Service Control outage came from a new code path that was not "feature flag protected"; its remediation is flags "disabled by default" for critical binaries ([Google](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW)).

### Compiling Rules for the Hot Path

- **Precompile.** SAFE turns the Jsonnet DSL into protobuf, then into a boolean expression tree, then into a compact in-memory form ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)).
- **Partially evaluate at load.** Static dimensions such as cloud, region and environment are resolved when the bundle loads, so many flags are already constant before any request arrives; only runtime dimensions like workspace or account ID are evaluated per request (ibid.).
- **Order by cost.** Gatekeeper's runtime orders restraint checks using measured cost and the chance each returns true, "similar to cost-based SQL optimization" ([Tang et al.](https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf)). Some restraints call a key-value store (Laser), so ordering cheap, selective checks first matters.

### Delivering Changes to Every Process

| System | Path | Stated latency |
|---|---|---|
| Facebook Gatekeeper (2015) | Commit → git tailer → Zeus leader → observers → per-host proxy | About 14.5 s end to end; Zeus reaches hundreds of thousands of servers in about 4.5 s ([Tang et al.](https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf)) |
| Databricks SAFE (2026) | Merge → CI → SAFE backend → Zippy Global → Zippy Regional → SDK push and pull | 3 to 5 minutes after merge (the post's intro says 2 to 5) ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)) |
| LaunchDarkly | Flag Delivery Network: core, a CDN with over 100 points of presence, multi-region streaming | "Milliseconds", no figure given ([LaunchDarkly](https://launchdarkly.com/docs/tutorials/ld-arch-deep-dive)) |
| OFREP providers | Bulk fetch with ETag; a server-sent events stream tells the client when to refetch | Set by the vendor ([OFREP API](https://openfeature.dev/docs/reference/other-technologies/ofrep/openapi)) |

*Worked example (Databricks' stated steps, ibid.):* an engineer merges a flag ramp at 10:00:00. Post-merge CI sends it to the SAFE backend by about 10:01. The backend bundles configs about once a minute, so the bundle reaches Zippy Global by about 10:02 at worst. Zippy Global pushes to Zippy Regional in about 30 s, about 10:02:30. SDKs pick it up by push or pull and swap snapshots atomically, so the new rule is live everywhere between about 10:03 and 10:05. An incident kill switch that has to be faster than that uses the out-of-band path straight to the backend or to regional instances.

Three delivery details matter at scale:

- **Push to notify, pull to fetch.** OFREP's bulk endpoint, `POST /ofrep/v1/evaluate/flags`, returns an ETag; a client that sends `If-None-Match` with an unchanged flag set gets a `304` and no body. The response can advertise an SSE stream whose events carry `flagConfigEtag` and `flagConfigLastModified`, which the client passes back on refetch ([OFREP API](https://openfeature.dev/docs/reference/other-technologies/ofrep/openapi)).
- **Avoid synchronized refetches.** LaunchDarkly's ping streams made every client refetch at the same moment; jitter helped but slowed updates, which is why it moved to sending the data in the stream ([LaunchDarkly](https://launchdarkly.com/blog/launchdarklys-evolution-from-polling-to-streaming/)). See [[Hot Keys and Cache Stampedes]].
- **Fan in connections.** A relay proxy keeps one upstream connection for many SDKs inside a network, which also gives a local cache (ibid.); Zeus's observer and proxy tiers play the same role at Facebook.

### Bucketing Users Consistently

*Worked example (illustrative hash values):* a flag `new-checkout` with salt `a91f` uses $N = 10{,}000$ buckets. Three users hash to buckets 0412, 1873 and 6650.

| Rollout | Threshold | User A (0412) | User B (1873) | User C (6650) |
|---|---|---|---|---|
| 5% | < 500 | on | off | off |
| 20% | < 2,000 | on | on | off |
| 70% | < 7,000 | on | on | on |
| Rolled back to 20% | < 2,000 | on | on | off |

Every server agrees with no shared state, A never flickers, and a rollback removes exactly the users the last ramp added. Two things break it. Changing the salt or the bucketing attribute reshuffles everyone. And splitting into variants, for example moving from 50/50 to 5/95, moves users between variants, as LaunchDarkly's own example shows ([LaunchDarkly](https://spacecamp.launchdarkly.com/lesson-3/how-percentage-rollouts-work)). A cross-language bug in the hash breaks it silently: consistent hashing in flagd's fractional evaluation is an open issue across eleven repositories as of August 2026 ([OpenFeature](https://openfeature.dev/blog/openfeature-mid-2026-update)). The same hashing idea underlies [[Partitioning]].

### Failing Static When the Flag Service Is Down

| Layer | What happens on failure | Example |
|---|---|---|
| Delivery | Keep serving the last snapshot | SAFE "fail static" ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)); LaunchDarkly in-memory cache ([LaunchDarkly](https://launchdarkly.com/docs/tutorials/ld-arch-deep-dive)) |
| Cold start | Start from a published bundle, possibly hours stale | SAFE bundles in an artifact registry |
| One bad flag | Only that flag falls back to its code default; alert on-call | SAFE SDK never throws |
| Control plane | Emergency paths that skip CI or the global tier | SAFE out-of-band and regional pushes |
| Remote evaluation | Return the code default on timeout or error | OFREP status codes and per-flag `errorCode` |

Two 2025 incidents show why:

- **PostHog, Sep 29, 2025.** A deploy cut a database connection timeout from 1 s to 300 ms while the writer was loaded; retries without backoff or circuit breakers overloaded it; about 78% of US flag requests failed with 504s for 1 h 48 min, including read-only flags that never needed the writer. The fix separated read and write pools and moved timeouts into runtime config ([PostHog](https://posthog.com/handbook/company/post-mortems/2025-09-29-flags-is-down.md)).
- **LaunchDarkly, Oct 20, 2025.** The AWS us-east-1 outage degraded its services, then a routing change onto a cold-cache legacy path caused SDK retry storms; US client-side streaming stayed down until about midnight PT, and server-side SDK connection errors reached "~99% globally". Polling SDKs kept typical error rates. Remediations: streaming SDKs that fail over to polling, disaster-recovery tooling out of us-east-1, and a flag delivery network decoupled from the management app ([LaunchDarkly](https://launchdarkly.com/blog/what-happened-what-we-learned-and-how-were-improving/)).

The general lessons are in [[Reliability Patterns]] (backoff, circuit breakers) and [[Zonal Isolation and Cell-Based Architecture]] (don't let one region's control plane take out the rest).

### Paying Down Flag Debt

Each live flag doubles the states the code can be in, which Hodgson calls "inventory which comes with a carrying cost" ([martinfowler.com](https://www.martinfowler.com/articles/feature-toggles.html)). Uber's **Piranha** treats a flag as stale when it is fully rolled out to treatment or control, using "unmodified ... for more than a specific period" (8 weeks in the example) as the trigger; it rewrites the syntax tree and sends the flag's author a deletion diff ([Uber](https://www.uber.com/blog/piranha/)). From Dec 2017 to May 2019 it generated diffs for 1,381 flags (17% of all flags); 65% landed unchanged and over 85% compiled and passed tests ([ICSE-SEIP 2020](https://2020.icse-conferences.org/details/icse-2020-Software-Engineering-in-Practice/16/Piranha-Reducing-Feature-Flag-Debt-at-Uber)). The Knight Capital loss is the case for deleting dead paths rather than leaving them behind a switch ([SEC](https://www.sec.gov/news/press-release/2013-222)).

## ***Where It Is Now***
---
*As of December 2026, the large in-house systems look alike (config as code, local evaluation, fail static), the vendor market is standardizing on OpenFeature, and the open problems are about delivery resilience and cross-language consistency.*

- **OpenFeature spec v0.9.0 (Aug 2026).** The first spec release since March 2024; it stabilizes evaluation and providers and adds tracking, a multi-provider appendix and an observability appendix with OpenTelemetry conventions. OpenFeature is still a CNCF incubating project ([OpenFeature](https://openfeature.dev/blog/openfeature-mid-2026-update)).
- **OFREP goes push.** OFREP 0.3.0 added SSE event streams; accepted design records cover push notifications, cache-first local persistence and turning default timer polling off. The web provider turned default polling off, a breaking change; six ecosystems still lack SSE (ibid.). The current OpenAPI document is OFREP Core v0.4.0 ([OFREP API](https://openfeature.dev/docs/reference/other-technologies/ofrep/openapi)).
- **New platforms on the standard.** Datadog (late 2025), Vercel Flags (GA April 2026), Cloudflare Flagship (announced April 2026, public beta May), Google Cloud App Lifecycle Manager (preview May 2026, using the community flagd provider), Mixpanel (June 2026) and Octopus Deploy (preview July 2026) ([OpenFeature](https://openfeature.dev/blog/openfeature-mid-2026-update)).
- **In-house at scale.** Databricks' SAFE (Jan 2026 post): about 25,000 active flags, about 4,000 flips a week, over 300 million evaluations a second at peak ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)).
- **Flags and safety.** Cloudflare now ships control flags through its staged Snapstone pipeline, and Google committed to default-off flags for critical binaries; both are covered in [[Safe Configuration Rollout]].

## ***Trade-offs & Open Problems***
---
*Every choice trades freshness against availability or control against complexity. The hard open problems are staging the flags themselves, agreeing on bucketing across languages, and keeping the number of live flags down.*

| Choice | Gains | Costs |
|---|---|---|
| Local evaluation | Microseconds, no runtime dependency | Rules ship to every process; staleness during delivery outages |
| Remote evaluation | Rules stay private; one place to change logic | Latency, and an outage means defaults everywhere |
| Streaming | Fast propagation | Long-lived connections, retry storms on reconnect |
| Polling | Simple, survives stream outages | Slower; synchronized polls can stampede |
| Change-as-code review | Audit, validators, staged ramps | Minutes of propagation; incidents need a bypass |
| Many fine-grained flags | Precise control, instant off | Combinatorial states and flag debt |

- **Staging the flag system itself.** A flag flip is staged by the ramp, but a change to the flag service's own code or bundle format reaches every SDK. I found no OpenFeature spec for staged flag delivery; see [[Safe Configuration Rollout]].
- **Consistency across SDKs.** Bucketing is only sticky if every language computes the same hash on the same bytes; flagd's open issue shows how easy that is to get wrong ([OpenFeature](https://openfeature.dev/blog/openfeature-mid-2026-update)).
- **Mid-request flips.** A request that reads a flag twice may see two values if a snapshot swaps between reads. SAFE swaps whole snapshots atomically ([Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks)), but holding one snapshot for a whole request, across services, is up to the application.
- **Testing combinations.** Testing every combination of N flags is impossible; Hodgson suggests the expected production set, all-new-off and sometimes all-on ([martinfowler.com](https://www.martinfowler.com/articles/feature-toggles.html)).
- **Flags as change risk.** Flips are changes that deserve the same scoring and canary analysis as code; see [[Change Risk and Deployment Analytics]] and [[Performance Regression Detection]].

## ***Resources***
---
*Primary papers and engineering posts first, then the standard and the incidents.*

**Systems**
- Tang et al., [Holistic Configuration Management at Facebook](https://web.eecs.utk.edu/~qcao1/cs560/papers/holistic.pdf) (SOSP 2015).
- Databricks, [High-availability feature flagging at Databricks](https://www.databricks.com/en/blog/high-availability-feature-flagging-databricks) (Jan 21, 2026).
- LaunchDarkly, [A Deeper Look at LaunchDarkly Architecture](https://launchdarkly.com/docs/tutorials/ld-arch-deep-dive); [Evolution from Polling to Streaming](https://launchdarkly.com/blog/launchdarklys-evolution-from-polling-to-streaming/) (Jul 21, 2020); [How percentage rollouts work](https://spacecamp.launchdarkly.com/lesson-3/how-percentage-rollouts-work).
- Unleash, [Stickiness](https://docs.getunleash.io/concepts/stickiness); Cloudflare, [Flagship percentage rollouts](https://developers.cloudflare.com/flagship/targeting/percentage-rollouts/).
- Agarwal, Tang, O'Brien and Meyer, [Overlapping Experiment Infrastructure](https://research.google/pubs/overlapping-experiment-infrastructure-more-better-faster-experimentation/) (KDD 2010).

**Standard**
- CNCF, [OpenFeature becomes a CNCF incubating project](https://www.cncf.io/blog/2023/12/19/openfeature-becomes-a-cncf-incubating-project/) (Dec 19, 2023).
- OpenFeature, [OFREP overview](https://openfeature.dev/docs/reference/other-technologies/ofrep/) and [OFREP OpenAPI](https://openfeature.dev/docs/reference/other-technologies/ofrep/openapi); [Mid-2026 update](https://openfeature.dev/blog/openfeature-mid-2026-update) (Aug 12, 2026).

**Practice, debt and incidents**
- Pete Hodgson, [Feature Toggles (aka Feature Flags)](https://www.martinfowler.com/articles/feature-toggles.html).
- Uber, [Introducing Piranha](https://www.uber.com/blog/piranha/) (Mar 17, 2020); Ramanathan, Clapp, Barik and Sridharan, [Piranha: Reducing Feature Flag Debt at Uber](https://2020.icse-conferences.org/details/icse-2020-Software-Engineering-in-Practice/16/Piranha-Reducing-Feature-Flag-Debt-at-Uber) (ICSE-SEIP 2020).
- PostHog, [Feature flags service outage](https://posthog.com/handbook/company/post-mortems/2025-09-29-flags-is-down.md) (Sep 29, 2025).
- LaunchDarkly, [What happened, what we learned](https://launchdarkly.com/blog/what-happened-what-we-learned-and-how-were-improving/) (Oct 2025).
- Google Cloud, [Service Control incident](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW) (Jun 12, 2025).
- SEC, [Knight Capital press release](https://www.sec.gov/news/press-release/2013-222) (Release 2013-222, 2013).

## ***Related Notes***
---
*Flag systems are a special case of global configuration; these notes cover how config is staged, how changes are judged, and the patterns that keep delivery failures contained.*

- [[Safe Configuration Rollout]] — Staging, last known good and kill switches; flags as config that needs the same care.
- [[Change Risk and Deployment Analytics]] — Scoring and canary-judging flips like any other change.
- [[Performance Regression Detection]] — Catching small regressions a flag ramp introduces.
- [[Coordination Services]] — Zeus and ZooKeeper-style trees that carry config to every host.
- [[Hot Keys and Cache Stampedes]] — Synchronized refetches when every client hears of a change at once.
- [[Reliability Patterns]] — Backoff, circuit breakers and fail static, the fixes in both 2025 flag outages.
- [[Zonal Isolation and Cell-Based Architecture]] — Keeping one region's control plane from taking down flag delivery elsewhere.
- [[Partitioning]] — The same deterministic hashing used to place keys, used here to place users.
- [[Fault Injection and Chaos Engineering]] — Experiments and kill switches built on the same bucketing.
- [[Upgradeable Contracts and Admin Keys]] — changing live behaviour by moving a pointer, where the person who can flip it controls the money.
