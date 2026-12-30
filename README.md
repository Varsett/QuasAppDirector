# Quas App Director

![Quas App Director main window](screenshots/en/main.png)

**English** | [Русский](README.ru.md)

**Quas App Director (QAD)** is a portable Windows application for managing Meta Quest headsets and Android devices from a computer. It combines an application installer, backup and restore tools, a two-pane file manager, a media viewer, scrcpy streaming, diagnostics, firmware tools and a Telegram channel downloader in one dark-themed window.

Current version: **2.25.6**

---

## Contents

- [Download and launch](#download-and-launch)
- [Interface and modes](#interface-and-modes)
- [Devices and connections](#devices-and-connections)
- [Installing applications](#installing-applications)
- [Installed applications](#installed-applications)
- [Backups](#backups)
- [File manager: Device and Computer](#file-manager-device-and-computer)
- [Media, screenshots and image viewer](#media-screenshots-and-image-viewer)
- [Streaming with scrcpy 5.0.1](#streaming-with-scrcpy-501)
- [Service and diagnostics](#service-and-diagnostics)
- [Firmware tools](#firmware-tools)
- [Telegram downloader](#telegram-downloader)
- [APK rename](#apk-rename)
- [Settings and appearance](#settings-and-appearance)
- [Hotkeys](#hotkeys)
- [Reliability and safety](#reliability-and-safety)
- [Requirements](#requirements)
- [Documentation and license](#documentation-and-license)

---

## Download and launch

Download the latest release from the [Releases page](https://github.com/Varsett/QuasAppDirector/releases/latest):

- **`Quas App Director-2.25.6.zip`** — portable Windows build (x64).
- Extract the archive and run **`Quas App Director.exe`**. No installation is required.
- Keep the `Tools` folder next to the EXE. It contains the bundled utilities: adb, fastboot, 7z, Java runtime, apktool, aapt2, apksigner, zipalign, scrcpy 5.0.1, driver packages and diagnostic snapshots.
- The distribution contains no personal settings, Telegram sessions, API keys or source code.

On first launch QAD asks whether to use **Simple** or **Full** mode. You can switch at any time with the **Simple / Full** toggle in the header.

---

## Interface and modes

- **Simple mode** keeps installation, installed apps, media, the setup wizard, backups, the screenshot hotkey and basic diagnostics, hiding advanced tools and settings.
- **Full mode** exposes every tool: file tabs, Wi-Fi filters, streaming, firmware, monitoring and advanced diagnostics.
- **Russian and English interface**, switchable at runtime without restarting; the selected language is remembered.
- **Dark theme**, resizable windows, remembered window geometry and an action log with severity colours.
- **Header status icons** for the selected headset: clock (green when the time matches the PC within 5 minutes, red otherwise) and free space (green below 90% used, red at 90% or more). Click either icon to open **Device details** with battery, free space, firmware version (for example `210.0.0.182`), 17-digit runtime version (for example `52322490011100150`) and headset date; right-click copies a row or the whole window.
- **Service** button opens the diagnostics window; **?** opens searchable help; the gear opens settings.

---

## Devices and connections

### Discovery and selection

- Detects headsets and phones connected by USB or Wi-Fi, including devices discovered over mDNS and devices visible to Windows but not answering ADB.
- Shows model, serial number, IP address and port, short mDNS name, battery, free space, firmware, runtime version and headset date.
- Compact device chips: colour shows connected, offline or discovered state; three chips fit in a row.
- One headset can appear as separate USB and Wi-Fi chips; duplicate stale addresses of the same connection are merged.
- **Several…** sets up a multi-device installation queue; **Refresh** rescans devices.
- Right-click a chip to connect, disconnect, refresh, rename or hide it.
- **Hidden devices** are remembered between runs and can be restored; hiding one connection does not hide the same device on another transport.
- Choose the active **device user** (or all users) for installation and user-specific storage paths.

### Wi-Fi connection

- Dedicated Wi-Fi window with a table of USB, Wi-Fi and mDNS devices: IP address, port, mDNS name, pairing code, type, status and actions.
- **IP** and **mDNS** connection modes: connect by IP:port (including a manually entered five-digit port) or by mDNS name that resolves to the current address.
- Pairing with a code from the headset; scanning the local network and refreshing the list.
- Wi-Fi debugging status is shown in the device row; when possible QAD offers to enable wireless debugging on a USB-connected headset.
- mDNS discovery collects all responses in 1–1.5 seconds, sorts ports by freshness, probes them over TCP and remembers the last working port.
- Helpful hints for error 10061, sleep mode and the headset **Power** button.
- Per-device filter rules (`ip`, port, model) and per-connection hiding.
- Wi-Fi connection works alongside USB; after a successful Wi-Fi connection the cable can be disconnected.

---

## Installing applications

### Supported sources

- APK, XAPK, APKS.
- ZIP, RAR, 7z archives and multi-volume archives.
- Game folders containing APK and OBB data.
- `install.txt` command scripts.
- Text lists of applications.
- Custom application list with groups.

### Installation queue

- Add files by button, drag and drop, or File Explorer context menu; add whole folders and archives.
- Queue for one or several devices; mark required items with checkboxes; clear or restore marks.
- Live item states: queued, installing, done, error.
- **Install** starts the queue; **Stop** interrupts installation or extraction safely; a failure does not stop the remaining queue and is rolled back when needed.
- Before installing, QAD checks free space on the headset and reports how much is required, free and missing.

### Installation options

- Install over an existing version; force uninstall and reinstall on conflicts.
- Keep application data during forced reinstallation.
- Allow version downgrade; grant permissions automatically.
- Unpack archives automatically; delete temporary unpacked files after installation.
- Separate behaviour for files opened from Explorer and archives sent via **Add to QAD**.

### Archives and scripts

- Handles single-file and multi-volume archives, including malformed volume names such as `game.zip (2).001` (normalised with verification and overwrite confirmation).
- Extracts nested data archives into the correct app folder without redundant intermediate directories.
- Skips repeated extraction when files are already unpacked.
- `install.txt` scripts run commands in order; missing files are searched in nearby archives; temporary files are removed afterwards.
- Rollback on stop or error.

### Custom application list

- Separate window with your own applications and groups shown as tabs.
- Entries have a name, path or URL, note and one or more groups; groups can be created, renamed and deleted.
- Ctrl-selection and batch actions: move to group, add/remove from group, batch **Download** and **Install**.
- APK and EXE entries support download and install; archives support download.
- GitHub repository and `releases/latest` links resolve to the latest release asset (prefers APK, then EXE, then archive).
- Downloaded files are signature-checked before entering the queue.
- Import/export as JSON; stored in `CustomAppList.json` next to `settings.ini`.

---

## Installed applications

- List of applications with name, package, version and size (APK + OBB + data).
- Categories: **VR**, **2D** and **System**.
- Search by name or package; sort by name, size or package; click again to reverse.
- Mark applications with checkboxes; **Selected** mode collects marked apps across categories.
- Launch (including VR apps), force-stop, uninstall one or several apps, and verify that an app has stopped.
- Move an application to another device together with OBB and data.
- Create a backup of selected apps, restore from backup, export the app list to a text file, refresh without restarting.

---

## Backups

- Create full or partial backups of **APK**, **OBB** and application **data**.
- Choose the backup folder and optional folder prefix: the prefix changes only the backup folder name; files inside always keep their original package names.
- Progress percentage, estimated remaining time and detailed stage log; **Stop** cancels and removes the incomplete copy.
- Missing OBB or data is shown as a yellow note rather than an error.
- **Pack backups into zip** option (off by default); both ZIP and folder backups appear in the same list.
- **Backups** window: a single list of all backups, sorting by date or name, backup date highlighting, **Only new**, **Mark all**, **Delete**, open backups folder, and selective restore of APK/OBB/data.
- Zip backups are marked with a ZIP icon; restore shows the current app, percentage and ETA.
- Wi-Fi-only connections show a non-blocking sleep-mode warning; USB connections do not.

---

## File manager: Device and Computer

- **Device** tab browses `/sdcard` on the headset; **Computer** tab browses local disks and folders.
- Navigate into folders, go up one level, use multiple tabs and bookmarks for frequently used paths.
- Mark files and folders; **Marked** mode collects selections from all folders.
- Copy, paste, delete, create tabs, context menus, and copy files between devices.
- Add files, folders and archives to the installation queue from the Computer tab.
- **Open** on photos and videos launches the built-in media viewer.
- Progress window with percentage, ETA, cancel button and minimised task indicator.

---

## Media, screenshots and image viewer

- **Screenshots:** take a PNG directly to `Media\Screenshots` next to the program and wake a sleeping headset; configurable global hotkey (default `Ctrl+Alt+S`); screenshot series with configurable count and interval.
- **Media library:** configurable path and folders; copy media from the headset to the computer with folder checkboxes.
- **Media viewer:** tile previews for files on the headset and on the computer, double-click to open, Save, right-click Copy/Cut/Paste/Delete, checkbox and Ctrl-selection, Ctrl+A.
- **Built-in image viewer:** browse images in the current folder with arrow keys, mouse wheel, PgUp/PgDn and ‹/› buttons; Ctrl+wheel zoom; fullscreen `F11`; crop, blur, pixelate, sharpen, arrow/line/rectangle/ellipse/text annotations, undo, reset, copy to clipboard, save copy and overwrite.
- Photos can open in the built-in viewer or the Windows/default application (Settings → Media); the viewer stays inside the Windows work area.

---

## Streaming with scrcpy 5.0.1

- Bundled **scrcpy 5.0.1** in `Tools\scrcpy`; QAD uses its own adb, so scrcpy does not bundle a second `adb.exe`.
- Choose a headset and profile, then **View**, **Control**, **Video recording**, **Stop**, **Stop all**, **Multi…** or **Profiles…**.
- **Streaming profiles:** separate editor and a launch list of up to 10 profiles. Built-in **Balance**, **Quality**, **Economy** and **Full frame** presets are read-only; copy any preset to create an editable profile.
- Profile settings: aspect ratio (3:4, 16:9, 4:3, 1:1, full, custom crop), bitrate, size, codec (H.264/H.265/AV1), FPS, rotation, transport (auto/USB/Wi-Fi), mouse/keyboard/gamepad modes, mouse sensitivity, audio, always-on-top, fullscreen, show touches, keep awake, screen-off, extra scrcpy arguments and note.
- **Audio modes:** PC only, PC + headset, or headset only; codecs Opus/AAC/FLAC/RAW; bitrate 16–512 kbps. Meta Quest may reject audio capture; the stream still starts without sound.
- Profiles and the launch list are stored in `scrcpy_profiles.json`; JSON import/export, launch-command copy and numbering 1–10 are supported.
- **Multi-streaming:** separate window listing every connected headset with status, numbered profile selector, preview and per-headset View, Control, Video recording, Stop and To preview actions. Each headset has an independent session.
- Previews refresh automatically or on demand; clicking a preview restores the window, and for a stopped headset starts a new session.
- **To preview** moves a scrcpy window off-screen while keeping the stream alive; **Keep streaming when the window closes** restarts a closed window in preview mode with the same profile (explicit **Stop** does not restart it).
- Video recording saves MP4 files to `Media\VideoShots`.

---

## Service and diagnostics

The **Service** window opens from the header (or `Ctrl+Shift+S`) and contains sections for connection checks, information, diagnostics, device actions, firmware, display/media, apps, network and other tools.

### Connection and setup

- **Connection status** checks ADB, the selected device, authorization, developer mode, USB driver, USB mode, MTP, model, double USB + Wi-Fi connection, Wi-Fi debugging, port 5037 and multiple ADB servers.
- Every check shows a status and, when possible, a **Fix** button; virtual Oculus audio/gamepad devices are ignored.
- Detailed **Information**: model, serial, firmware, build number, runtime version, battery/controller charge, storage usage, time and timezone difference, IP address, ADB path/version, driver version, USB mode and port 5037.
- **Adjust time** / **Adjust time zone** buttons when the headset differs from the PC; 5-minute tolerance.
- **Check settings:** enable/disable individual checks, **Check every time**, automatic check interval, enable/disable all checks.
- **Setup wizard:** step-by-step cable, driver, developer mode, authorization, ADB shell and Wi-Fi debugging checks with Fix links and copyable results.
- **Install drivers:** installs bundled Meta Horizon USB drivers from `Tools\drv` with an elevated helper and writes `%LOCALAPPDATA%\QuasAppDirector\driver_install.log`.

### Diagnostics and tools

- **Logs and properties:** getprop, dumpsys (section picker or full), system/global/secure settings, live Logcat (search, pause, clear, save), ADB logs and a combined system report.
- **Battery:** degradation, current measurement, live measurements (current, average current, power, voltage, temperature and charge with interval, pause, refresh and CSV export), colour-coded parameter table; temporary Quas Probe is installed and removed automatically.
- **Apps:** package list and app list with filters, search, sorting, resizable columns, detailed `dumpsys package` info, size including APK/OBB/data, export and **Download bugreport**.
- **Device:** send text, open hidden Android settings screens, reboot/power modes, Wi-Fi/Bluetooth/airplane toggles, Guardian, Double Tap, Fidelity CAS and proximity sensor controls; device actions are confirmed before running.
- **Network:** Wi-Fi connection window, ADB restart, mDNS diagnostics, port 5037 check.
- **Testing card:** **Connection test** (live USB connect/disconnect events) and **Cable test** (configurable passes, files and size; bidirectional speed measurement; stop and cleanup).
- **Component monitoring:** live temperature, fan, charge, voltage, current and other values with interval, pause, refresh and CSV export.
- **Cameras:** physical and logical camera checks, calibration, CSI errors, active clients, live frame test and report.
- **Controllers:** controller passport, 6DoF statistics, packet loss, recovery time, synthetic steps and summary report.
- **Meta servers and locations:** 36 Meta servers with purpose grouping, availability checks from the headset or directly from the PC (TCP 443 with ICMP fallback), deep TLS checks and TCP/NTP port checks from either network; PC checks work even without a connected headset; headset POPs from `dumpsys OculusUpdater` and bugreport, cached in `Tools\Diagnostics\meta_pops.json`; name snapshot `oculus_edges.json` with DNS/TCP scanning, exclusions, adding custom nodes and checking excluded nodes.
- **Display and media** tools duplicate quick access to screenshots, media library, media viewer and streaming.
- **Other:** open `settings.ini`, `actions.log`, `service.log`, create desktop shortcut, About.

---

## Firmware tools

The **Firmware** section opens from Service as a separate window with **Overview**, **Versions**, **File**, **Flash** and **Rescue** tabs (hidden in Simple mode).

- **Overview:** model, codename, current build, build date, slot, battery and up-to-date status; **Check for updates**, **Download latest**, **Flash latest**, firmware site and firmware folder buttons.
- **Versions:** cocaine.trade catalog with search, "only newer than installed" filter, release/SystemUX/date/size/status table, model selector, 6-hour cache, resume downloads via HTTP Range and SHA-256 verification; failed files are renamed `.bad`.
- **Links from headset:** builds a bugreport, extracts update-engine URLs and `download_uri`, saves `Firmware\links.txt`.
- **File:** OTA archive analyser reading `META-INF/com/android/metadata` and `payload_properties.txt`; shows model, codename, build, date, payload size, SHA-256 and compatibility verdict; supports drag and drop.
- **Flash wizard:** mode/USB/battery checks, progress and log. Sequence: ADB → bootloader → fastboot → sideload → `adb sideload` → wait for boot and verify build. Skips unnecessary steps if already in Bootloader/Sideload; blocks Wi-Fi flashing; detects EDL without flashing; Stop interrupts transfer.
- **Rescue:** downloads `rescue.img` and `rescue.sig` (Koofr with Dropbox fallback), stages and flashes them from Bootloader, then boots to Sideload for the normal firmware; requires typing `RESCUE`.
- **Settings → Firmware:** allow older firmware (off by default), warning for older firmware, block new windows while flashing, wait for the headset after reboot.
- All firmware events are written to `firmware.log`.

---

## Telegram downloader

The **Telegram** tab at the right edge of the main tab strip opens a separate downloader window for files from Telegram channels.

- **Channel:** enter `@username`, a `t.me` link or Saved Messages. **Scan** reads new messages; **Full scan** rereads the whole channel; offline mode shows the saved cache.
- **Search and filters:** search by name, category filter and minimum size filter.
- **Categories:** Games, Test files, Video, Photos, Audio, Archives, Documents, Programs, Other. Optional category tree grouping; manually assigned categories survive rescans.
- **Multi-volume archives:** `.001`, `.part01.rar`, `.z01`, `.r00`, `.7z.001` are merged into one archive and expand into parts; missing first volume and exact duplicates are highlighted.
- **Game card:** cover, title, package, version and buttons **Bind**, **☆**, **Trailer**, **Description**, **Information**; covers/trailers/metadata come from `stash.dipvr.ru`, package detection uses names, `FFA.txt` and API; bindings are stored in `telegram/bindings.json`.
- **Favourites:** star games, separate Favourites category and tab, filters, favourites across different channels.
- **Channels window:** mark channels, show only starred channels, switch the current channel; the current starred channel is highlighted in green on blue instead of yellow.
- **Scan comments:** adds files from comments to channel posts.
- **Downloads:** 1–4 simultaneous downloads plus 1–8 Telethon streams for a single file over 4 MB; pause, resume, cancel, resume `.part`/`.partN` files; per-file and overall progress, speed and ETA; per-item cancel in the downloads panel.
- **Downloads panel:** **Selected** and **Favourites** tabs, single **Start** button for the active tab (disabled when empty), double-click adds to queue without starting, context menu for removing items.
- **API keys:** keys are not embedded in QAD. Before signing in, create your own application at `my.telegram.org` (clickable link in Telegram settings with step-by-step instructions: phone sign-in, code in the Telegram client, Development Tools → API development tools → App Configuration → App Title / Short name). Entered `api_id`/`api_hash` are stored encrypted with Windows DPAPI in `telegram/credentials.bin`, never written to `telegram.json`; **Clear keys** removes them. Telegram is unavailable without keys.
- **Sign-in:** import an existing Quas TG Downloader session or sign in by phone, code and two-step verification password; the session in `telegram/` is encrypted with Windows DPAPI. **Sign out** removes the session.
- **Cache and performance:** SQLite channel cache stores files, categories and the last-message watermark; auto-binding uses a name lookup; list search is delayed; covers are cached; closing the window does not wait for Telethon to disconnect.
- **Folder:** `<QAD downloads folder>\Telegram` by default, one folder per archive; download folder, concurrency, streams, comment scanning, Bind visibility and category display are configured in Telegram settings.

---

## APK rename

- Change the application package name and display label.
- Suggests a new package (for example `mr.<old>.qad`) and label automatically.
- Renames OBB files and folders to the new package and saves the result next to the original (default `<name>_renamed.apk`), then adds it to the installation queue.
- Works with apktool, zipalign and apksigner; the result is signed with the bundled debug key and installs as a separate application.
- Requires Java and the utilities in the `Tools` folder (included in the distribution).

---

## Settings and appearance

Settings are opened by the gear button in the header and are saved to `settings.ini` next to the program (or `%APPDATA%\QuasAppDirector` if the program folder is read-only).

- **Installation:** install over, force reinstall, keep data, allow downgrade, grant all permissions, immediate unpack on add/install, delete temporary files, fast archiving, ZIP backups.
- **Explorer:** context-menu items **Install APK**, **Add to QAD**, folders in the **Add to QAD** menu, confirmation before copying from clipboard, Always on top.
- **Log:** enable log, levels (info, warnings, details), write to `actions.log`.
- **Tools:** choose `adb.exe`, check/restart ADB, backup folder, open `settings.ini`, create desktop shortcut, Wi-Fi device filters.
- **Interface:** language RU/EN, Simple/Full mode, window geometry.
- **Media:** default photo/video open mode (built-in viewer, Windows, custom program).
- **Screenshot:** global hotkey.
- **Firmware:** older firmware permission, warning, block new windows while flashing, wait for headset after reboot.
- **Streaming:** scrcpy profiles editor and launch list.

---

## Hotkeys

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Add files |
| `F1` | Open help |
| `Ctrl+Shift+S` | Open Service window |
| `Esc` | Close window or dialog |
| `Ctrl+C` / `Ctrl+V` / `Ctrl+X` | Copy / paste / cut text |
| `Ctrl+A` | Select all |
| `Ctrl+F` | Jump to help search |
| `Ctrl+Alt+S` | Screenshot (configurable) |
| `F11` | Fullscreen in image viewer |
| Mouse wheel | Previous/next image in viewer |
| `PgUp` / `PgDn` | Previous/next image in viewer |
| `Ctrl+wheel` | Zoom image in viewer |

Read-only fields support a context menu with Copy and Select all. `Ctrl+C` in the log copies the selected line or the line under the cursor.

---

## Reliability and safety

- Confirmation before deleting applications, deleting/restoring backups and power actions.
- Warning when closing during installation, extraction, backup or firmware flashing.
- Rollback on installation error/stop; deletion of unfinished backups.
- Signature checks for downloaded files; no execution of HTML or mismatched files.
- Protection against repeated extraction of already unpacked archives.
- Settings, language, tabs, filters, hidden devices, profiles and backups are remembered between runs.
- Clear error messages and logging instead of silent exits.

---

## Requirements

- Windows 10 or Windows 11 (x64).
- Meta Quest headset or Android device with USB debugging enabled.
- USB cable or Wi-Fi ADB connection; for firmware flashing, appropriate USB drivers and sufficient battery charge.
- The distribution includes its own adb, fastboot, 7z, Java runtime, apktool, aapt2, apksigner, zipalign, scrcpy 5.0.1 and driver packages in `Tools`.

---

## Documentation and license

- [User Guide (English)](USER_GUIDE.md)
- [Руководство пользователя (русский)](USER_GUIDE.ru.md)
- [README на русском](README.ru.md)
- [MIT License](LICENSE)

Quas App Director is distributed under the **MIT License**.
