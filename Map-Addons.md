# Map Addons

The map views (spawn points, events, territories, safe zones and so on) need an image of
the map and a matching `.xyz` height file. These come as map addons.

| Map addon | Map |
|---|---|
| CharnarusPlusMapAddon | Chernarus |
| EnochMapAddon | Livonia |
| SakhalMapAddon | Sakhal |
| CapareMapAddon | Capare |

## Installing

- When you create a project, its map addon is downloaded if it isn't installed.
- Or install one from the **MapAddons** list in the [[Project Manager]].

Map addons are large (30 to 120 MB). They go into the `MapAddons` folder and are updated
automatically when a new version comes out.

## Other maps

For a map without an addon:

1. Have your server write a map output (`map_output.txt` in its profile folder), then
   fetch it with **Download > Download Map Output** in the [[DayZ File Manager]].
2. In the Project Manager, use **MapOutput to XYZ** to make the `.xyz` file.
3. Use **Import Map For Current Project** and pick a PNG image of the map.

The map size comes from `Data\MapSizes.txt`. If your map isn't listed there, the
console says so; set the size in the Project Manager.
