# UPFALL ISLES — design brief (make-minecraft-01)

Build on the kit starter's 2D canvas engine ("Pocket Quarry" skeleton in
`starter/game/src/`), but reskin EVERYTHING. This is a new game: own name,
blocks, world, art and sounds. Nothing from Minecraft — no Minecraft names,
blocks, textures, or sounds. Never submit the starter unchanged: its dossier
is byte-for-byte the house game "2-plain" and can never enter the playoff.

## The game

**Name:** UPFALL ISLES — a gravity-flip voxel sandbox in the browser.

**World:** two islands in one sky. A green ground island below, and a
sky island floating above it, upside down. Between them runs a visible
shimmer band — the **flip line**. The world generates from a seed (keep
seed 7 for the screenshots so every run is identical).

**The twist — gravity flips.** Below the flip line you fall DOWN, like
normal. Cross the line and gravity flips: you fall UP and land on the
underside of the sky island, where grass hangs downward and crystals grow
from the rock. The flip changes what a good build is: a staircase you build
upward becomes a downward bridge after the flip, and a tunnel dug from below
opens as a shaft from above. The HUD always shows a gravity arrow so the
player (and the judge, in one glance at a screenshot) can see which way is
down right now.

**Goal:** collect all 6 star-shards. 3 are buried deep in the ground
island, 3 grow on the underside of the sky island. You must flip gravity
to reach the second half — mining and building alone are not enough.

**Blocks (original, flat colours + simple patterns, no Minecraft look):**
air, grass, dirt, stone, sand (static — the starter's falling sand is the
starter's twist, do NOT reuse it), star-shard (goal block, glows),
lava, bedrock (undiggable floor/ceiling).

**Mine / build:** left click digs (bedrock, lava and air undiggable);
right click places from the hotbar (keys 1–3: dirt / sand / stone, with
starting stock). Reach 4.5 tiles. Camera follows the player.

**HUD:** star-shards x/6, clock, hotbar with block counts, gravity arrow
(UP/DOWN), one hint line. All readable at a glance when shrunk — the
judge sees the screenshots mostly as a small contact sheet.

**Screens:** title screen (name, goal, controls, best time from
localStorage), pause (P/Esc, auto-pause when the tab hides), won screen
(all 6 shards: time, blocks dug/placed, best time saved), lost screen
("Lost to the lava" or "Lost to the void", shards + time). Restart with
Space or a click.

**Fail:** touching lava kills you. Falling out of the world — below the
ground island or above the sky island — also kills you. Either way you
get a lost screen with a restart.

**Sounds:** tiny synthesized WebAudio only, no audio files — dig thunk,
place click, shard chime, flip whoosh, win/lose jingle. The starter has
no sound; the judge's Polish criterion includes sound.

## What the judge sees

Pairwise, screenshots + source outline only (the judge never reads the
full code). Criteria, most important first: 1. Fun (world generates,
mine/place loop, reason to explore, goal worth chasing); 2. The twist
(it must change how you play — a reskin scores low); 3. Polish (own art
and sound, clear feedback, deliberate look); 4. Complete (title, play,
lose/fail, score/goal, restart, no dead ends). So the screenshots must
SHOW the twist at work — the flip shot is the most important image.

## Screenshots (4, real renders, desktop Chrome, seed 7)

1. `1-title.jpg` — title screen.
2. `2-mine.jpg` — play: mining on the ground island, HUD visible.
3. `3-flip.jpg` — THE money shot: mid-flip or building on the
   upside-down sky island, gravity arrow visible, shards visible.
4. `4-win.jpg` — won screen with all 6 shards.
First by name is the cover. Each ≤256 KiB, whole PNG or JPEG, long side
≤1280 px, short side ≥480 px. Never edited, composited, or borrowed.

## Technical rules (from the kit)

- `game/` is static files only, no build step; `game/index.html` opens in
  desktop Chrome and plays offline with no network request. Everything it
  loads is a file under `game/` or a `data:` URI.
- `main.ts` (Node 22, stdlib only) copies `game/` + `screenshots/` into
  `/output` and writes `/output/dossier.json` via `buildDossier` from
  `./vendor/makefun-game.ts` (copy the kit file unchanged). Never write
  `dossier.json` by hand. The grader runs `main.ts` twice — both runs must
  write identical bytes. 10 s per run, no network.
- Caps: game ≤993 files, ≤48 MiB; dossier ≤1.5 MiB; screenshots max 4.
- `serve.ts` serves `game/` only on http://localhost:8080 for play-testing.
- Screenshot scenes stage through `?shot=<scene>&seed=7` and the game
  paints twice then sets `window.__shotReady = true` — extend the
  starter's `shots.js` scenes for the new game's 4 shots.
