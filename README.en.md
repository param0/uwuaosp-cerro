# uwuAOSP 17 · nubia Z60 Ultra (NX721J / cerro)

![uwuAOSP 17 for the nubia Z60 Ultra, illustrated banner](banner.jpg)

Unofficial [uwuAOSP](https://github.com/uwuAOSP) (Android 17) build for the nubia Z60 Ultra: build script and ready OTA packages.

[Русский](README.md) · **English** · [Download](https://github.com/param0/uwuaosp-cerro/releases/latest)

> [!WARNING]
> This build is **unofficial** and not supported by the uwuAOSP team. **It has not been tested on a phone yet.** Back up your data; whoever flashes it owns the consequences.

### What's inside

- **uwuAOSP 17.0.203**, Android 17, security patch `2026-12-01`, `userdebug`, GApps included in the ROM.
- Device trees, kernel, NubiaParts and Dolby from `Evolution-X-Devices` (`cnb` branch), blobs from `nukisystems`.
- Kernel `6.1.173-gce0a3f083710`.
- Tree fixes modelled on [Project Infinity X for cerro](https://github.com/param0/infinity-x-cerro), plus three new ones: a Dalvik heap profile, the `libtensorflowlite_gpu_jni` module for the camera, and passing the board platform to the kernel module build.

### Installation

An unlocked bootloader is required. Download **all** parts and `SHA256SUMS` into one folder. Coming from another ROM requires **Format data**, which erases everything including internal storage.

**Linux / macOS, with the script from the repository:** `bash flash-ota.sh`

**Manual (Linux / macOS):**

```bash
cat uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip.part-* > uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip
sha256sum --ignore-missing -c SHA256SUMS
adb reboot sideload-auto-reboot
adb sideload uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip
```

**Windows**, rejoin and checksum:

```powershell
cmd /c "copy /b uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip.part-00+uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip.part-01 uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip"
certutil -hashfile uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip SHA256
```

SHA-256 of the rejoined archive: `9f643345eeba243b761197d0e5d706c28b8d3b4d9c17efeae16a63e56749c0ff`

### Building from source

```bash
bash build-uwu-cerro.sh
```

The script expects a distrobox container named `rom` and a separate drive at `~/romdisk` (override with `ROM_DISK`). A build from scratch needs about 280 GB. All tree fixes live in the script itself, with comments in Russian.

License: [Apache 2.0](LICENSE).
