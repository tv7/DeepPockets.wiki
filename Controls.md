# Controls

| | Keyboard and mouse | Controller |
|---|---|---|
| Open, close | Tap **N**, **Esc** | **RB + down**, **B** |
| Quick row of Loadouts | Hold **N**, **◀ ▶** to pick, let go to put it on | **RB + up**, then **A** |
| Another tab | **Q** **E**, or **1** to **5** | **LB** **RB** |
| Another filter | **[** **]** | **LT** **RT** |
| Move | Arrow keys or **WASD** | D-pad or left stick |
| Do it: carry, wear, use | **Enter** or double click | **A** |
| Second action: put away, give | **X** | **X** |
| Third action: take from Lucia or Jason | **T** | Hold **X** |
| More actions | **M** or right click | Hold **A** |
| Favourite | **F** | **Y** |
| Undo | **U** | Press the left stick |
| Search | **/** and type | Press the right stick, then pick it |
| Jason or Lucia | **C**, or click them at the top left | **View** |
| Turn your character | Drag with the mouse | Right stick |
| Rename a Loadout | **R** | **Y** |
| Change what's in a Loadout | **X**, or click a place in it | **X** |

The keys you can press are always shown at the bottom of the screen, as keyboard keys or controller buttons,
whichever you used last.

**A PlayStation controller:** the hints show its own buttons. A is ✕, B is ○, X is □, Y is △, LB and RB are L1 and R1,
LT and RT are L2 and R2, the stick presses are L3 and R3, View is Share (Create on a DualSense). To set one up, see [Installing](Installing#a-playstation-controller).

## Your own keys
Every key and button in the table can be changed, for example when another mod already uses N.

**In the game:** the cog at the top right, then **Keys** or **Controller buttons**. Pick an action and press the new key or
button. If another action already has it, the two swap, so one key never does two things. **Back to the usual ones** resets
the page. Esc, a click, or waiting 10 seconds leaves a choice as it was.

**Before starting the game:** open `DeepPockets.ini` next to the mod (in `mods`, or on VODKA in `plugins`), with the game closed.
- If there's a line `key open N`, change the N to the key you want, for example `key open F7`.
- If there isn't one yet, add the line at the end. Coming from an older version, the file has no key lines until
  Deep Pockets 1.7.0 or newer has saved once; adding the line works either way.

Each action has its own line, for example:

| The line | What it does |
|---|---|
| `key open F7` | Open and close with F7 instead of N |
| `key second G` | The second action on G instead of X |
| `pad hold LB` | Open with LB + down instead of RB + down |
| `pad do Y` | Y does what A did (and A takes Y's job) |
Key names: A to Z, 0 to 9, F1 to F24, NUM0 to NUM9, `` [ ] / ; = , - . ` \ ' ``, INSERT, DELETE, HOME, END.
Buttons: A B X Y LB RB LT RT LS RS VIEW MENU UP DOWN LEFT RIGHT. A line that makes no sense is skipped.

Two actions can't share a key: if you give one a key another already has, the two swap.

These always keep their job, so you can't lock yourself out: the arrows, Enter, Space, Esc, Backspace and Tab, and the d-pad
on the screen. The hints on screen show your own keys.

## The mouse
Everything can be clicked. You can also drag:
- a gun onto a place on you, or off you to put it away,
- a piece of clothing off you,
- an item onto Lucia or Jason to give it,
- a shirt, a cap or a gun onto a Loadout.

Double click does the main action, right click opens More.

## While the screen is open
Your controller, keyboard and mouse work only the screen: the game doesn't see them, so you won't move, shoot, turn the camera
or take out the phone. This holds for any controller, Xbox or PlayStation.
The world itself goes on. See [Safety](Safety).

## Settings
The cog at the top right:

| Setting | Choices |
|---|---|
| Size of the cards | Small, Medium, Large. Small and Medium keep to the right and leave your character in view. |
| Names on the cards | On, Off |
| Keep guns on your back out of sight | On (the default), Off. Hidden for you and for the police. |
| Button pictures | Automatic, Keyboard, Controller |

Settings are kept in `DeepPockets.ini` beside the mod.
