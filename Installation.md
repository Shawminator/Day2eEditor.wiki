# Installation

## What you need

- Windows 10 or 11, 64-bit
- The [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0).
  On that page, pick **.NET Desktop Runtime** under "Run desktop apps", Windows x64.
- An internet connection on first start, to download the plugins

## Installing

1. Download `Day2eEditor.zip` from the
   [Day2eEditor release](https://github.com/Shawminator/Day2eEditor/releases/tag/Day2eEditor).
2. Extract it to a folder you can write to, such as `Documents\Day2eEditor`.
   Don't use `Program Files`: the editor updates its own files and keeps its data next
   to the exe, and Windows blocks both there.
3. Run `Day2eEditor.exe`.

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
