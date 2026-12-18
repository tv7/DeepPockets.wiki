# Installing

## What you need
| | |
|---|---|
| **GTA VI, Xbox Series version 1.0.2.1** | On any other version the mod switches itself off and says so in the log. |
| **A PC layer that runs it** | Tested on AMER 5.2.5, a build of [larp](https://github.com/larpcity/larp). Others that run ViceHook may work, but weren't tested. |
| **[ViceHook](https://github.com/0x000NULL/vicehook)** (free) | The loader that starts the mod. Tested with 0.10.0 (the newest) and 0.3.4. |

Already using [Kerosene](https://github.com/ACDevkit/Kerosene)? Then you have ViceHook. Kerosene itself isn't needed, but the two work side by side.

## Five steps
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

The first time the screen opens, the pictures of everything you own are made in the background, about 15 seconds.
They fill in as they're made. See [Pictures](Pictures).

## Update
Close the game and copy the new `DeepPockets.asi` and `DeepPockets` folder over the old ones.
Your Loadouts, favourites, settings and pictures stay. Pictures that a newer version makes better are made again by themselves.

## Remove
Close the game and delete `DeepPockets.asi`, `DeepPockets.ini` and the `DeepPockets` folder. Nothing else was changed:
the game's own files are never touched.

## Coming from One Wheel?
Deep Pockets takes its place. Delete `OneWheel.asi`, but leave `OneWheel.ini` for the first start: your Loadouts move over.
