---
tags:
  - distributed-systems
  - data-and-storage
  - data-integrity
  - t10-pi
  - nvme
  - linux-block
  - io-uring
  - storage
status: complete
sources:
  - https://oss.oracle.com/%7Emkp/docs/dix.pdf
  - https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt
  - https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background
  - https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.1-2024.08.05-Ratified.pdf
  - https://lore.kernel.org/lkml/YikEs7RNgPXTQolv@gmail.com/T/
  - https://lore.kernel.org/r/20220303201312.3255347-6-kbusch@kernel.org
  - https://lwn.net/Articles/885809/
  - https://lore.gnuweeb.org/io-uring/yq1r06psey3.fsf@ca-mkp.ca.oracle.com/t/
  - https://tangled.org/tjh.dev/kernel/commit/a312e1706ce6c124f04ec85ddece240f3bb2a696
  - https://lists.infradead.org/pipermail/linux-nvme/2025-June/057177.html
  - https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/02222.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2601.1/00930.html
  - https://phoronix.com/news/linux-7.0-block-changes
  - https://lwn.net/Articles/1055367/
  - http://www.mail-archive.com/linux-block@vger.kernel.org/msg44265.html
  - https://www.phoronix.com/news/Linux-7.1-Revamps-T10-PI
  - https://ratatoskr.run/linux-xfs/2026/09/17523253/t
  - https://lwn.net/Articles/1093588/
  - https://www.usenix.org/conference/fast26/presentation/gupta
  - https://www.usenix.org/system/files/fast26-gupta.pdf
  - https://www.usenix.org/legacy/events/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/main.html
  - https://www.kernel.org/doc/html/v6.8/admin-guide/device-mapper/dm-integrity.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Metadata Beside Every Block|Metadata Beside Every Block]]
    - [[#The Three Tags|The Three Tags]]
    - [[#DIF and DIX: Where the Metadata Travels|DIF and DIX: Where the Metadata Travels]]
    - [[#Protection Types|Protection Types]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#NVMe Guard Formats|NVMe Guard Formats]]
    - [[#Who Generates and Who Checks|Who Generates and Who Checks]]
    - [[#The Linux Block Integrity Layer|The Linux Block Integrity Layer]]
    - [[#Applications Sending PI Through io_uring|Applications Sending PI Through io_uring]]
    - [[#File System Protection Information|File System Protection Information]]
    - [[#Why PI Misses Lost Writes|Why PI Misses Lost Writes]]
    - [[#Software Emulation: dm-integrity|Software Emulation: dm-integrity]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Block-layer data protection, usually called T10 PI, gives every disk block a few extra bytes holding a checksum, an application tag and an address tag. Every hop from the application to the media can check them, which catches corrupted and misdirected blocks in flight. It cannot catch a write that never happened, and it only helps when the device, the kernel and the software above all take part.*

- **What it is.** A small tuple stored with each logical block: a **guard** (CRC of the data), an **application tag** (16 bits for the software above) and a **reference tag** (usually the block's address) ([Petersen, Oracle](https://oss.oracle.com/%7Emkp/docs/dix.pdf); [fio blog](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background)).
- **Formats.** SCSI and the first NVMe format use an 8-byte tuple with a CRC-16 guard. NVMe added 16-byte tuples with a 32-bit or 64-bit guard for blocks of 4 KiB or more, plus an optional storage tag. Linux supports the CRC-16 and CRC-64 guards; it supports neither storage tags nor the 32-bit guard in its integrity profiles ([Busch, 2022](https://lore.kernel.org/lkml/YikEs7RNgPXTQolv@gmail.com/T/); [Gupta, 2025](https://lists.infradead.org/pipermail/linux-nvme/2025-June/057177.html)).
- **Linux in late 2026.** The block layer generates and checks PI automatically for any file system; since 6.14 an application can send its own PI with `O_DIRECT` reads and writes through [[io_uring]]; since 7.1 XFS generates and checks PI itself, which lets it see errors and speeds 4 KiB reads by up to 15% ([Phoronix, Apr 2026](https://www.phoronix.com/news/Linux-7.1-Revamps-T10-PI)).
- **The gap.** A lost write leaves the old block in place with a valid guard and the right reference tag, so PI accepts it. Catching that needs the expected version or checksum stored somewhere else, as [[End-to-End Data Integrity]] describes for ZFS.

## ***The Problem***
---
*A block can be damaged or misplaced at every hop between an application's buffer and the flash or platter. Checks that live inside one hop, like a drive's ECC or a link CRC, protect only that hop. PI is a check that rides along with the block across all of them.*

- **Many hops, many owners.** A write passes from application memory through the kernel, the host adapter, possibly a SAN switch and an array, to the disk. Petersen's DIX paper describes each of these as a place where data can be corrupted and where, with PI, it can be checked before it is passed on ([Petersen](https://oss.oracle.com/%7Emkp/docs/dix.pdf)).
- **Misplaced data looks healthy.** NetApp's study of 1.53 million drives over 41 months saw about 400,000 checksum mismatches, and separately caught blocks with the wrong identity (data that belonged elsewhere) on 365 disks, which only an identity check finds ([Bairavasundaram et al., FAST 2008](https://www.usenix.org/legacy/events/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/main.html)). A checksum over the bytes alone says the block is intact; only a tag that names where the block belongs says it is in the wrong place. Field data lives in [[Silent Data Corruption]].
- **Software checks cost CPU and writes.** File systems like Btrfs keep data checksums in a separate tree, which means extra metadata writes. The FAST 2026 Linux integrity paper measured Btrfs on an NVMe SSD writing 813.66 GiB to the device for a random-write job with its checksum tree, against 391.14 GiB when the checksums went into the device's per-block metadata instead ([Gupta et al., FAST 2026](https://www.usenix.org/system/files/fast26-gupta.pdf)).
- **Hardware alone isn't enough either.** The same paper argues that "standalone hardware-only or software-only methods fail to provide comprehensive coverage in detecting data corruption" ([Gupta et al.](https://www.usenix.org/conference/fast26/presentation/gupta)): the drive can't see corruption that happened in host memory before the PI was computed, and software can't see where the drive put the block.

## ***Foundations***
---
*Four ideas explain PI: drives can store extra bytes per block, the tuple has three tags with different jobs, the tags can travel with the data or beside it, and a "type" says how strictly the address tag is checked.*

### Metadata Beside Every Block

*A drive formatted for metadata stores a few extra bytes with every logical block, for example 4096 + 8 or 4096 + 64. PI is a standard layout for some of those bytes.*

When an NVMe namespace or SCSI disk is formatted with metadata, each logical block carries a metadata area alongside its data. The protection tuple occupies part of it. NVM Command Set 1.0 and later put the PI in the **last** bytes of the metadata; in that case the guard covers the data block *and* any metadata bytes before the PI. If PI sits in the first bytes instead, the guard covers only the data ([fio blog](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background)). Bytes not used by PI are free for the host, which is how a file system can keep its own checksum there ([Gupta et al.](https://www.usenix.org/system/files/fast26-gupta.pdf)).

### The Three Tags

*Each tag answers a different question: is this the right data, is it the data my software expected, and is it in the right place.*

| Tag | Answers | Checked against |
|---|---|---|
| **Guard** | Are the bytes intact? | A CRC recomputed over the data (and preceding metadata) |
| **Application tag** | Is this what my software tagged it as? | A value and mask supplied with the command; opaque to the drive |
| **Reference tag** | Is this block where it should be? | Usually the low bits of the LBA, incremented per block |

The application tag is 16 bits in every format ([fio blog](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background)). The guard check for a block of data $D$ is

$$
\text{accept} \iff \text{CRC}(D \,\|\, M_{\text{pre}}) = G
$$

where $M_{\text{pre}}$ is any metadata before the tuple and $G$ is the stored guard. In plain terms: recompute the checksum and compare. For errors that look random, an $n$-bit CRC lets about $2^{-n}$ of corrupted blocks slip through (a standard property of CRCs, not a measured figure). *Worked example:* if a faulty cable corrupts one million 512-byte sectors at random, a 16-bit guard would be expected to miss about $10^6 / 65{,}536 \approx 15$ of them, and a 64-bit guard essentially none. That gap, and longer blocks, are why NVMe added wider guards.

### DIF and DIX: Where the Metadata Travels

*DIF stores the tuple interleaved with the data on the wire to the disk; DIX keeps it in a separate buffer between the OS and the controller. Together they cover the path from host memory to media.*

- **DIF (extended LBA):** metadata is contiguous with each block's data. In T10 terms this is the controller-to-disk leg ([Petersen](https://oss.oracle.com/%7Emkp/docs/dix.pdf)).
- **DIX (separate buffer):** the OS hands the controller two scatter-gather lists, one for data and one for PI, so page-cache pages don't need to be reshaped. The controller interleaves them on writes and splits them on reads ([kernel docs](https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt)).
- On NVMe the choice between the two is made when the namespace is formatted ([fio blog](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background)).

### Protection Types

*The protection type decides what the reference tag means: the block's address, a value the host chooses, or nothing.*

| Type | Reference tag | Use |
|---|---|---|
| **Type 1** | Low bits of the LBA; host passes the starting LBA's tag | Catches misdirected writes against a fixed address |
| **Type 2** | Host-chosen starting value, incremented per block | Lets the host use its own numbering instead of the LBA |
| **Type 3** | Not checked | Guard (and app tag) only |
| **Type 0** (Linux usage) | No PI checked; metadata space reserved | Host stores its own data, e.g. a CRC32C |

Types 1 to 3 follow the SCSI SBC-3 model. An application tag of `FFFFh` (and, for Type 3, an all-ones reference tag too) is an escape value that turns off checking for that block ([fio blog](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background)). Type 0 is how the FAST 2026 work gets CRC32C on drives whose PI engine only does CRC-16 or CRC-64 ([Gupta et al.](https://www.usenix.org/system/files/fast26-gupta.pdf)).

*Worked example (reference tag range):* a Type 1 tag holds the low 32 bits of the LBA, so with 512-byte sectors it repeats every $2^{32} \times 512\text{ B} = 2\text{ TiB}$, and with 4 KiB blocks every 16 TiB. A write misdirected by exactly that distance would carry a matching tag (my arithmetic). NVMe's 64-bit guard format widens the space to 48 bits, so with 4 KiB blocks it repeats only every $2^{48} \times 4\text{ KiB} = 1\text{ EiB}$.

## ***How We Got Here***
---
*PI started as an enterprise SCSI feature that covered the disk; Linux extended it to host memory in 2007; NVMe widened it for big blocks; and from 2025 Linux opened it to applications and file systems.*

```mermaid
timeline
    title Block-layer data protection
    2007 : DIX proposal and Linux data integrity framework carry PI from OS memory to disk
    2008 : NetApp field study separates checksum mismatches from misplaced blocks
    2021 : NVMe TP 4068 adds 16-byte PI formats with wider guards
    2022 : Linux adds CRC-64 guard support
    2024 : Linux 6.9 handles PI at any offset in the metadata
    2025 : Linux 6.14 io_uring PI for O_DIRECT; 6.17 capability ioctl
    2026 : Linux 7.0 ublk integrity; FAST paper; 7.1 file system PI in XFS
```

| When | What changed | Why it mattered | Source |
|---|---|---|---|
| 2007 | **DIX and the Linux integrity framework.** 8 bytes per sector carried in a separate buffer from the OS to the controller; the block layer generates PI at `submit_bio()` and verifies on read completion. | Extends PI from the disk to host memory without changing file systems. | [Petersen](https://oss.oracle.com/%7Emkp/docs/dix.pdf); [kernel docs](https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt) |
| 2008 | **NetApp corruption study.** Checksum mismatches on 3,855 of 1.53 million disks; identity discrepancies on 365. | Showed misplaced and lost data is real, and caught by identity checks, not checksums. | [Bairavasundaram et al.](https://www.usenix.org/legacy/events/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/main.html) |
| 2021 to 2022 | **NVMe wide guards.** TP 4068 formats with 16-byte tuples; Linux supports CRC-64 with 48-bit reference tags but not storage tags. | Stronger checks for 4 KiB blocks and larger drives. | [LWN](https://lwn.net/Articles/885809/); [Busch](https://lore.kernel.org/lkml/YikEs7RNgPXTQolv@gmail.com/T/) |
| 2024 | **Flexible PI placement (Linux 6.9).** Drivers report a `pi_offset`. | Drives formatted with PI in the last bytes stopped being rejected. | [Gupta et al.](https://www.usenix.org/system/files/fast26-gupta.pdf) |
| 2025 | **io_uring PI (6.14) and `FS_IOC_GETLBMD_CAP` (6.17).** | Applications can send and receive PI and discover the device's format. | [6.14 pull](https://tangled.org/tjh.dev/kernel/commit/a312e1706ce6c124f04ec85ddece240f3bb2a696); [6.17 vfs integrity pull](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/02222.html) |
| 2026 | **ublk integrity (7.0), FS-PI in XFS (7.1).** | User-space block servers and file systems become PI participants. | [Phoronix 7.0](https://phoronix.com/news/linux-7.0-block-changes); [Phoronix 7.1](https://www.phoronix.com/news/Linux-7.1-Revamps-T10-PI) |

## ***How It Works***
---
*The mechanics: the tuple formats, who computes and checks the tags at each hop, how Linux plumbs them through the block layer, how applications and file systems now supply their own, and where the protection stops.*

### NVMe Guard Formats

*NVMe defines three tuple layouts. The 16-bit one is the classic 8-byte T10 tuple; the 32-bit and 64-bit ones use 16 bytes and need blocks of at least 4 KiB.*

| Format | Tuple | Guard | App tag | Storage + reference space | Min block |
|---|---|---|---|---|---|
| **16b Guard** | 8 bytes | 2 bytes, CRC-16 (T10-DIF) | 2 bytes | 4 bytes | any |
| **32b Guard** | 16 bytes | 4 bytes, CRC-32C | 2 bytes | 10 bytes | 4 KiB |
| **64b Guard** | 16 bytes | 8 bytes, CRC-64 (Rocksoft) | 2 bytes | 6 bytes | 4 KiB |

Sizes and the 4 KiB minimum are from the [fio blog](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background) (NVM Command Set 1.0c); the CRC-64 polynomial `0xAD93D23594C93659` with Rocksoft parameters is from [Busch's 2022 patch](https://lore.kernel.org/r/20220303201312.3255347-6-kbusch@kernel.org), and the guard types Linux reports are CRC-16 T10-DIF, IP checksum and CRC-64 NVMe ([Gupta, 2025](https://lists.infradead.org/pipermail/linux-nvme/2025-June/057177.html)). S3's default `CRC64NVME` checksum is this same CRC-64 ([[End-to-End Data Integrity]]).

```mermaid
packet-beta
title 16b Guard tuple (8 bytes)
0-15: "Guard: CRC-16 T10-DIF"
16-31: "Application tag"
32-63: "Reference tag (32-bit)"
```

```mermaid
packet-beta
title 64b Guard tuple (16 bytes), no storage tag
0-63: "Guard: CRC-64"
64-79: "Application tag"
80-127: "Reference tag (48-bit)"
```

**Storage tags.** In the wider formats, the "storage and reference space" can be split by the namespace's Storage Tag Size (STS) into a host-defined storage tag and a shorter reference tag; the command's Storage Tag Check bit says whether to compare it, and with STS 0 there is no storage tag ([NVM Command Set 1.1](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.1-2024.08.05-Ratified.pdf)). Linux's NVMe driver skipped namespaces formatted with storage tags when wide guards were added, because "the block layer doesn't support variable length reference tags" ([Busch, 2022](https://lore.kernel.org/lkml/YikEs7RNgPXTQolv@gmail.com/T/)), and its 2025 capability ioctl still always reports a storage tag size of zero ([Gupta, 2025](https://lists.infradead.org/pipermail/linux-nvme/2025-June/057177.html)).

### Who Generates and Who Checks

*Each command says whether the host or the controller writes the tuple, and which tags the controller must check. Every hop that can check, should, before passing data on.*

- **PRACT** ("protection information action"): with `PRACT=0` the host generates PI and sends data plus metadata. With `PRACT=1` the controller generates it on writes; if the metadata is exactly the PI, no metadata crosses the bus at all ([fio blog](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background)). `PRACT=1` protects only from the controller down.
- **PRCHK** bits pick the checks: guard (recompute the CRC), application tag (compare under a mask) and reference tag (Types 1 and 2 only) ([fio blog](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background)).

```mermaid
sequenceDiagram
    participant A as Application or file system
    participant K as Linux block layer
    participant C as Controller (HBA or NVMe)
    participant M as Media
    A->>A: compute guard, app tag, ref tag (if it owns PI)
    A->>K: data + PI buffer (io_uring or bio)
    K->>K: generate PI if none was supplied (write_generate)
    K->>C: data SGL + PI SGL (DIX)
    C->>C: check guard and ref tag (PRCHK)
    C->>M: data + tuple stored together (DIF)
    M-->>C: read: data + tuple
    C->>C: check before returning
    C-->>K: data + PI
    K-->>A: verify (read_verify) or hand PI up
```

*Worked example (corruption caught mid-path):* an application writes LBA 1000 of a Type 1 namespace with guard `0x3A71` and reference tag 1000. A bad DMA engine in the adapter flips one bit. The controller recomputes the CRC, gets a different value, and fails the write with a guard error instead of storing bad data. Without PI the drive would store the flipped block with a fresh, matching ECC, and the error would only surface on a later read, if at all.

### The Linux Block Integrity Layer

*Linux attaches an integrity payload to each bio. For an ordinary file system the block layer fills it in on write and checks it on read, so PI works with no file system changes.*

- **The payload.** With `CONFIG_BLK_DEV_INTEGRITY`, each `struct bio` can carry a `bio_integrity_payload`, a small bio of its own pointing at the PI pages ([kernel docs](https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt)).
- **Profiles and stacking.** A device advertises its format in the integrity part of its queue limits. Stacked devices must pick a profile all their members support; the docs list DM and MD linear, RAID0 and RAID1 as supported, while RAID4/5/6 "need more work" because of the application tag ([kernel docs](https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt)). See [[Erasure Coding]] for why parity complicates per-block tags.
- **Automatic mode.** "The IMD will be automatically generated by the block layer at submit_bio() time in case of a WRITE", and "a READ request will cause the I/O integrity to be verified upon completion"; both can be turned off with `/sys/block/<bdev>/integrity/write_generate` and `read_verify` ([kernel docs](https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt)).
- **Cheaper checksums.** Because CRC-16 is slow in software, some adapters accept an IP checksum from the OS and convert it to CRC-16 for the wire ([kernel docs](https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt)).
- **Stable pages.** A PI guard is computed over the data before DMA, so the data must not change in between. Linux 7.0 added bounce buffering for direct I/O when the device or file system needs stable pages, which fixed all but one xfstests failure on PI-capable devices ([Phoronix, Feb 2026](https://phoronix.com/news/linux-7.0-block-changes)). This is the "carry the checksum, don't recompute it" rule from [[End-to-End Data Integrity]] at the kernel level.

Automatic mode has a limit the end-to-end argument predicts: PI generated at `submit_bio()` certifies whatever was in memory at that moment, so corruption earlier in the application or page cache is blessed, not caught. That is why the newer work moves generation upward.

### Applications Sending PI Through io_uring

*Since Linux 6.14 an application can attach its own PI buffer to an `O_DIRECT` read or write through io_uring, so the checksum covers the application's buffer, not just the kernel's.*

The 6.14 io_uring pull added "Support for PI meta data read/write via io_uring, with NVMe and SCSI covered" ([6.14 merge](https://tangled.org/tjh.dev/kernel/commit/a312e1706ce6c124f04ec85ddece240f3bb2a696)). The interface extends ordinary read and write opcodes with attributes rather than new opcodes ([v11 cover letter](https://lore.gnuweeb.org/io-uring/yq1r06psey3.fsf@ca-mkp.ca.oracle.com/t/)):

- The SQE's `attr_type_mask` is set to `IORING_RW_ATTR_FLAG_PI` and `attr_ptr` points at a `struct io_uring_attr_pi`: `flags`, a 16-bit `app_tag`, the metadata buffer's `len` and `addr`, and a `seed` for reference-tag remapping.
- `IO_INTEGRITY_CHK_GUARD`, `_REFTAG` and `_APPTAG` choose which checks the device performs. Support is advertised by `IORING_FEAT_RW_ATTR`.
- It works only with direct I/O; buffered files return `-EOPNOTSUPP`. The FAST 2026 paper gives page-cache writeback and mmap as the reasons ([Gupta et al.](https://www.usenix.org/system/files/fast26-gupta.pdf)). See [[Buffered vs Direct IO in Databases]].

An application learns the device's layout with the `FS_IOC_GETLBMD_CAP` ioctl, merged for 6.17. It returns the protection interval, metadata size, PI size and offset, guard type, and app, reference and storage tag sizes; all fields are zero if the device has no metadata, and at merge it worked only on block devices ([Gupta, 2025](https://lists.infradead.org/pipermail/linux-nvme/2025-June/057177.html); [6.17 pull](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/02222.html)).

### File System Protection Information

*Linux 7.1 lets a file system generate and verify PI itself. The file system then sees integrity errors and can react, and reads get faster because work is batched.*

Christoph Hellwig's series moves PI generation and checking from "automatic below the covers" into iomap, with XFS wired up ([Phoronix, Apr 2026](https://www.phoronix.com/news/Linux-7.1-Revamps-T10-PI); [LWN](https://lwn.net/Articles/1055367/)). His stated reasons ([v4 cover letter, Feb 2026](http://www.mail-archive.com/linux-block@vger.kernel.org/msg44265.html)):

- **A wider envelope.** The file system sees integrity errors and could act on them, for example by reading a redundant copy; it also prepares for io_uring PI passthrough on files, which "will follow next".
- **Less overhead.** Block-layer automatic PI schedules a work item per bio; iomap's completion workqueue batches them. Writes were unchanged; 4 KiB reads were up to 15% faster on an older enterprise SSD, with smaller gains at larger sizes.

The FAST 2026 paper by the Samsung team and Hellwig describes the design as **FS-PI** ([Gupta et al.](https://www.usenix.org/system/files/fast26-gupta.pdf)):

- **XFS** gets data checksums with no on-disk format change, via an `IOMAP_F_INTEGRITY` flag, for both direct and buffered I/O. With Type 0 it can store CRC32C. Measured cost: about 4% on direct random writes and about 20% on buffered sequential writes. XFS has no redundant copy, so a failed check becomes an I/O error.
- **Btrfs** (in the paper's implementation) gains a `dev_pi` mount option that drops the separate data checksum tree and keeps checksums in the device metadata. Host writes for direct random writes fell 52% and Varmail throughput rose about 13%. Recovery from a redundant copy on a PI failure was left for future work.
- File system metadata that already carries its own checksums is sent with `REQ_NOINTEGRITY`, letting the drive insert and strip PI itself.

### Why PI Misses Lost Writes

*A lost write leaves the old block, with its old and perfectly valid tuple, at the right address. Nothing in the tuple says which version should be there, so every check passes.*

A lost write is one "not written but thought of as written" ([Bairavasundaram et al.](https://www.usenix.org/legacy/events/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/main.html)). Walk through it on a Type 1 namespace:

1. LBA 7000 holds version 1, with guard `CRC(v1)` and reference tag 7000.
2. The host writes version 2 with guard `CRC(v2)` and reference tag 7000. The drive acknowledges but its firmware drops the write.
3. A read of LBA 7000 returns v1. Guard check: `CRC(v1)` matches the stored `CRC(v1)`. Reference check: 7000 is expected and found. Every check passes and the application silently reads stale data.

The fix has to store the expected state *outside* the block:

- **A version in the application tag.** The FAST 2026 paper notes the app tag "can help detect lost writes if it includes a sequence number, version identifier, or timestamp" ([Gupta et al.](https://www.usenix.org/system/files/fast26-gupta.pdf)). But 16 bits wrap quickly, and the reader must know the expected value, which means keeping it elsewhere anyway.
- **The checksum or version in the parent.** ZFS keeps each block's checksum in the pointer that references it, so a stale block fails against the parent's expectation ([[End-to-End Data Integrity]], [[Copy-on-Write File Systems]]).
- **Identity plus parity.** NetApp stored each block's file system identity in its integrity segment and checked it on reads, and compared parity during scrubs ([Bairavasundaram et al.](https://www.usenix.org/legacy/events/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/main.html)).

$$
\text{lost write undetected} \iff \text{stored tuple} = \text{tuple}(v_{\text{old}}) \text{ is self-consistent and } \text{ref} = \text{LBA}
$$

In words: PI checks that a block agrees with itself and with its address, never that it agrees with the history of writes. Replication-level defenses like [[Anti-Entropy and Repair]] and protocol-aware recovery in [[Crash Consistency]] close that gap across machines.

### Software Emulation: dm-integrity

*Where the drive has no metadata space, Linux's dm-integrity target fakes it: it stores per-sector tags in a separate area, at the cost of extra writes.*

dm-integrity "emulates a block device that has additional per-sector tags that can be used for storing integrity information" ([kernel docs](https://www.kernel.org/doc/html/v6.8/admin-guide/device-mapper/dm-integrity.html)). Because data and tags are written separately, a crash can leave them out of step, so it offers modes: journaled (data written twice, both or neither land), direct (faster, but after a crash "it is possible that the data and integrity tag doesn't match"), and bitmap (tracks regions that may be inconsistent). Combined with dm-crypt it gives authenticated disk encryption, returning an I/O error instead of random data if the ciphertext was tampered with.

## ***Where It Is Now***
---
*As of December 2026 Linux supports PI end to end for applications using direct I/O and for XFS, and the work has moved to performance and corner cases. Storage tags, CRC-32C guards and file-level io_uring PI are still missing upstream.*

- **Linux 7.1 (April 2026) moved PI generation into the file system for XFS**, with up to 15% faster 4 KiB reads ([Phoronix, Apr 14 2026](https://www.phoronix.com/news/Linux-7.1-Revamps-T10-PI)). A September 2026 fix found that "file system PI generation is silently skipped for zoned writes on integrity-enabled devices"; it was applied to XFS for-next on September 11 and marked for stable 7.1 ([linux-xfs, Sep 2026](https://ratatoskr.run/linux-xfs/2026/09/17523253/t)).
- **Linux 7.0 (February 2026) added integrity support to ublk**, so user-space block servers can advertise PI and receive integrity data with requests; checking guard, reference and app tags on the server side was dropped from the series until the interface is settled ([Phoronix, Feb 2026](https://phoronix.com/news/linux-7.0-block-changes); [Sander Mateos, Jan 2026](https://lkml.iu.edu/hypermail/linux/kernel/2601.1/00930.html)).
- **Faster metadata buffers.** A September 2026 series from Pure Storage lets io_uring NVMe passthrough use registered buffers for metadata, since pinning metadata pages per I/O is costly at high IOPS; it notes `IORING_RW_ATTR_FLAG_PI` could benefit too but doesn't change it ([LWN, Sep 2026](https://lwn.net/Articles/1093588/)).
- **Research: FS-PI at FAST 2026.** XFS and Btrfs keeping checksums in device metadata; Btrfs wrote 52% less to the device, which the authors convert to about 23% longer SSD life ([Gupta et al.](https://www.usenix.org/system/files/fast26-gupta.pdf)). The Btrfs part is the paper's implementation; I found no sign it is upstream.
- **Still missing.** Storage tags aren't supported ([Gupta, 2025](https://lists.infradead.org/pipermail/linux-nvme/2025-June/057177.html)); Linux reports no CRC-32C guard type, and the paper says most devices implement only CRC-16 or CRC-64 anyway ([Gupta et al.](https://www.usenix.org/system/files/fast26-gupta.pdf)); io_uring PI on regular files was announced as the next step after 7.1 but I found no merge as of December 2026.

## ***Trade-offs & Open Problems***
---
*PI is cheap per block but expensive to adopt: it needs the right drive format, a stack that passes metadata intact, and stable buffers. And it still can't see the most dangerous failure, a write that silently didn't happen.*

| Choice | Gain | Cost |
|---|---|---|
| Block layer generates PI (default) | Works for any file system, no code changes | Blesses corruption above `submit_bio()`; per-bio work items |
| File system generates PI (XFS, 7.1) | File system sees and can handle errors; faster reads | Buffered sequential writes about 20% slower in the paper's tests |
| Application supplies PI (io_uring) | Covers the application's own buffer | Direct I/O only; application must know the format |
| Controller generates PI (`PRACT=1`) | No host CPU or bus cost | Protects only from the controller down |
| dm-integrity | Works on drives without metadata | Extra writes; journaling doubles data writes |

- **Lost writes.** The biggest open gap. PI can't detect them without a version kept elsewhere, and a 16-bit app tag is a thin place to keep one.
- **Format lock-in.** Metadata size and PI type are set when a namespace is formatted, and Linux ignores namespaces with storage tags, so a drive's richest format may be unusable.
- **Stacking.** RAID 4/5/6 can't pass PI through cleanly ([kernel docs](https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt)), which is where many deployments sit.
- **Detection without repair.** On XFS a failed check is just an I/O error; repair needs a copy from [[Replication]] or [[Erasure Coding]].
- **Coverage above the block layer.** Data corrupted in CPU or memory before any checksum is computed passes every check ([[Silent Data Corruption]], [[Algorithm-Based Fault Tolerance]]).

## ***Resources***
---
*Start with Petersen's DIX paper and the kernel's data-integrity document for the model, the fio blog for NVMe formats and command bits, then the FAST 2026 paper for where Linux is going.*

- [I/O Controller Data Integrity Extensions](https://oss.oracle.com/%7Emkp/docs/dix.pdf): Martin K. Petersen, Oracle, 2007 to 2009.
- [Linux block data integrity documentation](https://docs.kernel.org/7.1/_sources/block/data-integrity.rst.txt): kernel docs (design from 2007, current tree).
- [Fio end-to-end data protection, part 1](https://github-wiki-see.page/m/vincentkfu/fio-blog/wiki/Fio-end-to-end-data-protection-part-1-background): Ankit Kumar and Vincent Fu. NVMe formats, PRACT and PRCHK.
- [NVM Express NVM Command Set Specification 1.1](https://nvmexpress.org/wp-content/uploads/NVM-Express-NVM-Command-Set-Specification-Revision-1.1-2024.08.05-Ratified.pdf): NVM Express, August 2024. Section 5.3.
- [64-bit data integrity field support](https://lore.kernel.org/lkml/YikEs7RNgPXTQolv@gmail.com/T/): Keith Busch, March 2022; [CRC-64 Rocksoft patch](https://lore.kernel.org/r/20220303201312.3255347-6-kbusch@kernel.org); [LWN coverage](https://lwn.net/Articles/885809/).
- [Read/Write with meta/integrity, v11](https://lore.gnuweeb.org/io-uring/yq1r06psey3.fsf@ca-mkp.ca.oracle.com/t/): Anuj Gupta, November 2024; [6.14 io_uring pull](https://tangled.org/tjh.dev/kernel/commit/a312e1706ce6c124f04ec85ddece240f3bb2a696).
- [fs: add ioctl to query metadata and protection info capabilities](https://lists.infradead.org/pipermail/linux-nvme/2025-June/057177.html): Anuj Gupta, June 2025; [6.17 vfs integrity pull](https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/02222.html).
- [ublk: add support for integrity data, v4](https://lkml.iu.edu/hypermail/linux/kernel/2601.1/00930.html): Caleb Sander Mateos, January 2026.
- [Support file system generated / verified integrity information, v4](http://www.mail-archive.com/linux-block@vger.kernel.org/msg44265.html): Christoph Hellwig, February 2026; [LWN](https://lwn.net/Articles/1055367/); [Phoronix on 7.1](https://www.phoronix.com/news/Linux-7.1-Revamps-T10-PI); [Phoronix on 7.0 block](https://phoronix.com/news/linux-7.0-block-changes).
- [xfs: set IOMAP_F_INTEGRITY for zoned writes on integrity devices](https://ratatoskr.run/linux-xfs/2026/09/17523253/t): September 2026.
- [io_uring/nvme: support fixed buffer for metadata](https://lwn.net/Articles/1093588/): Caleb Sander Mateos, September 2026.
- [Advancing Data Integrity in Linux](https://www.usenix.org/conference/fast26/presentation/gupta): Gupta, Hellwig et al., FAST 2026 ([PDF](https://www.usenix.org/system/files/fast26-gupta.pdf)).
- [An Analysis of Data Corruption in the Storage Stack](https://www.usenix.org/legacy/events/fast08/tech/full_papers/bairavasundaram/bairavasundaram_html/main.html): Bairavasundaram et al., FAST 2008.
- [dm-integrity](https://www.kernel.org/doc/html/v6.8/admin-guide/device-mapper/dm-integrity.html): kernel docs.

## ***Related Notes***
---
*This note is the block-level mechanism. The end-to-end design question, the field data on corruption and the OS plumbing each live in their own notes.*

- [[End-to-End Data Integrity]] — The end-to-end argument, parent-stored checksums and scrubbing; this note expands its T10 PI section.
- [[Silent Data Corruption]] — Field data on how often disks, memory and CPUs corrupt data.
- [[Crash Consistency]] — Lost and torn writes from the ordering side, and protocol-aware recovery.
- [[Buffered vs Direct IO in Databases]] — Why io_uring PI works only for direct I/O, and what databases give up for it.
- [[SSD Interference and Data Placement]] — The SSD write amplification that moving checksums into device metadata reduces.
- [[Copy-on-Write File Systems]] — ZFS and Btrfs checksum trees, which FS-PI can replace or complement.
- [[File Systems]] — XFS and ext4, where FS-PI now lives.
- [[Erasure Coding]] — Parity layouts that make per-block tags hard to stack.
- [[Replication]] — Where the good copy comes from after PI detects damage.
- [[Anti-Entropy and Repair]] — Cross-replica checks that catch what PI can't, like lost writes.
- [[Algorithm-Based Fault Tolerance]] — Protecting data before any checksum is computed.
- [[Fleet Health and Hardware Screening]] — Removing devices that corrupt before checks have to fire.
- [[io_uring]] — The submission interface that carries application PI.
- [[Block Layer and IO Schedulers]] — Bios, queues and the layer that holds the integrity payload.
- [[NVMe and User-Space Storage]] — NVMe commands, namespaces and metadata pointers.
