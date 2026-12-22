# Pebble Links
slug: pebble-links · genre: mini golf (physics puzzle) · session length: 5–8 min

## Pitch
Nine little mini-golf holes built in a river valley: mossy slopes, sand traps, a beaver dam with a moving log, a teleporting hollow log, and a windmill made of reeds. Each hole is a tiny physics puzzle with a safe par line and a clever trick shot.

## Core loop
Read the hole, pull back to aim, release, and watch the ball roll across slopes and bank off walls. Then try to beat par, or find the hidden hole-in-one line.

## Controls
| Action | Keyboard | Pointer/Touch |
|---|---|---|
| Aim & power | ← → rotate the aim (hold; 90°/s, Shift = 20°/s fine), ↑ ↓ change power (hold) | press anywhere, drag **away** from the shot direction (slingshot); the drag length sets the power |
| Shoot | Space / Enter | release (a drag < 12 px cancels) |
| Look around the hole | — (the camera auto-frames) | — |
| Restart hole (+1 stroke penalty is NOT applied; just resets the hole and the strokes to 0) | R | ↺ button |
| Pause | P / Esc | ❚❚ |
While aiming, show a dotted **guide line** for the first 60 px of the predicted path (straight, ignoring slopes and walls). Don't show the full path: reading the slopes is the skill.

## Screen
- Logical **320 × 480 portrait**, letterboxed, DPR-aware. Each hole fits in one screen (no scrolling) so the whole puzzle is visible. On landscape desktop, center it with side panels showing the scorecard.
- Top-down view with soft drop shadows; walls are raised stone/wood borders.

## Physics (px, px/s; fixed step 1/120 s)
- Ball radius 5. Max shot speed 520 (power 0–100 % maps linearly). Rolling friction: speed decreases by 120 px/s² on grass, 420 on sand, 40 on ice-moss (`slick` tiles). The ball stops when speed < 6.
- **Walls**: segment collision, restitution 0.72, tangential friction ×0.95. Use a swept circle test so a 520 px/s ball never tunnels.
- **Slopes**: polygon zones with a constant acceleration vector (e.g. 90 px/s² downhill). Drawn with contour stripes and small arrows. A ball can stop on a slope only if the slope is < 20 px/s². Otherwise it keeps rolling.
- **Cup**: radius 7. The ball drops in if its center is within 7 px **and** speed < 260. If the speed is higher, it lips out: its velocity is deflected by up to 35° and slowed ×0.7.
- **Water**: the ball sinks (a splash). +1 penalty stroke, and the ball is placed back at its last resting position.
- **Out of bounds**: impossible (walls enclose every hole).
- **Moving hazards**: a moving log (a kinematic segment with a sine motion; when it hits the ball it adds its velocity ×1.0), a rotating windmill (4 blades, the angular speed listed per hole, the blades are segments, the gap at the bottom lets the ball through), bumpers (circles r = 10 with restitution 1.3, capped at 520).
- **Hollow-log teleport**: enter A at speed > 40 → exit at B with the same speed, along the exit direction.
- **Conveyor** (river current strips): a constant push of 70 px/s² along its direction.
- Determinism: physics depends only on the shot angle/power and the global time (for moving hazards). Each hole's moving parts start at phase 0 when the hole starts, and time keeps running while you aim (so you can time shots).

## The 9 holes (hand-built; data in code)
| # | Name | Par | Feature focus |
|---|---|---|---|
| 1 | First Pebble | 2 | flat, one bank shot to teach walls |
| 2 | Mossy Bowl | 2 | the cup in an open bowl: a shelf wall and a bumper block the direct tee line, so you position first, then roll in through the south door; the slopes funnel inward |
| 3 | Sand Spit | 3 | a narrow fairway between sand traps; a bank shot skips the sand |
| 4 | Beaver Dam | 3 | a moving log across the only gap (period 3 s) |
| 5 | Hollow Log | 3 | a teleport from a dead end to a ledge near the cup |
| 6 | Reed Windmill | 3 | windmill blades at 1.2 rad/s guarding a tunnel |
| 7 | River Run | 4 | conveyor currents + water on both sides |
| 8 | Bumper Burrow | 3 | 5 bumpers; a chaotic shortcut vs a safe long way |
| 9 | Top of the Falls | 4 | combines slopes, a log and water; the cup is on a plateau reachable by a ramp |
Total par 27 (Hollow Log was raised from par 2 to 3 and Mossy Bowl lowered from 3 to 2 after human-model testing). A ball still rolling 12 s into a shot is damped to a stop. **Max strokes per hole: par + 4**. After that the ball is placed in the cup with "picked up" (score par + 4).

## Scoring
- A strokes scorecard with the per-hole result vs par (eagle/birdie/par/bogey labels), and the total vs par.
- Persist the best total (fewest strokes) in localStorage `pebblelinks.best` and the per-hole best in `pebblelinks.holes`.
- A hole-in-one celebration: confetti leaves + a chime.

## Feel & juice
- Ball squash on wall hits; a click sound pitched by impact speed. A rolling sound = soft noise whose volume follows speed. Sand puff particles. Water splash rings. The cup rattle sound on a lip-out. A satisfying "plunk" + flag wiggle on a sink.
- Aiming: a power bar along the drag with a color ramp, and slight time slowdown? **No** (time must keep running for hazards). Instead, pulse the guide line.
- Palette: grass #7cc36b / #5ea653 stripes, sand #e8d28a, water #4a9fd8 with lighter ripples, walls #8b6b4a with top highlight #b08d66, slopes shaded with contour lines #4f8f45, ball #ffffff with shadow, flag #e84a5f.

## Screens
- **Title**: name, the hole map thumbnail strip, controls, the best total, "Press any key / tap to start".
- **Hole intro** (1.2 s): "Hole 4 — Beaver Dam · Par 3".
- **HUD**: the hole #, par, strokes, the total vs par; ↺ and ❚❚ buttons (≥ 44 CSS px).
- **Hole complete** card (1.5 s or a tap) with the result label.
- **Final scorecard** (= game over state): all 9 holes, the total, the best; play again → a full reset.
- **Pause**: Resume / Restart round, touch-dismissible, visibilitychange.

## Testing seam
`window.__game = { state, score: totalStrokes, hole, strokes, ball:{x,y,vx,vy} }`, plus a commented test seam `window.__game.debug = { hole(n), shoot(angleDeg, power01) }`.

## Solver (builder must run; scratchpad, not committed)
A headless node solver that runs the real physics step. For each hole:
1. A grid search of the first shot over angle (1° steps) × power (2 % steps) × start time (0, 0.25, … up to one hazard period). Report whether a **hole-in-one** exists and how many (angle, power, time) cells produce it (a "window size").
2. A greedy-plus-search for multi-shot play: from the resting position, the best next shot by distance-to-cup / sink. Report the **minimum strokes** found with a robust line (a line whose ±1° / ±2 % neighbors also succeed in ≥ 60 % of cases), and compare it to par.
Required:
- Every hole is **completable in ≤ par strokes using robust lines**.
- A hole-in-one exists on at least 3 holes, but no hole has a hole-in-one window larger than 2 % of the searched cells (they should be tricks, not defaults).
- No hole can get the ball permanently stuck (test 200 random shots per hole: the ball always comes to rest on a reachable non-hazard position, or in water → reset).
Fix the **layout** if any check fails, not the physics constants.

## Acceptance checklist
- [ ] 9 hand-built holes as listed, each fits one portrait screen, par 27 total.
- [ ] Physics: friction per surface, swept wall collisions (no tunneling), slopes, cup capture/lip-out, water penalty + reset, moving log, windmill, bumpers, teleport, conveyor.
- [ ] Slingshot touch aim + keyboard aim with fine mode; a short guide line only.
- [ ] Max strokes rule, the scorecard, best total + per-hole bests persisted.
- [ ] Hazards keep moving while aiming; deterministic from the hole start.
- [ ] Pause/visibility, mute (M), no console errors, smoke passes at desktop + DPR-3 mobile.
- [ ] Solver results in the report.
