## Locked out? Overlay unreadable?

If you turned the text and the frame invisible, the buttons are still there and still take clicks:

1. Move the mouse along the header from the padlock (top right corner) to the left.
2. The first button is the X (tool tip **Exit**, don't click it). The second one is the gear: wait until the tool tip
   **Settings** shows, and click.
3. In the settings window, **Preset → Default** brings the whole look back at once.

Or close the overlay and delete the `appearance` part from `%LocalAppData%\SC-CargoPlan\settings.json`: the look goes
back to the defaults, your position and hotkeys stay. A hand edit gone wrong? `settings.json.bak` next to it holds the
file as it was before the first change of the last run.

## I can't click the overlay

- **Star Citizen has the mouse.** In flight and first person the overlay lets every click through on purpose. Open
  mobiGlas or a terminal, or bring another program to the front.
- **The padlock is locked** (closed, amber). Click it, or press your `toggleLock` hotkey. The padlock is not saved: after
  a restart the overlay is unlocked, unless you start it with `--locked`.
- **The header buttons are gone.** They hide while the overlay is locked; see
  [Overlay basics](Overlay-basics#lock-and-click-through).

## The game doesn't react to keys

- **You clicked the Plan tab:** while unlocked it takes the keyboard focus, so its scroll bars and the mouse wheel work
  over the game. Click the game, or switch to **Cargo**, which never takes the focus. Locked, the overlay takes nothing.
- Scrolling or focus behaves oddly over the game? Start `SC-CargoPlan.exe --log-input`: `cargoplan.log` then records
  each activation, click and wheel step, which helps a [bug report](#report-a-bug).

## The overlay doesn't show

- **Exclusive fullscreen** covers every other window. Run Star Citizen in **Borderless**.
- **Hidden by the hotkey.** `toggleOverlay` hides the overlay and takes it off the taskbar. Press the hotkey again.
- **Off screen.** If you unplugged a monitor, the overlay moves back onto the screens you have at the next start. Still
  lost? Close it and delete the `overlay` part from `settings.json`: it starts at its default place.

## A hotkey does nothing

- **Another program is in front:** hotkeys work only while Star Citizen or a CargoPlan window is in front, and not while
  you type in one of CargoPlan's text boxes.
- **F3 works while CargoPlan is in front, but not over the game:** Star Citizen runs as administrator and CargoPlan
  doesn't, so Windows hides key presses from CargoPlan while the game is in front; since v0.9.2 an amber line says so.
  Star Citizen gets administrator rights also from the RSI Launcher: a launcher started as administrator, or by a
  shortcut or script that asks for them, starts the game as administrator too. Start the launcher, the game and
  CargoPlan without administrator rights (or run CargoPlan as administrator too).
- **Nothing happens while you record it:** Windows uses that combination itself (`Win+L` locks the PC). Choose another
  one.
- **A `…+Space` hotkey stopped working after v0.3.1:** Space is reserved now. An amber line next to the legend says the
  hotkey was ignored; set it again in the settings.
- **The game reacts too:** the key also reaches Star Citizen, so a binding of the game fires as well. Choose a
  combination none of your bindings use; check the game's keybinding settings.
- A hotkey in `settings.json` that is invalid shows as an amber line next to the legend; the other hotkeys still work.

## Plan or a contract doesn't fit

- `⚠ doesn't fit (no room for 16 SCU crates)` while there is room: the free cells aren't in one piece. Try
  [Re-plan](Plan-and-editor#re-plan).
- `⚠ doesn't fit (no rack accepts 4 SCU crates, door limit 2 SCU)`: crates typed by hand are larger than any door. Clear
  the **Crates** cell in the editor.
- `⚠ doesn't fit (ship takes 32 SCU crates only)`: the ship's racks take only larger crates than the contract allows.
  Take the contract on another ship.

## A rack looks wrong

The racks come from the game files, and a wrong place is most likely in the game data itself; two ships are still
drafts from Fleetyards. See [Ships and cargo grids](Ships-and-cargo-grids#ship-data) and
[report it](Ships-and-cargo-grids#wrong-grid-how-to-report-it).

## Known issues

- **Unsigned:** Windows warns the first time you start a downloaded ZIP (see
  [Installation](Installation-and-first-start#install)).
- **Exclusive fullscreen** hides the overlay; use Borderless.
- **Star Citizen as administrator:** Start Star Citizen and CargoPlan without administrator rights (or run CargoPlan as
  administrator too); otherwise Windows hides key presses from CargoPlan while the game is in front, and an amber line
  says so. If the RSI Launcher runs as administrator, it starts the game as administrator too
  ([A hotkey does nothing](#a-hotkey-does-nothing)). If you run CargoPlan as administrator: an update starts it again
  the way you started it; after the Windows prompt from a `Program Files` folder it runs without administrator rights,
  so start it again as administrator.
- **`Ship file hyun.json skipped: same ship as hy_n.json (newer).`** in amber at each start after the ship data update
  `ships-2026.12`: harmless. That data release has the GAMA Hyun twice (**GAMA Hyun** and **GAMA Hyūn**, same cargo
  grid), and CargoPlan keeps one. The line goes once the data have the Hyun once. v0.9.2 and older show the Hyun twice;
  pick either.

Planetary contracts from the hub and planetary scans that count are new in v0.10.1:

- **A planetary scan counts for no contract:** `cargoplan.log` says `Routes: … none (…)` with the contract and why,
  such as `places outside the template's pools: …`. The scan stays in `routes.json` and counts once the game data or a
  new scan allow it. Known cases:
  - outposts the game data don't place yet (Rayari's and Shubin's; their cards name no moon);
  - a contract whose card picks up at the hub (Port Tressler) while the game data name only surface places for its
    pickup;
  - two contracts with the same rank, size, reward and commodity but different places: CargoPlan takes them as one;
  - a place an older version read only by its first words (`microTech`): it goes only with a scan of that contract that
    names a place starting with them.
- **Going back to v0.10.0:** nothing is lost. v0.10.0 reads `routes.json` as it is and matches fewer planetary scans
  (in a test with 148 scans, 100 instead of 138).

Shuttles, planetary and local contracts and the new map are new in v0.10.0:

- **No local loops:** they come only from your scans, since the game data leave one side of these contracts open. Scan
  offers where the terminal shows them first; until then the list says `No local loops yet – …` (see
  [Plan tab › Local](Plan-tab#local)). Planetary contracts start at the planet's hub without a scan since v0.10.1;
  where no planetary row fits your ship and rank, the list says `No planetary loops yet – …` (see
  [Plan tab › Planetary](Plan-tab#planetary)).
- **No clusters on the map:** clusters show while no route, draft or focus is on the map; with a running plan the map
  stays expanded – end the plan or clear the focus to see the clusters.
- **Going back to v0.9.2 while a shuttle plan runs:** v0.9.2 can't read `routes.json`: it shows no plan, no `●` in the
  matrix and no measured loop times, and says so only in `cargoplan.log` (`… LoopKind 'shuttle' is unknown …`). Its
  first scan or **Start plan** moves the file aside as `routes.json.unreadable-<date>-<time>` and starts a new one.
  Click **End plan** before you go back: without a running shuttle plan v0.9.2 reads the file. To get the old file back
  in v0.10.0, close the overlay, delete `routes.json` and rename the `.unreadable-…` file to `routes.json`; what v0.9.2
  noted in between is lost.
- **Finished shuttle rounds in v0.9.2:** v0.9.2 leaves them out (`runs[0] left out: LoopKind 'shuttle' is unknown …` in
  `cargoplan.log`) and drops them from `routes.json` at its first save; your other rounds stay. Planetary and local plans
  and scans read in v0.9.2, which doesn't use those scans.
- **Going back to v0.9.2** after you set the loop list's **Type**, the **Per surface landing** time or the map's lines
  or panel colours: v0.9.2 starts with default settings and says so (`… The JSON property 'loopsType' could not be
  mapped …`, `… 'surface' …` or `… 'map' …`). To keep yours, set **Type: all** in the loop list, click **Reset to
  defaults** in the settings, sections **Plan tab** (it resets rank, faction, times and the map legend too) and **Map**,
  before you go back; or close the overlay, open `%LocalAppData%\SC-CargoPlan\settings.json` and delete the lines
  `"loopsType"` in `"routes"` and `"surface"` in `"times"` and the `"map": { … }` block in `"appearance"`, each with the
  comma at the end of the line before it. A look file exported with map values of your own doesn't import in v0.9.2.

Seen lines in the plan and the loop sort by aUEC per crate are new in v0.9.2:

- **Going back to v0.9.1 while a plan runs:** once you scanned an offer of the plan, `routes.json` holds it, and v0.9.1
  can't read the file: it shows no plan, no `●` in the matrix and no measured loop times, and says so only in
  `cargoplan.log` (`… The JSON property 'seenBy' could not be mapped …`). Its first scan or **Start plan** moves the
  file aside as `routes.json.unreadable-<date>-<time>` and starts a new one. Click **End plan** before you go back:
  without a running plan v0.9.1 reads the file. To get the old file back in v0.9.2, close the overlay, delete
  `routes.json` and rename the `.unreadable-…` file to `routes.json`; what v0.9.1 noted in between is lost.
- **Going back to v0.9.1** after you changed a **Plan:** colour or the **Plan block**: v0.9.1 starts with default
  settings and says so (`… The JSON property 'plan' could not be mapped …` or `… 'planBlockStart' …`). To keep yours,
  click **Reset to defaults** in the settings, section **Plan tab** (it resets rank, faction, times and the map legend too), before you
  go back; or close the overlay, open `%LocalAppData%\SC-CargoPlan\settings.json` and delete the `"plan": { … }` block
  in `"appearance"` and the line `"planBlockStart"` in `"routes"`, each with the comma at the end of the line before it.
- **Sort: aUEC/crate in v0.9.1:** v0.9.1 sorts by ~aUEC/h instead and says
  `settings.json: routes.loopsSort "crate" is not hour, loop or landing, using hour.`; your other settings stay.

VR edit and tool windows that keep their place are new in v0.9.1:

- **Going back to v0.9.0** after you set **Edit in VR on / off**: v0.9.0 starts with default settings and says so
  (`… The JSON property 'editVr' could not be mapped …`). To keep yours, clear the key in the settings, section **VR**,
  before you go back; or close the overlay, open `%LocalAppData%\SC-CargoPlan\settings.json` and delete the line
  `"editVr"` in `"hotkeys"` and the comma at the end of the line before it. Where the tool windows stood is no problem:
  v0.9.0 keeps it and opens them as before.
- **At the cargo elevator terminal in VR** the overlay stays locked: you use the terminal with F, and nothing there
  switches VR edit. Open the ESC menu instead: Star Citizen shows its cursor there, and the overlay unlocks.
- **VR edit needs the overlay inside the game window:** the bottom line says
  `VR edit: move the overlay into the game window, Star Citizen keeps the cursor there.` Move the overlay's desktop
  window into the Star Citizen window.

Updating itself is new in v0.5.0 (see [Updates](Updates)):

- **Going back to v0.4.0** after v0.5.0 saved your settings: v0.4.0 starts with default settings and says so. To keep
  yours, close the overlay first, open `%LocalAppData%\SC-CargoPlan\settings.json` and delete the `"updates": { … }`
  block (and `"shipData": { … }`, if there) and the comma at the end of the line before each.
- **A folder below `Program Files`:** the update asks Windows for administrator rights. After the swap CargoPlan runs as
  before, not as administrator. Say No and the old version comes back with `Update failed · cancelled`; **Retry** asks
  again without downloading again.
- **The first update downloads the whole version** (about 90 MB). Small updates come only after that, and only if you
  are exactly one version behind.
- **Pinned shortcuts and taskbar icons** of v0.4.0 point to the old folder: unpin them and pin the new
  `SC-CargoPlan.exe`. The taskbar groups CargoPlan anew.
- **Velopack, the update tool, keeps its own log** in `%LocalAppData%\velopack\velopack_CargoPlan.log`, also with
  `--data-dir`.
- **Locked overlay:** the update line shows only its text while the overlay is locked, also while the game has the
  mouse. Unlock it to click **Update**, **Retry** or **Skip this version**.
- **Rows in the editor you haven't planned** are lost when you click **Update**, as when you close CargoPlan.
- **Files you changed in the program folder** (for example a ship file in `current\ship-data`) are replaced by an update.

Plan files are schema 11 since v0.7.0 (see [Installation › Coming from v0.6.0](Installation-and-first-start#coming-from-v060)):

- **Going back to v0.6.0** after v0.7.0: v0.6.0 can't read the plan and starts without one
  (`Plan not loaded (…). The next save keeps the file aside, it is never overwritten.`); the first change keeps the file
  as `plan.json.unreadable-<date>-<time>`. Back on v0.7.0, close the overlay and rename that file to `plan.json`, or
  copy `plan.json` before you go back. v0.6.0 refuses mission files of schema 5.

The VR mode is new in v0.9.0 (see [VR mode › Known issues](VR-mode#known-issues)):

- **Going back to v0.8.0** after you set up VR or hid the Plan tab: v0.8.0 starts with default settings and says so
  (`… The JSON property 'vr' could not be mapped …`). To keep yours, close the overlay first, open
  `%LocalAppData%\SC-CargoPlan\settings.json` and delete the `"vr": { … }` block, the lines `"toggleVr"`,
  `"recenterVr"` and `"placeVr"` in `"hotkeys"` and the line `"showPlanTab": false`, each with the comma at the end of
  the line before it. Without VR and with the Plan tab shown, v0.9.0 writes none of them, and v0.8.0 reads the file.
- **Windows 11 only.**
- **Only the overlay window is mirrored:** tool tips, the ship list, menus, the padlock, the editor and the settings
  window don't show in the headset.
- **The cursor** shows in the headset only over the CargoPlan window; open the ESC menu and move the mouse there, or
  use [VR edit](VR-mode#edit-in-the-mobiglas-vr-edit) in the mobiGlas, which puts it there.
- **F3 in VR** reads the game's desktop mirror and can cut off destination names: one station turns into two stops.
  Look at the reward and the contract text when you press F3, and check the plan.
- **VRto3D** beeps "no profile" when VR connects and recenters the game's view once about 12 s later; don't create a
  CargoPlan profile (see [VR mode › VRto3D](VR-mode#vrto3d)).

The Plan tab is new in v0.8.0 (see [Plan tab](Plan-tab)):

- **Going back to v0.7.0** after v0.8.0 saved your settings: v0.7.0 starts with default settings and says so
  (`… The JSON property 'routes' could not be mapped …`). To keep yours, close the overlay first, open
  `%LocalAppData%\SC-CargoPlan\settings.json` and delete the `"routes": { … }` block and the comma at the end of the
  line before it. Plan and mission files read in both versions.
- **Red Wind without reward:** Red Wind templates carry no reward; a Red Wind row shows `– aUEC` until you scan one of
  its contracts.
- **Red Wind's regional contracts** in Pyro are not shown yet; the matrix says so under its cells.
- **Headhunters and CFP** offer twin Red Wind contracts that a scan can't tell apart; both share what you scanned. Pick
  your side with the faction filter.
- **The planner assumes every contract exists:** it plans with all templates of the board. Which ones are on the
  terminal right now, only the terminal shows.
- **~aUEC/h is an estimate** from your times per landing, crate and long jump, until a loop has three measured rounds.
- **The Plan tab takes the focus** while unlocked: click the game to give it back (see
  [The game doesn't react to keys](#the-game-doesnt-react-to-keys)).

Ship data update themselves since v0.6.0 (see [Updates › Ship data](Updates#ship-data)):

- **Going back to v0.5.x** after v0.6.0 saved your settings: v0.5.x starts with default settings and says so. To keep
  yours, close the overlay first, open `%LocalAppData%\SC-CargoPlan\settings.json` and delete the `"shipData": { … }`
  block and the comma at the end of the line before it. v0.5.x also downloads its holograms again.
- **Old ship data lose their holograms:** only the last two data releases keep their holograms on GitHub. If you skip
  ship data updates for months, or switch the check off, ships whose hologram you haven't downloaded yet show their
  outline. **Update** the ship data (bottom line, or **Check now** in the settings) to get them back.
- **Rows in the editor you haven't planned** are lost with a ship data update too, as when you close CargoPlan.

Everything else:

- **Racks are placed to the nearest whole crate cell:** a rack can sit up to about half a meter off its place in the game.
  Its size and the crates in it are not affected.
- **Two ships are drafts:** the 135c and the 600i Executive Edition still use Fleetyards data; their racks lie in a
  generated row, not where they are in the ship.
- **Door limits:** the game files describe the hold, not its door, so some racks may have a door limit the app doesn't
  know. A contract can then be planned with crates the door doesn't take.
- **Small crates on large ships:** in the default overlay size the crates of a C2 or a Hull C are small. Make the
  overlay larger or zoom in.
- **Very large ships zoomed in all the way** (such as the Hull C): the camera can stand among the racks, and parts close
  to it are cut off. Zoom out a little.
- **A crate under an empty rack** in front of it can't be clicked in the ship view. Turn the view, or use its line in
  the [legend](Legend-and-delivery-states).
- **Hologram behind a half-transparent crate:** the parts of the hologram behind it don't show; hardly visible at the
  default **Fill**.
- **A ship change clears "loaded":** switching back doesn't bring the marks back.
- **Part of a contract loaded:** if the rest of a contract you loaded in part finds no room around the loaded cargo,
  **Plan** in the editor refuses and names it. Unmark the loaded line or make room first.
- **Mission numbers** (`#3`) are the scan's, counted per plan, not the game's.
- **Scanning is checked at 3440×1440 and 1920×1080 only.** On 32:9, 16:10 or 4K a scan may miss the contract: see
  [Report a wrong scan](Scanning-contracts#report-a-wrong-scan) for `--keep-scans`.
- **Destinations past one mobiGlas page** are not read; the legend says `⚠ 1 of 3 destinations` when the contract tells.
  Add the rest in the editor.
- **ContractTracker on F3:** while it runs, both react to F3 and an amber line says so. Pick another key or close it.
- **Two contracts with the same route and reward** count as one: the second scan updates the first. Add the second in
  the editor.
- **CargoPlan's windows blink** briefly during a scan when they lie over the contract.
- **Memory:** after many scans CargoPlan uses up to about 900 MB. Clear the scan key and the contract reader doesn't
  load at start ([Scanning contracts](Scanning-contracts#the-key)).
- **Finished contracts stay** until you delete them in the editor or discard the cargo.
- **Undo is not saved:** after a restart there is nothing to undo.

## Report a bug

1. Copy the version from the footer of the settings window (e.g. `SC-CargoPlan 0.5.0+…`).
2. Open a [bug report](https://github.com/MRiediger/sc-cargoplan/issues/new?template=bug.yml) (needs a GitHub account)
   and fill in the form. It asks how you installed: a freshly extracted ZIP, or CargoPlan's own update from which
   version.
3. If an update went wrong, attach `%LocalAppData%\SC-CargoPlan\cargoplan.log` and
   `%LocalAppData%\velopack\velopack_CargoPlan.log` (see [Updates](Updates#for-bug-reports)).
4. If a scan read a contract wrong, add a screenshot of the contract and its block from `scans.log` (see
   [Scanning contracts](Scanning-contracts#report-a-wrong-scan)).

Ideas and questions go to [Discussions](https://github.com/MRiediger/sc-cargoplan/discussions).
