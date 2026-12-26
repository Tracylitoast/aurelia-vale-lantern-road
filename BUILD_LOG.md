# Build log — Aurelia Vale: The Lantern Road

An honest record of how this entry was built. **This file is not a session
transcript** and must not be submitted as one; the real agent-session
transcript bundle still has to be produced with the make.fun kit before any
submission (see "Still missing" below).

## Brief verification (2026-12-25, public pages only)

- Bounty: "Make the best open world game"
  (`best-open-world-game-20261224-0000`), $175 USDC, 50 paid places,
  entries close 2026-12-27T00:00:00Z.
- **Free to enter**: the requirements JSON lists `"entry_fee": null`, and the
  entry-fee check does not apply to this bounty. No payment, bet or stake.
- Deliverables: public GitHub repo (or source bundle) created after the
  competition opened, OSI-approved license, `main.ts` (Node 22) at repo root,
  `vendor/makefun-game.ts` copied unchanged from the kit, `game/` static
  files with a playable `index.html`, 3–4 screenshots under `screenshots/`,
  and the AI coding-agent transcripts of the sessions that built it.
- Judging: an AI judge compares entries two at a time by their screenshots
  and an outline of their source; screenshots must show a map, a character,
  a route, landmarks, a task, and a world crossable on foot or by vehicle.
- The game must run in a desktop browser from static files with **no network
  request**, played with keyboard and mouse, original and complete.
- Prerequisites: Node.js ≥ 22.18 (this machine: Node v24.22.1 ✓) and a
  desktop browser for play-testing/screenshots.

## Design decisions

- One static file (`game/index.html`, ~66 KB), zero dependencies, no external
  assets or fonts, so it plays offline from `file://` exactly as judged.
- Original world/story/art: "Aurelia Vale — The Lantern Road". Relight five
  lantern beacons across a 3600×2600 vale (meadow, forest, river, lake,
  desert, snow, sea) with 10 named landmarks joined by one dashed route —
  the route is drawn on the terrain, the minimap and the full map.
- Crossable on foot (walk/sprint/swim-slow), by sun-sail cart (roads/bridge)
  and by skiff (lake/sea), satisfying "on foot or by vehicle" twice over.
- Eight-quest chain with a persistent quest panel, golden target marker and
  distance readout, so the "task" is visible in every screenshot.
- Eight named NPCs with dialogue, slime/wisp combat, hearts/stamina,
  40 coins, 12 dawn shards, 6 chests, day/night cycle with dawn/dusk
  grading, lamps/beacon glow, critters, cloud shadows, synthesized WebAudio
  sound. Terrain is pre-rendered once to an offscreen canvas; entities are
  y-sorted each frame.
- `?shot=1..4` stages four real gameplay moments for screenshots
  (village morning / full map / cart on Lantern Bridge / Dawnspire lit).
  It only sets initial state; it is not a separate demo.

## Screenshot production (read this)

Headless Chrome could not be launched in the build sandbox (the bundled
Chromium refuses to start outside its browser harness), so the four PNGs in
`screenshots/` were produced by executing the game's own unmodified script
against a recording Canvas2D shim in Node and rasterizing the recorded draw
operations with PIL, compositing the HUD from the game's own HUD state text.
They are faithful renders of the game's code and were used for visual QA
(several layout bugs were found and fixed this way), **but before submitting,
recapture the same four `?shot=1..4` scenes in a real desktop Chrome** so the
submitted screenshots are literal browser captures as the rules describe.

## Tests run

- `node --check` on the extracted game script: syntax OK.
- The game script was executed headlessly for 90 frames in each of the four
  shot scenes with no runtime errors; all four scenes rendered and were
  visually inspected (village, map, bridge cart, lit lighthouse).
- `node main.ts` assembles `out/` (game + screenshots + dossier.json) and
  validates: required files present, no `http(s)://` references in the game,
  3–4 screenshots present.

## Still missing before any submission (nothing has been submitted)

1. **Kit vendor library**: `vendor/makefun-game.ts` must be copied unchanged
   from the bounty kit and `main.ts` adapted to import `buildDossier` from
   it, so `dossier.json` matches the gate's byte-for-byte rebuild. The kit
   was deliberately not downloaded during this local build; current
   `main.ts` writes its own dossier and may fail that gate check.
2. **Transcript bundle**: the real top-level + subagent session logs, bundled
   with the kit CLI (with system prompt and run record). This BUILD_LOG is
   not a substitute.
3. **Public repository**: a GitHub repo owned by the entrant, created after
   2026-12-24T00:00:00Z, containing this tree at the submitted commit
   (plus `.makefun/owner.json` if the GitHub owner is not the account's
   linked GitHub login), or a source bundle instead.
4. **Account + wallet**: a make.fun account with a Solana wallet on it
   (required to sign the entry and receive payout), and the user's explicit
   confirmation of the finished work before anything is submitted.
5. **Browser screenshots**: recapture `?shot=1..4` in desktop Chrome.

## Submission preparation (2026-12-25, after user confirmation)

- Downloaded the official competition kit from
  https://make.fun/c/best-open-world-game-20261224-0000/kit
  (tarball sha256
  f852941a8fee27abcebac1048a77049016b17a30e635853086137e6bfcceb6ff).
  Every file hash checked against the kit's own kit.json matched.
- Copied `starter/vendor/makefun-game.ts` byte-for-byte to
  `vendor/makefun-game.ts` (sha256
  dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129)
  and rewrote `main.ts` on the kit starter's logic so it imports
  `buildDossier` from the vendored library.
- The kit caps each screenshot at 262,144 bytes and 1280 px on the long
  side; the original 1600x900 PNG renders exceeded the byte cap, so the
  four screenshots were resized to 1280x720 and re-encoded as JPEG
  (107,879–157,192 bytes each). They remain renders of the game's own
  code, not browser photographs; see the screenshot note above.
- `MAKEFUN_OUTPUT_DIR=out node main.ts` succeeds and writes a
  776,651-byte `out/dossier.json`. The kit's offline
  `makefun check --worktree` passes vendor, dossier size, screenshot
  caps, license and entrypoint; its only failure is
  `transcripts_present`, because the transcript bundle is made by the
  top-level agent after its subagents finish (Muse usage rows are
  written at run completion).
