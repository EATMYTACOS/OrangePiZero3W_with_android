# Android Gaming on Orange Pi Zero 3W

A community project documenting Android apps and games tested on the **Orange Pi Zero 3W (Allwinner A733)**. The first focus is Roblox, Minecraft Bedrock, and Bluetooth controller support.

> **Status:** personal working setup; documentation is being assembled from real-device tests. This is not an official Orange Pi, Roblox, or Minecraft project.

## What has been tested

| Item | Result | Notes |
|---|---|---|
| Android 13 | **Boots** | Custom Android 13 build on the 4 GB Orange Pi Zero 3W. Exact image/build provenance needs to be recorded for fully repeatable setup. |
| Roblox | **Installed and launched** | One existing account was able to use it. Login behaviour was inconsistent with another account, so this should not be described as universally working. No reliable FPS benchmark has been recorded. |
| Minecraft Bedrock for Android | **Controller tested** | Official Android Bedrock app was tested with controller input. Exact app version and gameplay-session details still need to be recorded. |
| 8BitDo Ultimate 2 Bluetooth | **Input tested** | Controller input was reported working in Roblox and Minecraft. |
| HDMI display | **1080p60 stable** | Current known-good setting is 1920×1080 at 60 Hz. |
| Custom 90/100 Hz HDMI modes | **Experimental only** | Direct DRM modesets were accepted by the driver, but the display could go blank and the modes reset at reboot. Not recommended for normal use. |

See [device and build details](docs/device-and-build.md), [test notes](docs/test-results.md), [Android setup notes](docs/setup.md), and the dedicated [macOS firmware conversion and `dd` flashing guide](docs/macos-image-preparation.md).

## Hardware and software snapshot

- **Board:** Orange Pi Zero 3W, 4 GB RAM
- **SoC:** Allwinner A733 (`sun60iw2p1`)
- **CPU architecture:** 64-bit ARM (`aarch64`)
- **OS:** Android 13, custom build
- **Reported kernel:** `5.15.119-00003-g0ca1e1ae2799-dirty`
- **Display:** 1920×1080 at 60 Hz (stable configuration)
- **Controller:** 8BitDo Ultimate 2 Bluetooth

The exact Android image filename, source URL, build fingerprint, app versions, and installation source are not yet fully captured. Please do not assume every Android 13 image for this board will behave the same way.

## Preparing and flashing the Android image on a Mac

The Android firmware package was converted to a raw SD-card image on macOS with [OpenixCLI](https://github.com/YuzukiTsuru/OpenixCLI) before being written with `dd`. This is a separate preparation stage; the original Allwinner `IMAGEWTY` package should not be sent directly to `dd`. Follow the complete [macOS image preparation guide](docs/macos-image-preparation.md) for the Cargo build, `openixcli convert --target sdcard` command, disk identification, unmounting, and safe raw-device write.

The repository does not include the proprietary Android firmware package or the converted image. The exact source filename and checksum still need to be recorded from the original download.

## Quick start: inspect your device with ADB

On a Mac with Android Platform Tools installed and USB debugging or ADB-over-network already enabled:

```bash
adb devices
adb shell getprop ro.build.version.release
adb shell getprop ro.product.cpu.abi
adb shell uname -a
adb shell wm size
adb shell wm density
adb shell cmd display get-displays
```

For a wireless ADB connection, use the IP address shown by your own device/network settings:

```bash
adb connect DEVICE_IP:5555
```

Do not copy another person's IP address. Avoid exposing root ADB or wireless debugging to the public internet.

## Installing games

This repository does **not** distribute Roblox, Minecraft, Google components, APKs, OBB files, firmware images, or other proprietary packages.

Install apps from an official store or another source you trust and are entitled to use. Store availability and sign-in requirements depend on the Android image and its bundled services. Record the following when reproducing a test:

1. Exact Android image name and download/source page.
2. Android build fingerprint and kernel version.
3. Store or installation source used.
4. App version and package name.
5. Whether the app only installed, launched to its menu, signed in, or completed actual gameplay.
6. Controller model, connection type, and which buttons/controls worked.

Do not post account credentials, session tokens, private IP addresses, device serial numbers, or personal information in logs or screenshots.

## Are we the first?

We have not established a worldwide first. A web search did not surface a verified public report of Roblox running on this exact Orange Pi Zero 3W + Android 13 combination, but search results cannot prove nobody else has done it. This project records the setup and invites other owners to reproduce it or contribute corrections.

## Project goals

- Turn the successful device setup into repeatable documentation.
- Record exactly which Android image and app versions work.
- Separate **installed**, **launched**, **signed in**, and **playable** results.
- Document Bluetooth controller support and performance honestly.
- Keep the default display at the stable 1080p60 setting unless a safer higher-refresh solution is confirmed.

## Contributing

Please open an issue or pull request with your board RAM size, Android build, app version, and steps to reproduce. Use the [test report template](.github/ISSUE_TEMPLATE/test-report.md). Redact private data before sharing logs.

## Disclaimer and trademarks

This is an independent hobby project. Orange Pi, Roblox, Minecraft, Microsoft, Mojang, and 8BitDo are names/trademarks of their respective owners. Their mention does not imply endorsement. App compatibility can change with updates and is not guaranteed.

## License

Documentation and original scripts in this repository are licensed under the MIT License. This does not grant rights to redistribute third-party apps, firmware, trademarks, or proprietary binaries. See [LICENSE](LICENSE).
