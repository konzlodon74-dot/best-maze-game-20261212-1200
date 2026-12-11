# Lantern Labyrinth

![bounty](https://make.fun/badge/best-maze-game-20261212-1200.svg)
![rank](https://make.fun/badge/best-maze-game-20261212-1200/konzlodon74-dot/best-maze-game-20261212-1200/rank.svg)
![reward](https://make.fun/badge/best-maze-game-20261212-1200/konzlodon74-dot/best-maze-game-20261212-1200/reward.svg)

Entry for the make.fun bounty: https://make.fun/bounty/best-maze-game-20261212-1200

Three drowned stone mazes, one lantern. Explore with WASD / arrow keys or
click a corridor to pathfind there. The minimap fills in as you explore,
your run is timed and every step is counted. Find the brass key to open the
golden door guarding the exit portal, gather moon-gems in the dead ends,
and dodge the wraiths: each touch snuffs one of your three lantern flames.

- Seeded recursive-backtracker mazes, 3 levels of growing size
- Lantern light, fog of war, particles, patrolling wraiths
- WebAudio sound, no network, no assets: one self-contained `game/index.html`

Run locally: open `game/index.html` in a browser, or hand in with
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
