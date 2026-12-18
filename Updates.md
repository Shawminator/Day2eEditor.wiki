# Updates

Every time it starts, the editor checks for updates and installs them.

| What | How it updates |
|---|---|
| The editor itself | Downloaded, then the editor closes and the Updater window replaces the files and starts it again |
| Core and CoreUI | Downloaded, then the editor restarts |
| Plugins | Installed plugins update before they load |
| Map addons | Installed maps update when a new version is out |

Every download is checked against a SHA-256 checksum before it's used, so a broken
download is never installed.

## When something goes wrong

- **No internet:** the editor starts as normal, with no message. The Project Manager
  lists plugins and maps from the last check.
- **A download fails:** the other updates still go ahead, and one message lists what
  failed. It's tried again on the next start.
- **An update doesn't take:** if the editor still reports the old version after
  restarting (for example, a file couldn't be replaced), that version isn't tried again.
  A message explains, and the next release is tried as normal. Download the zip from the
  releases page to update by hand.

## Updating by hand

Download `Day2eEditor.zip` from the
[releases page](https://github.com/Shawminator/Day2eEditor/releases/tag/Day2eEditor) and
extract it over your install. Your projects, plugins and maps are kept.
