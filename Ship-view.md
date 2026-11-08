The ship view draws your ship's cargo racks as boxes and every crate in its place. Here you follow the plan, and here
you make the plan follow what the cargo elevator really did.

## Read the ship view

At first you see the ship from the front, from the port side and from above: the bow points to the lower left, the
port side faces you. Long ships (more than twice as long as wide, such as the C2 or the Hull C) start seen from the port
side, framed on their loaded racks and the bow; their empty racks are dimmed. Each rack shows its number.

- **Color** = destination. After the last color of the set, the colors repeat hatched `/`, then hatched `\`; the legend
  says so.
- **Bright white edge** = loaded (see [Legend and delivery states](Legend-and-delivery-states)).
- **Gray** = delivered.
- **Outline only** = a free cell (1 SCU).
- **Red** = a crate that can't lie like this (see [Stacking and red crates](#stacking-and-red-crates)).

Each crate is one box in its shape: a 4 SCU crate is 2 × 2 × 1 cells. The plan keeps each destination's crates together,
gives each destination a rack of its own where it can, and keeps crates off other destinations' cargo where a layout
allows. Crates stay where the plan says, after a restart too, until you move them. With **Grouping: By destination** a
shared rack holds each destination as a block of its own ([Layout](Plan-and-editor#layout)).

Hover over a crate to see what it is, e.g. `Everus Harbor · Rack 1 · port upper · 4 SCU Titanium crate (1 of 3)`, with
`(loaded)` or `(delivered)` at the end when it applies and the rack's load in a second line. Anywhere over a rack you
see its load, e.g. `Rack 3 · 6 / 16 SCU`.

## Turn, zoom and move the view

![Turning, zooming and resetting the ship view](media/shipview-orbit-zoom.gif)
<!-- SHOT: H4 -->

| Mouse | What it does |
|---|---|
| Left drag | Turns and tilts the ship |
| Right drag next to the crates | Moves the view |
| Mouse wheel | Zooms in and out at the cursor |
| Double-click next to the cargo | Back to the starting view |

**Reset view** in the header and its hotkey do the same as the double-click. The view stays as you leave it, per ship:
after a restart, and when you switch to another ship and back. How far the wheel zooms in is **Max zoom per cell** in
the [Preferences](Preferences#ship-view): 160 pixels per cell by default, measured at the middle of the view, since the
view is in perspective and nearer cells look larger. Zooming out goes far enough to see the whole hull.

## Move a single crate

When the elevator put a crate somewhere else than planned, make the plan follow the plate:

1. **Right drag** the crate onto the cell where it really lies, in the same rack or another one.
2. Point at a crate to put yours on top of it, or at a free cell to put it into that gap. It drops down to the next crate
   or the plate below, never hanging in the air.
3. While you drag, the crate fades and a **cyan ghost** shows where it will go. Let go.

![Dragging a crate into another rack](media/shipview-move-crate.gif)
<!-- SHOT: H5 -->

Delivered crates can't be dragged: they are off the ship, and their cells count as free.

## Turn a crate

**Turn the mouse wheel while you drag a single crate**: each notch turns it by 90°, as it turns in the game. Let go on
the crate's own cell to turn it where it lies. Only crates of 2, 16, 24 and 32 SCU look different turned. While you drag
a selection or a legend line, the wheel zooms instead.

![Turning a 2 SCU crate with the mouse wheel while dragging](media/shipview-rotate-crate.gif)
<!-- SHOT: H6 -->

## When there is no room

If the crate can't lie at that cell, the app finds room instead of saying no, and the ghosts show it before you let go.
It tries, in this order:

1. the nearest free place in that rack;
2. that rack laid out anew, so other crates in it may move;
3. other destinations' crates moved out of that rack into others: `Moved 2 crates for HDMS-Edmond to rack 4 to make room`;
4. another rack: `No room in rack 1 – placed in rack 4`, or for a door that is too small
   `Rack 1: door limit 2 SCU – placed in rack 2`.

Every crate that changes place fades and gets a cyan ghost, and the amber line says what moved. Crates that lay on the
one you pulled away settle down. If the crate fits nowhere, its ghost turns **red**, the tool tip says
`no room for 4 SCU crate`, and nothing moves. The app never splits a crate on its own.

![Dropping a crate into a full rack moves other crates out of the way](media/shipview-make-room.gif)
<!-- SHOT: H9 -->

## Select crates

1. **Right click** a crate: a magenta edge marks it. Right click more crates to add them.
2. Every other crate of the same mission gets a white edge, and the rest is dimmed.
3. With exactly one crate selected, a line top left says where it comes from, what it is and where it goes:
   `from Lorville · Titanium · to Everus Harbor` (`from ?` where the mission doesn't say).

Right click a selected crate again to take it out, or right click free space to clear the selection. Any change of the
plan clears it too. The legend's check boxes select as well (see
[Legend and delivery states](Legend-and-delivery-states#select-with-the-check-boxes)).

![A selected crate with the info line](media/shipview-select.png)
<!-- SHOT: H7 -->

## Move several crates

Right drag any selected crate: the whole selection goes along, every crate keeping its place relative to the one you
hold, even across racks. If it doesn't fit as it is, the app finds room as above, crate by crate. A selection moves as a
whole: if one crate fits nowhere, nothing moves.

## Move a legend line or a mission

1. **Right drag a line in the legend** onto a rack; right drag a mission's header to move the whole mission.
2. The crates fade, the rack gets a cyan edge, and the ghosts show where they go.
3. Let go: the crates are laid into that rack, other crates rearranged or moved to make room. What doesn't fit goes into
   another rack (`No room in rack 3 – placed in rack 4`).

![Dragging a legend line onto the empty rack](media/shipview-legend-drag.gif)
<!-- SHOT: H8 -->

To take a move back, use **Undo**.

## Split and merge crates

Sometimes the elevator hands out two 2 SCU crates where the plan has one 4 SCU crate, or the other way round.

- **Split** (scissors): select one crate and click it. It becomes the two largest crates that add up to it, in the same
  place: a 4 becomes 2 + 2, an 8 becomes 4 + 4. Need smaller ones? Click again; the parts stay selected.
- **Merge** (chain links): select two or more crates and click it. They become one crate.

![Splitting a 4 SCU crate and merging it back](media/shipview-split-merge.gif)
<!-- SHOT: H10 -->

Merging follows the game's rules: crates of one destination, one commodity and one contract item, in one rack, adding up
to a crate size (1, 2, 4, 8, 16, 24 or 32 SCU) no larger than the contract allows, and lying together in exactly that
crate's shape (two 2s side by side make a 4, two 2s in a row don't). Drag them together first if they lie apart. A
grayed-out button says why when you hover over it, e.g. `The crates hold different commodities.` or
`1 SCU crates can't be split.` Split and merge never move other crates, and the editor's **Crates** column follows.

## Stacking and red crates

The app doesn't know your route, so it doesn't say which stop comes first; the colors show what lies where. A rack with
two colors holds two destinations. A crate whose color sits on top of another's has to come off before the cargo below
can go. The plan avoids that where a layout allows.

**Red** marks a crate that can't lie like this: overlapping another, or resting on cargo with only part of its bottom.
That happens after cargo below it was delivered (see
[Legend and delivery states](Legend-and-delivery-states#when-cargo-leaves)) or in a plan file edited by hand. Red outlines
the crate and the rack's edges, with a red line below the legend. Drag the crate to where it really lies.

## Outline, wedge and hologram

Under the racks lies your ship's outline seen from above, so you can tell bow, sides and shape at a glance. A ship
without an outline shows a wedge in front of the racks instead, with "Bow" on its floor.

![The ship view with the outline](media/shipview-outline.png)
<!-- SHOT: H11 -->

Instead of the outline the ship's 3D hologram can stand around the racks, true to scale, with the racks inside its hull:
**Backdrop** in the
[Preferences](Preferences#ship-view). The hologram is an optional download (see
[Ships and cargo grids](Ships-and-cargo-grids#ship-holograms)). Until it is there, or when it can't be fetched, the
outline shows.

Hull, outline and racks come from the same game model, so the racks sit where they sit in your ship. Where the game
tilts a rack, as on the Hull B or the Railen, the view tilts it too, and crates, drag and drop and tool tips follow it
(see [Ships and cargo grids](Ships-and-cargo-grids#ship-data)).

![The ship view with the shaded hologram](media/shipview-hologram.gif)
<!-- SHOT: H12 -->
