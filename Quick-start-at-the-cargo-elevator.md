One hauling run from contract to delivery, with the [scan](Scanning-contracts) reading the contracts. To type them
instead, see [Typing contracts](#typing-contracts) below.

The game calls it the freight elevator; this wiki says cargo elevator.

**Before you start:** the overlay only takes clicks while the cursor shows (mobiGlas, terminals, Esc menu) or another
program is in front. In flight and first person it lets every click through to the game. See
[Overlay basics](Overlay-basics#lock-and-click-through).

## 1. Take the contracts in

1. Accept the contracts and open each one under **ACCEPTED** in the mobiGlas.
2. Press **F3** on each.
3. A moment later the overlay has it: each contract becomes a mission of its own in the legend, under a header such as
   `From Lorville · #3`. Nothing that is already on board moves. Scanned an offer before accepting? Scan it again after
   accepting: the game rolls the amounts again (`Updated #3 · quantities changed`).

![A scanned contract appears in the legend a moment after F3](media/quickstart-capture-sync.gif)
<!-- SHOT: E2 -->

Check the legend for marks such as `4 SCU?` or `⚠ 1 of 3 destinations`: they say what the scan couldn't read for
sure (see [Legend and delivery states](Legend-and-delivery-states#marks-from-a-scan)).

## 2. Load at the pickup

1. Collect the crates at the cargo elevator.
2. Put each crate into the rack that has its color. Hover over a crate in the overlay to see what it is.
3. Did the elevator or you put a crate somewhere else? Drag it in the overlay to where it really lies (see
   [Ship view](Ship-view#move-a-single-crate)).
4. Did the kiosk hand out other crate sizes (two 2s instead of a 4)? Use **Split** or **Merge** (see
   [Ship view](Ship-view#split-and-merge-crates)).

## 3. Mark what is on board

Click a legend line once: it turns **loaded**, ends in `▣`, and its crates get a bright white edge. Loaded cargo stays
where it lies when the plan changes later (a new scan, **Plan**, **Re-plan**).

![Clicking a legend line marks it loaded](media/quickstart-mark-loaded.gif)
<!-- SHOT: E3 -->

## 4. Deliver

1. Fly to the stop and call the cargo elevator.
2. Put only the crates of that destination's color on the platform.
3. When the elevator has taken them, click any of that destination's crates in the overlay. Every crate for that
   station turns gray and its legend lines are struck through: the stop is **delivered**.

To tick off only one mission's crates for a station, click its legend line instead (a loaded line goes to delivered).

![Clicking a crate delivers the whole stop](media/quickstart-deliver.gif)
<!-- SHOT: E4 -->

Clicked the wrong one? **Undo** (↶ in the header) takes it back. Every tick is saved at once, so a game crash between
two stops keeps your plan.

When every destination is ticked, the header says **All stops delivered.** (on a narrow overlay in the tool tip over
the numbers).

## 5. Next run

1. Hand the contracts in.
2. Open the editor (pencil) and press **Discard cargo**. The overlay is empty again; scan the next contracts.

To pick the contracts of the next run before you fly, see the [Plan tab](Plan-tab).

## Typing contracts

1. Click the pencil in the header (or **Open editor**).
2. Type one row per contract item: **Destination**, **Commodity**, **SCU** and **Max size** as the contract states them.
3. Press **Plan**. The overlay shows where each crate goes.
4. Continue with step 2 above.

Details: [Plan and editor](Plan-and-editor).
