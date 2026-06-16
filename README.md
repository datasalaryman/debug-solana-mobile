# Seeker Wi-Fi / Connectivity Subsystem Recovery Log

This repo documents a session working to restore Wi-Fi on a Solana Seeker (Android 15 → 16) after the Wi-Fi vendor HAL failed and the device could not connect to any network to receive updates.

## a) The issue

- **Device:** Solana Mobile Inc. Seeker
- **Serial:** `SM02G40619138659`
- **Initial system:** Android 15 (`AP3A.251025.110.A2`)
- **Initial vendor:** Android 14 (`UP1A.251025.110`)
- **Symptom:** Wi-Fi cannot be enabled. The toggle is accepted by Android, but the Wi-Fi state remains `disabled`. The Wi-Fi vendor HAL (`android.hardware.wifi-service-lazy`) cannot load the Wi-Fi driver.
- **Core error (repeated on every attempt):**
  - `Failed to write driver state control param: I/O error`
  - `Failed to load WiFi driver`
  - `Failed to initialize firmware mode controller`
  - `Wifi HAL start failed`
  - `ServiceSpecificException: (code 9)`
- **Additional symptom:** The Bluetooth transport also fails (`Can't open /dev/stpbt (I/O error)`), and the modem property is stuck at `exception`.
- **Consequence:** The device had no internet access (Wi-Fi broken, no cellular data configured), so the normal OTA path would not work because the updater requires internet to check/download.

## b) Steps taken to resolve the issue

### 1. Diagnosis via ADB

- Verified physical device identity:
  - `Manufacturer: Solana Mobile Inc.`
  - `Model: Seeker`
  - `Codename: seeker`
  - `Serial: SM02G40619138659`
- Verified bootloader lock state (`ro.boot.flash.locked=1`) and verified boot (`green`).
- Confirmed Wi-Fi state mismatch:
  - `cmd wifi status` → `Wifi is disabled`
  - `settings get global wifi_on` → `1`
- Inspected `dumpsys wifi` and found `WifiNative: Vendor HAL died` and `Failed to start Hal`.

### 2. Attempted standard Wi-Fi toggles

- `adb shell cmd wifi set-wifi-enabled enabled`
- `adb shell svc wifi enable`
- `adb shell cmd wifi set-wifi-enabled disabled` followed by `enabled`
- Android network reset (`factoryReset`) via Settings

**Result:** None changed the outcome. The error always returned to the HAL driver load failure.

### 3. Enabled reverse tethering for internet access

- Installed `gnirehtet` via Homebrew.
- Started reverse tethering:
  ```bash
  gnirehtet run SM02G40619138659
  ```
- The device displayed a VPN prompt, which was accepted.
- Verified the VPN was active by checking the Android UI (`VPN on` in the status bar) and the gnirehtet relay logs.

**Result:** The device could now reach the internet over USB from the Mac, enabling OTA checks.

### 4. Navigated the Setup Wizard

- The device was stuck at a Setup Wizard screen (`Connect to mobile network`).
- Tapped the `Skip` button so the device could proceed to the home screen and updater UIs.

### 5. Found and opened the official Android System Update UI

- Discovered the system update activity via `pm query-activities`:
  - `com.google.android.gms/.update.SystemUpdateActivity`
- Launched it via the `SYSTEM_UPDATE_SETTINGS` intent:
  ```bash
  adb shell am start -a android.settings.SYSTEM_UPDATE_SETTINGS
  ```

### 6. Installed the official OTA

- The updater found the official update: **Mar. 2026 security patch update**, size **1.65 GB**.
- The update was paused because it detected a cellular/metered network. The UI displayed a `Resume` button.
- Tapped `Resume`, then accepted the `Use cellular` confirmation.
- The OTA download started, then briefly showed a `Couldn't download` error (HTTP 503 after a few bytes). The `Retry download` button was tapped.
- The retry succeeded. The update went through the full Google Play Services update flow:
  - `streaming-download`
  - `streaming-process-package`
  - `ab-update-prep`
  - `streaming-apply`
- The `update_engine` applied the payload. It updated multiple partitions including `connsys_wifi`.
- During finalization, the Google Play services UI repeatedly showed `Google Play services isn't responding` with `Close app` / `Wait` buttons. To avoid killing the updater process, the `Wait` button was repeatedly pressed.
- The device rebooted automatically.

**Result:** The OTA installed successfully.
- Post-OTA system: `Android 16 / BP2A.260327.800.A3`
- Post-OTA vendor: `Android 14 / UP1A.260327.800 / mp1V12119`

### 7. Post-OTA Wi-Fi retries

- Re-tested Wi-Fi immediately after reboot.
- Retried `svc wifi enable`, `cmd wifi set-wifi-enabled enabled`, and a full clean reboot.
- Attempted recovery by disabling Bluetooth, then retrying Wi-Fi.
- Attempted an airplane-mode cycle via the supported `cmd connectivity` path.
- Attempted enabling verbose Wi-Fi logging and retrying.

**Result:** The same exact failure persisted.
- `Failed to write driver state control param: I/O error`
- `Failed to load WiFi driver`
- `Wifi HAL start failed`
- `ServiceSpecificException: (code 9)`

## c) Remaining steps / next actions

The remaining issue is documented in detail in `ISSUE.md`. In summary:

1. **The Wi-Fi failure is below the Android framework.** It is a vendor HAL / driver / connectivity subsystem failure. The official OTA updated the firmware, but the driver still cannot load.
2. **Bluetooth and modem also show I/O errors.** This points to a shared MediaTek connectivity subsystem failure, not a simple Wi-Fi settings bug.
3. **Safe software remedies are exhausted.** The device has been factory reset (network reset), fully rebooted, OTA updated, and had its radios cycled.

**Recommended next steps for anyone encountering this:**

1. **Contact Solana Mobile support** (or the device seller) with the log evidence and device serial. The evidence points to a hardware-level or vendor firmware-level connectivity failure.
2. **Request an RMA or authorized service repair.** The device is bootloader-locked and verified, so only official signed firmware or authorized service can safely reflash the connectivity subsystem.
3. **Do not attempt:**
   - Flashing generic MediaTek factory images.
   - Flashing a generic `vendor.img`.
   - Erasing or rewriting NVRAM/calibration/connectivity partitions.
   - Any action that could invalidate bootloader lock or verified boot.

**If a future official OTA is released** that specifically addresses MediaTek connectivity firmware, the same `SystemUpdateActivity` path (or `adb sideload` in recovery) should be the way to install it.

---

**Files in this repo**

- `ISSUE.md` — Detailed diagnosis of the remaining unresolved connectivity failure.
- `README.md` — This file: the full history of what was done and why.
