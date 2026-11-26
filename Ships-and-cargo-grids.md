SC-CargoPlan knows 109 ships and one cargo module configuration. Pick the one you fly; the plan
follows its racks, door sizes and grid.

## Pick your ship

1. Click the ship name at the left end of the overlay header.
2. Pick your ship from the list. It is grouped by manufacturer; the ships you chose last stand on top under **Recent**.
   Every ship shows its capacity on the right, `(64 SCU)`, `(4,608 SCU)`; a module configuration shows its own. The
   mouse wheel scrolls the list smoothly, so no ship is skipped.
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

## Ship data

The racks of all but two ships come from the game files: cargo grid data and ship models from
[cryon.rocks (Motherlode)](https://cryon.rocks/ops/cargo), extracted from the Star Citizen game files (ship data
`2026.11.1`, build `4.10.3-LIVE.13165946`). Size, place and stacking direction of every rack are the game's, and the
hull hologram and the outline come from the same models, so the racks sit where they sit in your ship. Newest: the
GAMA Hyun (32 SCU), and the F7C Hornet Mk II now from the game files too.

### Ship data updates

The ship data are built in a repository of their own,
[sc-cargoplan-shipdata](https://github.com/MRiediger/sc-cargoplan-shipdata), once a month from Motherlode's data. If
anything changed, there is a new data release, named by month (`ships-2026.12`). The ZIP brings the data of its day, so
CargoPlan works without a network.

1. Once per start CargoPlan asks for the latest data release. If it is newer than yours, the overlay's bottom line says
   `Ship data update available · 2026.12`, with **Update** and **Skip this version**.
2. **Update** downloads about 100 KB, checks every file and restarts CargoPlan (`Ship data updated · restarting`). Your
   plan and ticks stay. A saved plan for a ship whose racks changed is planned anew, and the overlay says so:
   `Plan was made for other racks, re-planned for …`.
3. **Skip this version** hides the line until a newer data release comes.

Which data you run on, the switch and **Check now**: [Preferences › Ship data](Preferences#ship-data). Messages and what
is sent: [Updates › Ship data](Updates#ship-data).

- **Racks at an angle:** where the game tilts or turns a rack, the overlay does too: the MISC Hull B, Railen, 890 Jump,
  Prowler Utility, Syulen, M80, Mustang Alpha, Mustang Alpha Vindicator and Cyclone.

  ![The MISC Hull B with its tilted racks in the ship's hologram](https://raw.githubusercontent.com/MRiediger/sc-cargoplan/main/docs/images/ships-hull-b.png)
  <!-- SHOT: H15 -->
- **Hull A, B and C** show their spindle extended: the game model's cargo pose, as the Hull A stands at the cargo
  elevator.
- **Whole cells:** the overlay places every rack on a grid of whole crate cells, so a rack can lie up to about half a
  meter off its place in the game. Its size and its crates are not affected.
- **Two ships still use data from [fleetyards.net](https://fleetyards.net):** the 135c and the 600i Executive Edition.
  Their grids, hologram and outline are drafts, and their racks lie in a generated row.

If a rack lies somewhere else in your ship, it is most likely in the game data itself. Report it (below); we pass it on
to Motherlode, and the next data release brings the fix to everyone.

### Door limits

Some holds have a door smaller than the hold. No crate larger than the door gets in, so the plan caps the crate mix
(`crates capped to 2 SCU (door limit)`):

| Door limit | Ships |
|---|---|
| 2 SCU | ORIG 300i, ORIG 315p, RSI Apollo Medivac, RSI Apollo Triage, DRAK Clipper, DRAK Cutlass Black, GREY Shiv, AEGS Reclaimer (4 racks), AEGS Idris-P (some racks) |
| 8 SCU | ARGO MOTH, CNOU Nomad |
| 16 SCU | ORIG 400i, AEGS Idris-M, AEGS Idris-P, MISC Starfarer, MISC Starfarer Gemini |
| 24 SCU | DRAK Corsair |

The Clipper's door was checked in the game. The game files describe the grid, not the door: the other limits come from
Fleetyards' data and the Corsair's from the game files. Some racks may have a door limit nobody has named yet.

### Racks for large crates only

Some racks take only large crates: every rack of the MISC Hull C takes 32 SCU crates only, the ARGO MPUV Tractor 16 SCU and
up, the ARGO CSV-SM 4 SCU and up. A contract with smaller crates waits:
`⚠ doesn't fit (ship takes 32 SCU crates only)`. The app never makes crates larger than the contract allows.

## Ship outlines

The outline under the racks is the top view of the ship's game model, at true size (from Fleetyards' renders for the
two ships above). These silhouettes are not under SC-CargoPlan's MIT license; see
[`NOTICE.md`](https://github.com/MRiediger/sc-cargoplan-shipdata/blob/main/NOTICE.md) of the ship data (also
`ship-data\NOTICE.md` next to the app). A ship without an outline shows a wedge at the bow instead.

## Ship holograms

The 3D hologram around the racks (**Backdrop** in the [Preferences](Preferences#ship-view)) is an optional download
from the [data release](https://github.com/MRiediger/sc-cargoplan-shipdata/releases) your ship data come from. The
holograms derive from the game models (via Motherlode) and may be withdrawn on request; they are not under the MIT
license either, see [`NOTICE.md`](https://github.com/MRiediger/sc-cargoplan-shipdata/blob/main/NOTICE.md).

- One file per ship, about 0.3 MB, is downloaded from GitHub when you pick the ship. The list of holograms comes with
  the ship data, so nothing else is asked for and nothing else is sent.
- **Download ship holograms** off (Preferences, **Ship view**) means no hologram downloads at all; the update check and
  the ship data check have their own switches ([Updates](Updates#what-it-sends)). Holograms already downloaded stay in
  `%LocalAppData%\SC-CargoPlan\holo\<ship data>\`, e.g. `holo\ships-2026.11.1\`.
- **New ship data, new holograms:** each data release brings its own; after a ship data update each ship downloads its
  hologram once more when first shown, and the old folder is deleted.
- **Coming from v0.5.x:** the holograms of `holo\holo-v3` are deleted once, and the overlay says so:
  `Ship holograms updated to match the new rack data – each ship re-downloads when first shown`.
- **Holograms withdrawn:** if a data release offers no holograms, every ship shows its outline, and the Preferences say
  so under **Download ship holograms** (`Holograms: not offered by ship data …`).
- **Old ship data:** only the last two data releases keep their holograms on GitHub. If you run on older ship data
  (updates skipped, or the check off), a ship whose hologram you haven't downloaded yet shows its outline. Update the
  ship data to get it back.
- Until a hologram is there, and when it can't be fetched, the outline shows. The first failure of a run says why in an
  amber line: `Ship hologram not available: no answer from github.com within 5 s – showing the outline`.

## Hauling data

The same data releases carry the hauling contract templates of Covalex and Red Wind Linehaul and the positions of
stations, planets and the places the templates name, for the [Plan tab](Plan-tab). They come from the Star Citizen game
files, extracted with [octfx/ScDataDumper](https://github.com/octfx/ScDataDumper) and published by the Star Citizen Wiki
as [StarCitizenWiki/scunpacked-data](https://github.com/StarCitizenWiki/scunpacked-data), the same extraction
[api.star-citizen.wiki](https://api.star-citizen.wiki) serves. v0.8.0 comes with those of `ships-2026.11.2` (game
build 4.10.3); a ship data update brings newer ones on the same click. Nothing is estimated: a template without a fixed SCU
band is left out. Like the ships, they are not under the MIT license, see
[`NOTICE.md`](https://github.com/MRiediger/sc-cargoplan-shipdata/blob/main/NOTICE.md), and may be withdrawn on request;
without them the Plan tab says `No hauling data in ship data … – update ship data`, and everything else works as before.

## Wrong grid? How to report it

If a rack in the overlay doesn't match your ship in the game (wrong place, wrong size, stacks the other way, a missing
rack, a crate that fits in the game but not in the plan):

1. Note the ship, the rack number and what differs. A screenshot of the hold in the hangar and one of the overlay help.
2. Open a [ship correction](https://github.com/MRiediger/sc-cargoplan/issues/new?template=ship-correction.yml) (needs a
   GitHub account) and fill in the form: the ship as the list names it, the rack, what is wrong (place, size, stacking
   direction or door limit), the screenshots and the Star Citizen version. An issue in
   [sc-cargoplan-shipdata](https://github.com/MRiediger/sc-cargoplan-shipdata/issues) works too.
3. We check it and pass a game-data error on to Motherlode; the next data release brings the fix to everyone.

The ship files are rebuilt each month from the game files, so a hand-edited file would be overwritten: they take no pull
requests, an issue is the way. A ship that isn't in the list yet: open a
[ship request](https://github.com/MRiediger/sc-cargoplan/issues/new?template=ship.yml), and we pass it on to Motherlode.
