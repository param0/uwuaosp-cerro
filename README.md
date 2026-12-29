<a href="https://param0.github.io/uwuaosp-cerro/?lang=en"><img src="assets/banner.jpg" width="100%" alt="uwuAOSP 17 for nubia Z60 Ultra"></a>

# uwuAOSP 17 for nubia Z60 Ultra

Unofficial uwuAOSP 17.0.203 (Android 17, kernel 6.1.173, 2026-12-01 security patch, GApps included) for nubia Z60 Ultra (NX721J / cerro) with a browser auto-installer and reproducible build script.

**[Download release](../../releases/latest)** &nbsp;·&nbsp; **[Flash right from the browser](https://param0.github.io/uwuaosp-cerro/flash/)** &nbsp;·&nbsp; **[Try the installer in your browser](https://param0.github.io/uwuaosp-cerro/?lang=en#install)** &nbsp;·&nbsp; [Project page](https://param0.github.io/uwuaosp-cerro/?lang=en) &nbsp;·&nbsp; [По-русски](README.ru.md)

## What works

<a href="https://param0.github.io/uwuaosp-cerro/?lang=en#works"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-en-dark.svg"><img src="assets/status-en-light.svg" width="100%" alt="uwuAOSP 17 for nubia Z60 Ultra"></picture></a>

A blue tile works, an outlined one works partly, a grey one is not supported yet. On the [project page](https://param0.github.io/uwuaosp-cerro/?lang=en#works) the tiles are clickable; the same details are listed below:

<details>
<summary><b>Detailed feature list</b></summary>
<br>

- **Android 17**. Fresh uwuAOSP 17.0.203 base, 2026-12-01 security patch, GApps included.
- **Kernel 6.1.173**. Linux 6.1.173 kernel with Evolution-X-Devices (cnb) trees and nukisystems blobs.
- **Cameras**. Includes libtensorflowlite_gpu_jni fix for camera processing and stability.
- **Dolby Atmos**. Stereo speakers, Dolby Atmos and NubiaParts out of the box.
- **120 Hz OLED**. Tuned Dalvik memory profile, smooth 120 Hz OLED and under-display fingerprint.
- **Wi-Fi 7, 5G, BT**. Full Wi-Fi 7, 5G/LTE, Bluetooth and NFC support.
- **Full release**. Release includes OTA zip, boot.img, dtbo.img, init_boot.img, recovery.img and SHA256SUMS.
- **Build script**. All tree fixes documented inline inside build-uwu-cerro.sh.

</details>

## Browser-based auto-installer (Windows / Linux / macOS)

There are two ways, both verify the checksum:

- **[From the browser](https://param0.github.io/uwuaosp-cerro/flash/)**: Chrome, Edge or Opera, no programs to install. Put the phone into ADB Sideload and pick the `part-*` files or an already joined archive. The browser itself downloads the files with the buttons on the page.
- **The auto-installer on a computer** below: downloads the release, `adb` and `fastboot` and joins the parts. Your own files work too.

The browser auto-installer downloads all parts, rejoins them, checks SHA-256 and flashes uwuAOSP over adb sideload automatically.

1. Download the [repository archive](https://github.com/param0/uwuaosp-cerro/archive/refs/heads/main.zip) and unpack all of it.
2. Run `install.cmd` on Windows (downloads Python and `adb`/`fastboot` automatically if missing), `./install.sh` on Linux, or `install.command` on macOS.
3. A step-by-step wizard opens in your browser: it detects the phone, downloads and verifies the latest GitHub release automatically, and runs the installation safely.

1. **Prepare the phone.** Unlock the bootloader and back up your files if switching from another ROM.
2. **Run the auto-installer.** Unpack the archive and run <code>install.cmd</code> (Windows), <code>./install.sh</code> (Linux) or <code>install.command</code> (macOS).
3. **Automatic sideload.** The installer downloads and joins the parts, verifies SHA-256 and flashes via <code>adb sideload</code>.

<details>
<summary><b>Command-line mode (without a browser)</b></summary>
<br>

```sh
./install.sh --console
```

Run `./install.sh --help` for all options.

</details>

<details>
<summary><b>Build from source & CLI flashing</b></summary>
<br>

Build from source:

```bash
bash build-uwu-cerro.sh
```

CLI mode without a browser: `bash flash-ota.sh` or `./install.sh --console`.
License: [Apache 2.0](LICENSE).

</details>

## Questions

<details>
<summary><b>Do I need to wipe data when installing uwuAOSP?</b></summary>
<br>

When coming from another ROM, yes (Format Data in Recovery). When updating an existing uwuAOSP install, your data stays.

</details>

<details>
<summary><b>Do I need to flash GApps separately?</b></summary>
<br>

No, GApps are already bundled inside the ROM.

</details>

<details>
<summary><b>How do I build from source?</b></summary>
<br>

Run <code>bash build-uwu-cerro.sh</code> (needs ~280 GB free space from scratch).

</details>

---

Other nubia Z60 Ultra (`cerro`) projects: [Windows 11](https://github.com/param0/Nubia-Z60-Ultra-Windows) · [Arch Linux ARM](https://github.com/param0/Nubia-Z60-Ultra-ArchLinuxARM) · [UEFI Boot Menu](https://github.com/param0/Nubia-Z60-Ultra-UEFI) · [Infinity X 17](https://github.com/param0/infinity-x-cerro) · [AERA Recovery](https://github.com/param0/aera-cerro-build)
