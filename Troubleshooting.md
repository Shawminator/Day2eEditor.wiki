# Troubleshooting

**The editor doesn't start, or says .NET is missing.**
Install the [.NET 9 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/9.0).

**Updates fail every time, or files can't be written.**
The editor's folder must be writable. Move it out of `Program Files` to somewhere like
`Documents\Day2eEditor`. Some antivirus programs lock freshly downloaded DLLs: allow
the folder.

**A plugin is missing from the main window.**
Install it from the [[Project Manager]]'s Plugins list, then restart the editor.

**"Could not read projects.json" at startup.**
The file was damaged. The editor kept a copy next to it named
`projects.unreadable-<date>.json`; send it on Discord if you need the projects back.
The same goes for the File Manager's `pendingUploads.json`.

**Test Connection fails.**
Check the protocol and port with your host: 21 for FTP and FTPS, 22 for SFTP. Some hosts
only allow SFTP, or need FTPS.

**The map view is empty.**
Install the map addon for the project's map: [[Map Addons]].

**Show Console** in the main window shows what the editor is doing, including update
and transfer messages. It helps when reporting a problem.

Still stuck? Ask on [Discord](https://discord.gg/5EHE49Kjsv) or open an
[issue](https://github.com/Shawminator/Day2eEditor/issues).
