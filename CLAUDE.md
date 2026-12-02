# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## State of the repo

"Larrikin of SPLORR!! ][ - Kordanor's Catacomb" (Dungeon Crawler Jam 2023, April 2023) was a VB.NET / MonoGame first-person maze crawl. **It now has an Odin / `js_wasm32` port in `odin/`, `web/` and `tools/`, which is the live code** (ported November 25, 2026). The VB.NET original (`src/`), the old committed native builds (`pub-linux/`, `pub-windows/`), the 2023 screenshots (`ss/`) and unused 2023 assets were removed on December 2, 2026 (the user's "clean out any dead code and files that are no longer needed"); they are in git history: `git show b2667c8:src/...` (the last commit that has them). Do not bring them back. Do not describe the game's deliberate design (the "Dew a Lit Tea" pun, a hundred Blobs, dice that only count on a six) as a problem. `QUIRKS.md` lists what was kept and what changed.

The user's knowledge base is the BOK at `/home/yermom/git/bok-of-splorr/splorr` (read `Home.md` first; this game's note is `Games/Kordanor's Catacomb.md`). Relevant notes: `Tech/Odin wasm recipe.md`, `Tech/Release standard.md`, `Tech/Shipping to itch.io.md`, `Tech/GitHub Pages.md`, `Tech/LootLocker.md`, `Gotchas.md`. The port follows the Tits UUp port (`/home/yermom/git/tits-up`), which used the same AOS.UI framework.

## Commands

```bash
tools/test.sh               # regenerates font_data.odin, native tests (odin/game), odin check of both packages for js_wasm32
tools/build.sh [--size]     # build/web (game.wasm, odin.js, index.html, lootlocker.js, sfx/); --size for shipping
python3 -m http.server -d build/web 8000   # wasm cannot load from file://
tools/make_shots.sh         # assets/screenshots/*.png from the real renderer (native, 3x)
python3 tools/make_cover.py # assets/cover.png (630x500) from the 8x8 font and 04-fight.png
python3 tools/gen_fonts.py  # assets/fonts/CyFont*.json -> odin/game/font_data.odin (generated; do not hand-edit)
tools/pages.sh              # shipping build copied to docs/ for GitHub Pages (main, /docs); never commits or pushes
tools/ship.sh [--push]      # test, size build, zip; pushes to itch ONLY with --push. shippit.sh is a one-line wrapper
```

Packages are imported with `-collection:kc=odin`. The scripts pass `-vet-shadowing -vet-unused`.

**Never `git push`, run `tools/ship.sh --push`, `shippit.sh --push` or `butler push` unless the user explicitly says so**; "push" always means `git push`, "ship" always means itch.io. Ships go through Coxswain (`ship_today` first; one a day).

## Architecture of the Odin port

- `odin/game` (package `game`, no platform imports, native-testable): `types.odin` (World: 81 locations with door flags and a visited flag, characters, items whose location is a room, `INVENTORY` or `NONE`, queued messages), `descriptors.odin` (the character and item tables), `world.odin` (Prim's maze, spawning, fights, Run, item use, messages), `save.odin` (the world as one line of integers, validated on load), `rng.odin` (SplitMix64 and the dice-string roller), `gfx.odin` + `font_data.odin` (160x90 hue canvas, the CGA palette, the turtle Drawer and pen paths, four fixed-width fonts, sprites), `ui.odin` (the state machine and every screen). Tests are `#+build !js`; `the_bot_can_finish_and_never_gets_stuck` plays 300 runs.
- `odin/platform/web` (`#+build js`): `step`, `platform_*` exports, imports for localStorage and entropy. `web/index.html` blits the frame, maps keys and the touch pad to `platform_command`, plays `sfx/*.wav` (the `SOUND_FILES` order must match `Sfx` in `ui.odin`), and holds the footer (credits, back links, a hidden LootLocker feedback link: `LL_KEY` is empty until the user makes a LootLocker game).

## Shipping (itch.io)

Page `thegrumpygamedev/kordanors-catacomb` (public, jam entry; old `windows` and `linux` channels). The browser build goes to a new `html` channel; on ship day the old downloads come off in the dashboard and the embed is "Click to launch in fullscreen". Release layout: `ITCH_DESCRIPTION.md`, `assets/cover.png`, `assets/screenshots/`, `devlog/YYYYMMDD/devlog.md`, `tools/ship.sh`, `shippit.sh`.
