# Xiaomi POCO X3 Pro (`xiaomi-vayu`, Tianma Panel) — Nura / postmarketOS Build & Bug-Fix Guide

End-to-end documentation for building, flashing, and configuring **postmarketOS (Nura)** (`systemd-edge`, Phosh, Linux `7.4.0-rc4-sm8150`) on the **Xiaomi POCO X3 Pro (`xiaomi-vayu`)** with the **Tianma** display panel, using [hehcker/pmaports-vayu-overlay](https://www.google.com/search?q=https://github.com/hehcker/pmaports-vayu-overlay) and community-tested kernel/userspace fixes.

## Table of Contents

1. [Device Verification (Panel Check)](https://www.google.com/search?q=%231-device-verification-panel-check)

2. [Host PC Setup & Overlay Integration](https://www.google.com/search?q=%232-host-pc-setup--overlay-integration)

3. [Building Packages & Images](https://www.google.com/search?q=%233-building-packages--images)

4. [Flashing via `fastbootd`](https://www.google.com/search?q=%234-flashing-via-fastbootd)

5. [Post-Install Fixes & Daily-Driver Configuration](https://www.google.com/search?q=%235-post-install-fixes--daily-driver-configuration)

   * [5.1 Cellular Modem & SIM Slot](https://www.google.com/search?q=%2351-cellular-modem--sim-slot)

   * [5.2 Waydroid & SLPI Sensors](https://www.google.com/search?q=%2352-waydroid--slpi-sensors)

   * [5.3 Camera Color Tuning & CMA Stream Fix](https://www.google.com/search?q=%2353-camera-color-tuning--cma-stream-fix)

   * [5.4 Main Camera VCM Autofocus Hardware (`DW9800`) Bringup](https://www.google.com/search?q=%2354-main-camera-vcm-autofocus-hardware-dw9800-bringup)

   * [5.5 Internal Top Microphone (`ADC3`) via ALSA UCM2](https://www.google.com/search?q=%2355-internal-top-microphone-adc3-via-alsa-ucm2)

   * [5.6 Phosh Touch Gestures (`lisgd`, `wlrctl`, OSK, Rofi)](https://www.google.com/search?q=%2356-phosh-touch-gestures-lisgd-wlrctl-osk-rofi)

   * [5.7 Standby Drain & Power Tweaks](https://www.google.com/search?q=%2357-standby-drain--power-tweaks)

   * [5.8 Camera Flash Torch Workaround](https://www.google.com/search?q=%2358-camera-flash-torch-workaround)

6. [Known Upstream Limitations](https://www.google.com/search?q=%236-known-upstream-limitations)

## 1. Device Verification (Panel Check)

Per the [Xiaomi POCO X3 Pro (`xiaomi-vayu`) — Nura Wiki](https://wiki.nura.eco/wiki/Xiaomi_POCO_X3_Pro_\(xiaomi-vayu\)), `vayu` ships with either a **Tianma** (`dsi_j20s_36_02_0a_video_display`) or **Huaxing** (`dsi_j20s_42_02_0b_video_display`) panel. Verify your panel on Android before flashing:

```
adb shell cat /proc/cmdline

```

Look for `dsi_j20s_36_02_0a_video_display` (**Tianma**) before selecting the kernel/DTB variant in `pmbootstrap init`.

## 2. Host PC Setup & Overlay Integration

Follow the [pmbootstrap Usage Docs](https://docs.nura.eco/pmbootstrap/main/usage.html) to install `pmbootstrap` (`v3.12.1+` recommended, e.g. at `~/.local/bin/pmbootstrap`).

1. Initialize `pmbootstrap`:

   ```
   ~/.local/bin/pmbootstrap init
   
   ```

   * **Channel:** `systemd-edge`

   * **Vendor / Device:** `xiaomi` / `vayu` (select the `tianma` kernel variant)

   * **UI:** `phosh`

2. Apply the [hehcker/pmaports-vayu-overlay](https://www.google.com/search?q=https://github.com/hehcker/pmaports-vayu-overlay) files into your local `pmaports` tree (`~/.local/var/pmbootstrap/cache_git/pmaports/`).

3. **Fix `crossdirect` `cc1` errors on `temp/*` packages:**
   Packages under `temp/` can fail during cross-compilation (`cc1: posix_spawnp: No such file or directory`; see [Cross Compiling Docs](https://docs.nura.eco/pmbootstrap/main/cross_compiling.html)). Add `!pmb:crossdirect` to `options="..."` in the `APKBUILD` of packages in `temp/` (such as `callaudiod`, `iio-sensor-proxy`, `libcamera`, `modemmanager`, `qcom-va-driver`, `waydroid-sensors`).

## 3. Building Packages & Images

### Important Build Notes

* **Always force-build `firmware-xiaomi-vayu`:**

  ```
  ~/.local/bin/pmbootstrap build --arch=aarch64 --force firmware-xiaomi-vayu
  
  ```

  If omitted, `pmbootstrap` may pull upstream `3-r0` from mirrors instead of your overlay build, resulting in missing `ipa_fws.mbn` (modem) and `slpi.mbn` (SLPI sensors).

* **Build remaining overlay packages:**

  ```
  ~/.local/bin/pmbootstrap build --arch=aarch64 --force \
    linux-postmarketos-qcom-sm8150 device-xiaomi-vayu \
    callaudiod iio-sensor-proxy modemmanager qcom-va-driver waydroid-sensors
  
  ```

* **Optional `libcamera` build tip (skipping heavy Qt6 deps):**
  `temp/libcamera/APKBUILD` pulls `qt6-qtbase-dev` and `qt6-qttools-dev` solely for the `qcam` demo app. On slower connections, `qt6-qtdeclarative-dev` (\~100 MB) can fail with extraction `I/O error`. You can disable `qcam` cleanly without affecting GNOME Snapshot or PipeWire:

  ```
  APKBUILD="$HOME/.local/var/pmbootstrap/cache_git/pmaports/temp/libcamera/APKBUILD"
  sed -i.bak \
    -e '/^\tqt6-qtbase-dev$/d' \
    -e '/^\tqt6-qttools-dev$/d' \
    -e '/^\tqcam$/d' \
    -e '/install.*qcam\.desktop/d' \
    -e 's|-Ddocumentation=disabled|-Ddocumentation=disabled -Dqcam=disabled|' \
    "$APKBUILD"
  
  rm -f ~/.local/var/pmbootstrap/cache_apk_aarch64/qt6-qtdeclarative-dev-*.apk
  ~/.local/bin/pmbootstrap build --arch=aarch64 --force --lax libcamera
  
  ```

* **Generate the installation image:**

  ```
  ~/.local/bin/pmbootstrap install
  
  ```

  *(If `losetup --json --list` or `mkfs.ext4 /dev/installp2` fails on the host, run `sudo modprobe loop` and `~/.local/bin/pmbootstrap shutdown`, then retry.)*

## 4. Flashing via `fastbootd`

`xiaomi-vayu` requires flashing from **`fastbootd`** (userspace fastboot), not the bootloader's fastboot mode ([Nura Wiki](https://wiki.nura.eco/wiki/Xiaomi_POCO_X3_Pro_\(xiaomi-vayu\))).

1. From bootloader fastboot, disable verity/verification on `vbmeta`, erase `dtbo`, and enter `fastbootd`:

   ```
   fastboot flash --disable-verity --disable-verification vbmeta vbmeta.img
   # (or with --flags 3 if using a blank/stock vbmeta)
   fastboot erase dtbo
   fastboot reboot fastboot
   
   ```

2. Verify you are in `fastbootd`:

   ```
   fastboot getvar is-userspace
   # Expected: is-userspace: yes
   
   ```

3. Flash `boot` and `userdata` (`rootfs`) via `pmbootstrap` or `fastboot`:

   ```
   ~/.local/bin/pmbootstrap flasher flash_kernel
   ~/.local/bin/pmbootstrap flasher flash_rootfs
   fastboot reboot
   
   ```

> **Important:** Unplug the USB cable when rebooting the phone. Booting with USB attached causes the bootloader to inject `androidboot.mode=charger` into `/proc/cmdline`, which breaks Waydroid startup.

## 5. Post-Install Fixes & Daily-Driver Configuration

### 5.1 Cellular Modem & SIM Slot

`vayu` supports one active SIM slot at a time (requires reboot after switching):

```
sudo vayu-sim-slot set 2   # Use 1 or 2 depending on your physical SIM tray slot

```

Reboot (with USB unplugged), then configure your carrier APN in GNOME Settings or `nmcli` (e.g. `apn internet`).

### 5.2 Waydroid & SLPI Sensors

Ensure the overlay's `firmware-xiaomi-vayu` (with `slpi.mbn`) and patched `waydroid-sensors` (`99990.2.0-r3`) are installed so `/dev/fastrpc-sdsp` and `monitor-sensor` report accelerometer, light, proximity, and compass data. Always boot the phone **without USB connected** before starting Waydroid so `/proc/cmdline` does not contain `androidboot.mode=charger`.

### 5.3 Camera Color Tuning & CMA Stream Fix

Out of the box, `libcamera-99990.8.0-r1` lacks sensor tuning files, producing dark/greenish images. Upgrading to **`libcamera-99990.8.0-r3`** + **`libcamera-ipa-99990.8.0-r3`** adds `imx582.yaml`, `ov8856.yaml`, `s5k3t2.yaml`, and `hi259.yaml`, fixing colors—but GNOME Snapshot may then fail with **`Could not play camera stream`**.

**Root Cause:**
`xiaomi-vayu` has a **48 MB** CMA pool (`CmaTotal: 49152 kB`). When CMA fragments (largest contiguous block \~`1559 pages` / 6.1 MB), default SoftISP `1920x1080 XRGB8888` output (`2025 pages` / 7.9 MB) fails with `-16` (`-EBUSY`) on `frame-3`:

```
ERROR DmaBufAllocator dma_buf_allocator.cpp:173 dma-heap allocation failure for frame-3
cma: __cma_alloc_frozen: reserved: alloc failed, req-size: 2025 pages, ret: -16

```

**Userspace Fix (using patch `0001` built into `r3`):**
Place sensor overrides in `/etc/libcamera/ipa/softisp/` (searched before `/usr/share/libcamera/ipa/softisp/`) limiting output to `1280x720` (`900 pages` per frame):

* **Gotcha 1:** The patch C++ code has a key-name typo: **`max_output_heigth`** (not `height`).

* **Gotcha 2:** The shipped `.yaml` files end with the YAML document-end marker `...`. The `options:` block **must** be inserted **before** `...`, otherwise `YamlParser` ignores it.

```
sudo python3 - << 'EOF'
from pathlib import Path

for sensor in ["imx582", "ov8856", "s5k3t2", "hi259"]:
    src = Path(f"/usr/share/libcamera/ipa/softisp/{sensor}.yaml").read_text()
    dst_dir = Path("/etc/libcamera/ipa/softisp")
    dst_dir.mkdir(parents=True, exist_ok=True)
    block = "options:\n  max_output_width: 1280\n  max_output_heigth: 720\n"
    if "\n..." in src:
        out = src.replace("\n...", "\n" + block + "...", 1)
    else:
        out = src.rstrip() + "\n" + block
    (dst_dir / f"{sensor}.yaml").write_text(out)
EOF

systemctl --user restart wireplumber pipewire

```

### 5.4 Main Camera VCM Autofocus Hardware (`DW9800`) Bringup

Both Ofilm and Sunny IMX582 camera modules on `xiaomi-vayu` use the **Dongwoon DW9800** VCM actuator (`vayu_imx582_dw9800_ofilm`) at I2C address **`0x0c`** on `&cci0_i2c1`, which is register-compatible with the mainline [`drivers/media/i2c/dw9807-vcm.c`](https://github.com/torvalds/linux/blob/master/drivers/media/i2c/dw9807-vcm.c) driver (`CONFIG_VIDEO_DW9807_VCM`).

**Key hardware finding from downstream FDT (`vayu-fdt.dts`):**
The VCM is powered by a dedicated GPIO-switched 2.8 V fixed regulator (`cam_vaf_rear`) controlled by **TLMM GPIO 24** (`enable-active-high`) fed from `vreg_bob`. Because mainline `dw9807-vcm.c` does not manage a `vdd` regulator by default, two kernel patches are required (included in `overlay/device/testing/linux-postmarketos-qcom-sm8150/`):

1. **Enable `CONFIG_VIDEO_DW9807_VCM=m`** in `config-postmarketos-qcom-sm8150.aarch64`.

2. **DTS patch (`0001-arm64-dts-qcom-sm8150-vayu-add-imx582-dw9800-vcm.patch`):**

   * Adds `cam_vaf_rear` (`regulator-fixed`, 2.8 V, `gpio = <&tlmm 24 GPIO_ACTIVE_HIGH>`, `vin-supply = <&vreg_bob>`).

   * Adds `imx582_vcm: vcm@c` (`compatible = "dongwoon,dw9807-vcm"`, `reg = <0x0c>`, `vdd-supply = <&cam_vaf_rear>`) under `&cci0_i2c1`.

   * Links `camera@10` (`imx582`) via `lens-focus = <&imx582_vcm>;`.

3. **Driver patch (`0002-media-i2c-dw9807-vcm-add-vdd-regulator-support.patch`):**

   * Adds `devm_regulator_get_optional(&client->dev, "vdd")` with `regulator_enable()` (+ 10 ms settle delay) in `probe`/`resume` and `regulator_disable()` in `suspend`/`remove`.

**Verification (physical lens movement while camera is open):**

```
SUBDEV="/dev/$(basename $(dirname $(grep -l dw9807 /sys/class/video4linux/v4l-subdev*/name)))"
v4l2-ctl -d "$SUBDEV" --set-ctrl=focus_absolute=800   # near / macro
v4l2-ctl -d "$SUBDEV" --set-ctrl=focus_absolute=400                 # mid
v4l2-ctl -d "$SUBDEV" --set-ctrl=focus_absolute=100   # far / infinity

```

> **Status:** Physical lens focus control (`V4L2_CID_FOCUS_ABSOLUTE`, 0–1023) is verified working. Fully automated contrast-based autofocus inside `libcamera` SoftISP is waiting on upstream completion of [libcamera SoftISP AF patches (#28731)](https://patchwork.libcamera.org/patch/28731/).

### 5.5 Internal Top Microphone (`ADC3`) via ALSA UCM2

Even though [STATUS.md](https://www.google.com/search?q=https://github.com/hehcker/pmaports-vayu-overlay/blob/main/STATUS.md) lists the Internal Top Mic as non-working, `/proc/device-tree/sound/audio-routing` already maps `AMIC3 -> MIC BIAS3` (2.7 V) and `ADC3` is physically connected.

Back up `/usr/share/alsa/ucm2/Xiaomi/vayu/HiFi.conf` and add `SectionDevice."Mic2"` (`CapturePriority 150` so `Mic` at `200` remains default):

```
sudo python3 - << 'EOF'
from pathlib import Path

p = Path('/usr/share/alsa/ucm2/Xiaomi/vayu/HiFi.conf')
bak = p.with_suffix('.conf.bak')
if not bak.exists():
    bak.write_text(p.read_text())

txt = p.read_text()
if 'SectionDevice."Mic2"' not in txt:
    txt = txt.replace('ConflictingDevice [ "Headset" ]', 'ConflictingDevice [ "Headset" "Mic2" ]', 1)
    txt = txt.replace('ConflictingDevice [ "Mic" ]', 'ConflictingDevice [ "Mic" "Mic2" ]', 1)
    txt += '''
SectionDevice."Mic2" {
    Comment "Internal Top Microphone"

    ConflictingDevice [ "Mic" "Headset" ]

    EnableSequence [
        cset "name='AMIC MUX7' ADC3"
        cset "name='ADC3 Volume' 12"
        cset "name='DEC7 Volume' 84"
    ]

    DisableSequence [
        cset "name='AMIC MUX7' ADC1"
    ]

    Value {
        CapturePriority 150
        CapturePCM "hw:${CardId},1"    # MultiMedia2
        CaptureChannels 1
    }
}
'''
    p.write_text(txt)
EOF

# Note: Audio on Phosh here is served by PulseAudio (while PipeWire handles cameras)
pulseaudio -k && sleep 1 && pulseaudio --start

```

Verify with `alsaucm -c hw:0 set _verb HiFi list _devices` and select **Internal Top Microphone** in **Settings → Sound → Input**.

### 5.6 Phosh Touch Gestures (`lisgd`, `wlrctl`, OSK, Rofi)

When using [vacuumbeef/phosh-overlay-gestures](https://github.com/vacuumbeef/phosh-overlay-gestures) with `lisgd` ([manpage](https://manpages.ubuntu.com/manpages/noble/man1/lisgd.1.html)) on `/dev/input/event4` (`NVTCapacitiveTouchScreen`), three Alpine/Phosh fixes are needed:

1. **Rofi OSK toggle (`/usr/local/bin/phosh-overlay-rofi-toggle.sh`):**
   BusyBox `ps` puts the PID in column `$1` (not `$2`), and `DBUS_SESSION_BUS_ADDRESS` must be exported for `busctl` ([phosh-osk-stevia manpage](https://manpages.ubuntu.com/manpages/tenacious/man1/phosh-osk-stevia.1.html)) to toggle `sm.puri.OSK0`.

2. **App switching & closing via [`wlrctl`](https://pkgs.alpinelinux.org/packages?name=wlrctl&branch=v3.22):**
   `phoc` forwards virtual-keyboard `wtype` chords (`Alt+Tab`, `Alt+F4`) to the active window instead of treating them as compositor shortcuts. Install `wlrctl` (`sudo apk add wlrctl`) and use `wlrctl toplevel focus` / `wlrctl toplevel close state:active` instead, binding both `B`/`BR` and `B`/`BL` edges for bottom swipes.

3. **Rofi touch input note:**
   `rofi-2.0.0` does not support Wayland touchscreen events ([Rofi Issue #2208](https://github.com/davatorium/rofi/issues/2208)), so navigation uses the on-screen keyboard (switching to Phosh's **Terminal** layout exposes `Esc`, `Ctrl`, `Alt`, and arrow keys).

### 5.7 Standby Drain & Power Tweaks

`/sys/kernel/debug/qcom_stats/*` shows `modem`, `slpi`, `slpi_island`, `adsp`, and `cdsp` all enter sleep, while `aosd`, `cxsd`, and `ddr` remain at `Count: 0` (mainline `sm8150` kernel limitation). To reduce daily standby drain in userspace:

```
# Reduce battery auto-suspend timeout from 15 minutes (900s) to 60 seconds
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-battery-timeout 60

# Disable unused desktop services
sudo systemctl disable --now cups.service cups.socket avahi-daemon.service avahi-daemon.socket

```

### 5.8 Camera Flash Torch Workaround

`/sys/class/leds/white:flash/brightness` is writable by group `feedbackd` (which the default user belongs to), so you can toggle the LED as a continuous torch without `sudo` while taking photos in [GNOME Snapshot](https://github.com/GNOME/snapshot/blob/main/TROUBLESHOOTING.md):

```
#!/bin/sh
LED="/sys/class/leds/white:flash/brightness"
MAX="$(cat /sys/class/leds/white:flash/max_brightness 2>/dev/null || echo 255)"
CUR="$(cat "$LED" 2>/dev/null || echo 0)"
if [ "$CUR" -gt 0 ]; then echo 0 > "$LED"; else echo "$MAX" > "$LED"; fi

```

To allow third-party camera apps to access `flash_strobe` and `flash_brightness` as group `feedbackd`, add `/etc/udev/rules.d/90-vayu-flash.rules`:

```
SUBSYSTEM=="leds", KERNEL=="white:flash", RUN+="/bin/chgrp feedbackd /sys%p/brightness /sys%p/flash_brightness /sys%p/flash_strobe /sys%p/flash_timeout", RUN+="/bin/chmod 0664 /sys%p/brightness /sys%p/flash_brightness /sys%p/flash_strobe /sys%p/flash_timeout"

```

## 6. Known Upstream Limitations

* **Camera:** Physical DW9800 VCM lens movement works via `V4L2_CID_FOCUS_ABSOLUTE`, but automated SoftISP autofocus is still pending upstream `libcamera` ([Patch #28731](https://patchwork.libcamera.org/patch/28731/)); no synchronized camera flash strobe in Snapshot (torch workaround works); no digital zoom in GNOME Snapshot; camera does not open inside Waydroid (Waydroid requires V4L2 HAL, incompatible with `qcom-camss` + `libcamera` SoftISP; see [Waydroid Discussion #1360](https://github.com/waydroid/waydroid/discussions/1360)).

* **GPS:** Requires an active SIM card for accurate lock.

* **Power / Charging:** `aosd`/`cxsd`/`ddr` sleep states remain `0` (`s2idle` only), battery percentage may be slightly inaccurate, and charging caps around 10W.

* **Hardware:** Fingerprint scanner is unsupported; microSD (`mmc0`) can fail initialization with `ADMA Err: 0x00000003` / `error -110` (USB-C OTG card readers work).