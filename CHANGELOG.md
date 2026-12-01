# Changelog — Nasty Kernel (c2s, Exynos 990, 4.19.325)

Custom root-hiding kernel for the Galaxy Note20 Ultra (SM-N986B, `c2s`) on BenlyROM One UI 8.5.
KernelSU-Next (manual VFS hooks) + SUSFS v2.2.0 + kernel-level anti-detection.

Versioning: each release is a **superset** of the one before — higher number = strictly more,
never different. So an older build is only ever a reduced-capability downgrade, not a variant.

---

## [Unreleased] — Planned

- **1.5 — SukiSU-Ultra driver swap** (tentative): parallel reflashable kernel replacing the
  KSU-Next driver. Different driver/UAPI; SukiSU's susfs 2.4.0 has no 4.19 drop-in, so it likely
  costs the susfs 2.2.0 hiding base. Re-evaluate later.

---

## [1.4] — 2026-12-01  *(current shipped release)*

**Theme: neutralise the residual DirtySepolicy stock-context probes + remove the mask's own
timing tell.** Builds on 1.3; boot + root confirmed on-device, Vector still works.
1.3 archived under `prebuilt/archive/1.3/`.

After 1.3 the SELinux card was held by (a) 3 stock-context allow-rules with no hidden type name,
(b) a "found Xposed" edge, and (c) a query-timing tell. All three are addressed here; the only
SELinux driver left is `policyload` (the policy-reload epoch), inherent to any kernel root
solution and not hideable without faking the status page.

- **Stock-context query masking** (`sel_write_access`, uid-gated ≥ 10000): after the AV is
  computed, the detector's *query* answer is masked to denied for `*→adb_data_file` (KSU's
  allowlist-save + module-umount rules — load-bearing, so only the query is faked; real
  enforcement via the kernel AVC is untouched, KSU keeps working), `dex2oat→dex2oat_exec` (the
  "found Xposed" edge), and `system_server→system_server execmem`.
- **Matcher trimmed to `xposed` only** (`susfs_is_hidden_selinux_ctx`). `ksu_file` is renamed and
  magisk/lsposed/etc. are absent, so masking them was redundant *and* added a measurable timing
  tell (our early `EINVAL` is faster than a real invalid parse) that the `ksu_types` probe caught.
  Leaving them to fail naturally dropped that asymmetry from ~98% to ~55% (noise).

**Result vs Duck:** all DirtySepolicy "found" signatures gone (Xposed/KernelSU/ZygiskNext), the 3
stock edges read denied, timing tell gone. Residual: `policyload` epoch only (the floor).
Bootloader/TEE remain attestation/keybox (userspace), independent of the kernel.

---

## [1.3] — 2026-11-30

**Theme: kernel-level SELinux probe masking — hide framework SELinux types from the
DirtySepolicy / context-validity oracle.** Binaries in `prebuilt/` (boot confirmed on-device,
clang-14; Vector/Xposed verified still working). 1.1/1.2 archived under `prebuilt/archive/`.

The userspace tool for this (DirtySepolicy_Bypass) needs Magisk's native Zygisk; a custom-linker
standalone Zygisk (ReZygisk/BreZygisk) breaks its PLT hooks, so on KernelSU this has to live in
the kernel. LSPosed's own DirtySepolicy project states the probe is only defeatable by kernel mod.

- **Hidden-type matcher** (`fs/susfs.c` → `susfs_is_hidden_selinux_ctx`): `xposed`, `lsposed`,
  `magisk`, `ksu`/`kernelsu`, `riru`, `apatch`, `zygisk`, `adbroot`, `:su:`.
- **`sel_write_context`** (`/sys/fs/selinux/context`) → `EINVAL` for hidden contexts, so
  `xposed_data`/`xposed_file` read **INVALID** like `ksu_file`. Always on (validation interface
  only — safe).
- **`selinux_setprocattr`** (`/proc/self/attr/current` fallback) → same, restricted to `object_r`
  so legitimate process-domain transitions are untouched.
- **`sel_write_access`** (`/sys/fs/selinux/access`) → `EINVAL` for hidden-context queries, but
  **uid-gated (≥ 10000)**. Required: this interface is *shared* with Vector's own libselinux
  checks, which run from its root daemon (uid < 10000) and must pass through — an unconditional
  mask broke Vector mid-dev. The detector probes from an app (uid 10xxx) and is still masked; the
  uid split isn't detectable (a detection app has no root view of the access query to compare).

**Result vs Duck:** `xposed_data`/`xposed_file` → `verdict=INVALID` (fully hidden), LSPosed
dropped DANGER → WARNING, Vector still works. **Not** cleared: 3 stock-context DirtySepolicy rules
with no hidden name (`system_server execmem`, the `adb_data_file` edges) → that's planned 1.4.

---

## [1.2] — 2026-11-27

**Theme: a consistent kernel-name decoy for all processes, and a renamable, multi-manager
driver.** Binaries in `prebuilt/` (boot confirmed on-device, clang-14).
1.1 archived under `prebuilt/archive/1.1/`.

- **Global uname spoof** (`kernel/sys.c`). When a spoof value is set in the SUSFS module, the
  susfs uname spoof applies to **every process** — so `uname()`, `/proc/version` and the
  Zygote-captured `os.version` all agree. (Leave it "default" and nothing is spoofed.)
  - *Why not selective?* An earlier 1.2 build gated the spoof on `uid >= 10000` to let
    root/Settings keep the real name. That is **detectable**: `os.version` is captured by the
    privileged Zygote (uid 0) at boot and inherited by apps, so gating on uid leaked the real
    name into every app's runtime and tripped Duck Detector's "kernel version spoofing" check
    (a *new* Kernel Check danger). Global = consistent = no such tell. You no longer see the
    real `Nasty-Kernel-1.2` name yourself when the spoof is on — an accepted trade for hiding.
- **`/proc/version` leak closed** (`fs/proc/version.c`). `/proc/version` read `utsname()`
  directly and was **never spoofed** — it leaked the real kernel name to any reader (Duck
  Detector captured `…-NastyKernel-1.1+`). It now mirrors the same global spoof.
- **Multi-signature manager whitelist** (`kernel/apk_sign.c` + `Kbuild`). `is_manager_apk()`
  now accepts a **table** of manager certs: **slot 1** = stock KSU-Next CI key (your current
  manager keeps working — zero brick risk), **slot 2** = your own key. Package pin is off, so a
  **renamed, re-signed manager is accepted on signature alone** — this is what lets you erase the
  `com.rifsxd.ksunext` package fingerprint without ever losing root.
  - The published patch **placeholders** slot-2's size/hash (`REPLACE_WITH_YOUR_MANAGER_CERT_*`):
    generate your own signing key and bake its cert size + SHA-256, exactly like the SELinux label.
  - The **custom-renamed manager APK** is built off-device and signed **v2-only** with your
    slot-2 key (KSU rejects v1/v3 blocks); the kernel then trusts it with no rebuild.
- `CONFIG_LOCALVERSION="-NastyKernel-1.2"`.

**Known limits:** this does **not** touch the userspace Duck dangers — keybox (TEE), boot hash
(Bootloader), or an Xposed framework such as Vector (LSPosed + SELinux). Those remain the
attestation/module layer's job.

---

## [1.1] — 2026-11-26 · `de2e788`  *(superseded by 1.2; archived under `prebuilt/archive/1.1/`)*

**Theme: kernel-level SELinux anti-detection.** Built on 1.0; cut Duck Detector from 4 dangers
to 2. Binaries in `prebuilt/` (verified booting, clang-14).

- **SELinux `ksu_file` type → randomized label.** The detector probes the literal
  `u:object_r:ksu_file:s0`; with the type renamed, that context resolves **INVALID**. Published
  patch ships a `REPLACE_WITH_RANDOM_LABEL` placeholder on purpose — a fixed public label is just
  a new dictionary entry for detectors, so each builder generates their own.
- **`app_zygote` seqno-split fix** (`kernel/selinux/rules.c`). KSU's AVC reset now mirrors a real
  policy reload (`++selinux_state.ss->latest_granting` + `selinux_status_update_policyload`)
  instead of passing `0`, so the SELinux status page's `policyload` stays consistent — removes the
  seqno-split signature.
- **KSU driver version pinned to `33024`** (`kernel/Kbuild`) to match the official KSU-Next
  v3.1.0 manager (resolves the 33024-vs-33025 manager/kernel mismatch).
- **`supercalls.c`:** the two deprecated external-dir SUSFS commands no-op'd.
- `CONFIG_LOCALVERSION="-NastyKernel-1.1"`.

## [1.0] — rebrand + make SUSFS real  *(historical milestone; superseded by 1.1)*

**Theme: get a working SUSFS kernel + Nasty branding.** First Nasty-branded build, based on
benly `BenlyROMkernel_exynos990` @ tag `4.0.4`.

- **Fixed benly's compiled-out SUSFS.** The defconfig listed `CONFIG_KSU_SUSFS_*` but the
  committed KSU submodule was a decoy that never defined the symbols (so `make oldconfig` dropped
  them). Swapped it for **Android-Artisan `KernelSU-Next v3.1.0-legacy-susfs`** → **SUSFS v2.2.0
  actually compiled in** (SUS_PATH/MOUNT/KSTAT/UNAME/CMDLINE/OPEN_REDIRECT/MAP).
- **Toolchain: clang-14 only.** A clang-18 build compiles cleanly but **hangs at the boot logo**
  on this 4.19 tree (confirmed on-device). Verified build uses upstream LLVM clang 14.0.0.
- **Reconciliation fixes** for the KSU/SUSFS swap: `susfs_reorder_mnt_id` no-op stub;
  `fs/devpts/inode.c` declares `ksu_handle_devpts` `extern` (defined KSU-side); deprecated
  `set_i_state_on_external_dir` callers no-op'd.
- Rebranded from `BenlyKERNEL-v4.0.x`.

> **Note:** no standalone 1.0 binary is archived — 1.1 is a strict superset, so flashing 1.1
> gives everything 1.0 did plus the anti-detection work. 1.0 is documented here for history only.
