---
tags:
  - distributed-systems
  - frontier
  - security
  - algorithmic-complexity
  - hash-tables
  - sketches
  - denial-of-service
status: complete
sources:
  - https://www.usenix.org/legacy/event/sec03/tech/full_papers/crosby/crosby_html/index.html
  - https://bugzilla.redhat.com/show_bug.cgi?id=770929
  - https://fahrplan.events.ccc.de/congress/2012/Fahrplan/events/5152.en.html
  - https://eprint.iacr.org/2012/351
  - https://www.scitepress.org/Papers/2007/21181
  - https://mcilroy.cs.dartmouth.edu/mdmspe.pdf
  - https://dzone.com/articles/what-is-wrong-with-hashcode-in-javalangstring
  - https://peps.python.org/pep-0456/
  - https://docs.python.org/3/whatsnew/3.11
  - https://doc.rust-lang.org/std/collections/struct.HashMap.html
  - https://openjdk.org/jeps/180
  - https://josephmate.github.io/OdinCodeBrowserJdk8/java/util/HashMap.html
  - https://man.archlinux.org/man/perlsec.1perl.en
  - https://docs.kernel.org/next/security/siphash.html
  - https://nodejs.org/fr/blog/vulnerability/march-2026-hashdos
  - https://blog.hartwork.org/posts/expat-2-8-0-released/
  - https://osv.dev/vulnerability/CVE-2026-59880
  - https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019
  - https://arxiv.org/pdf/2308.04305
  - https://arxiv.org/abs/1412.8356
  - https://www.iacr.org/archive/crypto2015/92160211/92160211.pdf
  - https://arxiv.org/abs/1711.01616v1
  - https://arxiv.org/pdf/2501.15751
  - https://arxiv.org/abs/2003.14265
  - https://arxiv.org/pdf/2004.05975
  - https://arxiv.org/abs/2602.20854
  - https://eprint.iacr.org/2021/1139
  - https://arxiv.org/abs/2008.00297
  - https://arxiv.org/pdf/2604.24975
  - https://arxiv.org/abs/2311.15380v2
  - https://prashantpandey.github.io/uploads/sigmod26_aeris.pdf
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Average Case Is a Promise About Inputs|Average Case Is a Promise About Inputs]]
    - [[#Oblivious and Adaptive Adversaries|Oblivious and Adaptive Adversaries]]
    - [[#Three Kinds of Damage|Three Kinds of Damage]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Anatomy of a Hash Flood|Anatomy of a Hash Flood]]
    - [[#Defense One, Secret Keys|Defense One, Secret Keys]]
    - [[#Defense Two, Bounded Worst Cases|Defense Two, Bounded Worst Cases]]
    - [[#Sketches and Filters Against Adaptive Adversaries|Sketches and Filters Against Adaptive Adversaries]]
    - [[#Learned Indexes|Learned Indexes]]
    - [[#Across Machines|Across Machines]]
    - [[#Comparing the Defenses|Comparing the Defenses]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most fast data structures are fast on average, and "average" quietly assumes the inputs were not chosen to hurt you. When an attacker picks the keys, a hash table becomes a linked list, a Bloom filter says "maybe" every time, a sketch reports a fraction of the truth and a learned index mispredicts. The defenses are secret randomness the attacker cannot see, structures whose worst case is bounded, and limits on how much input one client can feed in.*

- **The attack class.** Crosby and Wallach (USENIX Security 2003) named *algorithmic complexity attacks*: low-bandwidth denial of service that drives a data structure into its worst case. Against the Bro intrusion detector, colliding packets cut throughput from about 1,200 to 24 packets per second ([Crosby and Wallach](https://www.usenix.org/legacy/event/sec03/tech/full_papers/crosby/crosby_html/index.html)).
- **Hash flooding went mainstream in December 2011**, when Klink and Wälde (28C3) showed colliding POST parameters could pin web servers' CPUs; the oCERT-2011-003 tracker lists CVEs across PHP, Python, Ruby, Java servers, V8 and more ([Red Hat](https://bugzilla.redhat.com/show_bug.cgi?id=770929)).
- **Seeding a weak hash was not enough.** In 2012 Aumasson, Bernstein and Boßlet broke MurmurHash and CityHash64 with seed-independent multicollisions and recovered Python's 128-bit seed ([29C3](https://fahrplan.events.ccc.de/congress/2012/Fahrplan/events/5152.en.html)). Their answer, **SipHash**, a keyed pseudorandom function fast on short inputs, is now the default in Python, Rust and the Linux kernel's hash tables ([SipHash](https://eprint.iacr.org/2012/351)).
- **The same idea applies to every randomized summary.** Bloom filters, HyperLogLog and streaming sketches assume queries do not depend on the hash functions. Theory now separates *oblivious* from *adaptive* adversaries and gives robust constructions: adaptive filters, robust streaming via sketch switching and differential privacy, and cryptographic Bloom filters.
- **Where it is now (Dec 2026).** Hash flooding is still producing CVEs: Node.js (V8's unseeded array-index hash, March 2026), Expat (too little salt entropy, April 2026) and Immutable.js (32-bit collision buckets, July 2026). Theory moved too: robust turnstile streaming in sublinear space (February 2026), insert-time attacks on the ALEX learned index (April 2026), and adaptive range filters in WiredTiger (Aeris, SIGMOD 2026).

## ***The Problem***
---
*A server that stores client-chosen keys in a data structure lets the client choose that structure's running time. If the cost of a request can grow faster than its size, a small request can buy a large amount of server CPU, and that asymmetry is a denial-of-service lever.*

Distributed systems are full of structures fed by input someone else controls:

| Where | Structure | Who picks the keys |
|---|---|---|
| Web and RPC frontends | Hash map of headers, form fields, JSON object keys | Any client |
| Network middleboxes, IDS, load balancers | Connection or flow tables keyed by addresses and ports | Any sender of packets |
| Caches and rate limiters | Hash tables and Count-Min sketches keyed by user, IP or API key | Any client (see [[Rate Limiting]], [[Hot Keys and Cache Stampedes]]) |
| Storage engines | Bloom and range filters, learned indexes, hash indexes | Whoever writes rows or sends queries |
| Analytics | HyperLogLog, theta and quantile sketches | Whoever generates the events being counted (see [[Probabilistic Sketches]]) |
| Sharded databases and queues | Hash partitioning of keys onto shards | Whoever chooses the partition key (see [[Partitioning]]) |

In each case the structure's guarantees are stated in expectation over random hashing or random data. Nothing in the API stops a client from sending the one input in a million that makes every operation slow, or every answer wrong. The damage multiplies in a distributed system because one slow node becomes everyone's tail latency, and a hot shard is a whole cluster's bottleneck.

## ***Foundations***
---
*Three ideas carry the whole topic: an average-case bound holds only for inputs chosen independently of the structure's randomness; adversaries come in two strengths, depending on whether they see the structure's answers; and attacks either slow the structure, fill it, or corrupt its answers.*

### Average Case Is a Promise About Inputs

*A hash table's O(1) is an expectation over the hash function, given keys that were fixed in advance. Remove either half of that sentence and the bound is gone.*

Carter and Wegman's *universal hashing* is the standard way to make that promise precise, and Crosby and Wallach recommended it as the fix ([Crosby and Wallach](https://www.usenix.org/legacy/event/sec03/tech/full_papers/crosby/crosby_html/index.html)). A family $\mathcal{H}$ of functions into $m$ buckets is universal if, for any two distinct keys,

$$
\Pr_{h \in \mathcal{H}}\big[h(x) = h(y)\big] \le \frac{1}{m}, \qquad x \ne y
$$

*In words:* pick the function at random after the keys are fixed, and any particular pair collides no more often than if buckets were assigned by dice. Then the expected chain length for a lookup is at most $1 + n/m$.

*Example:* 10,000 keys in $m = 1{,}024$ buckets. For a given key, the expected number of other keys sharing its bucket is at most $9{,}999 / 1{,}024 \approx 9.8$. If the attacker can see $h$ (because it is fixed and public, like Java's `String.hashCode`), all 10,000 can land in one bucket and the bound says nothing.

### Oblivious and Adaptive Adversaries

*Randomness protects you only from inputs that do not depend on it. An adversary who watches answers can learn the randomness bit by bit.*

- **Oblivious adversary.** Picks the whole input sequence in advance, without seeing the structure's random choices or answers. Classic analyses of hashing, Bloom filters and sketches assume this.
- **Adaptive adversary.** Sees each answer and chooses the next input based on it. Ben-Eliezer, Jayaram, Woodruff and Yogev describe it as one that "observes the outputs of the algorithm along the stream" and reacts online ([Ben-Eliezer et al.](https://arxiv.org/abs/2003.14265)). Naor and Yogev's model of Bloom filters lets the adversary "choose inputs and queries adaptively according to previous responses" ([Naor and Yogev](https://arxiv.org/abs/1412.8356)).
- **Computationally bounded or not.** Against a bounded adversary you can hide randomness behind a cryptographic function (SipHash, a PRF). Against an unbounded one, you pay in space: Naor and Yogev show a secure Bloom filter then needs $O(n \log(1/\varepsilon) + t)$ bits for $t$ queries, against about $n \log(1/\varepsilon)$ for a non-adaptive one. Against a bounded adversary, non-trivial adversarially secure Bloom filters exist exactly when one-way functions do ([Naor and Yogev](https://arxiv.org/abs/1412.8356)).

Side channels blur the line. A secret seed is only secret if answers and timings do not leak it: Bar-Yosef and Wool recovered the secret of a randomized hash table remotely "using network traffic," against a weakened Linux Netfilter ([Bar-Yosef and Wool, 2007](https://www.scitepress.org/Papers/2007/21181)).

### Three Kinds of Damage

*Every attack in this note does one of three things to the victim structure.*

| Damage | What the attacker forces | Examples |
|---|---|---|
| **Slow** (complexity attack) | Worst-case time per operation | Hash flooding, quicksort killer inputs, regex backtracking, ALEX insert attacks |
| **Fill** (pollution) | Worst-case space or occupancy | Saturating a Bloom filter so it says "maybe" to everything; filling flow tables |
| **Lie** (accuracy attack) | Wrong answers beyond the stated error | HyperLogLog undercounting, repeated Bloom false positives, poisoned learned-index models |

"Slow" and "fill" cost availability; "lie" costs correctness, which is often worse because nothing looks broken.

## ***How We Got Here***
---
*The problem was first described for sorting and hashing, became an industry-wide fire drill in 2011, and over the following decade turned into a theory of adaptive adversaries that now covers every randomized summary.*

- **1999, sorting.** McIlroy's "killer adversary" builds bad input on the fly inside the comparison function: "Quicksort can be made to go quadratic by constructing input on the fly in response to the sequence of items compared." It drove library `qsort`s to about $0.1n^2$ to $0.25n^2$ comparisons and worked even against randomized pivots ([McIlroy](https://mcilroy.cs.dartmouth.edu/mdmspe.pdf)).
- **2003, the name.** Crosby and Wallach attack Perl, Squid and the Bro IDS, and propose universal hashing ([USENIX Security 2003](https://www.usenix.org/legacy/event/sec03/tech/full_papers/crosby/crosby_html/index.html)). Perl adds randomized hashes the same year ([Red Hat tracker comment](https://bugzilla.redhat.com/show_bug.cgi?id=770929)).
- **2007, seeds leak.** Bar-Yosef and Wool recover a randomized table's secret remotely ([Bar-Yosef and Wool](https://www.scitepress.org/Papers/2007/21181)).
- **Dec 2011, hashDoS.** Klink and Wälde at 28C3; oCERT-2011-003 and CVEs for PHP, Python, Ruby, JRuby, Tomcat, Jetty, V8, Plone and XML and JSON parsers, plus Microsoft's MS11-100 ([Red Hat](https://bugzilla.redhat.com/show_bug.cgi?id=770929)).
- **2012, randomization is not enough.** Aumasson, Bernstein and Boßlet's 29C3 talk breaks MurmurHash and CityHash64 regardless of seed, recovers Python's seed, and introduces SipHash ([29C3](https://fahrplan.events.ccc.de/congress/2012/Fahrplan/events/5152.en.html); [INDOCRYPT 2012](https://eprint.iacr.org/2012/351)).
- **2013–2014, languages harden.** Python 3.4 adopts SipHash-2-4 (PEP 456) ([PEP 456](https://peps.python.org/pep-0456/)). JDK 8 turns long hash bins into balanced trees (JEP 180) ([JEP 180](https://openjdk.org/jeps/180)). Perl 5.18 randomizes key order per hash ([perlsec](https://man.archlinux.org/man/perlsec.1perl.en)).
- **2015–2017, filters.** Naor and Yogev formalize Bloom filters against adaptive adversaries (CRYPTO 2015) ([Naor and Yogev](https://www.iacr.org/archive/crypto2015/92160211/92160211.pdf)); Bender, Farach-Colton and colleagues define *adaptive* filters whose false-positive rate holds for every query ([Bender et al.](https://arxiv.org/abs/1711.01616v1)).
- **2019, regex.** A Cloudflare WAF rule with `.*(?:.*=.*)` backtracked so hard that the network "went down for 27 minutes"; Cloudflare moved to a regex engine with run-time guarantees ([Cloudflare](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019)).
- **2020, streaming and learned indexes.** Ben-Eliezer et al. give a general framework for adversarially robust streaming ([arXiv 2003.14265](https://arxiv.org/abs/2003.14265)); Hassidim et al. connect robustness to differential privacy ([arXiv 2004.05975](https://arxiv.org/pdf/2004.05975)); Kornaropoulos, Ren and Tamassia poison learned indexes ([arXiv 2008.00297](https://arxiv.org/abs/2008.00297)).
- **2021–2022, HyperLogLog.** Paterson and Raynal show HLL can be made "exponentially" wrong (EuroS&P 2022) ([ePrint 2021/1139](https://eprint.iacr.org/2021/1139)).
- **2023–2025, defenses multiply.** Depth Charge charges clients proof-of-work proportional to chain depth ([Chakraborty, Saia and Young](https://arxiv.org/pdf/2308.04305)); Grafite gives a range filter whose bound holds for any queries (SIGMOD 2024) ([Grafite](https://arxiv.org/abs/2311.15380v2)); robust Bloom filter models are connected and surveyed ([Tirmazi, 2025](https://arxiv.org/pdf/2501.15751)).
- **2026.** Robust turnstile streaming in sublinear space ([Gribelyuk et al.](https://arxiv.org/abs/2602.20854)); Node.js, Expat and Immutable.js hash-flooding fixes; ALEX insert attacks ([Jue](https://arxiv.org/pdf/2604.24975)); Aeris adaptive range filter ([SIGMOD 2026](https://prashantpandey.github.io/uploads/sigmod26_aeris.pdf)). Details in [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*First the mechanics of the classic attack, then the two families of defense (hide the randomness, or bound the worst case), then how the same game plays out for sketches, filters, learned indexes and whole clusters.*

### Anatomy of a Hash Flood

*Find many keys with the same hash, send them in one request, and every insert has to walk past all the earlier ones. Total work grows with the square of the request size.*

**Cost.** With chaining, inserting the $i$-th colliding key compares it against the $i - 1$ keys already in its bucket (to check for duplicates). For $n$ colliding keys:

$$
\text{comparisons} = \sum_{i=1}^{n} (i - 1) = \frac{n(n-1)}{2}
$$

*In words:* doubling the request quadruples the server's work. *Example:* $n = 65{,}536$ colliding keys cost $65{,}536 \times 65{,}535 / 2 \approx 2.15$ billion comparisons, against about 65,536 for keys that spread out. Open addressing suffers the same way, with probe sequences instead of chains.

**Finding collisions.** A weak hash often has *equivalent substrings* that compose. Java's `String.hashCode` is $s_0 \cdot 31^{n-1} + s_1 \cdot 31^{n-2} + \dots + s_{n-1}$, and `"Aa"` and `"BB"` both hash to 2112 ([DZone](https://dzone.com/articles/what-is-wrong-with-hashcode-in-javalangstring)). Because the hash of a concatenation depends only on the hashes and lengths of its parts, any string built from those two blocks collides with any other of the same length:

| Blocks | Strings | All hash to the same value? |
|---|---|---|
| 1 | `Aa`, `BB` | Yes (2112) |
| 2 | `AaAa`, `AaBB`, `BBAa`, `BBBB` | Yes |
| $k$ | $2^k$ strings of length $2k$ | Yes |

With $k = 16$ that is 65,536 colliding 32-character strings, enough for the example above in about 2 MB of form fields. Crosby and Wallach used the same "generator" trick against Perl: 46 to 48 generators gave about 100,000 colliding strings, and inserting them took 6,506 seconds against under 2 for ordinary strings ([Crosby and Wallach](https://www.usenix.org/legacy/event/sec03/tech/full_papers/crosby/crosby_html/index.html)).

```mermaid
sequenceDiagram
    participant A as Attacker
    participant S as Web server
    participant H as Hash table (params)
    A->>S: POST with 65,536 form fields, all same hash
    loop each field i
        S->>H: insert(field_i)
        H->>H: compare with i-1 keys in one bucket
    end
    Note over S,H: about 2.15 billion comparisons for one request
    A->>S: repeat from a few clients
    Note over S: CPU pinned, real requests time out
```

### Defense One, Secret Keys

*Make the bucket of a key depend on a secret the attacker cannot see, using a function strong enough that seeing outputs does not reveal the secret.*

**Why plain seeding failed.** After 2011, many runtimes added a random seed to their existing fast hash. The 2012 work showed MurmurHash and CityHash64 have multicollisions that survive any seed, and that Python's randomized hash leaked its 128-bit seed ([29C3](https://fahrplan.events.ccc.de/congress/2012/Fahrplan/events/5152.en.html)). PEP 456's diagnosis: FNV "is not a cryptographic hash," so the secret could be extracted ([PEP 456](https://peps.python.org/pep-0456/)).

**SipHash.** A pseudorandom function family "optimized for short inputs," processing a 16-byte input with a fresh key in 140 cycles on an AMD FX-8150 ([Aumasson and Bernstein](https://eprint.iacr.org/2012/351)). As long as the key stays secret, an attacker cannot predict which bucket a key lands in, so universal-hashing-style bounds hold even against someone who has seen the source code.

**Who uses what (as read Dec 2026).**

| System | Default for untrusted keys | Seed scope | Notes |
|---|---|---|---|
| Python | SipHash-1-3 since 3.11 (SipHash-2-4 since 3.4) | Random secret | 3.11 switched because it is "slightly faster for long inputs" with similar security ([3.11 notes](https://docs.python.org/3/whatsnew/3.11); [PEP 456](https://peps.python.org/pep-0456/)) |
| Rust `std::HashMap` | SipHash-1-3, "subject to change" | Per `HashMap` instance | Swapping in a faster hasher "can expose a DoS attack vector" ([Rust docs](https://doc.rust-lang.org/std/collections/struct.HashMap.html)) |
| Perl | A fast default hash, SipHash as a fall-back | Per process, plus per-hash key order since 5.18 | Override with `PERL_HASH_SEED` ([perlsec](https://man.archlinux.org/man/perlsec.1perl.en)) |
| Linux kernel | `siphash`, and `hsiphash` only for hash-table keys | Caller's key, from `get_random_bytes` or `get_random_once` | HalfSipHash has "an easily brute-forcable 64-bit key"; use it only "as a hashtable key function" ([kernel docs](https://docs.kernel.org/next/security/siphash.html)) |
| V8 / Node.js | rapidhash with random secrets; array-index strings seeded only since March 2026 | Runtime-wide random secrets | See [[#Where It Is Now|Where It Is Now]] ([Node.js](https://nodejs.org/fr/blog/vulnerability/march-2026-hashdos)) |
| Expat | Salted hash; 16-byte salt since 2.8.0 | Salt per parser, settable through the API | "Without an unknown-to-the-attacker hash salt, a hash table can be attacked using hash flooding" ([Expat 2.8.0](https://blog.hartwork.org/posts/expat-2-8-0-released/)) |

**Keeping the secret secret.** A keyed hash is only as good as the key's entropy and lifetime:
- **Entropy.** Expat's CVE-2026-41080 was a 4 to 8 byte salt; 2.8.0 moved to 16 bytes ([Expat 2.8.0](https://blog.hartwork.org/posts/expat-2-8-0-released/)). Rust warns that seeds made when the entropy pool is low, such as during boot, "may be of a lower quality" ([Rust docs](https://doc.rust-lang.org/std/collections/struct.HashMap.html)).
- **Exposure.** Leaking iteration order or hash values in responses, or a timing side channel, can reveal the key ([Bar-Yosef and Wool](https://www.scitepress.org/Papers/2007/21181)). The Node.js fix notes its permutation "is not a cryptographic hash" and relies on its multipliers and outputs staying hidden ([Node.js](https://nodejs.org/fr/blog/vulnerability/march-2026-hashdos)).
- **Spread.** In a cluster that shares one key, a single compromised machine may reveal it for all ([Depth Charge](https://arxiv.org/pdf/2308.04305)).

### Defense Two, Bounded Worst Cases

*Instead of hiding the bad inputs, use a structure that has no catastrophically bad inputs, or make the attacker pay for the work they cause.*

- **Tree bins in Java.** JEP 180 switches a bucket from a linked list to a balanced tree once it grows past a threshold, improving worst-case lookup "from O(n) to O(log n)" for `Comparable` keys ([JEP 180](https://openjdk.org/jeps/180)). In the JDK 8 source the threshold is 8 entries (`TREEIFY_THRESHOLD`), applied only once the table has at least 64 buckets, and the comment notes that under random hashes a bin of 8 has probability about 0.00000006 ([HashMap source](https://josephmate.github.io/OdinCodeBrowserJdk8/java/util/HashMap.html)). *In words:* a bin that long almost never happens by chance, so it is treated as an attack and given a structure with a logarithmic worst case. For keys that are not `Comparable`, the source compares classes and identity hash codes as tie-breakers.
- **Sorting.** Perl has used mergesort by default since 5.8.0 because it "cannot misbehave on any input" ([perlsec](https://man.archlinux.org/man/perlsec.1perl.en)), sidestepping McIlroy's quadratic quicksort inputs.
- **Regex.** Backtracking engines are exponential on some patterns; Cloudflare's fix was an engine with run-time guarantees (re2 or Rust's `regex`) plus performance profiling of rules in CI ([Cloudflare](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019)).
- **Charge for depth.** Depth Charge assumes the attacker can place keys anywhere and instead makes each operation cost the client resource burning (for example proof-of-work) proportional to the chain depth it touches, with move-to-front on hits. The attacker's total cost $B$ then limits the damage to $O(\sqrt{B} + \ell_M)$ per operation, roughly a quadratic improvement over plain chains ([Chakraborty, Saia and Young](https://arxiv.org/pdf/2308.04305)).
- **Bound the input.** Cost is quadratic in request size, so request size limits are the cheapest defense. Node.js notes that an Express server with its default 100 KB body limit cannot reproduce the extreme amplification of its 2 MB proof of concept ([Node.js](https://nodejs.org/fr/blog/vulnerability/march-2026-hashdos)). DJBDNS took the same view in 2003: it gives up after following a chain of 100 entries and treats the request as a cache miss ([Crosby and Wallach](https://www.usenix.org/legacy/event/sec03/tech/full_papers/crosby/crosby_html/index.html)).

### Sketches and Filters Against Adaptive Adversaries

*A sketch's error bound is a probability over its hash functions. An adversary who sees answers can steer toward the unlucky inputs, so the bound must either survive adaptivity or hide its randomness.*

**Bloom filters.** A standard Bloom filter with false-positive rate $\varepsilon$ is wrong on a fresh, independently chosen query with probability about $\varepsilon$. But a false positive is a fixed fact about the filter. *Example:* a filter guarding disk reads in an [[LSM Trees|LSM]] has $\varepsilon = 1\%$. An adversary queries random absent keys, notes the roughly 1 in 100 that trigger a disk read (visible as latency), then repeats those. Its false-positive rate is now 100%, and every query costs an I/O.

Three answers:
- **Hide the hashes.** Naor and Yogev show that against a computationally bounded adversary, keyed filters built from one-way functions work, and that nothing weaker can ([Naor and Yogev](https://arxiv.org/abs/1412.8356)). Tirmazi (2025) connects their model to later ones and shows PRF-backed standard Bloom filters still fail one of the stronger privacy-style tests ([Tirmazi](https://arxiv.org/pdf/2501.15751)).
- **Adapt.** An *adaptive* filter "guarantees a false-positive probability of epsilon for every query," whatever happened before, by fixing each false positive once it is found. This needs a larger remote part (the full dictionary), because a small adaptive filter is impossible on its own ([Bender et al.](https://arxiv.org/abs/1711.01616v1)). Aeris brings this to range filters in WiredTiger (see [[Bloom and Range Filters]]).
- **Prove the bound for any query.** Grafite's range filter has false-positive probability at most $\ell / 2^{B-2}$ "regardless of the input data and query distribution" ([Grafite](https://arxiv.org/abs/2311.15380v2)), which removes the correlated-query worst cases heuristic range filters have.

**HyperLogLog.** An attacker who knows the internals and chooses which items get recorded can make the estimate "exponentially smaller than the true cardinality," for the original algorithm and the variant in Redis ([Paterson and Raynal](https://eprint.iacr.org/2021/1139)). Details in [[Probabilistic Sketches]].

**Robust streaming in general.** Hardt and Woodruff showed linear sketches are inherently non-robust for a large family of problems, and Ben-Eliezer et al. give an explicit attack that fools the AMS $F_2$ sketch in $O(t)$ updates ([Ben-Eliezer et al.](https://www.arxiv.org/pdf/2003.14265v2)). The robust constructions rest on the *flip number*: how many times the true answer can change by a factor of $(1 \pm \varepsilon)$ over the stream. For insertion-only $F_p$ with $0 \le p \le 2$,

$$
\lambda_{\varepsilon, m} = O\!\left(\frac{1}{\varepsilon} \log m\right)
$$

*In words:* in an insertion-only stream, a count can only grow, so it can only cross a few $(1+\varepsilon)$ thresholds. The algorithm publishes a rounded answer and changes it only at those crossings, which limits what the adversary learns.

- **Sketch switching.** Keep $\lambda$ independent copies; use one until its answer drifts, then switch to a fresh one whose randomness the adversary has never seen ([Ben-Eliezer et al.](https://www.arxiv.org/pdf/2003.14265v2)).
- **Differential privacy.** Run $k$ copies and release a differentially private median, so the output leaks little about any copy's randomness. Space scales with $\sqrt{\lambda}$ rather than $\lambda$, plus log factors ([Hassidim et al.](https://arxiv.org/pdf/2004.05975)).

*Example:* distinct counting up to $m = 10^9$ with $\varepsilon = 0.1$. Going from 1 to $10^9$ in steps of 1.1 takes $\ln(10^9)/\ln(1.1) \approx 217$ steps, so sketch switching needs about 217 copies of the base sketch, while the differential-privacy method needs on the order of $\sqrt{217} \approx 15$ (before log factors). With a random oracle, the cryptographic variant matches the non-robust space for distinct elements, against a computationally bounded adversary ([Ben-Eliezer et al.](https://www.arxiv.org/pdf/2003.14265v2)).

### Learned Indexes

*A learned index fits a model to the key distribution, so whoever controls some keys controls part of the model.*

- **Poisoning the training CDF.** Because the model is trained on a CDF, "every injection on the training set has a cascading impact on multiple data values." Injected keys raised RMI error up to 300 times, and second-stage error up to 3,000 times ([Kornaropoulos, Ren and Tamassia](https://arxiv.org/abs/2008.00297)).
- **Attacking at insert time.** An April 2026 study of ALEX found static poisoning before bulk load within noise (0.855 to 1.029 times), but insert-then-lookup complexity attacks slowed lookups 2.7 to 2.8 times at peak, with black-box attackers often matching white-box ones by the end. It evaluated no defenses, naming outlier detection and structural monitoring as future work ([Jue](https://arxiv.org/pdf/2604.24975)).

The upshot for systems is in [[Learned Indexes]]: for adversarial workloads, the evidence favors B+-trees and ART, whose worst cases do not depend on the data.

### Across Machines

*In a cluster the same attacks show up one level up: the "bucket" is a shard, a node or a sketch that many nodes merge, and the secret must be shared by every machine that needs to agree.*

- **Hash partitioning is a hash table.** If shard = hash(key) mod N with a public, fixed hash, anyone who chooses keys can choose shards and build a hot shard on purpose. Unlike a local table, the partitioning function cannot use a per-process random seed, because every router must compute the same answer. The usual defenses are load-based splitting and isolation rather than secrecy (see [[Partitioning]], [[Auto-Sharding]], [[Hot Keys and Cache Stampedes]]). *This point is our own reasoning from the hash-table case; none of the sources above studies shard targeting directly.*
- **Shared keys trade against mergeability.** Sketches merged across nodes or organizations must use the same hash, so a keyed hash means sharing the key. That is why [[Probabilistic Sketches]] notes that keyed hashes "make sketches unmergeable across parties who do not share the key," and why [[Set Reconciliation]] protocols choose fingerprints with care.
- **One leak, whole cluster.** A key shared by every node is exposed if any node is ([Depth Charge](https://arxiv.org/pdf/2308.04305)). Rotating it means rebuilding every structure that depends on it, which for stored sketches is a format migration.
- **State tables in the network path.** IDSs, firewalls and load balancers keep per-flow hash tables. They were the targets in 2003 (Bro) and 2007 (Netfilter) ([Crosby and Wallach](https://www.usenix.org/legacy/event/sec03/tech/full_papers/crosby/crosby_html/index.html); [Bar-Yosef and Wool](https://www.scitepress.org/Papers/2007/21181)), and the Linux kernel's `hsiphash` exists for exactly these tables ([kernel docs](https://docs.kernel.org/next/security/siphash.html)).
- **Rate limiters and abuse counters.** Count-Min and heavy-hitter sketches keyed on client identifiers are fed by the clients they police (see [[Rate Limiting]] and the planned [[Streaming Counting and Heavy Hitters]]). Collisions there make innocent clients look heavy, or heavy ones look light; keyed hashes and the robust constructions above apply.
- **Tail latency.** One node stuck in a quadratic insert becomes everyone's p99 in a fan-out (see [[Tail Latency and Hedging]]), so a complexity attack on a single replica can look like a cluster-wide slowdown.

### Comparing the Defenses

*No single defense covers every structure; the choice depends on whether answers are visible, whether machines must agree, and whether the structure has a bounded-worst-case alternative.*

| Defense | Protects against | Costs | Fails when |
|---|---|---|---|
| Keyed PRF hash (SipHash) | Hash flooding by bounded attackers | Slower than non-keyed hashes on small and very long keys; seed management | Seed leaks, low entropy, or the structure must be computed identically across parties |
| Bounded-worst-case structure (tree bins, mergesort, linear-time regex) | All inputs, no secrets needed | Constant factors; more code | The fallback has its own gaps (non-comparable keys) |
| Input limits (body size, parameter count, chain cap) | Amplification | Rejects some legitimate large requests | The limit is still large enough for quadratic work |
| Adaptive or provable filters (Bender et al., Grafite, Aeris) | Repeated or correlated false positives | Extra bits per key, remote state | New designs, little production history |
| Robust streaming (sketch switching, DP, crypto) | Adaptive accuracy attacks on sketches | Several copies of the sketch, or crypto per update | Turnstile streams were thought to need linear space until 2026 |
| Resource burning (Depth Charge) | Unbounded attackers who know the hash | Client work per request | Legitimate clients on weak hardware |
| Load-based splitting and isolation | Hot shards from chosen keys | Rebalancing traffic | A single key, which cannot be split |

```mermaid
flowchart TD
    A[Structure fed by untrusted keys] --> B{Must every machine compute the same mapping?}
    B -- No --> C[Keyed hash with a per-process secret, e.g. SipHash]
    B -- Yes --> D[Shared secret, or accept public mapping]
    D --> E[Detect and split hot shards, isolate tenants]
    C --> F{Are answers or timings visible to the attacker?}
    F -- Yes --> G[Adaptive or provable structure, or robust sketch]
    F -- No --> H[Keyed hash is enough]
    A --> I[Always: cap input size per request]
    A --> J[Prefer structures with a bounded worst case]
```

## ***Where It Is Now***
---
*As of December 2026, hash flooding is a solved problem in the main language runtimes and a recurring bug everywhere a hash was hand-rolled. Research has moved to robustness for whole classes of sketches, filters and learned structures.*

| Date | What | Why it matters |
|---|---|---|
| Feb 2026 (revised Apr) | Gribelyuk, Lin, Woodruff, Yu and Zhou show robust turnstile (insert and delete) streaming in sublinear space: $(1+\varepsilon)$ $F_2$ in polylogarithmic space, robust $L_2$ heavy hitters, and an exponential gap between linear and non-linear sketches ([arXiv 2602.20854](https://arxiv.org/abs/2602.20854)) | Overturns the belief that robust turnstile algorithms need linear space; it combines several linear sketches in an estimator, corrector and learner framework |
| Mar 24, 2026 | Node.js security releases (v20, v22, v24, v25) fix CVE-2026-21717: V8 hashed array-index strings (integers up to 24 bits) deterministically. A ~2 MB `JSON.parse` payload hung for about half a minute; the fix seeds them with an invertible xorshift-multiply permutation ([Node.js](https://nodejs.org/fr/blog/vulnerability/march-2026-hashdos)) | One unseeded special case undid the seeding of everything else; rated high attack complexity because default body limits blunt it |
| Apr 2026 | Expat 2.8.0 fixes CVE-2026-41080 (insufficient entropy), raising the hash salt from 4–8 bytes to 16 and adding `XML_SetHashSalt16Bytes` ([Expat](https://blog.hartwork.org/posts/expat-2-8-0-released/)) | Seeds must be large enough not to be guessed |
| Apr 27, 2026 | ALEX poisoning study: insert-time complexity attacks give 2–2.8 times slower lookups ([Jue](https://arxiv.org/pdf/2604.24975)) | Updatable learned indexes have an attack surface beyond training-set poisoning |
| SIGMOD 2026 | Aeris adaptive range filter: up to 10 times lower false-positive rates on skewed queries and 1.5 to 8 times throughput in WiredTiger under adversarial workloads ([Aeris](https://prashantpandey.github.io/uploads/sigmod26_aeris.pdf)) | Adaptivity reaches a production storage engine prototype |
| Jul 8, 2026 | Immutable.js CVE-2026-59880 (CVSS 4.0 score 8.7): keys sharing a 32-bit hash go into a collision bucket "scanned linearly," reachable via `Map(obj)`, `fromJS`, `merge`; fixed in 4.3.9 and 5.1.8 ([OSV](https://osv.dev/vulnerability/CVE-2026-59880)) | Persistent data structures in application code repeat the 2011 bug |

The pattern of 2026's bugs is consistent: the main hash was already keyed, and the hole was a special case (V8's array indexes), a weak secret (Expat) or a library with its own hashing (Immutable.js).

## ***Trade-offs & Open Problems***
---
*Every defense costs something: speed for keyed hashes, coordination for shared secrets, space for robust sketches. The open questions are about getting robustness without those costs, and about structures that have not been attacked yet.*

- **Speed versus safety.** Rust's docs say faster hashers "will typically not protect against attacks such as HashDoS" ([Rust docs](https://doc.rust-lang.org/std/collections/struct.HashMap.html)), and Perl keeps SipHash only as a fall-back because it is "much slower than the default hash" ([perlsec](https://man.archlinux.org/man/perlsec.1perl.en)). Every team that swaps in a fast hasher for performance reopens the question.
- **Determinism versus secrecy.** Reproducible iteration order, consistent partitioning and mergeable sketches all need the same hash everywhere. A per-process seed breaks them; a shared seed is one leak away from useless.
- **Who is the adversary?** Most robust-streaming results assume a computationally unbounded adaptive adversary and pay for it in space. Real attackers are bounded but have side channels (latency, iteration order). Models that capture "sees timings but not outputs" are thin.
- **Robustness for newer structures.** Learned indexes, learned filters and vector indexes (see [[Learned Indexes]]) have few defenses; the April 2026 ALEX paper lists insert-path defenses as future work ([Jue](https://arxiv.org/pdf/2604.24975)).
- **Detection.** Complexity attacks look like load. Tree bins and chain caps detect "too long" locally, but distinguishing an attack from organic skew at cluster level (a celebrity hot key versus a crafted one) is still a judgment call; see [[Hot Keys and Cache Stampedes]].
- **Proof of work as a defense.** Depth Charge's bounds are asymptotic, with no experiments reported ([Chakraborty, Saia and Young](https://arxiv.org/pdf/2308.04305)); whether resource burning is practical for latency-sensitive services is open.

## ***Resources***
---
*The founding papers, the 2011–2012 disclosures, the language-level fixes, and the theory of adaptive adversaries.*

**Attacks and disclosures**
- Crosby, Wallach, [Denial of Service via Algorithmic Complexity Attacks](https://www.usenix.org/legacy/event/sec03/tech/full_papers/crosby/crosby_html/index.html), USENIX Security 2003.
- McIlroy, [A Killer Adversary for Quicksort](https://mcilroy.cs.dartmouth.edu/mdmspe.pdf), Software: Practice and Experience, 1999.
- Bar-Yosef, Wool, [Remote Algorithmic Complexity Attacks Against Randomized Hash Tables](https://www.scitepress.org/Papers/2007/21181), 2007.
- [Red Hat tracker for hashDoS, oCERT-2011-003](https://bugzilla.redhat.com/show_bug.cgi?id=770929) (28C3, Klink and Wälde).
- Aumasson, Bernstein, Boßlet, [Hash-flooding DoS reloaded](https://fahrplan.events.ccc.de/congress/2012/Fahrplan/events/5152.en.html), 29C3, 2012.
- [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019).
- Paterson, Raynal, [HyperLogLog: Exponentially Bad in Adversarial Settings](https://eprint.iacr.org/2021/1139), EuroS&P 2022.
- Kornaropoulos, Ren, Tamassia, [The Price of Tailoring the Index to Your Data: Poisoning Attacks on Learned Index Structures](https://arxiv.org/abs/2008.00297).
- Jue, [Poisoning Learned Index Structures: Static and Dynamic Adversarial Attacks on ALEX](https://arxiv.org/pdf/2604.24975), April 2026.

**Defenses in practice**
- Aumasson, Bernstein, [SipHash: a Fast Short-Input PRF](https://eprint.iacr.org/2012/351), INDOCRYPT 2012.
- [PEP 456](https://peps.python.org/pep-0456/); [What's New in Python 3.11](https://docs.python.org/3/whatsnew/3.11).
- [Rust `HashMap` docs](https://doc.rust-lang.org/std/collections/struct.HashMap.html); [JEP 180](https://openjdk.org/jeps/180) and the [JDK 8 HashMap source](https://josephmate.github.io/OdinCodeBrowserJdk8/java/util/HashMap.html); [perlsec](https://man.archlinux.org/man/perlsec.1perl.en); [Linux kernel SipHash docs](https://docs.kernel.org/next/security/siphash.html).
- [Node.js March 2026 HashDoS write-up](https://nodejs.org/fr/blog/vulnerability/march-2026-hashdos); [Expat 2.8.0](https://blog.hartwork.org/posts/expat-2-8-0-released/); [Immutable.js CVE-2026-59880](https://osv.dev/vulnerability/CVE-2026-59880).
- Chakraborty, Saia, Young, [Defending Hash Tables from Subterfuge with Depth Charge](https://arxiv.org/pdf/2308.04305).

**Theory of adaptive adversaries**
- Naor, Yogev, [Bloom Filters in Adversarial Environments](https://arxiv.org/abs/1412.8356), CRYPTO 2015.
- Bender, Farach-Colton, Goswami, Johnson, McCauley, Singh, [Bloom Filters, Adaptivity, and the Dictionary Problem](https://arxiv.org/abs/1711.01616v1).
- Tirmazi, [Adversarially Robust Bloom Filters: Privacy, Reductions, and Open Problems](https://arxiv.org/pdf/2501.15751), 2025.
- Ben-Eliezer, Jayaram, Woodruff, Yogev, [A Framework for Adversarially Robust Streaming Algorithms](https://arxiv.org/abs/2003.14265).
- Hassidim, Kaplan, Mansour, Matias, Stemmer, [Adversarially Robust Streaming Algorithms via Differential Privacy](https://arxiv.org/pdf/2004.05975).
- Gribelyuk, Lin, Woodruff, Yu, Zhou, [Adversarial Robustness on Insertion-Deletion Streams](https://arxiv.org/abs/2602.20854), 2026.
- Costa, Ferragina, Vinciguerra, [Grafite](https://arxiv.org/abs/2311.15380v2), SIGMOD 2024; Chesetti et al., [Aeris](https://prashantpandey.github.io/uploads/sigmod26_aeris.pdf), SIGMOD 2026.

**Explainers**
- [DZone: what is wrong with hashCode in java.lang.String](https://dzone.com/articles/what-is-wrong-with-hashcode-in-javalangstring) (the `"Aa"`/`"BB"` collision).

## ***Related Notes***
---
*The structures under attack, and the cluster-level versions of the same problem.*

- [[Probabilistic Sketches]] — HyperLogLog, Count-Min and quantile sketches, and the HLL attack in more detail.
- [[Bloom and Range Filters]] — Grafite, Memento and Aeris: the provable and adaptive filters summarized here.
- [[Learned Indexes]] — RMI, PGM and ALEX, and why adversarial workloads favor B+-trees.
- [[Partitioning]] — Hash partitioning, the cluster-scale hash table an attacker can target.
- [[Auto-Sharding]] — Load-based splitting, the defense when partitioning cannot be secret.
- [[Hot Keys and Cache Stampedes]] — Organic skew versus crafted skew, and how to detect hot keys.
- [[Rate Limiting]] — Counters and sketches keyed by the clients they police.
- [[Streaming Counting and Heavy Hitters]] — Planned: Count-Min and Space-Saving for abuse keys, where robust sketches apply.
- [[Set Reconciliation]] — Fingerprint security when two parties must hash the same way.
- [[Tail Latency and Hedging]] — How one slowed node shows up in a fan-out's p99.
- [[LSM Trees]] — Where filter false positives turn into extra disk reads.
- [[Sorting and Hashing on GPUs]] — Hash tables at GPU scale (GPU Programming area).
- [[Address Poisoning and Lookalike Addresses]] — Grinding keys for lookalike addresses: a many-target search where cheap hashing is the attacker's tool.
