# uwuAOSP 17 · nubia Z60 Ultra (NX721J / cerro)

![uwuAOSP 17 для nubia Z60 Ultra, рисованный баннер](banner.jpg)

Неофициальная сборка [uwuAOSP](https://github.com/uwuAOSP) (Android 17) для nubia Z60 Ultra: скрипт сборки и готовые OTA.

**Русский** · [English](README.en.md) · [Скачать релиз](https://github.com/param0/uwuaosp-cerro/releases/latest)

> [!WARNING]
> Сборка **неофициальная**, команда uwuAOSP её не поддерживает. **На телефоне она ещё не проверялась.** Сделайте резервную копию; ответственность за прошивку лежит на вас.

### Что внутри

- **uwuAOSP 17.0.203**, Android 17, патч безопасности `2026-12-01`, `userdebug`, GApps в составе прошивки.
- Деревья устройства, ядро, NubiaParts и Dolby из `Evolution-X-Devices` (ветка `cnb`), блобы `nukisystems`.
- Ядро `6.1.173-gce0a3f083710`.
- Правки дерева по образцу [Project Infinity X для cerro](https://github.com/param0/infinity-x-cerro) и три новые: профиль памяти Dalvik, модуль `libtensorflowlite_gpu_jni` для камеры и передача платформы в сборку модулей ядра.

### Установка

Нужен разблокированный загрузчик. Скачайте **все** части и `SHA256SUMS` в одну папку. При переходе с другой прошивки нужен **Format data**: он стирает все данные, включая внутреннюю память.

**Linux / macOS, скриптом из репозитория:** `bash flash-ota.sh`

**Вручную (Linux / macOS):**

```bash
cat uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip.part-* > uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip
sha256sum --ignore-missing -c SHA256SUMS
adb reboot sideload-auto-reboot
adb sideload uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip
```

**Windows**, склейка и сумма:

```powershell
cmd /c "copy /b uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip.part-00+uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip.part-01 uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip"
certutil -hashfile uwuAOSP-17.0.203-20261227-UNOFFICIAL-cerro.zip SHA256
```

SHA-256 склеенного архива: `9f643345eeba243b761197d0e5d706c28b8d3b4d9c17efeae16a63e56749c0ff`

### Сборка из исходников

```bash
bash build-uwu-cerro.sh
```

Скрипт рассчитан на контейнер distrobox `rom` и отдельный диск в `~/romdisk` (путь меняется переменной `ROM_DISK`). С нуля нужно около 280 ГБ. Все правки дерева лежат в самом скрипте и описаны в комментариях.

Лицензия: [Apache 2.0](LICENSE).
