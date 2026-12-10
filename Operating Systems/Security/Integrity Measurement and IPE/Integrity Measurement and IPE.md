---
tags:
  - operating-systems
  - security
  - integrity
  - ima
  - evm
  - dm-verity
  - fs-verity
  - ipe
  - measured-boot
  - remote-attestation
status: complete
sources:
  - https://www.kernel.org/doc/html/v7.4-rc2/security/ipe.html
  - https://kernel.org/doc/html/v7.2/admin-guide/LSM/ipe.html
  - https://docs.kernel.org/7.3/filesystems/fsverity.html
  - https://kernel.org/doc/html/v7.0/admin-guide/device-mapper/verity.html
  - https://kernel.org/doc/html/v7.2/security/IMA-templates.html
  - https://github.com/IBM/ima-doc/blob/main/ima-concepts.rst
  - https://events19.linuxfoundation.org/wp-content/uploads/2017/12/LSS2018-EU-LinuxIntegrityOverview_Mimi-Zohar.pdf
  - https://listman.redhat.com/archives/dm-devel/2012-March/016848.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1106.3/01939.html
  - https://lwn.net/Articles/960265/
  - https://lwn.net/Articles/958348/
  - https://lkml.iu.edu/2403.1/04406.html
  - https://phoronix.com/news/Linux-6.12-IPE-LSM-Security
  - https://go.mail-archive.com/linux-kernel@vger.kernel.org/msg2637713.html
  - https://phoronix.com/news/Linux-7.2-Integrity
  - https://lwn.net/Articles/1088932/
  - https://thomasvanlaere.com/posts/2026/02/azure-linux-os-guard-on-azure-kubernetes-service/
  - https://scrivano.org/posts/2026-06-05-sealing-with-composefs/
  - https://www.linuxjournal.com/content/systemd-enters-rust-era-version-263-rc1-and-new-linux-security-tools
  - https://documentation.suse.com/sles/16.1/html/SLES-keylime/index.html
  - https://arxiv.org/html/2510.03219v1
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Measure, Appraise, Enforce|Measure, Appraise, Enforce]]
    - [[#Hashing Lazily With a Merkle Tree|Hashing Lazily With a Merkle Tree]]
    - [[#Where Trust Starts — Keyrings|Where Trust Starts — Keyrings]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#IMA Measurement and PCR 10|IMA Measurement and PCR 10]]
    - [[#IMA Appraisal and EVM|IMA Appraisal and EVM]]
    - [[#dm-verity — A Sealed Block Device|dm-verity — A Sealed Block Device]]
    - [[#fs-verity — A Sealed File|fs-verity — A Sealed File]]
    - [[#Tree Size and Depth as a Formula|Tree Size and Depth as a Formula]]
    - [[#IPE — Policy on Immutable Properties|IPE — Policy on Immutable Properties]]
    - [[#The Whole Chain on One Machine|The Whole Chain on One Machine]]
    - [[#Remote Attestation With Keylime|Remote Attestation With Keylime]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Secure Boot and measured boot stop at the kernel. Linux's integrity subsystems carry that trust into the running system: IMA measures and checks files, EVM protects their security metadata, dm-verity and fs-verity seal whole disks or single files with Merkle trees, and IPE is a small policy engine that only runs code from sealed storage.*

- **Two questions, two families.** "What ran on this machine?" is answered by **measurement**: IMA hashes files as they are used, logs each hash and folds it into TPM PCR 10, so a remote verifier can check the log. "Should this run at all?" is answered by **appraisal or enforcement**: IMA appraisal checks a signature in an xattr; IPE checks that the file came from a dm-verity volume or fs-verity file it trusts.
- **Merkle trees make it cheap.** dm-verity and fs-verity hash 4 KiB blocks into a tree whose root is signed once. Each block is checked when it is read into the [[Page Cache and Memory Reclaim|page cache]], so a 1 GiB image is never hashed up front, and a disk that changes data after the first check still gets caught.
- **IPE (Linux 6.12, 2024)** came from Microsoft for locked-down, fixed-function systems. Its rules name *properties* that can't change at runtime, such as `dmverity_signature=TRUE`, instead of paths or labels. It ships in Azure's immutable container host.
- **Where it is now (Dec 2026):** Linux 7.2 gave IMA and EVM post-quantum **ML-DSA** signatures and a way to trim the in-memory measurement list; fs-verity for **XFS** reached v15 in August 2026; composefs "seals" whole OS images with one fs-verity digest in the kernel command line; systemd 263-rc1 can load and seal the verity keyrings.

## ***The Problem***
---
*A verified boot chain proves the kernel is genuine, but the kernel then runs thousands of files from a writable disk. Without something more, root or an offline attacker can swap any of them and nothing notices.*

- **Trust ends at the kernel.** [[Boot Process|Secure Boot]] checks signatures up to the kernel and initramfs; measured boot hashes those stages into the TPM. After `switch_root`, `/usr/bin/sshd` is just bytes on ext4.
- **Offline attacks.** Anyone who can mount the disk elsewhere (a stolen laptop, a cloud snapshot, a malicious hypervisor) can rewrite binaries, or remove the xattrs that mark which files need checking.
- **Hostile storage.** A disk or network block device can return good data the first time a file is checked and different data later. Checking a file once at `open()` is not enough.
- **Root is not the owner.** On a firewall appliance or a container host, even root shouldn't be able to run a new binary. That is policy the kernel must enforce, not userspace.
- **Proving it to someone else.** A fleet operator or a tenant wants evidence, from hardware they trust, that a machine is running only approved code. That needs a tamper-evident log anchored in a TPM, the job of [[Confidential Computing|attestation]].

## ***Foundations***
---
*Three ideas carry this note: the difference between recording and blocking, why a hash tree lets you verify lazily, and that every check ends at a key the kernel was told to trust.*

### Measure, Appraise, Enforce

| Function | Question | Who decides | Needs a TPM? | Failure means |
|---|---|---|---|---|
| **Measure** | What was used? | A remote verifier, later | Yes, to make the log tamper-evident | Machine flagged as untrusted |
| **Appraise** | Is this file the one that was signed? | The kernel, now | No | `open`/`exec` returns `EACCES` |
| **Enforce (IPE)** | Is this operation allowed for a file with these properties? | The kernel, now, from a signed policy | No | Operation denied, audit record |
| **Audit** | Log the hash for forensics | Whoever reads the audit log | No | Nothing blocked |

The IBM IMA guide puts the difference plainly: measurement "requires a TPM and an independent verifier", while appraisal checks locally and fails with "Permission denied" ([IMA concepts](https://github.com/IBM/ima-doc/blob/main/ima-concepts.rst)). Measurement is needed because it is "pointless to ask the system if it has been compromised" ([Zohar, LSS-EU 2018](https://events19.linuxfoundation.org/wp-content/uploads/2017/12/LSS2018-EU-LinuxIntegrityOverview_Mimi-Zohar.pdf)): a compromised kernel would lie, but it can't forge a TPM-signed quote over a log it already extended.

### Hashing Lazily With a Merkle Tree

Hashing a whole file before using it is slow when most of it is never read; the fs-verity docs use Android APKs, which carry many resources that are rarely touched, as the example ([fs-verity](https://docs.kernel.org/7.3/filesystems/fsverity.html)). A **Merkle tree** fixes this:

1. Split the data into blocks (usually 4096 bytes) and hash each one.
2. Pack those hashes into 4096-byte blocks and hash *those*. With SHA-256 (32 bytes), 128 hashes fit in a block.
3. Repeat until one block is left. Its hash is the **root hash**.

To check one data block you hash it, compare with its entry in the level above, and climb only until you reach a hash block already verified and cached. Sign the root once and every block is covered. This is the same structure Git and Certificate Transparency use; [[File Systems|file systems]] like Btrfs and ZFS use checksum trees for corruption, but those aren't signed.

### Where Trust Starts — Keyrings

Every check ends at a key. The kernel keeps keys in **keyrings**:

- **Builtin trusted keyring**: certificates compiled into the kernel image, so trusted as far as the kernel itself is (via Secure Boot).
- **Secondary trusted keyring**: can gain certificates at runtime, but only ones signed by a key already in it ([dm-verity docs](https://kernel.org/doc/html/v7.0/admin-guide/device-mapper/verity.html)).
- **Platform keyring**: firmware `db` keys, used by IPE for policy signing if configured ([IPE admin guide](https://kernel.org/doc/html/v7.2/admin-guide/LSM/ipe.html)).
- **`.ima`, `.evm`, `.fs-verity`**: per-subsystem keyrings that root (or a boot-time service) fills.

If root can add any key it likes, signatures stop meaning much, which is why systemd 263 adds a service that loads the certificates early and then **seals** these keyrings ([Linux Journal, Nov 2026](https://www.linuxjournal.com/content/systemd-enters-rust-era-version-263-rc1-and-new-linux-security-tools)).

## ***How We Got Here***
---
*Linux grew one integrity mechanism per decade of need: TPM-based measurement for servers, a block-level seal for Chromebooks and phones, a file-level seal for app packages, and finally a policy engine for appliances.*

```mermaid
timeline
    title Linux runtime integrity
    2009 : IMA measurement (2.6.30), from IBM Research
    2011-2012 : EVM merged (posted 2010-2011, v7 in June 2011), protects security xattrs
    2012 : dm-verity (3.4), from Chromium OS verified boot : IMA appraisal and audit (3.7)
    2019 : fs-verity (5.4) for ext4 and f2fs
    2021 : fs-verity on Btrfs (5.15)
    2024 : IMA and EVM become real LSMs (6.9) : IPE merged (6.12)
    2026 : ML-DSA signatures for IMA and EVM (7.2) : XFS fs-verity series at v15 : composefs sealing, systemd keyring sealing
```

**2009: measure everything.** IBM Research's Integrity Measurement Architecture was the first piece in mainline, in 2.6.30 ([Zohar, LSS-EU 2018](https://events19.linuxfoundation.org/wp-content/uploads/2017/12/LSS2018-EU-LinuxIntegrityOverview_Mimi-Zohar.pdf)). It only *measured*: hash, log, extend a PCR. Enforcement had to wait because a local check needs somewhere trusted to store the expected value.

**2011–2012: EVM, then appraisal.** The Extended Verification Module, posted as a "re-release" from 2010 and reaching v7 in June 2011 ([v7 cover](https://lkml.iu.edu/hypermail/linux/kernel/1106.3/01939.html)), protects `security.ima` and other security xattrs with an HMAC or signature. With metadata protected, IMA could appraise: Linux 3.7 added IMA-appraisal and IMA-audit ([Zohar](https://events19.linuxfoundation.org/wp-content/uploads/2017/12/LSS2018-EU-LinuxIntegrityOverview_Mimi-Zohar.pdf)).

**2012: dm-verity from Chrome OS.** Chromebooks boot from a read-only root partition, so it made more sense to seal the whole block device than to sign files. The device-mapper pull for Linux 3.4 added "a new target, dm verity, for device content validation" (28 March 2012, [dm-devel](https://listman.redhat.com/archives/dm-devel/2012-March/016848.html)); its original on-disk format is still called the Chromium OS format ([docs](https://kernel.org/doc/html/v7.0/admin-guide/device-mapper/verity.html)). Android's verified boot later adopted it.

**2019: fs-verity for single files.** dm-verity can't help files that are installed and updated one at a time on a read-write file system, such as app packages. fs-verity, in ext4 and f2fs since 5.4 and Btrfs since 5.15, gives each file its own Merkle tree, stored past the end of the file ([fs-verity](https://docs.kernel.org/7.3/filesystems/fsverity.html)).

**2020–2024: IPE.** Microsoft's Deven Bowers posted the Integrity Policy Enforcement LSM in April 2020 for "fixed-function devices" such as a data-centre firewall; Fan Wu took over from v9 in 2023, and v12 (January 2024) was 20 patches and about 5,200 lines ([LWN](https://lwn.net/Articles/960265/)). The authors chose dm-verity over IMA+EVM because an offline attacker could strip IMA's xattrs, because block-level checking catches a disk that changes data after the first read, and because one signature covers a whole volume ([IPE design](https://www.kernel.org/doc/html/v7.4-rc2/security/ipe.html)). It merged in Linux 6.12 ([Phoronix](https://phoronix.com/news/Linux-6.12-IPE-LSM-Security)).

**2024: IMA and EVM become proper LSMs.** IMA and EVM were called by hard-coded hooks scattered through the VFS. Roberto Sassu's 25-patch series turned them into stackable modules on the [[Linux Security Modules and Landlock|LSM]] infrastructure, merged for 6.9 ([LWN](https://lwn.net/Articles/958348/), [LSM pull](https://lkml.iu.edu/2403.1/04406.html)).

## ***How It Works***
---
*IMA hooks file access and either records or checks a hash; dm-verity and fs-verity check every block as it enters the page cache; IPE sits on top and decides from those results. A TPM and a remote verifier close the loop.*

### IMA Measurement and PCR 10

IMA is driven by a **policy** of rules: an action, a hook (`func=`), and conditions such as mask or owner. A typical measurement policy:

```text
measure func=BPRM_CHECK mask=MAY_EXEC      # every exec'd program
measure func=MMAP_CHECK mask=MAY_EXEC      # every shared library mapped executable
measure func=MODULE_CHECK                  # kernel modules
measure func=FILE_CHECK mask=MAY_READ uid=0  # files root reads
```

When a rule matches, IMA hashes the file, and if that content hasn't been measured before it appends an entry to the **measurement list** and extends **PCR 10** ([IMA concepts](https://github.com/IBM/ima-doc/blob/main/ima-concepts.rst)). Each entry is built from a **template**; the default is `ima-ng`, whose fields are `d-ng` (`<algo>:<digest>`) and `n-ng` (the file name with no length limit). `ima-sig` adds the file's signature, and `ima-ngv2` prefixes the digest with its type, `ima` or `verity`, so fs-verity digests can be logged ([IMA templates](https://kernel.org/doc/html/v7.2/security/IMA-templates.html)). Choose one with `ima_template=`.

The extend works exactly like [[Boot Process#Measured Boot and the TPM|measured boot]]:

$$\text{PCR10}_i = H\big(\text{PCR10}_{i-1} \,\Vert\, \text{template\_hash}_i\big)$$

*In words: each new entry's hash is glued to the old PCR value and hashed again, so the final PCR summarises the entire list in order.* A verifier gets the list and a TPM quote of PCR 10, **replays** the list (recomputes the chain), and checks that it lands on the quoted value. If any entry was removed or edited, the replay won't match. Then it checks each file hash against an allowlist.

Two consequences follow. The list only grows and lives in kernel memory, which is a problem on small devices and long-running servers; Linux 7.2 added optional, staged deletion of records behind `CONFIG_IMA_STAGING`, with the warning that deleting them can break attestation unless a copy is kept ([integrity pull, 18 June 2026](https://go.mail-archive.com/linux-kernel@vger.kernel.org/msg2637713.html)). And a soft reboot with kexec doesn't reset PCRs, so the log has to be carried across kexec for replay to work ([IMA concepts](https://github.com/IBM/ima-doc/blob/main/ima-concepts.rst)).

### IMA Appraisal and EVM

Appraisal stores the expected value in the `security.ima` xattr, either a hash or a signature, and checks it before access ([IMA concepts](https://github.com/IBM/ima-doc/blob/main/ima-concepts.rst)):

```text
appraise func=BPRM_CHECK appraise_type=imasig   # executables must carry a valid signature
appraise func=MODULE_CHECK appraise_type=imasig
```

- **Hash mode** is for detecting corruption: in `fix` mode hashes are written on read; in `enforce` mode they are checked on read and rewritten when a writer closes the file.
- **Signature mode** ties files to a vendor key in the `.ima` keyring, typically signatures shipped in RPM packages. Kernel modules, kernel images and initramfs can carry **appended signatures** instead of xattrs.
- **The weak spot is the xattr.** If an attacker can change `security.ima`, or the SELinux label that decides whether a rule applies, appraisal means little. **EVM** guards that metadata: `security.evm` holds an HMAC (a TPM-sealed key, for offline protection) or a signature over the security xattrs, uid, gid, mode, inode and generation numbers. *Portable* signatures omit the inode and generation numbers so they can ship in packages. EVM does not cover the file *name*, so renames go unnoticed ([IMA concepts](https://github.com/IBM/ima-doc/blob/main/ima-concepts.rst)).

### dm-verity — A Sealed Block Device

dm-verity is a [[Block Layer and IO Schedulers|device-mapper]] target that sits between a file system and a read-only partition and checks every block as it is read ([dm-verity docs](https://kernel.org/doc/html/v7.0/admin-guide/device-mapper/verity.html)). Its table line:

```text
<version> <data_dev> <hash_dev> <data_block_size> <hash_block_size>
<num_data_blocks> <hash_start_block> <algorithm> <root_digest> <salt> [optional args]
```

- **The root digest is the trust anchor.** The docs say plainly that this value must be trusted, because nothing checks it after this point. It is passed on a signed kernel command line, or its PKCS#7 signature is put in a user key and named with `root_hash_sig_key_desc`; the kernel checks it against the builtin (or, with a config option, secondary) keyring when the device is created.
- **On a read** the data block is hashed and checked up the tree; any mismatch fails the I/O. Only the first read into the page cache pays the hash.
- **On corruption** the default is `EIO`. Options can instead log and continue, reboot, or panic. With **forward error correction** (`use_fec_from_device`), Reed–Solomon parity repairs a few bad blocks and the repaired data is checked again against the hash.
- **`check_at_most_once`** checks each data block only the first time, cheaper but only effective against offline tampering.
- **Layout.** Hash blocks sit after a header, level by level from the root. The kernel never reads the header; `veritysetup` from cryptsetup builds and checks it.

Because the device is read-only, updates replace the whole partition. That's why systems using dm-verity use [[Image-Based and Immutable OS Updates|A/B partitions or images]]: Chrome OS, Android, and Azure's container host, which mounts `/usr` from a 1 GB data partition with a 128 MB hash partition and a Microsoft-signed root hash ([Van Laere, Feb 2026](https://thomasvanlaere.com/posts/2026/02/azure-linux-os-guard-on-azure-kubernetes-service/)).

### fs-verity — A Sealed File

fs-verity does the same for one file on a read-write file system ([fs-verity](https://docs.kernel.org/7.3/filesystems/fsverity.html)):

```c
#include <linux/fsverity.h>
#include <sys/ioctl.h>
#include <fcntl.h>

int seal(const char *path)
{
    struct fsverity_enable_arg arg = {
        .version        = 1,
        .hash_algorithm = FS_VERITY_HASH_ALG_SHA256,
        .block_size     = 4096,
    };
    int fd = open(path, O_RDONLY);        /* must be read-only fd */
    return ioctl(fd, FS_IOC_ENABLE_VERITY, &arg);
}
```

*In plain words: the kernel reads the whole file once, builds its Merkle tree and stores it past the end of the file (from the first 64 KiB boundary after `i_size` on ext4 and f2fs; in separate btree items on Btrfs). From then on the file can't be opened for writing or truncated (`EPERM`), but it can still be renamed, deleted or chowned.*

- **The file digest** is not the bare root hash but a hash of a 256-byte **descriptor** holding the version, algorithm, block size, file size, root hash and salt, so two files with the same tree but different lengths can't collide. `FS_IOC_MEASURE_VERITY` returns it in constant time, however big the file: "essentially a way to hash a file in constant time".
- **Reads** are checked in `->read_folio()`/`->readahead()` before a folio is marked up to date. A bad block returns `EIO` from `read()` or `SIGBUS` from an `mmap` access.
- **Who checks the digest?** fs-verity only makes the digest trustworthy to compute. Something else decides whether it's the right one: trusted userspace, IMA appraisal (which accepts fs-verity digests), or IPE's `fsverity_digest`/`fsverity_signature` properties. A built-in PKCS#7 signature check exists (`.fs-verity` keyring, `fs.verity.require_signatures`), but the docs list its limits (one global key set, no Ed25519, no certificate expiry check) and recommend checking signatures in userspace instead.

### Tree Size and Depth as a Formula

For $N$ data blocks and a fan-out of $f = B / d$ hashes per block (block size $B$, digest size $d$):

$$\text{levels} = \lceil \log_f N \rceil, \qquad \text{hash blocks} \approx \frac{N}{f-1}$$

*In words: each level is $f$ times smaller than the one below, so the tree is shallow, and all its levels together add up to about $1/(f-1)$ of the data.* With $B = 4096$ and SHA-256 ($d = 32$), $f = 128$, so overhead is about 1/127, which is the figure the fs-verity docs give.

Worked example, a 1 GiB dm-verity image:

| Level | Blocks | Size |
|---|---|---|
| Data | 262,144 | 1 GiB |
| Leaf hashes ($262{,}144 \div 128$) | 2,048 | 8 MiB |
| Next ($2{,}048 \div 128$) | 16 | 64 KiB |
| Root block | 1 | 4 KiB |
| **Total hash** | **2,065** | **≈ 8.07 MiB (0.79%)** |

A cold random read therefore costs one data block plus at most three hash blocks. Sequential reads are nearly free: with 4 KiB blocks and SHA-256, about 127 of every 128 reads find their parent hash block already verified in cache ([fs-verity](https://docs.kernel.org/7.3/filesystems/fsverity.html)). Azure's 128 MB hash partition for 1 GB of data is far larger than needed, leaving room to grow.

### IPE — Policy on Immutable Properties

IPE doesn't verify anything itself. It asks the integrity providers what they found and applies a signed policy ([IPE admin guide](https://kernel.org/doc/html/v7.2/admin-guide/LSM/ipe.html)).

**Operations** are named by intent rather than syscall: `EXECUTE` (covering `execve`, `execveat`, `mmap` and `mprotect` with exec), `FIRMWARE`, `KMODULE`, `KEXEC_IMAGE`, `KEXEC_INITRAMFS`, `POLICY` (e.g. an IMA policy the kernel reads) and `X509_CERT`.

**Properties** are facts that can't change while the system runs:

| Property | True when |
|---|---|
| `boot_verified=TRUE` | The file came from the initramfs (only meaningful early in boot) |
| `dmverity_roothash=sha256:…` | The file is on the dm-verity volume with that root hash |
| `dmverity_signature=TRUE` | The file is on a dm-verity volume whose root hash signature checked out against the trusted keyrings |
| `fsverity_digest=sha256:…` | The file is an fs-verity file with that digest |
| `fsverity_signature=TRUE` | The file passed fs-verity's built-in signature check |

A policy for a sealed appliance:

```text
policy_name=Sealed_Host policy_version=0.0.1
DEFAULT action=ALLOW

DEFAULT op=EXECUTE action=DENY
op=EXECUTE boot_verified=TRUE action=ALLOW
op=EXECUTE dmverity_signature=TRUE action=ALLOW

DEFAULT op=KMODULE action=DENY
op=KMODULE dmverity_signature=TRUE action=ALLOW
```

*In plain words: anything not mentioned is allowed, but code may only run or be loaded as a module if it came from the initramfs or a signed dm-verity volume.* Rules are checked top to bottom and the first match wins; every operation needs an explicit default, so nobody has to guess.

**Life cycle.** The policy is plain text so the signer can read what they sign. It is signed as PKCS#7 by a key that chains to the trusted keyrings, written to `/sys/kernel/security/ipe/new_policy`, and enabled by writing `1` to `policies/<name>/active`; only one policy is active. `policy_version` blocks rollback to an older policy, but only until reboot, because the kernel keeps no state across boots. A boot policy can be compiled in with `SECURITY_IPE_BOOT_POLICY`. Permissive mode (`ipe.enforce=0`) logs without blocking ([IPE admin guide](https://kernel.org/doc/html/v7.2/admin-guide/LSM/ipe.html)).

**Audit.** Each decision can emit an `AUDIT_IPE_ACCESS` record (type 1420) naming the operation, hook, file and the rule that matched, as in this one from a test run on Azure: `rule="DEFAULT op=EXECUTE action=DENY"` ([Van Laere](https://thomasvanlaere.com/posts/2026/02/azure-linux-os-guard-on-azure-kubernetes-service/)). Policy loads (1422) and switches (1421) are logged too. See [[Linux Audit Subsystem]].

**Known gaps** ([IPE admin guide](https://kernel.org/doc/html/v7.2/admin-guide/LSM/ipe.html)): anonymous executable memory (JIT code, libffi trampolines) has no file, so every property is false; and scripts are only checked if the interpreter asks the kernel first with `execveat(..., AT_EXECVE_CHECK)`. A signed root filesystem doesn't stop `python -c` until Python does that.

### The Whole Chain on One Machine

```mermaid
flowchart TD
    FW["UEFI firmware"] -->|"Secure Boot: verify; measure into PCRs"| UKI["Signed UKI: kernel + initramfs + cmdline<br/>(builtin keyring, IPE boot policy)"]
    UKI -->|"initramfs measured (PCR 9)"| INIT["initramfs<br/>IPE: boot_verified=TRUE"]
    INIT -->|"veritysetup with signed root hash"| USR["/usr on dm-verity<br/>IPE: dmverity_signature=TRUE"]
    INIT -->|"composefs=#lt;digest#gt; from cmdline"| CFS["EROFS image + objects<br/>fs-verity on every file"]
    USR --> RUN["Running system"]
    CFS --> RUN
    RUN -->|"IMA measures exec, mmap, modules → PCR 10"| TPM[("TPM")]
    TPM -->|"quote + event logs"| V["Remote verifier (Keylime)"]
```

*In plain words: each stage checks the next before handing over. The kernel's command line carries either the root hash or a composefs digest; after that, dm-verity, fs-verity and IPE enforce locally, while IMA records what actually ran for someone outside to check.* This is how Azure's container host is put together: a signed UKI holding the IPE policy, `/usr` on signed dm-verity, the initrd measured into PCR 9, and container layers as EROFS images on dm-verity via containerd's snapshotter ([Van Laere](https://thomasvanlaere.com/posts/2026/02/azure-linux-os-guard-on-azure-kubernetes-service/)). The composefs branch is how bootc images are sealed ([Scrivano](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/)).

**composefs** deserves a sentence of its own: an EROFS image holds the whole directory tree and metadata, and each file entry points into a content-addressed object store with an overlayfs xattr giving its expected fs-verity digest. With `verity=require`, overlayfs refuses any object whose digest is wrong. Taking the fs-verity digest of the EROFS image itself then seals the whole tree, including permissions and xattrs, which neither plain fs-verity nor IMA covers, without dm-verity's fixed partitions, and with deduplication between images ([Scrivano, June 2026](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/)).

### Remote Attestation With Keylime

Keylime is the usual open-source verifier ([SUSE docs](https://documentation.suse.com/sles/16.1/html/SLES-keylime/index.html)):

```mermaid
sequenceDiagram
    participant A as Agent (on host)
    participant R as Registrar
    participant V as Verifier
    A->>R: Register attestation key + EK cert
    R->>A: Credential challenge (proves AK is in this TPM)
    loop every few seconds
        V->>A: Nonce
        A->>V: TPM quote (PCRs incl. 10) + UEFI event log + IMA list
        V->>V: Replay logs, compare with quote, check allowlist
    end
    V-->>V: Unknown hash → revocation event
```

The agent never decides anything; it only forwards signed evidence. In a 2025 study on Kubernetes nodes, the Keylime agent averaged under 0.1% CPU, with brief spikes of 1–2% at each quote, and per-pod allowlists let the verifier flag just the pod whose files changed ([arXiv 2510.03219](https://arxiv.org/html/2510.03219v1)).

## ***Where It Is Now***
---
*As of December 2026 the mechanisms are mature; the action is in post-quantum signatures, extending fs-verity to more file systems, sealing whole OS images, and making it easy for distributions to lock the keys down.*

| When | What changed |
|---|---|
| Feb 2026 | Azure Linux with OS Guard (IPE + signed dm-verity `/usr` + EROFS/dm-verity container layers) in preview on AKS; IPE ran in audit mode during the preview ([Van Laere](https://thomasvanlaere.com/posts/2026/02/azure-linux-os-guard-on-azure-kubernetes-service/)) |
| May 2026 | "Signed BPF + IPE policies" series exposes BPF program signature results to LSMs so IPE can gate BPF loading (see [[eBPF]]) |
| June 2026 | OS Guard graduates into Azure Container Linux, GA on AKS at Microsoft Build; the OS Guard preview SKU stops getting images and patches from 10 December 2026 ([Van Laere](https://thomasvanlaere.com/posts/2026/02/azure-linux-os-guard-on-azure-kubernetes-service/)) |
| June 2026 | Linux 7.2 integrity pull (Mimi Zohar, 18 June): IMA and EVM verify post-quantum **ML-DSA** signatures (sigv3 only), and IMA measurement records can be exported and deleted from kernel memory in stages ([pull](https://go.mail-archive.com/linux-kernel@vger.kernel.org/msg2637713.html), [Phoronix](https://phoronix.com/news/Linux-7.2-Integrity)) |
| June 2026 | composefs sealing write-up: bootc is the main user; the seal goes into the UKI's command line as `composefs=<digest>` ([Scrivano](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/)) |
| Aug 2026 | **fs-verity for XFS** v15 (Andrey Albershteyn), Merkle tree past EOF at a 64 KiB boundary like ext4; it also moves shared page-cache code into fs-verity. Not yet merged at that posting ([LWN](https://lwn.net/Articles/1088932/)) |
| Nov 2026 | systemd 263-rc1: `systemd-keyring-setup` loads certificates into the dm-verity, fs-verity and BPF keyrings and seals them; `systemd-report` reports TPM PCRs ([Linux Journal](https://www.linuxjournal.com/content/systemd-enters-rust-era-version-263-rc1-and-new-linux-security-tools)) |
| 2026 | Keylime documented as a supported attestation service in SUSE Linux Enterprise 16.1 ([SUSE](https://documentation.suse.com/sles/16.1/html/SLES-keylime/index.html)) |

**Who uses what, in short:** phones and Chromebooks use dm-verity for the OS and fs-verity for apps; immutable server and container hosts (Azure, bootc-based Fedora and RHEL images) use dm-verity or composefs, increasingly with IPE; regulated fleets and telcos use IMA with Keylime for attestation; general-purpose desktops mostly use none of it at runtime, because most of what users run isn't signed, which is why IPE's authors called it "a long way off" for general computing ([LWN](https://lwn.net/Articles/960265/)).

## ***Trade-offs & Open Problems***
---
*Every design here trades flexibility for assurance: the more of the system you seal, the harder it is to update, debug, or run anything new.*

| | IMA appraisal + EVM | dm-verity | fs-verity | IPE |
|---|---|---|---|---|
| Unit | File | Block device | File | Policy over the others |
| When checked | Whole file, at open/exec | Each block, on read | Each block, on read | At each operation |
| Catches hostile disk after first check | No | Yes | Yes | Inherits from provider |
| Survives offline xattr stripping | Only with EVM | Yes | Yes (tree is in file data) | Yes |
| Updates | Per file, needs re-signing | Whole image (A/B) | Per file, but file becomes read-only | Signed policy reload |
| Remote proof | Yes (PCR 10 list) | Root hash measured once | Digest can be logged by IMA | Audit only |

- **Mutable state.** None of these protect `/etc` or `/var` contents meant to change. Config, data and scripts there need other controls; IPE can block exec from them but not stop a service reading a malicious config.
- **Interpreters and JITs.** Until interpreters call `AT_EXECVE_CHECK`, sealed storage doesn't stop scripts, and no file-based scheme covers JIT code.
- **IMA's whole-file hash.** Appraising a large file hashes all of it before first use, and only once, so a malicious disk can swap data afterward. IMA can use fs-verity digests to fix both, but that requires fs-verity on the file system.
- **The ever-growing list.** IMA's measurement list grows with every new file hash; deletion now exists but needs the verifier to keep the old records.
- **Rollback.** IPE's version floor resets at reboot; dm-verity happily mounts an *older*, correctly signed image with known bugs unless something outside ([[Image-Based and Immutable OS Updates|A/B slot metadata]], TPM counters) prevents it.
- **Key management is the real attack surface.** Each subsystem trusts a keyring; if root can add a key, everything above falls. Sealing keyrings (systemd 263) and post-quantum signatures (7.2) are the 2026 responses.
- **Policy complexity.** IMA's policy language is powerful and easy to get subtly wrong; IPE kept its language deliberately small and readable for that reason.

## ***Resources***
---
*Start with the IPE design doc for why it exists, the fs-verity doc for the clearest explanation of Merkle-tree integrity, and the IBM IMA guide for measurement and appraisal in practice.*

**Kernel documentation**
- [IPE design](https://www.kernel.org/doc/html/v7.4-rc2/security/ipe.html) and [IPE admin guide](https://kernel.org/doc/html/v7.2/admin-guide/LSM/ipe.html): motivation, properties, operations, policy format, deployment, audit.
- [fs-verity](https://docs.kernel.org/7.3/filesystems/fsverity.html): Merkle tree format, ioctls, file system support, comparison with dm-verity and IMA.
- [dm-verity](https://kernel.org/doc/html/v7.0/admin-guide/device-mapper/verity.html): table format, error handling, FEC, root hash signatures.
- [IMA templates](https://kernel.org/doc/html/v7.2/security/IMA-templates.html): measurement list entry formats.

**Guides and talks**
- [IBM IMA documentation, concepts](https://github.com/IBM/ima-doc/blob/main/ima-concepts.rst): measurement, appraisal, audit and EVM in practice.
- [Linux Integrity Overview](https://events19.linuxfoundation.org/wp-content/uploads/2017/12/LSS2018-EU-LinuxIntegrityOverview_Mimi-Zohar.pdf): Mimi Zohar (IMA maintainer), LSS-EU 2018.
- [Securing SLES with Keylime](https://documentation.suse.com/sles/16.1/html/SLES-keylime/index.html): SUSE.

**History and mailing lists**
- [Device-mapper updates for 3.4](https://listman.redhat.com/archives/dm-devel/2012-March/016848.html): dm-verity's merge, 2012.
- [EVM v7](https://lkml.iu.edu/hypermail/linux/kernel/1106.3/01939.html), 2011.
- [IPE v12 cover letter](https://lwn.net/Articles/960265/), 2024, and [Linux 6.12 IPE](https://phoronix.com/news/Linux-6.12-IPE-LSM-Security).
- [Move IMA and EVM to the LSM infrastructure](https://lwn.net/Articles/958348/) and the [6.9 LSM pull](https://lkml.iu.edu/2403.1/04406.html), 2024.

**Where it is now**
- [Integrity pull for 7.2](https://go.mail-archive.com/linux-kernel@vger.kernel.org/msg2637713.html) and [Phoronix on 7.2](https://phoronix.com/news/Linux-7.2-Integrity), June 2026.
- [fs-verity support for XFS, v15](https://lwn.net/Articles/1088932/), August 2026.
- [Azure Linux with OS Guard on AKS](https://thomasvanlaere.com/posts/2026/02/azure-linux-os-guard-on-azure-kubernetes-service/): a hands-on look at IPE and dm-verity in production, Thomas Van Laere, 2026.
- [Image sealing with composefs](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/): Giuseppe Scrivano, 2026.
- [systemd 263-rc1](https://www.linuxjournal.com/content/systemd-enters-rust-era-version-263-rc1-and-new-linux-security-tools): Linux Journal, November 2026.
- [TPM-based continuous attestation for 5G functions on Kubernetes](https://arxiv.org/html/2510.03219v1): Keylime overhead measurements, 2025.

## ***Related Notes***
---
*These notes cover the boot chain this one continues, the module framework IPE and IMA plug into, and the storage layers the verity targets sit in.*

- [[Boot Process]] — Secure Boot, UKIs and TPM measured boot, the chain this note extends into the running system.
- [[Linux Security Modules and Landlock]] — The hook framework IMA, EVM and IPE are modules of.
- [[Kernel Security Hardening]] — Lockdown and module signing, which pair with IPE's `KMODULE` and `KEXEC_IMAGE` rules.
- [[Live Patching, kexec and Crash Dumps]] — kexec images and livepatch modules, which those rules govern.
- [[Confidential Computing]] — Attestation of whole VMs, where measured boot and IMA feed the evidence.
- [[Linux Audit Subsystem]] — Where IPE decisions and IMA audit records go.
- [[eBPF]] — Signed BPF programs and IPE policies for them.
- [[File Systems]] — The VFS hooks and xattrs IMA and EVM rely on.
- [[Block Layer and IO Schedulers]] — device-mapper, where dm-verity lives.
- [[Page Cache and Memory Reclaim]] — Verification happens as folios enter the page cache.
- [[Copy-on-Write File Systems]] — Btrfs's fs-verity support and checksum trees.
- [[Flash and Log-Structured File Systems]] — f2fs, the Android file system that carries fs-verity APKs.
- [[Containers, Namespaces and cgroups]] — Container layers sealed with EROFS and dm-verity or composefs.
- [[Executable Loading and Dynamic Linking]] — The exec and mmap paths that `BPRM_CHECK`, `MMAP_CHECK` and IPE's `EXECUTE` cover.
- [[End-to-End Data Integrity]] — Checksums against corruption in distributed storage, the non-adversarial cousin of this note.
- [[Image-Based and Immutable OS Updates]] — A/B, OSTree, composefs and bootc: the update schemes that produce the sealed images this note verifies.
- [[Disk and File Encryption]] — Confidentiality for the same storage these tools protect from tampering.
