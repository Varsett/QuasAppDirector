# Quas App Director

**English** | [Русский](README.ru.md)

![Quas App Director main window](screenshots/en/main.png)

**Quas App Director (QAD)** is a Windows desktop utility for managing Meta Quest headsets and Android devices: installing VR games and APKs, handling OBB and extra data, creating and restoring backups, downloading game archives from Telegram channels, taking screenshots, streaming the headset screen, and running diagnostics.

Current version: **2.25.6**

## Download

Download the latest release from the [Releases page](https://github.com/Varsett/QuasAppDirector/releases/latest):

- **`Quas App Director-2.25.6.zip`** — portable distribution for Windows 10/11 (x64).
- Extract the archive and run **`Quas App Director.exe`**. No installation is required.
- The `Tools` folder next to the EXE contains the bundled utilities (adb, 7z, apktool, apksigner, zipalign, scrcpy, etc.). Keep it next to the EXE.

The distribution contains no personal settings, credentials, Telegram sessions, API keys or source code.

## Features

- **Installation queue** — install APK, XAPK, APKS, ZIP/RAR/7z and multi-volume archives; automatic OBB and extra-data discovery; drag and drop; `install.txt` command scripts; batch installation on several devices/users.
- **Installed apps** — browse installed applications, search, launch, stop, uninstall, clear data, export APKs and see app details.
- **File manager** — Device and Computer tabs with copy, paste, delete, bookmarks, context menus and transfer between devices.
- **Backups** — create full or partial backups of APK, OBB and app data; restore selected parts; optional ZIP packing; prefix only for the backup folder name.
- **Telegram downloader** — scan channels, search and filter files, group multi-volume archives, favourites across channels, resumable parallel downloads, and a game card with cover, description and trailer. API keys are not embedded: enter your own `api_id`/`api_hash` from `my.telegram.org`; keys are stored locally with Windows DPAPI and never written to `telegram.json`.
- **Media and screenshots** — built-in image viewer with zoom and navigation, screenshot hotkey, configurable screenshot/video folders.
- **Streaming and device tools** — scrcpy streaming profiles, multi-streaming, video recording, battery monitoring, camera/controller diagnostics, Meta server checks, firmware catalog and flashing tools.
- **APK rename** — rename package and app label with apktool/zipalign/apksigner. An optional hidden **Modifier** switch in Settings → Tools enables the built-in Shiz Manager-style APK patcher with advanced patch options.
- **Languages** — Russian and English interface, switchable at runtime.

## Requirements

- Windows 10 or Windows 11 (x64).
- A Meta Quest headset or Android device with USB debugging enabled (cable or Wi-Fi ADB).
- For firmware flashing, the appropriate USB drivers and a charged headset.

## Documentation

- [User Guide (English)](USER_GUIDE.md)
- [Руководство пользователя (русский)](USER_GUIDE.ru.md)
- [README на русском](README.ru.md)

## License

MIT License. See [LICENSE](LICENSE).
