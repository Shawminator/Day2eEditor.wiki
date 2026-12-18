# DayZ File Manager

The File Manager moves files between your project folder and the server, and keeps
track of what changed.

## Change tracking

Whenever a plugin saves a file, it's recorded as **waiting to upload**. The list shows
every file that needs action, coloured by what will happen:

| Colour | Action | Meaning |
|---|---|---|
| Green | Upload | Changed on your PC; will be sent to the server |
| Red | Remove | Deleted on your PC; will be deleted on the server |
| Blue | Download | Changed on the server; will be copied to your PC |
| Amber | Conflict | Changed on both. You choose which copy to keep |

The tracker remembers the server's file times from your last sync, so it can tell when
someone else (or the server itself) changed a file since then.

## Menus

| Menu | Command | What it does |
|---|---|---|
| Connection | Test Connection | Check the active project's connection details |
| Connection | Set up Remote Root | Choose the folder on the server that matches your project root |
| Download | Download All | Copy the server's mission and profile files into your project |
| Download | Download Map Output | Fetch `map_output.txt` from the server's profile folder (for [[Map Addons]]) |
| Download | Download Attachment Dump | Fetch `DumpAttatch.json` from the server's profile folder |
| Sync To Server | Upload All | Send every listed change to the server |
| Sync To Server | Upload Checked | Send only the ticked files |
| Sync from Server | Check for Changes on Server | Compare the server with your last sync and list what changed there |
| Tracker Files | Clear Files From Tracker | Forget the listed changes without transferring them |

## When you have to choose

Before each transfer the File Manager checks the server. It stops and asks you when:

- **A file changed on both sides.** A compare window opens with your copy and the
  server's copy side by side:
  - Yellow: the line differs
  - Green: the line is only in your copy
  - Blue: the line is only in the server's copy
  - **Next difference (F3)** jumps to the next change.
  - Choose **Keep my copy (upload it)**, **Use the server copy (download it)**,
    **Skip this file**, or **Stop**.
  If both copies turn out identical, nothing is asked.
- **A file waiting to upload is missing on your PC.**
- **A file was deleted on the server** while you have changes waiting for it.
- **You're about to delete a file that changed on the server.**

Nothing is overwritten on either side without you choosing.
