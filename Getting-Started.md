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
  folder. For many hosts this is `/` or the server's own folder.

Click **Save Changes**, then **Set as Active**.

## 3. Download the server's files

1. Open **DayZ File Manager**.
2. Use **Connection > Test Connection** to check the details work.
3. Use **Download > Download All** to copy the server's files into your project.

## 4. Edit

Open **Economy Manager**, or **Expansion Manager** for Expansion servers, and make your
changes. Each file you save is recorded as waiting to upload.

## 5. Upload

Back in **DayZ File Manager**, the changed files are listed. Use **Sync To Server > Upload All**, or
tick files and use **Sync To Server > Upload Checked**. Restart the DayZ server to load the changes.

If someone changed a file on the server since you last synced, the File Manager shows
both versions side by side and you choose which to keep. See [[DayZ File Manager]].
