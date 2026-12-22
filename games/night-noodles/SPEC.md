# Night Noodles
slug: night-noodles · genre: time-management / cooking · session length: 8–12 min (5 nights)

## Pitch
You run a tiny noodle cart at a lantern-lit night market. Hungry customers line up with very specific orders. Boil the noodles, ladle the broth, add the toppings and serve before their patience runs out. Then spend your tips on upgrades before the next, busier night.

## Core loop
Read the orders, start the noodles boiling (they take time), build bowls in parallel, and juggle 2–3 pots and 4 customers. Serve the right bowl to the right person. Speed, accuracy and order juggling earn tips.

## Controls
All interaction is tapping or clicking on stations. Keyboard shortcuts mirror it.
| Action | Keyboard | Pointer/Touch |
|---|---|---|
| Select a station / item | number keys 1–9 as labeled on the stations (labels shown when a key is first pressed) | tap the station |
| Serve the held bowl to a customer | Q W E R (the 4 counter seats) | tap the customer |
| Trash the held bowl/noodles | T / Backspace | tap the bin |
| Pause | P / Esc | ❚❚ |
**Hand model:** you hold at most ONE thing at a time: an empty bowl, a bowl in progress, or a noodle basket. The held item is shown floating at the bottom of the screen.

## Screen
- Logical **320 × 480 portrait** (phone-first), letterboxed, DPR-aware. Layout from top to bottom:
  - the street with customers at **4 counter seats** (each with an order bubble + a patience ring);
  - the counter with the **bowl stack**, **2 broth pots** and the **topping trays**;
  - the stove with **2 noodle pots** (3 with an upgrade);
  - the bin + HUD (night #, a clock, earnings vs target).
- Every tappable thing is ≥ 44 CSS px at a 375 px wide screen. On landscape desktop, center it with decorative side panels showing the lantern-lit market (and the upgrade shop between nights).

## Ingredients & stations
- **Bowl stack**: tap → you hold an empty bowl (unlimited).
- **Noodle pots** (2): tap with empty hands **while the pot is empty** to drop in a basket of that pot's noodle type. Pot 1 = wheat (yellow), pot 2 = rice (white); the 3rd pot upgrade = buckwheat (brown).
  - Cooking: **0–3.5 s raw**, **3.5–6.5 s perfect** (green ring), **> 6.5 s overcooked** (red ring, steam turns grey).
  - Tap a cooking pot while **holding a bowl that has no noodles yet** → the noodles go into the bowl and the pot is emptied.
  - Tap the pot while empty-handed and it is cooking → nothing (prevents mis-taps).
  - Overcooked noodles can be served but halve the tip. Raw noodles can't be taken (a "not ready" wobble).
- **Broth** (2 types): **Shoyu** (brown) and **Miso** (amber). Tap while holding a bowl → that broth is added. A bowl gets only one broth (a second tap does nothing and shows a "×").
- **Toppings**: egg, scallion, chashu (pork), nori, chili (chili unlocks on night 2, nori on night 3). Tap while holding a bowl → add (each topping at most once).
- **Order of assembly is free** (broth/noodles/toppings in any order), except that the noodles must come from a pot.
- **Bin**: discards what you hold (a −$1 waste fee for a non-empty bowl).

## Customers
- They arrive at an empty seat on a schedule (per night, below). Each has a cute animal face (fox, tanuki, cat, owl, frog, rabbit), procedurally colored.
- **Order** = 1 noodle type + 1 broth + 0–3 toppings, shown as icons in a bubble. Nights 1–2: 0–1 toppings; night 3: 1–2; nights 4–5: 1–3.
- **Patience**: starts at 30 s (night 1) → 26 / 23 / 21 / 19 s (nights 2–5). A ring drains around the face, and the face turns from happy to annoyed below 33 %. At 0 they leave: −$2 reputation penalty, and a "storm cloud" puff.
- **Serving**: tap a customer while holding a bowl.
  - **Exact match** → pay the base price $8 + $1 per topping, plus a tip of **$0–$5** = round(5 × remaining-patience fraction). Halve the tip if the noodles were overcooked.
  - **Mismatch** → they refuse it (a shake + "That's not mine!"), you keep holding the bowl, and they lose 3 s of patience.
- **VIP** customers (nights 3+): a golden lantern hat, ×2 tip, 15 % shorter patience, 1 in 8 arrivals.

## Nights & difficulty
| Night | Length | Arrival interval | Target $ | New |
|---|---|---|---|---|
| 1 | 120 s | every 9–11 s | 60 | tutorial prompts on the first two orders |
| 2 | 135 s | every 8–10 s | 95 | chili |
| 3 | 150 s | every 7–9 s | 135 | nori, VIPs |
| 4 | 150 s | every 6–8 s | 160 | — |
| 5 | 165 s | every 5–7 s | 200 | festival rush: the last 45 s arrive every 4–5 s |
- Arrival times and orders come from a **seeded RNG per night** (the same seed each new game, so a night is learnable; show "Night 3 — seed 3" nowhere, it's internal).
- When the clock ends, the night ends once the seated customers are served or leave (no new arrivals).
- **Earnings ≥ target → next night. Below the target → GAME OVER "The market closed early."**

## Upgrades (between nights; spend your **total** earnings $)
| Upgrade | Cost | Effect |
|---|---|---|
| Third pot (buckwheat) | $70 | adds pot 3; from the next night some orders use buckwheat (only after it's bought) |
| Quick burner | $50 | the noodle perfect window starts at 2.5 s (2.5–6.0 s) |
| Lucky cat | $60 | +4 s patience for every customer |
| Wide counter | $90 | a 5th seat (more arrivals: the interval ×0.85) — risky but lucrative |
| Ladle mastery | $40 | broth + topping taps auto-repeat: tapping a customer's order bubble while holding an empty bowl fills **all the broth and toppings** of that order (noodles still manual) |
Each upgrade can be bought once. The shop shows the money left. Upgrades persist for the run only.

## Scoring
- Score = total earnings across nights. Best persisted in localStorage `nightnoodles.best`.
- The end screen shows the nights cleared, bowls served, perfect bowls (perfect noodles + max tip), customers lost and earnings.

## Feel & juice
- Steam particles from pots (white when perfect, grey when overcooked). Bubble pop + a coin arc to the earnings counter on a sale with a cha-ching (two sine blips + noise). A soft gong at night start/end.
- A refused bowl: a little shake. A customer leaving angry: a storm cloud + a low bonk.
- Ambient: a gentle market hum (filtered noise) + a sparse pentatonic plucked melody, with M to mute.
- Palette: night sky #1a1533, lanterns #ff9f43 / #ff6b6b glow, wood counter #8a5a3b, broth shoyu #7a4a26 / miso #c98a3d, noodles wheat #f2d16b / rice #f5f1e6 / buckwheat #9a7b5a, scallion #6fcf6a, egg #ffd34e/white, chili #e94b3c, nori #2f4f3a.

## Screens
- **Title**: the cart under lanterns, the controls (tap stations; keys shown), the best score, "Press any key / tap to start".
- **Night intro** card: "Night 2 · Target $95 · New: chili".
- **HUD**: the night, a clock (a lantern burning down), earnings / target.
- **Between nights**: results + **the upgrade shop** + "Open the cart" button.
- **Pause** (Resume / Restart, touch-dismissible, visibilitychange). Pause and game over sit above every modal (the shop and night cards included).
- **Game over / Festival complete** (after night 5): stats, play again → a full reset.

## Testing seam
`window.__game = { state, score, night, earnings, target, held, seats }`, plus a commented test seam `window.__game.debug = { night(n), money(v), give(upgrade) }`.

## Harness (builder must run; scratchpad, not committed)
Extract the simulation so it runs headless with the per-night seeds. Write a **planner bot** that acts at most once every 0.35 s (a human tap rate), with a 0.25 s reaction delay, and plans by lookahead. It should evaluate candidate next actions (start a pot, fetch a bowl, add broth/topping/noodles, serve) by simulating ≥ 3 s ahead and scoring the expected earnings and lost customers. It buys upgrades with a sensible fixed priority (Quick burner → Third pot → Lucky cat → Ladle mastery → Wide counter when affordable). Over 20 runs (vary only the bot's tie-break seed and the night seed offsets 0–19), report per night: the clear rate, the earnings mean/min, customers lost and perfect bowls. Required:
- Nights 1–3 cleared in ≥ 18/20.
- Night 5 cleared in **6–16 of 20** (hard but possible).
- **Ablation**: the same bot that never buys upgrades clears night 5 in clearly fewer runs (at least 5 fewer), so upgrades matter.
- Report the planner's average action rate (taps/s) to show it isn't superhuman (≤ 2.8 taps/s).
If a target fails, tune targets / arrival intervals / patience, and record the final numbers in the report.

## Acceptance checklist
- [ ] Portrait layout as described with ≥ 44 CSS px targets at 375 px wide.
- [ ] Hand model (one held item), the bowl stack, noodle pots with raw/perfect/overcooked timing, broths, toppings, free assembly order, the bin with a waste fee.
- [ ] Customers with orders, patience rings, mood faces, exact-match serving, mismatch refusal (−3 s), leaving with a penalty, VIPs.
- [ ] 5 nights with the table's numbers (or the harness-tuned values documented in code), seeded arrivals, a target → next night or game over.
- [ ] The upgrade shop with 5 upgrades that work as described.
- [ ] Keyboard shortcuts mirror all actions; overlay priority (game over > pause > shop/cards).
- [ ] Pause/visibility, mute, best persisted, no console errors, smoke passes at desktop + DPR-3 mobile.
- [ ] Harness results in the report (including the ablation and the tap rate).
