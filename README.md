# Aurelia Vale — The Lantern Road

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Tracylitoast/aurelia-vale-lantern-road/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Tracylitoast/aurelia-vale-lantern-road/reward.svg)

Entry for [Make the best open world game](https://make.fun/bounty/best-open-world-game-20261224-0000) on make.fun.

A complete, original open-world game that plays **offline in a desktop browser
from its own static files**. No network requests, no external assets, no build
step: every sprite is drawn with code and every sound is synthesized.

![The vale](screenshots/02-lantern-road-map.jpg)

## Play

Open `game/index.html` in Chrome (or any current desktop browser) and click
**Begin the journey**. That's it — it also works straight from `file://`.

Optionally serve it:

```sh
npx serve game        # or: python3 -m http.server -d game
```

## The world

The five lantern beacons of Aurelia Vale have gone dark. You are the
lantern-bearer: cross the whole vale along the Lantern Road and relight them.

- **A world you can cross** — 3600×2600 px of meadow, Whisperwood forest,
  a winding river, a lake, Saffron desert, Frostcrown snow and an eastern sea.
- **On foot or by vehicle** — walk and sprint, ride the **sun-sail cart**
  over Lantern Bridge, or sail the **Gullhaven skiff** across the lake.
- **Landmarks & a route** — Emberbrook Village, Tiller's Windmill, Mossgate
  Ruins, Whisperwood Shrine, Lantern Bridge, Castle Auric, Gullhaven Harbor,
  Dawnspire Light, Saffron Oasis and Frostcrown Peak, joined by the dashed
  Lantern Road on the minimap and the full map (**M**).
- **A task chain** — eight quests: meet Elder Maren, gather dawn shards,
  scatter the shrine wisps, and relight all five beacons to bring back dawn.
- **People & peril** — eight named villagers with dialogue, slimes and wisps
  to fight with your sword, hearts/stamina, 40 hidden coins, 12 dawn shards
  and 6 treasure chests.
- **A living day** — a six-minute day/night cycle with dawn and dusk grading,
  stars, glowing lamps and beacons, firefly-lit nights, drifting cloud
  shadows, birds, butterflies and rabbits.
- **Synthesized sound** — coin chimes, beacon fanfares and sword whooshes
  from WebAudio; press **N** to mute.

## Controls

| Key | Action |
|---|---|
| W A S D / arrows | Move / steer |
| Shift | Sprint / gust of speed |
| E | Talk, light a beacon, ride / step off, open chests |
| Space / mouse click | Sword |
| M | Full map |
| Mouse wheel | Zoom |
| N | Sound on/off |

## Repository layout

```
main.ts            Node 22 entrypoint: assembles the output and writes dossier.json
vendor/            makefun-game.ts, copied unchanged from the competition kit
LICENSE            MIT (OSI-approved)
game/index.html    the entire game — one static file, zero dependencies
screenshots/       4 renders of the game running (see below)
BUILD_LOG.md       honest build/decision log
```

`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` (Node ≥ 22.18,
TypeScript runs as-is) copies `game/` and `screenshots/` into `out/` and
writes `out/dossier.json` with the vendored kit library's `buildDossier`.

Screenshots show `game/index.html` staged with the game's own `?shot=1..4`
scenes (village morning / full map / cart on Lantern Bridge / dusk at
Dawnspire). They are renders of the game's own code, not mock-ups; see
BUILD_LOG.md for exactly how they were produced.

## License

MIT — see `LICENSE`. All art, names, story and sounds are original to this
entry; no commercial game was copied.
