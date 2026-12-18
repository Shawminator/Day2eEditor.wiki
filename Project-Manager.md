# Project Manager

The Project Manager holds your projects and installs plugins and maps. It always opens
first.

## Projects

The **Projects** list shows every project. Select one to see and change its details.

| Setting | Meaning |
|---|---|
| Project Name | Shown in the list and the status bar |
| Project Root | Folder on your PC holding the server's files |
| MPMission Path | Mission folder inside `mpmissions`, e.g. `dayzOffline.enoch` |
| Profile Path | The server's profile folder, inside the project root |
| Relative Map Path | Map image used by the map views (set from the mission name) |
| Project Type | When creating: **Create Blank** starts an empty project, **Create Project to Existing Project Files** uses server files already in the project root |

- **Create Project** adds a new project.
- **Save Changes** saves the selected project. Renaming a project keeps its tracked files.
- **Set as Active** makes it the project the other plugins work on. The status bar shows
  the active project.
- **Remove** deletes a project. You're asked whether to keep its files on your PC.

## Server connection

Each project has its own **Server Connection Settings**: protocol (FTP, FTPS or SFTP),
host, port, username, password and the **Server Root**: the folder on the server that
holds `mpmissions` and the profile folder. If you don't know it, leave it empty and
pick it by browsing the server with **Connection > Set up Remote Root** in the
[[DayZ File Manager]]. Passwords are stored on your
PC with the project. The 🙈 button shows or hides the password.

## Plugins

The **Plugins** list shows every plugin that can be downloaded. Right-click one:

- **Download and Install** downloads it. It appears in the main window after a restart.
- **Remove** marks it for removal; it's deleted the next time the editor starts.

Project Manager, DayZ File Manager and Economy Manager are always installed: if one is
removed, it's downloaded again on the next start.

## Map addons

The **MapAddons** list shows the available maps, and which are installed. Right-click to
install or remove one. A map used by one of your projects can't be removed.

- **Import Map For Current Project** uses your own map image for the active project.
- **MapOutput to XYZ** makes the `.xyz` file the map views need, from the `map_output.txt` in the active project's profile folder (get it with **Download > Download Map Output** in the [[DayZ File Manager]]).

See [[Map Addons]].
