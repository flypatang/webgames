# Deepwell
slug: deepwell · genre: side-scrolling underwater exploration adventure · session length: 8–12 min

## Pitch
A lone diver explores a drowned temple that stretches east and down into the dark. You can only see what your lamp touches. A sonar **ping** paints the walls for a moment, but it also wakes the things that hunt by sound. Find the three tablets, open the sealed heart of the temple, and bring the Heart back to your diving bell.

## Core loop
Swim into the dark with a small lamp, ping to read the shape of the cave, decide whether that ping is worth the attention it draws, grab relics, watch your oxygen, and get back to an air pocket or a bell station. Bring relics back to a bell to **bank** them. Unbanked relics are lost if you drown (but you can recover them once).

## Controls
| Action | Keyboard | Pointer/Touch |
|---|---|---|
| Swim (8-directional, hold) | arrows / WASD | virtual stick: touch-drag anywhere on the left 60 % of the screen (the stick appears where you touch, radius 50 px) |
| Ping | Space / Z | the ◉ button, bottom-right (≥ 64 px) |
| Kick (short burst) | Shift / X | the » button above ◉ |
| Interact (bell, gate, tablet altar) | E / Enter when "▲" shows | tap the ▲ bubble |
| Pause | P / Esc | ❚❚ top-right |

## World
- Logical view **480 × 270**, tiles 16 px, letterboxed, DPR-aware.
- One hand-built map, **200 tiles wide × 90 tall**, stored as string arrays. The temple descends as it goes east: **The Shallows** (x 0–50, y 0–30) → **The Colonnade** (x 40–110, y 15–55) → **The Drowned Library** (x 100–160, y 40–80) → **The Heart Chamber** (x 160–200, y 60–90). The surface (y < 2) exists only above the Shallows; it's where the starting bell hangs.
- Legend suggestion: `#` rock, `B` brick (rendered differently), `A` air pocket (a ceiling bubble area: inside it, O₂ refills), `S` bell station (a hanging bell: bank relics, refill O₂, checkpoint), `G1/G2/G3` sealed gates, `T` tablet altar, `r` relic, `H` Heart altar, `v` current vent (pushes in the indicated direction at 90 px/s), `k` kelp (decor + slows to 60 %), `J` jellyfish spawn, `F` angler spawn.
- **Bell stations** `S`: the start bell (Shallows surface), plus 1 in the Colonnade, 1 in the Library and 1 just outside the Heart Chamber (4 total). The deeper bells are **unlocked (lowered on a chain)** when you first reach them from below; before that they're shown as a hanging rope that you can't use.
- **Gates**: G1 (end of the Colonnade → Library) opens with **Tablet I**; G2 (Library → lower Library) with **Tablet II**; G3 (the Heart Chamber door) needs **all three tablets**. Tablet I is in the Colonnade, II in the upper Library, III in the lower Library. A gate shows 1–3 glyph slots that light up as you insert tablets (interact).
- **Darkness**: everything outside the diver's lamp cone is black. The lamp is a 70° cone with a 120 px range in the facing/swim direction + a 36 px soft circle around the diver. Air pockets, bells and relics glow faintly (always visible within 200 px). Bioluminescent plankton drifts in the Library.

## Diver physics (px, px/s)
- Hitbox 18 × 10 (horizontal) — rotate the sprite toward the swim direction, but keep the hitbox axis-aligned and fixed in size.
- Accel 320, max speed 105, water drag (velocity × 0.92 per 1/60 s when not pushing), slight buoyancy (−12 px/s²) when idle.
- **Kick**: an impulse to 200 px/s in the input direction, 1.2 s cooldown, costs 2 s of O₂. Kelp halves the max speed.
- Wall collision is a slide (no damage). Currents add their vector.

## Oxygen & lives
- **O₂: 75 s** (a HUD gauge: green > 40 %, amber > 20 %, red + a heartbeat sound below 20 %). It drains 1/s. It **refills at 25/s** inside an air pocket or at a bell. Bubbles rise from the diver's helmet every 1.2 s (decor).
- O₂ 0 → **drown**. **Tanks (lives): 3**. On drowning you lose 1 tank and respawn at the last bell you used, full O₂. Unbanked relics drop in a glowing **satchel** where you drowned; touching it returns them. If you drown again before you reach it, they're gone. At 0 tanks → **GAME OVER "Lost to the deep"**.
- Damage doesn't exist separately; hazards cost **oxygen**:
  - **Jellyfish**: drift on slow sine paths. Contact = −10 s O₂ + a 0.6 s stun (no control, the diver spins) + knockback 120.
  - **Anglerfish**: sleep at their spawn (lure light only). They **wake on a ping within 260 px** (or if you touch their lure light, radius 30). Awake, they swim to the **ping's origin point** (not your current position) at 80 px/s; once there they search in a 120 px radius for 4 s. If they see the diver within 90 px (lamp-lit or not), they chase at 115 px/s for up to 5 s (the diver's max is 105, so a kick or breaking line of sight is how you escape) and then lose interest and swim back home at 50 px/s. A bite = −20 s O₂ + knockback 180 + 1 s invulnerability. 8 anglers in total, none in the Shallows.
  - **Collapse ceilings** (Library): a crack telegraph 1 s, then rubble falls for 0.6 s (−8 s O₂ on hit).

## Ping
- Space: an expanding ring from the diver, 0 → 320 px at 420 px/s. Every wall tile, relic, creature and air pocket the ring crosses is drawn as a **cyan outline** that fades over 3.0 s. Cooldown **2.0 s**.
- A **ping** wakes anglers within 260 px of the origin (see above): the tension of the game. HUD shows a small "noise" ripple icon when an angler is hunting.
- Ping is not required to finish (the lamp alone works), but the map is designed so that without pinging, navigation is slow and some side passages are easy to miss.

## Relics & scoring
- **Relics `r`: 15** (coins, masks, idols—drawn as varied small gold shapes). Each is worth +100 **when banked** at a bell (a satchel counter shows unbanked relics). A banking animation sends each relic as a sparkle into the bell with a rising pluck per item.
- Tablets: +300 each when inserted into a gate. Heart: +1000 when returned.
- **WIN**: take the Heart from the altar `H` (it lights the whole screen briefly; then **the temple starts to rumble**: currents strengthen by 30 % and collapse ceilings trigger more often on the way back). Reach **any** bell station with the Heart. The win bonus is +5 × remaining O₂ seconds + 500 × remaining tanks.
- High score `deepwell.best` persists. The end screen shows the relics banked x/15, tablets x/3, the time and the best.

## Difficulty curve
- Shallows: light from the surface (the lamp radius ×2 here), jellyfish only, 2 air pockets, a tutorial sign ("Ping to see. Pings wake hunters.") on the first relic.
- Colonnade: 2 anglers, first currents, distance between air sources ≤ 45 s of swimming at max speed along the main path.
- Library: 4 anglers, collapse ceilings, kelp, plankton. Distance between air sources ≤ 40 s along the main path.
- Heart Chamber: 2 anglers patrolling (awake from the start but slow, 60 px/s), strong currents, a 1-pocket gauntlet. The way back to the Library bell must be doable with ≥ 15 s of O₂ to spare at max speed from the Heart.

## Feel & juice
- The water color deepens with depth: #2c7a8c (Shallows) → #123a4f → #081a2a → #04070f. A caustic light shimmer near the surface. Particles drift slowly (motes).
- The diver: a brass helmet #c8a24a with a glowing window #ffe9a8, suit #3b4a5a; flippers flutter on swim.
- The ping ring: a crisp cyan #7ef9ff circle with a soft afterglow; revealed outlines in cyan.
- Anglers: dark silhouettes with a bobbing lure #b6ff6a; when awake the lure turns red #ff5a4a.
- Screen shake 4 px on a bite; a muffled low-pass on all sounds while stunned.
- Sounds (synth): the ping = a sine 1200 Hz → 600 Hz with feedback delay (an echo, 3 repeats); bubble = a sine blip; relic = a soft bell; bank = a rising pluck sequence; angler waking = a low growl (saw 60 Hz with LFO); bite = noise crunch; low-O₂ heartbeat = 2 low thumps; a constant underwater ambience (low-passed brown noise). Muted until first input; M toggles mute.

## Screens
- **Title**: the bell hanging over dark water, the diver sinking past it, the controls (keys + touch), the best score, "Press any key / tap to start".
- **HUD**: the O₂ gauge (top-left, big and readable), tanks, unbanked satchel count, relics banked x/15, tablets icons, the pause button. An area name banner when entering a new area.
- **Pause** (Resume/Restart; touch-dismissible; visibilitychange). Interaction prompts never cover pause/game over.
- **Game over** and **Win** screens with stats + play again → a full reset (relics, gates, bells, creatures).

## Testing seam
`window.__game = { state, score, diver:{x,y,o2}, tanks, banked, carried, tablets, hasHeart, area }`, plus a commented test seam `window.__game.debug = { teleport(tx,ty), give(item), setO2(v) }`.

## Route & air check (builder must run it; scratchpad, not committed)
A node script over the map strings:
1. A BFS (diver hitbox 18×10 → treat passable as a 2×1-tile clearance, or check pixel boxes) from the start to every relic, tablet, gate, bell, and the Heart, given the gates as blocked until their tablets are held. Show that each tablet is reachable **before** the gate that needs it (no deadlock), and that all 15 relics are reachable in the end.
2. An **air budget**: for the main path between consecutive air sources (pockets/bells), compute the path length (BFS tile distance × 16) / 105 px/s and report the O₂ seconds needed. All must be ≤ 45 (Colonnade) / ≤ 40 (Library) / and Heart → nearest bell ≤ 60 (75 − 15 margin). Report any side relic that needs a longer round trip from the nearest air (allowed but must be ≤ 70 s round trip; report them as "risky").
Paste the results. Fix the **map** if something fails.

## Acceptance checklist
- [ ] One 200×90 map with 4 areas descending east; the darkness + lamp cone; glowing pockets/bells/relics.
- [ ] Swim physics, kick, drag, buoyancy, currents, kelp.
- [ ] O₂ drain/refill, the color gauge, the heartbeat; drowning → tank loss, the satchel drop & recover rule.
- [ ] Ping ring reveal with a 3 s fade; the 2 s cooldown; anglers wake on pings, go to the ping origin, search, chase, give up.
- [ ] Jellyfish sting/stun; collapse ceilings with telegraph.
- [ ] Bells: banking, checkpoint, deeper bells unlocked on reaching them.
- [ ] Gates with tablets (G3 needs all 3); the Heart escape (rumble) → win at any bell.
- [ ] Scoring (banked only), best persisted, win/game-over screens, full reset.
- [ ] Touch: a floating stick on the left 60 %, ping + kick buttons, the ▲ interact bubble; multi-touch.
- [ ] Pause/visibility, mute, no console errors, smoke passes at desktop + DPR-3 mobile.
- [ ] Route & air check results in the report.
