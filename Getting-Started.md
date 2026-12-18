# Getting Started

This walks through setting up a server from scratch.

## 1. Create a project

A project is one server mission: a folder on your PC that holds a copy of the server's
files, plus how to connect to the server.

1. Open **Project Manager**.
2. Fill in the project details:
   - **Project Name**: anything you like.
   - **Project Root**: the folder on your PC for this server's files. It holds
     `mpmissions\<mission>` and your profile folder, like the server itself. Pick a
     folder outside OneDrive, such as `C:\DayZProjects\MyServer`: see
     [Where to install](Installation#where-to-install).
   - **MPMission Path**: the mission folder name, e.g. `dayzOffline.chernarusplus`.
   - **Profile Path**: the profile folder name.
   - **Project Type**: **Create Blank** for an empty project you'll download into, or
     **Create Project to Existing Project Files** if the server's files are already in
     the project root.
3. Click **Create Project**.

The map is worked out from the mission name. If its map addon isn't installed yet, it's
downloaded for you. See [[Map Addons]].

## 2. Connect to your server

In the Project Manager's **Server Connection Settings**, enter:

- **Connection Protocol**: FTP, FTPS (FTP over TLS) or SFTP (SSH). Ask your host which
  they support. SFTP and FTPS keep your password safe on the way.
- **Host**, **Port** (21 for FTP and FTPS, 22 for SFTP), **Username**, **Password**
- **Server Root**: the folder on the server that holds `mpmissions` and the profile
  folder. If you don't know it, leave it empty: you'll pick it in step 3.

Click **Save Changes**, then **Set as Active**.

## 3. Set the server root

This step is required: every download and upload finds the server's files from the
Server Root, as `<Server Root>/mpmissions/<mission>` and `<Server Root>/<profile>`.

1. Open **DayZ File Manager**.
2. Use **Connection > Test Connection** to check the connection details work.
3. Use **Connection > Set up Remote Root**. A browser of your server opens:
   - Double-click folders to go into them, and `..` to go back up.
   - Go into the folder that **contains** `mpmissions` and your profile folder. Don't go
     into `mpmissions` itself.
   - Click **+** to put that folder in the **Root Folder** box, then **Continue**.

The folder is saved as the project's Server Root, and shows in the Project Manager. If
`mpmissions` is at the very top of your server, leave the Root Folder box empty.

## 4. Download the server's files

In **DayZ File Manager**, use **Download > Download All** to copy the server's mission
and profile folders into your project. This replaces what's in those folders on your PC.

## 5. Edit

Open **Economy Manager**, or **Expansion Manager** for Expansion servers, and make your
changes. Each file you save is recorded as waiting to upload.

## 6. Upload

Back in **DayZ File Manager**, the changed files are listed. Use **Sync To Server > Upload All**, or
tick files and use **Sync To Server > Upload Checked**. Restart the DayZ server to load the changes.

If someone changed a file on the server since you last synced, the File Manager shows
both versions side by side and you choose which to keep. See [[DayZ File Manager]].
