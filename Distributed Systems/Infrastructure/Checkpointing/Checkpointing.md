---
aliases:
  - Checkpoint and Restart
  - Rollback Recovery
tags:
  - distributed-systems
  - checkpointing
  - fault-tolerance
  - rollback-recovery
  - gpu-clusters
  - ml-training
status: complete
sources:
  - https://graal.ens-lyon.fr/~abenoit/CR02/papers/young.pdf
  - https://graal.ens-lyon.fr/~abenoit/CR02/papers/daly.pdf
  - https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf
  - https://cs.cornell.edu/courses/cs717/2001fa/papers/alvisi-survey.pdf
  - https://core.ac.uk/download/216338354.pdf
  - https://www.cs.utexas.edu/~vijay/papers/fast21-checkfreq.pdf
  - https://www.usenix.org/conference/nsdi22/presentation/eisenman
  - https://arxiv.org/pdf/1910.02054
  - https://cdn.amazon.science/29/31/6523473f48e4af52252bac56ef51/gemini-fast-failure-recovery-in-distributed-training-with-in-memory-checkpoints.pdf
  - https://pytorch.org/blog/reducing-checkpointing-times/
  - https://docs.pytorch.org/tutorials/recipes/distributed_async_checkpoint_recipe.html
  - https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/checkpoints/dist_ckpt.html
  - https://www.usenix.org/conference/nsdi25/presentation/wan-borui
  - https://arxiv.org/html/2502.16631v1
  - https://cloud.google.com/blog/products/ai-machine-learning/using-multi-tier-checkpointing-for-large-ai-training-jobs
  - https://arxiv.org/html/2410.21680v2
  - https://arxiv.org/pdf/2407.21783
  - https://www.usenix.org/system/files/nsdi26-gandhi.pdf
  - https://arxiv.org/pdf/2605.17821
  - https://arxiv.org/html/2610.00687
  - https://pytorch.org/blog/fault-tolerant-llama-training-with-2000-synthetic-failures-every-15-seconds-and-no-checkpoints-on-crusoe-l40s/
created: 2026-11-28
updated: 2026-12-11
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Consistent Cuts and the Recovery Line|Consistent Cuts and the Recovery Line]]
    - [[#Four Ways to Get a Consistent Restart|Four Ways to Get a Consistent Restart]]
    - [[#The Interval Math|The Interval Math]]
    - [[#What Counts as State|What Counts as State]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Coordinated Checkpoints in Synchronous Training|Coordinated Checkpoints in Synchronous Training]]
    - [[#Two-Stage and Asynchronous Saves|Two-Stage and Asynchronous Saves]]
    - [[#Multi-Level and In-Memory Checkpoints|Multi-Level and In-Memory Checkpoints]]
    - [[#Sharded and Reshardable Formats|Sharded and Reshardable Formats]]
    - [[#Shrinking the Bytes|Shrinking the Bytes]]
    - [[#Transparent Process and Container Checkpoints|Transparent Process and Container Checkpoints]]
    - [[#Checkpoints Elsewhere in Distributed Systems|Checkpoints Elsewhere in Distributed Systems]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A checkpoint is a saved copy of a computation's state that it can restart from after a failure. The whole field is about three questions: is the saved state consistent across many machines, how often should you save it, and how do you make saving cheap enough to do often.*

- **What it is:** checkpoint/restart, or *rollback recovery*, saves enough state that a crashed computation resumes from the last save instead of from the beginning. This note covers it as a distributed systems technique, with large-scale training as the main modern case. (Not to be confused with [[Distributed Training#Activation Checkpointing|activation checkpointing]], which recomputes activations to save memory and has nothing to do with failures.)
- **Consistency:** in a message-passing system, per-process saves only restart correctly if together they form a *consistent cut*: no saved process has received a message that its sender's save says was never sent ([Chandy and Lamport, 1985](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf); [Elnozahy et al., 2002](https://cs.cornell.edu/courses/cs717/2001fa/papers/alvisi-survey.pdf)). Synchronous training gets this almost for free at step boundaries.
- **Frequency:** Young's rule $\tau \approx \sqrt{2\delta M}$ (checkpoint cost $\delta$, mean time to interrupt $M$) and Daly's higher-order version set the interval. The minimum overhead is about $\sqrt{2\delta/M}$, so as clusters grow and $M$ shrinks, $\delta$ must shrink with it.
- **Making it cheap:** copy state off the GPU first and write it in the background (two-stage, asynchronous), keep recent copies in local and peer memory (multi-level, in-memory), store shards with global offsets so a restart can use a different parallel layout (reshardable), and save fewer bytes (differential, quantized, sparse).
- **Now (Nov 2026):** async plus in-memory multi-tier checkpointing is standard practice (PyTorch DCP, Megatron, Google's multi-tier checkpointing), GPU processes can be checkpointed transparently with CRIU and NVIDIA's cuda-checkpoint, and research has moved to mixture-of-experts checkpoints, failure-domain-aware tiers, and recovering in place without rolling back at all.

## ***The Problem***
---
*At large scale a failure is not an exception, it is a schedule. Without checkpoints every failure throws away all the work since the job started; with naive checkpoints the saving itself eats the machine.*

A job's mean time to interrupt falls roughly in proportion to how many components it uses. Llama 3 405B's pretraining on up to 16K H100s saw 419 unexpected interruptions in a 54-day snapshot, about one every 3 hours ([Llama 3 paper](https://arxiv.org/pdf/2407.21783)). [[GPU Fault Tolerance in Production]] works the same arithmetic from per-GPU failure rates, and [[GPU Cluster Infrastructure]] shows why one failure stops a synchronous job.

A checkpoint has to solve three problems at once:

| Problem | Why it is hard | Where this note covers it |
|---|---|---|
| **Consistency** | Each process saves its own state, but messages in flight belong to no one's state | [[#Consistent Cuts and the Recovery Line]] |
| **Cost** | Saving terabytes stalls the computation, and the shared storage behind it is far slower than the machines writing to it | [[#The Interval Math]], [[#Two-Stage and Asynchronous Saves]] |
| **Restartability** | The restarted job may run on different machines, a different count of them, or a different parallel layout | [[#Sharded and Reshardable Formats]] |

*Worked example of the bytes.* Mixed-precision Adam keeps 16 bytes of model state per parameter: 2 for 16-bit weights, 2 for 16-bit gradients and 12 for the 32-bit master weights, momentum and variance ([ZeRO, Rajbhandari et al.](https://arxiv.org/pdf/1910.02054)). A checkpoint skips the gradients, so about 14 bytes per parameter. For a 70B-parameter model that is about $70 \times 10^9 \times 14 \approx 980$ GB. At the 20 Gbps (2.5 GB/s) aggregate that Gemini's authors measured for their shared-file-system baseline, one save takes about 390 s ([Wang et al., SOSP 2023](https://cdn.amazon.science/29/31/6523473f48e4af52252bac56ef51/gemini-fast-failure-recovery-in-distributed-training-with-in-memory-checkpoints.pdf)). At Llama 3's roughly 2 TB/s Tectonic throughput ([Llama 3 paper](https://arxiv.org/pdf/2407.21783)) it is under a second of pure transfer. Which of those two worlds you live in decides everything else.

## ***Foundations***
---
*Four ideas carry the rest: what makes a set of saves consistent, the four families of protocols that guarantee it, the arithmetic that sets the interval, and what "state" has to include.*

### Consistent Cuts and the Recovery Line

*A distributed checkpoint is a cut through every process's timeline. It is usable only if it could have happened in a real run: no message may be received inside the cut but sent outside it.*

The rollback-recovery survey defines a consistent global state as "one that may occur during a failure-free, correct execution", and the newest consistent set of saved checkpoints as the *recovery line* ([Elnozahy, Alvisi, Wang and Johnson, ACM Computing Surveys, 2002](https://cs.cornell.edu/courses/cs717/2001fa/papers/alvisi-survey.pdf)). With $C_i$ the checkpoint of process $i$:

$$
\text{consistent}(C_1,\dots,C_n) \iff \forall\, m:\ \text{recv}(m) \in C_j \Rightarrow \text{send}(m) \in C_i
$$

*In plain English:* if a checkpoint remembers getting a message, the sender's checkpoint must remember sending it. A message that breaks this is an *orphan*: after restart the receiver acts on something the sender will send again, or never. The reverse case (sent before the cut, received after) is fine as long as the message is saved as *channel state* or re-sent.

*Worked example (3 processes).* P1 checkpoints at its event 5, then sends $m$ to P2. P2 receives $m$ at event 7, then checkpoints at event 8. P3 checkpoints at event 4. The cut $\{P1@5, P2@8, P3@4\}$ is inconsistent: P2's save contains $m$'s receipt, P1's does not contain the send. Rolling back to it, P1 will send $m$ again and P2 will see it twice. To fix it, either P2 falls back to a checkpoint before event 7, or P1 takes a new one after the send. If P2's earlier checkpoint is itself inconsistent with someone else, the rollback cascades: the survey's *domino effect*, which can roll the system "back to the beginning of the computation".

Chandy and Lamport's algorithm builds a consistent cut on the fly over FIFO channels: a process records its state, then sends a marker on every outgoing channel "before p sends further messages along c"; a process that receives a marker for the first time records its state, and each channel's state is the messages that arrive between a process's own record and that channel's marker ([Chandy and Lamport, ACM TOCS, 1985](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf)). Their image is a group of photographers piecing together a panoramic scene of migrating birds without disturbing them. The algorithm and its descendants get their own note in [[Distributed Snapshots]]; [[Time and Clocks]] has the happens-before relation it rests on, and [[Stream Processing#Checkpoints: Aligned and Unaligned|Stream Processing]] shows the barrier version Flink runs today.

### Four Ways to Get a Consistent Restart

*Either coordinate the saves so they are consistent by construction, let processes save freely and repair consistency later, or log enough nondeterminism to replay a single process forward.*

| Family | How it gets consistency | Cost | Where it lives |
|---|---|---|---|
| **Coordinated** | All processes save together (a barrier, or markers) so the set is consistent by construction | One global pause or marker wave per checkpoint; all roll back together | MPI checkpoint libraries, SCR, every large training framework, Flink |
| **Uncoordinated** | Each process saves when it likes; recovery searches for a recovery line | Domino effect, and old checkpoints must be kept and garbage-collected | Mostly a cautionary tale |
| **Communication-induced** | Processes save independently but are *forced* to take extra checkpoints when a message would create a bad pattern | Avoids dominoes, but the survey finds it "does not scale well as the number of processes increases" | Research |
| **Message logging** | Log every nondeterministic event (message receipts) so a failed process alone replays forward to the same state | Logging on the failure-free path; needs the *piecewise deterministic* assumption that all nondeterminism can be identified | Pessimistic logging in commercial systems; MoEvement's upstream logging (below) |

The survey's verdict: coordinated checkpointing is "superior to uncoordinated checkpointing when all aspects are considered on the balance", and "all commercial implementations of message logging use pessimistic logging because it simplifies recovery" ([Elnozahy et al.](https://cs.cornell.edu/courses/cs717/2001fa/papers/alvisi-survey.pdf)). It also names the *output commit problem*: before a system sends something to the outside world, which cannot be rolled back, it must make sure the state that produced the output will survive any later failure. Exactly-once sinks in [[Stream Processing]] and fsync-before-ack in [[Write-Ahead Logging]] are the same problem.

### The Interval Math

*Checkpoint too often and you spend your time saving; too rarely and each failure throws away a lot. The optimum balances the two, and its shape explains why big clusters need fast checkpoints.*

With checkpoint cost $\delta$, mean time to interrupt $M$, and interval $\tau$ of useful work between checkpoints, the fraction of time wasted is about the saving overhead plus, per failure, half an interval of lost work:

$$
W(\tau) \approx \frac{\delta}{\tau} + \frac{\tau}{2M} + \frac{R}{M}, \qquad \tau^*_{\text{Young}} = \sqrt{2\delta M}, \qquad W(\tau^*) \approx \sqrt{\frac{2\delta}{M}} + \frac{R}{M}
$$

where $R$ is restart time. Young derived the first-order optimum in 1974; his own example, a 15 s save with 14.72 hours between failures, gives about 21 minutes ([Young, CACM 17(9)](https://graal.ens-lyon.fr/~abenoit/CR02/papers/young.pdf)). Daly's higher-order estimate, for $\delta < 2M$, is

$$
\tau^*_{\text{Daly}} = \sqrt{2\delta M}\left[1 + \frac{1}{3}\left(\frac{\delta}{2M}\right)^{1/2} + \frac{1}{9}\left(\frac{\delta}{2M}\right)\right] - \delta
$$

and $\tau^* = M$ when $\delta \geq 2M$ ([Daly, Future Generation Computer Systems, 2006](https://graal.ens-lyon.fr/~abenoit/CR02/papers/daly.pdf)). Daly reports the three-term formula keeps total run time within about 0.2% of the exact optimum, and that restart time $R$ "has disappeared from the solution for the optimum": it raises total time but does not move the best interval.

*In plain English:* the best interval grows with the square root of both the checkpoint cost and the time between failures, and at the best interval the two kinds of waste are equal. Young's rule is accurate when checkpoints are much shorter than the time between failures; Daly's correction matters when they are not.

*Worked example.* $\delta = 60$ s, $M = 4$ h $= 14{,}400$ s. Young: $\tau^* = \sqrt{2 \cdot 60 \cdot 14{,}400} \approx 1{,}314$ s (about 22 min). Daly: $\delta/2M \approx 0.00208$, so $\tau^* \approx 1{,}314 \times (1 + 0.0152 + 0.0002) - 60 \approx 1{,}275$ s (about 21 min). Minimum waste $\approx \sqrt{120/14{,}400} \approx 9.1\%$, plus $R/M$ (a 10-minute restart adds another 4.2%).

**Why scale hurts.** $M$ falls as $1/N$ with the number of machines, so the minimum waste grows as $\sqrt{N}$ at fixed $\delta$. Quadruple the cluster from the example above, so $M = 1$ h: waste becomes $\sqrt{120/3{,}600} \approx 18.3\%$. Getting back to 9.1% needs $\delta = 15$ s, a 4x faster checkpoint. Meta's reliability study puts the same point in production terms: a roughly 12,000-GPU run needs either about one failure per 1,000 node-days or roughly 10-second checkpoint writes to reach an effective training time ratio of 0.9 ([Kokolis et al., 2025](https://arxiv.org/html/2410.21680v2)). [[GPU Cluster Infrastructure#Checkpointing|GPU Cluster Infrastructure]] works the Llama 3 version (150 s vs 6 s checkpoints) and [[GPU Fault Tolerance in Production]] the per-GPU-MTTF version.

### What Counts as State

*A checkpoint must hold everything the restarted computation reads, not just the obvious data. Two schools differ on who decides what that is: the application, or the operating system.*

| Approach | What is saved | Strength | Weakness |
|---|---|---|---|
| **Application-level** | What the program says matters: for training, weights, optimizer state, learning-rate schedule, step count, RNG states and the data loader's position | Small, portable across machines and parallel layouts | Every program must get it right; a forgotten RNG or data cursor means silent divergence after restart |
| **System-level (transparent)** | The whole process: memory, registers, file descriptors, sockets, and now GPU memory | No application changes; can migrate any process | Large, tied to the same software and often the same hardware |

The data loader matters more than it looks: CheckFreq added a resumable iterator that reseeds its shuffle each epoch so that training "resumes without repeating or skipping data" ([Mohan et al., FAST 2021](https://www.cs.utexas.edu/~vijay/papers/fast21-checkfreq.pdf)).

## ***How We Got Here***
---
*The theory was finished by the mid-2000s in HPC: consistent cuts, protocol families, interval math, multi-level storage. Deep learning rediscovered every piece after 2020, when training jobs became the largest synchronous programs ever run.*

```mermaid
timeline
    title Checkpointing milestones
    1974 : Young's first-order optimum interval
    1985 : Chandy-Lamport distributed snapshots
    2002 : Rollback-recovery survey (Elnozahy et al.)
    2006 : Daly's higher-order interval
    2010 : SCR multi-level checkpointing (LLNL)
    2021 : CheckFreq, iteration-level DNN checkpoints
    2022 : Check-N-Run, differential and quantized
    2023 : Gemini in-memory checkpoints
    2024 : PyTorch DCP async save
    2025 : ByteCheckpoint, CRIUgpu, Google multi-tier
    2026 : MoEvement, TierCheck, Leto in-place recovery
```

**HPC era (1974 to 2010).** Young's paper was about restart dumps for long batch jobs; the problem got sharper as supercomputers grew. Chandy and Lamport gave the consistency definition in 1985, and by 2002 the rollback-recovery survey had classified the whole design space. Daly (Los Alamos) refined the interval math for petascale machines. LLNL's Scalable Checkpoint/Restart (SCR) library then attacked the cost: writing to node-local RAM, flash or disk plus cheap redundancy was "100x-1000x faster than the parallel file system", protected against 85% of observed failures, and improved machine efficiency by up to 35% ([Moody et al., LLNL-TR-440491, 2010](https://core.ac.uk/download/216338354.pdf)).

**Deep learning catches up (2020 to 2023).** Frameworks checkpointed at epoch boundaries, so an interruption could cost hours ([CheckFreq](https://www.cs.utexas.edu/~vijay/papers/fast21-checkfreq.pdf)). CheckFreq (FAST 2021) made checkpoints per iteration and two-phase. Check-N-Run (NSDI 2022) shrank recommendation-model checkpoints with differential saves and quantization ([Eisenman et al.](https://www.usenix.org/conference/nsdi22/presentation/eisenman)). Gemini (SOSP 2023) brought SCR's idea of peer memory to training ([Wang et al.](https://cdn.amazon.science/29/31/6523473f48e4af52252bac56ef51/gemini-fast-failure-recovery-in-distributed-training-with-in-memory-checkpoints.pdf)).

**Production at frontier scale (2024 on).** PyTorch shipped asynchronous distributed checkpointing ([PyTorch, 2024](https://pytorch.org/blog/reducing-checkpointing-times/)), ByteDance published reshardable checkpoints (ByteCheckpoint, NSDI 2025), NVIDIA's cuda-checkpoint made GPU processes checkpointable by CRIU ([Stoyanov et al., 2025](https://arxiv.org/html/2502.16631v1)), and Google packaged multi-tier checkpointing as a managed service ([Google Cloud, Jun 2025](https://cloud.google.com/blog/products/ai-machine-learning/using-multi-tier-checkpointing-for-large-ai-training-jobs)). In parallel, fault-tolerant collectives started to make some failures survivable without any rollback ([[Collective Communication#When a Rank Fails or Slows Down|Collective Communication]]).

## ***How It Works***
---
*A modern training checkpoint is coordinated at a step boundary, copied off the GPU in seconds, replicated into peer memory, flushed to durable storage in the background, and written in a format that does not care how the job was parallelized.*

### Coordinated Checkpoints in Synchronous Training

*Synchronous data-parallel training already has a global barrier every step: the gradient all-reduce. Saving right after the optimizer update gives a consistent cut with no marker protocol.*

After the optimizer step, every rank holds the same step number, no gradients are in flight, and no rank has started the next step's collectives. So the set of per-rank saves at step $k$ is consistent by construction: there is no channel state to record, which is the case Chandy-Lamport reduces to when every channel is empty. Pipeline parallelism has activations in flight *within* a step, but they are discarded and recomputed after a restart, so the boundary is still the step.

What must not happen is a torn checkpoint: some ranks saved step $k$ and others step $k-1$. Frameworks prevent it the database way, by writing all shards and then committing a single metadata record that names them (PyTorch DCP's `.metadata`, Megatron's `metadata.json`; see [[#Sharded and Reshardable Formats]]). A checkpoint without its metadata is not a checkpoint. This is the same "write data, then flip the pointer" commit pattern as [[Lakehouse Table Formats]] and [[Database Branching and Zero-Copy Clones]].

### Two-Stage and Asynchronous Saves

*Split a save into a fast copy that pauses training and a slow write that does not. The pause sets the checkpoint's real cost; the slow write only has to finish before the next one starts.*

CheckFreq's `snapshot()` copies model state into memory and `persist()` writes that copy to storage and calls fsync, both overlapped with compute. The snapshot must finish before the next weight update, since "This tight coupling is required to ensure a consistent snapshot", and at most one checkpoint is in progress, so a failure rolls back at most one checkpoint. CheckFreq profiles the first iterations and picks the interval that keeps overhead under a user bound; it measured under about 3.5% overhead where synchronous checkpointing at the same frequency cost 17% to 73%, and cut ResNext101 recovery on a V100 from about 2 hours to 32 seconds ([Mohan et al., FAST 2021](https://www.cs.utexas.edu/~vijay/papers/fast21-checkfreq.pdf)).

```mermaid
sequenceDiagram
    participant G as GPU (training)
    participant H as Host memory
    participant P as Peer host
    participant S as Durable store
    Note over G: step k: forward, backward, optimizer update
    G->>H: snapshot: device-to-host copy of shards (the only stall)
    Note over G: step k+1 starts
    H->>P: replicate to a peer (in-memory tier)
    H->>S: persist shards in the background
    S-->>H: all shards durable
    H->>S: commit metadata for step k
    Note over S: checkpoint k now restorable from storage
```

PyTorch's Distributed Checkpoint (DCP) `async_save` works this way: it "first copying models into internal CPU-buffers", then writes in the background, returning a future, and recommends one asynchronous request at a time; it costs host memory of about checkpoint size per rank times ranks per host, and a pinned staging buffer can be kept between saves to speed up the copy ([PyTorch recipe](https://docs.pytorch.org/tutorials/recipes/distributed_async_checkpoint_recipe.html)). Since PyTorch 2.9 a `DefaultStager` moves even the device-to-host copy to a background thread so it overlaps the next step's forward and backward pass (same source). PyTorch measured async saves cutting a 7B model's checkpoint downtime from 148.8 s to 6.3 s, 23.62x faster ([PyTorch, Jun 2024](https://pytorch.org/blog/reducing-checkpointing-times/)).

**How async changes the math.** Our reading of the two sources above (not a published formula): with stall $s$ and background persist time $p$, the cost term in Young's rule becomes $s$, so $\tau^* \approx \sqrt{2sM}$, subject to $\tau \geq p$ because only one save is in flight, and a failure during persistence loses up to one extra interval. *Worked example:* $s = 6$ s, $M = 4$ h: $\tau^* \approx \sqrt{2 \cdot 6 \cdot 14{,}400} \approx 416$ s (about 7 min) and waste $\approx \sqrt{12/14{,}400} \approx 2.9\%$, against 9.1% for the 60 s blocking save. If the background write takes 120 s, $416 \geq 120$, so the constraint does not bind.

### Multi-Level and In-Memory Checkpoints

*Most failures take out one machine, not the whole cluster. So keep frequent copies close (own memory, a peer's memory) and occasional copies far (durable storage), and restore from the nearest copy that survived.*

SCR's levels show the pattern ([Moody et al., 2010](https://core.ac.uk/download/216338354.pdf)):

| SCR scheme | Where the copy lives | Survives |
|---|---|---|
| **LOCAL** | Node-local RAM disk, flash or disk, no redundancy | Process crash, software failure |
| **PARTNER** | Local storage plus a full copy on a partner node | Loss of one node (if its partner lives) |
| **XOR** | Local storage plus parity "similar to RAID-5" across a small set of nodes | Loss of one node per set, at a fraction of PARTNER's space |
| **Parallel file system** | Durable shared storage, written rarely | Anything short of losing the file system |

On 1,024 nodes running pF3D, a checkpoint to Lustre took 1,051 s at 2.1 GB/s; SCR's XOR scheme on RAM disk took 4.5 s at 483 GB/s, a 234x speedup (same source). The XOR scheme is single-parity [[Erasure Coding]]: *worked example*, a set of 4 nodes A, B, C, D each holds its own checkpoint plus a share of the parity $A \oplus B \oplus C \oplus D$; if B dies, $B = A \oplus C \oplus D \oplus (\text{parity})$ is rebuilt from the three survivors. Lose two nodes in one set and you fall back to the file system.

Training systems apply the same ladder, mapping each tier to a failure domain:

| System | Tiers | Reported result |
|---|---|---|
| **Gemini** (SOSP 2023) | CPU memory of the local machine and of peers, traffic interleaved with idle network time, plus remote storage | Checkpoint every iteration; recovery more than 13x faster; with 2 replicas, 93.3% chance of recovering from memory when 2 of 16 machines fail ([Wang et al.](https://cdn.amazon.science/29/31/6523473f48e4af52252bac56ef51/gemini-fast-failure-recovery-in-distributed-training-with-in-memory-checkpoints.pdf)) |
| **Google multi-tier checkpointing** (preview, Jun 2025) | Node RAM, then one or more peers ("near" peer in the same slice or superblock, "far" peer in another), then Cloud Storage | Restore "under a minute across a cluster with thousands of nodes" vs up to 30 minutes; goodput +6.59% on a 35K-chip TPU v5p job ([Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/using-multi-tier-checkpointing-for-large-ai-training-jobs)) |
| **TierCheck** (May 2026) | Local memory (software failures), peer memory in the same rack (node failures), NVMe-backed Lustre (rack failures); differential saves to the memory tiers, periodic base checkpoints migrated to storage | 62.8% to 82.7% less checkpointing overhead than CheckFreq and Gemini on 16 A800 GPUs ([Han et al.](https://arxiv.org/pdf/2605.17821)) |

Two rules make the ladder safe. Peers must be in *different* failure domains from the node they protect, which is the placement problem of [[Zonal Isolation and Cell-Based Architecture]] at rack scale (Google picks a "far" peer in another superblock for exactly this). And a volatile copy may be dropped only after a newer durable one commits: TierCheck's watermark reclamation purges memory copies only once the base checkpoint is durably committed ([Han et al.](https://arxiv.org/pdf/2605.17821)). The in-memory copies are [[Replication]] of training state; the durable copy usually lands in [[Object Storage]] or a distributed file system.

### Sharded and Reshardable Formats

*Each rank writes its own piece, tagged with where that piece sits in the full tensor. A restart with a different number of GPUs or a different parallel layout then reads the byte ranges it needs instead of the files it wrote.*

Megatron Core and NeMo wrap each local tensor in a `ShardedTensor` with global offsets, so the shards together describe one logical tensor; each data-parallel rank writes its own shard ("Fully Parallel Saving"), non-sharded objects go to `common.pt`, and `metadata.json` records backend and version. NeMo can "resume training from a checkpoint saved with different tensor and pipeline parallelism degrees"; making the distributed optimizer state fully reshardable across all dimensions is supported but "an order of magnitude slower" than the data-parallel-only format ([NVIDIA NeMo docs](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/checkpoints/dist_ckpt.html)). PyTorch DCP takes the same approach with a `.metadata` file and per-rank data files. ByteCheckpoint (NSDI 2025) generalizes it into a parallelism-agnostic representation resharded at load time, reporting 54.20x lower average runtime stalls and up to 9.96x faster saves and 8.80x faster loads than open-source baselines ([Wan et al.](https://www.usenix.org/conference/nsdi25/presentation/wan-borui)).

*Worked example (tensor-parallel 4 to 2).* A weight of shape $[8192, 8192]$ is split on rows across 4 ranks, so the shards cover rows 0-2047, 2048-4095, 4096-6143 and 6144-8191, each tagged with its offset. The job restarts with tensor parallelism 2: new rank 0 needs rows 0-4095 and reads old shards 0 and 1 whole; new rank 1 reads shards 2 and 3. Restart with 8 instead, and each new rank reads half of one old shard as a range read. Optimizer state is the hard case because ZeRO and FSDP flatten it into per-rank buffers whose boundaries ignore tensor boundaries, which is why the fully reshardable optimizer format is slower.

Resharding is what lets a job restart on fewer machines after a failure, or grow later, which is the bridge to elastic training ([[Elastic Training and Job Migration]], planned).

### Shrinking the Bytes

*Every byte not written is time not stalled. Systems save only what changed, save it at lower precision, or save different parts at different times.*

- **Differential.** Check-N-Run saves only the embedding rows modified since the last checkpoint (a small fraction per iteration in recommendation models) and quantizes them, cutting write bandwidth 6x to 17x and capacity 2.5x to 8x on production Facebook models ([Eisenman et al., NSDI 2022](https://www.usenix.org/conference/nsdi22/presentation/eisenman)).
- **Sparse, over several steps.** MoEvement (NSDI 2026) checkpoints mixture-of-experts models a subset of operators at a time across iterations, rebuilds a consistent dense checkpoint at recovery, and logs activations and gradients at pipeline-stage boundaries so only the affected data-parallel group rolls back: message logging, 24 years after the survey, inside a training job. It reports up to 4x less checkpoint overhead than MoC-System, up to 31x faster recovery than CheckFreq, and effective training time ratio of at least 0.94 with failures as often as every 10 minutes, where Gemini fell to 0.47 in the authors' motivating test ([Gandhi and Kozyrakis](https://www.usenix.org/system/files/nsdi26-gandhi.pdf)).
- **Compression.** GPU-side entropy coding shortens the copy off the device; see [[GPU Data Compression]].

### Transparent Process and Container Checkpoints

*CRIU checkpoints a Linux process from the outside. With NVIDIA's cuda-checkpoint, the GPU half of the process can now be saved too, which makes migrating or pausing a GPU job possible without touching its code.*

CRIUgpu extends CRIU (Checkpoint/Restore In Userspace) with GPU plugins. For NVIDIA, it calls cuda-checkpoint to *lock* the process (block CUDA driver calls, let pending work drain, with a 10 s default timeout), *checkpoint* (copy device memory to host and release the GPU), then freezes CPU threads with ptrace so CPU and GPU state land in one snapshot; restore rebuilds device memory, mappings and CUDA objects, then unlocks. It is upstream in CRIU 4.0 and integrated with Podman, and an AMD plugin uses the ROCm kernel driver interface ([Stoyanov et al., 2025](https://arxiv.org/html/2502.16631v1)).

The numbers show what transparency costs. Llama 3.1 8B on one H100 (54 GB of GPU memory, a 55.89 GB image) took 77.40 s to checkpoint and 38.83 s to restore, with GPU memory about 97% of the image. At the time of writing cuda-checkpoint did not support NCCL, so multi-node jobs were out of reach, and restore needed the same GPU type and order (same source). That makes it a tool for pausing, preempting and migrating single-node work (notebooks, inference servers, sandboxes; compare GKE Pod Snapshots in [[MicroVMs and Sandboxing]] and runtime snapshots in [[Checkpoint-Restore for Runtimes]]) rather than a replacement for application checkpoints in large training.

### Checkpoints Elsewhere in Distributed Systems

*The same idea, bounded replay from a saved state, shows up all over the vault under the same name.*

| Where | What the checkpoint bounds | Note |
|---|---|---|
| Database recovery | How much log must be replayed; fuzzy checkpoints avoid stopping transactions | [[Write-Ahead Logging#Checkpoints|Write-Ahead Logging]] |
| Consensus logs | How long the replicated log grows; a snapshot replaces the prefix, and laggards get `InstallSnapshot` | [[Raft#Log Compaction and Snapshots|Raft]] |
| Stream processing | How far sources rewind; barriers carry a consistent cut through the dataflow | [[Stream Processing#Checkpoints: Aligned and Unaligned|Stream Processing]] |
| Table formats | How many commit files a reader replays; a Parquet checkpoint folds the log | [[Lakehouse Table Formats]] |
| Durable workflows | Where a workflow resumes; each step's result is persisted | [[Durable Execution]] |

## ***Where It Is Now***
---
*As of November 2026: asynchronous, sharded, multi-tier checkpoints are the default in every major training stack, and the research question has shifted from "how do we checkpoint faster" to "how do we avoid rolling back at all".*

- **The production recipe is settled.** PyTorch DCP (async save, background staging since 2.9), Megatron Core and NeMo (fully parallel, reshardable `torch_dist` format) and Google's multi-tier checkpointing for JAX and PyTorch all implement the two-stage, multi-level, sharded design described above ([PyTorch recipe](https://docs.pytorch.org/tutorials/recipes/distributed_async_checkpoint_recipe.html); [NeMo docs](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/checkpoints/dist_ckpt.html); [Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/using-multi-tier-checkpointing-for-large-ai-training-jobs)).
- **Mixture-of-experts forced new designs.** MoE state is far larger per unit of compute, so frequent full checkpoints stall and infrequent ones recover slowly; MoEvement's sparse checkpoints plus upstream logging is the NSDI 2026 answer ([Gandhi and Kozyrakis](https://www.usenix.org/system/files/nsdi26-gandhi.pdf)).
- **Tiers follow failure domains.** TierCheck (May 2026) matches local memory, rack-peer memory and remote storage to software, node and rack failures, and reports recovery 3.6x to 6.9x faster for software failures and 1.3x to 2.5x for rack failures ([Han et al.](https://arxiv.org/pdf/2605.17821)).
- **Recovering without rolling back.** Many failures leave the GPUs usable; only the trainer process died. Leto (UT Austin, Sep 2026) keeps live model state in memory owned by a separate state manager, protected by two-tier erasure coding with parity in host memory, and lets a pre-initialized shadow trainer reattach to it; it recovers 3.6x to 6.5x faster than the best checkpointing baselines with one failure every 10 minutes on up to 72 A100s, at 0.6% fault-free overhead ([Kim et al.](https://arxiv.org/html/2610.00687)). At the collective layer, torchft trained through about 2,000 synthetic failures with checkpoints turned off by shrinking and regrowing replica groups ([PyTorch, 2025](https://pytorch.org/blog/fault-tolerant-llama-training-with-2000-synthetic-failures-every-15-seconds-and-no-checkpoints-on-crusoe-l40s/); [[Collective Communication]]). Checkpoints remain the backstop when a group cannot shrink and continue.
- **Checkpoints must be verified, not just written.** A checkpoint written from a silently corrupted replica preserves the corruption; see [[Silent Data Corruption]] for the weight-fingerprint checks that gate saves, and [[Fleet Health and Hardware Screening]] for keeping bad hosts out of the job in the first place.

## ***Trade-offs & Open Problems***
---
*Every speedup trades durability, memory or generality for stall time. The open problems are about state that grows faster than storage, failures that hit the checkpoint itself, and knowing when a checkpoint is good.*

| Choice | Gain | Cost |
|---|---|---|
| Async over blocking saves | Stall drops to the copy time | Host memory roughly equal to the checkpoint per rank; one more interval lost if a failure hits mid-persist |
| In-memory over durable | Saves and restores in seconds, so much shorter intervals | Correlated failures (a rack, a power event) can take out a node and its peer; needs a durable tier behind it |
| Reshardable over fixed layout | Restart on any shape, enables elasticity | Metadata and load-time work; fully reshardable optimizer state is much slower ([NeMo docs](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/checkpoints/dist_ckpt.html)) |
| Differential or sparse over full | Far fewer bytes per save | Restore must replay a chain or rebuild a dense state; periodic full bases still needed |
| Transparent over application-level | No code changes, works for any process | Large images, same-hardware restore, no multi-node NCCL support yet ([CRIUgpu](https://arxiv.org/html/2502.16631v1)) |
| Recover in place over roll back | No lost work for process-only failures | Only covers failures that leave hardware usable; more machinery to trust |

Open problems:

- **Interval math assumes memoryless, independent failures.** Young and Daly assume exponential inter-failure times. Real failures cluster (bad batches of hardware, correlated rack events), and the tier systems above assume failure domains are known. How to set intervals and peer placement for correlated, bursty failures is still mostly heuristic.
- **Checkpoint storms.** Thousands of GPUs pausing and writing at once create load spikes on storage and on the power grid: Llama 3's run saw job-wide power swings "on the order of tens of megawatts" from synchronized pauses such as checkpoints ([Llama 3 paper](https://arxiv.org/pdf/2407.21783)).
- **Is this checkpoint good?** A checkpoint can be complete, consistent and wrong (corrupted by SDC, or saved just before a loss spike). Deciding which checkpoint to restart from is an operational judgment more than a protocol.
- **Multi-datacenter jobs.** When a job spans sites, the durable tier is far away and the failure domains are huge; see [[Multi-Datacenter Training]].

## ***Resources***
---
*Start with Young and Daly for the math and the survey for the protocols; then CheckFreq, Gemini and the PyTorch DCP docs for the modern design.*

**Foundations**
- [A first order approximation to the optimum checkpoint interval](https://graal.ens-lyon.fr/~abenoit/CR02/papers/young.pdf): John W. Young, CACM 17(9), 1974.
- [Distributed Snapshots: Determining Global States of Distributed Systems](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf): K. M. Chandy and L. Lamport, ACM TOCS 3(1), 1985.
- [A Survey of Rollback-Recovery Protocols in Message-Passing Systems](https://cs.cornell.edu/courses/cs717/2001fa/papers/alvisi-survey.pdf): Elnozahy, Alvisi, Wang and Johnson, ACM Computing Surveys 34(3), 2002.
- [A higher order estimate of the optimum checkpoint interval for restart dumps](https://graal.ens-lyon.fr/~abenoit/CR02/papers/daly.pdf): J. T. Daly, Future Generation Computer Systems 22, 2006.
- [Detailed Modeling, Design, and Evaluation of a Scalable Multi-level Checkpointing System](https://core.ac.uk/download/216338354.pdf): Moody, Bronevetsky, Mohror and de Supinski, LLNL, 2010 (SCR).

**Training systems**
- [CheckFreq: Frequent, Fine-Grained DNN Checkpointing](https://www.cs.utexas.edu/~vijay/papers/fast21-checkfreq.pdf): Mohan, Phanishayee and Chidambaram, FAST 2021.
- [Check-N-Run](https://www.usenix.org/conference/nsdi22/presentation/eisenman): Eisenman et al., NSDI 2022.
- [ZeRO: Memory Optimizations Toward Training Trillion Parameter Models](https://arxiv.org/pdf/1910.02054): Rajbhandari et al., SC 2020. The 16-bytes-per-parameter accounting.
- [Gemini: Fast Failure Recovery in Distributed Training with In-Memory Checkpoints](https://cdn.amazon.science/29/31/6523473f48e4af52252bac56ef51/gemini-fast-failure-recovery-in-distributed-training-with-in-memory-checkpoints.pdf): Wang et al., SOSP 2023.
- [ByteCheckpoint](https://www.usenix.org/conference/nsdi25/presentation/wan-borui): Wan et al., NSDI 2025.
- [MoEvement](https://www.usenix.org/system/files/nsdi26-gandhi.pdf): Gandhi and Kozyrakis, NSDI 2026.
- [TierCheck](https://arxiv.org/pdf/2605.17821): Han et al., arXiv, May 2026.
- [Leto: Fast In-Place Recovery for LLM Training on Surviving Hardware](https://arxiv.org/html/2610.00687): Kim, Kim and Kim, arXiv, Sep 2026.

**Production docs and posts**
- [Reducing Model Checkpointing Times by Over 10x with PyTorch Distributed Asynchronous Checkpointing](https://pytorch.org/blog/reducing-checkpointing-times/): PyTorch blog, 2024.
- [Asynchronous Saving with Distributed Checkpoint (DCP)](https://docs.pytorch.org/tutorials/recipes/distributed_async_checkpoint_recipe.html): PyTorch recipe.
- [NeMo Distributed Checkpoint User Guide](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/checkpoints/dist_ckpt.html): NVIDIA.
- [Using multi-tier checkpointing for large AI training jobs](https://cloud.google.com/blog/products/ai-machine-learning/using-multi-tier-checkpointing-for-large-ai-training-jobs): Google Cloud, Jun 2025.
- [CRIUgpu: Transparent Checkpointing of GPU-Accelerated Workloads](https://arxiv.org/html/2502.16631v1): Stoyanov et al., 2025.
- [Revisiting Reliability in Large-Scale Machine Learning Research Clusters](https://arxiv.org/html/2410.21680v2): Kokolis et al. (Meta), 2025.
- [The Llama 3 Herd of Models](https://arxiv.org/pdf/2407.21783): Meta, 2024. Failure counts and checkpoint storage at 16K GPUs.

## Related Notes

- [[GPU Cluster Infrastructure]] — The cluster these checkpoints protect, with the Llama 3 interval example.
- [[GPU Fault Tolerance in Production]] — Per-GPU failure rates that set $M$.
- [[Distributed Training]] — Parallelism strategies that decide how state is sharded.
- [[Collective Communication]] — Shrink-and-continue recovery that avoids rollbacks.
- [[Distributed Snapshots]] — Chandy-Lamport and its descendants in depth: the reachability guarantee, non-FIFO algorithms, the lattice of consistent states, timestamp snapshots.
- [[Stream Processing]] — Barrier checkpoints in dataflow engines.
- [[Write-Ahead Logging]] — Fuzzy checkpoints and bounded log replay in databases.
- [[Raft]] — Snapshots for log compaction.
- [[Replication]] — In-memory peer copies are replication of training state.
- [[Erasure Coding]] — XOR and erasure-coded checkpoint redundancy.
- [[Object Storage]] — Where durable checkpoints usually land.
- [[Silent Data Corruption]] — Why a checkpoint must be verified before it is trusted.
- [[Fleet Health and Hardware Screening]] — Keeping failing hosts out of the job.
- [[Gray and Fail-Slow Failures]] — Slow nodes that also slow checkpoints.
- [[Time and Clocks]] — Happens-before, the basis of consistent cuts.
- [[Elastic Training and Job Migration]] — Planned: restarting on a different shape.
- [[GPU Data Compression]] — Compressing checkpoint bytes on the GPU.
- [[Streaming State Stores]] — Checkpointing stream operator state: incremental uploads, changelogs and checkpoints as metadata.
- [[MicroVMs and Sandboxing]] — Snapshotting sandboxes and pods.
