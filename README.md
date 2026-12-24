# TIDEBOUND ATLAS — ring the tide-bells, the sea redraws the coast · 12 named isles, 8 biomes, 48 landmarks, 36 quests, 120 tide-shells, 24 islanders, 9 mounts & boats

An original open-world browser game in one canvas file. The tide is the world-builder:
at low water gold causeways rise between isles, caves and wrecks surface, and you walk
the seabed; at high water harbours drown and only boats cross. Ring any isle's
tide-bell (E, or F to jump to it) and the sea reverses — the coast is redrawn around you.

## Play
Open `game/index.html` in a desktop browser (offline, no assets, no network).
WASD/arrows move · SHIFT sprint · E talk / ring bell · F shift the tide · SPACE fight
reef-crabs · M living atlas map · Q quest journal · 1–9 mounts & boats (unlock with shells).

## Content
- 12 named isles across 8 biomes (palm, ember, frost, mushroom, desert, marsh, crystal, bamboo)
- 48 named landmarks to chart, 36 quests from 24 islanders, 120 tide-shells to gather
- 9 mounts & boats: pony, skiff, tide runner, storm kite, giant turtle, ember stallion, frost elk, atlas whale
- Day–night cycle with lighthouse beams, weather (breeze, rain, storms), minimap + full atlas,
  quest route markers, medals, WebAudio sound (bells, quests, pickups, combat)

## Hand-in
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` writes `out/dossier.json`.
Screenshots in `screenshots/` are real renders of the game (`?shot=1..4`, `?auto=1` demo).

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Wes-9031/tidebound-atlas/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Wes-9031/tidebound-atlas/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Built for the [make.fun open world bounty](https://make.fun/bounty/best-open-world-game-20261224-0000).
