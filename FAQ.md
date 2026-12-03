## Does it touch the game? Is it safe with Easy Anti-Cheat?

Here is what SC-CargoPlan does technically:

- It is a normal window that stays on top of the game. It doesn't inject anything into Star Citizen, doesn't read or
  write the game's memory or files, and installs no hooks.
- For its hotkeys it asks Windows whether those keys are down, only while Star Citizen or a CargoPlan window is in
  front; no hook. To record one, it reads the keys you press in its own settings window.
- To know whether the game has the mouse, it asks Windows which program is in front and whether the cursor shows.
- When you press the scan key (F3) it copies the contract area of the Star Citizen window from the screen, like a
  screenshot, and reads the text with its own OCR. The picture stays on your PC (see [Scanning contracts](Scanning-contracts)).
- It reads no other program's data.
- The [VR mode](VR-mode), if you turn it on, talks only to SteamVR on your PC, through Valve's OpenVR library: it hands
  SteamVR a picture of the overlay window. Nothing goes into the game.
- It goes online for three things, all downloads from GitHub and each with its own switch: once per start the check
  for a new version, once per start the check for new ship data, and the optional download of ship holograms. GitHub
  sees your IP address and the User-Agent, as with any download; nothing else is sent (see
  [Updates › What it sends](Updates#what-it-sends)).

## Does it know which crate belongs where?

No. The game doesn't say, so SC-CargoPlan doesn't recognize crates. It decides before you load which destination goes
into which rack, you load by that plan, and you tick off at each stop. See
[Quick start](Quick-start-at-the-cargo-elevator).

## Does it tell me which stop to fly to first?

No. The route is yours. The colors show what lies on what: a color on top of another has to come off first. See
[Ship view](Ship-view#stacking-and-red-crates).

## Do I have to type my contracts?

No. Open a contract in the mobiGlas and press **F3**; SC-CargoPlan reads it (see [Scanning contracts](Scanning-contracts)).
You can still type them in the editor: destination, commodity, SCU and max crate size (see
[Plan and editor](Plan-and-editor)).

## Do I need ContractTracker?

No, not since v0.4.0. If it still runs, it reacts to F3 too; close it or give the scan another key.

## My ship isn't in the list.

The list holds every ship the game files give a cargo grid for, plus two from Fleetyards. New ships come with the next
monthly ship data release, without a new version (see [Ships and cargo grids](Ships-and-cargo-grids#ship-data-updates)).
A ship without a cargo grid can't be planned yet. Ask for it with
a [ship request](https://github.com/MRiediger/sc-cargoplan/issues/new?template=ship.yml).

## The racks don't match my ship.

Please report it; a wrong place is usually in the game data, and we pass it on. See
[Ships and cargo grids](Ships-and-cargo-grids#wrong-grid-how-to-report-it).

## The elevator put a crate somewhere else.

Right drag it in the overlay to where it really lies. See [Ship view](Ship-view#move-a-single-crate).

## The kiosk handed out two 2s instead of a 4.

Select the crate and click **Split** (scissors), or type the crates in the editor's **Crates** cell. See
[Ship view](Ship-view#split-and-merge-crates).

## Why can't I click the overlay in flight?

On purpose: while the game has the mouse, the overlay lets every click through. See
[Overlay basics](Overlay-basics#lock-and-click-through).

## Why are there no default hotkeys?

Any default could clash with one of your Star Citizen bindings. Set the ones you want in the settings. See
[Overlay basics](Overlay-basics#hotkeys).

## Where are my settings and my plan?

In `%LocalAppData%\SC-CargoPlan\`. See
[Installation and first start](Installation-and-first-start#where-your-data-lives).

## How do I start over after a run?

Press **Discard cargo** in the editor, then scan the next contracts. See
[Plan and editor](Plan-and-editor#discard-cargo).

## Which contracts pay best?

The [Plan tab](Plan-tab) compares the loops from every hub by aUEC per hour, shows what fits your ship at once, and
takes you through the stops of the one you pick. It assumes every contract of the board exists; which ones the terminal
offers right now, only the terminal shows.

## Can I see the overlay in VR?

Yes, on Windows 11 with SteamVR: the [VR mode](VR-mode) mirrors the overlay into your headset, next to your view. You
still work it at the desktop window: in the game's ESC menu, or in the mobiGlas with
[VR edit](VR-mode#edit-in-the-mobiglas-vr-edit), a key that unlocks it there.

## Can I share a route?

Yes: **Export…** in the editor writes a mission file, **Copy as text** copies the plan for Discord. See
[Plan and editor](Plan-and-editor#share-a-route-import-and-export).
