# Playbook — Samsung SM-T227U (US carrier) → Canadian XAC firmware → LineageOS GSI

**What this does:** Takes a bootloader-**locked**, US-carrier Samsung Galaxy Tab A7 Lite
**SM-T227U** (codename `gta7lite`, MediaTek MT8768T / MT6765) and converts it, end to end, into a
device running a clean **LineageOS 21 (Android 14) GSI** — suitable for a Home Assistant wall-dashboard
kiosk or any de-Googled use. The US carrier firmware never exposes an OEM-unlock toggle; cross-flashing
the Canadian (XAC) firmware plus a MediaTek BootROM exploit is what unlocks it.

**This is validated on real hardware** (multiple SM-T227U units, 2026-07 through 2026-12). Every command
and every gotcha below was executed and confirmed using **`mtkclient` + TWRP `dd`** — no Odin, Thor, or
`fastbootd` required.

**How to run it.** The procedure is written as **two roles**: a *driver* that types the commands (over
SSH into the Linux workbench) and an *operator* physically at the tablet doing the button/USB combos.
The driver can be **you**, or an agentic LLM assistant driving the commands over SSH while a human does
the physical steps — the phases and gotchas are the same either way. You can also just do both roles
yourself.

> **⚠️ Disclaimer.** Flashing firmware can permanently brick a device and voids warranties. This is a
> right-to-repair / device-owner guide provided **as-is, without warranty**. Only do this on hardware you
> own. **Phase 1 (a complete BootROM backup) is mandatory** — it is what makes mistakes recoverable. You
> proceed at your own risk.

> ⚠️ **Read this first — feasibility gate.** This procedure is specific to the **SM-T227U** and to the
> target firmware **`T227UVLSCFYE2` (XAC)** (or a newer XAC build of the same bootloader revision). It works
> because bootloader revision **"C"** is the model-wide ceiling for the SM-T227U line (US and Canada both
> topped out at BL "C"). Flashing XAC "C" onto a US "C" (or lower) device is an *equal-or-higher*
> bootloader write, which Samsung anti-rollback permits. **Do NOT substitute an older XAC build**
> (bootloader 9/A/B) — if the device ever took the BL "C" update that would be a *downgrade* and can
> **hard-brick** the bootloader. If you are on a different model or a newer bootloader revision exists,
> re-verify the bootloader-ceiling logic before proceeding.

---

## 0. Mental model & the things that keep you safe

- **The BootROM (BROM) is your safety net.** The MT8768T's mask-ROM BootROM is exploitable with the
  open-source **mtkclient** (Kamakiri exploit, device USB ID `0e8d:0003`). As long as you have a
  **complete partition backup**, almost any software mistake is recoverable by re-writing partitions
  over BROM. **Do the backup (Phase 1) and do not skip it.** BROM reachability + a verified backup are
  the real safety gates.
- **Never write `preloader` via `mtkclient`.** Leave the factory `U3` / BL "C" preloader untouched across
  all operations. Keeping the original preloader intact preserves BROM entry and avoids hard-bricking
  the eMMC boot area.
- **Write the complete matched XAC bootloader/TrustZone chain.** Mixing US `lk`/`dtbo` with XAC
  `boot`/`tee1`—or overwriting `vbmeta` / `vbmeta_vendor` with a synthetic 4 KB stub—causes `lk` to halt
  at a black screen immediately after Preloader exits. Always write the full matched XAC image set and
  patch the genuine `vbmeta` in-place using `mtk.py da vbmeta 3`.
- **Bypass `fastbootd` for `system`.** TWRP's userspace `fastbootd` fails with
  `FAILED (remote: 'Failed to write partition table')` when resizing dynamic partitions inside `super` on
  this device. Staging images in `/data` and writing directly with `dd` inside TWRP works reliably.

### 🔑 Gotchas that will waste hours if you don't know them

| # | Gotcha | Consequence / rule |
|---|--------|--------------------|
| G1 | **Each mtkclient/BROM op needs a FRESH BROM entry**, and USB must be **clear** (no `0e8d`/`04e8` device enumerated) *before* you arm mtkclient. | If a stale device is on the bus, mtkclient grabs it and exits `"Please disconnect… reconnect"` **without writing**. Always: verify USB clear → arm mtkclient → *then* operator does the BROM plug. |
| G2 | The tablet has a **battery**, so unplugging ≠ power off. | To fully power off from ANY state (recovery, Android, hung): **hold Power + Vol-Up + Vol-Down ~12 s** until the screen is black. |
| G3 | **Never write `preloader` or partial bootloader chains.** | Exclude `preloader` from every `mtk.py w` command, and always write all XAC bootloader/TEE/AVB partitions together (`lk`, `dtbo`, `tee1`, `tzar`, `gz1`, `scp1`, `spmfw`, `sspm_1`, `grd_fw`, `up_param`, `vbmeta`, `vbmeta_system`, plus your backed-up `vbmeta_vendor.bin`). |
| G4 | **Do NOT use `fastbootd` to flash `system` or resize `super`.** | TWRP's `fastbootd` throws `Failed to write partition table` on `delete-logical-partition` and `flash system`. Stage images in `/data` and write them directly with `dd` in TWRP (Phase 5 / §3). |
| G5 | **On stock Samsung firmware, recovery entry is combo-only** — `adb reboot recovery` and a BCB `boot-recovery` in `misc` just bounce to Android. **This is a stock-firmware trait, NOT permanent.** | During the **conversion** (Phases 1–5, still on Samsung/mid-flash) reach recovery by **hardware combo** (Power + Vol-Up). **Once LineageOS is running it's fixed:** `adb reboot recovery` and power-menu → Restart → Recovery both reach TWRP — so all post-conversion work (§3 updates, re-flashing) needs **no button combo and no operator**. |
| G6 | **A normal Android boot RESTORES stock recovery over TWRP.** | After writing TWRP, do **NOT** let it boot to Android. Go **straight to recovery via the combo** so TWRP survives. |
| G7 | The `recovery` partition is **32 MB** but TWRP's image is ~37 MB. | mtkclient writes only the first 32 MB and guards the size — this is **fine**: the real boot content (kernel+ramdisk+dtb ≈ 31.4 MB) fits; the truncated tail is just zero-pad + an AVB footer (irrelevant, verity disabled). |
| G8 | **Use the REGULAR `arm64_bvN` GSI, NOT `-vndklite`.** | The XAC A14 vendor is full-VNDK; a vndklite GSI mismatches linker namespaces and **bootloops** (black screen, no boot animation). Every GSI reported booting on this device is a regular build. |
| G9 | **Format Data BEFORE and AFTER flashing the GSI in TWRP** — and stage in `/data`, never `/tmp`. | `/tmp` is RAM-backed and too small for a ~2.55 GB image. Format Data first so `/data` mounts with full eMMC capacity, `dd` the images, then Format Data again before rebooting to system so no dirty/encrypted userdata remains. |
| G10 | **A vanilla GSI can't use a screen lock** unless boot & system agree on the SPL: set a PIN → reboot → rejected in a blank-screen loop. | Keymaster requires the **boot** image's `os_patch_level` to equal the **system** SPL. Stock XAC boot = `2025-05`; GSI system = `2026-xx` → mismatch. Fix = **SPL-match the boot in Phase 5** (flashed alongside the GSI, so the lockscreen works from first boot). Magisk-independent. |

---

## 1. Prerequisites & Directory Setup

### Hardware
- The **SM-T227U** to convert (no carrier financing/MDM lock).
- A **Linux workbench** with a native USB-A port (bare metal, **NOT a VM** — the BROM handshake window
  is <1 s and VM USB passthrough is unreliable). Ubuntu 22.04/24.04/26.04 all fine.
- A good USB-A ↔ USB-C data cable.
- An **operator** physically at the tablet to do button+USB combos, and a **driver** running commands
  on the workbench (locally or over SSH).

### Workbench Environment & Directory Layout
Export a base working directory (defaults to `~/a7lite`) and create the full folder hierarchy upfront so
every subsequent step finds its files in the expected place:

```bash
export WORKDIR="${WORKDIR:-$HOME/a7lite}"
mkdir -p "$WORKDIR"/{mtkclient,backup,xac_zip,xac_raw,twrp,fw,apks}
```

Resulting directory layout:
- `$WORKDIR/mtkclient/` — `mtkclient` repository and Python `.venv`
- `$WORKDIR/backup/` — mandatory BROM partition backup (`rl_all/` and `preloader_boot1.bin`)
- `$WORKDIR/xac_zip/` — downloaded Canadian XAC firmware `.zip` and extracted `.tar.md5` archives
- `$WORKDIR/xac_raw/` — decompressed raw `.img`/`.bin` files + `super.raw.img` for `mtkclient`
- `$WORKDIR/twrp/` — `TWRP_v2.2_gta7lite.tar` (and extracted `recovery.img`) + `fbe_disabler_gta7lite.zip`
- `$WORKDIR/fw/` — decompressed LineageOS 21 GSI `.img`, `magiskboot`, and SPL-patched `new-boot.img`
- `$WORKDIR/apks/` — `AuroraStore-*.apk` (and `Magisk-v*.apk` for `magiskboot` extraction / optional root)

### Toolchain on the Workbench
```bash
# 1. System dependencies
sudo apt update
sudo apt install -y git python3 python3-venv python3-pip libusb-1.0-0 lz4 unzip curl \
                    android-tools-adb simg2img

# 2. Kill USB port-stealers (the #1 cause of BROM handshake failure)
sudo systemctl disable --now ModemManager 2>/dev/null || true
sudo systemctl mask ModemManager
sudo modprobe -r cdc_acm 2>/dev/null || true
sudo apt -y remove brltty 2>/dev/null || true

# 3. Install mtkclient
git clone [https://github.com/bkerler/mtkclient](https://github.com/bkerler/mtkclient) "$WORKDIR/mtkclient"
cd "$WORKDIR/mtkclient"
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt
sudo cp Setup/Linux/*.rules /etc/udev/rules.d/

# 4. udev rules for Google/TWRP ADB + MediaTek USB
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/51-android.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo usermod -aG plugdev,dialout "$USER"   # re-login if group membership changed
```
Sanity check: `"$WORKDIR/mtkclient/.venv/bin/python" "$WORKDIR/mtkclient/mtk.py" --help`, `adb version`, `lz4 --version`, and `simg2img` all run.

### Download & Prepare All Firmware, Recovery, and APK Files

1. **Full XAC firmware `T227UVLSCFYE2`** (via Frija, SamFW, or samfrew):
   Place the downloaded firmware `.zip` in `$WORKDIR/xac_zip/`, unzip it, extract the needed `.lz4`
   partition files from `BL`, `AP`, and `CP`, decompress them, and convert sparse `super.img` to raw
   `super.raw.img`:
   ```bash
   cd "$WORKDIR/xac_zip"
   unzip -o *.zip

   cd "$WORKDIR/xac_raw"
   tar -xvf "$WORKDIR"/xac_zip/BL_*.tar.md5 \
     lk-verified.img.lz4 tee-verified.img.lz4 tzar.img.lz4 gz-verified.img.lz4 \
     scp-verified.img.lz4 spmfw-verified.img.lz4 sspm-verified.img.lz4 \
     grd_fw.img.lz4 up_param.bin.lz4 vbmeta.img.lz4
   tar -xvf "$WORKDIR"/xac_zip/AP_*.tar.md5 \
     boot.img.lz4 recovery.img.lz4 dtbo.img.lz4 vbmeta_system.img.lz4 super.img.lz4
   tar -xvf "$WORKDIR"/xac_zip/CP_*.tar.md5 \
     md1img.img.lz4

   for f in *.lz4; do lz4 -d --rm "$f" "${f%.lz4}"; done
   simg2img super.img super.raw.img
   ```
   *(Keep `$WORKDIR/xac_raw/boot.img` untouched — Phase 5 copies and SPL-patches it into `new-boot.img`.)*

2. **gta7lite TWRP v2.2 & FBE Disabler:**
   Download `TWRP_v2.2_gta7lite.tar` and `fbe_disabler_gta7lite.zip` from
   `https://github.com/gta7lite/teamwin_device_samsung_gta7lite/releases` into `$WORKDIR/twrp/` and extract
   `recovery.img`:
   ```bash
   cd "$WORKDIR/twrp"
   tar -xvf TWRP_v2.2_gta7lite.tar   # yields recovery.img (~37 MB)
   ```

3. **GSI — AndyYan LineageOS 21 pre-QPR2 TrebleDroid, regular `arm64_bvN` (vanilla, NOT `-vndklite`):**
   Download `lineage-21.0-<date>-UNOFFICIAL-arm64_bvN.img.gz` from
   `https://sourceforge.net/projects/andyyan-gsi/files/lineage-21-pre-qpr2-td/` into `$WORKDIR/fw/` and
   decompress it:
   ```bash
   cd "$WORKDIR/fw"
   gunzip -kv lineage-21.0-*-arm64_bvN.img.gz
   ```
   *(Want Google apps instead? Download the regular `…-arm64_bgN-signed.img.gz` variant — NOT `bgN-vndklite` — and see "Optional — Google apps" below.)*

4. **`magiskboot` & Aurora Store APK (for the non-Google `bvN` path):**
   Download the latest `Magisk-v*.apk` from `https://github.com/topjohnwu/Magisk/releases` and the latest
   `AuroraStore-*.apk` from `https://auroraoss.com/files/AuroraStore/Release/` into `$WORKDIR/apks/`, then
   extract the standalone `magiskboot` binary into `$WORKDIR/fw/` (this does **not** root the tablet):
   ```bash
   cd "$WORKDIR/apks"
   # Example: curl -fLO "[https://auroraoss.com/files/AuroraStore/Release/AuroraStore-4.8.6.apk](https://auroraoss.com/files/AuroraStore/Release/AuroraStore-4.8.6.apk)"
   # Place Magisk-v*.apk in $WORKDIR/apks/, then extract magiskboot:
   unzip -o -j "$WORKDIR"/apks/Magisk-v*.apk lib/x86_64/libmagiskboot.so -d "$WORKDIR/fw/"
   mv -f "$WORKDIR/fw/libmagiskboot.so" "$WORKDIR/fw/magiskboot"
   chmod +x "$WORKDIR/fw/magiskboot"
   ```

5. **Pre-flight file verification:**
   ```bash
   ls -lh "$WORKDIR/xac_raw"/{lk-verified.img,dtbo.img,boot.img,recovery.img,vbmeta.img,vbmeta_system.img,tee-verified.img,tzar.img,gz-verified.img,scp-verified.img,spmfw-verified.img,sspm-verified.img,grd_fw.img,up_param.bin,md1img.img,super.raw.img} \
     "$WORKDIR/twrp"/{recovery.img,fbe_disabler_gta7lite.zip} \
     "$WORKDIR/fw"/{magiskboot,lineage-21.0-*-arm64_bvN.img} \
     "$WORKDIR"/apks/AuroraStore-*.apk
   ```
   *Verification:* Every file resolves with no `No such file or directory` errors.

### The BROM Entry Ritual (used across Phases 1–4)
1. **Operator:** Fully power off the tablet (**Power + Vol-Up + Vol-Down** for ~12 s until black, G2) and **unplug USB**.
2. **Driver:** Verify the USB bus is clear — `lsusb | grep -iE '0e8d|04e8|18d1'` prints nothing (G1).
3. **Driver:** **Arm** (execute) the `mtkclient` command **BEFORE** plugging in USB (it prints `"Waiting for device"`).
4. **Operator:** **Press & hold Vol-Up only, then plug in USB**, keeping **Vol-Up** held until `mtkclient` catches Preloader (`0e8d:2000`) and hands off to BROM (`0e8d:0003`).
5. **Driver:** Wait for `100.0%` completion before unplugging.

---

## 2. Phase-by-Phase Procedure

### Phase 1 — Full Backup (BROM) — **mandatory brick insurance**
Perform a BROM entry (ritual above), then read back every partition plus the preloader:
```bash
cd "$WORKDIR/mtkclient"
./.venv/bin/python mtk.py rl "$WORKDIR/backup/rl_all" --skip userdata
# Fresh BROM entry, then separately back up preloader (boot1):
./.venv/bin/python mtk.py r preloader "$WORKDIR/backup/preloader_boot1.bin" --parttype boot1
```
Note that this will take some time (10min+) to complete. Confirm `vbmeta_vendor.bin`, `misc.bin`, `recovery.bin`, `vbmeta.bin`, and `boot.bin` exist inside `$WORKDIR/backup/rl_all/`.
**Gate B: do not proceed without a complete backup (`vbmeta_vendor.bin` is required in Phase 2).**

### Phase 2 — Cross-Flash to Canadian XAC Firmware (BROM via `mtkclient`)
No Odin or Download Mode needed. Write the full matched 17-partition XAC set in a single BROM session
(combining the 16 extracted XAC images in `$WORKDIR/xac_raw/` with `vbmeta_vendor.bin` from your Phase 1
backup—and **never** including `preloader`):

1. Perform a BROM entry (ritual above) and run:
   ```bash
   cd "$WORKDIR/mtkclient"
   ./.venv/bin/python mtk.py w lk,dtbo,boot,recovery,vbmeta,vbmeta_system,vbmeta_vendor,tee1,tzar,gz1,scp1,spmfw,sspm_1,grd_fw,up_param,md1img,super \
     "$WORKDIR/xac_raw/lk-verified.img,$WORKDIR/xac_raw/dtbo.img,$WORKDIR/xac_raw/boot.img,$WORKDIR/xac_raw/recovery.img,$WORKDIR/xac_raw/vbmeta.img,$WORKDIR/xac_raw/vbmeta_system.img,$WORKDIR/backup/rl_all/vbmeta_vendor.bin,$WORKDIR/xac_raw/tee-verified.img,$WORKDIR/xac_raw/tzar.img,$WORKDIR/xac_raw/gz-verified.img,$WORKDIR/xac_raw/scp-verified.img,$WORKDIR/xac_raw/spmfw-verified.img,$WORKDIR/xac_raw/sspm-verified.img,$WORKDIR/xac_raw/grd_fw.img,$WORKDIR/xac_raw/up_param.bin,$WORKDIR/xac_raw/md1img.img,$WORKDIR/xac_raw/super.raw.img"
   ```
   *(Writing the 5.8 GB `super.raw.img` takes ~4–5 minutes; wait until all 17 partitions hit `100.0%`.)*

2. Unplug USB, force power off (**Power + Vol-Up + Vol-Down** for ~12 s), do a fresh BROM entry, and
   erase `userdata` and `metadata` to clear leftover US carrier/MDM state:
   ```bash
   cd "$WORKDIR/mtkclient"
   ./.venv/bin/python mtk.py e userdata,metadata
   ```
**Gate C:** If booted once here, the setup wizard defaults to **"English (Canada)"** (or proceed straight
to Phase 3 while already powered off).

### Phase 3 — Unlock Bootloader + Disable Verity (BROM) — **order is critical**
Perform a fresh BROM entry for each of the two commands below:
```bash
cd "$WORKDIR/mtkclient"
# 1) UNLOCK bootloader first:
./.venv/bin/python mtk.py da seccfg unlock

# 2) Fresh BROM entry — DISABLE verity/verification in-place on genuine vbmeta:
./.venv/bin/python mtk.py da vbmeta 3        # 3 = disable verity + verification
```
> ⚠️ **Ordering & `vbmeta` rules:** Patching `vbmeta` invalidates the AVB signature. On a still-**locked**
> bootloader that causes a red-state halt, so `da vbmeta 3` MUST run **after** `seccfg unlock` and
> **after** Phase 2's XAC `vbmeta.img` write. Do **not** flash a synthetic 4 KB `vbmeta` stub—use
> `da vbmeta 3` on the genuine XAC `vbmeta` partition. This removes the `"dm-verity corruption… shuts
> down in 5 s"` halt permanently, leaving only the orange bootloader-unlocked banner, which
> **auto-continues on its own** after a few seconds (ideal for an unattended kiosk).

**Gate D:** Device is unlocked (`verifiedbootstate=orange`) and AVB verity/verification is disabled.

### Phase 4 — Flash TWRP (BROM) and Boot Straight Into It (Combo, NOT Normal Boot)
1. Perform a fresh BROM entry and write TWRP (size-truncation to 32 MB is expected and harmless — G7):
   ```bash
   cd "$WORKDIR/mtkclient"
   ./.venv/bin/python mtk.py w recovery "$WORKDIR/twrp/recovery.img"
   ```
2. **Boot straight into TWRP via the hardware combo (G6) — do NOT allow a normal Android boot:**
   - **Operator:** Unplug USB and force power off (**Power + Vol-Up + Vol-Down** for ~12 s).
   - **Operator:** Press and hold **Power + Vol-Up**. The moment the orange bootloader-unlocked warning
     appears, **release both buttons, tap Power once to dismiss the warning, and immediately re-hold
     Power + Vol-Up** until TWRP loads (two-stage combo; holding continuously through the warning misses
     recovery).
   - **Driver:** Confirm over USB that `adb devices` shows `<serial> recovery`.
   > If stock recovery loads instead, a normal boot overwrote TWRP (G6) — re-run `mtk.py w recovery` and
   > repeat the two-stage combo without letting Android boot in between.

### Phase 5 — SPL-Match `boot.img` & Write GSI via `dd` in TWRP
First, on the Linux workbench, read the GSI's security patch level (SPL) directly off the image and
patch `$WORKDIR/xac_raw/boot.img` so the lockscreen PIN works from the first boot (G10):

```bash
cd "$WORKDIR/fw"
GSI_IMG=$(ls -1 "$WORKDIR"/fw/lineage-21.0-*-arm64_bvN.img | head -n1)
GSI_SPL=$(grep -a -m 1 -o 'ro.build.version.security_patch=[0-9-]*' "$GSI_IMG" | cut -d= -f2 | cut -d- -f1,2)
echo "Detected GSI SPL (YYYY-MM): $GSI_SPL"

cp "$WORKDIR/xac_raw/boot.img" "$WORKDIR/fw/boot.img"
./magiskboot unpack -h boot.img
sed -i "s/^os_patch_level=.*/os_patch_level=${GSI_SPL}/" header
./magiskboot repack boot.img      # outputs new-boot.img
```

Next, while the tablet is in TWRP, disable File-Based Encryption, **Format Data** first (so `/data` mounts
with full eMMC capacity rather than small RAM-backed `/tmp`), stage the images in `/data/`, and write
them directly with `dd`:

```bash
# 1. Disable FBE and Format Data so /data is mounted and writable
adb push "$WORKDIR/twrp/fbe_disabler_gta7lite.zip" /tmp/fbe.zip
adb shell twrp install /tmp/fbe.zip          # -> "Finished Disabling FBE"
adb shell twrp format data                   # -> Done (ignore any "failed to mount /system/root" notice)

# 2. Ensure /data is mounted and /system is unmounted
adb shell "mount /data 2>/dev/null || true; umount /system_root /system 2>/dev/null || true"

# 3. Push GSI + SPL-matched boot to /data and write directly to block devices
adb push "$GSI_IMG" /data/system.img
adb push "$WORKDIR/fw/new-boot.img" /data/boot.img
adb shell "dd if=/data/system.img of=/dev/block/mapper/system bs=4M conv=fsync && \
           dd if=/data/boot.img of=/dev/block/by-name/boot bs=4M conv=fsync && \
           rm -f /data/system.img /data/boot.img"

# 4. Verify /system_root mounts cleanly, Format Data one final time (G9), and boot
adb shell "mount /system_root && ls -l /system_root/system/build.prop && umount /system_root"
adb shell twrp format data
adb reboot
```
**First boot takes several minutes** (ART cache generation); success = a real **LineageOS boot animation**,
not a black screen. Because `boot` and `system` now share the same SPL, setting a lockscreen PIN works
normally.

### Phase 6 — First Boot, Setup & Aurora Store (Non-Google Path)
1. **Complete the setup wizard offline:** Skip Wi-Fi (and leave any SIM out) during initial setup to avoid
   first-boot setup crashes, then connect Wi-Fi once on the home screen.
2. **Protect TWRP:** In LineageOS settings/updater, keep **"Update Lineage recovery alongside the OS"**
   **off** (GSI OTAs are unsupported anyway, and enabling it overwrites TWRP).
3. **Enable USB debugging:** Open **Settings** → **About tablet** → tap **Build number** 7 times, then
   open **Settings** → **System** → **Developer options** and enable **USB debugging**.
4. **Install Aurora Store (for Play Store apps without Google Play Services):**
   Because `bvN` is vanilla (no Google account or Play Services), install **Aurora Store** from
   `$WORKDIR/apks/` to download and update Play Store apps anonymously:
   ```bash
   adb install "$WORKDIR"/apks/AuroraStore-*.apk
   ```
   Open **Aurora Store** on the tablet, grant storage/install permissions when prompted, and select
   **Anonymous** login (no Google account required).

### Optional — Google Apps (`bgN`) or microG
The build in Phase 5 is **vanilla (`bvN`, no Google)**. If you specifically want Google Play Services:

> ⚠️ **Do NOT flash a separate GApps zip (NikGapps/MindTheGapps) into `/system` via TWRP.** The GSI's
> `system` is read-only with `shared_blocks` deduplication; resizing or modifying `/system` post-flash
> is fragile. **Instead, flash a GApps-included GSI (`arm64_bgN`) at Phase 5.**

- In Phase 5, substitute `lineage-21.0-<date>-UNOFFICIAL-arm64_bgN-signed.img` (regular build, **NOT**
  `-vndklite`) for `arm64_bvN.img`. Everything else in Phases 4–5 (`magiskboot` SPL match + TWRP `dd`
  to `/dev/block/mapper/system`) is identical.
- **microG alternative:** If you only need FCM push notifications without full Google overhead, stay on
  vanilla `bvN` and install microG as user apps.

### End of Conversion
At this point the tablet is a clean, bootloader-unlocked, de-Googled **LineageOS 21** device with Aurora
Store ready for app deployment. Any further kiosk, network/APN, or MDM configuration is use-case–specific
and tracked separately.

Sections **2b** and **2c** below are **optional** device-specific enhancements (root and systemless
auto-brightness).

---

## 2b. Optional — Root with Magisk

Not required for anything above. Useful if you want the systemless auto-brightness module in **2c** or
hardware-level shell control.

> ⚠️ **Patch the SPL-MATCHED `new-boot.img` from Phase 5 — not the raw stock `boot.img`.** Magisk preserves
> the boot header, so the `os_patch_level` you set in Phase 5 carries through and the lockscreen keeps
> working (G10).

```bash
# 1) Install the Magisk app from $WORKDIR/apks/ and push Phase 5's SPL-matched boot:
adb install "$WORKDIR"/apks/Magisk-v*.apk
adb push "$WORKDIR/fw/new-boot.img" /sdcard/Download/
#    In the Magisk app on the tablet: Install → "Select and Patch a File" → pick new-boot.img
adb pull /sdcard/Download/magisk_patched-*.img "$WORKDIR/fw/magisk-boot.img"

# 2) Reboot to TWRP (works via adb on booted LineageOS — G5) and dd to boot:
adb reboot recovery
#    Once TWRP loads:
adb shell "mount /data 2>/dev/null || true"
adb push "$WORKDIR/fw/magisk-boot.img" /data/boot.img
adb shell "dd if=/data/boot.img of=/dev/block/by-name/boot bs=4M conv=fsync && rm -f /data/boot.img"
adb reboot
```
Verify: the Magisk app reports installed, and `adb shell su -c id` returns `uid=0`.

**This survives a LineageOS update** if you follow §3 — that flow pulls the *live* `boot` partition off
the device and only bumps its SPL, preserving Magisk.

---

## 2c. Optional — Magisk Tweaks

Small, systemless, individually toggleable modules in `/data/adb/modules` (nothing modifies `/system`,
which uses read-only `ext4` `shared_blocks` and SELinux xattrs).

### Adaptive Brightness — `gta7lite-autobrightness`
**Symptom:** No **"Adaptive brightness"** toggle in Settings → Display, even though the tablet has an AMS
`tsl2540` ambient light sensor (`adb shell dumpsys sensorservice`).

**Cause:** AOSP defaults `config_automatic_brightness_available` to `false`, and a GSI has no device
overlay to flip it on. Samsung's stock `/vendor/overlay/FrameworkResOverlay` already holds the factory
lux→backlight curve for this exact panel—flipping the boolean via a static Runtime Resource Overlay
(RRO) activates Samsung's own curve.

```bash
adb push "$WORKDIR/fw/gta7lite-autobrightness-v2.zip" /data/local/tmp/
adb shell su -c "magisk --install-module /data/local/tmp/gta7lite-autobrightness-v2.zip"
adb reboot
```

**Verify:**
```bash
adb shell dumpsys display | grep -o 'mAutoBrightnessAvailable= [a-z]*'   # must say: true
adb shell settings put system screen_brightness_mode 1                    # enable adaptive brightness
adb shell dumpsys display | grep -m1 mAmbientLux                          # live lux reading
```

---

## 3. Updating to a Newer LineageOS Build (Later)

No OTAs on GSIs (keep "Update Lineage recovery" **off** so TWRP stays intact). To update, boot into
TWRP via `adb reboot recovery` (no button combo needed once LineageOS is running — G5), pull the live
`boot` image so Magisk (if installed) is preserved, bump its SPL to match the new GSI, and `dd` both
partitions:

```bash
# 1) Reboot to TWRP and pull the current live boot image
adb reboot recovery
#    Wait for TWRP to load, then:
adb shell dd if=/dev/block/by-name/boot of=/tmp/boot-live.img
adb pull /tmp/boot-live.img "$WORKDIR/fw/boot-live.img"

# 2) Read the NEW GSI's SPL and patch boot-live.img
cd "$WORKDIR/fw"
NEW_GSI=$(ls -1 "$WORKDIR"/fw/lineage-21.0-<newdate>-*-arm64_bvN.img | head -n1)
NEW_SPL=$(grep -a -m 1 -o 'ro.build.version.security_patch=[0-9-]*' "$NEW_GSI" | cut -d= -f2 | cut -d- -f1,2)
echo "New GSI SPL: $NEW_SPL"

./magiskboot unpack -h boot-live.img
sed -i "s/^os_patch_level=.*/os_patch_level=${NEW_SPL}/" header
./magiskboot repack boot-live.img      # outputs new-boot.img

# 3) Write new system + SPL-matched boot via dd in TWRP
adb shell "mount /data 2>/dev/null || true; umount /system_root /system 2>/dev/null || true"
adb push "$NEW_GSI" /data/system.img
adb push "$WORKDIR/fw/new-boot.img" /data/boot.img
adb shell "dd if=/data/system.img of=/dev/block/mapper/system bs=4M conv=fsync && \
           dd if=/data/boot.img of=/dev/block/by-name/boot bs=4M conv=fsync && \
           rm -f /data/system.img /data/boot.img"

# 4) Wipe caches for a same-variant upgrade (or run `twrp format data` if switching bvN <-> bgN)
adb shell twrp wipe cache
adb shell twrp wipe dalvik
adb reboot
```

---

## 4. Troubleshooting

- **`mtkclient` exits `"Please disconnect… reconnect"` without writing:** Stale device on the USB bus
  (G1) or `ModemManager` grabbed the port. Unplug, force-off for 12 s, verify `lsusb` is clear, re-arm
  `mtk.py`, then plug in while holding **Vol-Up**.
- **Black screen / no Download Mode after partial cross-flash:** `lk`/`dtbo`/`tee1` mismatch or
  corrupted `vbmeta_vendor`. Re-run Phase 2's full 17-partition `mtk.py w` write using the matched
  `$WORKDIR/xac_raw/` set and `$WORKDIR/backup/rl_all/vbmeta_vendor.bin` (excluding `preloader`).
- **Combo boots to stock recovery instead of TWRP:** Either a normal Android boot overwrote TWRP (G6)
  or the two-stage combo missed its timing. Re-write `recovery` via `mtk.py` and repeat the two-stage
  combo (release at orange warning, tap **Power** once, immediately re-hold **Power + Vol-Up**).
- **TWRP prints `"failed to mount /system/root"` right after Format Data:** Harmless if `/system` was
  previously erased; clears automatically once `dd` writes the GSI image to `/dev/block/mapper/system`.
- **GSI bootloops (black screen after orange warning, no boot animation):** Either `-vndklite` was
  flashed instead of regular `arm64_bvN` (G8), or post-flash `twrp format data` was skipped (G9).
- **Set a PIN, reboot, and it loops on a blank screen:** `boot` `os_patch_level` ≠ `system` SPL (G10).
  Format Data in TWRP and re-run Phase 5's `magiskboot` SPL match + `dd` boot write.
- **Inspect crash logs from TWRP after a bootloop:** `adb pull /sys/fs/pstore/` (`console-ramoops-0`)
  or `adb shell cat /proc/last_kmsg` and grep for `fs_mgr`, `mount`, `avb`, or linker namespace errors.

---

## 5. Gate Checklist (Stop If Any Fails)

- **A — Feasibility:** Device current bootloader char ≤ target XAC char (`C`).
- **B — Backup:** Complete `mtkclient` backup (`$WORKDIR/backup/rl_all/` + `preloader_boot1.bin`) exists
  off-device before **any** write.
- **C — Cross-flash:** Full 17-partition matched XAC set written via `mtkclient` (`preloader` excluded)
  and `userdata,metadata` erased.
- **D — Unlock & AVB:** `seccfg unlock` succeeded and `da vbmeta 3` patched genuine `vbmeta` in-place
  (`verifiedbootstate=orange`, no red-state halt).
- **E — TWRP:** `adb devices` shows `recovery` (`twrp_gta7lite`).
- **F — GSI & Aurora:** Device boots to LineageOS 21 animation, reaches setup, and installs Aurora
  Store cleanly.
- **G — Lockscreen:** A PIN set in Settings survives a reboot (verifies `boot` and `system` SPL match).

> ⚠️ **Security note — `/data` is NOT encrypted.** `fbe_disabler` (Phase 5) removes File-Based Encryption
> so the GSI can boot, leaving `/data` unencrypted at rest. A lockscreen PIN gates the running UI, but
> anyone with physical access to TWRP or BROM can read `/data`. Fine for a kiosk or dedicated device;
> avoid storing sensitive personal credentials without app-level encryption.
