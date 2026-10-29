[ContractTracker](https://www.nexusmods.com/starcitizen/mods/34) by Yuiki captures contracts at the terminal (F3). If
you use it, SC-CargoPlan takes every capture into the plan by itself, a moment after you press F3: no editor, no click.
ContractTracker is optional; without it you type contracts in the [editor](Plan-and-editor).

SC-CargoPlan only **reads** ContractTracker's database. It never writes it, never sends it anywhere, and never touches
the game.

## Where the overlay looks

By default ContractTracker keeps its database at `%AppData%\SCContractTracker\contracts.db`, and the overlay finds it
there by itself. The settings window's section **ContractTracker** shows what it found:

- **Found at ContractTracker's own place.** or **Found.** (a path you picked)
- **ContractTracker not found – set path or install**, with the link **Get ContractTracker on Nexus Mods**

![The ContractTracker section with the database found](media/ct-settings-found.png)
<!-- SHOT: D3 -->

If yours keeps the database elsewhere:

1. Open the settings (gear), section **ContractTracker**.
2. Click **Browse…** and pick `contracts.db`.

A new path works at once, without a restart. **Detect automatically** goes back to ContractTracker's own place.

![The ContractTracker section when nothing is found](media/ct-not-found.png)
<!-- SHOT: D4 -->

## What happens on a capture

- **Each capture is a mission of its own**, under a header with ContractTracker's id (`From Lorville · #47`).
- **Nothing that is loaded moves.** A new contract goes into free cells; crates and ticks you have stay where they are.
  Delivered crates are off the ship, so their cells are free for new ones.
- **No room?** The contract waits with a line of its own (`⚠ doesn't fit … – tick to drop`) and is placed as soon as
  there is room, at the next capture or with **Sync from ContractTracker** (see
  [Legend and delivery states](Legend-and-delivery-states#missions-without-room)).
- **Marks** such as `4 SCU?`, `⚠ 1 of 3 destinations` or `⚠ duplicate?` say what the capture couldn't read for sure (see
  [Legend and delivery states](Legend-and-delivery-states#marks-from-contracttracker)).
- **Missed a destination?** Add it with **Add to mission** in the editor (see
  [Plan and editor](Plan-and-editor#rows-from-contracttracker)).

### Captured again (F4)

A recapture is a new mission. Before your first tick it is marked `⚠ duplicate?`; after a tick it isn't, and you see the
destination twice. Delete the wrong one in the editor (**Delete mission**).

### Handed in or deleted in ContractTracker

ContractTracker can lose a contract for reasons that have nothing to do with the game: a capture it misread, a
restart, a row deleted there. So by default **a contract that disappears from ContractTracker stays in the plan as it
is**: crates, positions, loaded and delivered marks. Its header in the legend and its rows in the editor say **gone**
(`From Lorville · #47 · gone`, `#47 · gone`), and the amber line says it once:
`Contract #47 gone from ContractTracker – kept in plan`. Delete it in the editor (**Delete mission**) or start over
with **Discard plan** when you are done with it. A gone contract that was waiting for room keeps waiting.

If it shows up in ContractTracker again with the same id, the mark goes: `Contract #47 back in ContractTracker`.

To have finished contracts leave by themselves, pick **Remove from plan** under **When a contract disappears from
ContractTracker** in the settings' section **ContractTracker**. Then, when a contract disappears:

- its planned and delivered cargo leaves the plan, and a contract that was waiting leaves;
- **loaded cargo never leaves by itself**: the contract stays, marked gone, until that cargo is delivered too; then it
  leaves at the next sync;
- the amber line counts it: `Contract #47 gone from ContractTracker – removed 2 planned, 1 delivered, kept 1 loaded`.
  Rows you added by hand go with it (`…, with 1 row added by hand`). Cargo that lay on its crates settles down.

Either way, **if every contract disappears in one read**, nothing leaves: `All contracts gone from ContractTracker at
once – kept in plan`. That is usually ContractTracker starting over, not you handing everything in.

### A new ContractTracker database

If ContractTracker starts over with a new file (reinstalled, another path), the overlay notices and takes in everything
in it once: `ContractTracker database looks new – all contracts imported.` Contracts from the old file stay, marked
gone, and never match the new file's contracts, even with the same number. Undo starts over:
`Undo history cleared by new ContractTracker database`.

### The first time

The first time, everything that is in ContractTracker comes in. Delete old contracts there first (× or F5) if you don't
want them. **Discard plan** in the editor starts over the same way.

## Auto-sync off

In the section **ContractTracker**, untick **Auto-sync**. Captures then don't come into the plan by themselves; an amber
line counts them: `2 new contracts in ContractTracker – take them in with Sync from ContractTracker (editor or hotkey).`

![The amber line with Auto-sync off](media/ct-autosync-off.png)
<!-- SHOT: D11 -->

To take them in:

- **Sync from ContractTracker** in the editor, or
- the hotkey **Sync from ContractTracker** (not set by default, see [Overlay basics](Overlay-basics#hotkeys)). It works
  without opening the editor.

Either way, the sync also places waiting missions that fit now.

## Tips

- **Keep the overlay outside ContractTracker's capture region** (the area you set with F6), or ContractTracker reads the
  legend along with the contract.
- **Pickups** come along as the place's name. When ContractTracker's pickup runs on into the next line of the contract
  (`Everus Harbor. - Freight elevator at …`), only the name stays. Correct misread names in the editor's **Pickup**
  column if you want the legend tidy.
- **A pickup can be a destination too.** Waste contracts run the other way: the legend then shows
  `To Everus Harbor · 8 SCU` next to `From Everus Harbor`; both are right.
- While ContractTracker writes, the database can be busy for a moment. The overlay then reads it at the next change,
  without a message.

## Report a problem with a capture

If a contract came in wrong, the bug report needs what SC-CargoPlan read from ContractTracker:

1. Close ContractTracker.
2. Open PowerShell in the `SC-CargoPlan` folder (the one with `CargoPlan.App.exe`).
3. Copy the database there and run the command-line tool on the **copy**:

   ```powershell
   Copy-Item "$env:APPDATA\SCContractTracker\contracts.db" .\contracts-copy.db
   .\CargoPlan.Cli.exe contracts .\contracts-copy.db --raw
   ```

4. Paste the output into the [bug report](https://github.com/MRiediger/sc-cargoplan/issues/new?template=bug.yml). It
   contains the contracts' text as ContractTracker read it.

`--since <id>` shows only contracts above that id, e.g. `--since 40`.
