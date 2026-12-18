# Economy Manager

The Economy Manager edits the DayZ Central Economy (CE) and the other mission files of
the active project: loot, events, spawns, weather, gameplay settings and more.

It's always installed. It works on the active project's mission folder
(`<Project Root>\mpmissions\<mission>`) and profile folder.

## The window

- **The tree** on the left lists every file it loaded, grouped by type, with each file's
  entries underneath. Select an entry to edit it on the right.
- **Right-click** a file or entry for its actions: add, remove and the tools listed below.
- **Find** searches the tree for text (a class name, for example). **Next** jumps to the
  next match.
- **The map** shows positions for spawn points, event spawns, territories and effect areas,
  using the project's map addon. Install it first: [[Map Addons]].

Saved files go into your project folder and are recorded for the [[DayZ File Manager]]
to upload.

## What it edits

### Loot and items

| File | What's in it |
|---|---|
| `db\types.xml` | Every item: nominal and min counts, lifetime, restock, quantity, category, usage, value and tags |
| `cfgspawnabletypes.xml` | Attachments, cargo, damage and tags items spawn with |
| `cfgrandompresets.xml` | Reusable attachment and cargo presets for spawnable types |
| `cfglimitsdefinition.xml` | Categories, tags, usage flags and value flags |
| `cfglimitsdefinitionuser.xml` | Your own combined usage and value flags |
| `mapgroupproto.xml` | Loot points and containers per building type |
| `mapgrouppos.xml` | Where each building is on the map |
| `cfgignorelist.xml` | Items the CE ignores |

Extra `types`, `spawnabletypes` and `randompresets` files listed in `cfgeconomycore.xml`
(the `ce` folders) are loaded alongside the vanilla ones. New ones can be added from
the tree.

### Events

| File | What's in it |
|---|---|
| `db\events.xml` | Dynamic events: vehicles, helicopter crashes, animals, infected, and their children |
| `cfgeventspawns.xml` | Where each event can spawn (positions and zones) |
| `cfgeventgroups.xml` | Groups of objects spawned together at one event position |

### Players and world

| File | What's in it |
|---|---|
| `cfgplayerspawnpoints.xml` | Fresh, hop and travel spawn points, with generator and group settings |
| `cfggameplay.json` | Gameplay settings: general, player, stamina, base building, UI, map, vehicles and world. Also lists the spawn gear preset files |
| Spawn gear preset files | Starting loadouts: character types, items and their attachments, quick bar slots, spawn weights |
| `cfgweather.xml` | Overcast, fog, rain, snowfall, wind direction and strength, storms |
| `cfgenvironment.xml`, `env\*_territories.xml` | Animal and infected territories and their zones |
| `cfgeffectarea.json` | Contaminated (gas) zones, with player data |
| `cfgundergroundtriggers.json` | Underground areas and their lighting triggers |
| `cfgbunkerbroadcast.json` | Bunker radio broadcasts (Sakhal) |

### Core CE settings

| File | What's in it |
|---|---|
| `db\globals.xml` | Global CE values: cleanup timers, limits, respawn settings |
| `db\economy.xml` | Which CE systems load, save and respawn |
| `cfgeconomycore.xml` | CE root classes, defaults and extra CE files |

## Tools

| Tool | Where | What it does |
|---|---|---|
| Update Types From XML | Right-click a types file | Adds items from another `types.xml` (a mod's, for example). An item that's already in **any** of your types files is skipped, ignoring upper/lower case, so a classname never ends up in two files. Saves the types files only, then lists what was added and what was skipped |
| Add From Dump Attach | Right-click a spawnable type | Picks attachments for the item from the attachment dump (see below). Replaces the item's existing attachments; **Cancel** in the preview leaves them as they were |
| Import position | Right-click an event spawn | Reads positions from an Expansion `.map` file, an Object Spawner `.json` or a DayZ Editor `.dze`. Asks whether to replace the existing positions or add to them. A file with a bad line is rejected with the line number, and nothing is imported |
| Import Position and create Eventgroup | Right-click an event spawn | Same file types, several at once. Each file becomes one event group, placed at its first object. All the files are checked before anything is added |
| Export Position | Right-click an event spawn | Saves its positions as a `.map` or Object Spawner `.json`. For an event made of event groups, writes one file per group with the group's objects; positions whose group is missing are skipped and listed |
| Remove Unused Event Spawns / Group Spawns | Right-click the Events heading | Lists the event spawns no event uses, or the event groups no position uses, and asks before removing them |
| Remove All Y / A from positions | Right-click an event spawn | Removes the height (`y`) or the angle (`a`) from all its positions, so the game works them out |
| Set To Default | Some settings | Puts an entry back to its default |

## Mission scripts

The tree also lists the mission's script files, such as `init.c`. Right-click for:

- **Add GetXYZ**: adds the script that makes the server write `map_output.txt` to its
  profile folder. It's used to make a map for a custom map: see [[Map Addons]].
- **Add Universal Attachment Dump**: adds the script that makes the server write
  `UniversalAttachments.json` to its profile folder. The file lists every item's attachment
  slots and what fits them, for **Add From Dump Attach** above.
- **Remove**: takes either script out again.
- **Open External**: opens the script in an editor of your choice.

To use a script: add it, upload `init.c` with the [[DayZ File Manager]], start the server
once, then download the file with **Download > Download Map Output** or
**Download > Download Attachment Dump**. Remove the script afterwards so the server
doesn't redo the work on every start.
