Title: Flashing a Boyue Likebook to Android 8.1 on Linux with a 6-byte ELF patch
Date: 2026-12-18
Tags: linux, rockchip, android, reverse-engineering, ereader, usb, python
Slug: likebook-android-8-linux-patch
Lang: en
Featured_image: /images/likebook-android-8-linux-patch.jpg
Summary: How patching 6 bytes in Rockchip's Linux upgrade_tool v2.22 fixes a 5-year-old USB deadlock and upgrades a Boyue Likebook Muses (RK3368) from Android 6.0.1 to Android 8.1 in 79 seconds with no Windows VM.
Category: Linux

I had a **Boyue Likebook Muses** (`T78D`, Rockchip RK3368, 32 GB Samsung eMMC, Wacom EMR stylus, no microSD) stuck on Android 6.0.1 (`BYRead-V2.3.3-2020042011`). Every reboot snapped it back to Chinese (`ro.product.locale=zh-CN`), and it was still running a 2020 build of KOReader (`v1.4`).

Official Android 8.1 images have been around since 2021, yet every MobileRead thread and [Terence Eden's write-up on the Likebook Ares](https://shkspr.mobi/blog/2021/02/upgrading-the-boyue-likebook-ares-on-linux/) reached the same conclusion: Linux flashing is broken, spin up a Windows VM and use `AndroidTool.exe`.

It turns out the roadblock that has sent Linux users to Windows for five years comes down to **6 bytes** in Rockchip's `upgrade_tool` binary.

![Before and after comparison of the 6-byte ELF patch in Rockchip upgrade_tool](/images/likebook-android-8-linux-patch.jpg)

## Quick sanity check: Boyue's model IDs

Boyue reused nearly identical enclosures across different hardware boards:

- `T78D`: Likebook **Muses** (Wacom stylus, 32 GB, no microSD)
- `T80D`: Likebook **Mars** (no stylus, microSD)
- `K78` / `K78W`: Likebook **Ares** (Wacom stylus, 32 GB, microSD)

Checking `adb shell getprop ro.product.device` and verifying that `update-534.img` actually contained `ro.product.device=T78D` saved me from flashing the wrong board image.

## The five-year Linux dead end

With Rockchip's Linux tools, you hit one of two walls depending on the version:

- **Old `upgrade_tool v1.21`** chokes partway through Android 8.1 sparse images (`system.img`, `vendor.img`, `oem.img`) and leaves the reader trapped in an *"erasing"* bootloop.
- **Modern `upgrade_tool v2.22`** (SHA-256 `1e5ae18432087dfa7f03704efd9c2a4d383f82edd031850b2ab536a2d22e7cad`) handles sparse images and works flawlessly for every read-only command (`td`, `rci`, `rfi`, `rsn`, `pl`). I used it to dump 125 MB of stock partitions — including `wbf`, the E-Ink waveform calibration — at full speed. Yet the moment you run `uf` to flash, it aborts immediately:

```text
Test Device Start
Test Device Success
Check Chip Start
Check Chip Fail
Note:Communication issues,Certainly please check usb,Completely please check device
```

## What actually happens on the wire

Rockchip's own log at `~/upgrade_tool/log/Log2026-12-18.txt` shows the missing piece — a clean 5-second stall right between `Test Device Success` and `Check Chip Start`:

```text
12:58:12  Test Device Start
12:58:12  Test Device Success
12:58:17  Error:RKU_Read_EX failed,err=-7
12:58:17  ERROR:ReadCapability-->RKU_ReadCapability failed,err(-4)
12:58:17  Check Chip Start
12:58:22  Error:RKU_Write failed,err=-7
12:58:22  ERROR:CheckChip-->RKU_ReadChipInfo failed,RetCode(-3)
12:58:22  Check Chip Fail
```

Fortunately, Rockchip shipped `upgrade_tool v2.22` **unstripped** with its `.symtab` intact. Running `objdump -d -C` reveals the whole story:

1. Right after `Test Device`, `uf` calls `CRKUsbComm::RKU_ReadCapability(unsigned char*)` (`0x44e750`, file offset `0x4e750`), which sends Rockchip USB CBW opcode `0xAA` and blocks for 5 seconds (`0x1388` ms) in `libusb_bulk_transfer`.
2. The Android 6.0 MiniLoader on Boyue's RK3368 devices does not implement opcode `0xAA`. It never replies, `libusb` times out (`err=-7`), and the device's USB bulk state machine wedges — poisoning the very next command (`CheckChip -> RKU_ReadChipInfo`, `err=-7`, `RetCode(-3)`).
3. Here is the twist: the caller, `CRKAndroidDevice::ReadCapability()` (`0x444770`), **already handles a `-4` return cleanly** and falls back to standard LBA mode.

Nothing in the flashing protocol actually required `0xAA`. The upgrade only died because `0xAA` went out over USB and stalled the MiniLoader.

## The 6-byte fix

Make `CRKUsbComm::RKU_ReadCapability` return `-4` immediately so `0xAA` never hits the wire. Keeping the `endbr64` prologue at `0x4e750`, we overwrite 6 bytes at file offset `0x4e754` with `b8 fc ff ff ff c3`:

```objdump
000000000044e750 <CRKUsbComm::RKU_ReadCapability(unsigned char*)>:
  44e750: f3 0f 1e fa           endbr64
  44e754: b8 fc ff ff ff        mov    $0xfffffffc,%eax   ; -4 (unsupported)
  44e759: c3                    ret
```

I published a zero-dependency Python ELF64 patcher (`patch_upgrade_tool.py` — locates `_ZN10CRKUsbComm18RKU_ReadCapabilityEPh` in `.symtab`, preserves `endbr64`, verifies bytes), the udev rule, and the full flashing walkthrough at [github.com/pcaro/likebook-linux-flash](https://github.com/pcaro/likebook-linux-flash). No proprietary binaries or firmware images are hosted there.

```bash
python3 patch_upgrade_tool.py ./upgrade_tool ./upgrade_tool_nocap
```

## Two Linux tricks that make flashing painless

**A udev rule for the mid-flash reconnect**: right after writing the new MiniLoader (`Download IDB`), the device resets and re-enumerates on USB during `Wait For Loader`. Without persistent permissions, non-root flashing breaks right there. Much like [configuring udev permissions for Vial](/en/vial-linux-udev), drop a rule into `/etc/udev/rules.d/99-rockchip.rules`:

```text
SUBSYSTEM=="usb", ATTR{idVendor}=="2207", MODE="0666", TAG+="uaccess"
```

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=usb --attr-match=idVendor=2207
```

**Un-wedging a stalled Loader without rebooting**: if an unpatched `upgrade_tool` already locked up the bulk pipe (`Test Device Fail!`), you don't have to power-cycle the e-reader. One `USBDEVFS_RESET` (`21780`) `ioctl` from Python resets the USB device in place:

```bash
DEV=$(lsusb | awk '/2207:/ {printf "/dev/bus/usb/%s/%s", $2, substr($4,1,3)}')
python3 -c "import fcntl, os; fd = os.open('$DEV', os.O_WRONLY); fcntl.ioctl(fd, 21780, 0); os.close(fd)"
```

## The flash: 79 seconds end-to-end

After rebooting into Loader mode (`adb reboot bootloader`), I verified that `rcb` returned immediately without breaking the subsequent `td`, dumped the stock partitions (`lba0_loader_param`, `wbf`, `resource`, `kernel`, `boot`, `recovery`), and ran:

```bash
./upgrade_tool_nocap uf update-534.img
```

The log tells the whole story: zero-second return from `ReadCapability`, immediate `Check Chip Success`, and all ten Android 8.1 partitions written between `13:11:26` and `13:12:45` on Ubuntu 24.04 / Slimbook OS 24:

```text
13:11:26  Test Device Success
13:11:26  ERROR:ReadCapability-->RKU_ReadCapability failed,err(-4)
13:11:26  Check Chip Start
13:11:26  Check Chip Success
13:11:26  INFO:CS(1)  (29856MB)  (SAMSUNG)
13:11:26  Download IDB Start
13:11:29  Download IDB Success
13:11:29  Reset Device Success
13:11:31  Wait For Loader Success
13:11:31  Download Firmware Start
13:11:31  ERROR:ReadCapability-->RKU_ReadCapability failed,err(-4)
13:11:31  INFO:Start download image,total=3305184300,band=64,DirectLBA=0,First4Access=0,Gpt=0,Env=0
...
13:12:45  Download Firmware Success
```

**79 seconds** later it booted cleanly into Android 8.1 (`BYRead-V3.0.4-2021012818`). From there, pushing the final `update.zip` over ADB and running **Local Update** brought it to `BYRead-V3.1.1-2021081711`:

```bash
adb push Muses-V3.1.1-update-712.zip /storage/emulated/0/update.zip
```

The factory serial number (`T78DACT219100128`) and `wbf` waveform partition stayed intact, Spanish (`es-ES`) now survives reboots, and KOReader jumped straight from 2020's `v1.4` to `v2026.07.1` — no Windows VM required.

_Repository_: [pcaro/likebook-linux-flash](https://github.com/pcaro/likebook-linux-flash) · _Prior context_: [Upgrading the Boyue Likebook Ares on Linux (Terence Eden)](https://shkspr.mobi/blog/2021/02/upgrading-the-boyue-likebook-ares-on-linux/)
