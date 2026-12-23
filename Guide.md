# DataCenter Tycoon: Modding Handbook

Version 1.0.3. For players who want to make mods. Mods work in the full game (1.0.3 and later), not in the demo.

There are two documents:

- **This handbook**: how mods work, step by step, with examples.
- **Reference.md**: every value you can change, every game id and the complete Blueprint API. It is generated from the game,
  so it is always complete.

## Contents

1. [Where to get everything](#1-where-to-get-everything)
2. [What you can make](#2-what-you-can-make)
3. [Your first mod in five minutes](#3-your-first-mod-in-five-minutes)
4. [The mod folder](#4-the-mod-folder)
5. [mod.json](#5-modjson)
6. [Changing values: tweaks](#6-changing-values-tweaks)
7. [New parts, items, outfits and buildables](#7-new-parts-items-outfits-and-buildables)
8. [Texts and translations](#8-texts-and-translations)
9. [Settings for players](#9-settings-for-players)
10. [Build blueprints (layouts)](#10-build-blueprints-layouts)
11. [The DCT ModKit: models, sounds and Blueprints](#11-the-dct-modkit-models-sounds-and-blueprints)
12. [Systems with Blueprints](#12-systems-with-blueprints)
13. [Saves, co-op and achievements](#13-saves-co-op-and-achievements)
14. [Publishing on the Steam Workshop](#14-publishing-on-the-steam-workshop)
15. [Testing and finding errors](#15-testing-and-finding-errors)
16. [Limits you should know](#16-limits-you-should-know)
17. [Rules](#17-rules)

## 1. Where to get everything

- **The game**: mod support is part of DataCenter Tycoon since version 1.0.3 (main menu > **Mods**). Nothing to install.
- **This handbook, the reference and the example mods**: https://github.com/UndercoverLama/DataCenterTycoon-Modding
- **The DCT ModKit** (only for mods with new models, sounds or Blueprints, see [section 11](#11-the-dct-modkit-models-sounds-and-blueprints)):
  the GitHub page says where to get the kit for your game version.
- **Mods of other players**: the Steam Workshop of the game, in the game under **Mods > Workshop**.

Keep backups of saves you care about. A save that used mods and is then opened in a game version without mod support
loses the things that came from mods. The game writes a copy named `Backup_load_<save>` before it does that.

Found a bug? Check it without mods first. For mod problems, post in the modding channel on Discord or open an issue on
the GitHub page, with your mod (or the files that matter) and the log file (see
[section 15](#15-testing-and-finding-errors)).

## 2. What you can make

| Kind | Tools | Examples |
|---|---|---|
| Value mods | a text editor | longer cables, cheaper racks, faster deliveries, fewer breakdowns |
| New parts, items, outfits | a text editor | a 512 GB RAM stick, a golden fuse, a new cap |
| Copies of buildables | a text editor | a cheaper rack with its own name, price and picture |
| Texts and translations | a text editor | your mod in several languages |
| Build blueprints | the game | a ready rack row with cooling for other players |
| New 3D things, sounds, pictures | the DCT ModKit (Unreal Engine 5.8, free) | new machines, decoration, posters |
| New systems | the DCT ModKit (Blueprints) | events, new rules, new interface |

The game never runs program code from a mod: no DLL, no EXE, no Lua. Systems are made with Blueprints in the ModKit.
Mods for the community "DCT ModKit" (UE4SS) keep working through that tool, and their data files (mod.json, tweaks,
parts) load in the game directly, without UE4SS.

## 3. Your first mod in five minutes

This mod makes deliveries twice as fast.

1. Start the game, open **Mods** in the main menu and press **Open mods folder**. That is
   `%LOCALAPPDATA%\AITycoon\Saved\Mods\`.
2. Make a folder `FastDelivery` in it.
3. Make the file `FastDelivery\mod.json`:

   ```json
   {
     "id": "FastDelivery",
     "name": "Fast Delivery",
     "version": "1.0.0",
     "author": "Your name",
     "description": "Freight arrives twice as fast.",
     "game_version": "1.0.3",
     "gameplay": true
   }
   ```

4. Make the file `FastDelivery\tweaks\delivery.json`:

   ```json
   { "tweaks": [
     { "target": "settings:DCTSupplySettings", "mul": { "FreightDeliverySeconds": 0.5 } }
   ] }
   ```

5. Back in the game, the Mods page shows "Fast Delivery". Start a **new game**, press **Add mods**, pick it and start.

That is all. `DCTSupplySettings` and `FreightDeliverySeconds` come from Reference.md, which lists every value with its
default and what it does.

## 4. The mod folder

```
MyMod/
  mod.json            required
  preview.png         the Workshop picture (png or jpg, under 1 MB, square looks best)
  tweaks/*.json       value changes
  parts/*.json        new hardware parts
  items/*.json        new supply items
  outfits/*.json      new wardrobe items
  buildables/*.json   new buildables (copies of game ones, or your own from the ModKit)
  lang/en.json        your texts (also de.json, fr.json, ...)
  layouts/*.json      build blueprints the player gets
  images/*.png        pictures your files name
  MyMod.uplugin + Paks/   your cooked content from the ModKit (made by "Package mod")
```

Where mods are found:

- Your own mods: `%LOCALAPPDATA%\AITycoon\Saved\Mods\<Mod>\`. A mod here wins over the same mod from the Workshop,
  so you can work on a new version while the old one is subscribed.
- Next to the game: `<Steam>\steamapps\common\DataCenter Tycoon\DCTMods\<Mod>\` (the community ModKit's folder).
  A line `-ModId` in `DCTMods\load_order.txt` switches a mod there off.
- Workshop mods: Steam downloads them when you subscribe.

Every JSON file may contain `// comments` and trailing commas.

## 5. mod.json

```json
{
  "id": "LongerCables",
  "name": "Longer Cables (50 m)",
  "version": "1.0.0",
  "author": "You",
  "description": "Cables reach 50 m instead of 20 m.",
  "descriptions": { "de": "Kabel reichen 50 m statt 20 m." },
  "game_version": "1.0.3",
  "gameplay": true,
  "multiplayer": "host_only",
  "requires": { "OtherMod": "1.0.0" },
  "load_after": ["SomeMod"],
  "tags": ["Tweaks", "QoL"],
  "scripts": [],
  "settings": []
}
```

| Field | Meaning |
|---|---|
| `id` | Letters, digits, `_` and `-`, at most 64. Never change it after the first release: saves remember mods by it. |
| `name`, `description` | Shown on the Mods page and in the Workshop. `descriptions` holds other languages. |
| `version` | Raise it for every Workshop update (`1.0.1`, `1.1.0`). Co-op compares it. |
| `game_version` | The version you made it for. An older game shows a warning. |
| `gameplay` | `false` for cosmetic mods (looks only). See achievements in [section 13](#13-saves-co-op-and-achievements). |
| `multiplayer` | `host_only`: only the host needs it. `any`: each player may have it. `all`: everybody needs it. Mods with new things (parts, items, outfits, buildables) or cooked content are always `all`. |
| `requires` | Mods yours needs, with the lowest version. If one is missing, your mod stays off and the game says why. |
| `load_after` | Mods whose changes yours should come after. |
| `tags` | Workshop tags: `Tweaks`, `Content`, `Machines`, `Decor`, `Cosmetics`, `Systems`, `Layouts`, `Translation`, `QoL`. |
| `scripts` | Your Blueprint script classes (the ModKit fills it in). |
| `settings` | Options for players, see [section 9](#9-settings-for-players). |
| `content` | Name of your cooked content plugin. The ModKit fills it in; leave it out otherwise. |
| `workshop_id` | Written by the game after the first upload. Don't edit it. |

## 6. Changing values: tweaks

A file in `tweaks/` holds a list of changes:

```json
{ "tweaks": [
  { "target": "settings:DCTSupplySettings", "mul": { "FreightDeliverySeconds": 0.5 } },
  { "target": "asset:/Game/DCT/Data/DA_DCT_HardwareCatalog", "set": { "MaxCableLength": 5000 } },
  { "target": "asset:/Game/DCT/Data/DA_Build_ServerRack*", "mul": { "Cost": 0.8 } },
  { "target": "settings:DCTBreakdownSettings", "clamp": { "MeanMinutesBetweenIncidents": [20, 60] } }
] }
```

**Targets**

- `settings:<Name>`: one of the game's settings, for example `DCTSupplySettings`, `DCTBotSettings`,
  `DCTBreakdownSettings`. Reference.md lists all 35 with every field.
- `asset:<path>`: a game asset. Buildables are `/Game/DCT/Data/DA_Build_<Name>` (all of them are in Reference.md).
  A `*` in the name matches several: `DA_Build_ServerRack*` is every rack.
- `all:<Class>`: every actor of that class in the world, also ones built later. Use it carefully, see
  [section 16](#16-limits-you-should-know).

**Operations**, applied in this order:

| Operation | Example | Works on |
|---|---|---|
| `set` | `{ "Cost": 500 }` | numbers, true/false, texts, names |
| `mul` | `{ "Cost": 0.5 }` | numbers |
| `add` | `{ "Cost": 100 }` | numbers |
| `clamp` | `{ "Cost": [100, 900] }` | numbers |

**Paths** reach into structs and lists: `Items[3].Price` (lists are counted from 1), `Stats.PowerWatts`.

Every value goes back to normal when the player leaves the save, so a value never changes twice. Whole numbers are kept
inside their type's range, so a huge number cannot break the game.

## 7. New parts, items, outfits and buildables

New things are copies of a game thing with your changes. The `base` ids are in Reference.md.

**parts/ram.json**

```json
{ "parts": [
  { "id": "ram_512", "base": "ram_64", "name": "@ram512", "price": 4500, "set": { "RamGB": 512, "PowerWatts": 24 } }
] }
```

**items/fuse.json**

```json
{ "items": [ { "id": "FuseGold", "base": "Fuse", "name": "Golden fuse", "description": "Shiny.", "price": 500 } ] }
```

**outfits/cap.json**

```json
{ "outfits": [ { "id": "GoldCap", "base": "Cap", "name": "Golden cap", "price": 900, "unlock_level": 3 } ] }
```

**buildables/plant.json**

```json
{ "buildables": [
  { "id": "GoldenPlant", "base": "DA_Build_Plant", "name": "@golden", "price": 9999, "unlock_level": 2,
    "picture": "images/golden.png", "set": { "RefundFraction": 0.5 } },
  { "asset": "/MyMod/DA_Build_MyMachine", "unlock_level": 5, "category": "Machines" }
] }
```

- `id`: letters, digits, `_` and `-`. It must not exist in the game yet.
- `name`, `description`: a text, or `@key` for a text of your `lang` files.
- `price`, `unlock_level`, `picture`, `refund` (0 to 1): the common fields. `set` changes any other field of the copy
  (the field names are in Reference.md).
- `asset` instead of `base`: a buildable from your cooked ModKit content. Naming it here puts it into the build menu
  before a save loads, which saves that contain it need. It must be your own content, not a game asset.

## 8. Texts and translations

`lang/en.json` holds your texts; other languages are `lang/de.json`, `lang/fr.json`, `lang/zh-Hans.json` and so on.

```json
{ "ram512": "512 GB DDR6 (mod)", "golden": "Golden plant" }
```

A text that starts with `@` is a key of these files. The game takes the player's language, then English, then the
key itself. A translation mod is a mod with only `lang` files for another mod's keys.

## 9. Settings for players

Players change these on the Mods page. Your files and Blueprints read them.

```json
"settings": [
  { "key": "length", "type": "number", "default": 50, "min": 20, "max": 100, "step": 5, "unit": "m",
    "label": { "en": "Cable length", "de": "Kabellänge" }, "help": "How far a cable reaches." },
  { "key": "hard", "type": "bool", "default": false, "label": "Hard mode" },
  { "key": "style", "type": "choice", "default": "blue", "options": ["blue", "red"], "label": "Colour" }
]
```

Types: `number`, `bool`, `choice`, `string`. Blueprints read them with Get Mod Setting Number / Bool / String. The
player's values are kept in `Saved\ModConfig\<Id>.json`, so they survive Workshop updates.

## 10. Build blueprints (layouts)

Make blueprints in the game (Build menu > Blueprints). The game keeps them in
`%LOCALAPPDATA%\AITycoon\Saved\DCTBlueprints.json`. Copy that file into your mod's `layouts/` folder and delete the
blueprints you don't want to share from the `blueprints` list. A file holds one blueprint or `{ "blueprints": [ ... ] }`.
Players get them once per mod version in their blueprint library and may rename or delete them.

## 11. The DCT ModKit: models, sounds and Blueprints

For anything that needs Unreal assets (meshes, materials, textures, sounds, Niagara effects, Blueprints).

**Setup**

1. Install **Unreal Engine 5.8** from the Epic Games Launcher (free). It must be 5.8, other versions can't load the game's
   code.
2. Unpack the DCT ModKit zip (see [section 1](#1-where-to-get-everything) for where to get it) to a short path such as `C:\DCTModKit` and open `AITycoon.uproject`. The first start
   compiles shaders and takes a while.

**A new mod**

1. Menu **DataCenter Tycoon Mods > New mod**. It makes `Plugins/Mods/<Id>/` with:
   - a content folder `/<Id>/` for your assets,
   - a script Blueprint `BP_<Id>_Script`,
   - `Mod/mod.json` and the data folders (`tweaks`, `buildables`, ...).
2. Put your assets into your mod's content folder. You can use every game asset: copy a game buildable
   (`/Game/DCT/Data/DA_Build_...`) into your folder, give it your mesh and name it in `Mod/buildables/*.json` with `asset`.
3. **DataCenter Tycoon Mods > Package mod** cooks your mod and copies it into your mods folder, ready to test in the game.

**Tips**

- Keep everything of your mod inside its own folder. Assets outside it are not packaged.
- Changing a game asset in the kit does nothing in the game. Make a copy in your folder instead.
- A mod made with this kit keeps working in later game versions as long as the game assets it uses stay. When the game
  moves to a new Unreal version, there will be a new kit.

## 12. Systems with Blueprints

Your script Blueprint is a child of **DCT Mod Script**. The game creates it when a game with your mod starts.

**Events** (right-click in the event graph): On Mod Started, On Mod Stopped, On Tick, On Built, On Removed, On Level Up,
On Money Changed, On Project Finished, On Machine Condition, On Player Joined, On Saving.

**Functions** under **DCT | Mods**:

- Company: Get / Add / Spend Company Money, Get Company Level, Add Company XP, Get Built Actors, Get Hall Stage,
  Buy Hall Stage.
- Messages: Show Mod Toast.
- Data: Get Mod Text, Get Mod Setting Number / Bool / String, Set / Get Mod Data (kept in the save), Load Mod Image.
- Values: Set Game Value, Get Game Value, Set Object Value (like tweaks, put back when the game ends).
- Content: Register Buildable.
- Info: Is Mod Active, Get Active Mods, Get Game Version.

Any Blueprint of your mod (an actor, a widget) can listen to the same events through **Get Mod Events**, then Bind Event.
Blueprints can also spawn actors, widgets, sounds and effects.

**Rules for scripts**

- Scripts run on the host. Money, XP and building only work there (`Has Authority`).
- Tick the box **Run On Clients** in the class defaults when a script must also run for co-op guests, for example
  interface.
- Keep values in the save with Set Mod Data during On Saving, and read them in On Mod Started.
- **Tick Interval** in the class defaults sets how often On Tick runs (0 = never). Keep it at 0.5 s or more unless you need
  more.

Every function and event with its parameters is in Reference.md.

**Example**: a bonus of $1,000 for every finished project.

- Event On Project Finished > Has Authority > Branch > Add Company Money (Amount 1000) > Show Mod Toast
  ("Bonus: $1,000").

**More locations**

- The Locations page shows one card per entry of `HallStages` in `/Game/DCT/Data/DA_DCT_Progression`, plus the garage. A
  mod that adds entries gets its cards; more than four continue in a second line. A location without a picture shows an
  icon.
- **Get Hall Stage** tells you where the company is: 0 is the garage, 1 the first location after it.
- **Buy Hall Stage** (host) moves the company to the next location with the same checks as the menu: it must be the next
  one, the company level must be high enough and the price is paid. It returns false and the reason when it refuses.

## 13. Saves, co-op and achievements

**Saves**

- Players choose mods per save: in the new game dialog (**Add mods**) or later with **Change mods** in the save list.
  A save remembers its mods and turns them on when it loads.
- If a mod of a save is missing, the save still loads. Things of that mod are kept in the save with their connections and
  come back when the mod is added again.
- Removing a mod with Change mods takes it out of the save for good (its kept things stay until it is added again).

**Co-op**

- The host's mods decide. Players who join need every mod marked `all` (see [section 5](#5-modjson)), in the same version.
- When the host starts a game from the lobby, or a player joins a running game, a player who has every mod gets them
  switched on and plays. A player who misses any (or has not allowed one with program logic yet) lands in the own menu with
  a list of them and one button, **Install and allow all**. Steam installs them, and the button turns into **Join again**.
- A mod in another version than the host's is on that list too, with both versions. The button asks Steam for the newest
  version; whoever has the older one needs the update (Steam fetches updates when it starts). The host sees a note with the
  mod's name when a player could not come along for that.
- **For mod authors who host:** the copy in your `Saved/Mods` folder wins over the Workshop item. If its `version` is not the
  one on the Workshop, nobody can join you with that mod. Publish the update first (and raise `version` with it), or test
  with the Workshop copy.
- Mods marked `host_only` only need to be on the host.

**Achievements**

- A save that ever had a gameplay mod earns no achievements, for the host and for players who join.
- Cosmetic mods (`"gameplay": false`) keep achievements on.

## 14. Publishing on the Steam Workshop

1. Main menu > **Mods** > **Installed** > your mod > **Publish to Workshop**.
2. Fill in title (up to 128 bytes, fewer characters in Chinese, Japanese or Korean), description and change note (up to
   8000 bytes each), tags and visibility. `preview.png` or `preview.jpg` in the mod folder is the picture (under 1 MB).
3. The first time, Steam asks you to accept the Steam Workshop legal agreement. Until you do, your item stays hidden. The
   game shows the link.
4. Later versions: raise `version` in mod.json, then **Update on Workshop** with a change note.

**What is uploaded**: everything in the mod folder. Allowed: `json`, `txt`, `md`, `png`, `jpg`, `uplugin`, `pak`, `utoc`,
`ucas`, `wav`, `ogg`. `Thumbs.db`, `desktop.ini` and `.DS_Store` are skipped. Anything else (exe, dll, lua, scripts) stops
the upload with the file's name. At most 2 GB.

**Required mods**: mods in `requires` that are on the Workshop are added as required items, so Steam offers them to
subscribers.

**Someone else's item**: a copy of a subscribed mod still carries its `workshop_id`. The game sees that the item is not
yours and offers to publish it as a new item.

**A lost `workshop_id`**: if mod.json has no `workshop_id` (a pack script wrote the file anew, or you work from a fresh
copy), the publish dialog looks through your own Workshop items first. An item that was uploaded from a mod with the same
`id` is found, the dialog says so and updates it instead of making a second item, and the id goes back into mod.json. An
item that was not uploaded by the game is found by its title, if the title is the mod's `name` and only one item has it.
To publish a separate item on purpose, give the mod another `id`.

**The description**: Steam's formatting works on the Workshop page and in the game: `[h1]` to `[h3]`, `[b]`, `[i]`, `[u]`,
`[strike]`, `[url=...]`, `[list]` / `[olist]` with `[*]`, `[quote]`, `[code]`, `[hr]`, `[table]`, `[noparse]`. Pictures
(`[img]`) and videos are left out in the game, links are shown but can't be clicked there. For a mod with a Workshop item
the game shows the description of the Workshop page, also on **Installed**: change it on Steam and it is in the game the
next time the Mods window opens or the game comes back to the front. Without Steam, and for mods that are not published,
the `description` of mod.json is shown. An update leaves the page's description alone unless you type a new one.
The description field of the publish dialog is one line: line breaks of a pasted text are lost there. Structure the text
with the tags above, or write it on the item's Workshop page. Emoji are left out in the game (its fonts have none).

**Steam without a connection**: when Steam has lost its connection, the Workshop pages say so and installed mods keep
working. Go online in Steam (or restart it); the game notices by itself.

## 15. Testing and finding errors

- The **Mods** page shows every problem of a mod (a wrong field, a missing base, a bad file) in its details.
- The mod log: `%LOCALAPPDATA%\AITycoon\Saved\Logs\DCTMods.log` (the one of the last start is `DCTMods-previous.log`).
  It lists which mods started, every value a tweak could not change with the reason (for example
  `settings 'X' do not exist` or `no asset matches ...`), scripts that were not found and failed Blueprint calls.
- After changing a mod's files, go back to the main menu and start or load the game again. Values are applied when a game
  starts.
- Test once in a new game and once by loading a save that already had the mod.
- For co-op mods, test with a friend: host with the mod, friend joins. Both need the same `version` of it: publish your
  update before the test, your friend gets it from the Workshop. `Saved/Logs/DCTMods.log` on both machines says why a
  join was refused.

## 16. Limits you should know

- **Cooked content stays loaded** until the game restarts. If a player plays a game with your ModKit mod and then a game
  without it, its replaced game assets stay replaced until the restart. The game says so.
- **`all:` tweaks** change actors and their components directly. They are not put back when the game ends (the actors
  are gone then anyway). A path that leads from an actor into an asset is refused: change the asset with an `asset:`
  target, which is put back when the game ends.
- **Sizes.** A JSON file: 8 MB, nested at most 64 levels deep. Per folder 256 files, per tweaks file 2,000 entries with
  256 values each. `mod.json`: name 128, author 64, description 8,000 characters, 64 settings, 64 entries per list. A mod
  adds at most 24 layouts with up to 160 pieces each. Pictures: png, jpg or bmp, up to 2048 x 2048. **Set Mod Data**: 512
  keys per mod, 16,000 characters per value. A mod shows at most 50 problems on the Mods page; `DCTMods.log` writes the
  same warning once per session and stops at 4 MB.
- **Your mod's own new parts and items** can be changed by your own tweaks (data files are applied first).
- **Engine version**: the ModKit is Unreal Engine 5.8. When the game moves to a newer engine, mods with cooked content
  need to be packaged again with the new kit. Data-only mods keep working.
- **Lua and DLLs** do not run. Use Blueprints.

## 17. Rules

- Only upload what you made or are allowed to share. No content that breaks the Steam Subscriber Agreement.
- Before reporting a game bug, check it without mods. Saves of modded games show "Mods" in the save list.
- Be nice to each other and credit others when you build on their work.

**What the game does to keep players safe**

Mods come from the Workshop to players who do not know you, so the game treats every mod file as untrusted. Nothing here
keeps you from adding content; it keeps a mod from reaching things that have nothing to do with the game.

- **Mods with program logic ask first.** A mod with cooked content (`Paks/`) or scripts runs Blueprints inside the player's
  game. Before a game starts with such a mod for the first time (new game, load, continue), the game shows the dialog
  "Community content": the mod is not official, another player made it, and odd behaviour should be reported on the
  Workshop. Below it stands where the mod comes from (the Workshop item with its number, or a local folder). Cancel starts
  nothing. A guest who joins a host with such a mod is sent back to the menu, asked there, and joins again. The permission
  can be given and taken back at any time under Mods > Installed ("Allow this mod" / "Withdraw permission").
- **An update asks again.** The player's OK is for the paks and scripts as they were. When an update changes a file under
  `Paks/` or the `scripts` list, the question comes once more and says that the mod was updated. Updates that only change
  JSON data, texts or pictures do not ask.
- **What Blueprints of mods can't call.** These nodes do nothing in the game and leave a line in `DCTMods.log`:
  - files: Export Render Target, Export Texture 2D, Import File as Texture 2D, recording sound into a file;
  - saved games of the player: Save / Load / Delete Game in Slot and Does Save Game Exist only work for a slot of your
    own with a plain name (letters, digits, `_` and `-`, at most 64, not starting with `DCT`). Data that belongs to one
    game of the player goes into the save with **Set Mod Data**;
  - internet: Download Image, opening URLs in a media player, every session / achievement / leaderboard node;
  - the console and programs: Execute Console Command, Launch URL, Open Level;
  - the player's settings file (Save Settings, Apply Settings of the game user settings);
  - Steam: friends list, invites, hosting, joining and leaving lobbies, the player's Steam id; the microphone.
  Everything else works as in any Unreal project: actors, components, widgets, timers, sounds, Niagara, the game's own
  classes and the **DCT | Mods** functions.
- **Tweaks and Get / Set Game Value reach values of the game and of mods.**
  - Targets: objects of the game's own classes and of content classes (yours too), wherever they live. That includes
    widgets and other objects made while the game runs, and objects of engine classes that are a part of them (a button
    in a widget, a component of an actor).
  - Reading works on every value of such an object.
  - Writing works on values the game or a mod declares, and on values of the engine that are meant to be edited
    (Edit Anywhere / Blueprint Read Write). Read-only values of the engine, references the engine declares and event
    bindings stay as they are.
  - A reference in a value must point into `/Game/...` or mod content.
  - Never a target: classes and functions themselves, defaults of engine classes, the player's settings and saved games,
    Steam and the mod system.
  - `"set"` in parts and buildables changes the new thing itself; it does not follow references into other objects (use a
    tweak for those).
- **Paths.** A path in a mod file is a plain long path (`/Game/Folder/Asset`), without `//` or `..`. An asset pattern has
  one or two `*` in the asset name and none in the folder (`asset:/Game/DCT/Data/DA_Build_Server*`).
- **Files.** The game reads `mod.json`, the JSON files in the folders named in [section 4](#4-the-mod-folder), pictures
  named by your data files (png, jpg, bmp inside the mod folder), `preview.png` and the paks under `Paks/`. Other files
  are ignored. A script class must lie in your mod's own content (`/<Id>/...`). The content plugin of a mod has no code
  modules and names no other plugins.
- **Names.** A mod id can't be `Game`, `Engine`, `Script`, the name of one of the game's own plugins or a device name of
  Windows (`CON`, `NUL`, `COM1` ...).
- **Blocked mods.** A mod that Steam marks as banned, or that the developer switched off, shows "blocked" on the Mods page
  and does not run.

**For players: when a mod causes trouble**

- Add `-DCTNoMods` to the game's launch options in Steam (Properties > General). The game then starts as if it had no mod
  support; saves load without their mods and keep the mods' things for later.
- After the game ended without being closed while mods were running, loading that save asks whether to load it without
  mods.
- A mod whose `mod.json` ended the game while it was read is skipped at the next start and listed with that reason.
