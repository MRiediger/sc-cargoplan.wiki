The **gear** in the overlay header opens the settings window. Every change shows in the overlay at once and is saved;
there is no OK or Cancel. Tune the look in the game, where you can see whether the legend reads over the hangar lights.

![The settings window](media/prefs-window.png)
<!-- SHOT: D7 -->

The settings window hides with the overlay, like the editor. The first time it opens next to the overlay; after that
where you left it, with the size you gave it (see [Tool windows](#tool-windows)). **Esc** closes it (or an open color
picker first). Its footer shows the version, e.g. `SC-CargoPlan 0.4.0+<commit>`; select and copy it for a bug report.

## Presets, export and import

On top of the window, always in reach:

- **Preset**: **Default** (the look the overlay starts with), **High contrast** (solid background, white text, strong
  halos, solid crates) or **Minimal** (see-through, small text, faint crates). A preset applies at once. It also sets
  the legend layout, the ship view's **Backdrop** back to **Outline**, **Max zoom per cell** to 160 px and the tool
  window theme to **Follow Windows**. Change any value afterwards and the box says **Custom**.
- **Export…** saves the look as you see it to a file, e.g. `my-look.cargoplan-look.json`, to share or keep.
- **Import…** loads such a file. It changes the look only, never your hotkeys, where the
  overlay stands, your ship and recent ships, each ship's view, or whether holograms may be downloaded.

![Switching between the three presets](media/prefs-presets.gif)
<!-- SHOT: D8 -->

There is no undo for a preset or an import: the sections' **Reset to defaults** take you back, and `settings.json.bak`
holds the file as it was before the first change of this run.

A look file is JSON with `"schemaVersion": 1`. A file of another version, or with a key it doesn't know, changes nothing,
and the amber line says why (`Look not imported: …`).

## Colors

A color is a hex code like `#141414` (the `#` is optional) plus a slider for its transparency: left is see-through,
right is opaque. A code that isn't one turns the field red and changes nothing. Or click the color square next to it:
a picker opens, where you drag across the square for how vivid and how bright, and along the rainbow bar for the hue.
The overlay follows while you drag. Esc or a click elsewhere closes the picker.

![The color picker](media/prefs-color-picker.gif)
<!-- SHOT: D9 -->

## The sections

The sections **Window**, **Legend**, **Legend layout**, **Crates**, **Header**, **Buttons**, **Ship view**, **Plan tab**,
**Map** and **VR** each have **Reset to defaults**. **Tool windows** and **Hotkeys** have none.

### Window

- **Background**: the overlay's color; its slider is the overlay's transparency.
- **Border color** and **Border width** (0–10).

### Legend

- **Text color**, **Text size** (8–32) or **Use Windows text size**.
- **Halo around the text**, for reading over bright scenes, with its color and size.
- **Check box** (the frame) and **Check mark** (the tick and the bar inside), each with its own transparency.

Reset here resets colors, size and halo; where the legend stands has its own section.

### Legend layout

- **Show the destination lines**: off hides only the lines; hints and warnings stay.
- **Position**: top or bottom; left, center or right.
- **Max. height** (20–80 %, default 50 %): with many missions the lines take at most this share of the overlay and
  scroll beyond it (see [Legend and delivery states](Legend-and-delivery-states#long-legends)).

### Crates

- **Stop colors**: the set of destination colors.
  - **Okabe-Ito · 8 colors** (the default)
  - **Tol Bright · 6 colors**
  - **Tol Muted · 7 colors**

  Each set was chosen by its author to stay apart with the common kinds of color blindness. Switching recolors the plan
  at once; every destination keeps its place in the order. With more stops than colors, the colors repeat hatched.
  There are no free stop colors: a hand-picked set might not stay apart.
- **Fill** and **Edges**: how solid the crates and their edges are. At the elevator, turn the fill down to see the real
  crates through the planned ones.
- **Rack numbers and bow label**: color, **Number size** (8–48), and **Outline around the rack numbers and the bow
  label**. The ship outline takes the rack numbers' color, toned down.
- **Selection**, **Selection width** (1–8) and **Contour around the selection edge**: how crates you selected with a right
  click are framed.

The stop colors are the [Okabe-Ito palette](https://jfly.uni-koeln.de/color/) and two of
[Paul Tol's](https://sronpersonalpages.nl/~pault/) schemes.

### Header

- **Text and glyphs**: the color of the ship name and of every header button's glyph. Made invisible, the gear still
  shows its tooltip (see [Troubleshooting](Troubleshooting#locked-out-overlay-unreadable)).
- **Halo around the ship name**.

### Buttons

**Background** (behind the glyph buttons and **Open editor**), **Border color**, **Border width** (0–10), **Corners**
(0–13) and **Halo around the glyphs**.

### Ship view

- **Backdrop**: **Outline** (the default), **Hologram – shaded**, **Hologram – flat**, **Hologram – hidden line**, or
  **None** (the racks only, without any mark of the bow). The hologram is true to scale, so the crates come out
  smaller than with the outline.
- **Hologram opacity** (1–100 %, default 40 %), for the three hologram looks.
- **Hull color** for the shaded and flat looks, **Edge color** for the hidden-line look.
- **Max zoom per cell** (40–240 px, default 160): how far the wheel zooms in, as the size of one cell (1 SCU) at the
  middle of the view; nearer cells look larger. A large ship zooms in as far as a small one.
- **Download ship holograms** (on by default): one file per ship from the data release your ship data come from, when
  you pick a ship with a hologram look; off means no hologram downloads at all, holograms already downloaded still show.
  See [Ships and cargo grids](Ships-and-cargo-grids#ship-holograms). **Reset to defaults** leaves this switch as it is;
  its tooltip says so: "Reset the view settings to defaults. Download ship holograms stays as it is."
- Under the switch, only when it applies: `Holograms: not offered by ship data 2026.12` (the data release has no
  holograms, for example because they were withdrawn; every ship shows its outline) or
  `Holograms: ship data 2026.12 needs a newer app (hologram format 3)` (update CargoPlan to see them).

### Plan tab

For the [Plan tab](Plan-tab):

- **Show the Plan tab** (on by default): off hides the **Cargo | Plan** strip, and F3 on an offer goes into the cargo.
  Your scans and plans stay. While a plan is running the box stays checked and greyed out, with
  `Shown while a plan is running – end the plan first`; a plan ending with the switch off takes the tab away and says
  `Plan tab hidden. Turn it on again in Settings › Plan tab.`
- **Your rank** (Trainee to Master, default Master): the boards show every contract up to your rank. The tab's rank
  button sets the same value.
- **Your faction**: **Both sides** (the default), **Headhunters** or **Citizens for Prosperity**; Red Wind in Pyro offers
  each side its own contracts.
- **Per landing** (1–60 min, default 10), **Per surface landing** (1–60 min, default 7: an outpost, a landing zone or a
  moon), **Per crate** (5–120 s, default 20), **Per long jump** (1–30 min, default 4, a quantum jump over 10 Gm): the
  times behind ~aUEC/h in **Loops**.
- **Use my measured loop times (3+ runs)** (on by default): a loop you finished three times or more with this ship uses
  your median time instead of the values above. The line under it says how many loops your ship has measured, e.g.
  `No loop measured yet with MISC Hull B – finish a plan 3 times.`
- **Map legend height** (10–90 %, default 50 %): how much of the overlay's height the bar of your own plan under the
  map takes before it scrolls.
- **Plan block**: how the block **Plan** above the legend starts. **Auto** (the default) opens it at **Start plan** and
  folds it when you leave the hub; **Always open** and **Always folded** keep it so at every start and at **Start plan**.
  A click on the block's head still opens or folds it.
- **Plan: open**, **Plan: seen**, **Plan: filled**: the colours of the plan's lines – no offer scanned yet (grey),
  offer scanned at the terminal (pale green), contract accepted (white). They are part of the look: presets and look
  files carry them.
- **Reset to defaults** sets all of the above back, colours included; **Show the Plan tab** stays as it is.

### Map

For the [Plan tab's map](Plan-tab#map) (the height of the bar below the map is **Map legend height** under **Plan tab**):

- **Lines at rest** (10–100 %, default 40 %): how strong every line is while nothing is pointed at, no station is in
  focus and no plan runs. Locked over the game this is all you see of the map: raise it until you can read it from
  your seat.
- **Lines dimmed** (10–100 %, default 40 %): the lines a station in focus, a plan or the pointer leaves out. What you
  point at always lights up in full; set this below **Lines at rest** and the rest fades as well.
- **Panel background**, **Panel text**: the colours of the panel a clicked line opens and of the bar below the map.
- All four are part of the look: presets and look files carry them. **Reset to defaults** sets them back; the Plan
  tab's reset leaves them.

### VR

For the [VR mode](VR-mode) (Windows 11; below it the section says `VR mode requires Windows 11.`):

- **Show the overlay in VR** (off by default): turns VR on and off, like the **VR on / off** hotkey, and is kept for the
  next start. It unchecks itself when SteamVR isn't running or closes.
- **Yaw** (−90° to 90°, default 28° right), **Pitch** (−60° to 60°, default 1° up), **Distance** (0.3–5 m, default
  1.45 m), **Height** (−1 to 1 m, default 0.10 m above eye height), **Width** (0.1–3 m, default 0.60 m), **Opacity**
  (10–100 %, default 100 %): where the overlay hangs relative to your head, applied at once in the headset.
- **Place in 3 s**: click, then look where the overlay should hang; it follows your head for three seconds and stays.
- The four VR hotkeys, **VR on / off**, **Recenter in VR**, **Place in VR (hold)** and **Edit in VR on / off**:
  numpad keys work without Ctrl, Alt or Win (see [VR mode › Hotkeys](VR-mode#hotkeys)). For **Edit in VR** the section
  suggests your mobiGlas key, F1 (see [VR mode › VR edit](VR-mode#edit-in-the-mobiglas-vr-edit)).
- **Reset to defaults** sets the six placement values back; on / off and the hotkeys stay.

### Updates

**Check for updates on startup** (on by default), a skipped version with **Clear**, and **Check now**. See
[Updates](Updates#settings--updates).

### Ship data

- `In use: 2026.11.1 (built in)`: the ship data the overlay runs on, from its ZIP, or `(downloaded)` after a ship data
  update.
- **Check for ship data updates on startup** (on by default): off means CargoPlan never asks for new ship data on its
  own.
- `Skipped: 2026.12` with **Clear**: shows only after you skipped a data release. **Clear** offers it again.
- **Check now** asks right away, also with the switch off; one found shows at the bottom of the overlay.

See [Updates › Ship data](Updates#ship-data) and [Ships and cargo grids](Ships-and-cargo-grids#ship-data-updates).

### Tool windows

**Theme**: **Follow Windows** (the default), **Light** or **Dark**, for the settings window and the mission editor. The
overlay keeps the look you set above.

**Where they open** (since v0.9.1): the settings window and the mission editor open where you left them, with the size
you gave it; the first time, the settings window opens next to the overlay and the editor in the middle of it. A
minimized or maximized window keeps its last normal place. If that place is off your screens now (a monitor unplugged
or moved), the window opens at the edge of the screens you have. A look file (**Export…**, **Import…**) doesn't carry it.

### Hotkeys

One button per action; see [Overlay basics](Overlay-basics#hotkeys).

![The Hotkeys section](media/prefs-hotkeys.png)
<!-- SHOT: D10 -->

## Edit settings.json by hand

All settings live in `%LocalAppData%\SC-CargoPlan\settings.json`. Close the overlay before you edit it. Every key, its
default and its range: [settings file format](https://github.com/MRiediger/sc-cargoplan/blob/main/docs/settings-format.md).

- A value out of range or a color that isn't one is corrected on its own and named in the amber line; the rest applies.
- A key the app doesn't know, e.g. a typo like `toggleLok`, makes the whole file unreadable: the overlay starts with
  defaults and says so. It doesn't overwrite the file until you change something, and then keeps the old one as
  `settings.json.bak`.
