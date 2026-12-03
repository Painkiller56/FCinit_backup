# FCinit – FreeCAD Settings Backup & Restore

**Macro:** `FCinit_backup.FCMacro` · **Version:** 2.1.1

FCinit is a single-file FreeCAD macro that backs up and restores your FreeCAD
settings, add-ons and macros as timestamped zip files. It can restore everything
or only selected parts. After a restore it restarts FreeCAD and reopens the
project you had open.

> **Status:** The macro has passed automated tests on Linux with a simulated
> FreeCAD. Flatpak restore and restart, and the save/reopen flow, have been
> tested by a user. FreeCAD 26.3 RC3 also tested. On Windows, restore with automatic restart and reopening of
> the open project has been tested by a user (v2.0.2). macOS has **not** been
> tested on a real system. Before your first restore, make a manual backup.

2.02
FreeCAD 26.3 tested ok.
According to comments, I instructed the AI ​​to remove PySide2 and use pathlib.

2.1.1
DEL key now works to delete backup files.
---

## 1. Installation

1. Copy `FCinit_backup.FCMacro` into your FreeCAD user macro folder. You can find
   the path in FreeCAD under **Macro → Macros…** ("User macros location").
2. In FreeCAD, open **Macro → Macros…**, select `FCinit_backup.FCMacro` and click
   **Execute**.
3. Check that the status window shows `FCinit macro version 2.0.2`. If it shows
   an older version, FreeCAD is still running an old copy.

Optional: add the macro to a toolbar via **Tools → Customize → Macros**.

## 2. First run

The first time you run the macro, a **Setup** dialog asks where to store backups.
The default folder is `~/FCinit` (on Windows: `C:\Users\<you>\FCinit`).
If the folder does not exist, the macro creates it.

The setting is saved in `FCinit_config.json` in the FreeCAD config folder.
To change it later, click **Settings** in the main window.

## 3. Supported environments

FCinit detects the installation type automatically:

| Platform | Install type | Config folder | Data folder |
|---|---|---|---|
| Linux | native / AppImage | `~/.config/FreeCAD` | `~/.local/share/FreeCAD` |
| Linux | Flatpak (`org.freecad.FreeCAD`) | `~/.var/app/<id>/config/FreeCAD` | `~/.var/app/<id>/data/FreeCAD` |
| Linux | Snap | `~/snap/freecad/current/.config/FreeCAD` | `~/snap/freecad/current/.local/share/FreeCAD` |
| Windows | – | `%APPDATA%\FreeCAD` | `%LOCALAPPDATA%\FreeCAD` |
| macOS | – | `~/Library/Preferences/FreeCAD` | `~/Library/Application Support/FreeCAD` |

On Linux, the macro respects `XDG_CONFIG_HOME` and `XDG_DATA_HOME` when they are
set. The main window shows the detected folders.

## 4. Main window

| Control | Action |
|---|---|
| **Backup** | Creates a new backup |
| **Restore** | Restores the backup selected in the list |
| **Restore from file...** | Restores a backup zip from any location |
| **Settings** | Changes the backup folder |
| **Close** | Closes the window |
| Progress bar | Shown during backup and extraction |

The window remembers its size and position.

### Backup list

- Each row shows the name, date, size and the start of the description
  (up to 50 characters).
- Hover over a row to see a **tooltip** with the file name, date, size,
  FreeCAD version, platform, install type and full description.
- **Right-click** a row for these options: *Restore*, *Rename*, *Delete*,
  *Open backup folder*.
- **Keyboard shortcuts:** `F2` renames the selected backup. `Delete` deletes it
  after you confirm.

## 5. Creating a backup

1. Click **Backup**.
2. If a project is open, the macro offers to save it (*Save* / *Don't save* /
   *Cancel*).
3. Enter a file name. The default is `FCinit_backup_YYYYMMDD_HHMMSS.zip`.
4. Optionally enter a **description**, for example "Before installing Assembly4".
5. The result appears in the status window, and the window stays open.

The zip file contains:

- `config/` – the FreeCAD config folder (preferences, keybindings, `user.cfg`)
- `data/` – the FreeCAD data folder (`Mod/`, `Macro/`, other files)
- `FCinit_manifest.json` – the description, creation time, FreeCAD version,
  platform, install type and the original folders

The following are **not** backed up because FreeCAD regenerates them: `.cache`,
`Cache`, `cache`, `__pycache__`, `.mypy_cache`, `.pytest_cache`,
`AddonManager`, `.git`. FCinit's own config and reopen files are also left out.

There is no limit on the number of backups. Delete old ones from the list when
you no longer need them.

## 6. Restoring

1. Select a backup and click **Restore**, or click **Restore from file...**.
2. **Compatibility check:** If the backup was made with a different FreeCAD
   version, platform or install type, you see a warning and can cancel.
   For backups without a manifest (made by older versions of the macro), the
   macro asks you to confirm before continuing.
3. **Choose what to restore** (all parts are selected by default):
   - Settings (preferences, keybindings)
   - Add-ons / Mod folder
   - Macros
   - Other data files
4. Confirm the restore. If a project is open, the macro offers to save it.
5. **Automatic safety backup:** Before anything is overwritten, FCinit saves
   your current state as `FCinit_pre_restore_<timestamp>.zip` in the backup
   folder. If this step fails, you get a warning and can still continue.
6. FreeCAD closes, the backup is restored, FreeCAD restarts and the open
   project(s) are reopened.

### How the restart works

| Environment | Method |
|---|---|
| Linux native / AppImage | A helper shell script waits for FreeCAD to exit, restores the files and restarts FreeCAD |
| Flatpak / Snap | The files are extracted from inside FreeCAD. A helper script restarts the app on the host after FreeCAD exits |
| Windows | A `.bat` helper waits for FreeCAD to exit, restores the files and restarts `FreeCAD.exe` (found automatically) with the open documents on the command line |
| macOS | Helper script (untested) |

Reopening works through a one-time startup hook (`FCinit_reopen_once`). The hook
opens your documents once and then removes itself. On Windows the documents are
also passed to `FreeCAD.exe` directly; the hook then only opens files that are
not already open. A log of each restore is
written to `FCinit_restore.log`.

### Undoing a restore

Restore the `FCinit_pre_restore_<timestamp>.zip` backup that was created
automatically before the restore.

## 7. Troubleshooting

| Problem | What to do |
|---|---|
| The status window shows an old version | Replace the file in the user macro folder and restart FreeCAD |
| FreeCAD does not restart | Start it manually. The files are already restored. Check `FCinit_restore.log` |
| The project is not reopened | Open it manually and check `FCinit_restore.log` for the reopen hook lines |
| You see a compatibility warning | Settings usually carry over between minor versions. Add-ons may need reinstalling on a different platform or version |
| "Open backup folder" does nothing | Open the backup folder manually. Its path is shown in the main window |

When reporting a problem, include `FCinit_restore.log` and the lines from the
status window.

## 8. Requirements

- FreeCAD with PySide2 or PySide6. The macro has been used with FreeCAD 1.x;
  older releases have not been tested.
- Write access to the backup folder
- Flatpak only: `flatpak-spawn --host` must be available for the automatic restart
