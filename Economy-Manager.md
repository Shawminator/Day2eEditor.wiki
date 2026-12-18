# Economy Manager

The Economy Manager edits the DayZ Central Economy (CE) of the active project's mission.

## Files it edits

| File | What it controls |
|---|---|
| `db\types.xml` | Every item's nominal/min counts, lifetime, restock, categories, usage and value flags |
| `db\events.xml` | Dynamic events: vehicles, helicopter crashes, animals, infected |
| `cfgspawnabletypes.xml` | Attachments and cargo items spawn with |
| `cfgrandompresets.xml` | Reusable attachment and cargo presets |
| `db\globals.xml` | Global CE settings (cleanup timers, limits) |
| `db\economy.xml` | Which CE systems load and save |
| `cfgeconomycore.xml` | CE root classes, defaults and extra files (`ce` folders) |
| `cfglimitsdefinition.xml`, `cfglimitsdefinitionuser.xml` | Categories, tags, usage and value flags |
| `cfgeventspawns.xml`, `cfgeventgroups.xml` | Where events spawn and grouped spawns |
| `mapgroupproto.xml`, `mapgrouppos.xml` | Loot positions per building |
| `cfgplayerspawnpoints.xml` | Fresh-spawn locations |
| `cfgweather.xml` | Overcast, fog, rain, snowfall, wind and storms |
| `cfgenvironment.xml`, `env\*_territories.xml` | Animal and infected territories |
| `cfgignorelist.xml` | Items the CE ignores |
| `cfggameplay.json` | Gameplay settings, including spawn gear presets |
| `cfgeffectarea.json` | Contaminated zones |
| `cfgundergroundtriggers.json` | Underground area lighting triggers |

Files added through `cfgeconomycore.xml` (custom `types`, `events`, `spawnabletypes` and
`randompresets` files) are loaded and edited with the vanilla ones.

## Working with it

- The tree on the left lists the files and their sections; select an entry to edit it.
- Changes are saved to your project folder and recorded for the [[DayZ File Manager]] to
  upload.
- Map-based settings (spawn points, event positions, territories, effect areas) show on
  the project's map. Install the map first: [[Map Addons]].
