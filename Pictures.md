# Pictures

The game has no picture of each piece of clothing, snack or note. Deep Pockets makes them, from **your own copy of the game,
on your own PC**. The download contains no picture or model of the game: only the program and a list of numbers that says
which model belongs to which item.

## How it works
- The first time the screen opens, the mod writes a list of everything you own and starts `DeepPocketsPictures.exe`
  (in `mods/DeepPockets`) quietly in the background, below normal priority.
- It reads each item's model and textures from your game folder and draws it: three lights, a shadow, its real colours.
- Each picture is kept in `mods/DeepPockets/pictures` as a PNG named after the item's code, for example `4ACC38EE.png`.
- Pictures fill in on the screen as they're made. From an empty start: 136 pictures in 13 seconds, with the game running.
- Something you pick up later gets its picture the first time it shows up, in about a second.

**Watches** show their real face: brand, numbers, small dials, date, and hands. Digital watches show their screen.

## Where it finds the game
By itself: from AMER's `game-dir.txt`, from the game the layer has loaded, or from VODKA's launcher settings. If it still
picks the wrong folder, put a `game-dir.txt` with the game folder in the `DeepPockets` folder next to the mod.

## Something looks wrong?
Delete that item's PNG from `mods/DeepPockets/pictures` and open the screen again: it's made again. Delete the whole
`pictures` folder to make them all again. Your own pictures work too: put a PNG named after the item's code in that folder.
