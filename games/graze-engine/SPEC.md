# Graze Engine
slug: graze-engine · genre: vertical shoot-'em-up (bullet graze) · session length: 6–10 min

## Pitch
A tiny courier ship flies through a storm of enemy fire. Flying *close* to bullets heats your engine, and a hot engine lets you trigger **Overdrive**: every bullet on screen turns into score shards and your gun becomes a piercing beam. Playing safe is weak. Brushing past death is how you win.

## Core loop
Dodge with a tiny hitbox, deliberately skim bullets to build Heat, then cash it in at the moment the screen is most crowded. That clears the danger and pays the most points at the same time.

## Controls
| Action | Keyboard | Pointer/Touch |
|---|---|---|
| Move | arrows / WASD (hold) | drag anywhere: the ship moves by the same delta as the finger (relative), sitting 40 px above the touch point |
| Fire | Z / J / Space (hold; or toggle auto-fire with F) | always on while a finger is down |
| Focus (slow move, shows hitbox) | Shift / K (hold) | a second finger anywhere |
| Overdrive | X / L | the ⚡ button, bottom-right (≥ 64 CSS px), enabled when Heat = 100 |
| Pause | P / Esc | ❚❚ top-right |

## Screen & world
- Logical playfield: **270 × 480 portrait**, letterboxed to fit with a DPR-aware backing store. On wide screens, side panels show the HUD (the score, the best score, a vertical Heat gauge and lives) outside the playfield. On narrow screens the HUD overlays the top 24 px of the playfield.
- A scrolling starfield in 3 parallax layers, with storm-cloud bands per stage.

## Player
- Ship sprite about 16×18. **Hitbox: a 3 px-radius circle** at the center, drawn as a white dot with a ring while focused.
- Speed 190 px/s, or 85 px/s while focused. Clamped inside the playfield (8 px margin).
- Shot: 2 parallel bolts every 0.07 s, 520 px/s, 1 damage each. While focused, the bolts converge to the center (narrow, the same DPS).
- **Lives: 3.** A hit clears all bullets within 80 px (a mercy pop), gives 2.0 s of invulnerability (blinking) and costs a life plus 25 Heat. A 1-up at 150 000 and at 400 000 points. 0 lives → game over.

## Graze & Heat
- **Graze**: each bullet can graze once. A graze happens when its center passes within **14 px** of the player's center without a hit. Each graze: **+4 Heat**, +50 points, a spark, a short tick sound. Grazing while focused gives +5 Heat (the risk is slower movement).
- Heat 0–100. It decays at 3/s if you haven't grazed for 2 s.
- **Overdrive** (needs Heat 100):
  - Every enemy bullet on screen becomes a gold **shard** that flies to the player (+100 each, with a multiplier ×(1 + 0.1·bullets) capped at ×4).
  - For 3.0 s the gun becomes a piercing beam 18 px wide that does 8 damage/s to everything in its column, plus the normal shots.
  - 0.5 s of invulnerability at the start.
  - Heat resets to 0.

## Enemies (HP, behavior)
| Name | HP | Movement | Fire |
|---|---|---|---|
| Dart | 3 | dives in a straight line, or a sine | 1 aimed bullet at 160 px/s, once |
| Spinner | 12 | drifts down at 30 px/s | an 8-way ring every 1.2 s, rotating 11° each volley, 110 px/s |
| Lancer | 20 | slides in from the side, stops, holds | a 3-shot aimed fan (±12°) every 1.5 s, 190 px/s |
| Weaver | 30 | hovers at the top third | a 2-arm spiral, 12 bullets/s, 120 px/s, for 3 s, then pauses for 2 s |
| Mine | 6 | drifts | on death or after 4 s bursts into a 12-ring, 90 px/s |
Enemy bullets are bright and color-coded: aimed = #ff5d73, rings = #ffd166, spiral = #7ae7ff. Each has a dark outline so it stays readable over any background.

## Stages (hand-authored wave scripts)
- **5 stages**, each about **75 s** of scripted waves plus a **boss**. Waves are data: `[t, type, x, pattern, count, spacing]`, deterministic (no RNG except small cosmetic jitter).
- Stage difficulty multipliers: bullet speed ×1.0 / 1.08 / 1.16 / 1.24 / 1.32; volley rate ×1.0 / 1.1 / 1.2 / 1.3 / 1.4.
- **Bosses** (HP bar at the top; 3 phases each at 66 % / 33 % HP; between phases the bullets cancel into shards):
  1. **Sentinel** (HP 400): aimed fans, then rings, then both.
  2. **Loom** (HP 550): crossing spirals.
  3. **Gale Hydra** (HP 700): 3 turret heads that each die separately, then a core.
  4. **Prism** (HP 850): a laser telegraph line (0.8 s warning) plus rings.
  5. **The Engine** (HP 1100): a mix of all of the above. Phase 3 is a dense rotating flower pattern that rewards Overdrive.
- Stage clear bonus: 10 000 × stage + 1 000 × lives + the remaining Heat × 50.

## Scoring
Enemy kill = HP × 100. Graze = 50. Shards as above. The best score persists in localStorage `grazeengine.best`. A score multiplier HUD line shows the current shard multiplier during Overdrive.

## Difficulty targets (must be shown with the harness)
- Stage 1 is gentle: a careful non-grazing player clears it without dying.
- Grazing must be clearly worth it. Your scoring planner bot should score ≥ 1.6× what a "safe" bot (one that keeps ≥ 30 px from every bullet) scores on stages 1–3.
- Overdrive must matter on boss 5 phase 3. The planner without Overdrive loses lives there much more often than with it.

## Feel & juice
- A hit-stop of 50 ms on the player being hit. Screen shake of 3 px on boss phase changes and 6 px on boss death.
- Enemy death: a pixel burst plus a ring. Graze spark: tiny white streaks plus a pitched tick (higher with each graze in a 0.5 s chain).
- Overdrive: the screen flashes white for 1 frame, all bullets morph into gold shards with a "whoosh" and a rising arpeggio, and the beam hums.
- Sounds (WebAudio synth): shot = a quiet square click (−24 dB so it doesn't fatigue); explosion = filtered noise; boss warning siren = sine sweeps; a 1-up jingle. An optional simple synth bass loop per stage, with M to mute.
- Palette: space #0b0820 → #1d1448, storm bands #3a2b6b, player #e8f7ff with a cyan engine #4ff0ff, Heat gauge cold #3a6bff → hot #ff7a1a.

## Screens
- **Title**: name, ship, a controls list (keys + touch), the best score, "Press any key / tap to start".
- **Stage card**: "STAGE 2 — Loom" for 1.5 s. A **WARNING** banner before each boss.
- **Pause**: Resume / Restart, touch-dismissible, auto-pause on visibilitychange.
- **Game over / All clear**: the score, the best, the stage reached, grazes total, Overdrives used; play again → a full reset.
- **Continue**: none (an arcade-style single credit).

## Testing seam
`window.__game = { state, score, stage, lives, heat, bossHP, bullets: count }`, plus a commented test seam `window.__game.debug = { stage(n), boss(), invuln(on), setHeat(v) }`.

## Harness (builder must run; scratchpad, not committed)
Extract the update step so it runs headless on the deterministic stage scripts. Three bots:
1. **Planner**: each 1/30 s, a beam search over 9 move directions × focus on/off with a ≥ 0.5 s lookahead on the real bullet simulation. It maximizes survival first, then graze/score. It uses Overdrive when Heat = 100 and either bullets on screen > 40 or a hit is predicted within 0.3 s.
2. **Safe bot**: the same planner, but it penalizes being within 30 px of any bullet and never uses Overdrive.
3. **Planner without Overdrive.**
Over 20 seeds (seed only cosmetic jitter + the start x position ±20 px), report per stage: the clear rate, lives lost, grazes, score. It must show:
- Planner: stage 1 cleared with 0 lives lost in ≥ 18/20.
- Planner: reaches boss 5 in ≥ 10/20.
- Planner score ≥ 1.6 × safe-bot score over stages 1–3.
- Boss 5 phase 3: lives lost by the no-Overdrive planner > with-Overdrive planner.
If a target fails, change wave scripts / pattern densities, not the player hitbox or speeds.

## Acceptance checklist
- [ ] Portrait playfield, letterboxed, HUD panels on wide screens and an overlay on narrow screens.
- [ ] 3 px hitbox, focus mode shows it, speeds as listed.
- [ ] Graze detection once per bullet, Heat gain/decay, Overdrive converts bullets → shards with a multiplier, beam 3 s.
- [ ] 5 enemy types, 5 hand-authored stages with bosses (3 phases, phase-change bullet cancel).
- [ ] Lives, mercy pop, invulnerability, 1-ups, game over / all clear, best persisted.
- [ ] Touch: relative drag, auto-fire, a second finger for focus, the ⚡ button; multi-touch works.
- [ ] Pause/visibility, mute, no console errors, smoke passes at desktop + DPR-3 mobile.
- [ ] Harness results in the report.
