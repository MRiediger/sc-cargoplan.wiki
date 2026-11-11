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
| `Already in plan (#2)` | Nothing new. |
| `Scan #3 not applied: …` | It doesn't fit with loaded cargo kept; the reason follows. |
| `Contract text still loading – scan again` | The contract was still being drawn. |
| `No contract in frame` | No hauling contract open (or a salvage or bounty contract). |
| `Star Citizen window not found` | The game isn't running, or runs under another window name. |
| `Scan running` | A second press during a scan; nothing is queued. |

Marks such as `4 SCU?` or `⚠ 1 of 3 destinations` say what the scan couldn't read for sure (see
[Legend and delivery states](Legend-and-delivery-states#marks-from-a-scan)). A destination it missed: **Add to mission** in
the [editor](Plan-and-editor#rows-of-a-scanned-contract).

## The key

**F3** by default; the editor's **Scan** button does the same. Change or clear it in the settings, section **Hotkeys**
([Overlay basics](Overlay-basics#hotkeys)). The key reaches the game too: if F3 does something in your Star Citizen key
bindings, pick another one. ContractTracker also reacts to F3; while it runs, an amber line says so.

## Report a wrong scan

A [bug report](https://github.com/MRiediger/sc-cargoplan/issues/new?template=bug.yml) needs a screenshot of the whole
game window with the contract open, and the block of that scan from `%LocalAppData%\SC-CargoPlan\scans.log` (it starts
with `===`, the time and the result). Both show the contract's text; read them before you post them.
