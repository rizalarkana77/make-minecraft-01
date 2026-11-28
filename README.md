# SKYSHARD ISLES

[![make.fun · make-minecraft-01](https://make.fun/badge/make-minecraft-01.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![rank](https://make.fun/badge/make-minecraft-01/rizalarkana77/make-minecraft-01/rank.svg)](https://make.fun/bounty/make-minecraft-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)
[![reward](https://make.fun/badge/make-minecraft-01/rizalarkana77/make-minecraft-01/reward.svg)](https://make.fun/bounty/make-minecraft-01?utm_source=github&utm_medium=readme&utm_campaign=make-minecraft-01)

**SKYSHARD ISLES** is a first-person voxel sandbox that runs in a single HTML file — raw WebGL, no libraries, no assets, no network. You wake up on a floating island that is quite literally falling apart, and the only way to stop it is to recover the 8 Sky Shards scattered across the isles.

## The twists

- **The island crumbles ring by ring.** Every few seconds the outermost ring of the main island breaks away and falls into the void. The HUD tracks *Island Integrity* as a percentage — when it hits 0%, the run is over. The safe ground literally shrinks beneath you, so loitering is fatal.
- **Seeds grow into block-trees.** Plant a seed on grass or dirt and it sprouts into a full voxel tree (trunk + leaf canopy) within seconds. Harvest the logs, and leaves sometimes drop more seeds — a renewable supply of building material on a shrinking island.

## Goal

Collect all **8 Sky Shards**: five on the main isle and one on each of three satellite islets. The satellites are out of jump range — you'll need to harvest blocks and bridge across the sky to reach them. You lose if the island fully crumbles or you fall into the void.

## How to play

| Input | Action |
|---|---|
| `W` `A` `S` `D` + Mouse | Move & look (pointer lock) |
| `Space` | Jump |
| `Shift` | Sprint |
| Left click (hold) | Break block / collect a Sky Shard |
| Right click (hold) | Place selected block — plant a seed on grass/dirt |
| `1`–`5` / Mouse wheel | Select hotbar slot |
| `Esc` | Pause |

Walk into a shard (or click it) to collect it. Breaking blocks fills your hotbar: dirt, stone, planks, logs, and seeds dropped by leaves. Bedrock is unbreakable — but the collapse doesn't care.

## Technical notes

- **Single file:** everything — HTML, CSS, JS, shaders — lives in `index.html`. Just open it in a browser.
- **Raw WebGL:** hand-written shaders, face-culled voxel meshing rebuilt on world edits, distance fog, and a dynamic buffer for bobbing shards, falling debris, and drifting clouds.
- **Procedural everything:** the 16×16 texture atlas is painted pixel-by-pixel on a canvas at load (grass, dirt, stone, bark, planks, leaves, crystal shard…), and all sound effects are synthesized with WebAudio oscillators.
- **Physics:** AABB player collision resolved axis-by-axis, gravity, jumping, and a DDA voxel raycast for block targeting with a wireframe highlight.
- **World gen:** hash-noise floating islands with tapered undersides, starter trees, and three satellite islets; collapse is a radial ring sweep from the edge inward.

## License

MIT — see [LICENSE](LICENSE).
