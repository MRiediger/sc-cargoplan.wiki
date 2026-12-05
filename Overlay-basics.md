The overlay is a normal, borderless window that stays on top of the game. Clicking it doesn't take the focus from
Star Citizen, so a terminal keeps working while you tick off cargo. The one exception is the [Plan tab](Plan-tab)
while unlocked: it takes the focus, so its scroll bars work over the game (see [Cargo and Plan](#cargo-and-plan)).

## The header

![The overlay header with its buttons](media/overlay-header.png)
<!-- SHOT: H1 -->

From left to right:

| Element | Tool tip | What it does |
|---|---|---|
| Ship name with ˅ | Your ship. Click to change it; … | Opens the ship list with each ship's capacity (see [Ships and cargo grids](Ships-and-cargo-grids)) |
| `56/64 · 8 free` | the numbers in words | How full the ship is (see below) |
| Scissors | **Split crate** | Splits the selected crate (see [Ship view](Ship-view#split-and-merge-crates)) |
| Chain links | **Merge crates** | Merges the selected crates |
| ↻ | **Re-plan: …** | Lays out the cargo on board anew (see [Plan and editor](Plan-and-editor#re-plan)) |
| Pencil | **Enter missions** | Opens the mission editor |
| ↶ / ↷ | **Undo** / **Redo** | Shown only while there is something to undo or redo (see [Undo and redo](#undo-and-redo)) |
| Reset | **Reset view** | Brings the ship view back to its starting view |
| Gear | **Settings** | Opens the settings window (see [Preferences](Preferences)) |
| X | **Exit** | Closes SC-CargoPlan |
| Padlock | **Unlocked** / **Locked – clicks pass through** | Locks the overlay click-through (see below) |

When every destination is ticked off, **All stops delivered.** stands at the right end of the header, next to the
buttons.

### How full is the ship?

`56/64 · 8 free` means 56 SCU on board of 64, 8 free. Two parts follow when they apply:

- `· 40 ▣`: 40 SCU of it are marked loaded (see [Legend and delivery states](Legend-and-delivery-states)).
- `· 16 waiting`: a mission of 16 SCU waits for room. That is the moment for [Re-plan](Plan-and-editor#re-plan).

On a narrow overlay the numbers turn short: `56/64`, and `56/64 +16` while 16 SCU wait for room. The `+16` is the
waiting cargo, the same 16 as in `· 16 waiting`: crates that have no place in the ship yet.

Large numbers get a thousands comma: `56/4,608 · 4,552 free` on a Hull C. Delivered crates are off the ship and don't
count. Hover over the numbers to read them in words, e.g.
`56 of 64 SCU on board · 8 free · 40 loaded · 16 waiting`. Each rack says its own load as a tool tip anywhere over it,
e.g. `Rack 3 · 12 / 16 SCU`.

### On a narrow overlay

The ship name matters most, so it always stands in full. When the header runs short of room:

1. **All stops delivered.** goes. Its words stay in the tool tip over the numbers.
2. The numbers turn short: `56/64`, or `56/64 +16` while 16 SCU wait for room.
3. The tool buttons (scissors to reset view) move to a second line, at its left end in the same order. Gear, X and
   the padlock stay where they are.

While the overlay is locked, the header buttons are gone and so is the second line. The overlay can't be made narrower
than every ship name with its short numbers needs.

### Exit

The **X** closes SC-CargoPlan at once, without asking. Plan, ticks, position and look are saved before it closes.

## Cargo and Plan

Under the header, the tab strip **Cargo | Plan** switches between the overlay as you know it (ship, crates, legend) and
the [Plan tab](Plan-tab), which plans a run before you fly it. The selected tab is underlined and kept for the next
start.

- With **Plan** selected, F3 on an offer only notes the contract for the planner: `Observed (Plan tab): … – cargo
  unchanged`. Accepted contracts go into the cargo in both tabs.
- The Plan tab takes the focus while unlocked; click the game to give it back. The Cargo tab never takes it.
- Locked, the strip stays in view but can't be clicked.

## Update lines at the bottom

At the bottom of the overlay, up to two lines offer something new, each with **Update** and **Skip this version**:

- `Update available · v0.8.1`: a new version of CargoPlan (see [Updates](Updates)).
- `Ship data update available · 2026.12`: new ship data, without a new version (see [Updates › Ship data](Updates#ship-data)).

When both come, the ship data line stands below the update line. While the overlay is locked, the lines show only
their text; unlock it to click. A line goes when you skip it; after **Update** CargoPlan restarts with your plan and
ticks.

## Lock and click-through

### By itself

While Star Citizen is in front and has hidden the cursor (flight, first person), the overlay lets every click through
to the game, so it never catches a tractor-beam click. As soon as the cursor shows (mobiGlas, terminals, Esc menu) or
another program is in front, you can use the overlay again: hover, zoom, drag, tick.

In VR the mobiGlas and the terminals keep the cursor hidden, so the overlay stays locked there; a key of yours unlocks
it in the mobiGlas (see [VR mode › VR edit](VR-mode#edit-in-the-mobiglas-vr-edit)).

While the game has the mouse, an open mission editor or settings window hides as well and comes back with the cursor.

### By hand: the padlock

Click the padlock at the right end of the header to lock the overlay: it stays click-through even with the cursor
showing, so every click goes to the game. Click it again to unlock. Closed and amber means locked, open means
unlocked.

![Locked overlay: header buttons hidden, amber padlock](media/overlay-locked.png)
<!-- SHOT: H2 -->

While the overlay is locked (by hand or by itself):

- The header buttons are hidden, and the ship name and the numbers take their room (see
  [On a narrow overlay](#on-a-narrow-overlay)).
- The ship view takes no mouse input, and the mouse wheel doesn't scroll the legend.
- Crates you selected stay marked, so you can select what you look for, lock, and keep the marks in view at the
  elevator.
- A drag you are in the middle of ends without moving anything.
- The hotkeys still work.

## Reset view

**Reset view** in the header, a double-click next to the cargo, or the `resetView` hotkey brings the ship view back to
the ship's starting view. The view you leave is saved per ship; the reset brings the starting view back for the next
start too. See [Ship view](Ship-view#turn-zoom-and-move-the-view).

## Undo and redo

**Undo** (↶) and **Redo** (↷) in the header, or their hotkeys, go back and forward through your changes to the plan:

- moving crates and legend lines, turning a crate, split and merge
- **Re-plan**, **Plan** in the editor, **Delete mission**, **Discard cargo**
- every click that loads, delivers or takes back a delivery

The last 100 changes can be undone. A new change drops what you could redo.

- A [scan](Scanning-contracts) is a step of its own: **Undo** takes a scanned contract out again.
- Changing the ship empties the history (the amber line says `Undo history cleared by ship change`).
- Closing the overlay empties it too: undo is not saved.

## Hotkeys

Hotkeys work while Star Citizen or a CargoPlan window is in front, also while the overlay is locked, but not while you
type in one of CargoPlan's text boxes. CargoPlan reads the keys itself, so the key also reaches the game. Only the scan
has one by default, **F3**; the others are **not set**: any default could clash with one of your Star Citizen bindings.

Start Star Citizen and CargoPlan without administrator rights (or run CargoPlan as administrator too). If only the game
runs as administrator, Windows hides key presses from CargoPlan while the game is in front, and an amber line says so.
If the RSI Launcher runs as administrator, it starts the game as administrator too.

| Settings window | `settings.json` key | Default | What it does |
|---|---|---|---|
| **Lock / unlock** | `toggleLock` | `null` | Switches the padlock |
| **Hide / show overlay** | `toggleOverlay` | `null` | Hides the overlay and brings it back where it was; hidden, it also leaves the taskbar |
| **Scan contract** | `scanContracts` | `"F3"` | Reads the contract open in the mobiGlas into the plan, like the editor's **Scan** (see [Scanning contracts](Scanning-contracts)) |
| **Re-plan** | `replan` | `null` | Like ↻, asks first |
| **Discard cargo** | `discardPlan` | `null` | Empties the cargo, like the editor's button |
| **Undo** | `undo` | `null` | Like ↶ |
| **Redo** | `redo` | `null` | Like ↷ |
| **Reset view** | `resetView` | `null` | Like the header's **Reset view** |
| **VR on / off** | `toggleVr` | not set | Turns the [VR mode](VR-mode) on and off; set in the section **VR** |
| **Recenter in VR** | `recenterVr` | not set | Puts the overlay in the headset back where it belongs, relative to your view |
| **Place in VR (hold)** | `placeVr` | not set | Hold, look where the overlay should hang, release |
| **Edit in VR on / off** | `editVr` | not set | In VR, unlocks the overlay while the cursor is over it; suggested F1, your mobiGlas key (see [VR edit](VR-mode#edit-in-the-mobiglas-vr-edit)) |

### Set a hotkey

1. Open the settings (gear) and go to the section **Hotkeys**.
2. Click the button next to the action (it says **Not set**). It now says **Press the keys…**.
3. Press the combination. It works at once and is saved.

**Esc** cancels the recording, **Clear** removes the hotkey.

### Which keys work

- **Ctrl**, **Alt** or **Win** is required, except for the F keys `F1`–`F11` and `F13`–`F24` and the numpad keys,
  which work alone. **Shift** can be added, but not to a numpad key alone: Windows turns that into the key with NumLock
  off.
- Plus exactly one key: `A`–`Z`, `0`–`9`, `F1`–`F24`, `Num0`–`Num9`, `NumAdd`, `NumSubtract`, `NumMultiply`,
  `NumDivide`, `NumDecimal`, `Pause`, `ScrollLock`, `Insert`, `Delete`, `Home`, `End`, `PageUp`, `PageDown`.
- **Numpad:** `Num5` works with NumLock on and off; the other digits and `NumDecimal` need NumLock on, since with it
  off they are the arrow and navigation keys.
- **Space** and **F12** are reserved: Space is a core Star Citizen key, and Windows keeps F12 for debuggers.
- Two actions can't share a combination; the window says which one has it.
- The key also reaches the game: pick a combination none of your Star Citizen bindings use, and check it in the game's
  keybinding settings. Some VR hotkeys share a game key on purpose, **Edit in VR** the mobiGlas key (see
  [VR mode › Hotkeys](VR-mode#hotkeys)).

If a hotkey does nothing, see [Troubleshooting](Troubleshooting#a-hotkey-does-nothing).

In `settings.json` (overlay closed) a hotkey is written as text such as `"toggleLock": "Ctrl+Alt+K"`: modifiers in any
order, the key last, `null` for none.

## Start switches

`SC-CargoPlan.exe` takes two optional switches, e.g. in a shortcut:

| Switch | What it does |
|---|---|
| `--locked` | Starts with the padlock locked |
| `--plan <file>` | Loads this plan file instead of your saved plan; it replaces `plan.json` at the next save |
