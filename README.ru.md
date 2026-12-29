<a href="https://param0.github.io/uwuaosp-cerro/?lang=ru"><img src="assets/banner.jpg" width="100%" alt="uwuAOSP 17 для nubia Z60 Ultra"></a>

# uwuAOSP 17 для nubia Z60 Ultra

Неофициальная сборка uwuAOSP 17.0.203 (Android 17, ядро 6.1.173, патч безопасности 2026-12-01, GApps в комплекте) для nubia Z60 Ultra (NX721J / cerro) с автоустановщиком в браузере и воспроизводимым скриптом сборки.

**[Скачать релиз](../../releases/latest)** &nbsp;·&nbsp; **[Прошить прямо из браузера](https://param0.github.io/uwuaosp-cerro/flash/)** &nbsp;·&nbsp; **[Попробовать установщик в браузере](https://param0.github.io/uwuaosp-cerro/?lang=ru#install)** &nbsp;·&nbsp; [Страница проекта](https://param0.github.io/uwuaosp-cerro/?lang=ru) &nbsp;·&nbsp; [In English](README.md)

## Что работает

<a href="https://param0.github.io/uwuaosp-cerro/?lang=ru#works"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/status-ru-dark.svg"><img src="assets/status-ru-light.svg" width="100%" alt="uwuAOSP 17 для nubia Z60 Ultra"></picture></a>

Яркая плитка работает, с рамкой — частично, серая — пока нет. На [странице проекта](https://param0.github.io/uwuaosp-cerro/?lang=ru#works) плитки можно нажимать, а ниже те же подробности списком:

<details>
<summary><b>Подробный список возможностей</b></summary>
<br>

- **Android 17**. Свежая база uwuAOSP 17.0.203, патч безопасности 2026-12-01, GApps уже включены.
- **Ядро 6.1.173**. Свежее ядро 6.1.173, деревья Evolution-X-Devices (cnb) и блобы nukisystems.
- **Камеры**. Добавлен libtensorflowlite_gpu_jni для стабильной работы камер и обработки.
- **Dolby Atmos**. Стереодинамики, Dolby Atmos и настройки NubiaParts из коробки.
- **120 Гц OLED**. Настроенный профиль памяти Dalvik, плавные 120 Гц и подэкранный сканер отпечатка.
- **Wi-Fi 7, 5G, BT**. Полная работа беспроводных модулей, LTE/5G и NFC.
- **Полный релиз**. В релизе доступны OTA-архив, boot.img, dtbo.img, init_boot.img, recovery.img и SHA256SUMS.
- **Скрипт сборки**. Все правки дерева задокументированы внутри build-uwu-cerro.sh.

</details>

## Установка через браузер (Windows / Linux / macOS)

Есть два способа, оба с проверкой контрольной суммы:

- **[Из браузера](https://param0.github.io/uwuaosp-cerro/flash/)**: Chrome, Edge или Opera, программы ставить не нужно. Телефон в ADB Sideload, подходят части `part-*` или уже склеенный архив. Скачивает файлы сам браузер по кнопкам на странице.
- **Автоустановщик на компьютере** ниже: сам скачивает релиз, `adb` и `fastboot`, склеивает части. Принимает и ваши файлы.

Автоустановщик в браузере сам скачает части архива, склеит их, сверит SHA-256 и прошьёт uwuAOSP через adb sideload.

1. Скачайте [архив репозитория](https://github.com/param0/uwuaosp-cerro/archive/refs/heads/main.zip) и распакуйте его целиком.
2. Запустите `install.cmd` в Windows (Python и `adb`/`fastboot` скачаются сами, если их нет), `./install.sh` в Linux или `install.command` в macOS.
3. Откроется мастер в браузере: он найдёт телефон, сам скачает последний релиз, проверит контрольные суммы и проведёт установку по шагам.

1. **Подготовьте телефон.** Разблокируйте загрузчик и сделайте резервную копию, если переходите с другой прошивки.
2. **Запустите автоустановщик.** Распакуйте архив и откройте <code>install.cmd</code> (Windows), <code>./install.sh</code> (Linux) или <code>install.command</code> (macOS).
3. **Автоматическая прошивка.** Установщик сам скачает и склеит части, проверит SHA-256 и прошьёт телефон через <code>adb sideload</code>.

<details>
<summary><b>Запуск из командной строки (без браузера)</b></summary>
<br>

```sh
./install.sh --console
```

Все параметры покажет `./install.sh --help`.

</details>

<details>
<summary><b>Сборка из исходников и ручная прошивка</b></summary>
<br>

Сборка из исходников:

```bash
bash build-uwu-cerro.sh
```

Консольный режим без браузера: `bash flash-ota.sh` или `./install.sh --console`.
Лицензия: [Apache 2.0](LICENSE).

</details>

## Частые вопросы

<details>
<summary><b>Нужно ли стирать данные при установке uwuAOSP?</b></summary>
<br>

При переходе с другой прошивки — да (Format Data в Recovery). При обновлении с предыдущей сборки uwuAOSP данные сохраняются.

</details>

<details>
<summary><b>GApps нужно ставить отдельно?</b></summary>
<br>

Нет, GApps уже включены в прошивку.

</details>

<details>
<summary><b>Как собрать из исходников?</b></summary>
<br>

Выполните <code>bash build-uwu-cerro.sh</code> (нужно ~280 ГБ свободного места с нуля).

</details>

---

Другие проекты для nubia Z60 Ultra (`cerro`): [Windows 11](https://github.com/param0/Nubia-Z60-Ultra-Windows) · [Arch Linux ARM](https://github.com/param0/Nubia-Z60-Ultra-ArchLinuxARM) · [UEFI Boot Menu](https://github.com/param0/Nubia-Z60-Ultra-UEFI) · [Infinity X 17](https://github.com/param0/infinity-x-cerro) · [AERA Recovery](https://github.com/param0/aera-cerro-build)
