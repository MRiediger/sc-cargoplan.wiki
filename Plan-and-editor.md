The mission editor is where you type contracts, and where you start over, re-plan or share a route. Contracts you
[scan](Scanning-contracts) with F3 or the editor's **Scan** button fill in their rows by themselves.

## Open the editor

Click the **pencil** in the overlay header, or **Open editor** while there is no plan. The editor is a normal window:
it takes the focus while you type, so click back into the game (or Alt+Tab) afterwards. Its title says
**Missions – unplanned changes** while your rows differ from the plan. The line on top names the ship you plan for;
change it with the ship name in the overlay header.

![The mission editor with the test plan](media/editor-rows.png)
<!-- SHOT: D5 -->

## Enter a contract

1. Type into the empty row at the bottom, or press **Add**.
2. Fill in one row per contract item, as the contract states it:
   - **Destination**, e.g. `Everus Harbor`
   - **Commodity**, e.g. `Titanium`
   - **SCU**, the whole amount
   - **Max size**, the max crate size: the "4 SCU or smaller" of the contract text. Pick it from the drop-down with the
     mouse or the arrow keys.
   - **Pickup** (optional), where you collect the crates, e.g. `Lorville`, or `Area18 / Lorville` for several places
3. Press **Plan**. The overlay shows where each crate goes, the editor saves the rows and closes.

A contract with two commodities for one destination is two rows with the same destination. A new row takes the max crate
size and the pickup of the row above; the first row starts at 4.

The columns, from left to right: **Stop**, **Pickup**, **Mission**, **Destination**, **Commodity**, **SCU**,
**Max size**, **Crates**.

### Mistakes show in red

A row turns red when the destination or commodity is empty, the SCU isn't a whole number above 0, or typed crates don't
work out. The reason is in the row's tool tip and below the grid (`Row 2: SCU must be a whole number above 0.`).
**Plan** stays off until every row is fixed; hover over it to see why. If the missions don't fit the ship, the reason
shows in the same place and the editor stays open.

## The crate mix

The **Crates** column shows how the cargo elevator hands the crates out: the largest allowed crate as often as it fits,
the rest in smaller ones. 6 SCU at max 4 is `4+2`; 15 SCU at max 4 is `3×4+2+1`.

A size that repeats shows as count × size, largest first: `6×32+16+4+2+1` is six 32 SCU crates, then one each of 16, 4,
2 and 1. The legend writes the mix the same way. A long mix wraps in the cell.

Your ship sets a limit too: no crate larger than its largest rack, or than a rack's door takes. On the Clipper, whose
door takes crates up to 2 SCU, 8 SCU become `4×2` and the overlay says `crates capped to 2 SCU (door limit)`. On the
Hull A a 32 SCU contract becomes `2×16` (`crates capped to 16 SCU (largest rack)`). Change the ship and the mix follows.

### The kiosk delivered something else

1. Click the **Crates** cell.
2. Type what you got, crate sizes joined by `+`, in either form: `2x32+16` (count x size) or `32+32+16`. Spaces are
   fine. The cell then shows it as `2×32+16`, largest first.

Crates typed by hand show in *italics* and stay when you change the ship. Clear the cell to go back to the worked-out
mix. The sizes must add up to the SCU, be crate sizes (1, 2, 4, 8, 16, 24, 32) and not be larger than the max crate
size. If they don't add up, the row turns red and names the sum: `The crates add up to 48 SCU, not 80.`

## Order and sorting

The **Stop** column numbers the destinations in the order you entered them; the legend and the colors follow it. It
doesn't decide the racks, and which stop you fly to first is up to you. Stops follow the first row of each destination,
so `Riker, Shubin, Orison, Shubin` gives stops 1, 2, 3, 2. Destinations match regardless of upper or lower case.

- **↑** / **↓** move the selected row.
- Click the **Mission** or **Destination** header to sort, again to sort the other way, a third time for the order you
  entered. Sorting only changes what you see: the plan, the stops and the colors stay. **↑** / **↓** work once the sort
  is off.

## Rows of a scanned contract

The **Mission** column shows where a row came from: `#3` is the scan's number, the same as in the legend's header;
empty means typed. In a plan from before v0.4.0 the contracts from ContractTracker become scan missions `#1`, `#2` …

- **Add to mission**: the scan missed a destination? Select a row of that contract and click it. A new row right
  below belongs to the same mission. Fill it in and press **Plan**.
- Rows you add or change in a contract show `#3 ✎`. A later scan of the same contract leaves them alone; they go with
  the contract if you delete it.
- **Add** always starts a typed mission of its own.

## Remove rows and missions

- **Remove** takes the selected row out of the rows. Like every edit, it counts once you press **Plan**.
- **Delete mission** takes the selected row's mission out of the plan at once, with its crates. Nothing else moves, and
  you don't press **Plan** for it. Typed rows of one destination count as one mission.

![Delete mission takes a mission out of the plan at once](media/delete-mission.gif)
<!-- SHOT: D12 -->

## Plan

**Plan** turns the rows into a new plan, shows it in the overlay, saves it and closes the editor.

- Cargo you marked **loaded** stays where it lies; the rest is laid out around it.
- What you ticked **delivered** stays delivered.
- Crates you moved by hand that are not loaded are laid out anew.
- A destination whose rows you changed is planned again, and the amber line says so
  (`Riker: changed in the editor – no longer loaded`).
- If the rest of a contract you loaded in part finds no room around the loaded cargo, **Plan** says so and the editor
  stays open.

Closing the editor without **Plan** throws away your changes to the rows, not your plan.

## Layout

The **Layout** line above **Plan** decides how crates lie in a rack. All six take effect when you press **Plan** and
are saved with the plan. **Discard cargo** and **Clear rows** keep them.

- **Fill order:** which end of each rack the crates start from: **Bow first** or **Stern first**.
- **Rows:** which way the rows of crates run in a rack: **Lengthwise**, along its length, or **Crosswise**, across its
  width. In most racks the length runs bow to stern; a rack at an angle takes its own. Racks that stack sideways, like
  the Hull A's plates, ignore it.
- **Grouping:** **None** puts the largest crates first, whichever destination they are for. **By destination** gives each
  destination a block of its own in a rack it shares, in the order of the legend. With **Lengthwise** the blocks run
  along the rack, with **Crosswise** across it; a rack that stacks sideways runs them along its length.
- **Section gap:** **None**, **1 row** or **2 rows** left empty between blocks, so you can get at the crates with the
  tractor beam. Only with **By destination**.
- **Sides:** **None**, **Port first** or **Starboard first**. With a side chosen, the racks of that side fill first on
  ships with racks left and right, and each rack's width splits into two halves, one filled before the other, see
  [Sides](#sides).
- **Side overflow:** **Cross over** or **Wait**, with a side and **By destination**: what happens to a destination that
  doesn't fit the rest of the first half.

The cargo always comes first: blocks never make a contract wait in a **Plan** or a **Re-plan**, and they change no rack.
If they don't fit, the plan makes room in this order, and the last two steps say so:

1. Crates turn where that takes fewer rows, smallest destination first.
2. The gaps shrink, from 2 to 1 to none. Crates that turned stay turned.
3. The smallest destinations share a block (`Rack 1: Melodic Fields shares a section with Faithful Dream`).
4. If that still doesn't work, the rack lies as with **None** (`Rack 1: sections don't fit – laid as with None`).

A scanned contract for a destination that already has a block lays that block anew with the new crates, so it stays
closed; a block it shares with another destination is laid anew whole. Other blocks don't move, and neither does a crate
ticked **loaded** or **delivered**: if those leave a gap, a line says so (`Rack 1: Riker has a gap – loaded crates`).
A new destination gets a new block behind the last one. If it can't, it lies in free cells and a line says so:
`Rack 1: Riker placed outside sections (capacity)` or `Rack 1: Riker: no free section – Re-plan`. **Re-plan** builds the
blocks anew; a contract can also wait until then, because the gaps split up the free room. Blocks are no lock: move any
crate wherever you want, which clears a line about its destination.

### Sides

For flat cargo decks like the RAFT's, the Perseus's or the C2's: load one side full first, then the other. With
**Port first** the port half of each rack fills completely, both layers, before any crate goes to the starboard half;
**Starboard first** is the mirror image. Each half fills like a rack of its own, with **Fill order** and **Rows**, from
its outer edge inwards. On an odd width, like the Asgard's five cells, the middle column comes last and takes only
1 SCU crates and 2s lying lengthwise. No crate ever lies across the middle line.

- With **By destination** the blocks line up on the first side in the order of the legend, then on the second. A gap
  lies between blocks of one side, not at the start of the second.
- **Cross over:** a destination that doesn't fit the rest of the first side continues on the second, each part a block
  of its own. **Wait:** every destination lies whole on one side, in the first that has room, so a small one can still
  go back to the first side. One that fits neither side waits, even if there are free cells, and a line says so
  (`Rack 1: lanes full – a mission waits (side overflow off)`). A contract you scan with **Wait** that fits no side
  whole still comes in, outside the blocks (`placed outside sections (capacity)`); the next **Plan** or **Re-plan** puts
  it on one side or lets it wait.
- Blocks take whole rows, and crates over 1 SCU are two cells long, so rows fill in pairs: on the RAFT two contracts of
  40 SCU take all 12 rows of the port side, and a third goes to starboard whole although single cells are still free.
- **Racks by side:** on ships with racks left and right, like the Hull B, the Hull A, the Carrack or the Hermes, every
  rack of the first side fills before a rack of the other; racks across the middle line come last. Contracts take the
  sides in the order of the legend, and **Cross over** and **Wait** work between the sides as within a rack. With
  **Wait**, a contract that fits neither side whole waits (`Rack 3: sides full – a mission waits (side overflow off)`),
  unless some of it is already loaded (`Rack 3: Riker crosses sides – side overflow off`). Within a side the racks fill
  as with **None**, and a rack wide enough still splits into its two halves.
- On ships without racks on both sides, sides decide only where crates lie in a rack, never which rack or whether a
  contract fits: the plan is the same as with **None** but for the cells.
- A rack under four cells wide, or one that stacks sideways like the Hull A's plates, keeps its whole width
  (`Rack 1: lanes need a rack at least 4 wide`); on ships with racks on both sides that goes without saying.
- Moving a crate by hand ignores the sides, as it ignores blocks.

## Re-plan

Use **Re-plan** when the plan has grown in pieces: two contracts are loaded, and a third one says
`⚠ doesn't fit (no room for 16 SCU crates)` although there is room, only not in one piece.

1. Click **Re-plan** in the editor, ↻ in the header, or press its hotkey.
2. A question appears: **Re-plan? The cargo on board is laid out anew: crates change racks and cells, you restack the
   ship, and manual moves are lost. Loaded cargo stays where it lies; ticks and crate sizes stay.** **No** is
   preselected, so Enter keeps your plan.
3. Click **Yes**. Then restack the ship at the cargo elevator as the overlay shows.

Re-plan keeps your ticks, the crate sizes (split, merged or typed), the layout, the legend's order and colors, and
the missions. Cargo marked loaded stays where it lies. Afterwards the amber line says what happened:
`Plan rebuilt – 4 crates moved`, `Plan unchanged`, or `Re-plan found no better layout` if a fresh layout would leave
more waiting. A contract that still doesn't fit is named (`– Everus Harbor still doesn't fit`). **Undo** takes it back.

The buttons are grayed out while no undelivered cargo is on board (**Re-plan: no cargo on board**). Rows you are
editing stay a draft: Re-plan works on the plan, not on the rows.

## Discard cargo

**Discard cargo** (called Discard plan before v0.8.0) empties the plan when the run is over: missions, crates and ticks
go, and the overlay shows the empty state of the first start. It doesn't ask; **Undo** brings the plan back. The layout
stays. A plan of the [Plan tab](Plan-tab) stays as well; **End plan** ends it.

The amber line says `Cargo discarded – scan your contracts to plan them again.` The scan numbers start at `#1` again.

## Next route

**Clear rows** empties the rows for the next route; the overlay keeps the old plan until you press **Plan**.

## Share a route: Import and Export

**Import…** replaces the rows with a mission file, **Export…** saves the rows as one (it is off while a row is red).
**Copy as text** copies the current plan as plain text, ready for Discord or your org chat.

![Importing the test plan and pressing Plan](media/editor-import-plan.gif)
<!-- SHOT: D6 -->

A mission file is plain JSON you can also write by hand. Export writes `"schemaVersion": 5` and the layout; importing a
file that names any of it sets it. Schema 3 and 4 files still import; schema 1 and 2 are refused. Every field:
[mission file format](https://github.com/MRiediger/sc-cargoplan/blob/main/docs/mission-format.md).

```json
{
  "schemaVersion": 5,
  "fillOrder": "bowFirst",
  "fillRows": "lengthwise",
  "grouping": "none",
  "sectionGap": 0,
  "sides": "none",
  "sideOverflow": true,
  "stops": [
    {
      "destination": "Everus Harbor",
      "items": [
        { "commodity": "Titanium", "scu": 12, "maxCrateSize": 4, "pickup": ["Lorville"] },
        { "commodity": "Stims", "scu": 3, "maxCrateSize": 2, "crates": [2, 1] }
      ]
    }
  ]
}
```

A mission file holds the missions' cargo only: scan numbers don't travel with it.
