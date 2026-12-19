# For developers

## Build
- **The mod:** Visual Studio 2022, then `sh build.sh` in Git Bash. It builds `build/Release/DeepPockets.asi` and runs the tests
  (`tests/test_core.cpp`).
- **The picture maker:** Rust, then `cargo build --release` in `pictures`.

## Inside
| Part | What it does |
|---|---|
| `core` | Rules without the game: changes of clothes, Loadouts, sorting, searching, the settings file. Tested. |
| `bag` | Reads the save's item tree: what Jason and Lucia own, carry, wear and have found. |
| `db` | Names, words and pictures of a thing, from the game's own item database, in your language. |
| `act`, `game` | Wear, carry, put away, use, give, drop, and the game's steps behind them. |
| `cam` | The camera in front of your character. |
| `ui`, `ui_draw`, `ui_input` | The screen: a page of 1280 x 720, whatever your screen is. |
| `art`, `steady`, `refill` | The game's own pictures anywhere on the screen, without flicker. |
| `mouse`, `padblock` | Keyboard, mouse and controller while the screen is open; the game sees an untouched controller, and the layer's mouse look gets no movement (its `GetRawInputData` import). |
| `keys` | The player's own keys and buttons: the ini lines, swaps, and what a key means to the screen. |
| `gipad`, `gistub` | Every pad through the game's own GameInput reading (after Kerosene's `pads.cpp`): reads the real pad, PlayStation ones too, and holds it back while the screen is open. |
| `hide` | Guns on your back out of sight. |
| `photos` | Starts the picture maker and shows each picture as it arrives. |
| `pictures/` | The picture maker: reads the game's archives and textures, draws each model, writes 256 x 256 PNGs. `recipes.json.gz`: numbers only. |
| `tools/` | `make_tables.py` (item tables), `watch_faces.py` (where each watch's face is printed). |

More: [docs/design.md](https://github.com/tv7/DeepPockets/blob/main/docs/design.md) (how it works, what was learned in the game),
[docs/HANDOVER.md](https://github.com/tv7/DeepPockets/blob/main/docs/HANDOVER.md) (what was tried, version by version),
[docs/research.md](https://github.com/tv7/DeepPockets/blob/main/docs/research.md) (why it looks like this).

## Credits
Built on [ViceHook](https://github.com/0x000NULL/vicehook), with parts of [Kerosene](https://github.com/ACDevkit/Kerosene) and a
method from VISE. Archives through vicerpf-core, textures through bcpack-rs. Details in
[THIRD_PARTY.md](https://github.com/tv7/DeepPockets/blob/main/THIRD_PARTY.md). MIT licence.
