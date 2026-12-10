The **Plan** tab plans a hauling run before you fly it: which contracts pay from where to where, which of them fit
your ship at once, and which loop pays best per hour. Pick a loop, accept its contracts at the terminal, press F3 on
each, and a station bar takes you through the stops. The loading plan itself stays where it was, in the **Cargo** tab.

The Plan tab works from the game's hauling contract templates and the positions of stations and planets. Both come with
the ship data (see [Ships and cargo grids](Ships-and-cargo-grids)); without them the tab says
`No hauling data in ship data … – update ship data`. Your scans add what the templates don't say (see
[What the planner knows](#what-the-planner-knows)). Nothing is sent anywhere.

## The tab strip

Under the header, **Cargo | Plan**. **Cargo** is the overlay as before: your ship, the crates and the legend. **Plan**
shows the planner. The tab you pick is kept for the next start.

- **F3 on an offer while Plan is selected** only notes the contract for the planner and leaves your cargo as it is:
  `Observed (Plan tab): Covalex Junior Small · 50,250 aUEC – cargo unchanged`. An accepted contract goes into the cargo
  as always, whatever tab is selected. With **Cargo** selected, F3 does what it always did – except while a plan is
  running: then an offer stays out of the cargo in both tabs (see [At the terminal](#at-the-terminal)).
- **Focus:** the Plan tab, while unlocked, takes the keyboard focus when you click it, so its scroll bars and the mouse
  wheel work over the game. Click the game to give the focus back. The Cargo tab never takes the focus.
- **Locked:** the strip stays in view and shows where F3 on an offer goes, but you can't switch tabs while the overlay
  is locked.
- **Don't need it?** Turn off **Show the Plan tab** in the settings window (section **Plan tab**): the strip goes and the
  overlay is the cargo view alone, F3 on an offer goes into the cargo again. Your scans and plans stay; turn it on and
  the tab is back as you left it. While a plan is running the tab stays, and the switch waits until you end the plan.

## The filter row

One row of buttons at the top of the Plan tab. A click moves a button to its next value, a right click back. The
first button picks the view: **Matrix**, **Recipe**, **Loops** or **Map**.

| Button | Values | Where |
|---|---|---|
| Rank | `Rank ≤ Trainee` … `Rank ≤ Master` | all views; also in the settings |
| System | Stanton, Pyro, Interstellar | all views |
| Area | All areas, Local, Planetary, Stellar, Interstellar | Matrix, Loops, Map |
| Direct | Direct: any, Direct only, No direct | Matrix, Map |
| Contractor | Any contractor, Covalex, Red Wind | Matrix, Map |
| Faction | Any faction, Headhunters, CFP | Matrix, Map; also in the settings |
| XS S M L B | contract sizes, all on | Matrix, Map |
| Hub | Everus Harbor, Seraphim Station, Baijini Point, Port Tressler | Recipe |
| Sort | ~aUEC/h, aUEC/loop, aUEC/landing, aUEC/crate | Loops |
| Type | Type: all, ring, direct, system, shuttle | Loops |
| **Start plan** | starts a plan, see [below](#start-a-plan) | Recipe, Loops, Map |

Rank, faction, hub, sort and type are kept for the next start; the other filters, the view and the map's zoom last until you
close CargoPlan. Recipe and Loops plan stellar, [planetary](#planetary) and [local](#local) contracts; interstellar ones show
in the Matrix and the Map.

## Matrix

![The Plan tab's matrix: Stanton, Stellar, pickups in rows, destinations in columns, each cell contracts and aUEC](media/plan-matrix.png)
<!-- SHOT: P1 -->

Pickups in the rows, destinations in the columns. Each cell counts the contracts between the two and adds up their
rewards: `13 · 1.1M`. `●` marks a pair you have seen in your own scans. Hover over a cell (or click it) for its
templates: title, reward, SCU from–to, and `observed 3× · last 24 Nov` for the ones you scanned.

- L stations are written short, `HUR-L1`; the full name is in the tool tip.
- `⌂` marks where the game data name no pickup or destination for a template, and the board's hub stands in for it.
- Under the matrix: `n templates not shown: the game data name no pickup or destination for them.`
- The mouse wheel scrolls up and down, **Shift** + wheel sideways; the scroll bars take the mouse too.

## Recipe

![The recipe of Everus Harbor for a MISC Hull B: bulk, direct, small contracts, the ways back and the sum line](media/plan-recipe.png)
<!-- SHOT: P2 -->

What to take from one hub with your ship at once: the bulk first, then direct contracts, then the small ones, at most 10
contracts (the game's limit), each checked against your ship with the planner's own packing, at the largest amount
every contract can roll. Pick the hub with the **Hub** button.

- One line per contract: `Bulk · Senior Rank - Medium Cargo Haul · 325,250 aUEC · … SCU in 16s · …` (its places).
- Under **Back**: contracts to take back to the hub, each at the station it starts from: `accept at HUR-L1`.
- The bold sum line: `Σ … out · +… back = … aUEC · worst case …/… SCU in … crates · fits MISC Hull B`.

**Before you accept:** with Plan selected, F3 on an offer adds ` · fits as bulk` (or `direct`, `small`) or
` · too big for MISC Hull B (190 SCU in 16s)` to the notice. That check always uses the hub of the **Hub** button.

## Loops

![The loop list for a MISC Hull B with Type: shuttle, sorted by ~aUEC/h, Port Tressler ⇄ MIC-L2 on top: each row with its type, aUEC per landing and per crate, and where its figures come from](media/plan-loops.png)
<!-- SHOT: P3 -->

Which loop pays best, also away from where you are. The list compares:

- **A hub's ring**: from a Stanton hub around the stations its contracts go to, back with contracts from those stations.
- **A direct run**: one direct contract there and back, always two landings.
- **A shuttle**: from a hub to one station and back, with every contract there that fits your empty ship and every one
  back from there, accepted at that station; always two landings. A station with nothing back has no shuttle.
- **The LEO ring** from your hub across the other hubs. It needs your scans at those hubs, since the game data name no
  destinations for the system-wide contracts; until then the row says `needs scans at Baijini Point`.
- **A Pyro station's ring**: its stations and contracts; its aUEC come from your scans, because Red Wind templates carry
  no reward.

Each row: its type (`ring`, `direct`, `system` for the LEO ring or `shuttle`) and the loop's name, then
`… /loop · ~… /h · … /landing · … /crate`, then landings, crates, jumps (and how many are long), the travel there, and
where its numbers come from. The stations follow the shortest round trip. Hover over a row for
the stops and its contracts. A click on a hub's ring shows that hub's recipe, until you close CargoPlan; a click on
any other row shows its own contracts instead, `Direct: Port Tressler → New Babbage (from Loops)`,
`Shuttle: Port Tressler ⇄ MIC-L2 (from Loops)` or `LEO ring from Everus Harbor (from Loops)`: what goes out, then
under **Back** what you accept at the station. The hub button goes back to a hub's recipe. A row that still needs scans
is only marked. The **Type** button shows one kind of loop only.

**~aUEC/h is an estimate.** It counts a time per landing at a station, per landing on a surface, per crate and per long
quantum jump (over 10 Gm), set in the settings (**Plan tab**: 10 min, 7 min, 20 s and 4 min by default) and shown in the
filter row (`10/7 min · 20 s · 4 min`). A row that lands on a surface says so: `3 landings (1 surface)`.
The travel to the loop's start is a column of its own and not in the figure.

**aUEC/crate** helps when loading and unloading take most of your time. It ignores landings and jumps, so a far direct
run with a few large crates can top it while paying less per hour.

**Measured times:** finish the same loop three times with the same ship (see [Finish plan](#the-station-bar)) and its row
uses the median of your last seven times instead: `measured 3× · 1 h 20 min`, without `~`. Switch it off in the
settings, **Use my measured loop times (3+ runs)**.

## Planetary

Covalex's planetary contracts (from and to outposts, landing zones and moons of one planet) are on the board of that
planet's hub, and you see that board anywhere near the planet, on the surface too. **Where the game data leave one side
empty, that side is the planet's hub** (Everus Harbor, Seraphim Station, Baijini Point or Port Tressler), as the cards
say: an offer you see at an outpost on microTech still reads "from a freight elevator at Port Tressler above microTech",
and a contract from the surface delivers to Port Tressler. So these contracts show **without a scan**, starting at the
hub or going back to it. The hub is not in the game data: a cell's tool tip marks such a contract with `⌂`.

**Scans still teach it the rest:** a side that names more than five places (where it really goes, the planner learns
from your scans) and the contracts that leave both sides empty (outposts the game data don't place, like Shubin's or
Rayari's).

- **Loops** show them as direct runs and shuttles from where they start, `direct Port Tressler → New Babbage · Rookie
  Direct Small` or, after a scan, `direct Lorville → Ita · Junior Direct Small`, with `(2 surface)` in the details.
  A click on such a row shows its own contracts, as for every row but a ring.
- **Recipe**: under **Planetary (surface)** what leaves the hub for the surface, a trip of its own with its own sum
  line. F3 on a planetary offer says `fits as …` against that trip, not against the stellar contracts.
- **Your own plan on the map** takes them too; it starts at the outpost when your first mission starts there.

The planner tells the planet from the places on the card, so a scan needs at least one place it knows. A planetary
contract never joins a hub's ring.

**Show them in Loops** with the **Area** button next to `Stanton` (the same setting as in the matrix and on the map):
`Planetary` shows the rows with a planetary contract, `Local` those with a local one, `Stellar` (the default) the others,
`All areas` all of them. A stellar
loop that lands on a surface stays under `Stellar`. Where no planetary row fits your ship and rank yet, `Planetary`
shows `No planetary loops yet – scan offers at a surface location …`.

## Local

Covalex's local contracts (Hurston and microTech only) are on the board of the planet's hub too, but unlike the
planetary ones **no hub stands in for an empty side**, so the planner learns where they go from your scans.

**One scan is enough for a direct run.** Every local contract has one side with exactly one place (an outpost or
Lorville) and the whole planet on the other. The one place counts; the other side comes from what you scanned. So a
single scan of a local offer (at Lorville or New Babbage, say) opens the direct run from that contract's pickup, and a
shuttle needs one scan each way.

- **Loops**: the **Area** button on `Local` shows them; until you scan one it says
  `No local loops yet – scan local offers where they are shown; loops appear from your scans.` A row is never local and
  planetary at once.
- **Recipe**: under **Local** what your scans saw leave the hub, a trip of its own. That is rare: a local contract
  starts at a hub only where the game data leave its pickup open. F3 on a local offer says `fits as …` against that trip.
- **Your own plan on the map** takes them too.

## Map

![The map of Stanton at fit: one dot per planet with the contracts inside, bundled contracts between them as faint arcs coloured by rank](https://raw.githubusercontent.com/MRiediger/sc-cargoplan/main/docs/images/plan-map.png)
<!-- SHOT: P4 -->

The same contracts as the matrix, under the same filters, as lines between places, true to scale around the star; the
crowded stations near a hub are spread a little. A place is a station or a planet's surface (`Hurston (surface)`, its
moons included).

- At rest every line is thin and faint, so the map stays readable. **Point at a station** and its lines there and back
  light up, **point at a line** and it does; lit, a thicker line carries more aUEC. How strong the
  lines are at rest and faded is yours to set ([Preferences, Map](Preferences#map)). Solid with `●` means seen in your
  scans, dashed means game data only; the colour is the highest rank on it. Hover over a line for the distance and its
  contracts.
- **Zoomed out** (below 2×, no station clicked, no plan), each planet's board is one dot: its hub, L points and surface,
  labelled `Hurston · 6 · 126 inside` (stations, contracts within the board). Hover over it for the aUEC inside;
  **click it** to zoom in on it. A line between two boards carries every contract between them; click it for the list.
  Zooming back out past about 1.4× folds the boards again. In Pyro only Terminus and Bloom fold, the other stations
  belong to no planet. Clusters show while no route, draft or focus is on the map; with a running plan the map stays
  expanded – end the plan or clear the focus to see the clusters.
- **Outposts one by one** (any area but *Stellar*): a planet's surface reads `Hurston (surface) · 25`, the number of
  its places with contracts. **Click it** to zoom to 8×: its outposts, moons and surface stations come apart on a ring
  about the planet, each at about its real bearing (the order around the planet is right, the distance is not to
  scale). A line from outpost to outpost is a contract like any other: point at it, click it, **+** it into your plan.
  Zooming back out past about 5.6× folds them into the surface again. Under *Stellar* the map stays as it was.
- Lines bend a little, so lines between stations in a row (such as the L points of a planet) lie apart; the bend is
  only for drawing, no flight path. Stations close together are easiest to pick zoomed in.
- **Click a station:** what leaves there and comes back lights up in full, the rest stays faint. Click it again for
  all. Pointing still lights any other station or line. A locked overlay takes no pointer: click a station before
  you lock it.
- **Mouse wheel** zooms about the cursor (0.5× to 24×), **drag** moves the map, a **double-click** fits it again.
- Your active plan stands out in violet.

### Your own plan on the map

Build a plan of single contracts, off the rings:

1. Click a line: a panel at the top right lists its contracts. **+** adds one, **−** takes it out; each says ` · fits`,
   ` · likely doesn't fit at HUR-L3` or ` · different board` (a contract another hub's terminal offers).
2. Click a station for `Missions at …` under the map, with **+** as well. A right click on a line takes its last
   contract out again.
3. The bar under the map sums it up: the stops in the order to fly them (each pickup before its destination), contracts,
   aUEC, landings, crates, long jumps, the fullest moment, and whether it fits. **Clear** drops it. How high the bar
   may grow: **Map legend height** in the settings.
4. **Start plan** in the filter row turns it into a plan.

The plan starts at the hub of the **Hub** button; contracts another hub's terminal offers say ` · different board`.

## Start a plan

**Start plan** takes the loop row you clicked last (otherwise the top row with figures, or in Recipe the hub's ring) or
your own plan from the map, and switches to the **Cargo** tab. There, a block **Plan** stands above the legend:

- `▾ Plan: Everus Harbor ring · 0/10 filled · Σ … out · +… back`, then one line per contract to accept, coloured by its
  state: **grey** open, **pale green** seen at the terminal, **white** filled (`✓ #3 · …`). No crates show in the ship
  for them yet. The colours are yours to change in the settings window, section **Plan tab**.
- Covalex contracts you had accepted and scanned before that fit exactly one line fill it right away; the others
  count as extras.
- **End plan** in the block's head ends it: the lines go, your cargo stays. A second **Start plan** asks
  `Replace the plan? Cargo stays as it is.`

## At the terminal

While a plan is running, **only an accepted contract goes into the cargo**. At the terminal:

1. **F3 on an offer** you want: its line turns **seen** (pale green), the cargo stays as it is:
   `Offer seen: Covalex Junior Small · 50,250 aUEC · plan: small – cargo unchanged`. An offer the plan has no line for
   says `Offer not in plan: … – cargo unchanged`, one whose lines are all filled ` · plan ✓`. Seen lines stay seen across
   a restart. Two offers of the same contract for one line: the last one you scanned marks it.
2. **Accept it**, open it under **ACCEPTED** and press F3: the scan fills the line the offer marked (or the first open
   line of that contract): ` · plan: bulk ✓ 1/10`, and its crates go into the ship as usual.

A contract the plan didn't list is added as an extra (` · not in plan (extra)`) and counts for the round. **Undo** takes
an accepted scan back: its crates go and the line is seen again. If the scan can't tell offer from accepted, it says
`View unclear (offer or accepted?) – cargo unchanged while a plan runs`; scan again. Without a plan, F3 works as it
always did.

## The station bar

![The Cargo tab after Start plan: the station bar at Everus Harbor and the block Plan with its lines](media/plan-cargo-bar.png)
<!-- SHOT: P5 -->

Above the block, one line for where you are:

- At the start: `Start · Everus Harbor · 3 contracts · free 7 slots`, and below it what to accept there.
- On the way: `Station 2/6 · HUR-L4 · unload 2 · free 9 slots`, what to deliver, what to accept there with ` · fits` or
  ` · too big (64 SCU in 16s)`, and what to collect.
- **‹ ›** move it by hand; ticking the last line of a station moves it on by itself. It stays where it was across a
  restart.
- The block folds when you leave the hub: the bar lists what you need. Click the block's head to open it again. To keep
  it always open or always folded, set **Plan block** in the settings window, section **Plan tab**.
- Back at the hub: **Finish plan** keeps the round (aUEC and the time since you left) and ends the plan:
  `Plan finished: Everus Harbor ring · … aUEC · 1 h 20 min`. Your cargo stays; tick what is left as usual.

## What the planner knows

- **It doesn't know what the terminal offers right now.** It assumes every contract of your board exists. Which ones
  are there, only the terminal shows.
- **Rewards** come from the game data or your scans. Red Wind templates in Pyro carry none: a Red Wind row shows
  `– aUEC` until you scan one of its contracts.
- **Your scans** teach it where the system-wide contracts really go and what Red Wind pays: every scan it can read is
  noted, in any tab. A scan can't tell the Headhunters and CFP versions of a Red Wind contract apart; pick your side
  with the faction filter.
- Red Wind's regional contracts in Pyro are not shown yet.

## Settings

Section **Plan tab** in the settings window (see [Preferences](Preferences#plan-tab)): your rank and faction, the four
times for ~aUEC/h, measured loop times, and the height of the bar under the map.

Your scans, the plan and the finished rounds are kept in `%LocalAppData%\SC-CargoPlan\routes.json`, next to your
cargo's `plan.json` ([format](https://github.com/MRiediger/sc-cargoplan/blob/main/docs/routes-format.md)).
