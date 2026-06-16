Wi-Fi / Vendor Connectivity HAL Failure on Solana Seeker

Summary

The device Wi-Fi cannot be enabled. The failure is consistently reproduced at the Android vendor HAL / driver level, not the framework level. After installing the official March 2026 OTA (which updated the system to Android 16), the issue remains identical.

Exact symptoms

- `cmd wifi status` returns `Wifi is disabled` and `Wifi scanning is always available`.
- `settings get global wifi_on` is `1`.
- Wi-Fi enable commands (`svc wifi enable`, `cmd wifi set-wifi-enabled enabled`) are accepted by the system, but the Wi-Fi state stays disabled.
- The system has tried automatic recovery (`WifiSelfRecovery`) multiple times, but every attempt ends with `WifiNative Failure`.

Root cause (from logs)

The Wi-Fi vendor HAL service (`android.hardware.wifi-service-lazy`) reports the same low-level failure every time:

- `Failed to write driver state control param: I/O error`
- `Failed to load WiFi driver`
- `Failed to initialize firmware mode controller`
- `Wifi HAL start failed`
- `WifiHalAidlImpl: start failed with service-specific exception: android.os.ServiceSpecificException: (code 9)`

This is not a settings or app-level problem. The driver itself cannot be started by the HAL.

Additional subsystem failure

The Bluetooth transport also fails with a similar I/O error:

- `[BT] init_uart: Can't open /dev/stpbt (I/O error), errno[5]`

The modem property (`vendor.mtk.md1.status`) is stuck at `exception` after every boot.

This indicates a shared MediaTek connectivity subsystem failure (Wi-Fi, Bluetooth, and modem), rather than a Wi-Fi-only software issue.

What has already been tried and failed

1. Multiple Wi-Fi enable commands via `svc` and `cmd wifi`.
2. Android network reset (`WifiService: factoryReset`).
3. Restarting Wi-Fi subsystem via `set-wifi-enabled` toggles.
4. Disabling Bluetooth, then retrying Wi-Fi.
5. Enabling verbose Wi-Fi logging and retrying.
6. A full clean reboot after the OTA.
7. Cycling airplane mode via `cmd connectivity airplane-mode`.

What the OTA did change

- The official OTA (Google Play Services / `SystemUpdateActivity`) installed successfully.
- Post-OTA system build: `solanamobile/seeker/seeker:16/BP2A.260327.800.A3/mp1V11:user/release-keys`
- Post-OTA vendor build: `solanamobile/seeker/seeker:14/UP1A.260327.800/mp1V12119:user/release-keys`
- The OTA updated the `connsys_wifi` partition, but the Wi-Fi driver still cannot load.

What has not been tried (for safety reasons)

- Flashing generic MediaTek firmware or GSI.
- Flashing a generic `vendor.img`.
- Erasing or rewriting NVRAM / calibration / connectivity partitions.
- Any action that could invalidate device signatures or bootloader lock state.

Recommended next steps

1. Open a support case with Solana Mobile (or the device seller) and provide the log evidence above.
2. This appears to be a hardware-level or vendor firmware-level connectivity subsystem failure. An RMA or authorized service repair is likely required.
3. If a future official OTA is released that specifically addresses MediaTek connectivity firmware, installing it via the same `SystemUpdateActivity` path (or sideload if necessary) may be the only software option.

Device details

- Device: `Solana Mobile Inc. Seeker`
- Serial: `SM02G40619138659`
- Codename: `seeker`
- Current system build: Android 16 (`BP2A.260327.800.A3`)
- Current vendor build: Android 14 (`UP1A.260327.800`)
- Bootloader: locked (`ro.boot.flash.locked=1`)
- Verified boot: green (`ro.boot.verifiedbootstate=green`)
