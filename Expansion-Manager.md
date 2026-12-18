# Expansion Manager

The Expansion Manager edits the settings of the
[DayZ Expansion](https://steamcommunity.com/workshop/filedetails/?id=2116151222) mods,
kept in the server's profile folder under `ExpansionMod`.

It's optional: install it from the **Plugins** list in the [[Project Manager]], then
restart the editor. Download the server's profile folder first with the
[[DayZ File Manager]], so you edit the server's real settings. A settings file that's
missing is started from defaults.

## The window

- **The tree** on the left has one branch per settings area (listed below). Select an
  entry to edit it on the right.
- **Right-click** for the actions of each entry: add, remove, move up or down, import
  and export, and the tools below.
- **Find** searches the tree; **Next** jumps to the next match.
- **The map** shows positions such as spawn points, safe zones, trader zones, AI
  waypoints and server markers, using the project's map addon ([[Map Addons]]).

Saved files go into your project folder and are recorded for the [[DayZ File Manager]] to
upload.

## Settings areas

### AI

- **AI settings**: general AI behaviour, admins, player factions, prevent-climb and
  no-go areas, excluded roaming buildings.
- **Patrols**: AI patrols with waypoints, units and loadouts. Waypoints can be imported
  and exported.
- **Locations**: roaming locations and AI spawn areas.
- **Loadouts**: AI and player loadout files with sets, items, attachments and cargo.
  **Create Default Loadouts** and **Create From Template** start new ones from built-in
  types such as Bandit, Freshie, Military, Police, Medic or Hunter.
- **Loot drops**: what AI drop.

### Market

- **Traders** and **trader maps**: which trader sells what, and where traders stand.
- **Market categories**: items, prices, stock and **variants**. **Add Item Variant Auto
  Search** finds variants (colours, for example) of an item for you, and **Create Item
  From Item Variant** turns one into its own entry.
- **Trader zones**: zone areas and their stock. **Clear Stock** empties a zone's stock
  list.
- **Market settings**: currencies, menu categories and colours, vehicle spawn positions
  for land, air, water and train vehicles.
- **P2P market**: player-to-player traders and their waypoints.
- Tools: **Check For Missing Trader Items** finds attachments of the trader's items that
  the trader doesn't sell, and adds them to the trader. **Preview Trader** shows the trader
  menu as players see it, in your market colours. **Check NPC is in a Zone** lists the
  trader zones a trader NPC stands in.

### Quests

- **Quests**: steps, requirements, rewards, follow-up and pre-quests, faction
  reputation requirements and rewards, quest givers and turn-ins.
- **Objectives**: AI camp, AI escort, AI patrol, action, collection, crafting, delivery,
  target, travel and treasure hunt objectives.
- **Quest NPCs**, **quest items** and the quest settings (notifications, group messages).
- Tools: **Quest Flow Preview** shows how quests lead into each other. **Jump to Quest**,
  **Jump to Objective** and **Jump To NPC** go to the linked entry.

### Missions

- **Mission settings**, plus **airdrop**, **contaminated area** and **horde** missions.
- **Airdrop** settings and containers, with their loot.

### Base building and raiding

- **Base building**: build zones and no-build zones, deployables allowed inside enemy
  territory or outside a territory, codelocks and lock settings.
- **Territory**: territory settings.
- **Raid**: raid schedules, raid tools (lock, container lock, safe and barbed wire), explosives,
  explosion targets and explosive projectiles.
- **Damage system**: what can damage what.

### Vehicles

- **Vehicles**: vehicle settings, vehicle configs, keys and change-lock and pick-lock tools.
- **Garage**: garage settings and the entity whitelist.

### Safe zones

Circle, cylinder and polygon safe zones (polygon points can be moved up and down), and
items excluded from safe-zone cleanup.

### Spawn

Spawn locations, the spawn select screen, and starting gear and clothing (male and
female loadouts).

### Map

Server markers, map and compass settings, and personal markers.

### Hardline

Reputation, factions, item rarity requirements and Hardline player data.

### Social and server

- **Chat** (blacklisted words), **party** (groups), **name tags**, **player list**
- **Notifications** and **scheduled notifications**
- **Book**: the in-game book's rules, settings and descriptions, links and crafting
  categories
- **Social media** links and the **news feed** (texts and links)
- **General**, **core**, **logs**, **monitoring** and **personal storage** settings
