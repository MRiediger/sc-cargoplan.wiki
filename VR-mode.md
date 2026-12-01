The VR mode shows the overlay in your headset, as a SteamVR overlay that hangs next to your view. **VR mode is not an
app in the headset; it mirrors the desktop overlay.** You still work it at the desktop window, with the mouse. Off until
you turn it on; while off, CargoPlan loads nothing of it.

## What you need

- **Windows 11.** On Windows 10 the settings window's section **VR** says `VR mode requires Windows 11.`
- **SteamVR**, running before you turn VR on. CargoPlan never starts SteamVR.
- **SteamVR as the active OpenXR runtime.** Works with any SteamVR headset when SteamVR is the active OpenXR runtime –
  Meta Quest via Steam Link, Virtual Desktop in SteamVR mode (not VDXR), Quest Link with SteamVR selected as the
  runtime. Not with the Meta runtime.
- **Star Citizen in VR:** VR support turned on in the RSI Launcher, the **Vulkan** renderer, and the monitor mirror mode
  **One Eye / Fill**. The mirror on your monitor is what [F3 reads](#scanning-in-vr).
- Star Citizen in **Borderless** window mode, as always.

The VR mode talks only to SteamVR on your PC, through Valve's OpenVR library (`openvr_api.dll` next to the app). It
uses no network and puts nothing into the game.

## Turn it on

1. Start SteamVR, then Star Citizen.
2. Open the settings (gear), section **VR**, and check **Show the overlay in VR**. Or press your **VR on / off** hotkey
   ([below](#hotkeys)).
3. The overlay appears to the right of where you look: 28° right, 1° up, 1.45 m away, 0.10 m above eye height,
   0.60 m wide.

VR stays on for the next start. If SteamVR isn't running, the bottom line says
`VR: SteamVR is not running. Start SteamVR, then turn VR on again.`; when SteamVR closes, VR goes off and says so.

## Place it

The overlay hangs **relative to your head** at the moment it is placed, and stays there in the room until the next
recenter.

- **Recenter** (hotkey **Recenter in VR**): puts the overlay back where it belongs, relative to where you look now.
  CargoPlan also recenters when VR connects and when SteamVR resets the seated position.
- **Place** (hotkey **Place in VR (hold)**): hold the key, look where the overlay should hang – it follows your head –
  and release. It stays there, and the next recenter puts it there again.
- **Place in 3 s** (button in the section **VR**): click, then look where the overlay should hang; it follows your head
  for three seconds and stays there.
- **Yaw, Pitch, Distance, Height, Width, Opacity:** sliders in the section **VR**; each applies at once in the headset.
  **Reset to defaults** sets them back; on / off and the hotkeys stay.

**Width:** the default is 0.60 m at 1.45 m. On wide-FOV headsets try **0.8–1.0 m**.

## Hotkeys

Set them in the section **VR** of the settings window. None is set by default.

| Settings window | `settings.json` key | Suggested |
|---|---|---|
| **VR on / off** | `toggleVr` | `NumDivide` (Numpad /) |
| **Recenter in VR** | `recenterVr` | `Num5` |
| **Place in VR (hold)** | `placeVr` | `NumMultiply` (Numpad *) |

Numpad 5 and Numpad / are the same keys Star Citizen uses, so both switch together: the key reaches the game too.
Numpad * is free in Star Citizen, and like Numpad 5 and Numpad / it works with NumLock on and off.

- Numpad keys work **without** Ctrl, Alt or Win. Not with Shift alone: Windows turns that into the key with NumLock off.
- **Num5 works with NumLock on and off**, and so do Numpad /, *, - and +. The other numpad digits and the decimal key
  need **NumLock on**; with it off they are the arrow and navigation keys.

More on hotkeys: [Overlay basics › Hotkeys](Overlay-basics#hotkeys).

## Using it

- **The desktop window stays the input.** Open Star Citizen's ESC menu to get the mouse, then use the CargoPlan window on
  your monitor; the headset shows the same.
- **The cursor** shows in the headset only once it is over the CargoPlan window. Without a see-through headset (a Quest,
  for example): open the ESC menu and move the mouse until the cursor appears in the overlay.
- With **F1** (interaction mode) Star Citizen keeps the mouse and shows its own circle; use the ESC menu instead.
- Lock, click-through, ticking off and F3 work as on the desktop.

## Scanning in VR

F3 reads what Star Citizen's **desktop mirror** shows, and in VR the mirror shows only what you look at, zoomed.

- **Look at the reward and the contract text when you press F3.** The [Plan tab](Plan-tab) learns from a scan only when
  it has the reward.
- Even then a destination name at the right edge can be cut off (`to Gre` instead of the whole station
  name), and one station turns into two stops. **Check the plan** in the legend, or scan at the desktop.
- Checked with VRto3D only. If scans fail with your headset, start `SC-CargoPlan.exe --keep-scans`, scan again and
  attach the pictures from `%LocalAppData%\SC-CargoPlan\scans` to a
  [bug report](https://github.com/MRiediger/sc-cargoplan/issues/new?template=bug.yml) (see
  [Scanning contracts › Report a wrong scan](Scanning-contracts#report-a-wrong-scan)).

## VRto3D

[VRto3D](https://github.com/oneup03/VRto3D) is a SteamVR driver that plays VR games on 3D displays and glasses. It
treats every SteamVR program as "the game", CargoPlan too
([issue at VRto3D](https://github.com/oneup03/VRto3DLib/issues/4)). What that means:

- **Squinting:** with the overlay in view, these VRto3D values in the Star Citizen profile work for us: **Depth 0.1**,
  **Convergence 1**.
- **A beep and "no profile" when VR connects** (VRto3D looks for `CargoPlan.App.exe_config.json`): harmless, ignore it.
  **Don't create a CargoPlan profile in VRto3D:** while CargoPlan is connected, it would replace Star Citizen's depth and
  convergence. If you saved one by accident (VRto3D's menu saves for the program it holds for the game), delete it.
- **About 12 s after VR connects, VRto3D recenters once** – the game's view too, and the profile name shows briefly.
  It comes 12 s after VR connects even if you turn VR off or close CargoPlan sooner. Turn VR on before you settle in,
  or recenter Star Citizen afterwards.
- **Freeze on closing:** before v0.9.0, the headset froze when CargoPlan closed or VR went off. v0.9.0 handles it: on
  disconnect CargoPlan reconnects briefly so VRto3D resumes. With an older build, start CargoPlan again.

## Known issues

- **Windows 11 only** (see [What you need](#what-you-need)).
- **Only the overlay window is mirrored.** Tool tips, the ship list, menus, the padlock in the top-right corner, the
  editor and the settings window don't show in the headset.
- **The cursor** shows only over the CargoPlan window ([Using it](#using-it)).
- **F3 in VR** can cut off destination names ([Scanning in VR](#scanning-in-vr)).
- **Larger than 4096 px:** SteamVR shows no overlay with an edge over 4096 px; the bottom line says
  `VR: the overlay is larger than 4096 px, which SteamVR can't show. Make it smaller.`
- **One CargoPlan at a time** in VR: a second one says `VR: another SC-CargoPlan already shows its overlay in SteamVR.`
- **Going back to v0.8.0** after you set up VR: v0.8.0 starts with default settings (see
  [Troubleshooting › Known issues](Troubleshooting#known-issues)).
