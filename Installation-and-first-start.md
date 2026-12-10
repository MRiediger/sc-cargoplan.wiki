SC-CargoPlan needs nothing installed: .NET comes with it. Windows 10/11 x64 (tested on Windows 11). It needs no
network either: the ship data are in the ZIP, and going online for updates and holograms is optional (see
[Updates › What it sends](Updates#what-it-sends)).

## Install

1. Download `SC-CargoPlan-v<version>-win-x64.zip` from the
   [latest release](https://github.com/MRiediger/sc-cargoplan/releases/latest). Also on
   [Nexus Mods](https://www.nexusmods.com/starcitizen/mods/52) – the same ZIP; updates still come from GitHub.
2. Right-click the ZIP → **Extract All** into a **new** folder; Windows suggests one named like the ZIP. Pick a folder
   you can write to, such as one in `Documents`, not `Program Files` (see [Updates](Updates#a-folder-below-program-files)).
   The ZIP has no folder of its own, so never extract it over an older version.
3. Start `SC-CargoPlan.exe` in that folder.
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

### What's in the folder

| Entry | What |
|---|---|
| `SC-CargoPlan.exe` | Starts CargoPlan. Start switches go here too, e.g. `SC-CargoPlan.exe --keep-scans`. |
| `Update.exe` | Swaps CargoPlan for a new version. |
| `current\` | The app itself, the ship data it came with (`ship-data\`) and the command-line tool `CargoPlan.Cli.exe`. An update replaces all of it. |
| `packages\` | Appears after the first update: the downloaded version. |

### Update

CargoPlan updates itself: once per start it checks GitHub and offers a new version at the bottom of the overlay, and
below it newer ship data, when there are any (see [Overlay basics › Update lines](Overlay-basics#update-lines-at-the-bottom)
and [Updates](Updates)). Your settings and your plan stay: they don't live in the program folder (see
[Where your data lives](#where-your-data-lives)).

**Going back to v0.5.x** after v0.6.0 saved your settings: v0.5.x starts with default settings and says so. To keep
yours, close the overlay first, open `%LocalAppData%\SC-CargoPlan\settings.json` and delete the `"shipData": { … }`
block and the comma at the end of the line before it. v0.5.x downloads its holograms again.

**Going back to v0.6.0** after v0.7.0: v0.6.0 can't read the plan file of v0.7.0, see
[Coming from v0.6.0](#coming-from-v060).

**Going back to v0.7.0** after v0.8.0: v0.7.0 doesn't know the Plan tab's settings, see
[Coming from v0.7.0](#coming-from-v070).

**Going back to v0.8.0** after v0.9.0: v0.8.0 doesn't know the VR settings and **Show the Plan tab**, see
[Coming from v0.8.0](#coming-from-v080).

**Going back to v0.9.0** after v0.9.1: v0.9.0 doesn't know the hotkey **Edit in VR on / off**, see
[Coming from v0.9.0](#coming-from-v090).

**Going back to v0.9.1** after v0.9.2: end a running plan first; v0.9.1 doesn't know the plan colours and the plan
block's start either, see [Coming from v0.9.1](#coming-from-v091).

**Going back to v0.9.2** after v0.10.0: end a running shuttle plan first; v0.9.2 doesn't know the loop list's type, the
time per surface landing and the map's values either, see [Coming from v0.9.2](#coming-from-v092).

**Going back to v0.10.0** after v0.10.1: nothing to do, see [Coming from v0.10.0](#coming-from-v0100).

### Uninstall

Close the overlay and delete the CargoPlan folder. To remove your settings and plan too, delete
`%LocalAppData%\SC-CargoPlan`. The update tool's log is `%LocalAppData%\velopack\velopack_CargoPlan.log`; if
CargoPlan lay below `Program Files`, delete `%LocalAppData%\CargoPlan` too.

## First start

What you see depends on whether you already have a plan.

![Empty overlay with the Open editor button](media/install-empty-overlay.png)
<!-- SHOT: D2 -->

### No cargo

The overlay shows your ship with empty racks, the line **No cargo. Open the editor to enter missions.** and an
**Open editor** button. Next steps:

1. Pick your ship: click the ship name at the left end of the header; the list shows each ship's capacity (see
   [Ships and cargo grids](Ships-and-cargo-grids)).
2. Open a contract in the mobiGlas and press **F3** (see [Scanning contracts](Scanning-contracts)), or click
   **Open editor** and type your contracts (see [Plan and editor](Plan-and-editor)).

### Coming from v0.10.0

Click **Update** in the bottom line (see [Updates](Updates)); your plan, ticks, settings and scans stay.

- **Fixed:** planetary contracts. Where the game data leave one side open, that side is the planet's hub, as the
  contract cards say; so these contracts show in the matrix (`⌂` in a cell's tool tip), in Loops and in the recipe
  without a scan (see [Plan tab › Planetary](Plan-tab#planetary)).
- **Fixed:** scans at the surface count. CargoPlan reads a place that the card breaks across two lines whole, and it
  knows places as the game spells them (`Teasa Spaceport in Lorville`, `… on Clio`). Scans you made with v0.10.0 count
  too; a place read only by its first words goes once a scan of that contract names a place that starts with them.
- **Fixed:** in Loops, a click on a direct, shuttle, LEO, surface or Pyro row shows that row's own contracts, not the
  hub's recipe (see [Plan tab › Loops](Plan-tab#loops)).
- **Going back to v0.10.0:** nothing to do; `routes.json`, plan and settings read in both versions. v0.10.0 matches
  fewer of your planetary scans.

### Coming from v0.9.2

Click **Update** in the bottom line (see [Updates](Updates)); your plan, ticks and settings stay.

- **New:** shuttles in the loop list, from a hub to one station and back with every contract that fits each way, and a
  **Type** button that shows one kind of loop (see [Plan tab › Loops](Plan-tab#loops)).
- **New:** planetary and local contracts in the planner. Local loops come from your scans: scan offers at a surface
  location first; planetary ones start at the planet's hub without a scan since v0.10.1 (see
  [Plan tab › Planetary](Plan-tab#planetary)). A loop that lands on a surface now counts the time
  per surface landing (7 min by default) instead of a station's; set it in the settings, section **Plan tab**.
- **New:** the map's lines stay faint until you point at them, how faint is yours to set in the new settings section
  **Map**; zoomed out, each planet's board is one dot, and outside *Stellar* its outposts come apart from 8× (see
  [Plan tab › Map](Plan-tab#map)).
- **Going back to v0.9.2:** click **End plan** first if a shuttle plan runs; otherwise v0.9.2 can't read
  `routes.json` and shows no plan, no `●` in the matrix and no measured loop times. v0.9.2 drops finished shuttle
  rounds. A **Type** other than `Type: all`, a time per surface landing other than 7 min or map values of your own make
  v0.9.2 start with default settings. Details: [Troubleshooting › Known issues](Troubleshooting#known-issues). Plan and
  mission files read in both versions.

### Coming from v0.9.1

Click **Update** in the bottom line (see [Updates](Updates)); your plan, ticks and settings stay.

- **New:** while a plan runs, F3 on an offer marks its line **seen** and leaves the cargo as it is; F3 on the accepted
  contract fills the line (see [Plan tab › At the terminal](Plan-tab#at-the-terminal)). The colours of the three
  states and how the block **Plan** starts are in the settings, section **Plan tab** (see [Preferences](Preferences)).
- **New:** the loop list sorts by aUEC per crate too, and each row starts with its type: `ring`, `direct` or `system`
  (see [Plan tab › Loops](Plan-tab#loops)).
- **New:** an amber line when Star Citizen runs as administrator and CargoPlan doesn't (see
  [Troubleshooting › A hotkey does nothing](Troubleshooting#a-hotkey-does-nothing)).
- **Going back to v0.9.1:** click **End plan** first if you scanned an offer of the running plan; otherwise v0.9.1
  can't read `routes.json` and shows no plan, no `●` in the matrix and no measured loop times. Your own plan colours
  or a **Plan block** other than **Auto** make v0.9.1 start with default settings. Details:
  [Troubleshooting › Known issues](Troubleshooting#known-issues). Plan and mission files read in both versions.

### Coming from v0.9.0

Click **Update** in the bottom line (see [Updates](Updates)); your plan, ticks and settings stay.

- **New:** [VR edit](VR-mode#edit-in-the-mobiglas-vr-edit): in VR a key of yours, best your mobiGlas key F1, unlocks
  the overlay in the mobiGlas. Settings section **VR**, **Edit in VR on / off**; not set until you set it.
- **New:** the settings window and the mission editor open where you left them (see
  [Preferences › Tool windows](Preferences#tool-windows)).
- **Going back to v0.9.0:** if you set **Edit in VR on / off**, v0.9.0 starts with default settings and says so. Clear
  the key before you go back, or see [Troubleshooting › Known issues](Troubleshooting#known-issues). Where the tool
  windows stood is no problem for v0.9.0. Plan, mission files and `routes.json` read in both versions.

### Coming from v0.8.0

Click **Update** in the bottom line (see [Updates](Updates)); your plan, ticks and settings stay. This update is larger
than usual once (about 8 MB instead of about 1 MB): the VR mode brings a Windows component along.

- **New:** the [VR mode](VR-mode) (Windows 11, SteamVR), off until you turn it on; settings section **VR**.
- **New:** **Show the Plan tab** in the settings, section **Plan tab**: off hides the tab strip.
- **Hotkeys:** numpad keys work without Ctrl, Alt or Win.
- **Settings file:** a section CargoPlan doesn't know is kept as it is instead of costing the whole file.
- **Going back to v0.8.0:** if you set up VR, set a VR hotkey or hid the Plan tab, v0.8.0 starts with default settings
  and says so. To keep yours, see [Troubleshooting › Known issues](Troubleshooting#known-issues). Plan, mission files and
  `routes.json` read in both versions.

### Coming from v0.7.0

Click **Update** in the bottom line (see [Updates](Updates)); your plan, ticks and settings stay.

- **New:** the tab strip **Cargo | Plan** under the header and the [Plan tab](Plan-tab). The overlay starts in
  **Cargo**, as before.
- **New file:** `routes.json` next to `plan.json`, written from the first scan on (see
  [Where your data lives](#where-your-data-lives)). `plan.json` keeps schema 11, mission files schema 5.
- **Words:** **Discard plan** is **Discard cargo** now, the empty overlay says **No cargo. …**, and
  `Already in cargo (#2)` replaces `Already in plan`. The hotkey keeps its key in `settings.json`, `discardPlan`.
- **Going back to v0.7.0:** once v0.8.0 has saved your settings (any change, the tab you pick included), v0.7.0 starts
  with default settings and says so: `Settings not loaded, using defaults (The JSON property 'routes' could not be
  mapped …)`. To keep yours, close the overlay first, open `%LocalAppData%\SC-CargoPlan\settings.json` and delete the
  `"routes": { … }` block and the comma at the end of the line before it. Your plan reads in both versions; v0.7.0
  leaves `routes.json` alone.

### Coming from v0.6.0

Click **Update** in the bottom line (see [Updates](Updates)); your plan, ticks and settings stay.

- **Plan file:** v0.7.0 reads `plan.json` and saves it as schema 11 right after loading, with two new layout fields,
  `sides` and `sideOverflow`. A plan from v0.6.0 gets **None** and **Cross over**, so it lies as before until you pick
  a side (see [Plan and editor › Sides](Plan-and-editor#sides)).
- **Mission files** you export are schema 5 now; schema 3 and 4 files still import.
- **Legend:** missions stand in the order you scanned them, the latest at the bottom.
- **Going back to v0.6.0:** v0.6.0 can't read a schema 11 `plan.json`. It starts without a plan and says
  `Plan not loaded (…). The next save keeps the file aside, it is never overwritten.`; the first change keeps the file
  as `plan.json.unreadable-<date>-<time>` next to it. Back on v0.7.0, close the overlay and rename that file to
  `plan.json`. Simpler: copy `%LocalAppData%\SC-CargoPlan\plan.json` before you go back, or start the old version with
  a data folder of its own (`SC-CargoPlan.exe --data-dir <full path>`). v0.6.0 refuses mission files of schema 5.
  Settings stay readable both ways.

### Coming from v0.4.0 or older

v0.4.0 and older can't update themselves, so get the new version by hand once:

1. Download the ZIP as in [Install](#install).
2. Extract it into a **new** folder, not over your old `SC-CargoPlan` folder: the ZIP has no folder of its own any more,
   and the old files would stay next to the new ones.
3. Start `SC-CargoPlan.exe` in the new folder.
4. Your settings and your plan are already there: they live in `%LocalAppData%\SC-CargoPlan`. The first change writes
   `settings.json` with a new `updates` part; the file as it was stays as `settings.json.bak`.
5. Delete the old `SC-CargoPlan` folder. A taskbar icon or shortcut you pinned still points to it: unpin it and pin the
   new one. The taskbar groups CargoPlan anew.

From then on CargoPlan updates itself ([Updates](Updates)). **Going back to v0.4.0:** it starts with default settings
and says so. To keep yours, close the overlay first, open `settings.json` and delete the `"updates": { … }` and
`"shipData": { … }` blocks and the comma at the end of the line before each.

Coming from v0.3.x, read the next section too.

### Coming from v0.3.x

Your plan and settings stay. A hotkey you had set for **Sync from ContractTracker** is removed; an amber line says which
one, once. `settings.json` is then written in the new format, the old one stays as `settings.json.bak`: to go back to
v0.3.x, rename it to `settings.json`. ContractTracker isn't needed any more; if it still runs, it reacts to F3 too.

Contracts from ContractTracker in your plan become scan missions `#1`, `#2` …; their crates and ticks stay, and an amber
line says so once. **Before you go back to v0.3.x, copy `plan.json`:** v0.3.x can't read the new plan format and
overwrites the file on its first change.

## Place the overlay

Drag the overlay by its header (next to the ship name), by the border, or by the amber and red lines below the legend.
Resize it with the grip in the lower right corner. Position and size are saved right away, so they survive a restart and even a crash. If you unplug a
monitor, the overlay moves back onto the screens you have.

It may lie over the contract: a scan hides it for the moment of the picture.

## Where your data lives

Everything is in `%LocalAppData%\SC-CargoPlan\` and is saved as soon as something changes.

| File | What | Deleting it (overlay closed) |
|---|---|---|
| `settings.json` | Overlay position and size, your ship and the recent ships, the look, legend layout, ship view backdrop and zoom limit, each ship's view, hotkeys, tool window theme and where the tool windows stood, hologram download switch, update check and a skipped version, ship data check and a skipped data release, the Plan tab's settings and the tab you picked, the VR settings | Everything back to the defaults, F3 as the only hotkey. Your plan stays. |
| `settings.json.bak` | `settings.json` as it was before the first change of this run | Nothing happens; it is written again at the next change. |
| `plan.json` | Your current plan: missions, which crate lies where, loaded and delivered marks | The overlay starts without a plan. Your settings stay. |
| `routes.json` | What the [Plan tab](Plan-tab) learned from your scans, the plan you started there, your finished rounds (since v0.8.0) | The Plan tab starts from the game data alone; no measured times. Your cargo stays. |
| `ships\ships-2026.12\` | Ship data from a ship data update (older ones are deleted at the start) | The overlay runs on the ship data of its ZIP and offers the newer ones again. |
| `holo\ships-2026.11.1\` | Ship holograms you downloaded, in a folder named after the ship data in use; another one is deleted | Downloaded again when you pick the ship, if downloads are on. |

If a file can't be read, the overlay starts without it and says so in an amber line at the bottom. A single setting
out of range is corrected on its own and named in that line; the rest of `settings.json` applies. A broken file is not
overwritten until you change something, and then the old one is kept as `settings.json.bak`.

Undo history is not saved: after a restart there is nothing to undo.
