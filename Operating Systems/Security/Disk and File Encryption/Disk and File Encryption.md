---
tags:
  - operating-systems
  - security
  - encryption
  - dm-crypt
  - luks
  - fscrypt
  - inline-encryption
  - tpm
  - storage
status: complete
sources:
  - https://kernel.org/doc/html/v7.3-rc2/filesystems/fscrypt.html
  - https://kernel.org/doc/html/v6.18/block/inline-encryption.html
  - https://kernel.org/pub/linux/utils/cryptsetup/v2.0/v2.0.0-ReleaseNotes
  - https://www.kernel.org/pub/linux/utils/cryptsetup/v2.7/v2.7.0-ReleaseNotes
  - https://www.kernel.org/pub/linux/utils/cryptsetup/v2.8/v2.8.0-ReleaseNotes
  - https://www.kernel.org/pub/linux/utils/cryptsetup/LUKS_docs/on-disk-format.pdf
  - https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup
  - https://source.android.com/docs/security/features/encryption/file-based
  - https://blog.cloudflare.com/speeding-up-linux-disk-encryption
  - https://www.ieee-security.org/TC/SP2019/papers/310.pdf
  - https://lore.kernel.org/linux-integrity/171562265119.10937.5909896864002820245.pr-tracker-bot@kernel.org/T/
  - https://patchew.org/linux/20250825203223.629515-1-jarkko@kernel.org
  - https://labs.withsecure.com/blog/sniff-there-leaks-my-bitlocker-key
  - https://news.opensuse.org/2025/07/18/fde-rogue-devices/
  - https://patchew.org/linux/20260513085340.3673127-1-neelx@suse.com/
  - https://phoronix.com/news/Linux-7.3-FSCRYPT
  - https://phoronix.com/news/cryptsetup-2.8.2
  - https://lkml.indiana.edu/2502.0/02953.html
  - https://lkml.iu.edu/2510.0/05699.html
  - https://www.kernel.org/doc/html/v7.4-rc2/admin-guide/device-mapper/dm-crypt.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where Encryption Can Sit|Where Encryption Can Sit]]
    - [[#Why Disks Use XTS|Why Disks Use XTS]]
    - [[#Keys That Wrap Keys|Keys That Wrap Keys]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#dm-crypt — A Block Device That Encrypts|dm-crypt — A Block Device That Encrypts]]
    - [[#LUKS — The Header That Holds the Keys|LUKS — The Header That Holds the Keys]]
    - [[#Passphrase Strength as a Formula|Passphrase Strength as a Formula]]
    - [[#fscrypt — Encryption Per Directory|fscrypt — Encryption Per Directory]]
    - [[#Inline Encryption Hardware and blk-crypto|Inline Encryption Hardware and blk-crypto]]
    - [[#Hardware-Wrapped Keys|Hardware-Wrapped Keys]]
    - [[#Unlocking With a TPM|Unlocking With a TPM]]
    - [[#Self-Encrypting Drives|Self-Encrypting Drives]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Storage encryption protects data at rest: a stolen laptop, a discarded SSD, a copied cloud disk. Linux does it at the block layer (dm-crypt with LUKS), in the file system (fscrypt), or in storage hardware the kernel drives (inline encryption), and increasingly unlocks it with a TPM instead of a typed passphrase.*

- **Two layers, two jobs.** **dm-crypt** encrypts a whole block device, so everything above it (file names, sizes, free space, swap) is hidden; one key unlocks it all. **fscrypt** encrypts chosen directories with per-user keys, so different users and "before first unlock" data can have different keys, but file sizes, permissions and the directory shape stay visible.
- **Keys wrap keys.** A random *volume key* or *master key* encrypts the data; passphrases, TPMs, FIDO2 tokens or recovery keys only unwrap it. LUKS stores up to 32 such wrappings in its header; changing a passphrase never re-encrypts the disk.
- **Hardware moves in.** Phones' UFS controllers encrypt inline with keys the kernel programs per I/O (**blk-crypto**). **Hardware-wrapped keys** go further: the raw key never appears in kernel memory, defeating cold-boot and memory-disclosure attacks.
- **Where it is now (Dec 2026):** TPM-only unlock is common, and so are bus-sniffing attacks against it; systemd's TPM tooling and PIN-plus-TPM are the answer. Btrfs fscrypt support is still in review (v7 posted May 2026, aimed at 7.3 but not merged then), Linux 7.3 moved ext4 and f2fs onto one blk-crypto path, and cryptsetup 2.8 added an NVMe "inline" metadata mode and BitLocker clear-key support.

## ***The Problem***
---
*Every access control in the OS assumes the OS is running. Encryption at rest is what protects data when it isn't: the disk is in someone else's hands, or the machine is off.*

- **Lost and stolen devices.** Without encryption, anyone can boot another OS or move the drive to another machine and read every file; permissions only bind the running kernel.
- **Disposal and RMA.** SSDs remap blocks and keep stale copies in over-provisioned space, so "overwrite the file" doesn't erase it. Destroying the key does ("crypto-erase").
- **Cloud and shared storage.** A snapshot, a misconfigured backup or a hostile host can copy a VM's disk. Encryption inside the guest keeps the data meaningless to whoever copies it (see [[Confidential Computing]]).
- **Multi-user devices.** On a phone, alarms and calls must work after a reboot *before* the user unlocks, while messages and photos must stay sealed until they do. That needs more than one key.
- **But encryption isn't integrity.** Common disk modes let an attacker flip or replay blocks without detection. Proving data wasn't changed is the job of [[Integrity Measurement and IPE|dm-verity, fs-verity]] or authenticated modes, covered below.

## ***Foundations***
---
*Three ideas carry this note: the layer you encrypt at decides what leaks, disk sectors need a special cipher mode, and practical systems never encrypt data with a password directly.*

### Where Encryption Can Sit

```mermaid
flowchart TB
    APP["Application"] --> VFS["VFS and file system"]
    VFS -->|"fscrypt: encrypt file contents and names"| BL["Block layer"]
    BL -->|"dm-crypt: encrypt every sector"| DRV["Driver (NVMe, UFS)"]
    DRV -->|"inline encryption: controller encrypts in flight"| DEV["Storage device"]
    DEV -->|"SED / Opal: drive encrypts internally"| MEDIA[("Flash or platter")]
```

*In plain words: the higher the layer, the more it can tell apart (users, files) but the more it leaves visible; the lower the layer, the more it hides but the less it can distinguish.*

| Layer | Hides | Leaks | Keys | Linux mechanism |
|---|---|---|---|---|
| File system | Contents and names | Sizes, timestamps, permissions, directory tree, which files exist | Per directory tree, per user | fscrypt (ext4, f2fs, UBIFS, CephFS) |
| Block device | Everything, including metadata and free space | Which sectors are written, and when | One per volume | dm-crypt, LUKS |
| Inline hardware | As the layer above it | As above | Programmed per I/O | blk-crypto with UFS, eMMC, some NVMe |
| Inside the drive | Everything, from someone holding the bare media | Everything, to anyone who can get the drive to unlock | Held by the drive | TCG Opal self-encrypting drives |

### Why Disks Use XTS

A disk sector must stay the same size after encryption and be readable at random. That rules out modes that add a nonce or tag, or chain from the start of a file. The standard answer is **AES-XTS** (see [[Cryptography]] for AES itself): each 16-byte block is encrypted with a second key and a **tweak** made from the sector number and the block's position, so identical plaintext in different places gives different ciphertext. The default is left to distributions, but `aes-xts-plain64` is the usual choice and the one in LUKS2's example metadata ([Wikipedia](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup)).

What XTS does *not* give you:

- **No authentication.** Changing a ciphertext block scrambles the matching 16 bytes of plaintext but raises no error.
- **Replay.** An attacker who saved an old copy of a sector can put it back, and it decrypts fine.
- **Deterministic per position.** Writing the same data to the same sector twice gives the same ciphertext, so someone watching the disk over time sees which sectors changed back.

fscrypt's supported pairs show the alternatives: AES-256-XTS for contents with AES-256-CBC-CTS or AES-256-HCTR2 for names; **Adiantum** for both, aimed at devices without AES instructions; SM4-XTS with SM4-CBC-CTS; and a deprecated AES-128-CBC-ESSIV pair ([fscrypt docs](https://kernel.org/doc/html/v7.3-rc2/filesystems/fscrypt.html)).

### Keys That Wrap Keys

```mermaid
flowchart LR
    PW["Passphrase"] -->|"PBKDF: Argon2id"| K1["Keyslot key"]
    TPM["TPM-sealed secret"] --> K2["Keyslot key"]
    REC["Recovery key"] -->|"PBKDF"| K3["Keyslot key"]
    K1 -->|"decrypts"| VK["Volume key (random, never changes)"]
    K2 -->|"decrypts"| VK
    K3 -->|"decrypts"| VK
    VK --> DATA[("Encrypted sectors")]
```

*In plain words: the data is encrypted once with a random key. Each way of unlocking is a separate small encrypted copy of that key. Adding, changing or removing an unlock method only touches the header.*

Passphrases are weak and slow to change; data keys must be strong and can't change without rewriting the disk. A **password-based key derivation function** (PBKDF) stretches the passphrase so each guess costs real time and memory, and the derived key decrypts a copy of the volume key. LUKS1 used PBKDF2; LUKS2 defaults to the memory-hard **Argon2** family (Argon2i in cryptsetup 2.0, argon2id in current metadata), which makes GPU and ASIC guessing far more expensive ([cryptsetup 2.0.0](https://kernel.org/pub/linux/utils/cryptsetup/v2.0/v2.0.0-ReleaseNotes), [Wikipedia](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup)).

## ***How We Got Here***
---
*Linux disk encryption went from a fragile loop-device hack to a standard on-disk format, then split into a block-level path for PCs and servers and a file-level path for phones, with hardware taking over the bulk work.*

```mermaid
timeline
    title Linux storage encryption
    2004 : dm-crypt in Linux 2.6 : LUKS format by Clemens Fruhwirth
    2016 : Android 7.0 file-based encryption and Direct Boot, on ext4 and f2fs
    2017 : cryptsetup 2.0 introduces LUKS2 - JSON metadata, Argon2, tokens
    2019 : fscrypt v2 policies with HKDF key derivation (5.4) : Opal flaws published (S&P 2019) : Android 10 makes FBE mandatory
    2020 : inline encryption framework blk-crypto : Cloudflare's dm-crypt workqueue bypass (5.9)
    2021 : systemd-cryptenroll - TPM2 and FIDO2 unlock for LUKS2
    2024 : kernel TPM bus HMAC and encryption (6.10) : cryptsetup 2.7 adds Opal support
    2025 : hardware-wrapped inline encryption keys (targeted 6.15) : TPM HMAC off by default (6.18 cycle) : cryptsetup 2.8
    2026 : btrfs fscrypt series reaches v7 : fscrypt rework in Linux 7.3
```

**2004: dm-crypt and LUKS.** dm-crypt put disk encryption into a [[Block Layer and IO Schedulers|device-mapper]] target, but it has no header: each tool chose its own key handling until Clemens Fruhwirth's **LUKS** standardised a header: cipher name, a master key digest, and eight key slots, each holding the master key encrypted under a PBKDF2-derived key and spread over many sectors with an *anti-forensic splitter* so a partly erased slot is unusable ([LUKS1 on-disk format](https://www.kernel.org/pub/linux/utils/cryptsetup/LUKS_docs/on-disk-format.pdf), [Wikipedia](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup)).

**2015–2019: file-based encryption for Android.** Full-disk encryption on phones had a usability problem: nothing worked after a reboot until the user typed a PIN. Google added encryption to ext4 and f2fs, later shared with UBIFS and CephFS through one library, **fscrypt**. Android 7.0's **file-based encryption** uses two classes: **device-encrypted (DE)** storage available right after boot, and **credential-encrypted (CE)** storage available only after the user unlocks; apps such as alarms and telephony opt into DE for *Direct Boot*. FBE is required for devices launching with Android 10 and later ([Android FBE](https://source.android.com/docs/security/features/encryption/file-based)). fscrypt's **v2 policies** replaced the original scheme with HKDF-SHA512 key derivation and proper key removal ([fscrypt docs](https://kernel.org/doc/html/v7.3-rc2/filesystems/fscrypt.html)).

**2017: LUKS2.** cryptsetup 2.0 introduced LUKS2: a binary header plus redundant **JSON metadata** with corruption detection and repair, Argon2 key derivation, up to 32 keyslots ([Wikipedia](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup)), **tokens** that tell external tools how to obtain a passphrase (later used for TPM2 and FIDO2), and experimental authenticated encryption through dm-integrity ([cryptsetup 2.0.0](https://kernel.org/pub/linux/utils/cryptsetup/v2.0/v2.0.0-ReleaseNotes)).

**2019: hardware encryption is not to be trusted blindly.** Carlo Meijer and Bernard van Gastel analysed self-encrypting SSDs and found models where the data key was not derived from the password at all, or where old key material survived in flash after wear levelling, allowing "complete recovery of the data without knowledge of any secret" on drives from Crucial and Samsung. Because BitLocker then handed encryption to any drive that advertised it, BitLocker users were exposed too; Windows changed that default afterwards ([IEEE S&P 2019](https://www.ieee-security.org/TC/SP2019/papers/310.pdf)).

**2020: inline encryption and faster dm-crypt.** Phones' storage controllers could encrypt at line rate, but the kernel had no generic way to hand them keys; the **blk-crypto** framework added that, with a software fallback ([inline encryption docs](https://kernel.org/doc/html/v6.18/block/inline-encryption.html)). On servers, Cloudflare found that "a significant amount of tail latency is due to queueing effects" in dm-crypt, not the cipher, and upstreamed flags to bypass its workqueues in Linux 5.9 ([Cloudflare](https://blog.cloudflare.com/speeding-up-linux-disk-encryption)).

**2021–2025: the TPM replaces the passphrase.** systemd-cryptenroll writes LUKS2 keyslots and tokens for TPM2, FIDO2 and PKCS#11. Researchers showed, on the LPC, I2C and then SPI buses, that a TPM-only unlock can be read off the wires between a discrete TPM and the CPU; WithSecure's 2020 SPI attack used a logic analyser clipped to the flash chip sharing the bus ([WithSecure](https://labs.withsecure.com/blog/sniff-there-leaks-my-bitlocker-key)). Linux 6.10 added HMAC and parameter encryption for kernel–TPM traffic ([tpmdd pull](https://lore.kernel.org/linux-integrity/171562265119.10937.5909896864002820245.pr-tracker-bot@kernel.org/T/)); in the 6.18 cycle it was dropped from the default configuration because it "does not perform well enough" and, as Linus Torvalds noted, broke the TPM entirely in some cases ([patch](https://patchew.org/linux/20250825203223.629515-1-jarkko@kernel.org), [6.18 pull](https://lkml.iu.edu/2510.0/05699.html)).

## ***How It Works***
---
*dm-crypt and fscrypt encrypt in software in the I/O path; inline encryption moves the cipher to the controller; LUKS, the TPM and the keyring decide who gets the key.*

### dm-crypt — A Block Device That Encrypts

dm-crypt is a device-mapper target: `/dev/mapper/root` is a virtual device whose every sector maps to the same sector on `/dev/nvme0n1p3`, encrypted. A table line names the cipher, the key and the IV scheme:

```text
0 1953525168 crypt aes-xts-plain64 <key> 0 /dev/nvme0n1p3 0 2 no_read_workqueue no_write_workqueue
```

- `aes-xts-plain64`: AES in XTS mode, tweak = 64-bit sector number.
- Writes are encrypted into new pages before going to the disk; reads are decrypted after the disk completes them. By default both are deferred to kernel workqueues, which keeps encryption off interrupt context but adds queueing. Cloudflare measured those queues, not AES, as the bottleneck: on a RAM disk, about 1126 MB/s unencrypted fell to about 147 MB/s through default dm-crypt, and bypassing the queues brought it to about 640 MB/s ([Cloudflare](https://blog.cloudflare.com/speeding-up-linux-disk-encryption)). Mainline (5.9) exposes this as `no_read_workqueue` and `no_write_workqueue`, which "process read [or write] requests synchronously"; the write flag is turned on automatically for host-managed zoned disks ([dm-crypt docs](https://www.kernel.org/doc/html/v7.4-rc2/admin-guide/device-mapper/dm-crypt.html)).
- The key lives in kernel memory for as long as the volume is open. Anything that can read kernel memory, or a cold-boot attack on DRAM, can recover it.

### LUKS — The Header That Holds the Keys

LUKS is the on-disk format and `cryptsetup` the tool. A LUKS2 header contains:

| Part | Contents |
|---|---|
| Binary header (×2) | Magic, version, UUID, label, checksum; two copies for redundancy |
| JSON metadata | **keyslots** (PBKDF parameters, area offset), **segments** (where data starts, cipher, sector size), **digests** (to verify a decrypted volume key), **tokens**, **config** |
| Keyslot areas | Each slot: the volume key encrypted under a key derived from one passphrase or secret |
| Data segment | The encrypted sectors dm-crypt maps |

Unlocking: derive a key from the passphrase with the slot's PBKDF parameters, decrypt the slot, check the result against the stored digest, then load the volume key into dm-crypt. A **token** is metadata that tells an unlocker (systemd-cryptsetup, Clevis) *how* to get the secret for a slot: ask the TPM, contact a Tang server, touch a FIDO2 key ([cryptsetup 2.0.0](https://kernel.org/pub/linux/utils/cryptsetup/v2.0/v2.0.0-ReleaseNotes)).

A consequence worth knowing: whoever ever read the volume key (from a running system, or an old header backup plus an old passphrase) can decrypt the disk forever, even after every passphrase is changed. Only re-encryption (`cryptsetup reencrypt`) rotates it.

### Passphrase Strength as a Formula

If a passphrase is chosen uniformly from $N$ possibilities and an attacker can test $r$ guesses per second, the expected time to find it is

$$
T = \frac{N}{2r}
$$

*In plain words: on average you search half the space. The PBKDF's job is to make $r$ small; the user's job is to make $N$ large.*

**Worked example.** Suppose Argon2id is tuned so that an attacker with a rack of GPUs manages $r = 10^4$ guesses per second (an assumption for illustration; real rates depend on the memory cost):

| Passphrase | $N$ | Expected time |
|---|---|---|
| 6 random lowercase letters | $26^6 \approx 3.1 \times 10^8$ | $3.1\times10^8 / (2 \cdot 10^4) \approx 1.5\times10^4$ s ≈ **4.3 hours** |
| 4 Diceware words | $7776^4 \approx 3.7 \times 10^{15}$ | $\approx 1.8\times10^{11}$ s ≈ **5,800 years** |
| 6 Diceware words | $7776^6 \approx 2.2 \times 10^{23}$ | ≈ $3.5 \times 10^{11}$ **years** |

With PBKDF2 at, say, a million guesses per second the first row falls to under three minutes. That gap is why LUKS2 moved to a memory-hard function, and why a TPM that rate-limits guesses at a short PIN can be safer than a long passphrase nobody remembers.

### fscrypt — Encryption Per Directory

fscrypt is a library the file systems call; ext4, f2fs, UBIFS and CephFS use it ([fscrypt docs](https://kernel.org/doc/html/v7.3-rc2/filesystems/fscrypt.html)).

- **Policy on a directory.** An empty directory gets an encryption policy (version, modes, key identifier). Everything created below inherits it.
- **Master key in the file system keyring.** `FS_IOC_ADD_ENCRYPTION_KEY` adds a master key. v2 policies (Linux 5.4) identify it by an identifier derived from the key itself, and track which users have "claimed" it.
- **Per-file keys.** At creation the kernel stores a random 16-byte nonce in the inode's encryption xattr; the file's key is HKDF-SHA512 over the master key, with the nonce (prefixed by `fscrypt\0` and a context byte) as the info string. Contents use AES-256-XTS (or Adiantum, SM4); names AES-256-CBC-CTS or HCTR2.
- **Locking.** `FS_IOC_REMOVE_ENCRYPTION_KEY` removes the caller's claim; "only after all claims are removed is the key really removed". The kernel then locks the files unlocked with it, skipping any still in use (the call can be retried), so the directory shows encoded "no-key" names again without unmounting.
- **What it leaves visible:** "fscrypt does not encrypt filesystem metadata": sizes, permissions, timestamps, xattrs and the location of holes stay visible, and so does the shape of the directory tree, since only names are hidden. That is the cost of being able to back up, quota and `fsck` without keys.
- **IV policies for hardware.** `IV_INO_LBLK_64` and `IV_INO_LBLK_32` derive IVs from inode number and block number so one key can serve many files, which suits inline-encryption engines with few keyslots.

### Inline Encryption Hardware and blk-crypto

```mermaid
sequenceDiagram
    participant FS as File system (fscrypt, inlinecrypt)
    participant BLK as Block layer (blk-crypto)
    participant KS as Keyslot manager
    participant HW as UFS / eMMC controller
    FS->>BLK: bio + crypto context (key, data unit number)
    BLK->>KS: get keyslot for this key
    alt key already in a slot
        KS-->>BLK: slot n
    else needs programming
        KS->>HW: program key into slot n (may evict LRU)
        KS-->>BLK: slot n
    end
    BLK->>HW: I/O request tagged with slot n and DUN
    HW-->>BLK: data encrypted or decrypted in flight
```

*In plain words: instead of the CPU encrypting each page, the kernel attaches the key and a block number to each I/O, and the storage controller encrypts on the way to flash.*

The kernel's inline-encryption framework attaches a **crypto context** to each `bio`; the block layer maps keys to the device's limited **keyslots**; if the hardware lacks a mode, **blk-crypto-fallback** does it in software ([inline encryption docs](https://kernel.org/doc/html/v6.18/block/inline-encryption.html)). fscrypt uses it when a file system is mounted with `-o inlinecrypt`. Android's docs credit it with better performance and lower power use ([Android FBE](https://source.android.com/docs/security/features/encryption/file-based)). Since Linux 7.3, ext4 and f2fs always encrypt contents through blk-crypto (hardware or fallback), which removed duplicate code and lets direct I/O work on encrypted files without `inlinecrypt` ([Phoronix](https://phoronix.com/news/Linux-7.3-FSCRYPT)).

### Hardware-Wrapped Keys

With ordinary inline encryption, the kernel still holds the raw key to program it. **Hardware-wrapped keys** remove that: the storage hardware (with a secure element or TEE) only ever gives the kernel a *wrapped* blob ([inline encryption docs](https://kernel.org/doc/html/v6.18/block/inline-encryption.html)).

| Form | Where it lives | Lifetime |
|---|---|---|
| **Long-term wrapped key** | On disk, wrapped by a hardware key | Survives reboots |
| **Ephemerally wrapped key** | In kernel memory, re-wrapped with a per-boot key | Useless after reboot |
| **Raw inline key** | Only inside the hardware | Never visible to software |

The kernel imports the long-term blob, gets back an ephemerally wrapped form, and programs that into keyslots; the hardware unwraps internally. A memory disclosure or cold-boot attack then yields only a blob that is worthless after reboot. Because software can't compute with the raw key, the hardware also derives a separate *software secret* so fscrypt can still encrypt file names and derive other keys; that secret "is not protected from memory compromise", so wrapped keys protect only contents keys. They work only with the `IV_INO_LBLK_64`/`_32` policies and the `inlinecrypt` mount option ([fscrypt docs](https://kernel.org/doc/html/v7.3-rc2/filesystems/fscrypt.html)). Eric Biggers' v11 series (February 2025) targeted Linux 6.15 ([v11 thread](https://lkml.indiana.edu/2502.0/02953.html)); Android enables it with the `wrappedkey` flag on supported devices ([Android FBE](https://source.android.com/docs/security/features/encryption/file-based)).

### Unlocking With a TPM

A TPM can **seal** a secret so it is released only when chosen PCRs (boot measurements, see [[Boot Process]]) have expected values. LUKS2 stores the sealed blob in a token; at boot, systemd-cryptsetup asks the TPM to unseal it.

| Policy | Unlocks when | Breaks when |
|---|---|---|
| PCR 7 only | Secure Boot state and certificates are as expected | `db`/`dbx` updates, Secure Boot toggled |
| PCR 7 + 11 (UKI) | That plus the exact signed kernel image | Every kernel update, unless using signed PCR policies |
| Signed PCR policy | Any UKI signed by the vendor's key | Never for routine updates; an old signed UKI still unlocks |
| TPM + PIN | Above, and the user types a PIN the TPM rate-limits | PIN forgotten |

TPM-only unlock protects against someone reading the disk elsewhere, not against someone who has the whole machine. With a discrete TPM on an LPC or SPI bus, a cheap probe can capture the unsealed key as it crosses the bus ([WithSecure](https://labs.withsecure.com/blog/sniff-there-leaks-my-bitlocker-key)). Defences are a PIN or startup key, TPM sessions that encrypt parameters, and firmware TPMs inside the CPU. A subtler attack swaps in a *rogue* disk with the same file system UUID: the PCRs still match, the attacker's own passphrase opens the fake root, and code there asks the TPM to unseal the real key. openSUSE's answer extends PCR 15 with the volume key once a disk opens (`measure-pcr=yes` in crypttab) and checks it against a signed prediction before switching root ([openSUSE](https://news.opensuse.org/2025/07/18/fde-rogue-devices/)). This is also where [[Image-Based and Immutable OS Updates|sealed OS images]] matter: binding the key to PCRs that cover the OS image means an old or modified image boots but can't read user data.

### Self-Encrypting Drives

TCG **Opal** drives encrypt everything internally and unlock per range with a password. The appeal is zero CPU cost. The risk is that correctness is invisible: Meijer and van Gastel found drives where the password didn't actually protect the data key ([IEEE S&P 2019](https://www.ieee-security.org/TC/SP2019/papers/310.pdf)). cryptsetup 2.7 added LUKS2 support for Opal, either alone (`--hw-opal-only`) or layered under dm-crypt (`--hw-opal`) so that a flaw in the drive doesn't expose plaintext. Its notes warn: "Do not use hardware-only encryption if you do not fully trust your hardware vendor"; a lost admin password means a PSID factory reset that wipes the whole drive ([cryptsetup 2.7.0](https://www.kernel.org/pub/linux/utils/cryptsetup/v2.7/v2.7.0-ReleaseNotes)).

## ***Where It Is Now***
---
*As of December 2026: block encryption with LUKS2 is the desktop and server default, file-based encryption with inline hardware is universal on Android, and the open questions are TPM attacks, Btrfs support and integrity.*

| When | What changed |
|---|---|
| Jul 2025 | openSUSE describes protecting TPM-unlocked FDE against a swapped "rogue" disk ([openSUSE](https://news.opensuse.org/2025/07/18/fde-rogue-devices/)) |
| 2025 | cryptsetup 2.8.0: "inline mode" keeps per-sector integrity metadata in spare NVMe sector space instead of a dm-integrity journal (kernel 6.11+); keyring-based passphrases ([2.8.0 notes](https://www.kernel.org/pub/linux/utils/cryptsetup/v2.8/v2.8.0-ReleaseNotes)) |
| Oct 2025 | TPM HMAC/encryption leaves the default kernel configuration (6.18 pull) ([pull](https://lkml.iu.edu/2510.0/05699.html)) |
| Dec 2025 | cryptsetup 2.8.2 opens BitLocker devices whose key is still a "Clear Key" ([Phoronix](https://phoronix.com/news/cryptsetup-2.8.2)) |
| May 2026 | **btrfs fscrypt support** v7 (Daniel Vacek, continuing Omar Sandoval, Sweet Tea Dorminy and Josef Bacik's work): per-extent encryption contexts in a new tree item; no RAID5/6, no `send` yet; David Sterba aimed at 7.3, review ongoing ([v7](https://patchew.org/linux/20260513085340.3673127-1-neelx@suse.com/)) |
| Aug 2026 | Linux 7.3 fscrypt rework: ext4 and f2fs drop their own contents-encryption code for blk-crypto; Btrfs support listed as future work it enables ([Phoronix](https://phoronix.com/news/Linux-7.3-FSCRYPT)) |

**Who uses what:**

| Platform | Default |
|---|---|
| Android | fscrypt (FBE, CE and DE classes, AES-256-XTS and CBC-CTS) with inline encryption and, where supported, hardware-wrapped keys |
| Linux desktops and servers | LUKS2 + dm-crypt, offered by installers; TPM unlock via systemd-cryptenroll or distribution tooling such as openSUSE's |
| Windows volumes on Linux | cryptsetup's BitLocker support |

## ***Trade-offs & Open Problems***
---
*Every choice trades what the attacker can see, who holds the key, and how much the user has to type.*

| | dm-crypt + LUKS | fscrypt | Inline + wrapped keys | Opal SED |
|---|---|---|---|---|
| Hides metadata | Yes | No (names only) | As the layer using it | Yes |
| Multiple keys per device | No | Yes | Yes | Per range |
| CPU cost | AES-NI cost and queueing | Same, per file | None | None |
| Key in kernel memory | Yes | Yes | No (wrapped) | No |
| Trust in hardware | CPU only | CPU only | Controller and key manager | Drive firmware entirely |
| Detects tampering | Only with dm-integrity | No (pair with fs-verity) | No | No |

- **No integrity by default.** XTS gives confidentiality only. LUKS2 can add dm-integrity, at the cost of extra writes and space; most installs skip it.
- **The TPM paradox.** TPM-only unlock makes encryption painless, which is why it spread, but it reduces the attack to "steal the whole machine and probe it". PIN plus TPM is safer and less convenient.
- **Key lifetime.** A running or suspended machine holds the key in RAM. Suspend-to-RAM is as exposed as running; hibernation with an encrypted swap is better.
- **Rotation.** Changing a passphrase never changes the volume key. Rotation needs a full re-encryption.
- **fscrypt leaks.** File counts, sizes and directory shape can identify content (a known photo library, a known code tree).
- **Post-quantum.** Symmetric AES-256 is considered safe; the risk is in the asymmetric parts around it (TPM key sealing, remote unlock), which are still classical in most deployments.

## ***Resources***
---
*Start with the kernel's fscrypt document, the best single explanation of storage encryption design trade-offs in Linux; then the cryptsetup release notes for LUKS2, and the inline-encryption document for hardware.*

**Kernel documentation**
- [Filesystem-level encryption (fscrypt)](https://kernel.org/doc/html/v7.3-rc2/filesystems/fscrypt.html): threat model, key hierarchy, modes, inline crypt, wrapped keys.
- [Inline Encryption](https://kernel.org/doc/html/v6.18/block/inline-encryption.html): blk-crypto, keyslots, fallback, hardware-wrapped keys.

**LUKS and cryptsetup**
- [LUKS1 on-disk format](https://www.kernel.org/pub/linux/utils/cryptsetup/LUKS_docs/on-disk-format.pdf), [cryptsetup 2.0.0 release notes](https://kernel.org/pub/linux/utils/cryptsetup/v2.0/v2.0.0-ReleaseNotes) (LUKS2), [2.7.0](https://www.kernel.org/pub/linux/utils/cryptsetup/v2.7/v2.7.0-ReleaseNotes) (Opal), [2.8.0](https://www.kernel.org/pub/linux/utils/cryptsetup/v2.8/v2.8.0-ReleaseNotes).
- [Linux Unified Key Setup](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup): overview and history.

**Platforms and practice**
- [Android file-based encryption](https://source.android.com/docs/security/features/encryption/file-based).
- [Speeding up Linux disk encryption](https://blog.cloudflare.com/speeding-up-linux-disk-encryption): Cloudflare, 2020.

**Attacks**
- [Self-Encrypting Deception](https://www.ieee-security.org/TC/SP2019/papers/310.pdf): Meijer and van Gastel, IEEE S&P 2019.
- [Sniff, there leaks my BitLocker key](https://labs.withsecure.com/blog/sniff-there-leaks-my-bitlocker-key): WithSecure.
- [Protecting against rogue devices in openSUSE with FDE](https://news.opensuse.org/2025/07/18/fde-rogue-devices/), 2025.

**Where it is now**
- [btrfs: add fscrypt support, v7](https://patchew.org/linux/20260513085340.3673127-1-neelx@suse.com/), May 2026.
- [fscrypt cleanup in Linux 7.3](https://phoronix.com/news/Linux-7.3-FSCRYPT).
- [TPM HMAC in 6.10](https://lore.kernel.org/linux-integrity/171562265119.10937.5909896864002820245.pr-tracker-bot@kernel.org/T/), [the patch disabling it by default](https://patchew.org/linux/20250825203223.629515-1-jarkko@kernel.org) and [the 6.18 pull](https://lkml.iu.edu/2510.0/05699.html).
- [Hardware-wrapped inline encryption keys, v11](https://lkml.indiana.edu/2502.0/02953.html), February 2025.
- [dm-crypt](https://www.kernel.org/doc/html/v7.4-rc2/admin-guide/device-mapper/dm-crypt.html): table format and options.

## ***Related Notes***
---
*These notes cover the layers encryption sits in, the boot chain that releases its keys, and the integrity tools that complement it.*

- [[Block Layer and IO Schedulers]] — device-mapper and bios, where dm-crypt and blk-crypto work.
- [[File Systems]] — The VFS and the file systems that call fscrypt.
- [[Flash and Log-Structured File Systems]] — f2fs and UBIFS, fscrypt's phone and embedded users, and why SSDs keep stale copies.
- [[Copy-on-Write File Systems]] — Btrfs, where fscrypt support is still in review.
- [[NVMe and User-Space Storage]] — The fast devices where dm-crypt's queueing cost shows.
- [[Boot Process]] — Secure Boot, UKIs and TPM PCRs that disk keys are sealed to.
- [[Integrity Measurement and IPE]] — dm-verity and fs-verity, which add the integrity encryption lacks.
- [[Image-Based and Immutable OS Updates]] — Sealed OS images whose measurements gate key release.
- [[Confidential Computing]] — Protecting data in use, the step after data at rest.
- [[Kernel Security Hardening]] — Lockdown, which keeps root from reading kernel memory and the keys in it.
- [[Transient Execution Attacks and Mitigations]] — Side channels that can leak keys from memory.
- [[Cryptography]] — AES, hash functions and key derivation, the primitives used here.
