# Bramble Post
slug: bramble-post · genre: side-scrolling adventure (item-gated exploration) · session length: 8–12 min

## Pitch
You are Bramble, a hedgehog courier with one day to deliver the village post. Every delivery hands you something new: a lantern, spring boots, a rusty key. Each one opens a part of a hand-built valley you could see but couldn't reach before.

## Core loop
Talk to someone, take the parcel, cross the valley (run, jump, roll through cracked walls, dodge wasps), deliver it, get a new tool, and go back to the spot that blocked you. Every few seconds there is a small platforming beat. Every 1–2 minutes the world opens a little more.

## Controls
| Action | Keyboard | Pointer/Touch |
|---|---|---|
| Move | ← → / A D (hold) | on-screen ◀ ▶ buttons, bottom-left |
| Jump (hold for higher, tap again in air = double jump once Boots) | Space / ↑ / W / Z | Ⓐ button, bottom-right |
| Roll | ↓ / S / X / Shift | Ⓑ button, left of Ⓐ |
| Talk / deliver / enter door | ↑ / W / E when the prompt "▲" floats over an NPC/door (↑ talks instead of jumping only when a prompt is shown) | tap the floating ▲ bubble |
| Advance dialogue | any action key | tap anywhere |
| Pause | P / Esc | ❚❚ button, top-right |
Touch buttons appear only after the first touch input. They are ≥ 56 CSS px, semi-transparent, and support multi-touch (move + jump together).

## World & camera
- Logical view: **480 × 270**, tiles **16 px** (30 × ~17 tiles visible), letterboxed to fit with DPR-aware backing store.
- The world is ONE continuous map, **250 tiles wide × 34 tall** (two screens tall in places: the lighthouse and the owl tree). It is stored as an array of strings in the code. Camera follows the player with a dead-zone (±40 px x, ±30 px y), clamped to the world bounds, smooth lerp 0.15.
- Tile legend (suggested): `#` ground, `=` one-way wooden platform, `%` cracked wall (roll breaks it), `^` thorns, `~` water (deep, harmful), `D` door, `M` mailbox checkpoint, `*` stamp collectible, `L` ladder (inside the lighthouse; ↑/↓ climbs at 70 px/s).
- Parallax background: 3 layers (sky gradient + far hills 0.2× + near trees 0.5×). The palette shifts from morning to golden to dusk as the day timer runs down.

### Zones (left → right, tile x ranges)
1. **Village (0–50)**: the Post Office (start; Postmaster Thistle) and the Bakery (Baker Nell, x≈40). Flat and safe, teaches walking and jumping. One cracked wall teaches roll (a stamp behind it).
2. **Meadow (50–105)**: gentle hills, 2 wasps, a stream with stepping stones. **The Owl Oak at x≈85** has Owl Hettie's nest at a ledge **7 tiles** above the nearest standing ground. It is reachable only with a double jump, via a 2-step platform chain (jump 4 tiles → double jump to reach the 7-tile ledge). The Oak must look reachable but out of reach.
3. **Old Mill (105–145)**: Miller Crumb at the waterwheel, x≈125. Cracked walls, one-way platforms, wasps, thorns. A low tunnel (1 tile tall) that only rolling fits through.
4. **Fern Cave (145–195)**: underground. The entrance is a door `D` at x≈147. **Without the Lantern**, pressing ↑ at the door shows "It's pitch black in there. I need a light." and you don't enter. With it, you go into a dark cave section (it can be the lower half of the map). The darkness overlay uses a radial light around the player (radius 110 px) plus glowing mushrooms. 3 bats (sine flyers) and thorns. Mole Burrows lives at x≈185 at the bottom.
5. **Hill & Lighthouse (195–250)**: a steep hill climb using double-jump ledges, then the Lighthouse door (locked; it needs the Rusty Key). The inside is a vertical ladder/platform tower about 28 tiles tall. Keeper Gale is at the top.
Mailbox checkpoints `M`: at least one per zone (≥ 6 total), including one just inside the cave and one at the lighthouse base. Touching one saves the checkpoint with a small flag flip + chime.

## Quest chain (exact)
The inventory HUD shows the letters held and the tools owned.
1. Talk to **Postmaster Thistle** (start) → receive 3 letters: *for Nell*, *for Crumb*, *for Hettie*.
2. Deliver to **Nell** (Bakery) → she gives you the **Lantern** + a *parcel for Burrows*.
3. Deliver to **Crumb** (Mill) → he gives you the **Spring Boots** (double jump).
4. With Boots, reach **Hettie** (Owl Oak) → deliver → she gives you a *letter for Gale*.
5. With the Lantern, enter the cave → deliver the parcel to **Burrows** → he gives you the **Rusty Key**.
6. With the Key, open the Lighthouse, climb, and deliver to **Gale** → she lights the lamp → **WIN** (a beam sweeps across the whole valley, with a short camera pan back).
Deliveries 2 and 3 can happen in either order. Talking to someone without anything for them gives a flavor line that hints at the next goal (e.g. Gale's door: "Locked tight. Burrows used to keep the spare key…"). Each NPC has 2–3 lines of warm, short dialogue; the text box sits at the bottom with a typewriter effect (40 chars/s, any key skips to the end).

## Player physics (logical px)
- Hitbox 12 × 14. Walk accel 900 px/s², max speed 95 px/s, ground friction 1100 px/s², air control 70 %.
- Gravity 800 px/s²; jump velocity −275 → ≈ 47 px apex (**~3 tiles**). Variable jump: releasing early while rising multiplies vy by 0.45. Max fall speed 320.
- **Double jump** (Boots only): one extra jump of −255 (≈ 40 px) while airborne, refreshed on landing; it makes a puff ring. With Boots, max reach ≈ 6–7 tiles upward. The level must respect this: required single-jump ledges ≤ 3 tiles; required double-jump ledges ≤ 6 tiles above the take-off ground (the Owl Oak chain uses an intermediate platform).
- Coyote time 0.10 s, jump buffer 0.12 s.
- **Roll**: from the ground, 0.55 s at 170 px/s in the facing direction. Hitbox 12 × 8 (fits 1-tile gaps). Cooldown 0.35 s. It breaks `%` cracked walls on contact (debris particles, crunch sound) and stuns wasps/bats it hits for 3 s (they fall/drop and drift). Rolling off a ledge keeps momentum. If a roll ends under a 1-tile ceiling, the player stays curled and crawls at 50 px/s until there is room to stand (no getting stuck in the ceiling).
- Ladders: ↑/↓ while overlapping one grabs it (no gravity, 70 px/s); jumping off one is allowed.

## Hazards, health & day timer
- **Hearts: 3**. Touching a wasp/bat/thorn costs 1 heart, knocks you back (vx ±140, vy −180) and gives 1.0 s of invulnerability (flashing). **Water** `~`: costs 1 heart and respawns you at the last checkpoint.
- At 0 hearts: a faint "poof", you respawn at the last mailbox with 3 hearts, the inventory is kept, and the score drops by 50 (floored at 0). Everything you broke stays broken.
- **Wasps**: patrol ±48 px horizontally at 40 px/s with a sine bob. **Bats** (cave only): figure-eight, 60 px/s.
- **Day timer**: **12:00 real minutes** shown as a small sun moving across a HUD arc (not raw seconds). At 0 → **GAME OVER "The sun has set"** (a lose state with the score). Expected completion time for a first-timer: 7–10 min. A first-timer who explores should finish with 2–4 minutes left.
- **Hearts pickups**: 4 berries placed in the world (+1 heart, max 3); they respawn when you respawn.

## Scoring
- Delivery: +200 each (5 deliveries).
- Stamps `*`: **20 hidden stamps**, +25 each. They are behind cracked walls, up high, and in side pockets of the cave. At least 6 need Boots and 4 need the Lantern area.
- Time bonus on WIN: +2 per remaining second.
- High score persists (localStorage `bramblepost.best`). The win screen shows the stamps found (x/20), the time, the score and the best.

## Feel & juice
- Squash/stretch on jump and land; dust puffs on land and turnarounds; roll leaves a short dotted trail.
- Hit = 4 px shake for 0.15 s + red flash vignette. Delivery = a letter flies from the player to the NPC with a sparkle burst + a 3-note rising chime (WebAudio triangle C5-E5-G5). A tool get = a "holding it up" pose, a 1 s banner "Got the Lantern!", and a fanfare.
- Sounds (synth): jump (square blip 440→660 Hz, 80 ms), double jump (higher), roll (noise whoosh), crack (noise burst + low thud), stamp (sine ding 1320 Hz), hurt (saw 220→110 Hz), checkpoint (two-note ding). Optional soft ambient pad changes per zone; muted until first input; M toggles mute.
- Palette: morning sky #9fd8ef → dusk #f29e6b → #4b3a6e; ground #6b8f47 / #4e6b33 soil #7a5638; hedgehog body #8a5a3b, spines #4a2f20, satchel #c9423b; cave #1d1b2a with mushrooms #7ef0c8.
- Characters are drawn with canvas shapes (round body, spine zig-zag, small eyes). Each NPC has a distinct silhouette/color: badger postmaster, rabbit baker, mouse miller, owl, mole, heron keeper.

## Screens
- **Title**: name, a hedgehog bobbing, a control list (keys + "touch buttons appear when you tap"), the best score, "Press any key / tap to start".
- **HUD** (top): hearts left, the sun-arc timer centered, letters/tools icons + stamps x/20 right, the pause button.
- **Pause**: "Paused" + Resume / Restart buttons (touch-dismissible). Auto-pause on visibilitychange. Dialogue boxes must sit below pause/game-over in priority; the day timer is frozen while dialogue is open (dialogue is not a free pause—movement is locked during it).
- **Game over** (sunset) and **Win**: stats + "Play again" (key or tap) → a full reset (map restored, cracked walls restored, timer reset).

## Testing seam
`window.__game = { state, score, player:{x,y}, inventory, zone, timeLeft }`, kept up to date. Also `window.__game.debug = { teleport(tx,ty), give(item) }` with a code comment saying it's a test seam (used by the reviewer to verify gates without replaying the whole game).

## Route check (builder must do this; not committed)
Write a node script in the scratchpad that loads the map strings from index.html and does a BFS over standable tiles using the movement envelope (single jump: up 3 tiles, across ≤ 4 tiles; double jump: up 6, across ≤ 6; roll: through `%` and 1-tile-tall gaps; one-way platforms passable from below). Report:
1. Without Boots: Owl Hettie's ledge, the hill ledges and every "Boots" stamp are **unreachable**; Nell, Crumb and the cave door are reachable.
2. With Boots: Hettie, the hill and the lighthouse door are reachable.
3. Cave interior + Burrows reachable once entered; the lighthouse top (Gale) reachable from inside with Boots.
4. All 20 stamps are reachable once all tools are held.
5. No checkpoint respawn lands on a spot you can't get out of (each `M` can reach the start or the next zone).
Paste the results in your report.

## Acceptance checklist
- [ ] One map, 250×34 tiles, 5 zones in the order and positions above; camera clamps; parallax.
- [ ] Physics numbers as specified; coyote + buffer; variable jump; the double jump works only with Boots.
- [ ] Roll breaks `%`, fits 1-tile tunnels, never leaves the player stuck in a ceiling.
- [ ] The quest chain works in the exact order; hard gates (Lantern door, Boots heights, Key door) cannot be skipped (verified by route-check output).
- [ ] Dialogue typewriter, any-key skip, touch-advance; the timer is frozen in dialogue.
- [ ] Hearts/respawn at a mailbox; the −50 penalty; water respawns.
- [ ] Sunset = game over; delivering to Gale = win; both show stats and restart fully.
- [ ] 20 stamps, score + best persisted.
- [ ] Cave darkness with a lantern light radius; mushrooms glow.
- [ ] Touch buttons multi-touch, shown only after touch; the ▲ talk bubble is tappable.
- [ ] Pause/visibility, mute, no console errors, smoke passes at desktop + DPR-3 mobile.
