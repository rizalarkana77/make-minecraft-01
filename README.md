# SKYSHARD ISLES

[![make.fun · make-minecraft-01](https://make.fun/badge/make-minecraft-01.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![rank](https://make.fun/badge/make-minecraft-01/rizalarkana77/make-minecraft-01/rank.svg)](https://make.fun/bounty/make-minecraft-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![reward](https://make.fun/badge/make-minecraft-01/rizalarkana77/make-minecraft-01/reward.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)

A first-person **voxel sandbox** that runs in a desktop browser — built for the
make.fun competition **make-minecraft-01** ("Make Minecraft (with a twist!)").
It is a remix of the genre, never a copy: its own name, blocks, world, art and
sounds, with nothing taken from Minecraft.

![title](screenshots/1-title.jpg)

## The twist

Two rules of the voxel-sandbox genre are bent:

1. **The island crumbles.** Your sky-isle falls apart from its edges inward,
   one ring of columns every few seconds. The HUD tracks island integrity;
   when it reaches zero, the run is over.
2. **Seeds grow into blocks.** Plant a seed on moss or loam and it grows into
   a block-tree you can harvest for wood (and more seeds) — your renewable
   building supply while the ground disappears.

## Goal

Recover all **8 Sky Shards** from the satellite islets floating around the
main island. Mine blocks, grow trees, and bridge outward before the island
crumbles away — or you fall into the void. Both are a loss; collecting every
shard is a win. Restart from the end screen.

## Controls

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Look (pointer lock) |
| Space | Jump |
| Shift | Sprint |
| Left click | Mine block (shards are collected by mining them) |
| Right click | Place selected block |
| 1–8 / mouse wheel | Select block (Loam, Moss, Slate, Wood, Plank, Leaf, Dust, Seed) |

## How to run

The game is a single self-contained file — no build step, no dependencies:

- Open `game/index.html` in desktop Chrome (or any modern desktop browser)
  and press **PLAY**. Everything it loads lives under `game/`.
- Or serve it: `npx serve game` / `python3 -m http.server -d game`.

Screenshot staging (used for the entry's screenshots): append `?shot=1..4`
to the URL for deterministic scenes (title orbit, first-person explore,
mid-crumble, final shard).

## Entry layout (make.fun)

- `main.ts` — Node 22 entrypoint (standard library only). Copies `game/` and
  `screenshots/` to `/output` and writes `dossier.json` via the vendored
  library. Try it locally:
  `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- `vendor/makefun-game.ts` — the make.fun game library, copied from the kit
  unchanged.
- `game/index.html` — the playable game (WebGL voxel engine, procedural
  textures and sounds, ~64×32×64 world).
- `screenshots/` — 4 real renders of the game's own code.

## Tech notes

- Hand-rolled WebGL voxel renderer with per-face culling and a runtime-drawn
  texture atlas; value-noise terrain; AABB player physics; voxel raycast
  mining/placing; WebAudio procedural sound effects.
- Requires Node.js 22.18+ only for `main.ts`; the game itself needs just a
  desktop browser.

## License

MIT — see `LICENSE` (SPDX-License-Identifier: MIT).
