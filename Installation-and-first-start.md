SC-CargoPlan needs nothing installed: .NET comes with it. Windows 10/11 x64 (tested on Windows 11).

## Install

1. Download `SC-CargoPlan-v<version>-win-x64.zip` from the
   [latest release](https://github.com/MRiediger/sc-cargoplan/releases/latest).
2. Right-click the ZIP → **Extract All**. You get a folder `SC-CargoPlan`.
3. Start `SC-CargoPlan\CargoPlan.App.exe`.
4. The first time, Windows says **Windows protected your PC**, because SC-CargoPlan isn't signed with a paid
   certificate. Click **More info → Run anyway**. Windows asks once per download.

![Windows SmartScreen dialog with More info and Run anyway](media/install-smartscreen.png)
<!-- SHOT: D1 -->

5. Run Star Citizen in **Borderless** window mode. In exclusive fullscreen the game covers every other window, the
   overlay included.

### Check the download (optional)

Each release has a `.sha256` file next to the ZIP. Put both in one folder, open PowerShell there and run:

```powershell
$zip = Get-Item .\SC-CargoPlan-*.zip; (Get-FileHash $zip).Hash -eq (Get-Content "$zip.sha256").Split(' ')[0]
```

`True` means the ZIP is exactly the one the release built.

### Update

There is no auto-update. Check the [releases](https://github.com/MRiediger/sc-cargoplan/releases), extract the new ZIP
and start the new `CargoPlan.App.exe`. Your settings and your plan stay: they don't live in the program folder (see
[Where your data lives](#where-your-data-lives)).

### Uninstall

Close the overlay and delete the `SC-CargoPlan` folder. To remove your settings and plan too, delete
`%LocalAppData%\SC-CargoPlan`.

## First start

What you see depends on whether you already have a plan and whether
[ContractTracker](ContractTracker-integration) is installed.

![Empty overlay with the Open editor button](media/install-empty-overlay.png)
<!-- SHOT: D2 -->

### No plan, no ContractTracker

The overlay shows your ship with empty racks, the line **No plan. Open the editor to enter missions.** and an
**Open editor** button. Next steps:

1. Pick your ship: click the ship name at the left end of the header; the list shows each ship's capacity (see
   [Ships and cargo grids](Ships-and-cargo-grids)).
2. Click **Open editor** and type your contracts (see [Plan and editor](Plan-and-editor)).

The settings window's **ContractTracker** section says **ContractTracker not found – set path or install**. That is
fine if you don't use it.

### No plan, ContractTracker found

The overlay finds ContractTracker's database by itself and takes in **every contract that is in it** once, a moment after
the start. If ContractTracker still holds old contracts you have finished, delete them there first (× or F5).

### A plan, but the ContractTracker database is gone

Your plan stays as it is; nothing is taken out. Nothing new comes in either. **Sync from ContractTracker** then says
**ContractTracker not found at … – set the path in the settings.** Point the settings to the database again (see
[ContractTracker integration](ContractTracker-integration#where-the-overlay-looks)).

## Place the overlay

Drag the overlay by its header (next to the ship name), by the border, or by the amber and red lines below the legend.
Resize it with the grip in the lower right corner. Position and size are saved right away, so they survive a restart and even a crash. If you unplug a
monitor, the overlay moves back onto the screens you have.

Keep it outside ContractTracker's capture region, or ContractTracker reads the legend along with the contract.

## Where your data lives

Everything is in `%LocalAppData%\SC-CargoPlan\` and is saved as soon as something changes.

| File | What | Deleting it (overlay closed) |
|---|---|---|
| `settings.json` | Overlay position and size, your ship and the recent ships, the look, legend layout, ship view backdrop and zoom limit, each ship's view, hotkeys, tool window theme, ContractTracker path and auto-sync, hologram download switch | Everything back to the defaults, no hotkeys, ContractTracker detected automatically. Your plan stays. |
| `settings.json.bak` | `settings.json` as it was before the first change of this run | Nothing happens; it is written again at the next change. |
| `plan.json` | Your current plan: missions, which crate lies where, loaded and delivered marks | The overlay starts without a plan. Your settings stay. |
| `holo\holo-v2\` | Ship holograms you downloaded | Downloaded again when you pick the ship, if downloads are on. |

If a file can't be read, the overlay starts without it and says so in an amber line at the bottom. A single setting
out of range is corrected on its own and named in that line; the rest of `settings.json` applies. A broken file is not
overwritten until you change something, and then the old one is kept as `settings.json.bak`.

Undo history is not saved: after a restart there is nothing to undo.
