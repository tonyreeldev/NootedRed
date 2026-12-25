# NootedRed on the Ryzen 7 5700U: which version to use

**English** | [Español](README.es.md)

> Unofficial fork that only adds this guide. The driver source on this branch is unmodified v0.8.10.
> All credit for NootedRed goes to [ChefKiss](https://chefkiss.dev/applehax/nootedred). The original README is [here](../README.md).
> The project has moved to <https://git.chefkiss.dev/AppleHax/NootedRed>; its GitHub repository is archived.

## Short answer

Use **NootedRed v0.8.10, `RELEASE` build**, plus the two settings below.

- Download: [copy in this fork](https://github.com/tonyreeldev/NootedRed/releases/tag/v0.8.10-5700u) or the [official v0.8.10 release](https://git.chefkiss.dev/AppleHax/NootedRed/releases/tag/v0.8.10). Both are the same file.
- It is the latest stable release (15 May 2026), checked on 25 December 2026.
- It is the only version tested on this machine. Older versions were **not** compared, so this is a recommendation, not a benchmark.
- Avoid the `DEBUG` and `RESEARCH_RELEASE` builds for daily use: the author says they are much slower.

## Tested hardware

| | |
|---|---|
| CPU / GPU | AMD Ryzen 7 5700U, integrated Radeon, device ID `0x164C` (shown by macOS as "Radeon RX Renoir Graphics") |
| macOS | Tahoe 26.7.5 (25G450) |
| Kexts | NootedRed 0.8.10, Lilu 1.7.3 |

## The problem

v0.8.10 on its own was not stable here. The screen pixelated because the GPU hung and restarted: 34 `.gpuRestart` reports between 22 and 25 December 2026, and one full freeze.

| Reports | GPU channel | Seen with | Upstream issue |
|---|---|---|---|
| 20 | Compute | Video decoding, Memoji, Weather, photo analysis | [#235](https://github.com/ChefKissInc/NootedRed/issues/235) |
| 14 | GFX | Chrome, WindowServer | Probably [#158](https://github.com/ChefKissInc/NootedRed/issues/158) |

## Install

Requires OpenCore and [Lilu](https://github.com/acidanthera/Lilu/releases). Back up your EFI first, and try it from a USB drive.

1. Download `NootedRed-0.8.10-RELEASE.zip` and check it with `shasum -a 256 NootedRed-0.8.10-RELEASE.zip`. Expected:
   `28767001f2bbe12d648313e0e3b0c5adb1ac2c2d1f844e4212ee2f88d486da66`
2. Unzip it and copy `NootedRed.kext` to `EFI/OC/Kexts`. The `.dSYM` folder is only for debugging.
3. In `config.plist`, add `NootedRed.kext` under `Kernel → Add`, after `Lilu.kext`, and enable it.
4. Do not use it together with WhateverGreen.
5. Reboot, then apply the two settings below.

## Setting 1: compute hangs (#235)

Workaround [published by the NootedRed author](https://github.com/ChefKissInc/NootedRed/issues/235#issuecomment-4567109847). Run this and reboot:

```sh
sudo defaults write /Library/Preferences/com.apple.coremedia allowMetalTransferSession -bool NO
sudo chmod 644 /Library/Preferences/com.apple.coremedia.plist
```

To undo it, run this and reboot:

```sh
sudo defaults delete /Library/Preferences/com.apple.coremedia allowMetalTransferSession
```

### If macOS setup freezes before you reach the desktop

Boot into Recovery, open **Utilities → Terminal**, run this, and reboot. Replace `Macintosh HD` with the name of your macOS volume:

```sh
defaults write "/Volumes/Macintosh HD/Library/Preferences/com.apple.coremedia" allowMetalTransferSession -bool NO
chmod 644 "/Volumes/Macintosh HD/Library/Preferences/com.apple.coremedia.plist"
```

This variant comes from the [same comment by the author](https://github.com/ChefKissInc/NootedRed/issues/235#issuecomment-4567109847). It was not tested on this machine.

## Setting 2: Chrome (#158)

In Chrome, go to **Settings → System**, turn off **Use graphics acceleration when available**, and relaunch. Other Chromium or Electron apps may need the same.

## Result so far

No new `.gpuRestart` reports after applying both settings and rebooting, including a test with Weather and a video. **That was only a few minutes of use on one computer**, so treat it as promising, not as a confirmed fix. Both upstream issues are still open on GitHub, and one user there reported that setting 1 did not stop their freezes.

To check your own machine:

```sh
ls -lt /Library/Logs/DiagnosticReports/*.gpuRestart
```

Reports can take about two minutes to appear.

## What about 0.9.0?

It has no stable release. The author posted a [test build in #235](https://github.com/ChefKissInc/NootedRed/issues/235) aimed at Raven GPUs. The 5700U belongs to the Renoir family. It was not tested here.

## Before you change anything

- Test a different NootedRed version from a USB drive with its own EFI, not directly on your working EFI.
- Using AppleALC? Read the author's [notice about NootedRed and AppleALC](https://github.com/ChefKissInc/NootedRed/discussions/422).

## License

v0.8.10 is under the [Thou Shalt Not Profit License 1.5](../LICENSE) (non-commercial). Upstream changed its license on 10 October 2026 (commit `b904d38`), so later code, including this fork's `master` branch, has different terms.
