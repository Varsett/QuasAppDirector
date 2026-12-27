### Quas App Director — User Guide

**Version 2.25.6**

This step-by-step guide is intended for regular users. It explains how to connect the headset, install games, create a backup, restore an application and configure the program.

See [README](README.md) for a quick overview and download links.

---

#### 1. Before you start

##### What you need

- A Windows computer.
- A Meta Quest headset or an Android device.
- A cable (needed for the first connection and port 5555; mDNS and a five-digit port can work without it).
- Debugging enabled on the headset.

##### What to enable on the headset

1. Open the headset settings.
2. Go to the developer section.
3. Enable USB debugging.
4. On the first connection, confirm the request on the headset.

For a Wi-Fi connection you also need wireless debugging. You can enable it on the headset or with the button in the program while the headset is connected by cable.

---

#### 2. First launch

![Main window](screenshots/en/main.png)


1. Run `Quas App Director`.
2. Wait until the program finds the connected device.
3. If the device does not appear, click "Refresh" in the Devices panel.
4. On the first launch the language follows Windows. You can switch it with the RU/EN button at the top of the window or in Settings.

##### Main tabs

- **Install** — the application queue and installation.
- **Installed** — applications already on the device.
- **Device** — files on the headset.
- **Computer** — files on the computer.

The header has a **Simple / Full** toggle: off means simple mode, on means full mode. Simple mode keeps installation, apps, media, the setup wizard, backups, the screenshot hotkey and basic diagnostics, and hides complex tools, file tabs and advanced settings. On first launch the program asks which mode to use; it can be switched at any time, and features and data do not change. See `MODES.en.md` for the comparison.

Next to the toggle, between the Varset label and the switch, are time and free-space icons for the selected headset. The clock is green when the time matches the computer (5-minute tolerance, same as Device and ADB) and red when it differs. Free space is green while less than 90% is used (more than 10% free) and red when 90% or more is used. Hover to see the exact values, or click to open device details.

##### Media

In the Media window, tiles are marked with a checkbox or **Ctrl+click**, and **Ctrl+A** selects all. Right-clicking opens **Copy**, **Cut**, **Paste** and **Delete**; the commands act on all marked files. The clipboard works between the "On headset" and "On computer" tabs. The way to open photos and videos is selected in Settings → Media: the built-in viewer, the Windows application or a custom program. In the viewer, ←/→ browse the folder, the mouse wheel and **PgUp/PgDn** flip through neighbouring images in the folder (on the headset the folder listing loads in the background), **Ctrl+wheel** zooms, the counter shows "N of M", **F11** enters full screen, and the **Tools** panel can crop, blur, pixelate, sharpen, add annotations (arrow, line, rectangle, ellipse, text), undo edits, copy the current image to the clipboard and save a copy or overwrite the file.

On the right is the Devices panel with the active headset selection and the "Wi-Fi" and "Several..." buttons. Each connection is shown as one chip: model, IP:port and short mDNS name; the full name is shown in a tooltip. Cable and Wi-Fi connections of one headset are different chips.

---

#### 3. Connecting the headset by cable

1. Connect the headset to the computer with a cable.
2. Put on the headset and confirm the debugging permission request.
3. In the program, click "Refresh" in the Devices panel.
4. The device appears as a chip. Click it to make it active.

If the device is shown as "Offline":

1. Press the power button on the headset once.
2. Wait a few seconds.
3. Click "Refresh" in the program.

---

#### 4. Wi-Fi connection

1. On the headset, enable Wi-Fi and "Wireless debugging". A cable is only needed for the classic port 5555 if wireless debugging has not been enabled yet.
2. Open the "Wi-Fi" window in the Devices panel.
3. Check the "Wi-Fi debugging" line at the top of the window.
4. If debugging is off, click "Enable Wi-Fi debugging".
5. Click "Scan".
6. Find the required device in the list.
7. Click "Connect".

For mDNS connections the program tries the discovered ports itself: it collects responses within 1–1.5 seconds, sorts them by freshness and quickly probes TCP. If one port is stale, it silently tries the next and shows an error only when none works. The last working port is remembered until the network changes, debugging is enabled or adb restarts.

##### If the headset is not found

- The headset may have gone to sleep. Press the power button once and scan again.
- Check that the headset and the computer are on the same Wi-Fi network.
- Enable wireless debugging on the headset.
- Try connecting by cable and click "Enable Wi-Fi debugging" again.

##### If a pairing code is required

1. Check "Pairing code" on the required row.
2. Click "Connect".
3. A code appears on the headset.
4. Enter the code in the program window.

##### If the connection failed

- Hints appear in the log, the status line and the offline devices warning.
- Error 10061 ("the remote computer refused the connection") usually means the wireless debugging port is outdated. Restart the headset and connect again.
- If the headset is not connected by cable, check the "Wi-Fi debugging" switch in the headset settings; it must be enabled.
- If debugging turns off by itself, choose "Always allow for this network" in the "Enable wireless debugging for this network?" prompt.
- If the headset is not found, press the power button on the headset and scan again.

##### mDNS devices

- The "IP address / mDNS name" column has two fields: IP address and mDNS name.
- The "IP" and "mDNS" radio buttons each sit on their own row to the left of the fields: one row for IP, the second for mDNS. "IP" uses the IP address and port, including a five-digit port entered manually. "mDNS" uses the mDNS name, which resolves to the current IP address and port.
- You can edit the IP address, mDNS name and port directly in the row. Editing the IP or port switches the row to "IP"; editing the mDNS name switches it to "mDNS".
- If the device publishes only an IP, the mDNS field stays empty; you can enter the name manually when it becomes known.
- In "mDNS" mode the "Connect" button uses the name, which resolves to the current IP and port. In "IP" mode the button uses the IP and port from the row. If "mDNS" is selected and the name is empty, the program asks you to enter a name or select "IP".
- The "Help" button in the window header opens simple step-by-step connection instructions.
- Yellow lines are separate hints. If "Wi-Fi debugging" turns off by itself, on the headset choose "Always allow for this network" in the "Enable wireless debugging for this network?" prompt.
- The "Show mDNS names" checkbox shows or hides the mDNS name field in rows and the short name in chips.
- A device chip shows the model, IP:port and short mDNS name; the full name is shown in a tooltip.
- The "Filter" button in a row creates an exact rule from all row fields and hides matching connections. In the "Wi-Fi device filter..." window the rule can be edited manually: `ip=10.0.0.64, port=5555` hides only that connection, while `port=5555` hides all rows with port 5555. The same serial number with ports 5555 and 12345 is filtered separately.
- The "Filter" button at the bottom of the window enables filtering. When it is off, all devices are visible, including filtered ones.
- "Hide" removes only one specific connection, not the whole device. "Show hidden" returns hidden connections.
- A device with an mDNS name and the same device with an IP address and a five-digit port are one Wi-Fi connection, one row: hiding and filtering apply to it at once.
- Cable and Wi-Fi connections of one headset are different rows. The cable row has no port and no pairing code, and "Connected" is shown in Management. A separate Wi-Fi row for port 5555 with a "Connect" button is added below it.
- You can connect the headset over Wi-Fi on port 5555 while it is still connected by cable: click "Connect" in the 5555 row, wait for success, and only then disconnect the cable. The 5555 row remains in the list after the cable is disconnected.
- The program does not connect over Wi-Fi automatically, even if adb found the device through mDNS. Click "Connect" and choose the method: by IP and port or by mDNS name.
- After disconnecting, the Wi-Fi row remains in the discovered list and can be connected again without rescanning.

##### If the device is already connected

If the headset is already connected over Wi-Fi at another address, the program does not reconnect it to a non-working address. The log reports that the device is already connected.

##### If "Disconnect" did not work

The program checks the result of disconnecting. If the headset remains connected, a message appears. Try disconnecting it again or restart the connection.

---

#### 5. Installing applications

##### Method 1. Drag and drop

1. Open Windows Explorer.
2. Drag an APK, XAPK, APKS, archive or game folder into the program window.
3. Check the queue.
4. Click "Install".

##### Method 2. With buttons

1. On the Install tab, click the add files icon.
2. Select the files.
3. If needed, add a folder or an installation script.
4. Click "Install".

##### Queue

- Each item has a checkbox: install it or not.
- The state is shown directly in the row.
- The "Stop" button stops the installation.
- If one application fails, the others continue.
- If needed, the program rolls back a failed installation.
- Before installing, QAD checks the free space on the headset: if there is less than needed for the APK and OBB, the installation does not start and the log and queue row state how much is required, free and short.

##### Installing on several devices

1. Connect several headsets.
2. Click "Several..." in the Devices panel.
3. Select the required devices.
4. Click "Apply".
5. Click "Install".

##### Archives

- The program unpacks archives automatically.
- Regular and multi-volume archives are supported.
- If a multi-volume archive has a malformed name such as `game.zip (2).001`, QAD renames the volumes to `game.zip.001` and writes this to the log. If a name already exists, it asks whether to overwrite the file or cancel.
- After renaming, the volume sequence, gaps, empty files, sizes and archive integrity are checked.
- After installation, temporary unpacked files can be deleted automatically.
- If an archive is already unpacked, it is not unpacked again.

##### install.txt script

1. Add the script with the script icon button or drag it into the window.
2. Make sure the required files and archives are nearby.
3. Click "Install".
4. The program runs the script commands in order.
5. On an error or stop, a rollback is performed.

##### Custom application list

1. Open Service → Apps → Installation.
2. Click Custom list in the second button row.
3. Add creates an entry: name, path or URL, note and groups.
4. Groups are selected from a checkbox list; the New item creates a group right there.
5. Groups opens the editor: add, rename and delete groups, and arrange applications in several groups.
6. Select several rows with Ctrl and right-click: the selected apps can be moved to a group, added to it or removed from it, and batch downloaded or installed.
7. Download saves the file to the downloads folder. Install downloads an APK and adds it to the installation queue, or starts an EXE installer.
8. Archives only have the Download button.
9. After downloading, the signature is checked: an HTML page or a file of another format never reaches the queue, and the error is shown in the download window.
10. GitHub repository and `releases/latest` links resolve the latest release and a matching file.
11. Import/Export saves and loads `CustomAppList.json` next to settings.ini.

---

#### 6. Installed tab

![Installed apps tab](screenshots/en/installed.png)


##### Search and categories

- The VR, 2D and Sys tabs filter applications by type.
- The search field searches by name and package name.
- The cross clears the search.

##### Sorting

Click the sort icon and choose:

- alphabetically;
- by size;
- by package name.

Choosing again reverses the sort direction.

##### Selecting applications

- Check the required application.
- The "Selected" icon shows selected applications from all categories.
- Right click the icon to open "Select all" and "Clear selection".

##### Application actions

- Launch.
- Stop. The program checks that the application really stopped; if it restarted, the reason appears in the log.
- Delete.
- Transfer to another device together with OBB and data.
- Save a backup.
- Restore from a backup.

##### Saving the list

The save icon allows you to:

- save the list of installed applications to a text file;
- create a backup of selected applications.

---

#### 7. Backups

![Backups window](screenshots/en/backups.png)


##### Creating a backup

1. Open the Installed tab.
2. Select the required applications.
3. Click the save icon.
4. Choose "Applications".
5. Select what to save: APK, OBB and/or data.
6. Specify the folder and, if needed, a prefix for the backup folder (files and folders inside keep the original package names; an empty field means no prefix).
7. Click "Start".

During copying:

- percentages and the estimated remaining time are shown;
- the log shows copying and packing stages;
- the "Stop" button interrupts copying;
- an unfinished backup is deleted.

##### Packing into an archive

Settings has a "Pack backups into zip" switch.

- Off — the backup stays a folder. This is faster.
- On — the backup is packed into an archive and takes less space but is created more slowly.

The backup list and restore work with both variants.

##### Backup list

Open Settings and click "Backups...".

In the list window you can:

- sort backups by date or name;
- enable "Only new" — one latest backup per application;
- click "Select all" or "Clear selection";
- delete selected backups;
- open the backup folder with the icon to the right of the path;
- choose the restore contents: APK, OBB, data;
- click "Restore".

The backup date is highlighted so it is easy to find. Zip backups are marked with a ZIP icon, and the storage root folder is not counted as a backup.

##### Restoring an application

1. Select a backup in the list.
2. Select what to restore: APK, OBB and/or data.
3. Click "Restore".
4. Confirm the action.

During restore, the status bar shows which application is being restored, as well as percentages and the estimated remaining time.

##### If the headset is connected over Wi-Fi

A warning appears that the headset may go to sleep. This warning does not block copying or restoring. For reliability, connect the headset by cable.

##### If you close the program during copying

A warning appears. If you continue closing, the unfinished backup is deleted.

---

#### 8. Device tab

![Device file manager](screenshots/en/device.png)


This tab shows files and folders on the headset.

- Click a folder to open it.
- The "↑" button goes one level up.
- The path can be edited manually.
- Select files and folders with checkboxes.
- Copy, paste and delete files.
- Create several tabs for different folders.
- Add folders to bookmarks.
- Use right click for additional actions.
- The Open item on photos and videos shows the file in the viewer; photos open immediately without an intermediate list.
- Copy prepares the selected headset files for pasting into Windows Explorer: they are downloaded in the background, while the built-in Computer panel still pastes them directly by headset path.

##### Double Tap and Fidelity CAS

In Service → Device → Device actions there are **Double Tap...** and **Fidelity CAS...** buttons.

- **Double Tap** shows whether the double-tap sensor is enabled and lets you enable or disable it. Disabling works until the headset restarts.
- **Fidelity CAS** shows whether the sharpening filter is enabled and lets you enable or disable it. Firmware below 207 uses one mode, firmware 207 and newer uses another; the program chooses it automatically from the firmware version.
- Both windows have a "Refresh" button that rereads the state from the headset.

---

#### 9. Computer tab

![Computer file manager](screenshots/en/computer.png)


This tab shows files and folders on the computer.

- Navigate folders in the same way as on the Device tab.
- Select files and folders.
- Copy, paste and delete.
- Use right click to add files and folders to the installation queue.
- For photos and videos, the Open item shows the file in the viewer immediately.
- Create tabs and bookmarks for frequently used folders.

---

#### 10. Device users

In the Devices panel, below the chips, you can select a user.

- "All" — install for all users.
- A specific user — install only for that user.

The choice is saved between launches. "All" opens `/sdcard`, while a selected user opens their local folder, for example `/storage/emulated/0`.

---

#### 11. APK rename

![APK rename window](screenshots/en/rename.png)


1. Open Settings.
2. Click "Rename APK...".
3. Select an APK.
4. Change the package and name if needed.
5. Specify where to save the result.
6. Click "Rename".

The result can be added to the installation queue immediately. A renamed application is installed as a separate app.

While the **Modifier** switch in Settings → Tools is off (default), the rename window shows no patcher checkboxes or explanations, and renaming uses apktool, zipalign and apksigner.

With **Modifier** enabled, the window shows the full built-in APK patcher checkbox set without apktool or zipalign:

- **Patch Oculus Platform (ovr_Message_IsError)** — patches Oculus Platform checks in native libraries.
- **Feral/Oculus license patch (libTropico4)** — bypasses the Feral/Oculus licence check.
- **ShizBypass module (libscript.so)** — adds the Oculus/Horizon bypass to the Frida script.
- **Disable Application.Quit (no-op)** — neutralises `Application.Quit` in Unity IL2CPP.
- **SBC/Vulkan meta-data (auto)** — adds the SBC layer meta-data for system-listed packages.
- **Update package in resources.arsc** and **Replace references in text files** — resource table and text reference patching.
- **Disable Frida/NIF mod loader** — neutralises `System.loadLibrary("frda")` in DEX and removes loader libraries; enabled automatically for an encrypted NIF config.
- **Disable System.exit / Process.killProcess** — replaces app exit calls with NOP.
- **Patch OBB references** and **Scan the entire OBB** — OBB path replacement and full OBB scanning.
- **Keep the original package name (no rename)** — patch without changing the package; **Rename package only (no patches)** — disables patches while keeping `resources.arsc`, text references and debuggable.
- **Make APK debuggable (android:debuggable=true)** — sets the debug flag.
- **Transfer OBB and Android/data to headset** — copies old package data to the new package folders on the selected device.

With the checkbox the patcher also clears or sets `debuggable`, raises old `minSdkVersion`/`targetSdkVersion` to 23, patches DEX (BuildConfig, exit, DBT, old VrApi loader, constant returns) and ELF libraries, adds ShizBypass and applies primitive recipes; the result is signed with the debug key. JS hooks, manual patches and extra manifest meta-data are not exposed in QAD UI.

---

#### 12. Settings

![Settings window](screenshots/en/settings.png)


Open Settings with the gear in the top right corner.

##### Installation

- **Install over** — update the application while keeping data.
- **Force uninstall and install again** — helps with conflicts.
- **Keep application data when reinstalling** — copies data before removal and restores it after installation.
- **Allow version downgrade** — allows installing an older version.
- **Grant all permissions** — grants all permissions to the application at once.
- **Unpack the archive immediately on drop** — do not wait for the "Install" button.
- **Delete the unpacked archive after installation** — removes temporary files.
- **Fast archiving** — speeds up work with archives. Fast compression is used for zip. Unpacking uses all CPU threads.
- **Pack backups into zip** — enables backup packing. Off by default because packing noticeably increases time.
- **Install immediately via "Install APK"** — start installation without extra confirmation.
- **Unpack the archive immediately on "Add to QAD"** — behavior for archives from Explorer.
- **Install the application immediately** — available when QAD unpacking is on.

##### Interface language

RU and EN buttons. The language is saved and applied without restarting.

##### Log

- **Keep a log** — the main switch.
- **Information** — regular actions.
- **Errors and warnings** — problems.
- **Details** — additional information.
- **Append to actions.log** — save the log to a file.

##### Tools

- **Specify adb.exe...** — choose the connection file manually.
- **Check adb** — check the connection and write the version to the log.
- **Restart ADB** — restart the connection service.
- **Backup folder...** — choose the folder for backups.
- **Backups...** — open the backup list.
- **Open settings.ini** — open the settings file.
- **Create a desktop shortcut** — create a program shortcut.
- **Rename APK...** — open APK rename.
- **install.txt script...** — add a script.
- **Wi-Fi device filter...** — configure models and custom filters.
- **Modifier** — enables the built-in APK patcher in the rename window (off by default).

##### Explorer

- **Install APK** — add an item to the Explorer menu.
- **Add to QAD** — add an item for archives.
- **Always on top** — keep the program above other windows.

---

#### 13. Log

The log is at the bottom of the main window.

- Shows installation, copying, restoring and errors.
- Successful actions, warnings and errors are highlighted in color.
- Lines can be copied.
- The log can be cleared.
- The log can be saved to a file.
- Detail settings are in Settings.

---

#### 14. Help

Open Help with the "?" button at the top of the window.

- There is a search field at the top of the help.
- Enter at least three characters — results appear automatically.
- Matches are highlighted and the help jumps to the first match.
- The "Find" button starts the search manually.
- Next to "Found" there are "<" and ">" arrows: they go to the previous and next match and wrap around.
- The cross clears the search and removes highlighting.

The help covers installation, backups, Wi-Fi, settings, files, hotkeys and common problems.

---

#### 15. Hotkeys

- `Ctrl+O` — add files.
- `F1` — open help.
- `Esc` — close a window or dialog.
- `Ctrl+C` — copy.
- `Ctrl+V` — paste.
- `Ctrl+X` — cut.
- `Ctrl+A` — select all.
- `Ctrl+F` — go to the help search.
- `Ctrl+Alt+S` — take a screenshot (default; the key can be changed in Settings → Interface language → Screenshot:).

In the log, `Ctrl+C` copies the selected line, or the line under the cursor when nothing is selected. Read-only fields support copying and selection.

---

#### 16. Common problems

##### Device not found

1. Check the cable.
2. Enable debugging on the headset.
3. Confirm the request on the headset.
4. Click "Refresh".
5. Try another cable or another USB port.

##### Device "Offline"

1. Press the power button on the headset.
2. Wait a few seconds.
3. Click "Refresh".

##### Wi-Fi does not connect

1. Check that the headset and the computer are on the same network.
2. Enable wireless debugging and make sure the "Wi-Fi debugging" switch in the headset settings is on.
3. Click "Scan".
4. If a refusal message appears, enable Wi-Fi debugging with the button in the program.
5. On error 10061, restart the headset: the wireless debugging port may be outdated.
6. Make sure the correct method is selected in the row: "IP" with the required five-digit port, or "mDNS" with a filled-in name.
7. Try connecting the headset by cable and repeat.

##### Application does not install

1. Check that the file is not damaged.
2. Try enabling "Force uninstall and install again".
3. Check free space on the headset: QAD checks it before installing and states how much is required, free and short.
4. Read the message in the log.

##### Backup takes a long time

- Large games take a long time to copy.
- Packing into zip increases the time.
- If packing is not needed, turn off "Pack backups into zip".
- To speed things up, enable "Fast archiving".

##### Stopping copying

Click "Stop". The program stops copying and deletes the unfinished backup.

##### The program does not close

If installation, unpacking or backup creation is running, a warning appears. Confirm closing or wait for the operation to finish.

##### Files are not shown when choosing the backup folder

Click "Backup folder..." again. A standard Windows window with files is opened.

---

#### 17. Useful tips

- Always use a cable for the initial setup.
- Close the game on the headset before creating a backup.
- For large games, connect the headset by cable.
- Check free space on the computer and the headset.
- Use "Only new" to avoid confusion with old backups.
- Periodically delete old backups.
- Enable "Pack backups into zip" only if saving space matters.
- If the headset goes to sleep, press "Power" once before scanning.
- Use the help search: it starts working from the third character.

#### 18. Firmware

The section opens from the Service window → Firmware and runs in a separate window. It is not available in Lite mode. Flashing works over USB only; Wi-Fi connections are blocked.

##### Checking for updates

1. Connect the headset over USB and open Firmware → Overview.
2. Press "Check for updates". QAD reads the model, build number and build date, then compares them with the catalog.
3. The result is "Latest catalog version is installed", "Update available" or "Installed build is newer than the catalog".
4. The "Firmware site" button opens the page for your model in a browser.

##### Downloading from the catalog

1. Open Versions. The catalog is loaded on first use and then cached for 6 hours.
2. Find the build with search or enable "Only newer than installed".
3. Double-click the row or press "Start".
4. QAD downloads the file with resume support and verifies SHA-256. The archive is stored in the `Firmware` folder next to the program.
5. A download can be stopped with the Stop button at the bottom of the window; the incomplete file is deleted.
6. Another model can be viewed with the “Model: …” button in the Versions header. The connected headset model is shown by default.

##### Manual file and analysis

1. Open File and press "Choose file", or drop a zip archive into the window.
2. Check the fields: model, build, date, `payload.bin` size and hashes.
3. The verdict "Can be flashed" means the model matches and the build is newer than the installed one. "Older than the installed build" means the headset will reject it.
4. If needed, press "Verify file SHA-256" or "Verify payload.bin".

##### Flashing

1. Make sure the headset is in normal mode (ADB), connected by cable and charged to at least 30%.
2. Open Flash, review the checks and press "Start flashing".
3. Confirm. QAD reboots the headset into Bootloader, switches it to Sideload and sends the archive.
4. Do not unplug the cable. The headset reboots by itself and the window shows the new build.
5. The Stop button interrupts the transfer if something goes wrong.

##### Emergency recovery

1. Put the headset into Bootloader.
2. Open Rescue → "Download image". QAD downloads the image from the direct Koofr link, with Dropbox as a fallback. You can also choose `rescue.zip` manually: the `rescue` folder is created next to the selected archive.
3. Make sure `rescue.sig` and `rescue.img` appear in the `rescue` folder. The actual folder is shown in the log and comes from the `firmware_rescue_dir` setting.
4. Choose a normal firmware archive newer than the installed build in the File tab.
5. Press "Start recovery" and type `RESCUE`.

##### Older versions

By default, firmware older than the installed build is blocked. Enable it in Settings → Firmware → “Allow flashing older versions”. The “Show a warning” checkbox adds a confirmation before starting. The headset may reject such a build, and the version will not change.

If the headset runs firmware 50 or older, QAD offers to install intermediate version 71 first. It can also be downloaded with the “Download v71” button in the Up-to-date panel.

The Headset, File analysis and Pre-flight checks panels can be copied with their respective buttons.

##### If something goes wrong

- The headset is not visible in Bootloader — check the cable and drivers in Service → Connection.
- `adb sideload` finished but the version did not change — the headset rejected an older build. Use a newer file.
- The headset is stuck — hold the power button for 10–15 seconds.
- A red fastboot line during rescue — stop and reboot the headset.
- Details are in `firmware.log` next to `settings.ini` and in the Help window.

---

#### 19. Streaming, profiles and multi-streaming

Streaming is in Service → Display and media → Streaming card. Connect a headset, select it in the list and click View or Control. View only shows the screen; Control also passes the mouse and keyboard, and left `Alt` releases the cursor. Video recording saves an MP4 to `Media\VideoShots`, and Stop closes scrcpy gracefully so the file is finalized.

##### Streaming profiles

1. Click Profiles....
2. Create a profile or copy a built-in preset.
3. Configure video, audio, controls, window and transport.
4. Click Add to launch list. The list holds up to 10 profiles and they are numbered from 1.

The built-in Balance, Quality, Economy and Full frame presets are read-only. A user profile stores the aspect, crop, bitrate, size, codec, frame rate, angle, mouse, keyboard, gamepad, transport, window and note. There are three audio modes: PC, PC + headset and Headset; the audio codec is Opus, AAC, FLAC or RAW, and the bitrate is 16-512 kbps. The scrcpy launch command can be copied with the Copy command button.

If a modified profile is closed, QAD asks "Save changes?" with Yes, No and Cancel. Profiles and the launch list live in `scrcpy_profiles.json`; JSON import and export are available there too.

##### Multi-streaming

Multi... opens a window listing every connected headset. Each has its own status (Not running, Running, Stopped, Launch error), a profile selector with numbers and names, and View, Control, Video recording, Stop and To preview buttons. One headset can be stopped without touching the others.

The 400x225 preview is captured from the scrcpy window and refreshes automatically or with Refresh preview. Clicking the preview restores the streaming window; for a stopped headset, it starts a new session with the selected profile. Single preview shows the picture for only one headset.

##### To preview and closing the window

- To preview moves the scrcpy window off-screen without stopping the stream. The preview keeps updating, and clicking it restores the window.
- Keep streaming when the window closes automatically restarts a closed window in preview mode with the same profile.
- An explicit Stop does not trigger a restart.
- Closing the window still terminates the scrcpy process: with the toggle enabled there is a short pause before the restart, and recording starts a new file.

#### 20. Monitoring, cameras, controllers and Meta servers

![Service window: diagnostics and tools](screenshots/en/service.png)


- **Service → Diagnostics → Component monitoring** - temperature, fan, charge, voltage, current and other values in real time; interval, pause, refresh and CSV export.
- **Service → Diagnostics → Cameras** - checks physical and logical cameras, calibration, CSI errors and active clients, with a live frame test and report.
- **Service → Diagnostics → Controllers** - controller passport, 6DoF statistics, loss and recovery, synthetic steps and a summary report.
- **Service → Diagnostics → Meta servers** - 36 servers, purpose, task grouping, availability checks, deep TLS check and TCP/NTP ports.
- **Meta servers → Locations** - POPs from `dumpsys OculusUpdater` and a bugreport, cached in `Tools\Diagnostics\meta_pops.json`, the `Tools\Diagnostics\oculus_edges.json` snapshot (172 names and 96 locations) and DNS/TCP checks with Scan names. In the Excluded list a separate Check excluded button checks only the excluded nodes.

#### 21. Telegram

![Telegram downloader window](screenshots/en/telegram.png)


The **Telegram** tab sits at the right edge of the tab strip and opens a separate downloader window for files from Telegram channels.

##### Signing in

- On first launch QAD looks for an existing Quas TG Downloader session and offers to import it.
- Without a session, sign in by phone number: press Send code, enter the code from the Telegram app, and the password as well if two-step verification is enabled.
- The session is stored in the `telegram/` folder next to QAD and encrypted with Windows DPAPI.
- The `api_id` and `api_hash` keys (`app_id` / `app_hash`) are not built into QAD: **before signing in**, create your own application at my.telegram.org and enter the keys in Telegram settings. The settings window has a step-by-step guide: 1) open https://my.telegram.org and sign in by phone number (the code arrives in the Telegram client, not by SMS); 2) open Development Tools → API development tools → App Configuration, enter App Title and Short name (short Latin name), choose Android and click Create application; 3) copy `api_id` (number) and `api_hash` (32 characters) into the fields below and click Save. Keys are stored encrypted (DPAPI) in `telegram/credentials.bin` and never written to `telegram.json`; the Clear keys button removes them. Telegram is unavailable without keys, and an old `telegram.json` with keys is migrated there automatically on launch.
- You can sign out in Telegram settings with the Sign out button; when the account is not connected, the same button reads Sign in and opens the sign-in window.
- The api_id and api_hash fields in settings are empty — keys are not built into QAD. Get your own at my.telegram.org (API development tools), enter both fields and press Save: they are stored encrypted (DPAPI) in `telegram/credentials.bin`; the Clear keys button removes them. Telegram is unavailable without keys.

##### Scanning a channel

- In the Channel field enter `@username`, a `https://t.me/name` link or Saved Messages.
- Scan reads only new messages; Full scan re-reads the whole channel.
- When the network is unavailable the window shows the saved channel cache.
- Search matches names, and the filters narrow down the category and minimum size.

##### Files and categories

- Files are shown as a list: flat by default, or as a category tree (games, test files, video, photo, audio, archives, documents, programs, other) when Show categories is enabled in settings.
- Clicking a column heading (Archive / file, Size, Parts, Category, Date) sorts the list; a second click reverses the order and an arrow shows the current one.
- Multi-volume archives (`.001`, `.part01.rar`, `.z01`, `.r00`) are merged into one archive and expand into their parts.
- A missing first volume and exact duplicates are visible in the list.
- A category can be assigned manually and is preserved on the next scan.
- The window layout: the file list is on top, the downloads panel is under it, the selected game with its cover and buttons is on the right (buttons are pinned to the bottom of the panel), and the log is at the bottom. The Cancel, Pause, Start and Open folder buttons sit at the bottom under the downloads panel; rows of the file and download lists alternate in background.

##### Game card

- The card to the right of the list shows the selected game: cover, title, package and version.
- Trailer opens the video in the browser, Description shows the text with a Translate button, and Info lists the game details.
- If the game was not recognised, press Bind and pick it in the full list with search. The binding is saved and remembered for that archive.
- ☆ adds the game to Favourites; pressing it again removes the game.

##### Favourites and channels

- The Favourites category shows the starred games of the current channel; all starred games go to the Favourites tab of the downloads panel (including games from different channels), and Start on that tab downloads all of them.
- The Channels button lists the account channels: mark the ones you need, enable Show only selected to narrow the list, and press Switch to show the archives of the chosen channel. The current starred channel is highlighted green bold on a blue background instead of yellow.

##### Downloading

- Double-clicking a game in the list (or Add to downloads in the context menu) only adds it to the Selected tab of the downloads panel — downloading does not start.
- The Start button starts downloading the active tab: in the Selected tab everything it contains, in the Favourites tab all favourite games, including games from different channels. When the active tab of the downloads panel has no files, the Start button is disabled. The separate Download selected and Download favourites buttons are gone.
- The downloads panel sits under the file list and has two tabs: Selected and Favourites. Cancel, Pause, Start and Open folder are at the bottom under it; Start is enabled only when the active tab has files.
- Double-clicking a row or using its context menu in the downloads panel removes the game from the tab (for favourites it also removes the star).
- Mark one or several rows in the downloads panel and press Cancel to stop only those downloads; with nothing marked all downloads are cancelled.
- Right-clicking the game list opens a menu: Copy name, Add to downloads, Add to Favorites.
- Progress, speed and remaining time are shown per download and for the whole batch.
- Pause suspends downloading; partially downloaded `.part` files resume from where they stopped.
- By default files are saved to `<QAD downloads folder>\Telegram`, one folder per archive.
- The folder, number of simultaneous downloads, streams per file and application credentials can be changed in Telegram settings. Streams per file (1–8, files over 4 MB) downloads one large file in several Telethon streams: segments are written to `.partN`, resumed after an interruption and merged into the final file. Scan comments (files from post comments), Always show Bind on game cards and Show categories (off by default) are enabled there as well.
