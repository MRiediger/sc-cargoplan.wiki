The legend below the ship view names every delivery: what goes where, in which crates. A click on a line moves it
through its states, from planned to loaded to delivered.

![The legend with mission headers and lines](media/legend-overview.png)
<!-- SHOT: H13 -->

## Read a legend line

Each line is one mission's cargo for one destination, in that destination's color:

| Line | Means |
|---|---|
| `To HDMS-Edmond · 8 SCU (2×4) · Agricium` | two 4 SCU crates of Agricium |
| `To Riker · 4 SCU · Titanium` | one 4 SCU crate |
| `To Green Glade Station · 5 SCU (4+1) · Pressurized Ice` | one 4 and one 1 |
| `To Everus Harbor · 15 SCU (3×4) Titanium, (2+1) Stims` | two commodities for one destination |

The sizes are the crates the plan holds, so after a split or merge they are the ones you have. Two missions to the same
destination give two lines in the same color. When the overlay is too narrow, the commodity shortens first, then the
destination; sizes and marks always stay. Hover over a line for its whole text.

### Mission headers

Once any mission names its pickup or comes from ContractTracker, the lines stand under a header per mission that says
where its crates are collected:

- `From Lorville`, or `From Area18, Lorville` for several places
- `From ?` where the mission doesn't say
- `From Lorville · #47`: the number is ContractTracker's id of the capture (`#47–48` for one capture of two
  commodities). It is ContractTracker's number, not one from the game.

Missions stand in the order their destinations first appear.

## Planned, loaded, delivered

| State | Looks like | How you get there |
|---|---|---|
| **planned** | the destination's color | the plan put it there |
| **loaded** | line ends in `▣`, crates with a bright white edge | click the line once |
| **delivered** | line struck through, crates gray | click the line again, or click one of the stop's crates in the ship view |

A click on a line goes **planned → loaded → delivered → planned**. A click on a crate in the ship view delivers the whole
stop, every mission's cargo for that station, and a second click takes it back.

![planned, loaded and delivered lines side by side](media/legend-ct-markings.png)
<!-- SHOT: E5 -->

- **Loaded** cargo stays where it lies: **Plan**, **Re-plan**, a sync and making room for other cargo go around it. You
  can still drag it yourself, split or merge it; it stays loaded.
- **Delivered** cargo is off the ship: its cells are free for new crates. Ticked back, it goes into its old cells while
  they are free, else into free cells.
- **Loaded** belongs to this ship: changing the ship plans everything anew and clears it
  (`2 crates were marked loaded – cleared for MISC Freelancer`). Delivered marks stay.
- A mission that waits for room can't be marked loaded: it has no crates on board yet.

Every change of state is saved at once and can be taken back with **Undo**.

## When cargo leaves

When cargo leaves the ship (you deliver it, a contract gone from ContractTracker takes its cargo out with **Remove from
plan**, you delete the mission), the
crates that lay on it sink straight down their column until they rest again, loaded or not. The amber line says so:
`1 loaded crate settled · 1 planned crate moved down`. A crate that comes to rest with only part of its bottom on cargo
stays there and shows red; drag it where it really lies.

## Select with the check boxes

The check box in front of a line selects that line's crates on board; the box at a mission's header selects the whole
mission. Several boxes add up.

- A box is ticked while all its crates are selected and shows a bar while only some are.
- Clicking a box with a bar selects the rest; clicking a ticked box takes its crates out.
- A click on the box never changes the state of the line. The click on the line next to it does.

![Selecting a line's crates with its check box](media/legend-checkboxes.gif)
<!-- SHOT: H14 -->

What you can do with a selection: [Ship view](Ship-view#move-several-crates).

## Missions without room

A mission that doesn't fit gets a line of its own, without crates:

`Riker · 16 SCU (2×8) · Gold · ⚠ doesn't fit (16 SCU, 8 free) – tick to drop`

- Click the line to drop the mission (it can be undone), or wait: it is placed as soon as there is room, at the next
  capture or with **Sync from ContractTracker**. `fits now, placed at the next sync` says there is room now.
- The reason can also be `doesn't fit (no room for 16 SCU crates)` (there is room, only not in one piece: try
  [Re-plan](Plan-and-editor#re-plan)), `doesn't fit (no rack accepts 4 SCU crates, door limit 2 SCU)` or
  `doesn't fit (ship takes 32 SCU crates only)`.

The header shows the waiting SCU too: `· 16 waiting`.

### Cargo delivered before a ship change

After a ship change, cargo you had delivered was never on the new ship: it takes no room there and isn't drawn, only its
legend line stays struck through. Tick it back and it is laid into free cells.

## Marks from ContractTracker

A capture can't always read everything. The line then says so, at the stop it concerns:

- `4 SCU?`: the contract named no max crate size, so the largest crate that fits was assumed. Check the kiosk; correct
  the **Max crate** in the editor if it differs.
- `⚠ 1 of 3 destinations`: the contract lists more destinations than were read. Capture it again, or add the missing
  rows with **Add to mission** in the editor.
- `⚠ duplicate?`: another mission without a tick has the same cargo for the same destinations and the same reward. Two
  real contracts: ignore it, it goes with the first tick. A second capture of the same contract: delete one in the
  editor.
- `· gone` at the end of a mission's header: ContractTracker no longer lists the contract. It stays as it is until you
  delete it (see [ContractTracker integration](ContractTracker-integration#handed-in-or-deleted-in-contracttracker)).

![A legend line with a mark from ContractTracker](media/legend-ct-markings.png)
<!-- SHOT: E6 -->

## Long legends

With many missions, the lines take at most a share of the overlay's height (**Max. height** in the
[Preferences](Preferences#legend-layout), 50 % by default) and scroll with the mouse wheel. Missions without room, red
warnings and the color hint stay below them, never scrolled away. A locked overlay takes no mouse wheel: unlock it or
show the cursor to scroll.

**Show the destination lines** off (same section) hides the lines; hints and warnings stay.
