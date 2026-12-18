# Making a Plugin

Plugins are .NET 9 WinForms class libraries that the editor loads from its `Plugins`
folder. Each one adds a button to the main window and opens its own form.

The full steps are in the repository:
[Templates/TemplatePlugin/README.md](https://github.com/Shawminator/Day2eEditor/blob/master/Templates/TemplatePlugin/README.md).
In short:

1. Copy `Templates\TemplatePlugin` to `Plugins\MyNewPlugin` and rename the project file
   to `MyNewPlugin.csproj`.
2. Add it to `Day2eEditor.sln` under the **Plugins** solution folder.
3. Rename the template's classes, and set the plugin identifier to `MyNewPlugin`:
   `[PluginInfo("My New Manager", "MyNewPlugin")]`.
4. Build and run the editor from Visual Studio to try it.
5. Push to `master` to publish it. See [[Releases]].

## How the editor finds a plugin

At startup the editor loads every DLL in `Plugins\` and looks for classes that implement
`IPluginForm` and carry a `[PluginInfo(name, identifier, icon)]` attribute:

- `name` is the text on the button.
- `identifier` must equal the project and DLL name.
- `icon` (optional) is an embedded PNG, written `Namespace.FileName.png`.

`GetForm()` returns the form shown when the button is clicked.

## Using the editor's services

Plugins reach shared services through `AppServices.GetRequired<T>()`, for example:

- `ProjectManager`: the projects and the active project
- `UploadTrackerService`: record files for the File Manager to upload
- `IHostShell`: the main window, e.g. `SetStatusText(...)`

Forms should be made in the Visual Studio designer and follow the look of the forms in
`CoreUI\Forms` (borderless, dark title bar, flat buttons).
