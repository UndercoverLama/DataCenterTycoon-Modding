# DataCenter Tycoon Modding

Everything you need to make mods for [DataCenter Tycoon](https://store.steampowered.com/app/5458740/) (version 1.0.3 and later, full game).

| | |
|---|---|
| **[Guide.md](Guide.md)** | The modding handbook: how mods work, step by step, with examples. Start here. |
| **[Reference.md](Reference.md)** | Every value you can change, every game id and the complete Blueprint API. Generated from the game. |
| **[Examples](Examples)** | Two small mods to copy from: `FastDelivery` (one value change) and `ExampleContent` (new part, item, outfit, buildable, texts). |
| **[Releases](../../releases)** | The **DCT ModKit** (Unreal Engine 5.8 project for mods with new models, sounds and Blueprints). |

## Your first mod in five minutes

1. Copy `Examples/FastDelivery` to `%LOCALAPPDATA%\AITycoon\Saved\Mods\`.
2. Start the game. Main menu > **Mods** > **Installed** lists it.
3. Start a new game, press **Add mods**, pick it. Freight now arrives twice as fast.
4. Open its `mod.json` and `tweaks/delivery.json` in a text editor and change things. The handbook explains every field.

## Which tools do I need?

| I want to | I need |
|---|---|
| change values, add parts, items, outfits, texts, build blueprints | a text editor |
| add new models, sounds, machines, or systems made with Blueprints | the DCT ModKit from [Releases](../../releases) and Unreal Engine 5.8 (free, Epic Games Launcher) |

Take the ModKit that matches your game version. The kit has no C++ source and needs no Visual Studio.

## Sharing mods

Publish and update your mods on the Steam Workshop from the game: **Mods > Installed > your mod > Publish to Workshop**.
Players find them in the game under **Mods > Workshop** or on the game's Workshop page on Steam.

## Rules

- Only upload what you made or are allowed to share.
- The game never runs program code from a mod (no DLL, no EXE, no Lua). Systems are made with Blueprints in the ModKit.
- Before you report a game bug, check it without mods.

## Help and bugs

Open an [issue](../../issues) here or ask in the modding channel of the game's Discord. Add your mod (or the files that matter) and
`%LOCALAPPDATA%\AITycoon\Saved\Logs\DCTMods.log`.

The example mods are free to use as a starting point for your own mods.
