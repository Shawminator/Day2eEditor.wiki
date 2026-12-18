# Installation

## What you need

- Windows 10 or 11, 64-bit
- The [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0).
  On that page, pick **.NET Desktop Runtime** under "Run desktop apps", Windows x64.
- An internet connection on first start, to download the plugins

## Installing

1. Download `Day2eEditor.zip` from the
   [Day2eEditor release](https://github.com/Shawminator/Day2eEditor/releases/tag/Day2eEditor).
2. Extract it to a plain folder of its own, for example `C:\Day2eEditor`, or
   `D:\Day2eEditor` on a second drive. See [Where to install](#where-to-install) for
   folders to avoid.
3. Run `Day2eEditor.exe`.

## Where to install

The editor updates its own files and keeps its data next to the exe, so it needs a
folder that only it uses and that nothing else locks or moves.

**Avoid:**

- **`Program Files`**: Windows blocks programs from writing there, so updates fail.
- **Folders synced by OneDrive** (or Dropbox, Google Drive and similar). OneDrive often
  backs up `Documents`, `Desktop` and `Pictures` without asking. Look for a cloud icon
  or a "Status" column on the folder in File Explorer. Syncing causes problems because:
  - OneDrive briefly locks files while it uploads them, so an update can fail when it
    swaps in a new `Core.dll` or plugin.
  - With **Files On-Demand**, OneDrive may keep only an online placeholder of a file you
    haven't used for a while, and the editor can't load a DLL that isn't on the PC.
  - If the editor saves `projects.json` or the File Manager's tracker files while
    OneDrive is syncing them, OneDrive can create copies such as `projects-PCNAME.json`.
    The editor then reads a different file from the one you edited.
  - Map addons (30 to 120 MB each) and project folders are uploaded to your OneDrive
    and take up its storage.

**Good places:** `C:\Day2eEditor`, `C:\Users\<you>\Day2eEditor` (your user folder
itself isn't synced, only folders like Documents and Desktop inside it), or a second
drive such as `D:\Day2eEditor`.

The same goes for your **project folders** (each project's Project Root). Keep them
outside OneDrive too, for example `C:\DayZProjects\MyServer`. The File Manager writes
many files into them, and compares their times with the server's.

On first start the editor downloads the three plugins it always needs: Project Manager,
DayZ File Manager and Economy Manager. Other plugins and map addons are installed from
the [[Project Manager]].

## What's in the folder

| Item | What it is |
|---|---|
| `Day2eEditor.exe` | The editor |
| `Core.dll`, `CoreUI.dll` | Shared code used by the editor and all plugins |
| `Plugins\` | Installed plugins |
| `MapAddons\` | Installed map images, plus `mapaddons.json` listing their versions |
| `Projects\` | Your projects (`projects.json`) |
| `Updater\` | Helper that installs updates of the editor itself |
| `Data\` | Lookup lists (map sizes, class names) and update records |
| `pendingUploads.json`, `syncState.json` | What the File Manager tracks: files waiting to upload and the last sync times |
| `Temp\` | Downloads in progress |

To move the editor to another PC, copy the whole folder.

## Uninstalling

Delete the folder. The editor doesn't install anything elsewhere.
