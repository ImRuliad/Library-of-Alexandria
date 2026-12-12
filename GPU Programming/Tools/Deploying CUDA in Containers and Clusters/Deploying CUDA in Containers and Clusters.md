---
aliases:
  - CUDA in Containers
  - NVIDIA Container Toolkit
  - GPU Containers
  - CDI
  - GPU Operator
tags:
  - gpu-programming
  - tools
  - cuda
  - deployment
  - containers
  - kubernetes
  - slurm
  - binary-compatibility
status: complete
sources:
  - https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/arch-overview.html
  - https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html
  - https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html
  - https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/docker-specialized.html
  - https://newreleases.io/project/github/NVIDIA/nvidia-container-toolkit/release/v1.20.0
  - https://hub.docker.com/r/nvidia/cuda
  - https://docs.nvidia.com/deploy/cuda-compatibility/latest/frequently-asked-questions.html
  - https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/lazy-loading.html
  - https://docs.nvidia.com/cuvs/user-guide/field-guide/jit-compilation
  - https://docs.nvidia.com/deploy/driver-persistence/overview.html
  - https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html
  - https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.7/release-notes.html
  - https://pkg.go.dev/github.com/NVIDIA/k8s-device-plugin@v0.19.2
  - https://docs.nvidia.com/dgx-superpod/user-guide-dgx-superpod/latest/containers.html
  - https://apptainer.org/docs/user/1.5/gpu.html
  - https://wiz.io/blog/nvidia-ai-vulnerability-cve-2025-23266-nvidiascape
  - https://access.redhat.com/security/cve/CVE-2026-24260
  - https://www.sentinelone.com/vulnerability-database/cve-2026-24260/
  - https://support.chainguard.dev/hc/en-us/articles/47781030985883--ACTION-REQUIRED-Chainguard-will-disable-CUDA-Forward-Compatibility-in-Triton-Server-images
  - https://forums.developer.nvidia.com/t/vllm-26-04-py3-compatibility-mode-is-unavailable-on-driver-580-173-02-no-dgx-dashboard-path-to-595-58/379168
  - https://discourse.cmake.org/t/linking-against-cuda-cuda-driver-not-working-right-with-libcuda-stub-wants-libcuda-so-1-not-libcuda-so/7455
  - https://forums.developer.nvidia.com/t/nsight-compute-failed-to-connect-to-the-cuda-driver-stub-libcuda-so-1-on-path/315446
  - https://discuss.pytorch.org/t/what-is-the-interplay-between-the-nvidia-driver-and-cuda/217811
  - https://developer.nvidia.com/blog/parallelforall/cuda-pro-tip-understand-fat-binaries-jit-caching/
  - https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/
created: 2026-12-10
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Lives Where - Host Driver vs Image|What Lives Where - Host Driver vs Image]]
    - [[#The Three Version Checks|The Three Version Checks]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Starting a GPU Container|Starting a GPU Container]]
    - [[#CDI - Devices as a Spec File|CDI - Devices as a Spec File]]
    - [[#Building the Image|Building the Image]]
    - [[#Forward Compatibility Inside Containers|Forward Compatibility Inside Containers]]
    - [[#Start-Up Costs - Init, Module Loading and JIT|Start-Up Costs - Init, Module Loading and JIT]]
    - [[#Persisting the Compute Cache|Persisting the Compute Cache]]
    - [[#Checking Fatbins in CI|Checking Fatbins in CI]]
    - [[#Kubernetes - Device Plugin, DRA and the GPU Operator|Kubernetes - Device Plugin, DRA and the GPU Operator]]
    - [[#HPC Clusters - Slurm with Pyxis and Enroot, and Apptainer|HPC Clusters - Slurm with Pyxis and Enroot, and Apptainer]]
    - [[#Failure Modes and What They Mean|Failure Modes and What They Mean]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A CUDA container carries the toolkit and the application, but never the driver: the host's `libcuda.so` and device nodes are injected when the container starts. Almost every deployment problem comes from forgetting that split, from version checks that run in three different places, or from start-up work (GPU init, module loading, JIT) that containers throw away on every restart.*

- **The split.** The image holds the CUDA runtime, math libraries and your binary; the host holds the kernel module and the user-mode driver (`libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`). The NVIDIA Container Toolkit mounts the host's driver files and `/dev/nvidia*` nodes into the container at start ([Container Toolkit architecture](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/arch-overview.html), [Apptainer GPU docs](https://apptainer.org/docs/user/1.5/gpu.html)).
- **How the injection is described is now CDI.** The Container Device Interface is a vendor-neutral spec file listing the mounts, device nodes and hooks for each device. Since Container Toolkit 1.18.0 the NVIDIA runtime's default mode generates a CDI spec just in time, and the GPU Operator turned CDI on by default in 25.10 ([Toolkit release notes](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html), [GPU Operator release notes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.7/release-notes.html)).
- **Version rules carry over from [[CUDA Binary Compatibility and Fatbins]]**, with one twist: official CUDA and NGC images ship the `cuda-compat` libraries, so a newer-major image can run on an older data center driver, and the toolkit's `enable-cuda-compat` hook decides when to use them ([CUDA Compatibility FAQ](https://docs.nvidia.com/deploy/cuda-compatibility/latest/frequently-asked-questions.html)).
- **Containers forget their caches.** The JIT compute cache lives in `~/.nv/ComputeCache` by default, which is inside the throwaway container filesystem, so every new container pays PTX JIT again unless `CUDA_CACHE_PATH` points at a volume ([CUDA environment variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)).
- **Test the fatbin in CI**: `cuobjdump --list-elf`, then run with `CUDA_DISABLE_PTX_JIT=1` (fails if a GPU would need JIT) and `CUDA_FORCE_PTX_JIT=1` (proves the PTX fallback works).
- **The injection layer is a security boundary.** It runs as root on the host while reading a container's files; three critical or high escapes in two years (CVE-2024-0132, CVE-2025-23266 "NVIDIAScape", CVE-2026-24260) all lived there ([Wiz, Jul 2025](https://wiz.io/blog/nvidia-ai-vulnerability-cve-2025-23266-nvidiascape), [Red Hat](https://access.redhat.com/security/cve/CVE-2026-24260)).
- **Where it is now (Dec 2026):** Container Toolkit 1.20.x (CDI everywhere, compat detection from `libcuda.so` ELF metadata), GPU Operator 26.7 (driver branches 580, 595, 615 and 620; a `GPUCluster` resource that deploys the DRA driver), lazy loading on by default since CUDA 12.3, and some image vendors turning forward compatibility off by default to avoid surprise JIT.

## ***The Problem***
---
*Containers promise "build once, run anywhere", but a GPU program depends on a kernel driver that can't live in the image and must match the hardware of whichever node the scheduler picks. Deployment is the work of keeping those two halves compatible on thousands of nodes.*

A CPU container needs only a compatible Linux kernel. A CUDA container needs much more from the host:

| Needs from the host | Why it can't be in the image | What goes wrong if it's mismatched |
|---|---|---|
| Kernel module (`nvidia.ko`, `nvidia-uvm.ko`) | Kernel code is per host and per kernel version | No GPU at all |
| User-mode driver `libcuda.so.<version>` | Must match the kernel module exactly | Driver/library version mismatch, container refuses to start |
| Device nodes `/dev/nvidia0`, `/dev/nvidiactl`, `/dev/nvidia-uvm`, MIG caps | Created by the host driver | `cudaErrorNoDevice` |
| `nvidia-smi`, `libnvidia-ml.so` for monitoring | Part of the driver package | Monitoring and health checks fail inside the pod |

And the scheduler, not the developer, picks the node. One image may land on an H100 with driver 580 today and a B200 with driver 595 tomorrow. So three things must hold everywhere at once: the injected driver is new enough for the image's toolkit, the fatbin has code for the GPU, and start-up costs (GPU init, module load, JIT) stay small even though containers are short-lived and start from a clean filesystem every time.

## ***Foundations***
---
*Keep a clean mental line between what the image owns and what the host owns, and know that "is my version new enough?" is asked three separate times, by three different programs.*

### What Lives Where - Host Driver vs Image

```mermaid
block-beta
    columns 1
    block:img["Container image (you build this)"]
        app["Your binary + fatbin"]
        libs["cuBLAS, cuDNN, NCCL, cudart (toolkit, versioned with the image)"]
        compat["Optional: cuda-compat libcuda.so (forward compatibility)"]
    end
    block:inj["Injected at start (from the host)"]
        drv["libcuda.so.<driver ver>, libnvidia-ml.so, nvidia-smi, PTX JIT"]
        dev["/dev/nvidia*, /dev/nvidia-uvm, /dev/nvidia-caps (MIG)"]
    end
    block:host["Host kernel"]
        kmod["nvidia.ko, nvidia-uvm.ko, GSP firmware"]
    end
```

- **The image's toolkit libraries are yours.** The `base` CUDA image "includes the CUDA runtime (cudart)", `runtime` adds the math libraries and NCCL, and `devel` adds headers and compilers for building ([nvidia/cuda on Docker Hub](https://hub.docker.com/r/nvidia/cuda)). Framework wheels make the same choice: "PyTorch binaries ship with their own CUDA runtime dependencies" and "users only need to properly install an NVIDIA driver" ([ptrblck, PyTorch forums, Mar 2025](https://discuss.pytorch.org/t/what-is-the-interplay-between-the-nvidia-driver-and-cuda/217811)).
- **The driver is never baked in.** Which driver files get mounted is controlled by `NVIDIA_DRIVER_CAPABILITIES` (`compute`, `utility`, `video`, `graphics`, `display`, `compat32`; default `utility,compute`). The variable replaces the defaults rather than adding to them, so list every capability you need ([Toolkit Docker guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/docker-specialized.html)).
- **The stub trap.** The toolkit ships a stub `libcuda.so` under `.../lib/stubs/` so programs can link on build machines with no driver. "The stub is essentially an interface library, which only provides the symbols" and its SONAME is deliberately `libcuda.so.1` so "we do not want dynamic linker to ever load stub/libcuda.so" ([CMake Discourse, 2023](https://discourse.cmake.org/t/linking-against-cuda-cuda-driver-not-working-right-with-libcuda-stub-wants-libcuda-so-1-not-libcuda-so/7455)). If an image puts the stub directory on `LD_LIBRARY_PATH`, tools load it instead of the injected driver; Nsight Compute then reports "failed to connect to the CUDA driver (stub libcuda.so[.1] on path?)" ([NVIDIA forums, Dec 2024](https://forums.developer.nvidia.com/t/nsight-compute-failed-to-connect-to-the-cuda-driver-stub-libcuda-so-1-on-path/315446)).

### The Three Version Checks

| Check | Who runs it | Against what | Fails as |
|---|---|---|---|
| 1. Image requirement | The container toolkit, before the container starts | `NVIDIA_REQUIRE_CUDA` (set by official CUDA images) vs the host driver | Container does not start |
| 2. Driver vs toolkit | `libcudart` at the first CUDA call | Host driver vs the toolkit that built the binary ([[CUDA Binary Compatibility and Fatbins#The Driver and Toolkit Rules|minor version and forward compatibility rules]]) | `cudaErrorInsufficientDriver` (35), `cudaErrorUnsupportedPtxVersion` (222) |
| 3. GPU vs fatbin | The driver when it loads a module | The GPU's compute capability vs cubins and PTX in the fatbin | `cudaErrorNoKernelImageForDevice` (209) |

Check 1 is a boolean expression: in `NVIDIA_REQUIRE_*`, "space-separated constraints are ORed, comma-separated constraints are ANDed", and several `NVIDIA_REQUIRE_*` variables are ANDed together; the keys are `cuda`, `driver`, `arch` and `brand` ([Toolkit Docker guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/docker-specialized.html)). For example `NVIDIA_REQUIRE_CUDA="cuda>=13.0 brand=tesla,driver>=535"` reads as: driver supports CUDA 13.0 **or** (data center GPU **and** driver ≥ 535). That second clause is how images say "older driver is fine on hardware where `cuda-compat` works". `NVIDIA_DISABLE_REQUIRE=true` turns the check off; NVIDIA intends it for pre-11.7 base images that can't be updated.

The "CUDA Version" that `nvidia-smi` prints on the host is the newest CUDA the driver supports, which is the number to compare an image against (Chainguard's migration guide uses exactly this test: "13.0 or higher, no action is needed") ([Chainguard, Mar 2026](https://support.chainguard.dev/hc/en-us/articles/47781030985883--ACTION-REQUIRED-Chainguard-will-disable-CUDA-Forward-Compatibility-in-Triton-Server-images)).

## ***How We Got Here***
---
*GPU containers started as a wrapper script around Docker and became a standard spec (CDI) that every runtime, Kubernetes and HPC tool now reads. Along the way the injection hook grew enough logic to become an attack surface.*

```mermaid
timeline
    title CUDA container deployment milestones, by release
    Toolkit 1.11 to 1.12 : CDI mode in the NVIDIA runtime : nvidia-ctk cdi generate
    CUDA 11.7 then 12.3 : Lazy loading : Lazy loading on by default everywhere
    Toolkit 1.15 : CDI for Docker 25 and later
    Toolkit 1.16.2 : CVE-2024-0132 fixed
    Toolkit 1.17.4 to 1.17.8 : Compat hook reworked : NVIDIAScape fixed (Jul 2025)
    Toolkit 1.18 and Operator 25.10 : Just-in-time CDI default : CDI on by default in the Operator : Kubernetes 1.34 DRA GA (Aug 2025)
    Toolkit 1.19.1 to 1.20 : CDI schema 0.7 : CVE-2026-24260 fixed (Jul 2026) : Compat detection from libcuda ELF metadata : Operator 26.7 GPUCluster deploys DRA
```

- **Hook era.** The runtime (Docker, containerd) calls `nvidia-container-runtime`, "a thin wrapper around the native `runC`" since 2019, which adds a `prestart` hook; "runC invokes this script after a container is created but before it starts", and the hook calls `nvidia-container-cli` to mount the driver and devices ([Toolkit architecture](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/arch-overview.html)). Every runtime needed NVIDIA-specific glue.
- **CDI.** Toolkit 1.11.0 added a `cdi` mode and 1.12 added `nvidia-ctk cdi generate`; 1.15 let `nvidia-ctk runtime configure --cdi.enabled` switch Docker 25+ to it ([Toolkit release notes](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html)). Runtimes that understand CDI (Podman 4.1+, containerd, CRI-O, Docker 25+, Apptainer) can then inject GPUs with no NVIDIA code in the start path.
- **Lazy loading.** CUDA 11.7 began loading kernels on first use instead of at start; it has been "enabled by default on all platforms since CUDA 12.3" ([Lazy Loading](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/lazy-loading.html)). This cut start time and memory for containers that link huge libraries but call few kernels (see [[Instruction Cache and Code Size on GPUs]]).
- **Compat in containers.** Toolkit 1.17.4 stopped mounting CUDA compat libraries from the container by default; 1.17.5 "re-added support for CUDA Forward Compatibility" through a dedicated `enable-cuda-compat` hook; 1.17.7 added a `cuda-compat-mode` option ([Toolkit release notes](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html)). That hook is where NVIDIAScape lived (below).
- **CDI by default.** Toolkit 1.18.0: "The default mode of the NVIDIA Container Runtime has been updated to make use of a just-in-time-generated CDI specification"; `legacy` mode is deprecated, and a systemd service, `nvidia-cdi-refresh`, writes `/var/run/cdi/nvidia.yaml` on install, driver upgrade and reboot. GPU Operator 25.10 shipped 1.18.0 with "Container Device Interface (CDI) is now enabled by default" ([Toolkit release notes](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html), [GPU Operator release notes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.7/release-notes.html)).
- **Kubernetes moves past integer GPUs.** Dynamic Resource Allocation went GA in Kubernetes 1.34 (Aug 2025, [Kubernetes blog](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/)); GPU Operator 26.7 adds a `GPUCluster` resource that "deploys and manages the DRA driver" and "requires Kubernetes v1.34.2 or later" ([GPU Operator release notes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.7/release-notes.html); scheduling side in [[Cluster Scheduling#DRA and GPUs as Claimable Devices|Cluster Scheduling]]).

## ***How It Works***
---
*From image build to a running kernel on a cluster node: how the driver gets in, how the image should be built, where compat libraries and caches sit, what to test in CI, and how Kubernetes and Slurm wrap all of it.*

### Starting a GPU Container

```mermaid
sequenceDiagram
    participant U as docker / kubelet / srun
    participant E as Container engine (containerd, CRI-O, Podman, Enroot)
    participant N as NVIDIA runtime or CDI spec
    participant R as runc
    participant C as Container process
    U->>E: start image, request GPU 0
    E->>N: resolve "nvidia.com/gpu=0"
    N-->>E: edits: device nodes, host driver mounts, hooks
    E->>R: OCI spec with those edits applied
    R->>R: bind-mount /dev/nvidia0, /dev/nvidiactl, /dev/nvidia-uvm
    R->>R: bind-mount libcuda.so.<ver>, libnvidia-ml.so, nvidia-smi
    R->>R: hooks: refresh linker cache, enable-cuda-compat if image's compat is newer
    R->>C: exec entrypoint
    C->>C: first CUDA call loads injected libcuda.so
```

In legacy mode, N is the `prestart` hook calling `nvidia-container-cli`; in CDI or just-in-time CDI mode, N is a YAML spec the engine applies itself. Either way the result is the same set of mounts. Which GPUs appear is selected by `NVIDIA_VISIBLE_DEVICES` (indexes, UUIDs, `all`, `none`) or a CDI name; official CUDA images set `NVIDIA_VISIBLE_DEVICES=all` by default ([Toolkit Docker guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/docker-specialized.html)). Inside the container, `CUDA_VISIBLE_DEVICES` can narrow the set further, including single MIG instances as `MIG-<GPU-UUID>/<GI>/<CI>` ([CUDA environment variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html); partitions in [[MIG and MPS - Sharing a GPU]]).

### CDI - Devices as a Spec File

The CDI spec on a node lists each device by name with the edits to apply. NVIDIA's names are `nvidia.com/gpu=0` (a GPU by index), `nvidia.com/gpu=1:0` ("the first MIG device on GPU 1") and `nvidia.com/gpu=all` ([CDI support](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html)).

```bash
sudo systemctl status nvidia-cdi-refresh.path      # watcher that regenerates the spec
nvidia-ctk cdi list                                # device names the spec offers
podman run --rm --device nvidia.com/gpu=all \
  --security-opt=label=disable ubuntu nvidia-smi -L
docker run --rm --runtime=nvidia \
  -e NVIDIA_VISIBLE_DEVICES=nvidia.com/gpu=0 ubuntu nvidia-smi -L
```

- Line 1: the `.path` unit watches for driver changes and triggers `nvidia-cdi-refresh.service`, which rewrites `/var/run/cdi/nvidia.yaml`.
- Line 2: prints the devices, e.g. `nvidia.com/gpu=0`, `nvidia.com/gpu=all`; `nvidia-ctk --debug cdi list` explains errors.
- Lines 3 and 4: Podman (4.1+) takes CDI names natively with `--device`. An image with no CUDA in it (`ubuntu`) can still run `nvidia-smi`, because the binary is injected from the host.
- Lines 5 and 6: Docker through the NVIDIA runtime, selecting by CDI name.

Two gaps to know: the refresh service does not handle "the removal of NVIDIA GPU drivers" or "the reconfiguration of MIG devices", so regenerate the spec by hand after changing MIG layouts; and an old OCI hook file (`oci-nvidia-hook.json`) can inject GPUs a second time alongside CDI ([CDI support](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html)). Toolkit 1.19.1 writes CDI schema v0.7.0 by default, which needs containerd 1.7.16, Docker 26.1.0, Podman 5.1.0 or CRI-O 1.30.0 or newer ([Toolkit release notes](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html)).

### Building the Image

A two-stage build keeps compilers out of the image you ship, and the `-gencode` list decides which GPUs avoid JIT:

```dockerfile
ARG CUDA=13.4.2
FROM nvidia/cuda:${CUDA}-devel-ubuntu24.04 AS build
COPY . /src
RUN nvcc -O3 -o /src/app /src/main.cu \
      -gencode arch=compute_90,code=sm_90 \
      -gencode arch=compute_100,code=sm_100 \
      -gencode arch=compute_100,code=compute_100

FROM nvidia/cuda:${CUDA}-runtime-ubuntu24.04
COPY --from=build /src/app /usr/local/bin/app
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility \
    CUDA_CACHE_PATH=/var/cache/cuda-jit
ENTRYPOINT ["/usr/local/bin/app"]
```

- Line 1: one variable pins the toolkit for both stages, so build and runtime libraries match. Tags follow `<version>-<flavor>-<os>`; check the tag list, because tags are deleted "Six Months after the last supported 'Tesla Recommended Driver' has gone end-of-life" and `latest` no longer exists ([nvidia/cuda](https://hub.docker.com/r/nvidia/cuda)).
- Lines 2 to 7: the `devel` stage compiles cubins for Hopper (`sm_90`) and Blackwell (`sm_100`, which as a family target also serves CC 10.3), plus `compute_100` PTX so future GPUs can JIT. The rules are in [[CUDA Binary Compatibility and Fatbins#Targets and the Device Code Rules|Binary Compatibility]].
- Lines 9 and 10: the `runtime` stage carries cudart and the math libraries but no compiler.
- Line 11: mount only the driver pieces a compute job needs.
- Line 12: put the JIT cache somewhere a volume can be mounted (next sections).
- No `libcuda.so` is copied anywhere: the driver arrives from the host at start.

### Forward Compatibility Inside Containers

The CUDA compatibility FAQ says that with NGC framework containers or images based on the official CUDA base images, "CUDA minor version compatibility and CUDA forward compatible upgrade both work", that "the images include the CUDA compatible upgrade libraries", and that the Container Toolkit "has logic to correctly load the required libraries" ([CUDA Compatibility FAQ](https://docs.nvidia.com/deploy/cuda-compatibility/latest/frequently-asked-questions.html)).

```mermaid
flowchart TD
    A[Container starts] --> B{Host driver supports image's CUDA?}
    B -- yes --> C[Use injected host libcuda.so]
    B -- no --> D{Same major and driver >= major minimum?}
    D -- yes --> E[Minor version compatibility: works, no PTX JIT of newer PTX]
    D -- no --> F{Data center GPU, supported driver branch, compat libs in image?}
    F -- yes --> G[enable-cuda-compat hook puts compat libcuda.so first]
    F -- no --> H[Container refused, or cudaErrorInsufficientDriver]
```

What this looks like in practice:

- **Which drivers a compat package supports.** As of Nov 11, 2026, `cuda-compat-13-1` to `13-4` work on 535, 570 and 580 base drivers; `cuda-compat-13-5` works on 535 and 580 but not 570; "New Feature Branches are not supported targets" ([Forward Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html)).
- **Non-data-center hardware gets no safety net.** On a DGX Spark (GB10) with driver 580.173.02, NVIDIA's vLLM 26.04 container printed "This container was built for NVIDIA Driver Release 595.58 or later, but version 580.173.02 was detected" and reported compatibility mode as unavailable; NVIDIA's reply in Aug 2026 suggested an older or newer container or building from source, since bypassing the driver check is unsupported ([NVIDIA forums, Aug 2026](https://forums.developer.nvidia.com/t/vllm-26-04-py3-compatibility-mode-is-unavailable-on-driver-580-173-02-no-dgx-dashboard-path-to-595-58/379168)).
- **Compat has a cost.** Running a newer toolkit through compat libraries can push work to PTX JIT. Chainguard turned forward compatibility off by default in its Triton images in 2026 because it "can add overhead in environments where the host NVIDIA driver already meets the requirements" and "relying on PTX JIT compilation can introduce startup / first-run latency"; users on older drivers opt back in by putting the image's `/usr/local/cuda-13.x/compat` on `LD_LIBRARY_PATH` ([Chainguard, Mar 2026](https://support.chainguard.dev/hc/en-us/articles/47781030985883--ACTION-REQUIRED-Chainguard-will-disable-CUDA-Forward-Compatibility-in-Triton-Server-images)).
- **Detection got sturdier.** Toolkit 1.20.0: "CUDA compatibility handling now uses `libcuda.so` ELF metadata whenever it is available" ([Toolkit release notes](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html)), i.e. it reads which driver version each `libcuda.so` is, rather than guessing from file names.

### Start-Up Costs - Init, Module Loading and JIT

A cold GPU container can pay three separate start-up costs, and each has its own fix:

$$T_{\text{start}} \approx T_{\text{GPU init}} + T_{\text{module load}} + \sum_{k \in \text{kernels without a cubin}} t_{\text{JIT}}(k)$$

In words: time to first useful kernel is the driver bringing the GPU up, plus loading the code that's needed, plus compiling any PTX the cache doesn't already hold.

| Term | When it's paid | Size | Fix |
|---|---|---|---|
| $T_{\text{GPU init}}$ | When no process holds the GPU, the driver deinitializes it; the next start re-initializes | "on the order of 1 to 3 seconds" per GPU, from ECC scrubbing | Keep the GPU initialized with the persistence daemon ([Driver Persistence](https://docs.nvidia.com/deploy/driver-persistence/overview.html)) |
| $T_{\text{module load}}$ | At first use of each kernel under lazy loading, or all at start under eager | Grows with fatbin size | Lazy loading (default); preload hot kernels |
| $\sum t_{\text{JIT}}$ | For every kernel that only has PTX for this GPU, unless cached | Seconds to minutes for big libraries | Ship cubins; persist the compute cache |

Worked example for the first term: a node scheduler starts an 8-GPU job on a headless node where nothing held the GPUs. NVIDIA's figure of 1 to 3 s per GPU means up to 8 to 24 s of initialization if the GPUs come up one after another (the docs give the per-GPU cost, not whether GPUs initialize in parallel). That is why HPC nodes run the persistence daemon: "Systems without a long-lived X process... initialize and deinitialize the GPU each time a GPU application starts and stops" ([Driver Persistence](https://docs.nvidia.com/deploy/driver-persistence/overview.html)). Apptainer's docs add that a `CUDA_ERROR_UNKNOWN` in a container is often fixed by initializing the driver on the host first and running `nvidia-persistenced` ([Apptainer](https://apptainer.org/docs/user/1.5/gpu.html)).

**Lazy loading in containers.** `CUDA_MODULE_LOADING` takes `LAZY` (load a kernel when its function handle is first needed), `EAGER` (load everything at initialization) or `DEFAULT` (= `LAZY`) ([CUDA environment variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)). It needs driver ≥ 515 and runtime ≥ 11.7, and modules with managed variables still load eagerly. Three caveats bite services in particular ([Lazy Loading](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/lazy-loading.html)):

- A process that grabs nearly all GPU memory at start (a caching allocator, a KV-cache pool) can fail later when a module needs memory to load. Fix: leave headroom, use `cudaMallocAsync`, or preload kernels before sizing the pool.
- Code that assumes two kernels run concurrently and synchronize with each other can deadlock if loading serializes them. Fix: preload, or `CUDA_MODULE_LOADING=EAGER`.
- First-request latency includes module loading. Warm up readiness probes with a real request, which also matters for [[Benchmarking GPU Kernels Correctly|benchmarks]].

### Persisting the Compute Cache

The driver caches JIT output on disk: `CUDA_CACHE_PATH` (default `~/.nv/ComputeCache` on Linux), `CUDA_CACHE_MAXSIZE` (default 1 GiB on servers, 256 MiB on embedded, maximum 4 GiB), `CUDA_CACHE_DISABLE=1` to turn it off ([CUDA environment variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)). In a container `~` is in the writable layer, which is discarded with the container, so every restart, rollout and autoscaled replica starts with an empty cache.

```yaml
apiVersion: v1
kind: Pod
metadata: {name: infer}
spec:
  containers:
  - name: app
    image: registry.example.com/infer:1.4
    env:
    - {name: CUDA_CACHE_PATH, value: /var/cache/cuda-jit}
    - {name: CUDA_CACHE_MAXSIZE, value: "4294967296"}
    resources:
      limits: {nvidia.com/gpu: 1}
    volumeMounts:
    - {name: cuda-jit, mountPath: /var/cache/cuda-jit}
  volumes:
  - name: cuda-jit
    hostPath: {path: /var/cache/cuda-jit/infer, type: DirectoryOrCreate}
```

- `env`: move the cache onto the mounted path and raise its limit to the 4 GiB maximum.
- `limits`: one whole GPU through the device plugin.
- `volumes`: a per-application directory on the node, so the cache survives pod restarts on that node and is invalidated naturally when the node's driver is upgraded (the cache "is automatically invalidated when the device driver is upgraded", [NVIDIA, 2013](https://developer.nvidia.com/blog/parallelforall/cuda-pro-tip-understand-fat-binaries-jit-caching/); see [[CUDA Binary Compatibility and Fatbins#JIT and the Compute Cache|Binary Compatibility]]).

NVIDIA's cuVS guide gives the same advice, a "persistent location" for the cache, and says it "can be shared between machines through network or cloud storage" ([cuVS JIT compilation](https://docs.nvidia.com/cuvs/user-guide/field-guide/jit-compilation)). Two cautions, the second an inference of this note rather than something NVIDIA states: the cuVS page spells the size variable `CUDA_CACHE_MAX_SIZE`, which is not the name the CUDA guide documents (`CUDA_CACHE_MAXSIZE`), so copy names from the CUDA guide; and a cache directory that several tenants can write is shared trust, since what one pod writes the next pod's driver loads, so keep it per application rather than node-wide. Library-level caches (Triton, NVRTC-based JITs, `torch.compile`) are separate directories with the same problem; see [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] and [[Persistent Compiler Caches]].

### Checking Fatbins in CI

The compatibility checks above only fail at run time on a real GPU, so CI should fail first:

```bash
cuobjdump --list-elf /usr/local/bin/app | grep -o 'sm_[0-9]*[af]*' | sort -u
cuobjdump --list-ptx /usr/local/bin/app | grep -o 'sm_[0-9]*' | sort -u
CUDA_DISABLE_PTX_JIT=1 /usr/local/bin/app --self-test
CUDA_FORCE_PTX_JIT=1 CUDA_CACHE_DISABLE=1 /usr/local/bin/app --self-test
```

- Line 1: list the cubins in the binary; compare against the GPUs your fleet has (CI can fail if a target is missing).
- Line 2: list the PTX levels; there should be at least one for the newest architecture, so future GPUs can JIT.
- Line 3: on a CI GPU, run with PTX JIT disabled. If the binary has no cubin for this GPU, it fails here instead of silently JIT-compiling in production.
- Line 4: the reverse: ignore every cubin and JIT the PTX, with the cache off so the test really compiles. This proves the PTX path works on hardware you don't own yet. `CUDA_FORCE_PTX_JIT` overrides `CUDA_FORCE_JIT`, and `CUDA_DISABLE_PTX_JIT` overrides `CUDA_DISABLE_JIT` ([CUDA environment variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)).

Run the image itself in CI on the oldest driver branch you support, so check 1 (`NVIDIA_REQUIRE_CUDA`) and check 2 (driver vs toolkit) run for real; a job that only compiles in the `devel` image proves neither.

### Kubernetes - Device Plugin, DRA and the GPU Operator

**The GPU Operator** installs and upgrades the whole node stack as containers: "NVIDIA drivers (for CUDA)", the "Kubernetes device plugin for GPUs", the Container Toolkit, GPU Feature Discovery for node labels, DCGM-based monitoring, the MIG Manager and a validator ([GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html)). The driver itself can run as a driver container that builds or loads the kernel module on the host; precompiled driver containers went GA in 24.9, and open kernel modules became the default from R570 in 25.3 ([GPU Operator release notes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.7/release-notes.html)). Telemetry from its DCGM exporter is covered in [[GPU Energy Measurement and Telemetry]] and [[GPU Fault Tolerance in Production]].

**The device plugin** advertises `nvidia.com/gpu` counts and tells the toolkit which GPUs to inject. Its `deviceListStrategy` is one of `envvar` (default, via `NVIDIA_VISIBLE_DEVICES`), `volume-mounts`, `cdi-annotations` or `cdi-cri`; CDI strategies don't need the NVIDIA runtime, only a CDI-capable engine ([k8s-device-plugin v0.19.2](https://pkg.go.dev/github.com/NVIDIA/k8s-device-plugin@v0.19.2)). Its README warns: "If you do not request GPUs when you use the device plugin, the plugin exposes all the GPUs on the machine inside your container" — because CUDA images default to `NVIDIA_VISIBLE_DEVICES=all`, a pod that asks for no GPU can still see every GPU on the node under the `envvar` strategy. Sharing options:

| Mode | Isolation | Note |
|---|---|---|
| Time-slicing replicas | "nothing special is done to isolate workloads"; the plugin "simply creates 10 references to each GPU" | See [[GPU Preemption and Time-Slicing]] |
| MPS | "space partitioning"; experimental since v0.15.0, full GPUs only, not with MIG | See [[MIG and MPS - Sharing a GPU]] |
| MIG | Hardware partitions as separate resources | MIG Manager applies layouts; regenerate CDI after changes |
| DRA | Devices published with attributes, claimed by pods | GA API in Kubernetes 1.34; GPU Operator 26.7 deploys the DRA driver via `GPUCluster` |

Quotes from [k8s-device-plugin v0.19.2](https://pkg.go.dev/github.com/NVIDIA/k8s-device-plugin@v0.19.2). Gang placement, NVLink-domain topology and IMEX `ComputeDomain`s for GB200-class racks are covered in [[Gang and Topology-Aware Scheduling]] and [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]].

### HPC Clusters - Slurm with Pyxis and Enroot, and Apptainer

HPC centres usually skip a root daemon and run containers unprivileged.

- **Pyxis + Enroot (NVIDIA DGX SuperPOD).** "Pyxis extends the functionality of Slurm so that jobs can be launched directly into a container with srun", and "Enroot is a light-weight container-runtime that enables traditional container images to be run in unprivileged mode". Registry names separate host and path with `#` ([DGX SuperPOD user guide](https://docs.nvidia.com/dgx-superpod/user-guide-dgx-superpod/latest/containers.html)):

```bash
srun -N 2 --ntasks-per-node=8 --gpus-per-node=8 \
     --container-image=nvcr.io#nvidia/pytorch:26.07-py3 \
     --container-mounts=$PWD:/work \
     python /work/train.py
```

- Line 1: two nodes, eight ranks and eight GPUs each, allocated by Slurm's GPU resources.
- Line 2: Pyxis imports the NGC image and starts each rank inside it.
- Line 3: bind-mount the working directory; mount a shared `CUDA_CACHE_PATH` the same way.
- Line 4: every rank runs inside the container with the host's injected driver.

- **Apptainer.** `--nv` makes "the `/dev/nvidiaX` device entries" available and binds the host's CUDA libraries, found "through the `ldconfig` cache" from a list in `nvliblist.conf`; `--nvccli` instead calls `nvidia-container-cli` (experimental, can select specific GPUs or MIG devices); and `--device nvidia.com/gpu=...` reads the same CDI specs from `/etc/cdi` and `/var/run/cdi`. Its docs warn that distro-packaged drivers "are often outdated", which breaks newer CUDA images, and that very different libc versions in host and container cause errors ([Apptainer 1.5 GPU support](https://apptainer.org/docs/user/1.5/gpu.html)).

### Failure Modes and What They Mean

| Symptom | Likely cause | Fix |
|---|---|---|
| Container refuses to start with a CUDA requirement error | `NVIDIA_REQUIRE_CUDA` not met by the host driver | Upgrade the driver, use an older image, or (data center GPUs) rely on compat |
| `nvidia-smi` missing or "Failed to initialize NVML" in the container | `utility` missing from `NVIDIA_DRIVER_CAPABILITIES`, or a stale CDI spec after a driver change | Add the capability; restart `nvidia-cdi-refresh` |
| Error 35, insufficient driver | Driver older than the toolkit's major minimum and no usable compat | See [[CUDA Binary Compatibility and Fatbins#Errors and What They Mean|error table]] |
| Error 209, no kernel image | Fatbin lacks cubin and usable PTX for this GPU | Add `-gencode` targets; catch with `CUDA_DISABLE_PTX_JIT=1` in CI |
| Tools report the stub `libcuda.so` | Stub directory on `LD_LIBRARY_PATH` ahead of the injected driver | Remove `.../lib/stubs` from runtime paths |
| First request takes seconds to minutes | GPU re-init, lazy module load, or PTX JIT into an empty cache | Persistence daemon, warm-up, cubins, persistent `CUDA_CACHE_PATH` |
| Late out-of-memory at first call of a kernel | Lazy loading needs memory after the allocator took it all | Headroom, preload, or `EAGER` |
| A pod that asked for no GPU sees all GPUs | Image default `NVIDIA_VISIBLE_DEVICES=all` with the `envvar` strategy | Use a CDI or `volume-mounts` strategy; admission policy on the env var |

## ***Where It Is Now***
---
*As of December 2026, CDI is the default everywhere, the GPU Operator manages DRA as well as drivers, compat handling has been rebuilt after a critical escape, and image vendors are deciding case by case whether forward compatibility is worth its JIT cost.*

- **Container Toolkit 1.20.x.** 1.20.0 (about three months old as of Dec 2026, per its GitHub release page) moved compat detection to `libcuda.so` ELF metadata, validates IMEX channel requests in CDI and JIT-CDI mode, and can add a hook limiting EGL and Vulkan visibility; 1.20.1 makes `nvidia-cdi-refresh` create NVIDIA control device nodes first and run before Docker, containerd and CRI-O start, and adds MIG management device injection ([v1.20.0 release](https://newreleases.io/project/github/NVIDIA/nvidia-container-toolkit/release/v1.20.0), [Toolkit release notes](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html)). Tegra/Orin gained forward compatibility in containers in 1.19.0.
- **GPU Operator 26.7.** 26.7.3 ships Container Toolkit 1.20.2 and adds driver versions 580.196.11, 595.112.13 and 620.70.10, with 595.91.07 the base; 26.7.0 added Kubernetes 1.37 support and the `GPUCluster` resource for the DRA driver; 26.7.3 also brings DCGM Exporter 4.9.0, which "renames the default metrics to the DCGM 4.7 field names", a breaking change for dashboards ([GPU Operator release notes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.7/release-notes.html)).
- **Security track record.** 
  - CVE-2024-0132 and CVE-2024-0133, fixed in 1.16.2, which NVIDIA called critical and recommended for all users; CVE-2024-0134 to 0137 and CVE-2025-23359 followed in 1.17.x ([Toolkit release notes](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html)).
  - CVE-2025-23266 "NVIDIAScape" (CVSS 9.0, Jul 2025): the `enable-cuda-compat` `createContainer` hook inherited environment variables from the image, so a three-line Dockerfile setting `LD_PRELOAD` ran attacker code as root on the host. Affected toolkit ≤ 1.17.7 and GPU Operator ≤ 25.3.1; fixed in 1.17.8, with `disable-cuda-compat-lib-hook` as the stopgap ([Wiz, Jul 2025](https://wiz.io/blog/nvidia-ai-vulnerability-cve-2025-23266-nvidiascape)).
  - CVE-2026-24260 (published Jul 1, 2026): a time-of-check time-of-use race in the toolkit through 1.19.0, fixed in 1.19.1; Red Hat scores it 8.5, preliminary ([Red Hat](https://access.redhat.com/security/cve/CVE-2026-24260), [SentinelOne](https://www.sentinelone.com/vulnerability-database/cve-2026-24260/)).
- **Forward compatibility is being questioned.** Chainguard disabled it by default in its Triton images in 2026 to avoid JIT at start, and NVIDIA's own containers on GB10 (DGX Spark) show that compat doesn't cover non-data-center parts ([Chainguard](https://support.chainguard.dev/hc/en-us/articles/47781030985883--ACTION-REQUIRED-Chainguard-will-disable-CUDA-Forward-Compatibility-in-Triton-Server-images), [NVIDIA forums](https://forums.developer.nvidia.com/t/vllm-26-04-py3-compatibility-mode-is-unavailable-on-driver-580-173-02-no-dgx-dashboard-path-to-595-58/379168)). Toolkits are moving JIT to packaging time instead, e.g. CUDA 13.5's `nvprune --precompile` (see [[CUDA Binary Compatibility and Fatbins#Where It Is Now|Binary Compatibility]]).
- **Images.** Official CUDA images now cover Ubuntu 22.04 to 26.04, UBI/Rocky/Oracle 8 to 10, SUSE 16, Azure Linux 3 and Amazon Linux 2023 on x86-64 and Arm; `latest` is gone, so pulling `nvidia/cuda` without a tag fails ([nvidia/cuda](https://hub.docker.com/r/nvidia/cuda)).

## ***Trade-offs & Open Problems***
---
*The core tension is that the driver is shared, privileged host state while containers want to be self-contained and untrusted. Every convenience in between (compat libraries, injected tools, shared caches) adds start-up cost or attack surface.*

| Choice | Gains | Costs |
|---|---|---|
| Pin images to the node's driver | No compat, no surprises | Every toolkit upgrade waits for a fleet driver rollout (reboots) |
| Newer image + minor version compatibility | Toolkit upgrades without driver upgrades | No JIT of the newer PTX; some APIs return error 36 |
| Newer major + `cuda-compat` | Runs CUDA 13 on a 535 driver | Data center parts only; possible JIT at start; the compat hook has been an escape path |
| Cubins for every fleet GPU | No JIT anywhere | Image size and build time ([[Instruction Cache and Code Size on GPUs]]) |
| Persistent `CUDA_CACHE_PATH` | Warm starts after the first | Volumes to manage; shared caches are shared trust |
| Eager module loading | Predictable memory, no first-call stalls | Slower start, more memory for unused kernels |
| Time-slicing / MPS sharing | Higher utilization | Little or no isolation between tenants |

Open problems:

- **Privileged glue reading untrusted input.** The injection layer runs as root and must read the container's filesystem (to find compat libraries, symlinks, linker config). Three escapes in two years suggest this design needs either much less logic in the hook or stronger sandboxing of the hook itself. Hardening advice includes restricting which workloads can use the NVIDIA runtime class and read-only root filesystems ([SentinelOne](https://www.sentinelone.com/vulnerability-database/cve-2026-24260/)).
- **Defaults that leak GPUs.** An image-level `NVIDIA_VISIBLE_DEVICES=all` plus the default `envvar` strategy means GPU visibility is partly controlled by the image author, not the scheduler. CDI-based strategies fix this, but the default is still `envvar` in device plugin v0.19.
- **State the spec can't track.** CDI specs go stale after MIG reconfiguration or driver removal until regenerated by hand, so a node can advertise devices that no longer exist.
- **Caches across a fleet.** The compute cache is per driver version and per path. No built-in Kubernetes or CUDA mechanism distributes warm caches to a new node or tells a scheduler which nodes are warm; add-on tools such as Red Hat's MCV and GKM now ship caches per hardware target (see [[Kernel Cache Prewarming and Shipping JIT Caches]]).
- **Docs disagree.** Variable names (`CUDA_CACHE_MAXSIZE` vs `CUDA_CACHE_MAX_SIZE`) and dates (Chainguard's own page gives both March 6 and June 12, 2026 for its change) differ between sources; check the primary page before relying on a detail.
- **AMD's version.** ROCm containers inject `/dev/kfd` and `/dev/dri` and have their own toolkit and compatibility matrix; see [[ROCm and HIP]].

## ***Resources***
---
*Start with the Container Toolkit's CDI page and the Docker configuration page for how injection works, then the CUDA Compatibility guide and CUDA environment-variable appendix for what runs inside.*

**Primary docs**
- [NVIDIA Container Toolkit: Architecture Overview](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/arch-overview.html): NVIDIA, updated Sep 2026. Runtime, hook and CLI roles.
- [NVIDIA Container Toolkit: Support for CDI](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html): NVIDIA, updated Nov 2026. Spec generation, device names, refresh service.
- [NVIDIA Container Toolkit Release Notes (1.20.1)](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html): NVIDIA. Mode defaults, compat changes, CVEs per release.
- [Specialized Configurations with Docker](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/docker-specialized.html): NVIDIA. `NVIDIA_VISIBLE_DEVICES`, `NVIDIA_DRIVER_CAPABILITIES`, `NVIDIA_REQUIRE_*`.
- [CUDA Compatibility FAQ](https://docs.nvidia.com/deploy/cuda-compatibility/latest/frequently-asked-questions.html) and [Forward Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html): NVIDIA, updated Nov 2026.
- [CUDA Environment Variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html) and [Lazy Loading](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/lazy-loading.html): NVIDIA CUDA Programming Guide, v13.4 and v13.5.
- [Driver Persistence](https://docs.nvidia.com/deploy/driver-persistence/overview.html): NVIDIA, updated Nov 2026. GPU init cost and the persistence daemon.
- [GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html) and [26.7 release notes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.7/release-notes.html): NVIDIA.
- [NVIDIA k8s-device-plugin v0.19.2](https://pkg.go.dev/github.com/NVIDIA/k8s-device-plugin@v0.19.2): May 2026. Strategies and sharing modes.
- [nvidia/cuda images](https://hub.docker.com/r/nvidia/cuda): flavors, OS list, tag lifetime.
- [DGX SuperPOD: Using Containers](https://docs.nvidia.com/dgx-superpod/user-guide-dgx-superpod/latest/containers.html) and [Apptainer 1.5 GPU Support](https://apptainer.org/docs/user/1.5/gpu.html): the HPC paths.

**Security**
- [NVIDIAScape, CVE-2025-23266](https://wiz.io/blog/nvidia-ai-vulnerability-cve-2025-23266-nvidiascape): Wiz Research, Jul 2025. Clear write-up of the compat-hook escape.
- [CVE-2026-24260](https://access.redhat.com/security/cve/CVE-2026-24260): Red Hat, 2026.

**Practice**
- [Chainguard: disabling CUDA forward compatibility in Triton images](https://support.chainguard.dev/hc/en-us/articles/47781030985883--ACTION-REQUIRED-Chainguard-will-disable-CUDA-Forward-Compatibility-in-Triton-Server-images): Mar 2026. Why a vendor turned compat off.
- [cuVS: JIT compilation](https://docs.nvidia.com/cuvs/user-guide/field-guide/jit-compilation): NVIDIA. Persisting and sharing JIT caches.
- [CMake Discourse: linking against the libcuda stub](https://discourse.cmake.org/t/linking-against-cuda-cuda-driver-not-working-right-with-libcuda-stub-wants-libcuda-so-1-not-libcuda-so/7455): 2023. What the stub is and isn't.

## ***Related Notes***
---
*The neighbours: what's inside the fatbin, how GPUs are shared and scheduled, and what keeps the nodes healthy.*

- [[CUDA Binary Compatibility and Fatbins]] — The driver, toolkit and device-code rules this note applies to containers.
- [[PTX and SASS]] — What the cubins and PTX in a fatbin are, and `cuobjdump`.
- [[Instruction Cache and Code Size on GPUs]] — Why images grow, and lazy loading.
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] — Library-level JIT caches that also need persisting.
- [[MIG and MPS - Sharing a GPU]] — Partitions and sharing modes the device plugin and DRA expose.
- [[GPU Preemption and Time-Slicing]] — What time-slicing replicas actually do.
- [[GPU Fault Tolerance in Production]] — DCGM, Xids and node health under the GPU Operator.
- [[GPU Energy Measurement and Telemetry]] — DCGM exporter metrics from the operator's stack.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — IMEX channels injected into containers on NVL72 racks.
- [[Profiling with Nsight Compute and Nsight Systems]] — Profiling inside containers, and the stub-library trap.
- [[Benchmarking GPU Kernels Correctly]] — Warm-up, lazy loading and JIT in timed regions.
- [[ROCm and HIP]] — AMD's container and compatibility story.
- [[Containers, Namespaces and cgroups]] — The OS mechanisms GPU containers build on.
- [[Cluster Scheduling]] — DRA, device plugins and queueing for GPU jobs.
- [[Gang and Topology-Aware Scheduling]] — Placing multi-node GPU jobs and ComputeDomains.
- [[GPU Cluster Infrastructure]] — The clusters these images run on.
- [[Persistent Compiler Caches]] — Cache keys and cache security on the CPU side.
- [[Kernel Cache Prewarming and Shipping JIT Caches]] — Prewarming, packaging and signing Triton, torch.compile and other JIT caches for a fleet.
- [[CUDA API Interception and Virtual GPUs]] — `LD_PRELOAD` shims that cap memory per container (HAMi-core) and fake GPUs for CI.
