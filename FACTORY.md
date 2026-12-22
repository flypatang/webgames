# Game Factory — Pipeline & Standards

## Roles (model split is mandatory)
| Stage | Who | Model |
|---|---|---|
| Concept, design spec, orchestration, final accept | Orchestrator | Opus |
| All code implementation and fixes | `game-builder` | Haiku |
| Code review + play-test verdict | `game-reviewer` | Sonnet |

The orchestrator never writes game code. The reviewer never edits files.

## Pipeline per game
1. **Concept**: the orchestrator picks an original concept that is not already in `IDEAS.md` (varied genres; no clones of existing branded games).
2. **Spec**: the orchestrator writes `games/<slug>/SPEC.md` from `templates/SPEC_TEMPLATE.md`.
3. **Build**: the Haiku builder implements `games/<slug>/index.html` and runs `node tools/smoke.js games/<slug>` until it passes.
4. **Review**: the Sonnet reviewer reads the spec and code, runs the smoke test, and returns `PASS` or `FAIL` with a numbered fix list.
5. **Fix loop**: on FAIL, the Haiku builder applies the fix list, then step 4 runs again. Stop after 3 rounds and escalate to the orchestrator.
6. **Ship**: the orchestrator updates `IDEAS.md`, regenerates the gallery from committed files only (run `node tools/gallery.js` in a clean `git worktree` of HEAD, so in-progress games are not listed) and commits `game: <slug> — <title>`.

## Technical standards (every game)
- One self-contained `index.html`: vanilla JS + `<canvas>`, inline CSS/JS, **no external requests** (no CDNs, fonts, images). Art is procedural or drawn shapes; sound uses WebAudio synthesis (muted until the first user input).
- States: title screen → playing → game over → restart, with no page reload needed.
- Controls: keyboard **and** pointer/touch. Show the controls on the title screen.
- Canvas scales to the window (letterboxed and DPR-aware: the CSS size = the viewport fit, the backing store = CSS × devicePixelRatio), and the game stays playable at 375px wide on a DPR-3 phone. The smoke test checks this.
- A fixed-timestep update (or a dt clamped to ≤ 50ms) so a tab switch doesn't break the physics.
- Persist a high score in `localStorage` (inside try/catch).
- Pause on `P`/`Esc` and on `visibilitychange`.
- Overlay priority: game over > pause > any other modal. Every modal must be dismissible by touch, and death/pause must never be hidden behind another modal.
- Movement keys support key-repeat (throttled) where holding a direction makes sense.
- Zero console errors. `requestAnimationFrame` for the game loop and rendering (the only allowed exception is a short `setInterval` WebAudio lookahead scheduler).
- Expose `window.__game = { state, score }` (kept updated) so the smoke test can observe it.
- Target size is under 1500 lines; readable, with sections commented.

- Balance claims need evidence: a seeded, deterministic harness (call the update function directly with a seeded RNG) and ≥ 20 runs per configuration. A handful of real-time bot runs proves nothing. Before blaming the game, check whether a bot's strategy is just weak: prefer a competent planner (search/lookahead on the deterministic sim, used as an upper bound) over a simple heuristic, and never retune the game to fit a weak bot.

- Hand-built levels need proof that their features matter. Run a feature-ablation check with the planner: remove each signature mechanic (updrafts, lanterns, vents, air pockets, …) and show that at least one main-path leg breaks or gets clearly harder. A mechanic the planner ignores is decoration. Measure path lengths with a real pathfinder (Dijkstra over passable tiles), not straight-line estimates. Check the margin, too: if the planner only passes with a huge search budget, add slack for humans. The level must still fail when that feature is removed.
- Item-gated maps also need a reachability check with real jump arcs (simulated from the game's constants), plus a touch-only playthrough of every required traversal (ladders, drop-throughs).

- Tune difficulty against a **human-model bot**, not the planner. Use the same planner with a reaction delay, a short lookahead, a tap/aim rate cap and input noise (aim/power/timing jitter, mis-taps). The full planner is only an upper bound: a skilled player's ceiling. Tuning to a planner's 50 % clear rate makes a game nearly impossible for people.
- Scoring planners must actually pursue the scoring mechanic. Check that beam pruning or shaping terms don't hide it. A "mechanic doesn't pay" result can be a bot defect, and the reviewer should test a variant that hunts the mechanic before the game is changed.
- Harness results must be written to raw per-run files (JSONL). The orchestrator recomputes the acceptance numbers from those files rather than trusting a typed-up summary table.

## Quality bar (the reviewer judges this)
- Clear goal within 5 seconds, a satisfying core loop, and difficulty that ramps.
- Juice: screen shake/particles/tweens/sound on key events.
- No soft-locks, unwinnable states or input bugs; restart fully resets state.
