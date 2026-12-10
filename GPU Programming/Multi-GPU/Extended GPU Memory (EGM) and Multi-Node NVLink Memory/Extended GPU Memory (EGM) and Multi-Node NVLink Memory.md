---
aliases:
  - EGM
  - Extended GPU Memory
  - Multi-Node NVLink Memory
  - MNNVL
  - IMEX
  - Fabric Memory
tags:
  - gpu-programming
  - multi-gpu
  - nvlink
  - mnnvl
  - egm
  - imex
  - memory
  - grace-blackwell
status: complete
sources:
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/extended-gpu-memory.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html
  - https://docs.nvidia.com/cuda/archive/13.3.1/cuda-driver-api/group__CUDA__LOGICAL__ENDPOINT.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html
  - https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/
  - https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/overview.html
  - https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/imexchannels.html
  - https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/gettingstarted.html
  - https://docs.nvidia.com/multi-node-nvlink-systems/mnnvl-user-guide/overview.html
  - https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/overview.html
  - https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/nccl.html
  - https://docs.nvidia.com/nvshmem/api/latest/cft.html
  - https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-2110.html
  - https://developer.nvidia.com/blog/enhancing-application-portability-and-compatibility-across-new-platforms-using-nvidia-magnum-io-nvshmem-3-0/
  - https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/
  - https://developer.nvidia.com/blog/announcing-nvidia-dgx-gh200-first-100-terabyte-gpu-memory-system
  - https://developer.nvidia.com/blog/one-giant-superchip-for-llms-recommenders-and-gnns-introducing-nvidia-gh200-nvl32/
  - https://www.nvidia.com/en-us/data-center/gb200-nvl72/
  - https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/
  - https://arxiv.org/html/2408.11556v1
  - https://dnhkng.github.io/posts/gh200-benchmarking/
  - https://patchew.org/linux/20260223155514.152435-1-ankita@nvidia.com
  - https://docs.nvidia.com/dccpu/patches-config-guide/virt-platform-software-patches-config-addendum_grace.html
  - https://pretalx.com/kvm-forum-2025/talk/XVV8JS
  - https://arxiv.org/pdf/2609.27040
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Kinds of Memory a GPU Can Reach|Three Kinds of Memory a GPU Can Reach]]
    - [[#Virtual, Physical and Fabric Addresses|Virtual, Physical and Fabric Addresses]]
    - [[#NVLink Domains, IMEX Domains and Channels|NVLink Domains, IMEX Domains and Channels]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Paths a Load Can Take|The Paths a Load Can Take]]
    - [[#Who Does What - Fabric Manager, IMEX and the Driver|Who Does What: Fabric Manager, IMEX and the Driver]]
    - [[#Code - An EGM Allocation Shared Across Nodes|Code: An EGM Allocation Shared Across Nodes]]
    - [[#Worked Example - The Bottleneck Link|Worked Example: The Bottleneck Link]]
    - [[#Compute Fabric Transport - Memory With an Error Channel|Compute Fabric Transport: Memory With an Error Channel]]
    - [[#Setting Up IMEX Channels|Setting Up IMEX Channels]]
    - [[#EGM Under Virtualization|EGM Under Virtualization]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*On NVLink Switch systems such as GB200 NVL72, a GPU can load and store not only into its own HBM and its own Grace CPU's memory, but into any other GPU's HBM and any other Grace's LPDDR5X in the NVLink domain, even across separate servers. Extended GPU Memory (EGM) is the CUDA feature for the CPU-memory half of that; fabric handles plus the IMEX service are the plumbing that makes cross-node sharing work.*

- **What EGM is:** EGM uses NVLink-C2C and NVLink to give "efficient access to all system memory by GPUs, in both single-node and multi-node systems", "allowing physical memory allocation that can be accessed from any GPU thread within the setup" ([CUDA Programming Guide 4.19](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/extended-gpu-memory.html)). You allocate it with the virtual memory management (VMM) call `cuMemCreate` (or a memory pool) using the location type `CU_MEM_LOCATION_TYPE_HOST_NUMA`.
- **How far it reaches:** NVIDIA's 2022 Grace Hopper paper promised GPU threads could "address up to 150 TB of memory provided by all superchips in the NVLink network" ([NVIDIA, 2022](https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/)). A GB200 NVL72 rack has 13.4 TB of HBM3E plus 17 TB of LPDDR5X; a Vera Rubin NVL72 has 20.7 TB of HBM4 plus 54 TB of LPDDR5X ([GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/); [Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)).
- **How cross-node sharing works:** each server runs its own OS, so a process exports a `CU_MEM_HANDLE_TYPE_FABRIC` handle (CUDA 12.4+), ships it over MPI or TCP, and the peer imports and maps it. The IMEX daemon brokers the import; "IMEX channels" decide which users may share ([VMM chapter](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html); [IMEX guide](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/overview.html)).
- **What it costs:** a load runs at the slowest link on its path. Reading another superchip's CPU memory crosses NVLink, then that superchip's C2C link, then LPDDR5X (about 512 GB/s per GB200 Grace, shared by everyone reading it), versus about 8 TB/s from local HBM. On a quad GH200 node, transfers that cross both C2C and NVLink "never go above 60% of theoretical bandwidth" ([Fusco et al., 2024](https://arxiv.org/html/2408.11556v1)).
- **Where it is now (Nov 2026):** NCCL (since 2.25.2) and NVSHMEM use multi-node NVLink automatically; CUDA 13.3 and 13.4 added **Compute Fabric Transport**, an endpoint-based API whose operations return an error status instead of faulting; and EGM for virtual machines is still an out-of-tree Linux patch series under review.

## ***The Problem***
---
*HBM is fast but small, and every rack-scale NVLink system bolts several times more CPU memory onto the same fabric. The question is how a GPU in one server can use memory that physically belongs to another server, at NVLink speed rather than network speed, without one OS owning all of it.*

Three facts frame the problem:

| Fact | Numbers | Why it matters |
|---|---|---|
| HBM per GPU is limited | 186 GB per B200 (372 GB per two-GPU superchip), 288 GB per Rubin GPU ([GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/); [Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)) | Model weights, [[KV Cache]], embedding tables and optimizer state outgrow it |
| CPU memory is larger but slower | 480 GB LPDDR5X at up to 512 GB/s per GB200 superchip; 1.5 TB per Vera superchip | A pool 1.3x (GB200) to 2.6x (Vera Rubin) the rack's HBM sits one link away |
| Servers are separate OS domains | 18 compute trays per NVL72, "each with 2 Grace CPUs and 4 Blackwell GPUs" ([MNNVL user guide](https://docs.nvidia.com/multi-node-nvlink-systems/mnnvl-user-guide/overview.html)) | No single kernel's page table covers the rack, so cross-tray mappings need a broker |

Without multi-node NVLink, memory on another server is reached by RDMA through a NIC (see [[GPUDirect RDMA and Storage]]): a 400 Gb/s ConnectX-7 port carries 50 GB/s. A GB200 GPU's NVLink port carries 1.8 TB/s ("a communication speed of 1.8 TB/s per GPU", [tuning guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/overview.html)), so the fabric is worth reaching directly. But a raw physical address on another tray means nothing to the local OS, the local driver can't see the remote driver's allocations, and one tenant must not be able to map another tenant's memory. EGM, fabric handles and IMEX are NVIDIA's answers to those three issues.

## ***Foundations***
---
*Three ideas carry the topic: which memories a GPU can reach and over which links, how an address is translated when the memory lives on another server, and which administrative boundaries (NVLink domain, IMEX domain, IMEX channel) decide who may share.*

### Three Kinds of Memory a GPU Can Reach

| Memory | Owner | Path from a GPU | Programming model |
|---|---|---|---|
| Own HBM | the GPU | local | `cudaMalloc`, VMM |
| Own CPU's LPDDR5X | local Grace | NVLink-C2C | `malloc` through ATS, or EGM (see [[Coherent CPU-GPU Superchips]]) |
| Another GPU's HBM | peer GPU, same or other tray | NVLink through NVSwitch | peer access, VMM fabric handles (see [[Multi-GPU Communication - NVLink and NCCL]]) |
| Another CPU's LPDDR5X | peer Grace, same or other tray | NVLink to the peer GPU, then that GPU's C2C | EGM with fabric handles |

The last row is what makes EGM distinctive. Grace Hopper's architecture paper describes the path exactly: "to a peer CPU LPDDR5X (path via NVLink to peer GPU, then C2C to LPDDR5X)" ([NVIDIA, 2022](https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/)). The CPU memory is reached *through* a GPU, not through the CPUs' own interconnect.

### Virtual, Physical and Fabric Addresses

A normal load goes virtual address (VA) to physical address (PA). Multi-node NVLink adds a third kind, the **fabric address (FA)**, which names a location on the NVLink fabric itself. When a process exports memory, exporting establishes "a Virtual Address (VA) to Physical Address (PA) to Fabric Address (FA) mapping on the exporting node"; on the other side "the GPU driver on the importing node creates the requisite memory objects and establishes the VA-to-FA mapping", and an access then "generates NVLink packets to access the pertinent memory" ([IMEX overview](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/overview.html)). DGX GH200 described the same mechanism as "an NVLink page table" that lets threads address HBM and LPDDR5X on other superchips ([NVIDIA, May 2023](https://developer.nvidia.com/blog/announcing-nvidia-dgx-gh200-first-100-terabyte-gpu-memory-system)).

Plain English: the local GPU's page table points not at local DRAM but at a fabric address; the NVSwitch routes the packet to the GPU that owns that fabric address, and that GPU turns it back into a physical address in its HBM or its CPU's memory. This is the same VA/PA split from [[Virtual Memory and Paging]], with the switch fabric acting as one more level of indirection.

### NVLink Domains, IMEX Domains and Channels

- **NVLink domain:** the GPUs that can reach each other over NVLink; 72 GPUs in an NVL72 rack. CUDA 13.4 calls a set of mutually reachable GPUs a **clique** ([Compute Fabric Transport](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html)).
- **IMEX domain:** "a set of compute nodes connected by NVLink on which the nvidia-imex service has been installed and configured" through `nodes_config.cfg` ([IMEX overview](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/overview.html)). It can be smaller than the NVLink domain, which is how a scheduler gives each job its own slice of a rack (see [[Gang and Topology-Aware Scheduling]]).
- **IMEX channel:** a character device, `/dev/nvidia-caps-imex-channels/channelN`, that provides "user-based memory isolation in a multi-user environment within an IMEX domain". Exporter and importer must use the same channel, the driver picks "the lowest channel accessible by the user", and for isolation each user should see "exactly 1 `channelN` device" ([IMEX channels](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/imexchannels.html)).
- **Host NUMA ID:** EGM names CPU memory by the OS's NUMA node number, which is not the GPU's device ordinal; `CU_DEVICE_ATTRIBUTE_HOST_NUMA_ID` gives the node closest to a GPU ([EGM chapter](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/extended-gpu-memory.html); see [[NUMA]]).

## ***How We Got Here***
---
*The idea arrived with Grace Hopper in 2022 as a 256-superchip promise, shipped first in DGX GH200, and became mainstream with GB200 NVL72. Software caught up in steps: fabric handles in 2024, library support in 2024 to 2025, and an error-reporting transport in 2026.*

```mermaid
timeline
    title GPU-addressable memory across an NVLink fabric
    2022 : Grace Hopper paper : EGM, up to 150 TB over 256 superchips
    2023 : DGX GH200 : 256 superchips, 144 TB shared
         : GH200 NVL32 : 19.5 TB NVLink-addressable
    2024 : CUDA 12.4 fabric handles : cross-node VMM sharing via IMEX
         : GB200 NVL72 : 72 GPUs, 13.4 TB HBM + 17 TB LPDDR5X
         : NVSHMEM 2.11 and 3.0 : experimental, then multi-rack MNNVL
    2025 : NCCL 2.25.2 : GB200 MNNVL support
         : EGM VM patches v1 : vfio nvgrace-egm RFC
    2026 : CUDA 13.3 and 13.4 : Compute Fabric Transport
         : Vera Rubin NVL72 : 20.7 TB HBM4 + 54 TB LPDDR5X
```

- **2022, the promise.** The Grace Hopper paper introduced EGM: "All GPUs can access EGM at the minimum of GPU-GPU NVLink or NVLink-C2C speed", with GPU threads able to reach "all memory resources available over the NVSwitch fabric", LPDDR5X and HBM3, "at 450 GB/s". A two-level NVSwitch fat tree was to join "up to 256 Grace Hopper Superchips" ([NVIDIA, Nov 2022](https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/)).
- **2023, the first systems.** DGX GH200 joined 256 superchips with a "two-level, non-blocking, fat-tree NVLink fabric" so that 144 TB was accessible to the GPU shared-memory model ([NVIDIA, May 2023](https://developer.nvidia.com/blog/announcing-nvidia-dgx-gh200-first-100-terabyte-gpu-memory-system)). GH200 NVL32, built for AWS, offered "32 x 624 GB, or 19.5 TB of NVLink addressable memory" and claimed up to 7.9x training speed for recommenders with 10 TB embedding tables versus four HGX H100 servers ([NVIDIA, Nov 2023](https://developer.nvidia.com/blog/one-giant-superchip-for-llms-recommenders-and-gnns-introducing-nvidia-gh200-nvl32/)).
- **2024, the API.** CUDA 12.4 added `CU_MEM_HANDLE_TYPE_FABRIC`, which "enables sharing allocations not only intra-node" but across nodes when IMEX is running ([VMM chapter](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html)). GB200 NVL72 made 72-GPU NVLink domains the standard AI rack. NVSHMEM 2.11 added experimental MNNVL support "when all PEs are connected using the same NVLink network" ([2.11 notes](https://docs.nvidia.com/nvshmem/release-notes-install-guide/release-notes/release-2110.html)), and NVSHMEM 3.0 (Sep 2024) extended that to several NVL72 racks joined by RDMA ([NVIDIA, Sep 2024](https://developer.nvidia.com/blog/enhancing-application-portability-and-compatibility-across-new-platforms-using-nvidia-magnum-io-nvshmem-3-0/)).
- **2025, libraries and VMs.** "GB200 MNNVL is supported in NCCL version 2.25.2 and later" ([NCCL tuning](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/nccl.html)). NVIDIA posted the first Linux patches to pass EGM through to virtual machines (Sep 2025) and presented the vGPU design for Grace Blackwell at KVM Forum 2025 ([KVM Forum](https://pretalx.com/kvm-forum-2025/talk/XVV8JS)).
- **2026, an error channel.** The CUDA 13.3 driver API added the logical-endpoint functions, and CUDA 13.4 (Sep 2026) documented them as Compute Fabric Transport ([13.3 driver API](https://docs.nvidia.com/cuda/archive/13.3.1/cuda-driver-api/group__CUDA__LOGICAL__ENDPOINT.html); [NVIDIA, Sep 2026](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/)).

## ***How It Works***
---
*A cross-node load is an ordinary GPU load whose page-table entry points at a fabric address. The interesting parts are who sets that mapping up (Fabric Manager, IMEX and the driver), how you request it (VMM with host-NUMA locations and fabric handles), and how fast it goes (the slowest link on the path).*

### The Paths a Load Can Take

```mermaid
flowchart LR
    subgraph T1["Compute tray A"]
        GA["GPU A0"] --- HA[("HBM A0")]
        GA -- "NVLink-C2C" --- CA["Grace A"]
        CA --- LA[("LPDDR5X A")]
    end
    subgraph SW["NVLink Switch trays"]
        NVS{{"NVSwitch"}}
    end
    subgraph T2["Compute tray B"]
        GB["GPU B0"] --- HB[("HBM B0")]
        GB -- "NVLink-C2C" --- CB["Grace B"]
        CB --- LB[("LPDDR5X B")]
    end
    GA -- "NVLink 1.8 TB/s" --- NVS
    NVS -- "NVLink 1.8 TB/s" --- GB
```

From GPU A0's point of view:

1. **HBM A0:** local, about 8 TB/s (16 TB/s per two-GPU superchip).
2. **LPDDR5X A:** one hop over C2C; the Grace's memory delivers up to 512 GB/s in total.
3. **HBM B0:** GPU A0 → NVSwitch → GPU B0's HBM, up to 900 GB/s each way.
4. **LPDDR5X B:** GPU A0 → NVSwitch → GPU B0 → C2C → Grace B's memory. This is the EGM path, and it consumes NVLink bandwidth on both GPUs and C2C bandwidth on tray B.

The guide says local "memory accesses occur via the local high-bandwidth NVLink-C2C", while "for remote memory accesses, GPU NVLink and, in some cases, NVLink-C2C are used". It adds that mapping memory as EGM costs nothing and "accessing a remote socket's system memory mapped as EGM is going to be faster", because the traffic takes the GPUs' NVLinks ([EGM chapter](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/extended-gpu-memory.html)). The 2-GH200 measurement below shows why: without a GPU NVLink path, remote CPU memory falls to the CPU-to-CPU link.

### Who Does What - Fabric Manager, IMEX and the Driver

| Component | Job | Data path? |
|---|---|---|
| **Fabric Manager** | "coordinates with the GPU driver to initialize the GPUs and configure NVLink port mapping and routing" | No |
| **NVLink Subnet Manager** | "discovers the NVLink topology and assigns logical identifiers (LID)" and programs switch forwarding tables | No |
| **IMEX daemon** | Brokers export and import across OS domains; "doesn't rely on CUDA but communicates across compute nodes using TCP and gRPC" | No |
| **GPU driver** | Builds the VA → FA mapping on import; enforces IMEX channels | Sets it up |
| **NVLink + NVSwitch** | "Inter-GPU memory read and writes are over the NVLink backplane" | Yes |

Sources: [MNNVL user guide](https://docs.nvidia.com/multi-node-nvlink-systems/mnnvl-user-guide/overview.html), [IMEX overview](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/overview.html).

```mermaid
sequenceDiagram
    participant PA as Process on tray A
    participant DA as Driver A
    participant IM as IMEX daemons
    participant DB as Driver B
    participant PB as Process on tray B
    PA->>DA: cuMemCreate (HOST_NUMA or DEVICE, FABRIC handle)
    DA-->>PA: VA to PA to FA mapping
    PA->>DA: cuMemExportToShareableHandle
    PA->>PB: fabric handle bytes (MPI, NCCL bootstrap, TCP)
    PB->>DB: cuMemImportFromShareableHandle
    DB->>IM: import request (checked against IMEX channel)
    IM-->>DB: mapping info from tray A over TCP/gRPC
    PB->>DB: cuMemAddressReserve, cuMemMap, cuMemSetAccess
    Note over PB,PA: kernels on tray B now load and store over NVLink
```

The point to remember: IMEX and the handle exchange are control plane, done once per allocation. After mapping, loads and stores go straight over NVLink with no CPU or daemon in the path. "NVLink multi-node jobs will fail if the IMEX service is not properly initialized" (IMEX overview).

### Code - An EGM Allocation Shared Across Nodes

This follows the steps in the EGM and VMM chapters of the CUDA Programming Guide. Error checks are omitted.

```cpp
// --- On tray A: allocate CPU memory near GPU `dev`, shareable across the fabric ---
int numaId;
cuDeviceGetAttribute(&numaId, CU_DEVICE_ATTRIBUTE_HOST_NUMA_ID, dev);    // 1

CUmemAllocationProp prop = {};
prop.type                 = CU_MEM_ALLOCATION_TYPE_PINNED;               // 2
prop.location.type        = CU_MEM_LOCATION_TYPE_HOST_NUMA;              // 3
prop.location.id          = numaId;
prop.requestedHandleTypes = CU_MEM_HANDLE_TYPE_FABRIC;                   // 4

size_t gran;
cuMemGetAllocationGranularity(&gran, &prop, CU_MEM_ALLOC_GRANULARITY_MINIMUM);
size_t size = (bytes + gran - 1) / gran * gran;                          // 5

CUmemGenericAllocationHandle h;
cuMemCreate(&h, size, &prop, 0);                                         // 6

CUmemFabricHandle fh;
cuMemExportToShareableHandle(&fh, h, CU_MEM_HANDLE_TYPE_FABRIC, 0);      // 7
MPI_Send(&fh, sizeof(fh), MPI_BYTE, peerRank, 0, MPI_COMM_WORLD);        // 8

// --- On tray B: import and map it for a local GPU ---
CUmemFabricHandle fh;
MPI_Recv(&fh, sizeof(fh), MPI_BYTE, srcRank, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
CUmemGenericAllocationHandle imported;
cuMemImportFromShareableHandle(&imported, &fh, CU_MEM_HANDLE_TYPE_FABRIC); // 9

CUdeviceptr ptr;
cuMemAddressReserve(&ptr, size, 0, 0, 0);                                // 10
cuMemMap(ptr, size, 0, imported, 0);

CUmemAccessDesc acc = {};
acc.location.type = CU_MEM_LOCATION_TYPE_DEVICE;
acc.location.id   = localDev;
acc.flags         = CU_MEM_ACCESS_FLAGS_PROT_READWRITE;
cuMemSetAccess(ptr, size, &acc, 1);                                      // 11
// Kernels on localDev can now dereference (T*)ptr.
```

Line by line:

1. Ask which NUMA node (which Grace's memory) sits closest to this GPU. EGM names memory by NUMA node, not by GPU.
2. Pinned: the pages never move or swap, which the fabric needs because remote GPUs will hold their physical location.
3. `HOST_NUMA` is what makes this EGM: the physical pages come from that Grace's LPDDR5X, not from HBM. Swap in `CU_MEM_LOCATION_TYPE_DEVICE` and you share HBM instead; everything else stays the same.
4. Ask for a fabric handle so the allocation can be exported beyond this OS. Check `CU_DEVICE_ATTRIBUTE_HANDLE_TYPE_FABRIC_SUPPORTED` first; it can report unsupported when IMEX channels are misconfigured ([13.4 release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html)).
5. Round up to the allocation granularity. EGM maps with 2 MB pages.
6. Create the physical allocation. Nothing is mapped yet.
7. Turn the allocation into an opaque, fixed-size blob that another node's driver can resolve.
8. Ship the blob over any channel. The guide's example uses MPI; the size must travel too.
9. The importing driver asks IMEX for the mapping; this is where the IMEX channel permission check happens.
10. Reserve local virtual address space and map the imported allocation into it.
11. Grant the local GPU read and write. Otherwise "access to the mapped space would result in a crash" ([EGM chapter](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/extended-gpu-memory.html)). The guide's example repeats this for all eight GPUs on the importing node.

On a single node you can skip the fabric handle and use a memory pool instead: `cudaMemPoolCreate` with `cudaMemLocationTypeHostNuma`, `cudaMemPoolSetAccess` for peers, then `cudaMallocAsync` (same chapter; see [[Streams, Events and Async Execution]]).

### Worked Example - The Bottleneck Link

A load's bandwidth is set by the slowest link it crosses, divided among everyone sharing that link:

$$B_\text{eff} \approx \frac{\min_i B_i}{n}$$

where $B_i$ are the per-direction bandwidths of the links on the path and $n$ is the number of streams sharing the bottleneck. Plain English: a chain is as wide as its narrowest link, and a crowd at that link shares it.

**Grace Hopper (theory).** NVLink-C2C is 450 GB/s per direction and Hopper's NVLink is 450 GB/s per direction, so EGM reads cap at $\min(450, 450) = 450$ GB/s, matching NVIDIA's "at 450 GB/s" ([NVIDIA, 2022](https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/)).

**Quad GH200 node (measured).** On CSCS's Alps, four GH200s are joined by NVLink, and each Hopper's 18 links are split equally three ways, so each peer pair gets 6 links, about 150 GB/s per direction (18 × 25 GB/s ÷ 3, our arithmetic). Fusco et al. found local LPDDR5X reads from the GPU reached 93% of the 450 GB/s C2C limit, while "operations that cross both the C2C interconnect and NVLink incur considerable overheads and never go above 60% of theoretical bandwidth" ([Fusco et al., 2024](https://arxiv.org/html/2408.11556v1)).

**Two GH200s with no GPU NVLink (measured).** On a dual-GH200 box linked only CPU to CPU, local C2C host-to-device ran at 377 GB/s, but the remote socket's Grace memory delivered 133 GB/s, roughly 2.8x slower ([Ng, Apr 2026](https://dnhkng.github.io/posts/gh200-benchmarking/)). This is what EGM's NVLink routing avoids.

**GB200 NVL72 (theory).** One GPU wants 100 GB of embedding rows that live in another tray's Grace memory:

| Where the rows live | Bottleneck | Bandwidth | Time for 100 GB |
|---|---|---|---|
| Own HBM | HBM | ≈ 8,000 GB/s | 12.5 ms |
| Peer GPU HBM, other tray | NVLink, one direction | 900 GB/s | 111 ms |
| Peer Grace LPDDR5X, one reader | Grace memory | ≤ 512 GB/s | ≥ 195 ms |
| Peer Grace LPDDR5X, 8 GPUs reading it | Grace memory ÷ 8 | ≤ 64 GB/s | ≥ 1.56 s |
| Over a 400 Gb/s NIC (RDMA) | NIC | 50 GB/s | 2 s |

Numbers from the [GB200 NVL72 specs](https://www.nvidia.com/en-us/data-center/gb200-nvl72/) and [tuning guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/overview.html); the times are our arithmetic and ignore the further loss the Alps study measured on mixed paths. The lesson: EGM beats the network even when crowded, but a single Grace's memory is a shared, narrow resource. Spread hot data across many Graces, keep the hottest in HBM, and treat EGM as a capacity tier (the [[Roofline Model and Arithmetic Intensity|roofline]] ceiling drops by 16x or more for kernels that stream from it).

### Compute Fabric Transport - Memory With an Error Channel

*Mapped remote memory has a flaw at rack scale: a lost packet or a link reset can only surface as a memory fault that kills the context. Compute Fabric Transport (CFT) replaces the mapping with named endpoints and operations that report failure.*

The CUDA 13.4 guide names two limits of the VMM model: "Virtual addresses provide no error propagation channel", since the hardware "delivers either the data or a memory fault" and a fault is reported "by destroying either the context or the entire application"; and "Virtual addresses also name only memory", so non-memory fabric resources are out of reach ([CFT chapter](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html)). CFT's model:

| Concept | Meaning |
|---|---|
| Logical endpoint | A named transport object, identified by a process-local 32-bit id |
| Handle | (endpoint id, 64-bit offset), used in place of a peer pointer |
| Unicast / multicast endpoint | One owner device, or one replica per team member |
| Clique | GPUs mutually reachable at the needed capability; imports fail across cliques |
| Counted operation | A put that bumps a byte counter at the destination, so the receiver can poll for completion |

Device code issues `fabric_try_put`, `fabric_try_get`, `fabric_try_red`, `fabric_try_pullred` and `fabric_try_atom` through `cuda::ptx`. Puts, gets and reductions "move data in 16-byte units", completion is tracked on a shared-memory `mbarrier` (as with [[TMA and Asynchronous Copies]]), and fabric operations "allow applications to handle errors at the program thread level". Fabric writes go through a separate fabric proxy, so reading the destination through a normal pointer needs `cuda::ptx::fence_proxy_generic_fabric_alias` with release/acquire semantics (see [[CUDA Memory Model and Atomics]]).

Sharing still rides on IMEX: exporting endpoints across processes or nodes requires "the NVIDIA IMEX daemon to be running and IMEX channels to be configured". The guide calls CFT "primarily intended for developers writing such communication libraries", meaning NCCL and NVSHMEM, and "CFT is only available through the CUDA Driver API" ([NVIDIA, Sep 2026](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/)); application code should normally call those libraries. The full API, error model and fence rules are in [[Compute Fabric Transport and Logical Endpoints]].

### Setting Up IMEX Channels

Channels are created by an administrator, not by CUDA, and they do not survive a reboot ([IMEX channels](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/imexchannels.html)):

```bash
grep nvidia-caps-imex-channels /proc/devices          # 1: find the major number
sudo mkdir -p /dev/nvidia-caps-imex-channels           # 2
sudo mknod /dev/nvidia-caps-imex-channels/channel0 c <major> 0   # 3
sudo systemctl start nvidia-imex                       # 4
```

1. The driver registers a character device; "the major number can differ between nodes".
2. Create the directory the driver looks in.
3. Create channel 0. Alternatively, load the driver with `NVreg_CreateImexChannel0=1` for single-user setups. Every node needs matching channel assignments per user; "misconfiguration of these channels and user assignments will result in `ILLEGAL STATE` errors on multi-node memory imports".
4. Start the IMEX service after listing every node's address in `/etc/nvidia-imex/nodes_config.cfg`; the installer does not create that file ([Getting started](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/gettingstarted.html)).

In practice, Slurm and the Kubernetes DRA driver's ComputeDomain do this per job (see [[Gang and Topology-Aware Scheduling]]), and DCGM health watches include the IMEX daemon (see [[GPU Fault Tolerance in Production]]).

### EGM Under Virtualization

Bare-metal EGM lets the host OS own the CPU memory. To give EGM to virtual machines, NVIDIA's patch series splits each socket's memory in firmware into a small **Hypervisor region**, which is all the host kernel sees at boot, and a large **Hypervisor-Invisible (EGM) region** reserved for VMs. A new `nvgrace-egm` driver exposes each region as `/dev/egmX` for QEMU to use as guest memory, zeroes it on first open and tracks poisoned pages ([RFC v2, Feb 2026](https://patchew.org/linux/20260223155514.152435-1-ankita@nvidia.com)). VFIO maintainer Alex Williamson questioned the separate character device in March 2026 and proposed exposing EGM as a device-specific VFIO region on the GPU instead (same thread). NVIDIA's platform guide lists the patches as "non-upstream" with a minimum kernel "ETA v7.2" and `CONFIG_NVGRACE_EGM=m` ([Grace virtualization addendum](https://docs.nvidia.com/dccpu/patches-config-guide/virt-platform-software-patches-config-addendum_grace.html); see [[Virtualization and Hypervisors]]).

## ***Where It Is Now***
---
*As of November 2026: multi-node NVLink memory is routine inside NCCL and NVSHMEM on GB200 and GB300 NVL72, EGM is a documented but niche CUDA feature, and the frontier is fault-tolerant fabric operations and EGM for VMs.*

- **CUDA 13.5** (guide updated Oct 31, 2026) documents fabric handles, IMEX channels and multi-node multicast in the VMM chapter; EGM and CFT have their own chapters ([VMM chapter](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html)). CUDA 13.4's release notes add `CU_DEVICE_ATTRIBUTE_LOGICAL_ENDPOINT_SUPPORTED_HANDLE_TYPES` and list `CU_DEVICE_ATTRIBUTE_HOST_NUMA_MULTINODE_IPC_SUPPORTED` in a known issue, a sign that cross-node host-NUMA sharing has become a first-class capability flag ([13.4 release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html)).
- **CDMM is the default** on hardware-coherent platforms since CUDA 13.4: "the driver now defaults to Coherent Driver-based Memory Management (CDMM) instead of NUMA", with NUMA mode still available through a module parameter ([NVIDIA, Sep 2026](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/)); see [[Coherent CPU-GPU Superchips]] for what that changes.
- **Libraries do it for you.** NCCL detects NVLink domains on MNNVL systems and picks algorithms automatically; `NCCL_MNNVL_ENABLE=0` falls back to InfiniBand or RoCE ([NCCL tuning](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/nccl.html)). NVSHMEM can route symmetric-heap traffic through CFT handles (off by default; CUDA 13.3+ for bulk operations, 13.4+ for atomics, SM100+), but "EGM and static or non-VMM memory are not supported for logical endpoints", and CFT handles in NVSHMEM "do not provide fabric error reporting or recovery" ([NVSHMEM CFT](https://docs.nvidia.com/nvshmem/api/latest/cft.html); see [[GPU-Initiated Communication with NVSHMEM]]).
- **Hardware.** Vera Rubin NVL72 began volume shipments in Q4 2026 (see [[Coherent CPU-GPU Superchips]]), with 54 TB of LPDDR5X behind 1.8 TB/s NVLink-C2C per superchip and 3 TB/s NVLink 6 per GPU, NVIDIA's revised shipping figures (3.6 TB/s was preliminary) ([Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/); see [[Vera Rubin Architecture]]). The EGM pool is now 2.6x the rack's HBM, up from 1.3x on GB200.
- **Virtual machines.** EGM passthrough remains an RFC under review (v2, Feb 2026), not upstream.
- **Research.** Most memory-pooling work still targets peer HBM rather than CPU memory: Berkeley's EMA lets NVLink-connected GPUs lend and reclaim HBM slices for vLLM and reports up to 52% higher throughput than static partitioning, measured on A100 servers rather than NVL72 ([Xu, Xia and Stoica, 2026](https://arxiv.org/pdf/2609.27040)). Published measurements of EGM itself on GB200 remain scarce; the best public numbers are still GH200 studies.

## ***Trade-offs & Open Problems***
---
*EGM and fabric memory make the rack look like one big address space, but not like one uniform memory: bandwidth varies 10x or more by path, failures surface as faults, and placement is left to you.*

- **Non-uniform by an order of magnitude.** Local HBM, peer HBM and peer LPDDR5X differ by roughly 8x to 16x in bandwidth, and mixed C2C+NVLink paths lose more in practice. Nothing migrates pages for you across nodes; this is explicit placement, unlike [[Unified Memory]].
- **One Grace is a shared choke point.** A single superchip's 512 GB/s is shared by its own CPU, its two GPUs and every remote reader. Hot data must be striped.
- **TLB reach.** "EGM is mapped with 2MB pages. Therefore, users may encounter more TLB misses when accessing very large allocations" ([EGM chapter](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/extended-gpu-memory.html)). Random access over terabytes multiplies page walks.
- **Container pitfalls.** "Using `cgroups` to limit available devices will block routing over EGM and cause performance issues"; the guide points to `CUDA_VISIBLE_DEVICES` instead (same source). That clashes with how many container runtimes isolate GPUs.
- **Failure semantics.** With mapped memory, a fabric fault kills the context. CFT adds per-operation status but only for code written against endpoints, and NVSHMEM's use of it does not yet surface errors. The larger the NVLink domain, the more this matters (see [[GPU Fault Tolerance in Production]]).
- **Operational weight.** IMEX daemons, node lists, per-user channels recreated at every boot, Fabric Manager and NVLSM must all agree. Misconfiguration shows up as `insufficient permission` or `ILLEGAL STATE` errors, or fabric support silently reported missing.
- **Isolation is by convention.** If a shared channel 0 is world-accessible, users with their own channels can fall back to it "and not be isolated from each other" ([IMEX channels](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/imexchannels.html)).
- **Comparison with CXL.** [[CXL Memory Pooling and Sharing]] pools memory behind a CPU-attached standard link; EGM pools CPU memory behind GPUs on a proprietary fabric. Which model wins for disaggregated memory ([[Disaggregated Systems]]) at rack scale is open.
- **Open questions:** how frameworks should tier KV caches and embeddings across HBM, local LPDDR5X and remote LPDDR5X (today's managers stop at local tiers; see [[Tiered Memory for LLM Serving - HBM, CPU and Remote Tiers]]); whether CFT's error channel becomes the default path for collectives; and how the EGM virtualization interface settles upstream.

## ***Resources***
---
*Primary NVIDIA documentation first, then the measurements, then the history.*

**Primary documentation**
- [CUDA Programming Guide: Extended GPU Memory](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/extended-gpu-memory.html) (13.4): platforms, host-NUMA allocation, multi-node example.
- [CUDA Programming Guide: Virtual Memory Management](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/virtual-memory-management.html) (13.5): fabric handles, IMEX channels, multicast.
- [CUDA Programming Guide: Compute Fabric Transport](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/compute-fabric-transport.html) (13.4) and the [logical endpoint driver API](https://docs.nvidia.com/cuda/archive/13.3.1/cuda-driver-api/group__CUDA__LOGICAL__ENDPOINT.html) (13.3).
- [CUDA 13.4 release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html) and the [CUDA 13.4 announcement](https://developer.nvidia.com/blog/cuda-toolkit-13-4-adds-windows-on-arm-support-and-greater-control-over-shared-gpus/) (Sep 2026).
- IMEX guide: [overview](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/overview.html), [channels](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/imexchannels.html), [getting started](https://docs.nvidia.com/multi-node-nvlink-systems/imex-guide/gettingstarted.html).
- [MNNVL user guide](https://docs.nvidia.com/multi-node-nvlink-systems/mnnvl-user-guide/overview.html) and [GB200 NVL multi-node tuning guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/overview.html), including its [NCCL page](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/nccl.html).
- [Using CFT handles with NVSHMEM](https://docs.nvidia.com/nvshmem/api/latest/cft.html).
- Specs: [GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/), [Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/).

**Measurements**
- [Understanding Data Movement in Tightly Coupled Heterogeneous Systems](https://arxiv.org/html/2408.11556v1): Fusco, Khalilov, Chrapek, Chukkapalli, Schulthess, Hoefler, Aug 2024. Quad GH200 on Alps.
- [What 2x GH200 delivers: memory paths for LLM inference](https://dnhkng.github.io/posts/gh200-benchmarking/): Ng, Apr 2026 (updated Nov 2026). Every path on a CPU-linked GH200 pair.
- [EMA: Elastic and Performance Transparent Memory Across GPUs](https://arxiv.org/pdf/2609.27040): Xu, Xia, Stoica, 2026. Peer-HBM pooling for LLM serving.

**History and announcements**
- [NVIDIA Grace Hopper Superchip Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/): NVIDIA, Nov 2022. EGM's introduction and the access paths.
- [Announcing NVIDIA DGX GH200](https://developer.nvidia.com/blog/announcing-nvidia-dgx-gh200-first-100-terabyte-gpu-memory-system): NVIDIA, May 2023.
- [Introducing NVIDIA GH200 NVL32](https://developer.nvidia.com/blog/one-giant-superchip-for-llms-recommenders-and-gnns-introducing-nvidia-gh200-nvl32/): NVIDIA, Nov 2023.
- [NVSHMEM 3.0](https://developer.nvidia.com/blog/enhancing-application-portability-and-compatibility-across-new-platforms-using-nvidia-magnum-io-nvshmem-3-0/): NVIDIA, Sep 2024. MNNVL across racks.

**Virtualization**
- [Add virtualization support for EGM, RFC v2](https://patchew.org/linux/20260223155514.152435-1-ankita@nvidia.com): Agrawal (NVIDIA), Feb 2026, with Williamson's review.
- [Grace virtualization patches addendum](https://docs.nvidia.com/dccpu/patches-config-guide/virt-platform-software-patches-config-addendum_grace.html): NVIDIA.
- [NVIDIA vGPU Support on Grace Blackwell Superchip](https://pretalx.com/kvm-forum-2025/talk/XVV8JS): KVM Forum, Sep 2025.

## ***Related Notes***
---
*EGM sits where three notes meet: the superchip's coherent link, the NVLink fabric between GPUs, and the VMM API that maps memory across processes.*

- [[Coherent CPU-GPU Superchips]] — NVLink-C2C, ATS and CDMM inside one superchip; EGM extends that memory across the fabric.
- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink, NVSwitch, peer access, multicast and NCCL, which uses MNNVL automatically.
- [[GPU-Initiated Communication with NVSHMEM]] — Symmetric heaps over MNNVL and the CFT-handle path.
- [[Unified Memory]] — Page migration and HMM, the automatic alternative to explicit placement.
- [[GPUDirect RDMA and Storage]] — The network path EGM avoids, and still the path between NVLink domains.
- [[CUDA Memory Model and Atomics]] — Scopes and proxy fences that CFT's ordering rules build on.
- [[TMA and Asynchronous Copies]] — `mbarrier` completion, reused by fabric operations.
- [[Streams, Events and Async Execution]] — Stream-ordered pools, one way to allocate EGM.
- [[GPU Memory Hierarchy]] — Where EGM sits below HBM as a capacity tier.
- [[Roofline Model and Arithmetic Intensity]] — Why a 16x lower bandwidth ceiling matters.
- [[Blackwell Architecture]] — The GPUs in GB200 and GB300 NVL72.
- [[MIG and MPS - Sharing a GPU]] — Sharing within a GPU; IMEX channels handle sharing across the fabric.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Expert-parallel traffic that rack-scale NVLink speeds up.
- [[KV Cache]] — A main candidate for tiering into CPU memory.
- [[Tiered Memory for LLM Serving - HBM, CPU and Remote Tiers]] — How KV managers tier across HBM, Grace LPDDR5X and storage today.
- [[Gang and Topology-Aware Scheduling]] — Slurm blocks, IMEX channels per job and Kubernetes ComputeDomains.
- [[GPU Cluster Infrastructure]] — NVL72 racks and the networks between them.
- [[GPU Fault Tolerance in Production]] — DCGM IMEX watches and NVLink failures.
- [[NUMA]] — The OS view of host NUMA nodes that EGM allocations name.
- [[Virtual Memory and Paging]] — The VA/PA mechanics the fabric address extends.
- [[Virtualization and Hypervisors]] — The VFIO and QEMU side of EGM passthrough.
- [[CXL Memory Pooling and Sharing]] — The CPU-side standard for pooled memory.
- [[Disaggregated Systems]] — The broader idea of memory as a rack-level resource.
- [[Embedding Tables and Recommender Data Loading on GPUs]] — The recommender tables that rack-scale memory was pitched at.
- [[NCCL Device API and GPU-Initiated Networking]] — NCCL's CFT device helpers built on CUDA logical endpoints.
- [[Compute Fabric Transport and Logical Endpoints]] — CUDA's handle-based fabric transport with per-operation error status.
- [[GPU TLBs, Page Size and Huge Pages]] — TLB reach and page sizes behind EGM's 2 MB mappings.
