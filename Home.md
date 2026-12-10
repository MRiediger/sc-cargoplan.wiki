SC-CargoPlan is a load-plan overlay for Star Citizen hauling. Before you load, it decides which destination goes into
which rack of your ship, and it shows that plan in a translucent window next to the game. At each stop you tick off
what the cargo elevator took.

**Applies to v0.10.1.** Fixed: [planetary](Plan-tab#planetary) contracts show from the planet's hub without a scan,
and scans at the surface count; a click on any [loop](Plan-tab#loops) row but a ring shows its own contracts.
New in v0.10.0: [shuttles](Plan-tab#loops) from a hub to one station and back, with a **Type** button for the loop
list; [planetary](Plan-tab#planetary) and [local](Plan-tab#local) contracts, with a time per surface landing; and a
[map](Plan-tab#map) whose lines stay faint until you point at them, that folds each planet's board into one dot when
zoomed out and shows outposts one by one.

![F3 on a contract in the mobiGlas: its crates appear in the racks of the MISC Hull A](https://raw.githubusercontent.com/MRiediger/sc-cargoplan/main/docs/images/hero.gif)
<!-- SHOT: E1 -->

## Why

Covalex contracts often send crates from one pickup to several destinations. At each stop the cargo elevator takes only
the crates for that station, and it refuses the whole delivery as soon as one crate for another stop lies on the
platform. The game doesn't tell you which crate goes where. SC-CargoPlan does: one color per destination, one rack per
destination where the ship allows it, and a legend that names every crate.

## Start here

1. [Installation and first start](Installation-and-first-start): download, unzip, run.
2. [Quick start at the cargo elevator](Quick-start-at-the-cargo-elevator): one hauling run from contract to delivery.
3. Something wrong? [Troubleshooting](Troubleshooting) and the [FAQ](FAQ).

## All pages

- [Overlay basics](Overlay-basics): header, padlock, undo, hotkeys
- [Plan and editor](Plan-and-editor): entering missions, crate mix, Re-plan, Discard cargo
- [Ship view](Ship-view): turning the ship, moving and turning crates, split and merge
- [Legend and delivery states](Legend-and-delivery-states): planned, loaded, delivered
- [Preferences](Preferences): the look, presets, hotkeys
- [Ships and cargo grids](Ships-and-cargo-grids): picking your ship, where the grids come from
- [Scanning contracts](Scanning-contracts): F3 on an open contract, no typing
- [Plan tab](Plan-tab): which contracts pay, what fits your ship, loops by aUEC per hour, the map, a plan with its stops
- [VR mode](VR-mode): the overlay in your SteamVR headset, placing it, hotkeys, VRto3D
- [Updates](Updates): how CargoPlan updates itself, the switch, what to do when it fails
