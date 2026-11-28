# Freebuff session prompts — make-minecraft-01 (UPFALL ISLES)

Paste one round per Freebuff session. Fresh Freebuff for every session;
never start a chat with `/new` inside a running Freebuff. Gumi starts
every session himself with `CODEBUFF_TRACE=1 freebuff` and stays present
while it works — no scripted or headless use. Never paste full file
contents into a prompt; reference files by path and let the session read
them. The design lives in `GAME.md` in this repo; the starter skeleton
lives in the unpacked kit at
`~/workspace/makefun/make-minecraft-01-kit/make-minecraft-01-kit/starter/`.

## Before Round 1 (Gumi, in the terminal — once)

1. Check quota first: ask the kit CLI for this competition's quota
   (`GET /api/competitions/make-minecraft-01/quota`). If it says you
   cannot submit, record nothing.
2. From inside the unpacked kit, start recording on this repo FIRST:
   `node cli/makefun.mjs record --competition make-minecraft-01 --source <path-to-this-repo>`
   and wait until it says recording started.
3. Then, in this repo, start Freebuff yourself:
   `CODEBUFF_TRACE=1 freebuff`

## Round 1 — setup + twist (paste into a fresh Freebuff session)

> This is a make.fun entry for the bounty "Make Minecraft (with a
> twist!)" (make-minecraft-01). The game design is in GAME.md in this
> repo — read it first. The kit starter skeleton is in the unpacked kit
> at ~/workspace/makefun/make-minecraft-01-kit/make-minecraft-01-kit/starter/
> — read starter/AGENT.md, starter/main.ts, starter/serve.ts,
> starter/game/index.html and starter/game/src/*.js before you write
> anything.
>
> FIRST, before you write any file, run the kit init from this repo
> root: (cd <this-repo> && node
> ~/workspace/makefun/make-minecraft-01-kit/make-minecraft-01-kit/cli/makefun.mjs
> init --license MIT --keypair ~/workspace/makefun/makefun-keypair.json)
> and confirm the `makefun anchor` line appears in a tool result.
>
> Then build Round 1: copy the starter skeleton into this repo
> (game/, main.ts, vendor/makefun-game.ts copied unchanged,
> serve.ts, shots.json) and implement the UPFALL ISLES design from
> GAME.md: reskin everything (new name, blocks, colours, world), two
> islands with the flip line between them, gravity that flips when the
> player crosses the line, 6 star-shards split across both islands
> (3 buried below, 3 on the sky island's underside), static sand
> (do NOT keep the starter's falling-sand twist — the twist here is
> the gravity flip), dig/place/hotbar/camera from the starter kept
> working. Verify at the end: run `node serve.ts`, open
> http://localhost:8080 in a desktop browser, and play — walk, jump,
> dig, place, cross the flip line and fall UP onto the sky island.
> Fix anything that doesn't run before you stop.

## Round 2 — polish (paste into a fresh Freebuff session)

> Continue the UPFALL ISLES entry in this repo — read GAME.md and the
> current game/ sources first. This round is polish: title screen
> (name, goal, controls, best time from localStorage), HUD (star-shards
> x/6, clock, hotbar with counts, gravity arrow, one hint line),
> pause (P/Esc, auto-pause when the tab hides), won screen (all 6
> shards: time, dug/placed counts, best time saved) and lost screens
> ("Lost to the lava" / "Lost to the void", shards + time), restart
> with Space or a click. Add tiny synthesized WebAudio sounds only
> (no audio files): dig thunk, place click, shard chime, flip whoosh,
> win/lose jingle. Make every screen readable at a glance when shrunk
> — the judge sees the screenshots as a small contact sheet. Verify:
> serve it, play it end to end in a desktop browser — win once (all 6
> shards) and lose once (lava or void) — and fix anything broken
> before you stop.

## Round 3 — play-test + screenshots (paste into a fresh Freebuff session)

> Continue the UPFALL ISLES entry in this repo — read GAME.md and the
> current game/ sources first. This round is screenshots. Extend the
> starter's shots.js scenes so `?shot=<scene>&seed=7` stages four
> scenes through the real rules (same seed 7 every time, deterministic):
> title, mining on the ground island, the gravity flip at work on the
> upside-down sky island (the money shot — gravity arrow and shards
> visible), and the won screen. Take 3 or 4 REAL screenshots of the
> game itself in a desktop browser — never edited, composited, or
> borrowed — and save them under screenshots/ as 1-title.jpg,
> 2-mine.jpg, 3-flip.jpg, 4-win.jpg. Each must be a whole PNG or JPEG,
> ≤256 KiB, long side ≤1280 px, short side ≥480 px. Play-test the
> full game once more while you are here and fix anything that is
> broken before you stop.

## Round 4 — dossier + packaging + check (paste into a fresh Freebuff session)

> Continue the UPFALL ISLES entry in this repo — read GAME.md and the
> current game/ and screenshots/ first. This round is packaging. Run
> main.ts twice (locally: mkdir -p out && MAKEFUN_OUTPUT_DIR=out node
> main.ts) and confirm both runs write byte-identical out/dossier.json
> — never write dossier.json by hand. Write README.md with the 3 live
> make.fun badges and the bounty link
> https://make.fun/bounty/make-minecraft-01. Then run the kit check
> from inside the unpacked kit: node cli/makefun.mjs check --kit .
> --repo <this-repo> — and fix every failed check before you stop.
> Do NOT submit in this session; submitting is a separate step after
> the recording is sealed.

## After the last round (Gumi, in the terminal)

1. Stop the recording: `node cli/makefun.mjs record --stop
   --competition make-minecraft-01` (from inside the unpacked kit)
   and wait until it says the recording is sealed.
2. Commit + push the repo, then submit from inside the unpacked kit
   (fill in harness-version, provider, model and effort from your
   Freebuff session):
   `node cli/makefun.mjs submit --competition make-minecraft-01
   --recording <recording-id> --repo-url
   https://github.com/msmgm/make-minecraft-01-entry --commit <full-40-char-sha>
   --title "UPFALL ISLES" --keypair ~/workspace/makefun/makefun-keypair.json
   --harness freebuff --harness-version <v> --provider <p> --model <m>
   --effort <e> --mcp none --instructions none`
3. Check the result: `node cli/makefun.mjs status --submission <id>`.
