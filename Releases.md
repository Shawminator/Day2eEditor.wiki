# Releases

Releases are automatic: every push to `master` builds the parts that changed, gives them
a new version number and publishes them. Users get them the next time the editor starts.

Full details are in the repository:
[build/README.md](https://github.com/Shawminator/Day2eEditor/blob/master/build/README.md).

## In short

- **Push to `master`** to release. Work on another branch to push without releasing.
- **Only changed parts** are released: the main program, Core, CoreUI and each plugin
  separately. A Core change releases everything; a CoreUI change releases the main
  program and the plugins.
- **Version numbers** go up by one each release (1.0.4 to 1.0.5). For 1.1.0 or 2.0.0,
  set it in the project's `.csproj` before pushing.
- **New plugins** in `Plugins\` are published on their first push, unless listed in
  `$excludedPlugins` in `build\release.ps1`.
- **Map addons** are uploaded by hand, with their version and checksum updated in
  `Manifest.json`.
- **Dry run:** GitHub > Actions > Release > Run workflow shows what would be released
  without publishing.

After each release, run `git pull`: the release commits its version changes to `master`.
