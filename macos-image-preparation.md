# Preparing the Android 13 firmware image on macOS

This is the Mac-side image-preparation process used for the Orange Pi Zero 3W Android 13 setup. The important detail is that the vendor Allwinner firmware package is **not** simply sent straight to `dd`. We first converted the Allwinner `IMAGEWTY` firmware package into a raw SD-card image with **OpenixCLI**, then wrote that converted image to the microSD card with macOS `dd`.

> The original Android firmware package and the converted image are not included in this repository. They may contain proprietary firmware and Android components. Obtain the firmware from its legitimate source and keep the files local.

## 1. Install the Mac build prerequisites

The conversion utility is a Rust command-line tool. Install the Rust toolchain and `libusb` with Homebrew if they are not already available:

```bash
brew install rust libusb
```

If Rust was installed using `rustup`, load its environment in the current terminal (the command we used on the Mac):

```bash
. "$HOME/.cargo/env"
```

Check Cargo:

```bash
cargo --version
```

## 2. Build OpenixCLI on the Mac

Clone the upstream project and compile its release binary:

```bash
git clone https://github.com/YuzukiTsuru/OpenixCLI.git
cd OpenixCLI
cargo build --release
```

The compiled program is:

```text
target/release/openixcli
```

In our setup, `cargo build --release` completed successfully on the Mac and built OpenixCLI v0.2.4.

Upstream project: <https://github.com/YuzukiTsuru/OpenixCLI>

## 3. Convert the Allwinner firmware package to an SD-card image

Place the vendor Android 13 Allwinner `IMAGEWTY` firmware package somewhere on the Mac. The input is the original firmware package (often distributed with an `.img` filename); it is **not** the converted raw SD-card image yet.

From the `OpenixCLI` checkout, run this command, replacing the input path with the exact filename you downloaded:

```bash
./target/release/openixcli convert \
  "/path/to/original-android13-firmware.img" \
  --target sdcard \
  --output "$HOME/Downloads/orangepi-zero-3w-android13-sdcard.img"
```

The `--target sdcard` option is essential for this workflow. OpenixCLI reads the firmware's embedded partition configuration, uses the board's firmware/DTB flash layout when available, expands Android sparse partitions into block data, and creates an SD-card-targeted programmer image. We supplied an explicit output filename ending in `.img` so it was easy to identify as the image to write to the microSD card.

Check that the converted file exists and record its checksum:

```bash
ls -lh "$HOME/Downloads/orangepi-zero-3w-android13-sdcard.img"
shasum -a 256 "$HOME/Downloads/orangepi-zero-3w-android13-sdcard.img"
```

Keep the original firmware package too. If conversion fails, do not try writing the original package directly with `dd` as a substitute.

### Important distinction: `convert` versus `raw`

For this Mac-to-microSD workflow we used `openixcli convert ... --target sdcard`. The separate `openixcli raw` command is for streaming a raw image to an Allwinner device through FEL/FES using another firmware package as its bootloader. It is **not** the conversion step described here.

## 4. Write the converted image to the microSD card with macOS `dd`

Insert the microSD card and identify its disk number carefully:

```bash
diskutil list
```

Find the whole-disk device for the microSD card (for example `/dev/diskN`). Double-check its capacity and make sure it is **not** the Mac's internal disk or another external drive.

Unmount the whole card (replace `diskN` with the correct disk identifier):

```bash
diskutil unmountDisk /dev/diskN
```

Write the converted SD-card image to the raw device (`rdiskN`):

```bash
sudo dd if="$HOME/Downloads/orangepi-zero-3w-android13-sdcard.img" \
  of=/dev/rdiskN bs=4m status=progress
sync
```

When `dd` finishes, eject the card cleanly:

```bash
sudo diskutil eject /dev/diskN
```

The `dd` step erases/replaces the contents of the selected disk. Confirm the disk number immediately before running it. Do not use a partition device such as `/dev/diskNs1`; the output is a whole-card image and must be written to the whole-disk device.

## 5. Boot the Orange Pi

Insert the prepared microSD card into the Orange Pi Zero 3W and power it on. First boot may take longer than subsequent boots. Keep a known-good recovery card or the original firmware available until the Android image has been tested.

## What this repository records—and what remains to capture

The conversion workflow and tool are now documented. The exact original vendor firmware filename, download URL, and SHA-256 were not retained in the available setup notes, so this guide deliberately uses a placeholder input path rather than guessing. Add those details after checking the original download file and its source page.
