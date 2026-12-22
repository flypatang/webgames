# Shipped & queued concepts
Check this before pitching so concepts and genres stay varied.

| # | slug | title | genre | core mechanic | status |
|---|---|---|---|---|---|
| 1 | orbit-courier | Orbit Courier | arcade physics | release from orbit, gravity slingshot | shipped |
| 2 | tenfall | Tenfall | puzzle | drop tiles, lines summing to 10 clear | shipped |
| 3 | wisp-herder | Wisp Herder | action / herding | boids flock repelled by keeper's light | shipped |
| 4 | pulse-garden | Pulse Garden | rhythm | seeded generated songs, hits grow plants | shipped |
| 5 | candle-crypt | Candle Crypt | turn-based roguelike | wax = HP + clock, light radius | shipped |
| 6 | hedgewise | Hedgewise | maze-building tower defense | hedges reroute the path, gnomes sit on hedges | shipped |
| 7 | drift-lines | Drift Lines | top-down racing | seeded tracks, drift fills boost, ghost | shipped |
| 8 | soot-sprite | Soot Sprite | vertical platformer | wall-jump climber vs rising embers | shipped |
| 9 | bramble-post | Bramble Post | side-scrolling adventure | courier quest chain, tools gate the valley | shipped |
| 10 | foldwing | Foldwing | side-scrolling gliding adventure | paper crane: flaps, updrafts, rain soak | shipped |
| 11 | deepwell | Deepwell | side-scrolling underwater adventure | dark temple, sonar ping wakes hunters, O₂ | shipped |
| 12 | graze-engine | Graze Engine | vertical shmup | graze bullets for Heat, Overdrive converts bullets to shards | building |
| 13 | pebble-links | Pebble Links | mini golf | 9 hand-built physics holes, slopes/log/windmill/teleport | building |
| 14 | night-noodles | Night Noodles | time management / cooking | noodle cart: pots, broth, toppings, patience, upgrades | shipped |

## Backlog (minor follow-ups)
- orbit-courier: a respawn-caused retarget shouldn't reset the combo; the THRUST_A comment (line 34) is stale.
- pulse-garden: the results-screen plants are limited by the lane-width clamp (the 1.9× scale has little visible effect); consider a wider results layout.
- pulse-garden: a hold released during pause is dropped on resume (acceptable; could keep it until a re-press).
- candle-crypt: the pause overlay's Resume button uses full-width parentheses （P / Esc）; switch to ASCII.
- bramble-post: the tower hop from row 18 to row 14 is still tight; widen it again if players complain. Wasps are gentle overall.
- deepwell: the Library L2→T3 leg is 23 s, slightly under its 25 s target. Five risky relics, two of them at about 60 s round trip.
- foldwing: the region II bonus seals at (142,9) and (96,27) have no reliable onward route at a modest planner beam. Collecting one may cost a crease.
- night-noodles: the held-bowl hint shows only on night 1; show it on any night when the bowl has no noodles and no pot is boiling. Difficulty is tuned to a mid-skill player (the planner earns about 2.4× the night 5 target).
