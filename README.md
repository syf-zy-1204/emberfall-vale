# Emberfall Vale

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/syf-zy-1204/emberfall-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/syf-zy-1204/emberfall-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An original open world adventure that runs offline in a desktop browser from a single
static file — no build step, no network requests, no external assets. Explore a
4200×4200 vale with six landmarks, take the main quest from Elder Mara, gather the
8 Ember Crystals, master three schools of magic, ride your horse across the world,
and defeat the Tower Guardian to light Skyreach Tower.

![Emberfall Village](screenshots/1-village.jpg)

## How to play

Open `game/index.html` in a desktop browser (or serve this folder with any static
server and open `/game/`). Progress auto-saves in the browser.

| Key | Action |
| --- | --- |
| WASD / arrows | Move |
| Shift | Sprint (stamina) |
| Space / J | Sword |
| K / mouse click | Fireball (14 mana) |
| L | Chain Lightning (22 mana) |
| U | Frost Nova (18 mana) |
| E | Talk / accept & hand in quests / mount horse |
| M | World map |
| P | Pause |
| N | Music on/off |

Touch devices get a virtual joystick and on-screen buttons.

## The world

- **Six landmarks** joined by a dirt road: Emberfall Village, Mirror Lake,
  Skyreach Tower, Whisperwood, Sunken Ruins and Frostpine Pass.
- **Main quest**: speak with Elder Mara → gather 8 Ember Crystals → defeat the
  Tower Guardian boss (slam attacks with telegraphed danger rings) → light the tower.
- **Three side quests**: recover Fisher Bram's tackle box, gather 5 glowing
  moonherbs for Miller Ana, clear the monster camp at the Sunken Ruins.
- **Magic**: fireball with splash damage, chain lightning that arcs between up to
  4 enemies, frost nova that slows everything around you — mana, cooldowns,
  cast animations and synthesized spell sounds included.
- **Living world**: 4 NPCs with their own looks and dialogue, slimes and wraiths,
  a rideable horse, a full day/night cycle, random rain, campfire smoke and
  falling leaves, minimap plus a full world map, and a golden quest marker.
- **Sound**: every effect and the looping background music are synthesized with
  WebAudio — there are no audio files.

![Magic combat at the Sunken Ruins](screenshots/2-magic-combat.jpg)
![The Tower Guardian](screenshots/3-boss.jpg)
![World map](screenshots/4-map.jpg)

## Layout

- `game/index.html` — the whole game (Canvas 2D, hand-drawn characters and world).
- `main.ts` — Node 22 entry point: copies `game/` and `screenshots/` to `/output`
  (`MAKEFUN_OUTPUT_DIR` outside the grader) and writes `dossier.json` with
  `buildDossier` from `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged.
- `screenshots/` — real screenshots of the game running in Chrome (1280×720).

Run the hand-in locally with Node 22.18 or later:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
