SC-CargoPlan reads contracts itself: open a contract in the mobiGlas and press **F3**. A moment later it is a mission of
its own in the legend, under a header such as `From Everus Harbor · #3`. Nothing that is already on board moves.

The scan copies only the contract area of the Star Citizen window and reads it with its own OCR on your PC. Nothing is
sent anywhere, and nothing is injected into the game. Our windows over the contract blink away for the moment of the
picture; that blink is the sign a scan runs.

## Offer and accepted contract

The game rolls the amounts again when you accept a contract: destinations, commodities and reward stay, the SCU change.

1. Scan the offer (**OFFERS** tab) to see whether it fits: `Scanned #3 · From Everus Harbor · 13 SCU Stims to High
   Course · rescan after accepting`.
2. Accept it, open it under **ACCEPTED** and press F3 again: `Updated #3 · quantities changed` (or `· confirmed`). The
   mission keeps its number and its place.

An offer you don't take: **Undo** (↶) takes the scan back.

## What the amber line says

| Line | What |
|---|---|
| `Scanned #3 · …` | A new mission. Several destinations show as one sum (`20 SCU to 3 destinations`). |
| `Updated #3 · quantities changed` | The same contract again, with other amounts; only this mission is planned anew. |
| `Already in cargo (#2)` | Nothing new. |
| `Scan #3 not applied: …` | It doesn't fit with loaded cargo kept; the reason follows. |
| `Contract text still loading – scan again` | The contract was still being drawn. |
| `No contract in frame` | No hauling contract open (or a salvage or bounty contract). |
| `Star Citizen window not found` | The game isn't running, or runs under another window name. |
| `Scan running` | A second press during a scan; nothing is queued. |

Marks such as `4 SCU?` or `⚠ 1 of 3 destinations` say what the scan couldn't read for sure (see
[Legend and delivery states](Legend-and-delivery-states#marks-from-a-scan)). A destination it missed: **Add to mission** in
the [editor](Plan-and-editor#rows-of-a-scanned-contract).

## With the Plan tab

Every scan CargoPlan can read also teaches the [Plan tab](Plan-tab) where a contract really goes and what it pays.

- **Plan selected, an offer:** it stays out of your cargo.
  `Observed (Plan tab): Covalex Junior Small · 50,250 aUEC – cargo unchanged`. When the planner can't use it, the line
  says why, and the cargo stays as it is:
  - `Not observed (Plan tab): title unreadable – cargo unchanged` (or `reward unreadable`, `title and reward
    unreadable`): the scan couldn't read it; scan again.
  - `Not observed (Plan tab): no hauling template form – cargo unchanged`: the contract was read, but it is another
    contractor's (e.g. Ling Family Hauling) without a hauling title of Covalex or Red Wind, so no template matches it.

  **Cargo** selected: as above.
- **An accepted contract** goes into the cargo in both tabs.
- **While a plan runs**, the notice adds where the contract stands in it: ` · plan: bulk ✓ 1/10` (it filled a line of
  the plan), ` · not in plan (extra)`, or for an offer the plan still needs ` · plan: bulk`.
- **Before you accept**, with Plan selected: ` · fits as bulk` or ` · too big for MISC Hull B (…)` in the `Observed`
  line says whether the offer fits with what the hub's recipe takes.

## The key

**F3** by default; the editor's **Scan** button does the same. Change or clear it in the settings, section **Hotkeys**
([Overlay basics](Overlay-basics#hotkeys)). The key reaches the game too: if F3 does something in your Star Citizen key
bindings, pick another one. ContractTracker also reacts to F3; while it runs, an amber line says so.

**F3 does nothing over the game, but works while CargoPlan is in front?** Star Citizen runs as administrator and
CargoPlan doesn't; an amber line says so. Start both without administrator rights, the RSI Launcher too (or run
CargoPlan as administrator too; [Troubleshooting](Troubleshooting#a-hotkey-does-nothing)).

**Clear the key** and CargoPlan doesn't load its contract reader at start: about 90 MB less
memory right after the start, and none of the growth that comes with scans. The editor's **Scan** button still works;
its first press loads the reader, which takes a moment (`OCR is still warming up`).

## Report a wrong scan

A [bug report](https://github.com/MRiediger/sc-cargoplan/issues/new?template=bug.yml) needs a screenshot of the whole
game window with the contract open, and the block of that scan from `%LocalAppData%\SC-CargoPlan\scans.log` (it starts
with `===`, the time and the result). Both show the contract's text; read them before you post them.

**A screen size other than 3440×1440 or 1920×1080** (32:9, 16:10, 4K) is not checked yet. If a scan finds no contract
or reads it wrong there, let CargoPlan keep what it saw: open a terminal in the CargoPlan folder and start
`.\SC-CargoPlan.exe --keep-scans` (or add `--keep-scans` to a shortcut's target). Each scan then leaves the picture it
read in `%LocalAppData%\SC-CargoPlan\scans`: the last 20, named by time and result, for example
`20261112-155012-offer-added-3.png`; the same name ends that scan's line in `scans.log`. Attach the picture to the bug
report. Without `--keep-scans` no picture is kept.

You can also try a screenshot yourself: `.\current\CargoPlan.Cli.exe scan <screenshot.png>` in the same folder prints the text it
reads and the contract it makes of it, or `No contract in frame`. The screenshot has to show the whole game window.
