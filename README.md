# curling-game

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/vjiartstudio/curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/vjiartstudio/curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Entered in the make.fun bounty: https://make.fun/bounty/best-curling-game-20261228-2125

**House Call — Curling Club** — a complete, original curling game that plays
offline in a desktop browser from its own files: no build step, no
dependencies, no network request, no external assets.

You (ruby red) face the Gold AI over 4 ends, 6 stones per team per end, on a
pebbled-ice sheet seen from above: blue-white-red house rings, hog and back
lines, advertising boards and floodlights. Aim with the mouse, choose curl
(spin) so the stone bends as it slows, charge power from guard weight through
draw weight to a smashing takeout, then sweep with the brush while it slides —
brushing warms the ice so the stone runs farther and curls less, leaving a
polished swept trail and ice spray. Stones collide with real elastic physics,
the AI reads the house and answers with draws, guards and takeouts (and sweeps
its own stones), and the hammer (last stone) passes to the team that did not
score, staying put on a blank end. Closest stone to the button scores, the
scoreboard tracks every end, a tied match goes to an extra end, and the winner
lifts the House Call Cup under confetti. All sound — stone rumble, brush
swish, granite clack, chimes — is synthesized with WebAudio.

## Play

Open `game/index.html` in a desktop browser, or serve `game/` with any
static file server.

- Mouse — aim; ←/→ fine aim
- A / D — curl left/right (spin); ↑/↓ or wheel — power
- Hold SPACE (or mouse) — charge power; release to deliver
- Hold SPACE / mouse / S while sliding — sweep with the brush
- P pause, R new match, M sound, H help
- Showcase scenes for screenshots: `game/index.html?shot=1` … `?shot=4`

## Layout

- `main.ts` — hand-in program (Node 22.18+): copies `game/` and
  `screenshots/` to the output directory (`/output`, or
  `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored
  make.fun library.
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged.
- `game/index.html` — the whole game, self-contained (canvas ice, physics,
  AI opponent, HUD, WebAudio sound).
- `screenshots/` — real renders of the game running.
- `LICENSE` — MIT.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
