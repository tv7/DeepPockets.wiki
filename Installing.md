# Installing

## What you need
| | |
|---|---|
| **GTA VI, Xbox Series version 1.0.2.1** | On any other version the mod switches itself off and says so in the log. |
| **A PC layer that runs it** | Tested on AMER 5.2.5 (a build of [larp](https://github.com/larpcity/larp)) and [VODKA](https://github.com/skuza-oss/vodka) 0.8.1. |
| **A loader** (free) | On AMER and larp: [ViceHook](https://github.com/0x000NULL/vicehook), tested with 0.10.0 and 0.3.4. On VODKA: [VISE](https://github.com/letilav0/VISE), tested with 0.9.0. |

Already using [Kerosene](https://github.com/ACDevkit/Kerosene)? Then you have ViceHook. Kerosene itself isn't needed, but the two work side by side.

## On AMER or larp: five steps
1. **Close the game.**
2. **Get ViceHook.** Look for `ViceHook.dll` in your layer's `mods` folder. If it's there, go on. If not,
   [download ViceHook](https://github.com/0x000NULL/vicehook/releases/latest) (`ViceHook-...-windows-x64.zip`), unzip it and run `install.bat`.
3. **[Download Deep Pockets](https://github.com/tv7/DeepPockets/releases/latest)** and unzip it.
4. **Copy what's in the zip's `mods` folder** into your `mods` folder, next to `ViceHook.dll`:
   ```
   your larp or AMER folder
   ├─ bin
   │  └─ larp.exe
   └─ mods
      ├─ ViceHook.dll                    the loader
      ├─ DeepPockets.asi                 this mod
      └─ DeepPockets
         └─ DeepPocketsPictures.exe      makes the pictures
   ```
5. **Start the game**, load your save and tap **N** (controller: **RB + down**).

## On VODKA: five steps
1. **Close the game.**
2. **Get VISE.** In the VODKA launcher, open **Mods → VISE** and install it there. Or [download VISE](https://github.com/letilav0/VISE/releases/latest)
   (`VISE-Runner-Bundle-...-windows-x64.zip`), unzip it and run `Install-VISE.cmd`. VISE starts ViceHook mods like this one.
3. **[Download Deep Pockets](https://github.com/tv7/DeepPockets/releases/latest)** and unzip it.
4. **Copy what's in the zip's `mods` folder** into VISE's **`plugins`** folder, next to `vodka.exe` (not into VODKA's own `mods` folder):
   ```
   your VODKA folder
   ├─ vodka.exe
   ├─ ViceHook.dll                    VISE's bridge for ViceHook mods
   ├─ vise_core.dll                   VISE
   └─ plugins
      ├─ DeepPockets.asi              this mod
      └─ DeepPockets
         └─ DeepPocketsPictures.exe   makes the pictures
   ```
5. **Start the game** with **Play**, load your save and tap **N** (controller: **RB + down**). `vise.log` next to `vodka.exe` shows `[DeepPockets] ready`.

## A PlayStation controller
DualShock 4 and DualSense work, and the hints show their buttons.
- **AMER:** turn on PlayStation controller support in the AMER launcher (`dualsense = 1` in `launcher-config.ini`). With it off,
  the game doesn't see a PlayStation controller at all.
- **VODKA:** nothing to set.
- Connect the controller, in the mode you want to use, before you start the game.

## The first start
The first time the screen opens, the pictures of everything you own are made in the background, about 15 seconds.
They fill in as they're made. See [Pictures](Pictures).

## Update
Close the game and copy the new `DeepPockets.asi` and `DeepPockets` folder over the old ones (in `mods`, or on VODKA in `plugins`).
Your Loadouts, favourites, settings and pictures stay. Pictures that a newer version makes better are made again by themselves.

## Remove
Close the game and delete `DeepPockets.asi`, `DeepPockets.ini` and the `DeepPockets` folder. Nothing else was changed:
the game's own files are never touched.

## Coming from One Wheel?
Deep Pockets takes its place. Delete `OneWheel.asi`, but leave `OneWheel.ini` for the first start: your Loadouts move over.
