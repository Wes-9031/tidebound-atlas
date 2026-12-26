# TIDEBOUND ATLAS: ring 18 tide-bells, the sea redraws 18 isles · 72 landmarks · 54 quests · 240 shells · 36 islanders · 12 mounts

An original open-world browser game in one canvas file. The tide is the
world-builder: at low water gold causeways rise between isles, sunken wrecks
and tide caves surface, and you walk the seabed; at high water the causeways
and harbours drown and only boats cross. Ring any of the 18 tide-bells
(E, or F to jump to the nearest) and the sea reverses on the spot — the coast
is redrawn around you, with an expanding bell ripple over the water.

You are racing **Captain Vex**, a rival cartographer, to chart the atlas.
The race bar is always on screen. When you fall behind, ringing a bell
summons a **catch-up gold current**: +55% speed and nearby tide-shells
beacon for 14 seconds. The sea helps whoever is losing.

A live **Atlas completion %** (equal weight: 18 isles + 72 landmarks +
54 quests + 240 tide-shells) and a **96-medal wall** (R) track the charting.

## Play
Open `game/index.html` in a desktop browser (offline, no assets, no network).
WASD/arrows move · SHIFT sprint · E talk / ring tide-bell · F jump to bell
and ring · SPACE fight reef-crabs · M living atlas map · Q quest journal ·
R medal recap · 1-9,0 mounts & boats (unlock with shells; 12 total in the
journal, the last two unlock at 130 / 160 shells).

## Content (all counts are the real in-game counts)
- 18 named isles with irregular seeded coasts across 8 biomes (palm, ember,
  frost, mushroom, desert, lantern marsh, crystal, bamboo), each with its
  own tide-bell, harbour dock, houses and biome props, linked by a network
  of low-tide gold causeways
- 72 named landmarks, 54 quests from 36 islanders, 240 tide-shells
- 18 sunken wrecks and 18 tide caves that only surface at low tide
- 12 mounts & boats: bare feet, dune pony, reed skiff, tide runner, storm
  kite, giant turtle, ember stallion, frost elk, lantern raft, crystal
  glider, bamboo courser, atlas whale
- Rival charting race with catch-up gold current, day-night cycle with
  lighthouse beams and lit windows, weather (breeze, rain, storms), birds,
  minimap + full living atlas with live causeways, quest route markers,
  medal wall recap, WebAudio sound (bells, quests, pickups, combat)
- Screenshots are real renders of the game (`?shot=1..4`): menu atlas grid,
  bell-ring low-tide causeway with catch-up current, high-tide storm sailing,
  medal-wall recap. `?auto=1` runs a self-playing demo.

## Hand-in
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` writes `out/dossier.json`.

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Wes-9031/tidebound-atlas/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Wes-9031/tidebound-atlas/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Built for the [make.fun open world bounty](https://make.fun/bounty/best-open-world-game-20261224-0000).
