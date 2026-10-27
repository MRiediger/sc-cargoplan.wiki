SC-CargoPlan knows 97 ships with cargo racks, plus one cargo module configuration. Pick the one you fly; the plan
follows its racks, door sizes and grid.

## Pick your ship

1. Click the ship name at the left end of the overlay header.
2. Pick your ship from the list. It is grouped by manufacturer; the ships you chose last stand on top under **Recent**.
3. To find a ship faster, just type: the name line becomes a search field (**Search ships…**), and every key narrows the
   list by name or manufacturer code (`hull c`, `crus`).

![Picking a ship by typing into the ship list](media/ships-select.gif)
<!-- SHOT: H3 -->

- **Enter** picks the ship when only one is left. **Esc** empties the search, a second **Esc** closes the list.
- While the list is open your keys go to the search, not to the game. After picking, one click into the game gives it
  the keys back.
- Like the header buttons, the list is hidden while the overlay is locked; the name stays.
- A ship file that can't be read stands under **Not loaded**, with the reason as a tool tip.

### Change ship with a plan

With a plan, the overlay asks first: **Re-plan for MISC Freelancer? Crate positions change and manual moves are lost;
split crates keep their sizes.** **Yes** is preselected. Then it plans your missions anew for the new ship.

- Delivered marks stay. Cargo you delivered was never on the new ship, so it takes no room there and isn't drawn; its
  legend line stays struck through.
- Loaded marks are cleared: loaded belongs to the ship it was loaded on.
- The undo history is emptied.

### Ships with a cargo module

A ship whose cargo module changes its hold has a line of its own: **Aurora Mk II · TS module** next to **Aurora Mk II**
(under RSI). Pick the one you fly; switching is a ship change like any other.

## Where the grids come from

The cargo grids come from [fleetyards.net](https://fleetyards.net), which publishes CIG's ship data. They are drafts: only
the MISC Hull A was measured in the game. On most ships the arrangement of the racks in the hull is an estimate, and
which side is port or starboard comes from the rack names.

### Door limits

Some holds have a door smaller than the hold. No crate larger than the door gets in, so the plan caps the crate mix
(`crates capped to 2 SCU (door limit)`):

| Door limit | Ships |
|---|---|
| 2 SCU | ORIG 300i, ORIG 315p, RSI Apollo Medivac, RSI Apollo Triage, DRAK Clipper, DRAK Cutlass Black, GREY Shiv, AEGS Reclaimer (4 racks), AEGS Idris-P (some racks) |
| 8 SCU | ARGO MOTH, CNOU Nomad |
| 16 SCU | ORIG 400i, AEGS Idris-M, AEGS Idris-P, MISC Starfarer, MISC Starfarer Gemini |

The Clipper's door was checked in the game; the other limits come from the data. Some racks may have a door limit the
data doesn't name.

### Racks for large crates only

Some racks take only large crates: every rack of the MISC Hull C takes 32 SCU crates only, the ARGO MPUV Tractor 16 SCU and
up, the ARGO CSV-SM 4 SCU and up. A contract with smaller crates waits:
`⚠ doesn't fit (ship takes 32 SCU crates only)`. The app never makes crates larger than the contract allows.

## Ship outlines

The outline under the racks is traced from Fleetyards' top-view renders of CIG's ships. These silhouettes are not under
SC-CargoPlan's MIT license; see
[`outlines/NOTICE.md`](https://github.com/MRiediger/sc-cargoplan/blob/main/outlines/NOTICE.md). A ship without an
outline shows a wedge at the bow instead.

## Ship holograms

The 3D hologram behind the racks (**Backdrop** in the [Preferences](Preferences#ship-view)) is an optional download from
this project's GitHub release
[`holo-v1`](https://github.com/MRiediger/sc-cargoplan/releases/tag/holo-v1). The holograms derive from game models (via
Fleetyards) and may be withdrawn on request; they are not under the MIT license either, see the release's `NOTICE.md`.

- One file per ship is downloaded from github.com when you pick the ship. The app asks for the list of holograms at most
  once a day. Nothing else is sent.
- **Download ship holograms** off (Preferences, **Ship view**) means no network access at all. Holograms already
  downloaded stay in `%LocalAppData%\SC-CargoPlan\holo\holo-v1\`.
- Until a hologram is there, and when it can't be fetched, the outline shows. The first failure of a run says why in an
  amber line: `Ship hologram not available: no answer from github.com within 5 s – showing the outline`.
- A hologram look takes about 40–50 MB more memory.

## Wrong grid? How to report it

The grids are drafts, so a wrong one is likely somewhere. If a rack in the overlay doesn't match your ship in the game
(wrong size, missing rack, a crate that fits in the game but not in the plan):

1. Note the ship, the rack and what differs. A screenshot of the hold in the hangar helps.
2. Open a [ship report](https://github.com/MRiediger/sc-cargoplan/issues/new?template=ship.yml) (needs a GitHub account)
   and fill in the form: ship, racks with their size in cells, the direction a second layer of crates goes, your source
   and the Star Citizen version.

Can write JSON? A ship is one file in the `ships` folder; a pull request with the corrected file is even better, see
[CONTRIBUTING.md](https://github.com/MRiediger/sc-cargoplan/blob/main/CONTRIBUTING.md#contribute-a-ship).
