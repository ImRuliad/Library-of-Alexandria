---
tags:
  - gpu-programming
  - tools
  - jit
  - kernel-cache
  - deployment
  - cold-start
  - triton
  - torch-compile
  - supply-chain-security
status: complete
sources:
  - https://docs.pytorch.org/tutorials/recipes/torch_compile_caching_tutorial.html
  - https://docs.pytorch.org/tutorials/recipes/torch_compile_caching_configuration_tutorial.html
  - https://docs.pytorch.org/docs/main/generated/torch.compiler.save_cache_artifacts.html
  - https://docs.pytorch.org/docs/main/user_guide/torch_compiler/torch.compiler_aot_compile.html
  - https://dev-discuss.pytorch.org/t/how-to-bring-compile-time-down-to-zero-our-plans-and-direction-may-14th-edition/2089
  - https://vllm.ai/blog/torch-compile
  - https://discuss.vllm.ai/t/does-setting-triton-cache-dir-break-the-bundled-aot-static-autotuner-cubin-restore/2965
  - https://lmsysorg.mintlify.app/docs/references/environment_variables
  - https://cdn.jsdelivr.net/gh/flashinfer-ai/flashinfer@main/README.md
  - https://docs.jax.dev/en/latest/persistent_compilation_cache.html
  - https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/engine-compatibility.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html
  - https://next.redhat.com/2025/05/16/understanding-triton-cache-optimizing-gpu-kernel-compilation/
  - https://next.redhat.com/2026/01/29/skip-the-jitters-fast-trusted-model-kernels-with-oci-caching/
  - https://next.redhat.com/2026/02/05/protecting-triton-kernel-deployments-with-cryptographic-signatures
  - https://pkg.go.dev/github.com/redhat-et/GKM/mcv
  - https://developers.redhat.com/index%2Ephp/articles/2026/05/20/what-gpu-kernels-mean-your-distributed-inference
  - https://huggingface.co/docs/kernels/v0.16.0/why_kernels
  - https://huggingface.co/docs/kernels/v0.16.0/locking
  - https://huggingface.co/docs/kernels/en/builder/security.md
  - https://docs.baseten.co/development/model/torch-compile-cache
  - https://modal.com/blog/gpu-mem-snapshots
  - https://developer.nvidia.com/blog/start-and-restore-gpu-workloads-in-seconds-with-nvidia-snapshot
  - https://feedly.com/cve/CVE-2026-123974
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Which Caches a GPU Process Fills|Which Caches a GPU Process Fills]]
    - [[#What a Cache Entry Is Tied To|What a Cache Entry Is Tied To]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Cost Model|The Cost Model]]
    - [[#Six Ways to Skip the Cold Compile|Six Ways to Skip the Cold Compile]]
    - [[#Prewarming - Make Every Kernel Compile Once|Prewarming - Make Every Kernel Compile Once]]
    - [[#Shipping PyTorch Caches with Mega-Cache|Shipping PyTorch Caches with Mega-Cache]]
    - [[#Caches as OCI Artifacts|Caches as OCI Artifacts]]
    - [[#Keys Across a Heterogeneous Fleet|Keys Across a Heterogeneous Fleet]]
    - [[#Poisoning, Permissions and Signing|Poisoning, Permissions and Signing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*JIT-heavy GPU stacks (Triton, `torch.compile`, NVRTC libraries, DeepGEMM, FlashInfer, XLA) compile kernels the first time a process needs them, which turns every new replica into minutes of compiling. The fix is to compile once per hardware target, ship the result with the deployment, and treat it as signed code rather than a scratch directory.*

- **The cost is real.** SGLang's own docs say DeepGEMM precompilation takes about 30 minutes unless you opt into a reduced "fast warmup" (under 3 minutes) ([SGLang env vars](https://lmsysorg.mintlify.app/docs/references/environment_variables)). Red Hat measured a Llama-3.1-8B vLLM pod starting in 112 s cold versus about 62 s with a shipped cache ([Red Hat, Jan 2026](https://next.redhat.com/2026/01/29/skip-the-jitters-fast-trusted-model-kernels-with-oci-caching/)).
- **Six ways out:** prewarm at build time, bake the cache into the image, mount a shared or remote cache, ship the cache as a versioned OCI artifact per hardware target, replace the JIT with prebuilt binaries (FlashInfer's kernel wheels, Hugging Face Kernels), or snapshot the whole warmed process (Modal, NVIDIA Snapshot).
- **Keys decide reuse.** Every cache is tied to some mix of GPU architecture, driver, compiler and framework versions, and the model's shapes. A heterogeneous fleet needs one artifact per combination, and a key that misses an input silently serves stale code.
- **A cache is code.** JAX's docs say anyone who can write the cache directory "can effectively run code on your machine"; Triton loads cache entries with "a simple signature + arguments match without any additional checks" ([JAX](https://docs.jax.dev/en/latest/persistent_compilation_cache.html), [Red Hat, Feb 2026](https://next.redhat.com/2026/02/05/protecting-triton-kernel-deployments-with-cryptographic-signatures)). Sign artifacts, mount them read-only, and keep them per application.
- **Where it is now (Dec 2026):** PyTorch has portable Mega-Cache bundles and an experimental `aot_compile`; FlashInfer installs prebuilt kernels with `flashinfer download-kernels`; Red Hat's MCV/GKM distribute signed Triton and vLLM caches to Kubernetes nodes; NVIDIA Snapshot (Nov 2026) restores whole warmed inference workers 8× to 36× faster than a cold start.

## ***The Problem***

---

*A JIT compiler moves compile time from the developer's machine to the first run in production. That is fine on a laptop and expensive on a fleet, because every autoscaled replica, restarted pod and new node pays it again.*

The [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches|runtime compilation note]] covers how a single process caches its kernels. This note is about what happens when that process runs on hundreds of short-lived machines:

| Symptom | Cause | Who pays |
|---|---|---|
| A new replica takes minutes before serving | Cold caches: Triton, Inductor, DeepGEMM, driver PTX JIT all compile on first use | Users waiting on autoscaling; GPUs idling while CPUs compile |
| Every pod restart is slow again | The cache lived in the container's writable layer or `/tmp` and was thrown away ([[Deploying CUDA in Containers and Clusters#Persisting the Compute Cache|Containers]]) | Every rollout |
| Warm on one node, cold on another | Cache was per node, or keyed on a GPU or driver the new node doesn't have | Mixed fleets |
| Latency spikes after start | Lazy loading and lazy JIT: a kernel compiles the first time a new shape or batch size appears, in the middle of a request | Tail latency (see [[GEMM Autotuning and Kernel Selection]]) |
| Wrong or crashing kernels after an upgrade | The cache key missed a header, flag or library version, so an old binary was served | Correctness |
| Someone else's kernel runs in your process | Shared, writable cache directory | Security |

Serving makes this worse than training. A training job starts once and runs for days, so a 20-minute compile is noise. An inference service scales with traffic, and Red Hat's distributed-inference write-up sets a goal of adding decode replicas "in under ten seconds" while noting that JIT cost is paid "on every pod startup, on every node" ([Red Hat Developer, May 2026](https://developers.redhat.com/index%2Ephp/articles/2026/05/20/what-gpu-kernels-mean-your-distributed-inference)).

## ***Foundations***

---

*A GPU inference process fills several independent caches, each with its own directory, key and lifetime. Prewarming works only if you know all of them and what each entry is tied to.*

### Which Caches a GPU Process Fills

| Cache | What it holds | Default location | Override |
|---|---|---|---|
| CUDA driver compute cache | SASS the driver JIT-compiled from PTX | `~/.nv/ComputeCache` on Linux, 1 GiB default size | `CUDA_CACHE_PATH`, `CUDA_CACHE_MAXSIZE`, `CUDA_CACHE_DISABLE` ([CUDA 13.4 env vars](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)) |
| Triton cache | Per-kernel `.ttir`, `.ttgir`, `.llir`, `.ptx`, `.cubin` (or `.amdgcn`, `.hsaco`) and `.json` metadata, one directory per key | `~/.triton/cache` | `TRITON_CACHE_DIR`; `TRITON_CACHE_MANAGER` for a custom manager; `TRITON_STORE_BINARY_ONLY=1` keeps only binaries and metadata ([Red Hat, May 2025](https://next.redhat.com/2025/05/16/understanding-triton-cache-optimizing-gpu-kernel-compilation/)) |
| Inductor caches (`torch.compile`) | FX graph cache, AOTAutograd cache, PGO (dynamic-shape decisions), autotuning results, and Triton kernels | `/tmp/torchinductor_<user>`; Inductor points Triton's cache there too | `TORCHINDUCTOR_CACHE_DIR`; remote Redis caches via `TORCHINDUCTOR_FX_GRAPH_REMOTE_CACHE`, `TORCHINDUCTOR_AUTOTUNE_REMOTE_CACHE`, `TORCHINDUCTOR_REDIS_HOST/PORT` ([PyTorch caching config](https://docs.pytorch.org/tutorials/recipes/torch_compile_caching_configuration_tutorial.html)) |
| vLLM compile cache | FX graphs and Triton kernels from vLLM's `torch.compile` path | `~/.cache/vllm/torch_compile_cache` | `VLLM_DISABLE_COMPILE_CACHE=1` ([vLLM blog, Aug 2025](https://vllm.ai/blog/torch-compile)) |
| SGLang caches | Triton, Inductor, FlashInfer, CUDA driver and DeepGEMM caches under one root | `~/.cache/sglang` (DeepGEMM in `deep_gemm/` under it) | `SGLANG_CACHE_DIR`, `SGLANG_DG_CACHE_DIR` ([SGLang env vars](https://lmsysorg.mintlify.app/docs/references/environment_variables)) |
| NVRTC library caches | Cubins from CuPy, Jiterator, cuDF, `cuda.core`, Numba, CuTe DSL | Various, see [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches#How Real Libraries Cache|Runtime Compilation]] | Per library |
| JAX / XLA persistent cache | Compiled XLA executables, plus per-fusion autotune results | Off until set | `jax_compilation_cache_dir`, local path or `gs://` ([JAX](https://docs.jax.dev/en/latest/persistent_compilation_cache.html)) |
| TensorRT engines and timing caches | A whole optimized network plan; tactic timings | Wherever the app saves them | Builder config ([TensorRT 11.4](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/engine-compatibility.html)) |

In plain English: a single `vllm serve` can write to four or five of these at once. Prewarming one of them and forgetting the others still leaves a cold start.

### What a Cache Entry Is Tied To

Each cache key includes some of the inputs below. An entry is reusable only on a machine where every input it covers is the same.

| Input | Driver compute cache | Triton | Inductor / Mega-Cache | JAX | TensorRT engine |
|---|---|---|---|---|---|
| GPU architecture | Yes | Yes (backend hash: platform, arch, warp size) | Yes (same GPU required) | GPU name string | Compute capability, unless a hardware-compatibility level is set |
| Driver version | Yes, wiped on driver upgrade ([[CUDA Binary Compatibility and Fatbins#JIT and the Compute Cache|Fatbins]]) | No | No | No | No |
| Compiler / framework version | Driver's JIT | Triton install hash | Same PyTorch and Triton version | jaxlib version, XLA flags | Same TensorRT version, unless version-compatible |
| Source and options | PTX | Kernel name, signature, constexprs, `num_warps`, cache-invalidating env vars | Graph, config | Unoptimized HLO, device count and topology | The network |

Sources: [Red Hat Triton cache](https://next.redhat.com/2025/05/16/understanding-triton-cache-optimizing-gpu-kernel-compilation/), [PyTorch caching tutorial](https://docs.pytorch.org/tutorials/recipes/torch_compile_caching_tutorial.html), [JAX](https://docs.jax.dev/en/latest/persistent_compilation_cache.html), [TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/engine-compatibility.html).

Two consequences follow. A cubin cache (Triton, NVRTC libraries) survives driver upgrades, while the driver's PTX cache does not. And a TensorRT engine can be made portable on purpose: `kAMPERE_PLUS` builds one engine for Ampere and newer at some cost in speed, and `kSAME_COMPUTE_CAPABILITY` ties it to one compute capability but allows FP8 and FP4 ([TensorRT 11.4](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/engine-compatibility.html)). The general theory of keys is in [[Persistent Compiler Caches]].

## ***How We Got Here***

---

*Caching started as a per-machine convenience inside each compiler. As JIT moved to the centre of serving stacks, it grew remote backends, portable bundles, prebuilt binary distributions and finally whole-process snapshots.*

```mermaid
timeline
    title Kernel caches, from scratch dirs to shipped artifacts
    2013 : CUDA driver compute cache documented as auto-invalidated on driver upgrade
    Early 2020s : Triton cache in ~/.triton/cache : torch.compile Inductor caches in /tmp : JAX persistent compilation cache
    2024 : PyTorch remote Redis caches for FX graphs and autotuning, still in progress (May 2024)
    2025 : PyTorch Mega-Cache portable bundles : vLLM compile cache shared across machines : Modal GPU memory snapshots (Jul)
    2026 : Red Hat MCV ships Triton and vLLM caches as signed OCI images (Jan) : signed Triton cache entries (Feb) : FlashInfer download-kernels : NVIDIA Snapshot for Kubernetes (Nov)
```

- **2024.** The PyTorch team's compile-time plan named the problem: remote caches had to produce artifacts that are "portable across platforms", and keys had to capture the compiler version, GPU capabilities and Triton source because these "could change without any versioning" ([PyTorch dev-discuss, May 2024](https://dev-discuss.pytorch.org/t/how-to-bring-compile-time-down-to-zero-our-plans-and-direction-may-14th-edition/2089)).
- **2025.** PyTorch shipped Mega-Cache (`save_cache_artifacts` / `load_cache_artifacts`), and vLLM documented that "the compiled artifacts and the cache can be reused across machines with the same environment", advising autoscaling users to "generate the cache directory once and share it among instances" ([vLLM blog](https://vllm.ai/blog/torch-compile)).
- **2026.** Caches became deployable artifacts with provenance: OCI images with GPU labels and Cosign signatures (Red Hat MCV), signed Triton entries, Hugging Face Kernels with lock files and build provenance, and checkpoint/restore of the whole warmed process.

## ***How It Works***

---

*Model start-up as compile time for misses plus load time for hits, then pick the cheapest way to turn misses into hits for the hardware you run. Every option is a different answer to where the warm state comes from and how it reaches the node.*

### The Cost Model

For one replica:

$$T_{\text{start}} = T_{\text{fixed}} + \sum_{k \in \text{miss}} C_k + \sum_{k \in \text{hit}} L_k$$

In plain English: start-up is the fixed work (driver init, weight loading) plus the compile time of every kernel not found in a cache plus the much smaller load time of every kernel that was.

For a fleet, the waste is what replicas compile redundantly:

$$W = R \cdot \sum_{k \in \text{miss}} C_k \quad\text{versus}\quad W_{\text{shipped}} = V \cdot \sum_k C_k + R \cdot T_{\text{copy}}$$

In plain English: without sharing, each of $R$ new replicas compiles everything itself. With shipped caches you compile once per hardware variant $V$ and each replica only copies.

**Worked example (DeepGEMM in SGLang).** SGLang's docs put full DeepGEMM precompilation at about 30 minutes, or under 3 minutes with `SGLANG_JIT_DEEPGEMM_FAST_WARMUP`, which compiles fewer kernels ([SGLang env vars](https://lmsysorg.mintlify.app/docs/references/environment_variables)). A traffic spike that adds $R = 8$ replicas on one GPU type:

| Approach | Compile work | Time before each replica serves |
|---|---|---|
| Each replica compiles | $8 \times 30$ min = 4 replica-hours | ~30 min |
| Fast warmup, each compiles | $8 \times 3$ min = 24 replica-minutes | ~3 min, then some shapes compile during traffic |
| Compile once, ship ($V = 1$) | 30 min, once, at build time | Copy time only |

The 30-minute figure is SGLang's own description, not a measurement made for this note; the shape of the result does not depend on the exact number.

### Six Ways to Skip the Cold Compile

| Strategy | Where the warm state comes from | How it reaches the node | Fits | Main risk |
|---|---|---|---|---|
| **1. Prewarm at start** | Run a warm-up pass before marking the pod ready | Not shipped | Small kernel sets | Still pays the compile on every replica |
| **2. Bake into the image** | Warm-up run on a GPU builder, cache directory copied into a layer | Image pull | One GPU type, slow-changing stacks | Bigger image; one image per GPU type |
| **3. Shared or remote cache** | First replica to compile writes it | NFS / bucket mount, Redis, a platform cache (Baseten b10cache) | Many replicas, frequent restarts | Shared trust; concurrent writers; network latency |
| **4. Cache as OCI artifact** | Build pipeline per hardware target | Registry pull, init container or DaemonSet (Red Hat MCV, GKM) | Mixed fleets on Kubernetes | Artifact matrix to manage |
| **5. Prebuilt binaries instead of JIT** | Upstream builds kernels for every supported arch | Wheels or Hub downloads (FlashInfer, HF Kernels) | Libraries with a bounded kernel set | Several GB of binaries; exact version pinning |
| **6. Snapshot the process** | A fully started, warmed worker | Checkpoint image restored on a new node (Modal, NVIDIA Snapshot) | Large models where weights, compile and CUDA graph capture all cost | Same GPU model and driver required |

Options 1 to 4 keep the JIT and move its output around. Option 5 removes the JIT for the kernels it covers. Option 6 skips not only compilation but also weight loading and [[CUDA Graphs|CUDA graph]] capture.

```mermaid
flowchart LR
    subgraph build["Build pipeline, once per hardware target"]
        W["Warm-up run on target GPU<br/>(all shapes and batch sizes)"] --> C["Collect cache dirs<br/>Triton, Inductor, vLLM, DeepGEMM"]
        C --> P["Package: image layer,<br/>OCI artifact or bundle"]
        P --> S["Sign by digest"]
    end
    S --> R[("Registry")]
    subgraph node["GPU node"]
        I["Init container or DaemonSet:<br/>verify signature, check GPU match"] --> V["Extract to per-app volume"]
        V --> A["Serving process,<br/>cache mounted read-only"]
        A -->|"miss"| J["JIT compile<br/>(fallback)"]
    end
    R --> I
```

The fallback arrow matters: a shipped cache is an optimization, so the process must still work, just slower, when an entry is missing. Baseten's docs make the same point: "always have a fallback path that runs if the file isn't there" ([Baseten](https://docs.baseten.co/development/model/torch-compile-cache)).

### Prewarming - Make Every Kernel Compile Once

A prewarm run is only as good as its coverage. Kernels compile per shape, dtype and configuration, so the warm-up must exercise every batch size, sequence-length bucket and code path that production will hit, or the first real request with a new shape compiles in-line.

- **Serving engines already do this at start.** vLLM ships a DeepGEMM warm-up module, and SGLang exposes `SGLANG_JIT_DEEPGEMM_PRECOMPILE` (default on) and `SGLANG_PP_PARALLEL_DEEPGEMM_WARMUP` to spread DeepGEMM warm-up across pipeline-parallel ranks ([SGLang env vars](https://lmsysorg.mintlify.app/docs/references/environment_variables)). Prewarming for shipping means running that same start-up once in the build pipeline and keeping what it wrote.
- **Lazy loading changes nothing here.** CUDA's module loading defaults to lazy ([CUDA env vars](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)); a shipped cubin still loads on first use, which is cheap. The expensive part is compiling, and that is what the warm-up removes.
- **Multi-rank writes.** With JAX, on a cold cache "all processes compile, but only the global rank 0 process writes", so the cache must sit on shared storage or other ranks miss later ([JAX](https://docs.jax.dev/en/latest/persistent_compilation_cache.html)). JAX can also fill a multi-node cache from one node with a mock topology, with the warning that such runs' outputs are likely incorrect.
- **Thresholds.** JAX only writes entries that took at least `jax_persistent_cache_min_compile_time_secs` (1 s by default), so cheap compiles are never shipped.
- **Stampedes.** Many replicas missing the same entry at once is the GPU version of [[Hot Keys and Cache Stampedes|a cache stampede]]. Remote caches help only after the first writer finishes; prewarming avoids the race entirely.

### Shipping PyTorch Caches with Mega-Cache

```python
import torch

model = torch.compile(build_model().cuda())
model(example_batch)                          # compile happens here

artifacts = torch.compiler.save_cache_artifacts()
if artifacts is not None:
    data, info = artifacts
    open("megacache.bin", "wb").write(data)

# later, on another machine with the same GPU, PyTorch and Triton:
torch.compiler.load_cache_artifacts(open("megacache.bin", "rb").read())
```

- Lines 3-4: compile the model and run it once on a representative batch; this fills Inductor's caches in this process.
- Line 6: `save_cache_artifacts()` serializes everything compiled so far. It returns `(bytes, CacheInfo)` or `None` ([API](https://docs.pytorch.org/docs/main/generated/torch.compiler.save_cache_artifacts.html)).
- Lines 7-9: write the bytes somewhere durable; the tutorial suggests a database.
- Line 12: on a new machine, `load_cache_artifacts` "pre-populates" the PGO, AOTAutograd, Inductor, Triton and autotuning caches before the first `torch.compile` call, so that call hits ([tutorial](https://docs.pytorch.org/tutorials/recipes/torch_compile_caching_tutorial.html)).

The bundle is checked only for "the same PyTorch and Triton version" and, on CUDA, the same GPU. The tutorial says nothing about trusting where the bytes came from, so the security section below applies.

PyTorch's newer `torch.compile(fn, fullgraph=True).aot_compile(example_inputs)` goes a step further: it "eagerly traces, compiles, and packages the result into a serializable artifact", saved with `save_compiled_function` and loaded with `torch.compiler.load_compiled_function`, skipping tracing, code generation, Triton compilation and autotuning. Guards still check input shapes at run time. The page marks it "experimental and subject to change" ([AOT compile docs](https://docs.pytorch.org/docs/main/user_guide/torch_compiler/torch.compiler_aot_compile.html)).

### Caches as OCI Artifacts

Red Hat's Model Cache Vault (MCV, previously TCV) is "a utility for packaging Triton's JIT-compiled kernel or vLLM caches into OCI container images" ([Red Hat, Jan 2026](https://next.redhat.com/2026/01/29/skip-the-jitters-fast-trusted-model-kernels-with-oci-caching/)):

- **Create** (`-c`) builds an image from a cache directory; **extract** (`-e`) pulls it back out ([MCV](https://pkg.go.dev/github.com/redhat-et/GKM/mcv)).
- **Labels** such as `cache.triton.image/summary` record the backend, architecture and warp size (for example `hip`, `gfx90a`).
- **Preflight check:** on extraction MCV detects the host's GPUs and compares them with the labels; a mismatch fails. A `--no-gpu` mode lets CI create and extract caches without GPUs.
- **Signing** goes through Sigstore Cosign, signing by image digest rather than tag.
- **Result:** on a single-node cluster with two AMD ROCm GPUs, Llama-3.1-8B-Instruct started in 112 s without a cache and just over 62 s with the MCV cache extracted by an init container, about 2×.

The GPU Kernel Manager (GKM) builds on this for fleets: it "pays that cost once per hardware target, bundling the resulting caches as versioned artifacts, and then distributing them to the right nodes using a DaemonSet", so pods start with "a pre-warmed cache instead of compiling from scratch" ([Red Hat Developer, May 2026](https://developers.redhat.com/index%2Ephp/articles/2026/05/20/what-gpu-kernels-mean-your-distributed-inference)).

The same idea without a special tool is an init container that copies a cache image into an `emptyDir`:

```yaml
initContainers:
- name: warm-cache
  image: registry.example/llm-cache@sha256:...   # one image per GPU target
  command: ["sh", "-c", "cp -a /cache/. /warm/"]
  volumeMounts: [{name: jit, mountPath: /warm}]
containers:
- name: server
  env: [{name: VLLM_CACHE_ROOT, value: /jit/vllm}]
  volumeMounts: [{name: jit, mountPath: /jit}]
volumes: [{name: jit, emptyDir: {}}]
```

- Line 3: pull the cache image by digest, so the bytes are exactly what was signed.
- Line 4: copy the cache into a pod-local volume.
- Line 8: point the server's cache root at that volume (vLLM reads `VLLM_CACHE_ROOT`; other stacks use their own variables from the table above).
- Line 10: `emptyDir` lives as long as the pod and is private to it, which avoids a node-wide writable cache.

### Keys Across a Heterogeneous Fleet

The number of artifacts you must build is the product of the key dimensions you actually run:

$$V = \prod_i |D_i|$$

In plain English: multiply the number of distinct GPU architectures, framework versions in rollout, and (for driver-tied caches) driver branches.

**Worked example.** A fleet with H100 (sm_90), B200 (sm_100) and MI300X (gfx942) nodes, mid-rollout between two vLLM releases: $V = 3 \times 2 = 6$ cache artifacts per model configuration. If the stack also leans on the driver's PTX cache or on process snapshots, add the driver branch as a third dimension: two driver branches make it 12.

Practical rules:

- **Label every artifact with its key**, not just a model name, and check the label against the node before extracting (MCV's preflight, Kubernetes node labels, or a GPU-name check at start).
- **Prefer cubin caches to PTX caches.** Cubins survive driver upgrades; the driver's compute cache "is automatically invalidated when the device driver is upgraded", so every driver rollout empties it ([[Deploying CUDA in Containers and Clusters#Persisting the Compute Cache|Containers]]).
- **Use portable modes where they exist.** TensorRT's hardware- and version-compatibility levels trade some speed for fewer engines ([TensorRT 11.4](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/engine-compatibility.html)); FlashInfer's `download-kernels --mode minimal` installs kernels only for visible GPUs, while the default installs every architecture ("several GB") ([FlashInfer README](https://cdn.jsdelivr.net/gh/flashinfer-ai/flashinfer@main/README.md)).
- **Pin versions exactly.** FlashInfer's kernel wheels "must match `flashinfer-python` exactly and are not upgraded with it"; Hugging Face Kernels pins revisions with `kernels lock` and prefetches them with `kernels download` ([HF Kernels locking](https://huggingface.co/docs/kernels/v0.16.0/locking)).
- **Don't mix cache roots carelessly.** Inductor places Triton's cache inside its own directory. A vLLM user reported in Sept 2026 that also setting `TRITON_CACHE_DIR` made bundled autotuner cubins miss on every start; the only reply was an automated one recommending setting `TORCHINDUCTOR_CACHE_DIR` alone ([vLLM forum](https://discuss.vllm.ai/t/does-setting-triton-cache-dir-break-the-bundled-aot-static-autotuner-cubin-restore/2965)). Unconfirmed by maintainers, but it shows how two cache roots can disagree.
- **Watch for keys that never hit.** JAX functions using `custom_partitioning` get "a different cache key on every run", making the cache useless until those primitives are wrapped in `shard_map` ([JAX](https://docs.jax.dev/en/latest/persistent_compilation_cache.html)).

### Poisoning, Permissions and Signing

A kernel cache is executable code that the next process loads without recompiling, so whoever can write it can run code in every process that reads it.

| Threat | Example | Defence |
|---|---|---|
| Writable shared cache | JAX: anyone who can write the directory "can effectively run code on your machine"; "do not share it with untrusted users" ([JAX](https://docs.jax.dev/en/latest/persistent_compilation_cache.html)) | One cache per application; read-only mounts at serve time; writes only in the build pipeline |
| No integrity check on load | Triton loads entries "based on a simple signature + arguments match without any additional checks" ([Red Hat, Feb 2026](https://next.redhat.com/2026/02/05/protecting-triton-kernel-deployments-with-cryptographic-signatures)) | Sign entries or whole artifacts; verify before use |
| Predictable `/tmp` paths | Inductor defaults to `/tmp/torchinductor_<user>`. The same weakness class (CWE-379, predictable `/tmp` directory) gave TorchServe CVE-2026-123974, where a local user could swap a model handler ([CVE record](https://feedly.com/cve/CVE-2026-123974)) | Set cache dirs to private paths you create with tight permissions; `cuda.core` hardened its cache permissions in CUDA 13.4 ([[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches#Where It Is Now|Runtime Compilation]]) |
| Tampered prebuilt binaries | A pull request that adds compiled `build/` output | Hugging Face's guidance: "Never merge a pull request that contains a `build/` directory"; build in a sandbox from clean Git trees, with a `dirty` provenance flag and loader warnings ([HF Kernels security](https://huggingface.co/docs/kernels/en/builder/security.md)) |
| Swapped artifact in a registry | Tag moved to another image | Pull and sign by digest (MCV with Cosign) |

Red Hat's Triton signing prototype uses a `HierarchicalCacheManager` plugged in through `TRITON_CACHE_MANAGER`: cache entries are copied and signed with a private key after QA, and loading raises "Invalid signature" on a mismatch. Signing "can't happen during JIT", so the flow is generate, test, copy, sign ([Red Hat, Feb 2026](https://next.redhat.com/2026/02/05/protecting-triton-kernel-deployments-with-cryptographic-signatures)). That fits the shipped-cache model naturally: the build pipeline is the only writer.

## ***Where It Is Now***

---

*As of December 2026, every major stack can persist its compile results, the frameworks ship portable bundles, and the frontier is distribution: per-hardware artifacts pushed to nodes, prebuilt kernel binaries, and restoring whole warmed processes.*

- **PyTorch.** Mega-Cache bundles and Redis remote caches are documented; `aot_compile` with `save_compiled_function` is experimental ([PyTorch docs](https://docs.pytorch.org/docs/main/user_guide/torch_compiler/torch.compiler_aot_compile.html)).
- **Serving engines.** vLLM caches compiled artifacts under `~/.cache/vllm/torch_compile_cache` and supports sharing it across identical machines; SGLang keeps all its kernel caches under one `SGLANG_CACHE_DIR` and offers fast and parallel DeepGEMM warm-up. Platforms wrap this: Baseten's `b10-compile-cache` loads a saved cache before `vllm serve` or saves one if none exists ([Baseten](https://docs.baseten.co/development/model/torch-compile-cache)).
- **Prebuilt kernels.** FlashInfer's `flashinfer download-kernels` installs matched `flashinfer-cubin` and `flashinfer-jit-cache` wheels; `flashinfer-cubin` left PyPI after 0.6.13 and is served from FlashInfer's own index ([FlashInfer README](https://cdn.jsdelivr.net/gh/flashinfer-ai/flashinfer@main/README.md)). Hugging Face Kernels fetches "the right kernel build for the system that it runs, avoiding long local, sometimes hours-long, builds" ([HF Kernels](https://huggingface.co/docs/kernels/v0.16.0/why_kernels)).
- **Kubernetes distribution.** Red Hat's MCV and GKM package, label, sign and push caches per hardware target, including AMD ROCm.
- **Process snapshots.** Modal's GPU memory snapshots (alpha, July 2025) use the CUDA checkpoint API to save GPU memory, loaded kernels and CUDA graphs; vLLM with Qwen2.5-0.5B went from 45 s to 5 s, and a `torch.compile` ViT from 8.5 s to 2.25 s ([Modal](https://modal.com/blog/gpu-mem-snapshots)). NVIDIA Snapshot (Nov 10, 2026), built first for Dynamo workers, checkpoints a fully initialized pod with CRIU plus a CUDA restore step; on B200 it restored in 3.6 to 42.7 s versus cold starts of about 87 s to over 18 minutes, 8× to 36× faster, on "any node with the same GPU model and driver" ([NVIDIA](https://developer.nvidia.com/blog/start-and-restore-gpu-workloads-in-seconds-with-nvidia-snapshot)). This links GPU serving to the JVM world's [[AOT Caches and Training Runs|AOT caches and training runs]]: record a warmed state once, replay it everywhere.

## ***Trade-offs & Open Problems***

---

*Shipping caches trades compile time for an artifact matrix, a build pipeline that needs real GPUs, and a new supply-chain surface. The unsolved parts are coverage, staleness and trust.*

| Choice | Gains | Costs |
|---|---|---|
| Bake into image | Simple; nothing to mount | One image per GPU type; image grows; rebuild on any version bump |
| Shared writable cache | Zero pipeline work; warms itself | Shared trust; concurrent writers; stampedes on first use |
| OCI artifact per target | Signed, labelled, versioned | Pipeline needs each GPU type; $V$ artifacts per model |
| Prebuilt binaries | No JIT for covered kernels | GBs per install; exact pinning; JIT still needed for anything outside the set |
| Process snapshot | Skips weights, compile and graph capture | Same GPU model and driver; snapshot creation can take minutes; not every workload checkpoints |
| Portable engines (TensorRT Ampere+) | Fewer artifacts | Lower throughput or higher latency |

Open problems:

- **Coverage.** No stack reports which kernels a warm-up missed until production compiles them. Shapes seen in traffic drift from those in the warm-up script.
- **Silent staleness.** A key that leaves out an input serves wrong code without error, and different stacks put different inputs in their keys (see the table in Foundations). Only the frameworks know the true input set, and they don't publish one.
- **Building without the target GPU.** Pipelines need each GPU type to prewarm. JAX's mock topology and MCV's `--no-gpu` mode help in narrow cases; most JIT stacks assume they run on the device they compile for.
- **Trust is opt-in.** Of the docs read for this note, only JAX's warn about cache trust in plain words; Triton and Mega-Cache load what they find. Signing exists as prototypes and add-ons (Red Hat), not as a default.
- **Fleet awareness.** Schedulers don't know which nodes hold a warm cache for which model, so placement can't prefer them ([[Deploying CUDA in Containers and Clusters#Trade-offs & Open Problems|Containers]]).
- **Eviction.** JAX on GCS has no eviction and needs a bucket lifecycle rule; the driver cache's 1 GiB default can evict a big library's kernels.

## ***Resources***

---

*Framework docs for what each cache stores and how to move it, the Red Hat series for packaging and signing, and the snapshot posts for the end-to-end alternative.*

- [Compile Time Caching in torch.compile](https://docs.pytorch.org/tutorials/recipes/torch_compile_caching_tutorial.html) and [Compile Time Caching Configuration](https://docs.pytorch.org/tutorials/recipes/torch_compile_caching_configuration_tutorial.html): PyTorch. Mega-Cache, modular caches, Redis remote caches.
- [torch.compiler AOT compile](https://docs.pytorch.org/docs/main/user_guide/torch_compiler/torch.compiler_aot_compile.html): PyTorch. Experimental serialized compiled functions.
- [How To Bring Compile Time Down to Zero](https://dev-discuss.pytorch.org/t/how-to-bring-compile-time-down-to-zero-our-plans-and-direction-may-14th-edition/2089): PyTorch team, May 2024. Why portable keys are hard.
- [Introduction to torch.compile and How It Works with vLLM](https://vllm.ai/blog/torch-compile): vLLM, Aug 2025. Compile cache location and sharing.
- [SGLang environment variables](https://lmsysorg.mintlify.app/docs/references/environment_variables): DeepGEMM precompile, fast warm-up, cache roots.
- [FlashInfer README](https://cdn.jsdelivr.net/gh/flashinfer-ai/flashinfer@main/README.md): `download-kernels`, cubin and JIT-cache wheels.
- [JAX persistent compilation cache](https://docs.jax.dev/en/latest/persistent_compilation_cache.html): key contents, multi-host writes, trust warning.
- [TensorRT engine compatibility](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/engine-compatibility.html): NVIDIA, 11.4. Hardware and version compatibility levels.
- [CUDA environment variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html): NVIDIA, 13.4. Driver compute cache and module loading.
- Red Hat Emerging Tech series: [Understanding Triton Cache](https://next.redhat.com/2025/05/16/understanding-triton-cache-optimizing-gpu-kernel-compilation/) (May 2025), [Skip the jitters: OCI caching](https://next.redhat.com/2026/01/29/skip-the-jitters-fast-trusted-model-kernels-with-oci-caching/) (Jan 2026), [Signed Triton kernels](https://next.redhat.com/2026/02/05/protecting-triton-kernel-deployments-with-cryptographic-signatures) (Feb 2026); [MCV package docs](https://pkg.go.dev/github.com/redhat-et/GKM/mcv); [What GPU kernels mean for your distributed inference](https://developers.redhat.com/index%2Ephp/articles/2026/05/20/what-gpu-kernels-mean-your-distributed-inference) (May 2026).
- Hugging Face Kernels: [why kernels](https://huggingface.co/docs/kernels/v0.16.0/why_kernels), [locking](https://huggingface.co/docs/kernels/v0.16.0/locking), [security](https://huggingface.co/docs/kernels/en/builder/security.md).
- [Baseten torch compile cache](https://docs.baseten.co/development/model/torch-compile-cache): platform-managed shared cache.
- [Modal GPU memory snapshots](https://modal.com/blog/gpu-mem-snapshots) (Jul 2025) and [NVIDIA Snapshot](https://developer.nvidia.com/blog/start-and-restore-gpu-workloads-in-seconds-with-nvidia-snapshot) (Nov 2026): whole-process checkpoint and restore.
- Couldn't be read for this note: NVIDIA's Megatron-Core `triton_cache_manager` page (the site refused the fetch) and Triton's `runtime/cache.py` source (fetch limit), so Triton's remote-cache backends are not described here.

## ***Related Notes***

---

*How the caches are built, where they live in containers, and the CPU-world ideas this borrows.*

- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] — How one process compiles and caches kernels; key design and library caches.
- [[Deploying CUDA in Containers and Clusters]] — Persisting `CUDA_CACHE_PATH`, image layout and cold-start causes.
- [[CUDA Binary Compatibility and Fatbins]] — Cubin versus PTX, and why the driver cache dies with each driver upgrade.
- [[Triton]] — The compiler behind most of these caches, and its autotuner.
- [[GEMM Autotuning and Kernel Selection]] — Autotuning results are another cache to ship.
- [[Numba and CuPy]] — Python JITs with their own disk caches.
- [[CUDA Graphs]] — Graph capture is part of start-up that snapshots skip.
- [[Instruction Cache and Code Size on GPUs]] — Why not just ship every kernel precompiled.
- [[ROCm and HIP]] — The AMD side; MCV labels `hip`/`gfx` targets.
- [[Persistent Compiler Caches]] — Cache keys, toolchain identity and cache security in ccache and sccache.
- [[AOT Caches and Training Runs]] — The JVM's record-once, replay-everywhere warm state.
- [[Hot Keys and Cache Stampedes]] — Many replicas missing the same entry at once.
