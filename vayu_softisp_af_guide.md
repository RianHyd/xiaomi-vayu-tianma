# Xiaomi POCO X3 Pro (`xiaomi-vayu`) — libcamera SoftISP Continuous Autofocus (`99990.8.0-r6`)

End-to-end closed-loop **Continuous Autofocus (AF)** on mainline Linux (`7.4.0-rc4-sm8150`, Nura / postmarketOS `systemd-edge`, Phosh + GNOME Snapshot) for the **48 MP IMX582 main rear camera** paired with the **Dongwoon DW9800 VCM** actuator.

> **Hardware note:** Only the 48 MP IMX582 main rear camera has a VCM lens actuator. The 8 MP ultrawide (OV8856), 2 MP macro (Hi-259), and 20 MP front (S5K3T2) cameras are fixed-focus in hardware.

## Prerequisites

1. **Kernel DW9800 VCM support** (`CONFIG_VIDEO_DW9807_VCM=m`) with `cam_vaf_rear` (2.8 V fixed regulator on TLMM GPIO 24) and `lens-focus = <&imx582_vcm>` on `imx582`, so `dw9807 3-000c` probes cleanly (`focus_absolute` range `0..1023`).
2. **Expanded CMA pool** (`cma=192M` in `/etc/kernel-cmdline.d/90-vayu-cma.conf` + `sudo mkinitfs`) to prevent `Could not play camera stream` DMA-heap allocation failures.

## What Changed in `libcamera-99990.8.0-r6`

Built on top of `hehcker/pmaports-vayu-overlay`'s `libcamera` `v0.8.0` package (preserving all 6 `vayu` camera patches, 14 SoftISP tuning YAMLs, and IPA `.sign` re-signing):

1. **Upstream SoftISP AF v4 (17-patch series)** by Milan Zamazal ([Patchwork `v4,01/17`](https://patchwork.libcamera.org/patch/29197/)):
   - Computes real-time contrast variance statistics in `SwStatsCpu` and drives `V4L2_CID_FOCUS_ABSOLUTE` on `dw9807` via `AfAlgorithmBase` (coarse scan → fine scan → lock).
   - Rebased two `src/ipa/softisp/softisp.cpp` hunks to match `libcamera v0.8.0`'s 4-argument `agc::prepareControls(...)` call.
2. **Default `ControlInfo` fix for GNOME Snapshot / PipeWire**:
   - In `AfAlgorithmBase::init()`, updated `ControlInfo` defaults from index `0` (`AfModeManual` / `AfPauseImmediate` / `AfTriggerStart`) to:
     - `controls::AfMode` → `controls::AfModeContinuous`
     - `controls::AfPause` → `controls::AfPauseResume`
     - `controls::AfTrigger` → `controls::AfTriggerCancel`
   - Without this fix, PipeWire (`spa-libcamera`) and GNOME Snapshot initialize controls with `AfModeManual`, keeping AF idle.
3. **Handheld focus stability (`afOutOfFocusTolerance`)**:
   - Raised `AfAlgorithmBase::afOutOfFocusTolerance()` from `0.1` (10%) to **`0.25` (25%)** in `src/ipa/libipa/af.cpp`. Normal SoftISP noise/auto-exposure fluctuates ~10–17% frame-to-frame even when stationary, which caused `0.1` to repeatedly trigger `afReset()` back to `0`. At `0.25`, focus stays steady handheld while still refocusing smoothly when the subject distance changes.
4. **Enabled `Af` in `imx582.yaml`**:
   - Added `  - Af:` under `algorithms:` in `imx582.yaml` (the upstream v4 series only enabled it in `uncalibrated.yaml`).
5. **Build options**:
   - Kept `options="!strip !check !pmb:crossdirect"` to avoid Alpine edge `crossdirect` `cc1` (`posix_spawnp: No such file or directory`) errors, with `-Dqcam=disabled -Ddocumentation=disabled`.

## Installing the Prebuilt Packages on `xiaomi-vayu`

Download the `.apk` files from the GitHub Release (`libcamera`, `libcamera-ipa`, `libcamera-gstreamer`, `libcamera-tools`, `libcamera-v4l2`) to `/tmp/` on the phone, then install and restart PipeWire/WirePlumber:

```sh
sudo apk add --allow-untrusted /tmp/libcamera*-99990.8.0-r6.apk
systemctl --user restart pipewire wireplumber
```

## Verification

### 1. Check Exposed AF Controls on IMX582

```sh
cam -c 1 --list-controls | grep -A 4 -E "AfMode|AfPause|AfTrigger|LensPosition"
```

Expected output:
- `libcamera::AfMode`: `Continuous (2) [default]`
- `libcamera::AfPause`: `Resume (2) [default]`
- `libcamera::AfTrigger`: `Start (0)`, `Cancel (1)`
- `libcamera::LensPosition`: `[0.000000..32.000000]`

### 2. Monitor Live Lens Movement in GNOME Snapshot

Open **GNOME Snapshot**, switch to the **main 48 MP rear camera (IMX582)**, and watch `focus_absolute` while moving between near (~20 cm) and far subjects:

```sh
VCM=$(grep -l "dw9807" /sys/class/video4linux/v4l-subdev*/name | head -n1 | sed 's|/sys/class/video4linux/\([^/]*\)/name|/dev/\1|')
for i in $(seq 1 40); do
  echo "$(date +%H:%M:%S) $(v4l2-ctl -d "$VCM" --get-ctrl=focus_absolute)"
  sleep 0.5
done
```

Verified coarse + fine scan progression on `xiaomi-vayu`:
`0 → 90 → 210 → 330 → 450 → 570 (coarse) → 528 → 531 → 535 → 539 → 543 (fine lock)`.

## Known Behavior & Notes

- **Brief click/movement on reboot**: Normal for the DW9800 VCM actuator when `cam_vaf_rear` (2.8 V) powers down and re-initializes during driver probe.
- **If Snapshot shows `Could not play camera stream`**: Run `systemctl --user restart pipewire wireplumber` to clear any stale `msm_csid0` media link (`Resource busy`).
- **Credits**: SoftISP AF v4 patch series by Milan Zamazal (libcamera upstream), `xiaomi-vayu` overlay base by `hehcker`.