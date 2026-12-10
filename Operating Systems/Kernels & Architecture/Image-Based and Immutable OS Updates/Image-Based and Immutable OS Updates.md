---
tags:
  - operating-systems
  - kernels-and-architecture
  - updates
  - immutable-os
  - a-b-updates
  - ostree
  - bootc
  - composefs
  - systemd-sysext
  - rollback
status: complete
sources:
  - https://www.chromium.org/chromium-os/chromiumos-design-docs/filesystem-autoupdate
  - https://android.googlesource.com/platform/system/update_engine/+/refs/heads/android17-release/README.md
  - https://source.android.com/docs/core/ota/ab?hl=en
  - https://source.android.com/docs/core/ota/virtual_ab
  - https://source.android.com/docs/security/features/verifiedboot/verified-boot
  - https://www.flatcar.org/docs/latest/devguide/sdk-disk-partitions/
  - https://ostreedev.github.io/ostree/introduction
  - https://wiki.gnome.org/Projects/OSTree/OldPage
  - https://mail.gnome.org/archives/ostree-list/2012-May/msg00021.html
  - https://www.fedoraproject.org/wiki/Changes/RpmOstree
  - https://www.fedoraproject.org/wiki/Changes/ComposefsAtomicCoreOSIoT
  - https://scrivano.org/posts/2026-06-05-sealing-with-composefs/
  - https://bootc.dev/bootc/bootc-composefs.7.html
  - https://www.redhat.com/en/blog/image-mode-for-red-hat-enterprise-linux-generally-available
  - https://man7.org/linux/man-pages/man8/systemd-sysext.8.html
  - https://man7.org/linux/man-pages/man8/systemd-sysupdate.8.html
  - https://systemd.io/AUTOMATIC_BOOT_ASSESSMENT
  - https://www.osnews.com/story/139696/gnome-os-is-switching-from-ostree-to-systemd-sysupdate/
  - https://planet.kde.org/nate-graham-2026-04-01-this-month-in-kde-linux-march-2026/
  - https://fedoramagazine.org/whats-new-fedora-atomic-desktops-in-fedora-linux-44
  - https://fosdem.org/2025/events/attachments/fosdem-2025-6299-exploring-open-source-dual-a-b-update-solutions-for-embedded-linux/slides/236750/leon-anav_nHAgFc8.pdf
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Package Updates vs Image Updates|Package Updates vs Image Updates]]
    - [[#Split the System Into Three Kinds of State|Split the System Into Three Kinds of State]]
    - [[#Deciding a Boot Was Good|Deciding a Boot Was Good]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A/B Partitions|A/B Partitions]]
    - [[#Virtual A/B — Snapshots Instead of a Second Slot|Virtual A/B — Snapshots Instead of a Second Slot]]
    - [[#OSTree — Git for the OS|OSTree — Git for the OS]]
    - [[#composefs — A Sealed Tree Without a Partition|composefs — A Sealed Tree Without a Partition]]
    - [[#bootc — The OS as a Container Image|bootc — The OS as a Container Image]]
    - [[#systemd-sysupdate, sysext and confext|systemd-sysupdate, sysext and confext]]
    - [[#Boot Counting and Automatic Rollback|Boot Counting and Automatic Rollback]]
    - [[#Rollback Protection — Refusing Old Images|Rollback Protection — Refusing Old Images]]
    - [[#Disk Cost as a Formula|Disk Cost as a Formula]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An image-based OS stops editing the running system file by file. It builds the whole OS as one versioned, read-only unit, installs the next version beside the current one, switches at reboot, and keeps the old one so a bad update can be undone.*

- **One switch instead of a thousand edits.** A package manager changes live files in place, so a crash or power cut mid-update can leave a half-old, half-new system. Image updates write the new OS somewhere unused and flip one pointer (a GPT attribute, a boot entry, a slot flag) at reboot. Either the old or the new OS boots, never a mix.
- **Four ways to store "the other copy":** a second partition (**A/B**, Chrome OS, Android, Flatcar), a copy-on-write **snapshot** (Android **Virtual A/B**), a deduplicated **file tree** (**OSTree**, rpm-ostree), or a **content-addressed image** mounted with integrity checks (**composefs**, used by **bootc**). systemd's **sysupdate** does A/B for partitions or files, and **sysext/confext** add signed overlays on top of a read-only `/usr` or `/etc`.
- **Rollback has two meanings.** *Automatic rollback* boots the previous version when the new one fails (boot counting). *Rollback protection* does the opposite: it refuses to boot an older, correctly signed version with known bugs.
- **Where it is now (Dec 2026):** RHEL ships "image mode" (bootc) since May 2025; bootc's composefs backend is stable and can **seal** the whole OS under one digest inside a Secure Boot–signed UKI; Fedora 44 Atomic Desktops offered sealed test images in April 2026; GNOME OS and KDE Linux update with systemd-sysupdate.

## ***The Problem***
---
*Updating a running general-purpose OS in place is one of the most failure-prone things it does. Image-based updates trade some flexibility for updates that are atomic, reproducible and reversible.*

- **Non-atomic updates.** A package transaction replaces hundreds of files one at a time while services keep running. If power fails halfway, `libc.so` may be new while the programs linked to it are old.
- **Drift.** Two machines that ran "the same" updates in different orders, with different local edits, end up different. Fleets of thousands of hosts want every node to run byte-for-byte the same tested image.
- **No undo.** Package managers can downgrade a package, but rarely the whole system to exactly yesterday's state, kernel included.
- **Bricking remote devices.** A phone, a car, a router or a cloud VM with no console can't be fixed by hand. The update must either work or fall back by itself.
- **Integrity needs immutability.** Sealing the OS with [[Integrity Measurement and IPE|dm-verity, fs-verity or composefs]] only works if the OS is a fixed artifact with a known hash. A writable `/usr` has no hash to check.

## ***Foundations***
---
*Three ideas carry this note: update a whole tree instead of single files, separate the OS from configuration and data, and let the boot loader judge whether a new version is healthy.*

### Package Updates vs Image Updates

| | Package manager (dnf, apt) | Image-based |
|---|---|---|
| Unit of change | One package's files | The whole OS tree or partition |
| Where it writes | The live, running system | An unused slot, snapshot or deployment |
| Atomic? | No; per-file renames | Yes; one pointer flip at reboot |
| Undo | Per package, often lossy | Boot the previous version |
| Same bytes on every machine? | Not guaranteed | Yes, by construction |
| Local customisation | Edit anything | Only in allowed places (`/etc`, `/var`, extensions, layering) |
| Cost | Small downloads | Reboot needed; extra disk for the second copy |

OSTree's own docs describe the middle ground: it is "not a package system" and handles "*complete* (bootable) filesystem trees", but can sit underneath one that assembles trees ([OSTree overview](https://ostreedev.github.io/ostree/introduction)).

### Split the System Into Three Kinds of State

Every image-based design makes the same cut:

| Kind | Where | Changed by | On update |
|---|---|---|---|
| **OS content** | `/usr` (and often `/`) | The image builder only | Replaced as a whole |
| **Configuration** | `/etc` | Admin, with vendor defaults | Merged (OSTree's 3-way merge) or overlaid (confext) |
| **State and data** | `/var`, `/home`, a stateful partition | Programs and users | Kept untouched |

Chrome OS put it most strictly: "Not even the autoupdater will edit the currently-booted root file system" ([Chromium OS autoupdate](https://www.chromium.org/chromium-os/chromiumos-design-docs/filesystem-autoupdate)). OSTree gives each deployment its own copy of `/etc` and applies the admin's changes by "a basic 3-way diff", while "there is exactly one `/var` writable directory shared between each deployment" ([OSTree overview](https://ostreedev.github.io/ostree/introduction)).

### Deciding a Boot Was Good

An updater can't know an image works until it has booted on *this* hardware. So the decision is split between the boot loader and user space:

1. The updater marks the new version **active** but **not yet successful**, with a small budget of tries.
2. The boot loader boots it and spends one try.
3. User space checks itself (services up, the updater runs) and marks the version **successful**.
4. If the tries run out first, the boot loader goes back to the old version.

This is the same idea as a canary in [[Safe Configuration Rollout]] or a readiness probe in [[Health Checking and Capacity Floors]], applied to one machine's OS.

## ***How We Got Here***
---
*Image updates grew up on devices nobody could fix by hand: Chromebooks and phones, then container hosts, then servers and desktops that wanted the same guarantees.*

```mermaid
timeline
    title Image-based OS updates
    2009-2010 : Chromium OS design - two root partitions, read-only rootfs, update_engine
    2012 : OSTree early releases (2012.x) from GNOME continuous integration work
    2013 : CoreOS ships USR-A and USR-B with dm-verity (later Flatcar)
    2015 : rpm-ostree targeted at Fedora 22 - server-side composes, client atomic upgrades
    2016-2017 : Android A/B seamless updates, streaming A/B in 7.1 and 8.0
    2020 : Android 11 Virtual A/B - snapshots instead of full B slots
    2021-2022 : systemd-sysext (v248) and systemd-sysupdate (v251)
    2023 : overlayfs data-only layers (6.5) and verity=require (6.6) make composefs possible
    2024 : Fedora 41 composefs on by default for CoreOS and IoT : GNOME OS moves to sysupdate
    2025 : RHEL image mode (bootc) generally available, May
    2026 : bootc composefs backend stable, sealed UKIs : Fedora 44 sealed Atomic Desktop test images
```

**Chrome OS: two root partitions.** Chromebooks were designed so updates are usually deltas, "downloaded over HTTPS to the backup root partition", written directly with no temporary space, and activated by one reboot. The boot loader picks the partition with a `remaining_attempts` value above zero (set to 6 after an update), stored in spare GPT bits ([Chromium OS autoupdate](https://www.chromium.org/chromium-os/chromiumos-design-docs/filesystem-autoupdate)). The daemon that does this, `update_engine`, still lives in Android's source tree with a README titled "Chrome OS Update Process" ([update_engine](https://android.googlesource.com/platform/system/update_engine/+/refs/heads/android17-release/README.md)).

**CoreOS: the same trick for servers.** CoreOS Container Linux, continued today as Flatcar, carried the design to cloud hosts: partitions USR-A and USR-B hold the OS, ROOT holds state, GPT `priority`, `tries` and `successful` attributes choose the slot, and `/usr` is checked with [[Integrity Measurement and IPE|dm-verity]] whose hash GRUB passes on the kernel command line ([Flatcar disk layout](https://www.flatcar.org/docs/latest/devguide/sdk-disk-partitions/)).

**OSTree: files, not partitions.** Colin Walters' OSTree came out of the GNOME Continuous project as "git for operating system binaries", with releases numbered by date from 2012 ([GNOME wiki](https://wiki.gnome.org/Projects/OSTree/OldPage), [ostree 2012.7](https://mail.gnome.org/archives/ostree-list/2012-May/msg00021.html)). It avoids fixed partition sizes by storing versions as hardlinked trees. **rpm-ostree** (Fedora 22, 2015) bound it to RPM: trees are composed on a server, clients upgrade atomically, and "the system by default preserves the previously booted deployment" ([Fedora change](https://www.fedoraproject.org/wiki/Changes/RpmOstree)). Fedora CoreOS, Silverblue and the other Atomic Desktops, Endless OS and RHEL for Edge were built on it.

**Android: A/B, then Virtual A/B.** Android adopted A/B slots with `update_engine` streaming blocks into the unused slot; streaming A/B was patched into 7.1 and added in 8.0 ([A/B updates](https://source.android.com/docs/core/ota/ab?hl=en)). Doubling partitions cost too much flash, so Android 11 introduced **Virtual A/B**, compressed in Android 12 and given XOR compression in 13 ([Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab)).

**Containers as the build format.** By the 2020s, teams already built, signed, scanned and shipped software as OCI container images. **bootc** reuses that pipeline for the OS: a `Containerfile` defines the host, a registry distributes it, and bootc installs and updates it. Red Hat made this "image mode" generally available for RHEL 9.6 and 10 in May 2025 ([Red Hat](https://www.redhat.com/en/blog/image-mode-for-red-hat-enterprise-linux-generally-available)).

**composefs: integrity without partitions.** dm-verity needs a fixed block device; OSTree's hardlink trees had no integrity at all. composefs combines EROFS, overlayfs and fs-verity so a whole tree can be checked from one digest. It needed overlayfs data-only lower layers (Linux 6.5) and `verity=require` (6.6) ([Scrivano](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/)). Fedora 41 turned it on by default for CoreOS and IoT, at first only to make `/` "a truly read only filesystem", as "the first step toward a full *at runtime* verification" ([Fedora change](https://www.fedoraproject.org/wiki/Changes/ComposefsAtomicCoreOSIoT)).

**systemd's toolkit.** systemd added building blocks instead of a single system: `systemd-sysext` (commands since v248), `systemd-sysupdate` (v251), confext for `/etc`, and boot counting in systemd-boot ([sysext](https://man7.org/linux/man-pages/man8/systemd-sysext.8.html), [sysupdate](https://man7.org/linux/man-pages/man8/systemd-sysupdate.8.html), [boot assessment](https://systemd.io/AUTOMATIC_BOOT_ASSESSMENT)). GNOME OS moved its boot and root file system off OSTree in 2023 and announced the full switch to sysupdate in 2024, to "provide a trust chain from the bootloader, all the way up" ([OSnews](https://www.osnews.com/story/139696/gnome-os-is-switching-from-ostree-to-systemd-sysupdate/)).

## ***How It Works***
---
*Each scheme answers the same three questions differently: where the next version is written, how the boot loader is told to try it, and what happens to `/etc` and `/var`.*

### A/B Partitions

```mermaid
stateDiagram-v2
    [*] --> RunningA: boot slot A (active, successful)
    RunningA --> WritingB: update_engine streams new image into slot B
    WritingB --> PendingB: mark B active, not successful, tries = N
    PendingB --> TryB: reboot, boot loader spends one try
    TryB --> RunningB: user space checks pass, mark B successful
    TryB --> PendingB: crash or hang, tries left above 0
    TryB --> RunningA: tries reach 0, fall back to A
    RunningB --> [*]
```

*In plain words: the new OS is written to the slot that isn't running, the boot loader is told to try it a few times, and only user space can promote it to "good". If it never gets there, the old slot boots again.*

Android names the per-slot metadata exactly: a slot is **bootable** if it holds a correct system, **successful** once user space confirms it can "boot, run, and update itself", and **active** if the boot loader should boot it next. `update_engine` calls the boot control HAL (`setActiveBootSlot()`, `markBootSuccessful()`, `setSlotAsUnbootable()`), and after reboot `update_verifier` checks the new slot with dm-verity before marking it successful ([A/B updates](https://source.android.com/docs/core/ota/ab?hl=en)). Benefits Android lists: updates install while the device is in use, the reboot is no slower than normal, and "if an OTA update is applied but fails to boot, the device will reboot back into the old partition and remains usable".

Flatcar does the same with GPT attributes on USR-A and USR-B; its EC2 example shows `priority=1 tries=0 successful=1` on the running slot ([Flatcar](https://www.flatcar.org/docs/latest/devguide/sdk-disk-partitions/)). Embedded Linux uses frameworks that manage the same slots: **RAUC**, **SWUpdate** and **Mender**, compared at FOSDEM 2025 ([slides](https://fosdem.org/2025/events/attachments/fosdem-2025-6299-exploring-open-source-dual-a-b-update-solutions-for-embedded-linux/slides/236750/leon-anav_nHAgFc8.pdf)).

### Virtual A/B — Snapshots Instead of a Second Slot

Classic A/B "roughly doubles" the space for the OS. Virtual A/B keeps one copy of each dynamic partition and writes the update into a **copy-on-write snapshot**; after a successful boot the snapshot is **merged** into the base, and the merge resumes if interrupted. Snapshot operations are copy, replace, zero and XOR; since Android 13 the merge runs in user space in `snapuserd`, reached through `dm-user` ([Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab)).

Android's own Pixel example of total storage to apply one OTA:

| Scheme | Total needed | Extra on `/data` during the OTA |
|---|---|---|
| Non-A/B (recovery mode) | 5.9 GB | 1.4 GB |
| A/B | 9 GB (super partition) | 0 |
| Virtual A/B | 8.3 GB | 3.8 GB |
| Virtual A/B, compressed | 6.6 GB | 2.1 GB |

Compression cuts snapshots by about 45% (full OTA) to 55% (incremental), and XOR compression a further 25–40% on Pixels ([Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab)). The price: until the merge finishes, reads go through the snapshot layer, and the device can't take another update.

### OSTree — Git for the OS

```mermaid
flowchart LR
    subgraph REPO["/ostree/repo (content-addressed objects)"]
        O1["object sha256:ab.. (bash)"]
        O2["object sha256:cd.. (libc, old)"]
        O3["object sha256:ef.. (libc, new)"]
    end
    subgraph D1["deployment 1 (booted)"]
        U1["/usr/bin/bash"]
        L1["/usr/lib/libc.so"]
    end
    subgraph D2["deployment 2 (staged)"]
        U2["/usr/bin/bash"]
        L2["/usr/lib/libc.so"]
    end
    U1 -. hardlink .-> O1
    U2 -. hardlink .-> O1
    L1 -. hardlink .-> O2
    L2 -. hardlink .-> O3
    VAR[("/var shared by all deployments")]
```

*In plain words: every file version is stored once, named by its hash. Each bootable tree is a set of hardlinks into that store, so a second version costs only the files that changed.*

- A client keeps a repository at `/ostree/repo` and deployments at `/ostree/deploy/$STATEROOT/$CHECKSUM`; an upgrade costs disk space "roughly proportional to the new files" ([OSTree overview](https://ostreedev.github.io/ostree/introduction)).
- `/usr` is mounted read-only. Each deployment gets its own `/etc`, built by a 3-way merge of old defaults, new defaults and local edits. `/var` is shared and left to the OS.
- The switch is a new [[Boot Process|boot loader entry]] (BLS) pointing at the new deployment's kernel and `ostree=` path; the previous deployment stays as the rollback entry.
- **rpm-ostree** adds client-side package **layering** on top, which gives back some package-manager flexibility at the cost of building a new tree locally.

### composefs — A Sealed Tree Without a Partition

composefs keeps OSTree's deduplicated, file-level storage but adds integrity for the whole tree ([Scrivano](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/)):

1. **Objects.** File contents live in `objects/`, each named by its [[Integrity Measurement and IPE|fs-verity]] digest with fs-verity enabled.
2. **Metadata image.** A small **EROFS** image holds the directory tree, inodes, permissions and xattrs. Each regular file is an overlayfs *metacopy* entry whose `trusted.overlay.redirect` points at its object and whose `trusted.overlay.metacopy` holds the object's expected fs-verity digest.
3. **Mount.** overlayfs stacks the EROFS image over the objects directory as a *data-only* lower layer, read-only, with `verity=require`: every file must carry a digest, and a mismatch returns `EIO`.
4. **Seal.** The fs-verity digest of the EROFS image itself covers everything above. Put it on the kernel command line as `composefs=<digest>` inside a signed UKI and the chain runs firmware → UKI → digest → metadata → every file → every page read.

Compared with dm-verity, the same objects can be shared between versions and between container images, and no partition size has to be fixed in advance.

### bootc — The OS as a Container Image

```mermaid
flowchart LR
    CF["Containerfile<br/>FROM a bootc base image"] --> BUILD["podman build"]
    BUILD --> REG[("OCI registry")]
    REG -->|"bootc install / bootc-image-builder"| DISK["New machine or disk image"]
    REG -->|"bootc upgrade (pull, stage)"| HOST["Running host"]
    HOST -->|"reboot into staged deployment"| HOST
    HOST -->|"bootc rollback"| HOST
```

*In plain words: the host OS is built and shipped exactly like an application container, then installed as a bootable deployment rather than run inside a container.*

- Red Hat: image mode builds RHEL "as a container image", alongside the classic "package mode"; base images come from Red Hat's registry, are customised with a Containerfile and turned into disk images with bootc-image-builder ([Red Hat](https://www.redhat.com/en/blog/image-mode-for-red-hat-enterprise-linux-generally-available)).
- bootc has two storage backends. **ostree** is the default. **composefs** "uses composefs-rs instead of ostree", is now stable, and is required for **sealed** images, where "the expected root digest is embedded in a UKI signed for Secure Boot" ([bootc-composefs(7)](https://bootc.dev/bootc/bootc-composefs.7.html)).
- Sealed UKIs need systemd-boot; GRUB (via bootupd) supports the composefs backend only with classic BLS entries. bootc's docs recommend including **PCR 12** in any TPM policy protecting a sealed system's secrets, because `systemd-stub` measures appended command-line text there ([bootc-composefs(7)](https://bootc.dev/bootc/bootc-composefs.7.html)). That ties this note to [[Disk and File Encryption|TPM-sealed disk keys]].
- The seal also lands in the image metadata as the OCI config label `containers.composefs.fsverity=<digest>` ([Scrivano](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/)).

### systemd-sysupdate, sysext and confext

**sysupdate** is a generic A/B (or A/B/C…) installer. Each resource has a *transfer* file in `sysupdate.d/` naming a source (a URL with `SHA256SUMS`) and a target (a partition, a file, a directory or a btrfs subvolume). It downloads and verifies the new version beside the old one, keeps at most `InstancesMax=` versions, and doesn't create partitions itself (that is `systemd-repart`'s job). Groups of transfers form **components** (v251); optional **features** can be enabled or disabled (v257) ([systemd-sysupdate(8)](https://man7.org/linux/man-pages/man8/systemd-sysupdate.8.html)). KDE Linux's description of one update shows the moving parts: download the OS image, download a UKI that points at it, reboot, then apply the new image's changes to the still-writable `/etc` ([KDE](https://planet.kde.org/nate-graham-2026-04-01-this-month-in-kde-linux-march-2026/)).

**sysext and confext** solve "I need one extra tool on a read-only OS" without breaking the image:

| | systemd-sysext | systemd-confext |
|---|---|---|
| Extends | `/usr` and `/opt` | `/etc` |
| Mechanism | overlayfs over the host directory | overlayfs, mounted `nosuid` (and `noexec` by default) |
| Release file | `/usr/lib/extension-release.d/extension-release.NAME` | `/etc/extension-release.d/` |
| Must match host | `ID=` and `SYSEXT_LEVEL=` or `VERSION_ID=` | `ID=`, `VERSION_ID=` or `CONFEXT_LEVEL` |
| Formats | Directory, btrfs subvolume, GPT disk image (DDI), or a bare erofs/squashfs/ext4 image; may carry dm-verity and signatures | Same |

By default the merged tree is read-only; since v256 `Mutable=` can route writes to `/var/lib/extensions.mutable/` or make them ephemeral ([systemd-sysext(8)](https://man7.org/linux/man-pages/man8/systemd-sysext.8.html)). Because an extension is just another verity-signed image, the trust chain from the base image extends to it.

### Boot Counting and Automatic Rollback

systemd-boot keeps the try budget in the **file name** of the boot entry, so it needs no extra NVRAM ([boot assessment](https://systemd.io/AUTOMATIC_BOOT_ASSESSMENT)):

| File name | Meaning |
|---|---|
| `fedora-44.2.conf` | Known good, no counting |
| `fedora-44.3+3.conf` | New: 3 tries left |
| `fedora-44.3+2-1.conf` | One try used (renamed by systemd-boot) |
| `fedora-44.3.conf` | `boot-complete.target` reached, `systemd-bless-boot` stripped the counter |
| `fedora-44.3+0-3.conf` | Bad: sorted after all good entries, so the older one boots |

What counts as "good" is whatever units are ordered before `boot-complete.target`; `systemd-boot-check-no-failures.service` is the stock check that no service failed. Chrome OS, Android and Flatcar keep the same counter in GPT attributes or slot metadata instead.

### Rollback Protection — Refusing Old Images

Automatic rollback protects availability. It also creates a hole: an attacker with a temporary kernel exploit can install an *older, validly signed* image with a known bug and boot it to persist. Android's answer is to record "the most recent version" in **tamper-evident storage** (an RPMB partition or a secure element), per partition, and refuse to boot anything older ([verified boot](https://source.android.com/docs/security/features/verifiedboot/verified-boot)). The stored floor can only safely move forward *after* the new slot is marked successful; raised earlier, the old slot would no longer boot and the device would lose its fallback.

Desktop and server Linux has weaker versions of this: UEFI `dbx` and SBAT revoke known-bad boot loaders ([[Boot Process]]), IPE keeps a policy version floor that resets at reboot, and nothing stops dm-verity mounting an older correctly signed image ([[Integrity Measurement and IPE]]). Sealing a disk key to TPM PCRs that include the OS version ([[Disk and File Encryption]]) is the usual way to make an old image boot but unable to read user data.

### Disk Cost as a Formula

Let $S$ be the OS size and $f$ the fraction of it that changes in one update. Extra space needed to hold both versions:

$$
\text{A/B: } S \qquad\quad \text{OSTree/composefs: } f \cdot S \qquad\quad \text{Virtual A/B: } c \cdot f \cdot S \ \text{(only until the merge)}
$$

where $c$ is the snapshot compression ratio.

*In plain words: A/B always reserves a whole second OS; file-level schemes pay only for changed files; Virtual A/B pays for the compressed delta and gives it back after merging.*

**Worked example.** A 4 GiB server image where an update touches 10% of the bytes ($f = 0.1$):

| Scheme | Extra space |
|---|---|
| A/B | 4 GiB, always reserved, sized for the *largest future* image |
| OSTree or composefs | $0.1 \times 4 = 0.4$ GiB per kept version |
| Virtual A/B with $c = 0.5$ | $0.5 \times 0.1 \times 4 = 0.2$ GiB, freed after the merge |

The A/B figure is the real cost: partitions are fixed at install time, so they must be sized for growth. Flatcar and Chrome OS live with it; OSTree, composefs and Virtual A/B exist largely to avoid it.

## ***Where It Is Now***
---
*As of December 2026, image-based updates are the default on phones, Chromebooks and container hosts, supported on RHEL, and spreading to desktops. The frontier is sealing: making the whole running OS provably the image that was signed.*

| When | What changed |
|---|---|
| Oct 2024 | Fedora 41: composefs on by default for Fedora CoreOS and IoT, Atomic Desktops deferred ([Fedora](https://www.fedoraproject.org/wiki/Changes/ComposefsAtomicCoreOSIoT)) |
| May 2025 | RHEL image mode (bootc) generally available for RHEL 9.6 and 10, in all subscriptions ([Red Hat](https://www.redhat.com/en/blog/image-mode-for-red-hat-enterprise-linux-generally-available)) |
| Mar 2026 | KDE Linux (alpha, sysupdate-based): a systemd 260 bug let the UKI download succeed while the OS image download silently failed, and a separate bug could erase `/etc` during rollback; both prompted fixes ([KDE](https://planet.kde.org/nate-graham-2026-04-01-this-month-in-kde-linux-march-2026/)) |
| Apr 2026 | Fedora 44 Atomic Desktops: "Sealed images are now ready for testing!"; bootable-container images to be built on Konflux; installer moving to image-builder in Fedora 45 ([Fedora Magazine](https://fedoramagazine.org/whats-new-fedora-atomic-desktops-in-fedora-linux-44)) |
| Jun 2026 | composefs sealing write-up: bootc is "the primary consumer"; seal digest in the UKI command line and an OCI label ([Scrivano](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/)) |
| Late 2026 | bootc composefs backend documented as stable; every composefs system installed since bootc 1.16.0 is promised in-place upgrades; no in-place move from ostree yet, and no boot counting on that backend ([bootc-composefs(7)](https://bootc.dev/bootc/bootc-composefs.7.html)) |
| Sep 2026 | systemd 262 lets sysupdate components be enabled and disabled ([systemd-sysupdate(8)](https://man7.org/linux/man-pages/man8/systemd-sysupdate.8.html)) |

**Who uses what, in short:**

| Platform | Mechanism |
|---|---|
| Chrome OS | A/B root partitions, `update_engine` |
| Android | Virtual A/B with compressed snapshots, verified boot with rollback protection |
| Flatcar Container Linux | USR-A/USR-B, dm-verity `/usr` |
| Fedora CoreOS, Atomic Desktops, RHEL for Edge | OSTree (rpm-ostree), composefs, moving to bootc |
| RHEL and CentOS image mode | bootc (ostree backend, composefs optional) |
| GNOME OS, KDE Linux | systemd-sysupdate, UKIs |
| Embedded Linux (Yocto, Buildroot) | RAUC, SWUpdate, Mender A/B slots |

## ***Trade-offs & Open Problems***
---
*Image-based systems move complexity from the device to the build pipeline. That is the point, but it also means everything that used to be a quick local fix now needs a new image or an approved escape hatch.*

| | A/B partitions | Virtual A/B | OSTree | composefs / bootc | sysupdate |
|---|---|---|---|---|---|
| Unit | Partition | Partition + snapshot | File tree | File objects + metadata image | Partition or file |
| Extra disk | Full second copy | Compressed delta, temporary | Changed files | Changed files | Full copy per instance |
| Runtime integrity | dm-verity | dm-verity | None by itself | fs-verity per file, sealed digest | dm-verity on images |
| Fixed partition sizes | Yes | Mostly | No | No | Yes for partitions |
| Local changes | None | None | `/etc` merge, layering | Containerfile rebuild, `/etc` | sysext, confext |

- **Configuration is the weak spot.** `/etc` merges can conflict, and KDE Linux's 2026 rollback bug shows how much can go wrong in that step. Fully sealed systems push configuration into signed confext images or the image itself.
- **Mutable state can't be rolled back.** Booting yesterday's OS doesn't undo a database schema migration in `/var`. A rollback is only safe if the new version didn't change state formats, the same problem as in [[Safe Configuration Rollout]].
- **"Successful" is a weak signal.** A boot that reaches `boot-complete.target` may still be broken for the user. Better health checks mean more custom units before that target.
- **Rollback vs rollback protection.** Automatic fallback wants old images to boot; security wants them not to. Getting both requires a version floor that moves only after success, which general-purpose Linux still mostly lacks.
- **Debugging and hotfixes.** A read-only `/usr` stops someone dropping in a patched binary at 3 AM. Escape hatches (`ostree admin unlock`, mutable sysext) exist, but each one weakens the guarantee.
- **Migration.** bootc's composefs backend can't yet convert an existing ostree system in place; users must reinstall ([bootc-composefs(7)](https://bootc.dev/bootc/bootc-composefs.7.html)).
- **Third-party kernel modules.** Out-of-tree drivers (GPU, storage) must be built into the image or shipped as signed extensions, since nothing can be compiled onto a sealed `/usr`.

## ***Resources***
---
*Start with the Chromium OS autoupdate doc for the original idea, Android's A/B and Virtual A/B pages for the most complete production design, and the composefs sealing post for where Linux servers and desktops are heading.*

**Design documents**
- [Chromium OS File System/Autoupdate](https://www.chromium.org/chromium-os/chromiumos-design-docs/filesystem-autoupdate): two root partitions, `remaining_attempts`, read-only root.
- [update_engine README](https://android.googlesource.com/platform/system/update_engine/+/refs/heads/android17-release/README.md): the updater shared by Chrome OS and Android.
- [Android A/B (seamless) updates](https://source.android.com/docs/core/ota/ab?hl=en) and [Virtual A/B](https://source.android.com/docs/core/ota/virtual_ab): slot metadata, boot control HAL, snapshots and merge.
- [Android Verified Boot](https://source.android.com/docs/security/features/verifiedboot/verified-boot): rollback protection.
- [Flatcar disk layout](https://www.flatcar.org/docs/latest/devguide/sdk-disk-partitions/): USR-A/USR-B and dm-verity on a server OS.

**OSTree, composefs and bootc**
- [OSTree overview](https://ostreedev.github.io/ostree/introduction) and the [old GNOME wiki page](https://wiki.gnome.org/Projects/OSTree/OldPage).
- [rpm-ostree Fedora change](https://www.fedoraproject.org/wiki/Changes/RpmOstree), 2015.
- [Composefs by default for CoreOS and IoT](https://www.fedoraproject.org/wiki/Changes/ComposefsAtomicCoreOSIoT), Fedora 41.
- [Image sealing with composefs](https://scrivano.org/posts/2026-06-05-sealing-with-composefs/): Giuseppe Scrivano, 2026.
- [bootc-composefs(7)](https://bootc.dev/bootc/bootc-composefs.7.html): backend status, sealing, boot loaders.
- [Image mode for RHEL is generally available](https://www.redhat.com/en/blog/image-mode-for-red-hat-enterprise-linux-generally-available), May 2025.

**systemd**
- [systemd-sysext(8)](https://man7.org/linux/man-pages/man8/systemd-sysext.8.html), [systemd-sysupdate(8)](https://man7.org/linux/man-pages/man8/systemd-sysupdate.8.html), [Automatic Boot Assessment](https://systemd.io/AUTOMATIC_BOOT_ASSESSMENT).

**Where it is now**
- [What's new for Fedora Atomic Desktops in Fedora 44](https://fedoramagazine.org/whats-new-fedora-atomic-desktops-in-fedora-linux-44), April 2026.
- [This month in KDE Linux, March 2026](https://planet.kde.org/nate-graham-2026-04-01-this-month-in-kde-linux-march-2026/).
- [GNOME OS switching from OSTree to systemd-sysupdate](https://www.osnews.com/story/139696/gnome-os-is-switching-from-ostree-to-systemd-sysupdate/), 2024.
- [Exploring open source dual A/B update solutions for embedded Linux](https://fosdem.org/2025/events/attachments/fosdem-2025-6299-exploring-open-source-dual-a-b-update-solutions-for-embedded-linux/slides/236750/leon-anav_nHAgFc8.pdf), FOSDEM 2025.

## ***Related Notes***
---
*These notes cover the boot chain that picks a version, the integrity tools that seal it, and the storage and container ideas image updates borrow.*

- [[Boot Process]] — Boot loader entries, UKIs, Secure Boot and TPM measured boot, which choose and verify the version to run.
- [[Integrity Measurement and IPE]] — dm-verity, fs-verity, composefs and IPE, which seal the image at runtime.
- [[Disk and File Encryption]] — TPM-sealed disk keys that tie user data to the image that booted.
- [[Containers, Namespaces and cgroups]] — OCI images and overlay layers, the format bootc reuses for the host.
- [[File Systems]] — overlayfs, EROFS and the VFS that composefs and sysext stack on.
- [[Copy-on-Write File Systems]] — Btrfs subvolumes and snapshots, another way to keep a previous system version.
- [[Flash and Log-Structured File Systems]] — Flash wear and space limits that shaped A/B and Virtual A/B on phones.
- [[Block Layer and IO Schedulers]] — device-mapper, home of dm-verity and Android's snapshot devices.
- [[Kernel Security Hardening]] — Lockdown and module signing, which a sealed image depends on.
- [[Unikernels and Library OSes]] — The extreme end of "the OS is one built artifact".
- [[Safe Configuration Rollout]] — Canaries and staged rollouts across a fleet, the same idea one level up.
- [[Health Checking and Capacity Floors]] — Readiness checks, the fleet-level version of `boot-complete.target`.
