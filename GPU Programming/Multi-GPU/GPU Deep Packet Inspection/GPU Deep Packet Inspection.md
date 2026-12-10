---
aliases:
  - GPU DPI
  - GPU Intrusion Detection
  - GPU Packet Processing
tags:
  - gpu-programming
  - multi-gpu
  - networking
  - deep-packet-inspection
  - intrusion-detection
  - gpudirect
  - dpdk
  - doca
status: complete
sources:
  - https://www.ics.forth.gr/_pdf/brochures/gnort.raid08.pdf
  - https://sites.cs.ucsb.edu/~ravenben/classes/276/papers/hjp10.pdf
  - https://projects.ics.forth.gr/dcs/Activities/papers/midea.css11.pdf
  - https://shader.kaist.edu/kargus/
  - https://hacking.kaist.ac.kr/pubs/2012/jamshed:kargus-slides.pdf
  - https://reproducibility.cs.arizona.edu/v2/data/ccs12_JamshedLMYKLYP12_bib.html
  - https://developer.download.nvidia.com/GTC/PDF/GTC2012/PresentationPDF/S0054-GTC2012-PFAC-GPU-Algorithm.pdf
  - https://www.csd.uoc.gr/~gvasil/papers/gaspp.atc14.pdf
  - https://www.pdl.cmu.edu/ftp/associated/gopt_nsdi.pdf
  - https://chhwang.github.io/pubs/nsdi17_go.pdf
  - https://blog.acolyer.org/2020/11/16/pigasus/
  - https://www.usenix.org/conference/osdi20/presentation/zhao-zhipeng
  - https://lists.openinfosecfoundation.org/pipermail/oisf-devel/2018-January/004032.html
  - https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9730-packet-processing-on-gpu-at-100gbe-line-rate.pdf
  - https://doc.dpdk.org/guides-21.11/rel_notes/release_21_11.html
  - https://doc.dpdk.org/guides/prog_guide/gpudev.html
  - https://doc.dpdk.org/guides-26.07/_sources/prog_guide/gpudev.rst.txt
  - https://www.mankier.com/3/rte_gpudev.h
  - https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/
  - https://developer.nvidia.com/blog/realizing-the-power-of-real-time-network-processing-with-nvidia-doca-gpunetio
  - https://networking-docs.nvidia.com/doca/sdk/doca-gpunetio
  - https://networking-docs.nvidia.com/doca/sdk/doca-gpu-packet-processing-application-guide
  - https://networking-docs.nvidia.com/doca/archive/2-5-0/nvidia-doca-release-notes
  - https://forums.developer.nvidia.com/t/bluefield-2-dpu-regex-acceleration-support/345910
  - https://usenix.org/system/files/nsdi19-wang-xiang.pdf
  - https://git.stit.tech/github_mirrors/vectorscan/raw/commit/8d1c7c49f0115499b78a253af3df414abf34c988/README.md
  - https://arxiv.org/abs/2512.07123v1
  - https://getianao.github.io/papers/micro25bitgen.pdf
  - https://getianao.github.io/papers/asplos24ngap.pdf
  - https://par.nsf.gov/servlets/purl/10618058
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a DPI Engine Does|What a DPI Engine Does]]
    - [[#Line Rate in Packets, Not Bits|Line Rate in Packets, Not Bits]]
    - [[#Three Ways Packets Reach a GPU|Three Ways Packets Reach a GPU]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Batching and the Latency Bill|Batching and the Latency Bill]]
    - [[#CPU-Driven Receive into GPU Memory (DPDK gpudev)|CPU-Driven Receive into GPU Memory (DPDK gpudev)]]
    - [[#GPU-Driven Receive (DOCA GPUNetIO)|GPU-Driven Receive (DOCA GPUNetIO)]]
    - [[#Matching Inside the Kernel|Matching Inside the Kernel]]
    - [[#Flows, Reassembly and Divergence|Flows, Reassembly and Divergence]]
    - [[#Splitting Work Between CPU and GPU|Splitting Work Between CPU and GPU]]
    - [[#Worked Example: Batch Size at 100 Gbit/s|Worked Example: Batch Size at 100 Gbit/s]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Deep packet inspection (DPI) looks inside packet payloads for attack signatures, at the rate packets arrive. GPUs have been tried for it since 2008 and keep winning on throughput and losing on latency; what changed in the 2020s is that packets can now land in GPU memory, and even be received by a CUDA kernel, without the CPU touching them.*

- **The pitch.** A DPI engine runs thousands of strings and regexes over every payload. That is the same "many independent inputs" shape that suits a GPU, and early systems showed big gains: MIDeA (CCS 2011) matched about 70 Gbit/s on two GTX 480s, and Kargus (CCS 2012) monitored up to 33 Gbit/s on one server ([MIDeA](https://projects.ics.forth.gr/dcs/Activities/papers/midea.css11.pdf); [Kargus](https://shader.kaist.edu/kargus/)).
- **The catch is batching.** A GPU only pays off with thousands of packets per launch, so packets wait. Kargus measured about 640 µs per packet through the GPU path against about 13 µs on the CPU; GASPP needed 8,192-packet batches and 3 to 5 ms of latency to reach full speed ([Kargus slides](https://hacking.kaist.ac.kr/pubs/2012/jamshed:kargus-slides.pdf); [GASPP](https://www.csd.uoc.gr/~gvasil/papers/gaspp.atc14.pdf)).
- **The CPU fought back.** G-Opt (NSDI 2015) showed most GPU packet-processing wins came from latency hiding the CPU can also do, and Hyperscan (NSDI 2019) made CPU matching far faster. Suricata deleted its CUDA code in December 2017 because it "has been broken for a long time" ([G-Opt](https://www.pdl.cmu.edu/ftp/associated/gopt_nsdi.pdf); [Hyperscan](https://usenix.org/system/files/nsdi19-wang-xiang.pdf); [Suricata commit](https://lists.openinfosecfoundation.org/pipermail/oisf-devel/2018-January/004032.html)).
- **The data path got fixed.** [[GPUDirect RDMA and Storage|GPUDirect RDMA]] lets the NIC write packets straight into GPU memory. DPDK 21.11 added `gpudev` so a CPU loop can hand those packets to a [[Persistent Kernels and Stream-K|persistent kernel]], and NVIDIA's DOCA GPUNetIO (2022 onward) lets the kernel poll the NIC itself, receiving 1 KB packets at about 100 Gbit/s with zero loss on one queue ([DPDK 21.11](https://doc.dpdk.org/guides-21.11/rel_notes/release_21_11.html); [NVIDIA blog](https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/)).
- **Where the GPU beats Hyperscan/Vectorscan, December 2026.** On pure matching throughput over many streams, recent GPU regex engines win: BitGen is 1.7× faster than 32-thread Hyperscan (geomean, RTX 3090) ([BitGen](https://getianao.github.io/papers/micro25bitgen.pdf)). For a full intrusion-prevention box, the GPU is not where the field went: Pigasus reached 100 Gbit/s with an FPGA plus about 5 cores, and NVIDIA dropped its DPU RegEx and DPI libraries in DOCA 2.5 ([Pigasus summary](https://blog.acolyer.org/2020/11/16/pigasus/); [DOCA 2.5 notes](https://networking-docs.nvidia.com/doca/archive/2-5-0/nvidia-doca-release-notes)). GPU-side capture today serves AI-on-traffic pipelines (Morpheus) and signal processing more than Snort-style rule matching.

## ***The Problem***
---
*A DPI box must inspect every byte of every packet before the next ones pile up, keep per-flow state, and add little delay. GPUs are good at the first and bad at the last two.*

A network intrusion detection or prevention system (NIDS/NIPS) such as Snort or Suricata does four things to each packet:

1. **Decode** the headers (Ethernet, IP, TCP/UDP) and find which flow the packet belongs to.
2. **Reassemble and normalize** TCP streams, so an attack split across packets is still seen as one string.
3. **Match** the payload against a rule set: thousands of literal strings plus regexes, usually with a literal prefilter first.
4. **Act**: log, alert, or (for a prevention system sitting inline) drop the packet.

Step 3 is the expensive one. Kargus measured Aho-Corasick string matching at about 2.15 Gbit/s per CPU core and PCRE regex at about 0.52 Gbit/s per core ([Kargus slides](https://hacking.kaist.ac.kr/pubs/2012/jamshed:kargus-slides.pdf)), so a 100 Gbit/s link would need dozens to hundreds of cores with the older matchers. That is the gap GPUs were brought in to fill.

Three things fight back:

- **Packets are small and arrive one at a time.** A GPU kernel launch, a PCIe copy and a result copy cost microseconds each. One packet's payload is a few hundred bytes of work. The GPU only wins when packets are grouped into large batches.
- **Batches add delay.** An inline prevention system holds every packet until the verdict. Batching thousands of packets means holding them for hundreds of microseconds to milliseconds.
- **Flows are stateful and uneven.** Reassembly is ordered per flow, packet lengths vary from 64 to 1,500 bytes, and some rules hit and need slow paths. All of that causes [[Warp Divergence and Warp-Level Primitives|warp divergence]] and serial work.

This note is about the system around the matcher: how packets reach the GPU, how they are batched and scheduled, and when the whole pipeline beats a CPU. The matching algorithms themselves (Aho-Corasick tables, NFA worklists, bit-parallel regex) are in [[GPU Regex and Automata Matching]].

## ***Foundations***
---
*Three ideas carry the rest of the note: what a DPI engine computes, why the packet rate matters more than the bit rate, and the three paths by which packets can reach GPU memory.*

### What a DPI Engine Does

| Stage | Work per packet | Parallel across | GPU fit |
|---|---|---|---|
| Header decode, flow lookup | A few dependent loads (hash table) | Packets | Fair; [[Sorting and Hashing on GPUs|GPU hash tables]] work, but the work is tiny |
| TCP reassembly | Ordered insert into per-flow buffer | Flows, not packets | Poor; ordering within a flow is serial |
| Literal prefilter (multi-string) | Aho-Corasick or shift-or over the payload | Packets, and positions within a packet | Good |
| Regex confirmation | NFA or DFA over a few candidate packets | Candidates | Mixed; few candidates, irregular |
| Verdict and action | Branchy rule logic | Packets | Poor |

Hyperscan, the reference CPU matcher, decomposes each regex into literal strings matched by SIMD filters plus small automata run only near literal hits ([Hyperscan, NSDI 2019](https://usenix.org/system/files/nsdi19-wang-xiang.pdf)). Pigasus measured that only about 5% of packets reach full regex matching once a good prefilter has run ([Pigasus summary](https://blog.acolyer.org/2020/11/16/pigasus/)). So the bulk of the work, and the part a GPU is asked to do, is the multi-string prefilter.

### Line Rate in Packets, Not Bits

An Ethernet frame on the wire carries 20 extra bytes (preamble, start delimiter and inter-frame gap). The packet rate at a link speed $R$ for frames of $L$ bytes is:

$$
\text{pps} = \frac{R}{8\,(L + 20)}
$$

*In words: the link sends bits; each packet costs its own bytes plus 20 bytes of gap, times 8 bits per byte.*

| Frame size | Packets per second at 100 Gbit/s | Time between packets |
|---|---|---|
| 64 B | $10^{11} / (8 \times 84) \approx 148.8$ million | 6.7 ns |
| 512 B | $10^{11} / (8 \times 532) \approx 23.5$ million | 43 ns |
| 1,518 B | $10^{11} / (8 \times 1{,}538) \approx 8.13$ million | 123 ns |

At small sizes the per-packet costs (descriptor handling, header parsing, launching work) dominate; at large sizes the per-byte costs (payload matching, copying) do. Every GPU DPI paper reports this split: MIDeA and Gnort kept packets under about 100 bytes on the CPU because buffering them cost more than matching them ([MIDeA](https://projects.ics.forth.gr/dcs/Activities/papers/midea.css11.pdf); [Gnort](https://www.ics.forth.gr/_pdf/brochures/gnort.raid08.pdf)).

### Three Ways Packets Reach a GPU

```mermaid
flowchart LR
    subgraph A["1. CPU staged (2008 to 2017)"]
        N1[NIC] -->|DMA| H1[Host RAM]
        H1 -->|CPU builds batch| H2[Pinned buffer]
        H2 -->|cudaMemcpy over PCIe| G1[GPU memory]
    end
    subgraph B["2. CPU-driven, GPUDirect RDMA (DPDK gpudev)"]
        N2[NIC] -->|DMA into BAR1| G2[GPU memory]
        C2[CPU core polls NIC] -.->|descriptors, flag| G2
    end
    subgraph C["3. GPU-driven (DOCA GPUNetIO)"]
        N3[NIC] -->|DMA into BAR1| G3[GPU memory]
        K3[CUDA kernel] -.->|polls completion queue, rings doorbell| N3
    end
```

1. **CPU staged.** The NIC writes packets into host memory; the CPU copies them into a pinned buffer and the GPU copies that buffer over PCIe. Every byte crosses host memory twice and PCIe once. This is what Gnort, MIDeA and Kargus did.
2. **CPU-driven, data in GPU memory.** With [[GPUDirect RDMA and Storage|GPUDirect RDMA]], the NIC writes payloads straight into GPU memory through the GPU's BAR1 window. A CPU core still polls the NIC and tells the GPU which buffers are ready. This is DPDK's `gpudev` model.
3. **GPU-driven.** The NIC's queues and doorbell registers are mapped so a CUDA kernel can poll for new packets and post new receive buffers itself. The CPU only sets things up. NVIDIA calls this GPUDirect Async Kernel-Initiated (GDAKI) networking, exposed as DOCA GPUNetIO ([NVIDIA blog](https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/)).

## ***How We Got Here***
---
*The history runs in three waves: GPUs proved they could match fast (2008 to 2014), CPUs and FPGAs caught up and took over production IDS (2015 to 2020), and GPU-side packet I/O arrived for workloads where the GPU already holds the data (2019 onward).*

```mermaid
timeline
    title GPU deep packet inspection
    2008 : Gnort runs Snort's Aho-Corasick on a GeForce 8600GT
    2010 : PacketShader, a 40 Gbit/s GPU software router (SIGCOMM)
    2011 : MIDeA, multi-queue NIC plus two GPUs (CCS)
    2012 : Kargus, 33 Gbit/s Snort-compatible NIDS (CCS) : PFAC failureless Aho-Corasick (GTC)
    2014 : GASPP, stateful flows and reassembly on the GPU (USENIX ATC)
    2015 : G-Opt, CPUs with latency hiding match GPUs (NSDI)
    2017 : APUNet, integrated GPU with zero copy (NSDI) : Suricata removes CUDA
    2019 : Hyperscan paper (NSDI) : NVIDIA l2fwd-nv, DPDK into GPU memory (GTC)
    2020 : Pigasus, 100 Gbit/s IPS on FPGA plus 5 cores (OSDI)
    2021 : DPDK 21.11 adds gpudev and a CUDA driver
    2022 : DOCA GPUNetIO, CUDA kernels receive and send packets
    2023 : DOCA 2.5 drops the DPU RegEx and DPI libraries
    2024 : Hyperscan goes proprietary from 5.5; Vectorscan becomes the open fork
    2025 : BitGen, bitstream regex on GPUs beats 32-thread Hyperscan (MICRO)
```

- **2008, Gnort.** Vasiliadis et al. (FORTH) offloaded Snort's string matching to a GeForce 8600GT, one packet per thread over an Aho-Corasick table in texture memory. With 1,500-byte packets the GPU matched 2.3 Gbit/s, 3.2× the CPU; under replayed traffic Gnort began dropping packets near 600 Mbit/s against Snort's 300 Mbit/s. Packets under 100 bytes stayed faster on the CPU ([Gnort](https://www.ics.forth.gr/_pdf/brochures/gnort.raid08.pdf)).
- **2010, PacketShader.** Han, Jang, Park and Moon (KAIST) built a software router on two GTX 480s and a batched packet I/O engine. Batching alone took single-core 64-byte forwarding from 0.78 to 10.5 Gbit/s; with GPUs, IPv6 lookup reached 38 Gbit/s and an IPsec gateway 20 Gbit/s at 1,514-byte packets. Its gather, process and scatter pipeline became the template for later GPU packet systems. Round-trip latency was 200 to 400 µs for IPv6 ([PacketShader](https://sites.cs.ucsb.edu/~ravenben/classes/276/papers/hjp10.pdf)).
- **2011, MIDeA.** Vasiliadis, Polychronakis and Ioannidis used receive-side scaling with a symmetric hash so both directions of a flow land on one core, reassembly on the CPU and Aho-Corasick on two GTX 480s. Matching alone reached about 70 Gbit/s; on a real university trace the system ran loss-free to 5.2 Gbit/s, against 1.1 Gbit/s for the CPU-only version ([MIDeA](https://projects.ics.forth.gr/dcs/Activities/papers/midea.css11.pdf)). The full Aho-Corasick table for Snort's default rules was about 890 MB; a compact layout at about 24 MB was 30% slower but fit about 50 engine instances on one GPU.
- **2012, Kargus and PFAC.** Kargus (Jamshed et al., KAIST, CCS 2012) added dynamic load balancing: the CPU handles traffic at low rates and the GPU switches on as the internal queue grows. It reached about 33 Gbit/s on synthetic traffic and 25 Gbit/s on an ISP trace with two GTX 580s ([Kargus](https://shader.kaist.edu/kargus/); [slides](https://hacking.kaist.ac.kr/pubs/2012/jamshed:kargus-slides.pdf)). PFAC removed Aho-Corasick's failure links so each thread starts at one byte and stops early; 143 Gbit/s kernel-only on a GTX 580 fell to 15 Gbit/s once host transfers counted ([PFAC](https://developer.download.nvidia.com/GTC/PDF/GTC2012/PresentationPDF/S0054-GTC2012-PFAC-GPU-Algorithm.pdf)).
- **2014, GASPP.** Vasiliadis et al. moved flow tracking and TCP reassembly onto the GPU, used netmap buffers to skip one copy, and sorted packets by protocol and length to cut divergence ([GASPP](https://www.csd.uoc.gr/~gvasil/papers/gaspp.atc14.pdf)).
- **2015, G-Opt.** Kalia, Zhou, Kaminsky and Andersen (CMU, Intel) argued the GPU speedups came "less from the GPU hardware itself as from the expression of the problem": batched code that hides memory latency. Their source-to-source transform added prefetch-and-switch to CPU code; across IPv4, IPv6, L2 switching and named-data forwarding, adding a GPU never gained more than adding one CPU core. They did not claim the same for a full IDS, where restructured CPU matching still gained at least 2.4× per core ([G-Opt](https://www.pdl.cmu.edu/ftp/associated/gopt_nsdi.pdf)).
- **2017, APUNet and Suricata.** APUNet (Go et al., NSDI 2017) answered G-Opt: with PCIe copies the discrete GPU roughly ties G-Opt, without them it wins, and an integrated GPU with shared memory, persistent threads and zero copy reached up to 4× over CPU Aho-Corasick for large packets, though a CPU DFC matcher still beat it by 7% to 61% on benign traffic ([APUNet](https://chhwang.github.io/pubs/nsdi17_go.pdf)). The same year Suricata removed its CUDA pattern matcher ([commit 746638b2](https://lists.openinfosecfoundation.org/pipermail/oisf-devel/2018-January/004032.html)).
- **2019 to 2020, the CPU and FPGA take over.** Hyperscan's decomposition made Snort 8.73× faster ([Hyperscan](https://usenix.org/system/files/nsdi19-wang-xiang.pdf)). Pigasus (OSDI 2020) then flipped the design: TCP reassembly and multi-string matching on an FPGA, about 5% of packets sent to the CPU for full regex, 100 Gbit/s with an average of 5 cores, 23 to 200 fewer cores and 18 to 62× less power than Snort 3 with Hyperscan ([Pigasus summary](https://blog.acolyer.org/2020/11/16/pigasus/)).
- **2019 onward, packets into GPU memory.** NVIDIA's GTC 2019 l2fwd-nv demo used DPDK external buffers and GPUDirect RDMA to receive into GPU memory, tested on a 100 Gbit/s ConnectX-5 with a V100 (the slides claim zero-loss line rate only for 10 and 40 GbE Intel NICs), and reported a persistent kernel about 10% faster than per-burst launches but "harder to use" ([GTC 2019](https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9730-packet-processing-on-gpu-at-100gbe-line-rate.pdf)). That became DPDK `gpudev` (21.11) and then DOCA GPUNetIO.

## ***How It Works***
---
*A modern GPU DPI pipeline has four parts: a receive path that lands packets in GPU memory, a batching rule, a matching kernel, and a split of the stateful or rare work back to the CPU.*

### Batching and the Latency Bill

Every GPU packet system trades latency for throughput through the batch size $B$. A batch must fill before it can be processed, and processing has a fixed overhead $T_0$ (launch, synchronization, PCIe round trip) plus per-packet work:

$$
T_{\text{batch}} = \underbrace{\frac{B}{\text{pps}}}_{\text{fill}} + T_0 + B\,t_{\text{pkt}}
\qquad
\text{throughput} = \frac{B}{T_0 + B\,t_{\text{pkt}}}
$$

*In words: the first packet in a batch waits for the batch to fill, then for the fixed cost, then for its share of the processing. Throughput only approaches $1/t_{\text{pkt}}$ once $B\,t_{\text{pkt}}$ is much larger than $T_0$.*

The published numbers show the bill:

| System | Batch | Throughput | Latency |
|---|---|---|---|
| PacketShader (IPv6, 2 GTX 480) | Past ~320 packets per launch, one GTX 480 matched ten X5550 CPUs on IPv6 lookup | 38 Gbit/s | 200 to 400 µs round trip ([paper](https://sites.cs.ucsb.edu/~ravenben/classes/276/papers/hjp10.pdf)) |
| Kargus (NIDS, 2 GTX 580) | Grows with queue length | up to 33 Gbit/s | ~640 µs via GPU vs ~13 µs on CPU ([slides](https://hacking.kaist.ac.kr/pubs/2012/jamshed:kargus-slides.pdf)) |
| GASPP (NIDS, GTX 480) | 8,192 packets for full speed | ≈ 28.4 CPU cores of NIDS work | 3 to 5 ms; AES 7.8 ms ([paper](https://www.csd.uoc.gr/~gvasil/papers/gaspp.atc14.pdf)) |
| G-Opt GPU baseline (GTX 980) | DPDK bursts | — | 52 µs minimum round trip vs ~19.5 µs CPU-only ([paper](https://www.pdl.cmu.edu/ftp/associated/gopt_nsdi.pdf)) |
| DOCA GPUNetIO radar pipeline (A100) | Continuous kernels | 100 Gbit/s, no drops | ~3 ms end to end ([NVIDIA blog](https://developer.nvidia.com/blog/realizing-the-power-of-real-time-network-processing-with-nvidia-doca-gpunetio)) |

For a passive monitor (copy of traffic from a span port or tap), milliseconds are fine. For an inline prevention system, every millisecond is added to every connection's round-trip time, which is why Kargus keeps the GPU off at low load.

### CPU-Driven Receive into GPU Memory (DPDK gpudev)

DPDK 21.11 introduced a GPU device class with "device information", "memory management" and "communication flag and list", plus an NVIDIA driver "implemented with CUDA library" ([DPDK 21.11 notes](https://doc.dpdk.org/guides-21.11/rel_notes/release_21_11.html)). The library does not launch kernels or create CUDA contexts; it allocates GPU memory for a mempool of external mbufs and gives CPU and GPU two ways to talk ([gpudev guide](https://doc.dpdk.org/guides/prog_guide/gpudev.html)):

- **Communication flag:** a CPU-memory `uint32_t` the GPU can read, used for example to tell a persistent kernel to quit.
- **Communication list:** a ring of entries, each holding a packet count, a list of `{addr, size}` packet descriptors and a status that moves `FREE → READY → DONE` ([rte_gpudev.h](https://www.mankier.com/3/rte_gpudev.h)).

The CPU receives a burst with `rte_eth_rx_burst()` (payloads already in GPU memory), fills an entry with `rte_gpu_comm_populate_list_pkts()`, and later recycles it with `rte_gpu_comm_cleanup_list()`. The GPU side is a [[Persistent Kernels and Stream-K|persistent kernel]] that spins on the entries in order. A sketch in the style of DPDK's documented pseudo-code ([gpudev guide source](https://doc.dpdk.org/guides-26.07/_sources/prog_guide/gpudev.rst.txt)), with a toy Aho-Corasick DFA scan per packet:

```cuda
__global__ void dpi_persistent(volatile uint32_t* quit,
                               struct rte_gpu_comm_list* list, int n_entries,
                               const int* dfa, const uint8_t* is_match,
                               uint32_t* alerts) {
    int idx = 0;
    while (*quit == 0) {
        struct rte_gpu_comm_list* e = &list[idx];
        if (*(volatile int*)e->status_d != RTE_GPU_COMM_LIST_READY) continue;
        for (uint32_t p = threadIdx.x; p < e->num_pkts; p += blockDim.x) {
            const uint8_t* pkt = (const uint8_t*)e->pkt_list[p].addr;
            int state = 0;
            for (size_t i = 0; i < e->pkt_list[p].size; i++) {
                state = dfa[state * 256 + pkt[i]];
                if (is_match[state]) { atomicAdd(alerts, 1); break; }
            }
        }
        __syncthreads();
        if (threadIdx.x == 0) {
            __threadfence_system();
            *(volatile int*)e->status_d = RTE_GPU_COMM_LIST_DONE;
        }
        __syncthreads();
        idx = (idx + 1) % n_entries;
    }
}
```

- **`volatile uint32_t* quit`:** the communication flag. It lives in CPU memory the GPU can read; `volatile` forces a fresh load every loop instead of a cached value.
- **`while (*quit == 0)`:** the kernel never returns on its own. Launch cost is paid once, which is the point of a persistent kernel; the price is a GPU block that spins even when idle.
- **`status_d != READY` then `continue`:** wait until the CPU has filled this ring entry. `status_d` is the GPU-side pointer to the entry's status; the CPU writes the same word through `status_h`.
- **`for (p = threadIdx.x; ...)`:** one thread per packet, striding over the burst. This is Gnort's layout; short and long packets in one warp leave lanes idle (see below).
- **`pkt_list[p].addr`:** the payload address. With GPUDirect RDMA this is GPU memory the NIC wrote into, so no copy happened.
- **`dfa[state * 256 + pkt[i]]`:** one Aho-Corasick step: a row per state, a column per byte value. `is_match[state]` marks states that end a pattern.
- **`atomicAdd(alerts, 1); break`:** a real engine would record which rule matched and keep scanning; this toy stops at the first hit.
- **`__threadfence_system()` then `status_d = DONE`:** make sure the alert writes are visible to the CPU before the CPU sees the entry is finished. See [[CUDA Memory Model and Atomics]] for why the fence must be system-scope.
- **`idx = (idx + 1) % n_entries`:** move round the ring, matching the order in which the CPU fills it.

A real deployment runs one such block per receive queue or per list, so different queues proceed independently, and must follow the rules in [[Forward Progress and Inter-Block Synchronization]]: spin-waiting kernels only work if every block they wait on is resident.

### GPU-Driven Receive (DOCA GPUNetIO)

In the `gpudev` model a CPU core still runs the receive loop, and at 100 Gbit/s that can be a whole core per direction. DOCA GPUNetIO removes it. It combines GPUDirect RDMA for the payloads with "GPUDirect Async Kernel-Initiated" networking, which "expose[s] NIC registers to the GPU so CUDA kernels can send and receive packets without the CPU" ([NVIDIA blog](https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/)). The CPU's remaining jobs are setup: create GPU-managed queues, steer traffic into them with DOCA Flow rules, and launch kernels.

```mermaid
sequenceDiagram
    participant NIC
    participant RX as Receive kernel (1 block per queue)
    participant P as Processing kernel
    participant CPU
    CPU->>NIC: DOCA Flow rules steer traffic to GPU queues
    CPU->>RX: launch once
    loop every burst
        NIC->>RX: packets DMA'd into GPU memory, completions posted
        RX->>RX: doca_gpu_dev_eth_rxq_recv_block() polls completions
        RX->>P: semaphore item set READY with packet range
        P->>P: parse, match, decide
        P-->>CPU: semaphore item with stats or alerts
    end
```

NVIDIA describes three layouts ([NVIDIA blog](https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/)):

| Layout | Who receives | Who processes | Use |
|---|---|---|---|
| CPU receive, GPU process | CPU core | Polling CUDA kernel | Baseline, same as `gpudev` |
| Multi-kernel | Receive kernel, one block per queue | Separate kernel, signalled by a GPUNetIO semaphore | High rate, latency sensitive |
| Single kernel | One kernel does both | Same kernel | Simple; slow processing delays the next receive |

As of DOCA 3.6.1, receive device functions come in warp scope (`doca_gpu_dev_eth_rxq_recv_warp`) and block scope (`doca_gpu_dev_eth_rxq_recv_block`); a UDP receive call returns at most 512 packets with a 500 µs timeout (3.5 had no cap and a 1 ms timeout). Packet buffers and the receive and completion rings live in GPU memory by default, and a host-memory mode exists for systems without GPUDirect RDMA ([DOCA GPUNetIO](https://networking-docs.nvidia.com/doca/sdk/doca-gpunetio); [packet processing app](https://networking-docs.nvidia.com/doca/sdk/doca-gpu-packet-processing-application-guide)). The DOCA reference application is a traffic analyzer: one 512-thread block per UDP queue, a TCP classifier for SYN/FIN/ACK and HTTP methods, an ICMP echo responder that answers from the GPU, and an optional HTTP server; the CPU still handles TCP handshakes and flow-rule updates.

Measured results: on a BlueField-2X converged card with an A100X, a GPU-receive checksum kernel took 1 KB packets at about 100 Gbit/s (about 11.97 Mpps) on one queue with zero loss over 3 billion packets, and kept up with 512-byte packets at about 86 Gbit/s (20.9 Mpps), the generator's limit. A MAC and IP swap forwarder ran about 90 Gbit/s with zero loss ([NVIDIA blog](https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/)). No public figure covers a full Snort-class rule set on this path.

The same machinery (GDAKI) now carries GPU-initiated RDMA in NCCL's device API and NVSHMEM; see [[GPU-Initiated Communication with NVSHMEM]] and [[GPUDirect RDMA and Storage]].

### Matching Inside the Kernel

Once payloads are in GPU memory, the matcher is the problem covered in [[GPU Regex and Automata Matching]]. The choices that matter for packets:

- **Thread per packet (Gnort, MIDeA, Kargus).** Simple and stateless across packets, but lanes in a warp finish at different times because packets differ in length.
- **Thread per byte position (PFAC).** Every thread starts the DFA at one offset and stops at the first mismatch, so most threads quit within a few bytes. Packets become one long string with boundaries, and load balance is good.
- **Shared table.** One Aho-Corasick table serves all packets, so its hot rows stay in cache. Kargus found halving table entries from 4 to 2 bytes almost doubled throughput, a sign of a memory-bound kernel, and that PCRE ran far slower because each packet needed a different regex DFA ([Kargus](https://shader.kaist.edu/kargus/)).
- **Bit-parallel and bitstream regex.** The 2024 to 2025 engines (HybridSA, ngAP, BitGen) win against CPU Hyperscan in throughput mode, but they were measured on files and streams of 8 KB to 1 MB, not packet batches ([HybridSA](https://par.nsf.gov/servlets/purl/10618058); [ngAP](https://getianao.github.io/papers/asplos24ngap.pdf); [BitGen](https://getianao.github.io/papers/micro25bitgen.pdf)).

### Flows, Reassembly and Divergence

Signature evasion works by splitting an attack across packets or sending segments out of order, so a real IDS matches reassembled streams, not lone packets. Two designs:

- **Reassemble on the CPU, match on the GPU (MIDeA, Kargus).** RSS with a symmetric hash pins each flow to one core, so no locks are needed; the core reassembles and then batches stream chunks to the GPU ([MIDeA](https://projects.ics.forth.gr/dcs/Activities/papers/midea.css11.pdf)).
- **Reassemble on the GPU (GASPP).** A GPU hash table of 17-byte connection records; consecutive packets in a batch are paired by hashing sequence numbers so every stream direction is ordered in parallel; out-of-order packets are held in device memory up to the batch's slots and dropped beyond that so the sender retransmits ([GASPP](https://www.csd.uoc.gr/~gvasil/papers/gaspp.atc14.pdf)).

GASPP also groups packets by protocol, length and a module key with a GPU radix sort before mapping them to warps. That gained about 15% for the NIDS and 55% for AES, but slowed a light firewall where the sort cost more than it saved. It also copied small packets back-to-back instead of using zero copy, because direct transfer only paid above about 512 bytes. Both are the same lesson as [[Memory Coalescing]] and [[Warp Divergence and Warp-Level Primitives]]: GPUs like inputs of the same shape, and packets aren't.

### Splitting Work Between CPU and GPU

```mermaid
flowchart TD
    A[Packet arrives] --> B{Size under ~100 to 512 B?}
    B -- yes --> C[CPU path: decode, match with Hyperscan-style prefilter]
    B -- no --> D{Queue length high?}
    D -- no --> C
    D -- yes --> E[Batch into GPU memory]
    E --> F[GPU multi-string prefilter]
    F --> G{Candidate hit?}
    G -- no --> H[Pass]
    G -- yes --> I[CPU: full regex, rule logic, action]
    C --> I2{Hit?}
    I2 -- yes --> I
    I2 -- no --> H
```

This combines the published rules: small packets stay on the CPU (Gnort, MIDeA, GASPP), the GPU turns on only when the queue grows (Kargus), and the rare candidates with complex rule logic return to the CPU (Pigasus's 5%, HybridSA's GPU/Hyperscan split). It is a summary of those papers, not a benchmarked design.

### Worked Example: Batch Size at 100 Gbit/s

Take 1,518-byte frames on a 100 Gbit/s link: about $8.13 \times 10^{6}$ packets per second (from the table above). Use GASPP's batch of $B = 8{,}192$ packets.

- **Fill time:** $8{,}192 / (8.13 \times 10^{6}) \approx 1.0$ ms. The first packet waits a millisecond before matching even starts.
- **Same batch at 64-byte frames:** $8{,}192 / (148.8 \times 10^{6}) \approx 55$ µs. Small packets fill a batch fast, but each carries little payload, so the GPU's per-byte advantage is wasted on per-packet overhead.
- **Packets in flight.** By Little's law, held packets = rate × time in system. With the 3 ms total latency NVIDIA measured for its radar pipeline: $8.13 \times 10^{6} \times 0.003 \approx 24{,}400$ packets, or about $24{,}400 \times 1{,}518 \approx 37$ MB of buffer per 100 Gbit/s port. Easy on a GPU's memory, a real constraint on a NIC or switch.
- **PCIe budget.** 100 Gbit/s is 12.5 GB/s. A PCIe Gen4 x16 link moves about 31.5 GB/s per direction, so receive alone uses about 40% of it. The staged path also writes and reads every byte in host memory before the copy; GPUDirect RDMA removes both.

A per-packet latency of 1 to 3 ms is acceptable for a passive monitor and costly for an inline prevention system, where TCP's round-trip time grows by that much on every exchange. See [[Queueing Theory for Systems]] for the general rate, latency and buffer relation.

## ***Where It Is Now***
---
*As of December 2026, packets can reach and leave a GPU without the CPU, and GPU regex engines beat CPU Hyperscan on throughput benchmarks. Yet no mainstream open-source IDS uses a GPU, and vendors pushed rule matching to CPUs, FPGAs and SmartNICs instead.*

- **Production IDS are CPU-first.** Suricata has had no GPU code since its December 2017 CUDA removal ([commit](https://lists.openinfosecfoundation.org/pipermail/oisf-devel/2018-January/004032.html)). Snort 3 and Suricata use Hyperscan for multi-pattern matching ([Hyperscan](https://usenix.org/system/files/nsdi19-wang-xiang.pdf)).
- **Hyperscan's licence changed; Vectorscan carries on.** Intel delivers Hyperscan from 5.5 under the Intel Proprietary License; 5.4 was the last BSD release. Vectorscan, the open fork, adds Arm NEON (and work on SVE2 and Power VSX) and says it "continues to be an open source project" ([Vectorscan README](https://git.stit.tech/github_mirrors/vectorscan/raw/commit/8d1c7c49f0115499b78a253af3df414abf34c988/README.md)). CPU matching still improves: Hyperflex (arXiv, December 2025) speeds Hyperscan's default McClellan DFA up to 2.27× with SIMD, reaching 8.89 Gbit/s on real DPI traffic on one CPU, and the authors say it is deployed in Hyperscan ([Hyperflex](https://arxiv.org/abs/2512.07123v1)).
- **GPU matching vs Hyperscan, on paper.** BitGen (MICRO 2025) is 1.7× faster than 32-thread Hyperscan and 3.0× faster than single-threaded Hyperscan (geomean over ten rule sets, RTX 3090, 1 MB inputs), but Hyperscan still wins 3 of 10 apps; ngAP (ASPLOS 2024) beat Hyperscan 11.5× in throughput mode and loses on single-stream latency ([BitGen](https://getianao.github.io/papers/micro25bitgen.pdf); [ngAP](https://getianao.github.io/papers/asplos24ngap.pdf)). Neither paper measures packet-sized inputs or counts NIC to GPU transfer, so "GPU beats Hyperscan" holds for bulk, many-stream matching, not yet for a full packet pipeline.
- **The hardware-regex detour closed.** BlueField-2 DPUs shipped a regular-expression processor (RXP) behind DOCA RegEx; DOCA 2.5 states "Support for the DOCA RegEx and DOCA DPI libraries has been discontinued." A user on DOCA 2.10 reported in September 2025 that the library is no longer shipped, and NVIDIA's December 2025 reply pointed back to that discontinuation ([DOCA 2.5 notes](https://networking-docs.nvidia.com/doca/archive/2-5-0/nvidia-doca-release-notes); [NVIDIA forum, Dec 2025](https://forums.developer.nvidia.com/t/bluefield-2-dpu-regex-acceleration-support/345910)).
- **FPGAs hold the 100 Gbit/s IPS record in research.** Pigasus's FPGA-first design (2020) remains the reference point: 100 Gbit/s with about 5 cores against the 166 cores Snort would need even with an infinitely fast matcher ([Pigasus summary](https://blog.acolyer.org/2020/11/16/pigasus/)).
- **GPU-side capture is alive, for other jobs.** DOCA GPUNetIO is at 3.6.1 with warp and block receive calls, capability probes and dma-buf support with the open kernel modules ([DOCA GPUNetIO](https://networking-docs.nvidia.com/doca/sdk/doca-gpunetio)). Its showcases are Morpheus cybersecurity pipelines (packets received into GPU memory at up to 100 Gbit/s on one queue, filtered and fed to AI models on an A30X), the Aerial 5G stack, radar and audio DSP ([NVIDIA blog, 2023](https://developer.nvidia.com/blog/realizing-the-power-of-real-time-network-processing-with-nvidia-doca-gpunetio)). The data is going to a GPU anyway for inference or signal processing, so receiving it there saves the copy; that is the case where GPU DPI makes sense today.

## ***Trade-offs & Open Problems***
---
*Every design picks a point between throughput, latency, statefulness and cost; and the honest comparisons (transfer-inclusive, full rule sets, against Hyperscan or Vectorscan on equal hardware) are still rare.*

- **Throughput vs latency.** Large batches fill the GPU and add milliseconds. Persistent kernels and GPU-driven receive remove launch and CPU hops, but the batch still has to fill. Inline prevention wants microseconds.
- **Idle cost.** A persistent receive kernel spins whether traffic arrives or not, holding SMs and power. Kargus's answer (CPU at low load, GPU at high load) is the opposite of GPU-driven receive, which keeps the GPU on the critical path at all times.
- **Stateful work.** Reassembly, out-of-order handling and per-flow rule state are serial per flow. GASPP showed they can run on a GPU, but at a cost in latency and complexity that production systems didn't adopt.
- **Rule features.** Snort and Suricata rules mix content strings, PCRE with backreferences and lookaround, byte tests and protocol keywords. GPU engines cover literals and regular regexes; the rest needs a CPU path ([[GPU Regex and Automata Matching]]).
- **Memory per rule set.** Full Aho-Corasick tables reach hundreds of MB (890 MB in MIDeA); ngAP memo tables reach GB. Multi-tenant boxes running many rule sets compete for GPU memory.
- **Platform dependence.** GPUDirect RDMA needs a NIC and GPU under a good PCIe switch, BAR1 space and specific drivers (nvidia-peermem or dma-buf); GPUNetIO needs NVIDIA NICs. Systems without GPUDirect RDMA fall back to host-memory modes ([DOCA GPUNetIO](https://networking-docs.nvidia.com/doca/sdk/doca-gpunetio)).
- **Cost and power.** G-Opt and APUNet argued over dollars and watts per Gbit/s; Pigasus's 18 to 62× power savings set a high bar for any accelerator. No recent paper redoes this comparison with H100-class GPUs, BlueField-3 and modern Hyperscan or Vectorscan.
- **Encrypted traffic.** Most payloads are now TLS-encrypted, which limits what passive DPI can see at all and shifts work to metadata and ML classifiers, the kind of job Morpheus targets.

## ***Resources***
---
*Read Gnort and MIDeA for the original design, G-Opt and APUNet for the CPU versus GPU argument, Pigasus for the FPGA answer, and the DOCA GPUNetIO posts for the modern data path.*

**The first wave (GPU-accelerated IDS)**
- [Gnort: High Performance Network Intrusion Detection Using Graphics Processors](https://www.ics.forth.gr/_pdf/brochures/gnort.raid08.pdf): Vasiliadis et al., RAID 2008.
- [PacketShader: A GPU-Accelerated Software Router](https://sites.cs.ucsb.edu/~ravenben/classes/276/papers/hjp10.pdf): Han, Jang, Park and Moon, SIGCOMM 2010.
- [MIDeA: A Multi-Parallel Intrusion Detection Architecture](https://projects.ics.forth.gr/dcs/Activities/papers/midea.css11.pdf): Vasiliadis, Polychronakis and Ioannidis, CCS 2011.
- [Kargus project page](https://shader.kaist.edu/kargus/) and [talk slides](https://hacking.kaist.ac.kr/pubs/2012/jamshed:kargus-slides.pdf): Jamshed et al., CCS 2012.
- [PFAC: Parallel Failureless Aho-Corasick](https://developer.download.nvidia.com/GTC/PDF/GTC2012/PresentationPDF/S0054-GTC2012-PFAC-GPU-Algorithm.pdf): Lin et al., GTC 2012.
- [GASPP: A GPU-Accelerated Stateful Packet Processing Framework](https://www.csd.uoc.gr/~gvasil/papers/gaspp.atc14.pdf): Vasiliadis et al., USENIX ATC 2014.

**The debate**
- [Raising the Bar for Using GPUs in Software Packet Processing](https://www.pdl.cmu.edu/ftp/associated/gopt_nsdi.pdf): Kalia et al., NSDI 2015 (G-Opt).
- [APUNet: Revitalizing GPU as Packet Processing Accelerator](https://chhwang.github.io/pubs/nsdi17_go.pdf): Go et al., NSDI 2017.
- [Achieving 100Gbps Intrusion Prevention on a Single Server](https://www.usenix.org/conference/osdi20/presentation/zhao-zhipeng): Zhao et al., OSDI 2020 (Pigasus), with [Adrian Colyer's summary](https://blog.acolyer.org/2020/11/16/pigasus/).
- [Hyperscan: A Fast Multi-pattern Regex Matcher for Modern CPUs](https://usenix.org/system/files/nsdi19-wang-xiang.pdf): Wang et al., NSDI 2019.
- [Hyperflex: A SIMD-based DFA Model for Deep Packet Inspection](https://arxiv.org/abs/2512.07123v1): Liu et al., arXiv, December 2025.

**The modern data path**
- [Packet Processing on GPU at 100GbE Line Rate](https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9730-packet-processing-on-gpu-at-100gbe-line-rate.pdf): Agostini and Tekur, GTC 2019.
- [DPDK gpudev programming guide](https://doc.dpdk.org/guides/prog_guide/gpudev.html), [rte_gpudev.h](https://www.mankier.com/3/rte_gpudev.h) and [DPDK 21.11 release notes](https://doc.dpdk.org/guides-21.11/rel_notes/release_21_11.html).
- [Inline GPU Packet Processing with NVIDIA DOCA GPUNetIO](https://developer.nvidia.com/blog/inline-gpu-packet-processing-with-nvidia-doca-gpunetio/): Agostini, NVIDIA, December 2022 (updated May 2023).
- [Realizing the Power of Real-Time Network Processing with NVIDIA DOCA GPUNetIO](https://developer.nvidia.com/blog/realizing-the-power-of-real-time-network-processing-with-nvidia-doca-gpunetio): Agostini et al., NVIDIA, July 2023.
- [DOCA GPUNetIO](https://networking-docs.nvidia.com/doca/sdk/doca-gpunetio) and [DOCA GPU Packet Processing application](https://networking-docs.nvidia.com/doca/sdk/doca-gpu-packet-processing-application-guide): NVIDIA docs, DOCA 3.6.1.

**Status records**
- [Suricata commit removing CUDA](https://lists.openinfosecfoundation.org/pipermail/oisf-devel/2018-January/004032.html): December 30, 2017.
- [DOCA 2.5 release notes](https://networking-docs.nvidia.com/doca/archive/2-5-0/nvidia-doca-release-notes): RegEx and DPI libraries discontinued.
- [Vectorscan README](https://git.stit.tech/github_mirrors/vectorscan/raw/commit/8d1c7c49f0115499b78a253af3df414abf34c988/README.md): the open Hyperscan fork and Intel's 5.5 licence change.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[GPU Regex and Automata Matching]] — The matching algorithms (Aho-Corasick tables, NFA worklists, bit-parallel and bitstream regex) this pipeline runs.
- [[GPUDirect RDMA and Storage]] — How a NIC writes straight into GPU memory, and GDAKI for GPU-initiated networking.
- [[Persistent Kernels and Stream-K]] — The long-running kernel shape behind gpudev and GPUNetIO receive loops.
- [[GPU-Resident Control Loops]] — CPU-free loops on the GPU, the general form of GPU-driven receive.
- [[Forward Progress and Inter-Block Synchronization]] — Why spin-waiting receive and processing kernels need co-resident blocks.
- [[CUDA Memory Model and Atomics]] — System-scope fences between GPU kernels, the NIC and the CPU.
- [[GPU-Initiated Communication with NVSHMEM]] — The same kernel-initiated NIC access used for RDMA instead of Ethernet.
- [[GPU Host Interface - Channels, Pushbuffers and Runlists]] — Doorbells and work submission on the GPU side, the mirror image of NIC doorbells.
- [[CUDA Graphs]] — The other way to cut launch overhead when a persistent kernel is too rigid.
- [[Streams, Events and Async Execution]] — Copy and compute overlap, the pipelining PacketShader and MIDeA relied on.
- [[Warp Divergence and Warp-Level Primitives]] — Why packets of mixed length waste lanes.
- [[Memory Coalescing]] — Why packet layout in memory matters for matching kernels.
- [[Sorting and Hashing on GPUs]] — GPU hash tables for flow state and radix sort for grouping packets.
- [[Occupancy and Latency Hiding]] — The GPU's latency hiding, which G-Opt reproduced on CPUs.
- [[Coherent CPU-GPU Superchips]] — Shared memory between CPU and GPU, the discrete-GPU version of APUNet's zero copy.
- [[GPU String Processing]] — String layouts and libcudf's regex, the analytics side of GPU matching.
- [[SIMD Text Search]] — The CPU SIMD filters inside Hyperscan and Vectorscan.
- [[Regular Expression Engines]] — DFA, NFA and backtracking engines from the compiler side.
- [[Kernel Bypass Networking]] — DPDK, netmap and user-space packet I/O from the operating-system side.
- [[Linux Networking Stack]] — What kernel-bypass and GPU receive skip.
- [[eBPF]] — In-kernel packet filtering, the CPU alternative for simple rules.
- [[In-Network Computing]] — Pushing packet processing into switches and SmartNICs instead of hosts.
- [[RDMA and Datacenter Transports]] — The transports GPUDirect and GDAKI ride on.
- [[Queueing Theory for Systems]] — Little's law and the rate, latency and buffer trade-off behind batching.
- [[TCP]] — The protocol whose streams an IDS must reassemble.
