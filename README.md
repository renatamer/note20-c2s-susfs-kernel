# Nasty Kernel — Galaxy Note20 Ultra (c2s), Exynos 990

Custom **4.19.325** kernel for the **Exynos 990 Galaxy Note20 Ultra (SM-N986B, codename `c2s`)**
running **BenlyROM (One UI 8.5)**, focused on **working root hiding**:

**KernelSU-Next (manual hooks) + working SUSFS v2.2.0 + kernel-level anti-detection
(SELinux + selective uname + a renamable, multi-manager driver).**

Current build: **Nasty Kernel 1.4** · built with **clang-14** · KSU driver version **33024**.

## Why this exists
It started as a fix for benly's `BenlyROMkernel_exynos990`, whose SUSFS was shipped
**compiled out** (the defconfig lists `CONFIG_KSU_SUSFS_*` but the committed KSU submodule
didn't define the symbols, so `make oldconfig` dropped them). From there it grew into a
root-hiding kernel that defeats the SELinux signatures most KSU setups leak.

## What's in it
| Layer | Status |
|---|---|
| **KernelSU-Next** (Android-Artisan `v3.1.0-legacy-susfs`) | ✅ built-in, manual VFS hooks (no kprobes) |
| **SUSFS v2.2.0** | ✅ actually compiled in (SUS_PATH/MOUNT/KSTAT/UNAME/CMDLINE/OPEN_REDIRECT/MAP) |
| **SELinux `ksu_file` type** | ✅ **renamed to a random label** → detector's `u:object_r:ksu_file:s0` probe returns INVALID |
| **`app_zygote` seqno split** | ✅ **fixed** — KSU's AVC reset mirrors a real policy reload (no `policyload=0`) |
| **Version pin** | ✅ KSU driver pinned to **33024** (matches official KSU-Next v3.1.0 manager) |
| **Global uname spoof** · 1.2 | ✅ when a decoy is set, **all** processes see it (`uname` + `/proc/version` + `os.version` agree) → no "version spoofing" tell. A uid-gated/selective spoof leaks the real name via `os.version` and is detectable |
| **`/proc/version` leak** · 1.2 | ✅ **closed** — it read `utsname()` directly and leaked the real kernel name; now mirrors the global `uname` spoof |
| **Multi-signature manager** · 1.2 | ✅ slot 1 = stock KSU-Next key + slot 2 = your own key → run a **renamed** manager (erases the `com.rifsxd.ksunext` fingerprint) with **zero brick risk** |
| **SELinux probe masking** · 1.3 | ✅ `xposed_data`/`xposed_file` read **INVALID** through the selinuxfs context + access + attr interfaces → defeats the context-validity oracle. Access interface **uid-gated** so Vector / root still work. (Matcher is `xposed`-only — masking already-absent types added a query-timing tell for no benefit.) |
| **DirtySepolicy stock-rule masking** · 1.4 | ✅ the detector's *query* answer is masked to denied for the stock-context edges it flags (`*→adb_data_file`, `dex2oat→dex2oat_exec`, `system_server execmem`) — **query-only, real enforcement untouched so KSU keeps working**. Clears all "found" signatures. Residual: `policyload` epoch (KSU reloaded the policy — the floor, not kernel-hideable) |

Against **Duck Detector**, the kernel clears its entire KSU-attributable SELinux footprint
(`ksu_file`/`ksu` INVALID, no seqno split), **hides a running Xposed framework's SELinux
footprint** (`xposed_data`/`xposed_file` → `verdict=INVALID`, LSPosed demoted DANGER→WARNING while
Vector keeps working), and stops the kernel name leaking to apps. Remaining detector dangers are
**not** kernel-fixable here: the **keybox / attestation** (TEE — keybox manufacturer/source), and
the residual **stock-context DirtySepolicy rules** (`system_server execmem`, `adb_data_file` edges
— no hidden name to mask; see planned 1.4).

## ⚠️ Anti-detection note (read this)
The SELinux type name is a **randomized label**, not `ksu_file`. The **published patch uses a
placeholder** (`REPLACE_WITH_RANDOM_LABEL`) on purpose — a *fixed, public* label is just a new
dictionary entry for detectors. **Generate your own** when you build (see `REPRODUCE.md`).
The **prebuilt binary contains one specific random label** (visible via `strings`); if that
matters, rebuild with a fresh label and/or keep this repo private.

**Manager signing key (slot 2):** the `04-*-ksu.patch` placeholders slot-2's cert size/hash
(`REPLACE_WITH_YOUR_MANAGER_CERT_*`) — generate your **own** signing key and bake its values.
The private keystore that signs your renamed manager is a **root credential** (any APK signed
with it is granted manager/root by the kernel) and is **deliberately not in this repo**. The
prebuilt trusts one specific slot-2 key; third parties can't use it (they lack the private key)
and fall back to the stock manager on slot 1.

## Contents
| Path | What |
|------|------|
| `prebuilt/NastyKernel-1.4-c2s.zip` | Recovery-flashable (TWRP/OrangeFox); writes `boot` + `dtbo`. **Boot confirmed on-device.** |
| `prebuilt/boot.img`, `dtbo.img`, `SHA256SUMS` | Raw images + checksums |
| `prebuilt/archive/1.1/` … `1.3/` | Previous releases kept intact as their own recoverable builds |
| `susfs-patches/01-kernel-side.patch` · `02-ksu-hardening.patch` | 1.0/1.1: susfs reconciliation + SELinux `ksu_file` rename + seqno + version pin |
| `susfs-patches/03-nasty-1.2-kernel-side.patch` · `04-nasty-1.2-ksu.patch` | 1.2: global uname spoof + `/proc/version` fix; multi-signature manager (slot-2 placeholdered) |
| `susfs-patches/05-nasty-selinux-mask.patch` | 1.3–1.4: SELinux probe masking (context + uid-gated access + attr; stock-rule query masking; `xposed`-only matcher) |
| `configs/` | defconfig + `c2s`/`ksu` fragments |
| `CHANGELOG.md` · `REPRODUCE.md` | release history · full rebuild recipe |

## Flash
1. **Back up your current `boot.img` + `dtbo`** first (TWRP: tick Boot + DTBO).
2. Must be on **BenlyROM One UI 8.5 (c2s)**.
3. TWRP/OrangeFox → Install → `NastyKernel-1.4-c2s.zip` → reboot.
4. Manager: the kernel trusts the **official KernelSU-Next** key (slot 1) — the official
   KSU-Next Manager (`~v3.1.x`, driver 33024) works out of the box. Slot 2 trusts **your own**
   key so you can run a renamed manager (see `REPRODUCE.md`).
5. **Activate the name hiding:** in the SUSFS module set a **Spoofed Kernel Version + Build**
   to a believable *stock* string (not "default"). The spoof is **global** — all processes
   (you/root included) then see the decoy, which is exactly what keeps `uname`, `/proc/version`
   and `os.version` consistent and avoids a "kernel version spoofing" flag. Use a stock string
   that keeps the real `4.19.325` base (your kernel genuinely is 4.19); don't claim another line.
6. Userspace hiding stack (reference): **sidex15 susfs4ksu-module** + ReZygisk/BreZygisk +
   **Tricky Store OSS** + HMA-OSS + **Specter** (keybox / PIF / cleanup). An Xposed framework
   (e.g. Vector) is optional and **loud** — it adds LSPosed + SELinux detections.

## Must build with clang-14
A **clang-18** build compiles but **hangs at the boot logo** (confirmed on-device). Use clang-14.

## Credits / license
Linux kernel (GPL-2.0). Based on benly-binh24's BenlyROM kernel, Android-Artisan's
KernelSU-Next + SUSFS, SUSFS by simonpunk. Redistributes GPL source changes as patches and
compiled images for personal use.
