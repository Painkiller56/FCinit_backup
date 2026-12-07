# FCinit – FreeCAD Settings Backup & Restore

**Macro:** `FCinit.FCMacro` · **Version:** 3.0.6 · **Requires:** FreeCAD 1.1 or later

FCinit is a single-file FreeCAD macro that backs up and restores your FreeCAD
settings, add-ons and macros as zip files. A backup can be restored on any
supported system: a backup made on Windows can be restored on Linux (native,
AppImage, Flatpak or Snap) or macOS, and the other way round. FCinit puts every
part in the right folder for the computer you restore on and translates the
folder paths stored in your settings.

> **Status:** Version 3.0 has passed automated tests of the backup and restore
> engine on Linux with a simulated FreeCAD, including restoring Windows backups
> and backups made by version 2.x. The user interface and the restart on a real
> FreeCAD have not been tested with this version yet. macOS has **not** been
> tested on a real system. Before your first restore, make a manual backup.

## What's new in 3.0

- **Cross-platform restore.** Backups are stored by part (settings, add-ons,
  macros, other data) instead of by folder, so each part is restored to the
  matching folder of the FreeCAD you are running.
- **Path translation.** Paths in `user.cfg` and `system.cfg` (macro folder,
  recent files, add-on locations) are translated to the new computer. Paths
  that cannot be translated are listed in the status window.
- **Correct Windows folders.** On Windows, settings, add-ons and macros are read
  from `%APPDATA%\FreeCAD`. Version 2.x used `%LOCALAPPDATA%\FreeCAD` for the
  data folder, which mostly contains caches.
- **Custom macro folder.** If you set your own macro folder in the
  preferences, it is backed up too.
- **Merge or Replace exactly.** You choose whether files that are not in the
  backup are kept or deleted.
- **Permissions and modification times** are kept, so executable scripts in
  add-ons still work on Linux and macOS.
- **Warning for compiled add-ons.** When you restore a backup from another
  operating system, add-ons with compiled files (`.pyd`, `.so`, `.dylib`) are
  listed. Reinstall them with the Addon Manager.
- **No automatic safety backup.** FCinit no longer creates a backup before a
  restore. Click **Backup** first if you may want to undo a restore.
- **Backward compatible.** Backups made by FCinit 1.x and 2.x can still be
  restored and are converted while restoring. FCinit 2.x cannot restore
  backups made by 3.0.
- **Modernised code.** The macro uses Python 3.10+ features and
  FreeCAD's PySide layer (PySide6), and it backs up and restores in a background
  thread, so FreeCAD stays responsive.

---

## 1. Installation

1. Copy `FCinit.FCMacro` into your FreeCAD user macro folder. You can find
   the path in FreeCAD under **Macro → Macros…** ("User macros location").
2. In FreeCAD, open **Macro → Macros…**, select `FCinit.FCMacro` and click
   **Execute**.
3. Check that the status window shows `FCinit macro version 3.0.6`. If it shows
   an older version, FreeCAD is still running an old copy.

Optional: add the macro to a toolbar via **Tools → Customize → Macros**.

**Upgrading from an earlier version:** the macro file used to be called
`FCinit_backup.FCMacro`. Delete that file from the macro folder so that the old
version is not run by mistake. If you had it on a toolbar, remove that entry and
add `FCinit.FCMacro` instead. Your backups and settings are kept.

## 2. First run

The first time you run the macro, a **Setup** dialog asks where to store backups.
The default folder is `~/FCinit` (on Windows: `C:\Users\<you>\FCinit`).
If the folder does not exist, the macro creates it.

The setting is saved in `FCinit_config.json` in the FreeCAD settings folder.
To change it later, click **Settings** in the main window.

## 3. Supported environments

FCinit asks the running FreeCAD for its folders. This also covers portable
installations and versioned user folders. If FreeCAD does not report a folder,
these defaults are used:

| Platform | Install type | Settings folder | Data folder (contains `Mod`, `Macro`) |
|---|---|---|---|
| Linux | native / AppImage | `~/.config/FreeCAD` | `~/.local/share/FreeCAD` |
| Linux | Flatpak (`org.freecad.FreeCAD`) | `~/.var/app/<id>/config/FreeCAD` | `~/.var/app/<id>/data/FreeCAD` |
| Linux | Snap | `~/snap/freecad/current/.config/FreeCAD` | `~/snap/freecad/current/.local/share/FreeCAD` |
| Windows | – | `%APPDATA%\FreeCAD` | `%APPDATA%\FreeCAD` (same folder) |
| macOS | – | `~/Library/Preferences/FreeCAD` | `~/Library/Application Support/FreeCAD` |

On Linux, the macro respects `XDG_CONFIG_HOME` and `XDG_DATA_HOME` when they are
set. The main window shows the settings, data, add-ons and macro folders that
were detected.

## 4. Main window

| Control | Action |
|---|---|
| **Backup** | Creates a new backup |
| **Restore** | Restores the backup selected in the list (double-clicking a backup does the same) |
| **Restore from file...** | Restores a backup zip from any location |
| **Settings** | Changes the backup folder |
| **Close** | Closes the window |
| Progress bar | Shown while a backup is created, checked or restored |

The window remembers its size and position.

### Backup list

- Each row shows the name, date, size and the start of the description
  (up to 50 characters).
- Hover over a row to see a **tooltip** with the file name, date, size,
  FreeCAD version, platform, install type, backup format and full description.
- **Right-click** a row for these options: *Restore*, *Rename*, *Delete*,
  *Open backup folder*.
- **Keyboard shortcuts:** `F2` renames the selected backup. `Delete` deletes it
  after you confirm.

## 5. Creating a backup

1. Click **Backup** and confirm.
2. If a project is open, the macro offers to save it (*Save* / *Don't save* /
   *Cancel*).
3. Enter a file name. The default is `FCinit_YYYYMMDD_HHMMSS.zip`. Backups
   named `FCinit_backup_...` or `FCinit_pre_restore_...` by earlier versions are
   still recognised, and their date is read from the name.
4. Optionally enter a **description**, for example "Before installing Assembly4".
5. The result appears in the status window, and the window stays open.

The zip file contains:

- `config/` – settings (`user.cfg`, `system.cfg`, keybindings)
- `mod/` – add-ons from the user `Mod` folder
- `macro/` – macros from your macro folder (also a custom one)
- `data/` – other files from the data folder, for example saved preference packs
- `FCinit_manifest.json` – description, creation time, FreeCAD version,
  platform, install type, home folder and the original folders

On Windows, settings and data share one folder, so `data/` is not created and
those files are stored in `config/`. When such a backup is restored on Linux or
macOS, only the `*.cfg` files go to the settings folder. Everything else goes
to the data folder.

The following are **not** backed up because FreeCAD regenerates them: `.cache`,
`Cache`, `cache`, `__pycache__`, `.mypy_cache`, `.pytest_cache`,
`AddonManager`, `.git`. FCinit's own configuration is also left out.

There is no limit on the number of backups. Delete old ones from the list when
you no longer need them.

## 6. Restoring

1. Select a backup and click **Restore**, or click **Restore from file...**.
   The backup is checked first.
2. **Compatibility check:** If the backup was made with a different FreeCAD
   version, operating system or install type, you see what differs and how it
   is handled, and you can cancel. Add-ons with compiled files from another
   operating system are listed. For backups without a manifest, the macro asks
   you to confirm before continuing.
3. **Restore options:**
   - Choose the parts to restore: *Settings*, *Add-ons*, *Macros*,
     *Other data files*. Parts that are not in the backup are greyed out.
   - Choose the mode:
     - **Merge** (default) – files from the backup overwrite existing files.
       Files that are not in the backup are kept.
     - **Replace exactly** – the selected parts become exactly as in the
       backup. For example, add-ons installed after the backup was made are
       deleted. Caches, FCinit's own files and the backup folder are never
       deleted. If an unselected part shares a folder with a selected part (for
       example settings and data on Windows), that folder is merged instead and
       the status window says so.
4. Confirm the restore. **It cannot be undone.** If you may want to go back,
   cancel and click **Backup** first.
5. If a project is open, the macro offers to save it.
6. The backup is unpacked into a temporary folder in the backup folder, and the
   stored paths are translated. Then the files are copied into place, FreeCAD
   closes and restarts, and the open project(s) are reopened.

### Path translation

These folders in the backup are mapped to the matching folders on this
computer: settings, data, add-ons, macros and the home folder. A stored path
that starts with one of them is rewritten, for example:

| Backup (Windows) | Restored on Linux |
|---|---|
| `C:/Users/bob/AppData/Roaming/FreeCAD/Macro/` | `/home/bob/.local/share/FreeCAD/Macro/` |
| `C:\Users\bob\Documents\part.FCStd` | `/home/bob/Documents/part.FCStd` |
| `D:\Projects\part.FCStd` | unchanged (listed as a warning) |

Windows paths are compared without regard to upper and lower case. Every rule
that is used is written to the status window.

### How the restart works

| Environment | Method |
|---|---|
| Linux (native, AppImage, Flatpak, Snap) and macOS | The files are copied while FreeCAD is running. Files are replaced through a rename, which is safe for loaded add-on libraries. FreeCAD then exits without saving its settings, so the restored files are kept. A helper script starts FreeCAD again (on the host for Flatpak) |
| Windows | The files are copied while FreeCAD is running. Add-on libraries that FreeCAD has loaded cannot be overwritten, so they are renamed aside (`*.fcinit-old`) and replaced. FreeCAD then exits at once without saving its settings. A `.bat` helper notices the exit immediately and deletes the renamed copies. Only files that could not be replaced at all are copied again with `robocopy` (`/E` for Merge, `/MIR` for Replace exactly) and restarts `FreeCAD.exe` with the open documents |

The open documents are reopened by a one-time startup hook
(`FCinit_reopen_once`). The hook opens your documents once and then removes
itself. It runs about 0.5 seconds after FreeCAD's window is ready. On Windows the
documents are also passed to `FreeCAD.exe` directly; the hook then only opens
files that are not already open. A log of each restore is
written to `FCinit_restore.log` in the backup folder.

### Undoing a restore

FCinit does not create a backup automatically before a restore. To be able to
undo a restore, click **Backup** before you restore. To undo, restore that
backup with **Replace exactly**.

## 7. Troubleshooting

| Problem | What to do |
|---|---|
| The status window shows an old version | Replace the file in the user macro folder and restart FreeCAD |
| The restart takes 10–15 s | Normal: FreeCAD's own start takes most of it. `FCinit_restore.log` has a time stamp for every step |
| FreeCAD does not restart | Start it manually. The files are already restored. Check `FCinit_restore.log` |
| The project is not reopened | Open it manually and check `FCinit_restore.log`. The hook writes `loaded by FreeCAD`, `timer started`, `timer fired` and then one line per document |
| You see a compatibility warning | Settings usually carry over between versions. Reinstall the listed add-ons with compiled files |
| A path in the settings still points to the old computer | It was outside the mapped folders (see the warnings in the status window). Change it in the preferences |
| "Open backup folder" does nothing | Open the backup folder manually. Its path is shown in the main window |
| Flatpak: FreeCAD does not restart | Allow host access once: `flatpak override --user --talk-name=org.freedesktop.Flatpak org.freecad.FreeCAD` |

When reporting a problem, include `FCinit_restore.log` and the lines from the
status window.

## 8. Requirements

- FreeCAD 1.1 or later (Python 3.10 or later, PySide6 through FreeCAD's PySide
  layer)
- Write access to the backup folder
- Flatpak only: `flatpak-spawn --host` must be available for the automatic restart

## Changelog

- **3.0.6** – Macro file renamed to `FCinit.FCMacro`. New backups are named
  `FCinit_YYYYMMDD_HHMMSS.zip`; the older `FCinit_backup_...` and
  `FCinit_pre_restore_...` names are still recognised.
- **3.0.5** – Windows: locked add-on libraries are renamed aside and replaced
  during the restore, so the slow copy after FreeCAD has exited is normally not
  needed. FreeCAD's own start (about 10 s) is now most of the restart time.
- **3.0.4** – Windows: the helper no longer copies all files again after
  FreeCAD has exited (about 30 s on a test system). It only does so when some
  files were locked during the restore, and then uses 8 threads.
- **3.0.3** – Faster restart on Windows: FreeCAD exits at once instead of a
  normal shutdown, the helper waits for the exit with PowerShell `Wait-Process`
  (polling with `tasklist` as fallback) and no longer pauses afterwards, and
  the reopen hook waits 0.5 s. The log now has a time stamp for every step.
- **3.0.2** – Reopen hook rewritten: the timer is kept alive, the hook no longer
  depends on how FreeCAD runs `InitGui.py`, every step is logged, and a hook
  older than 15 minutes removes itself without opening anything. The Windows
  log now lists the documents to reopen and the full restart command.
- **3.0.1** – Windows: documents are reopened about 1.5 s after FreeCAD has
  started (was 12 s), and the helper waits 1 s less before restarting FreeCAD.
- **3.0.0** – Cross-platform restore with per-part zip layout and path
  translation; correct Windows folders; custom macro folder backed up;
  Merge / Replace exactly; permissions and modification times kept; warning for
  compiled add-ons; automatic pre-restore backup removed; one mechanism for
  F2/Delete; background thread; requires FreeCAD 1.1.
- **2.1.1** – Delete key works to delete backups.
- **2.1** – PySide2 removed; path handling rewritten with pathlib.
- **2.0.2** – Tested on FreeCAD 26.3 RC3; Windows restart and reopen tested.
- **2.0** – Pre-restore backup, compatibility warning, descriptions, partial
  restore, restore from any zip, progress bar.
