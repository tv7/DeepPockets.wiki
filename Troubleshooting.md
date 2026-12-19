# Troubleshooting

Start with the log: `ViceHook.log` in the `mods` folder, or on VODKA `vise.log` next to `vodka.exe`. Look for lines with `DeepPockets`.

| What you see | What to do |
|---|---|
| There is no `ViceHook.log` (or `vise.log`) | The loader isn't running. See step 2 of [Installing](Installing). |
| The log doesn't mention DeepPockets | `DeepPockets.asi` is in the wrong folder: next to `ViceHook.dll`, or on VODKA in `plugins`. |
| `[DeepPockets] off: ...` | Your game isn't version 1.0.2.1. |
| `[DeepPockets] ready`, but N does nothing | Click once in the game window. The screen also waits during cutscenes, arrests and loading screens. |
| A PlayStation controller does nothing in the game (AMER) | Turn on PlayStation controller support in the AMER launcher and restart. |
| Two mouse pointers while the screen is open (AMER) | Close the screen, click once in the game, open it again. AMER hides its pointer after a click in the game. |
| N (or RB + down) is already used by another mod | With the game closed, open `DeepPockets.ini` next to the mod. Change `key open N` to `key open F7` (any free key), or add that line if it isn't there. More in [Your own keys](Controls#your-own-keys). |
| A note like *Not while swimming* | On purpose: see [Safety](Safety). |
| Plain icons instead of pictures | Look for `no new pictures:` in the log. It says what's missing, most often `DeepPocketsPictures.exe` in `mods/DeepPockets`. |
| Pictures of the wrong game folder | See *Where it finds the game* on [Pictures](Pictures). |

## Questions
**Will I lose anything?** No. A gun you put away goes to your storage with its bullets and attachments, and Undo takes back a
change. Only **Use** and **Drop** are final, and Drop asks first.

**Why are my long guns in storage after loading a save?** The game does that itself on a load. What you wear and the handguns
you carry come back.

**Why can't I wear these two together?** Some pieces don't go together, by the game's own rules. The mod takes the other one
off, or tells you.

**Something of the game shines through at the bottom right.** That can happen while you hold a special tool. It's the game's
own picture, drawn above the mod.

**Does it change my game files?** No. Everything the mod keeps is in `DeepPockets.ini` and the `DeepPockets` folder.

**Online?** No. For offline story mode only.

## Report a problem
[Open an issue](https://github.com/tv7/DeepPockets/issues/new). Say what you pressed, keyboard or controller, and what
happened. A screenshot and the log help a lot.
