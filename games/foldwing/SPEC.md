# Foldwing
slug: foldwing · genre: side-scrolling gliding adventure · session length: 6–10 min

## Pitch
A paper crane, folded on a windowsill and blown away by a storm, has to glide home to the paper mill across rooftops, a rainforest and a canyon. You never walk: you ride air. Rain soaks your paper and makes you heavy, and lanterns dry you out.

## Core loop
Glide right, read the air (warm updrafts, gusts, rain curtains), spend your few flaps wisely, dip into risky pockets for hidden ink seals, and land on perches to rest and save. Holding altitude is the moment-to-moment game. Choosing which route through each region to take is the adventure.

## Controls
| Action | Keyboard | Pointer/Touch |
|---|---|---|
| Speed up / slow down (hold) | → / D , ← / A | drag horizontally on the left half of the screen (relative to the touch start, ±60 px = full input) |
| Flap (spends 1 flap) | Space / ↑ / W / Z | tap the right half |
| Dive (hold) | ↓ / S / X | hold the right half for > 0.25 s without lifting (a quick tap = flap) |
| Talk / read sign (when "▲" shows over a paper animal on a perch) | ↑ / E while perched | tap the ▲ bubble |
| Pause | P / Esc | ❚❚ button, top-right |
On the first touch, show a faint half-screen divider + icons for 3 s.

## World
- Logical view **480 × 270**; tiles 16 px; letterboxed, DPR-aware.
- **4 regions**, each a hand-built map **220 tiles wide × 34 tall** (2 screens tall), stored as string arrays. The camera follows with look-ahead +60 px in the direction of travel, clamped vertically to the region. You can fly left (backtrack) but not leave the region on the left edge. You exit by flying past the right edge (after a **region gate**: see seals).
- Tile legend suggestion: `#` solid (rooftop/rock/branch—touching it from the side or top = bonk), `P` perch (a ledge 2 tiles wide, the only safe landing), `^` thorns/nails, `~` water, `U` updraft source (chimney/vent/geyser; the updraft column is 2 tiles wide and rises 10 tiles), `<` `>` wind tunnel cells, `R` rain-zone marker column (rain falls from that x range), `O` lantern, `$` ink seal, `.` petal.
- Regions:
  1. **Rooftops** (tutorial → easy): chimneys (updrafts), laundry lines (thin solids), 3 crows. Teaches flap, glide, updraft, perch.
  2. **Rainforest**: canopy above, river below (`~`). Alternating **rain curtains** (width 12–25 tiles) and dry gaps with hanging lanterns. Geysers as updrafts. 4 crows + thorn vines.
  3. **Canyon of Gusts**: tall rock pillars, tunnels with horizontal wind (`>` pushes +70 px/s, `<` −70 px/s), periodic **gusts** (every 6 s a 1.5 s blast pushing up or down 120 px/s across the whole screen, telegraphed 1 s earlier by streaking lines + a whistle). 3 crows + falling pebbles.
  4. **The Mill** (finale, shorter: 120 tiles wide): conveyor-roof updrafts, steam vents that **pulse** (on 2 s / off 2 s), and the open window of the mill = **HOME** (win).
- At the end of regions 1–3 there is a **gate perch** with a paper-tortoise gatekeeper. It needs **≥ 2 of that region's 3 ink seals** (the tortoise says how many). If you have fewer, he sends you back: "Two seals to pass, little crane." The seals are placed off the main line (a high pocket over an updrafts chain, a low dive pass near water, behind a crow nest) so that getting 2 is a mild detour and getting 3 is a real challenge.

## Flight physics (logical px, px/s)
- Hitbox 14 × 8. Horizontal speed `vx` target: neutral 85; holding → 135; holding ← 40 (never below 30 or reverse unless ← held for >0.6 s, which turns the crane around, mirrored: the same rules leftward). Approach the target at 120 px/s².
- **Glide sink**: vy approaches `sink = 28 + 1.1 * soak` (soak 0–100) at 200 px/s². Holding **dive**: sink target 190 and vx target +40 (exchanging height for speed); releasing dive while vy > 120 gives a **swoop**: vy is set to −0.5·vy (a small free climb).
- **Flap**: vy = −165 (instant), 0.25 s cooldown. **Flaps: 3** max; refilled fully on a perch; +1 when passing through a dry lantern's glow (radius 40 px; once per lantern per 5 s). The HUD shows 3 feather pips.
- **Updraft column**: while inside, vy approaches −110 (dry) / −70 (soak > 60) at 300 px/s². Wind tunnels add ±70 to vx. Gusts add ±120 to vy while active.
- **Collisions**: touching solid `#` from any side = **bonk**: −1 crease, bounce back (reflect the velocity component × 0.5) and 0.8 s invulnerable. Thorns/crows: −1 crease. Water: −1 crease + soak to 100 and respawn at the last perch.
- **Landing on a perch**: approach from above with vy > 0 and |vx| < 150 → snap and stand. The crane folds its wings; flaps refill; checkpoint saved; soak drains at 25/s while perched. **Launch** with flap or →.

## Soak & creases
- **Soak 0–100** (HUD: the crane icon darkens + a blue meter). In rain, +11/s; under a lantern's glow (radius 60 px) −35/s; otherwise −5/s. At **100**, sink becomes 138 px/s, so you will go down: soak is a timer you manage, not instant death.
- **Creases (lives): 4.** Bonk/thorn/crow/water costs 1. At 0 → **GAME OVER "Torn"**. Every perch you land on for the first time also restores 1 crease (max 4).
- Respawn after water or a bad fall (going below the region floor) = the last perch, soak 0.

## Creatures
- **Crows**: idle on branches/antennas. When the crane comes within 130 px horizontally and is below them → a 0.5 s telegraph (caw + head-bob), then a dive at the crane's position at that moment at 220 px/s, then they return. Flapping inside 40 px of a diving crow (a "dodge flap") earns +50 style points.
- **Pebbles** (canyon): fall from ledges every 3–5 s with a shadow mark first.
- **Paper friends** (one per region, on perches): a paper frog, fish and mouse who give one line of lore/hints each. Talking is optional.

## Scoring
- Petals `.`: +5 each (~60 per region, laid along good lines so they teach routes).
- Ink seal: +250 each (12 total: 3 per region 1–3; region 4 has 3 bonus seals that only count for score).
- First landing on a perch: +20. Dodge flap: +50. Region clear: +300 + 2 × remaining creases × 50.
- Win bonus: +500. High score persists (localStorage `foldwing.best`). The end screen shows seals x/12, petals, the time and the best.

## Difficulty curve
Region 1 has 2 required flaps between perches, with perches every ~25 tiles. Region 2: rain makes soak management mandatory, with perches every ~35 tiles. Region 3: gusts + wind tunnels, with perches every ~40 tiles. Region 4: short, intense, with vent timing. The main line of each region must be completable **without** using any optional seal detours by a competent player, with at least one perch-to-perch gap per region that needs an updraft.

## Feel & juice
- The crane is drawn as folded triangles (white #f6f3ea with crease lines #c9c1ad). Wings animate on flaps, tuck on dive, spread on glide. When soaked it tints toward #9db4c8 and droops.
- A paper-scrap particle trail at high speed; a ring of air on flap; a splash with droplets; rain as slanted lines with parallax; lanterns with warm glow #ffcf73; an updraft shown as rising shimmer lines + dust motes.
- Shake 3 px on bonk. A hit-stop of 60 ms on a crow hit.
- Sounds (synth): flap = a soft noise burst filtered low→high; glide wind = looping filtered noise whose volume follows speed; petal = pentatonic pluck (rising across a streak); seal = a bell chord; bonk = a paper crumple (short noise + low thump); rain = continuous filtered noise in rain zones; caw = saw blip with pitch bend. Muted until first input; M toggles mute.
- Palettes per region: Rooftops dawn (#f7c6a3 → #9ec9e8, roofs #6c4f63); Rainforest (#2f5d50, #9bc39b, rain #a8c6d8); Canyon (#e6a265, #8a4b3a, sky #f4dcb0); Mill dusk (#3e3a5c, windows #ffcf73).

## Screens
- **Title**: the crane bobbing over the rooftop silhouette, controls for keys + touch, the best score, "Press any key / tap to start".
- **Region card** between regions (1.5 s): "II — The Rainforest", fading.
- **HUD**: creases (crane icons) top-left, flap pips + soak meter under them, seals (x/3 for this region) + score top-right, the pause button.
- **Pause** (Resume/Restart, touch-dismissible; visibilitychange auto-pause). Dialogue/gate messages never cover game over or pause.
- **Game over** ("Torn") and **Win** (the crane flies through the mill window into a stack of paper → "Home."): stats + play again → a full reset to region 1.

## Testing seam
`window.__game = { state, score, region, crane:{x,y,vx,vy,soak,flaps,creases}, seals }`, plus a commented test seam `window.__game.debug = { warp(region, tx, ty), setSoak(v) }`.

## Route check (builder must run it; scratchpad, not committed)
A deterministic node harness that runs the real flight update (extract it so it can run headless, or copy it exactly) with a **planner bot**: a beam search / lookahead over the input set {neutral, fast, slow, flap, dive} in 0.25 s steps, with a horizon of ≥ 2 s, scoring progress to the next perch and survival. For each region it must report:
1. The planner finishes every perch-to-perch leg of the main line without dying in ≥ 18 of 20 seeded runs (seeds vary crow and gust timing phases).
2. Each region has at least 2 seals reachable by the planner when it targets them (report which ones).
3. The number of flaps used per leg (show that no leg needs more than 3 flaps + available lantern refills).
Paste the results. If a leg is impossible for the planner, fix the **map**, not the physics constants.

## Acceptance checklist
- [ ] 4 regions with the listed features; hand-built maps; the camera rules.
- [ ] Flight physics as specified: sink from soak, flap budget, dive/swoop, updrafts, wind tunnels, telegraphed gusts.
- [ ] Perch landing rules, checkpoints, flap refill, a crease restore on first landing.
- [ ] Soak gain/loss from rain/lanterns/perch; water respawn.
- [ ] Crows telegraph then dive; pebbles with shadows; steam vents pulse.
- [ ] The seal gate per region (≥ 2/3); the gatekeeper's message; you can't exit the region without it.
- [ ] Scoring, region clear bonus, best persisted; win and game-over screens with a full reset.
- [ ] Touch: left-half drag for speed, right-half tap flap / hold dive; works with multi-touch.
- [ ] Pause/visibility, mute, no console errors, smoke passes at desktop + DPR-3 mobile.
- [ ] Planner route-check results in the report.
