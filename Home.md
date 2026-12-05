# *Tony & Friends in Kellogg's Land* (1994, MS-DOS) — Complete Reverse-Engineering Specification

> **Purpose:** Complete, engine-agnostic technical documentation of the original DOS game's binary formats, graphics & audio pipelines, level/collision/entity schemas, gameplay physics, AI, bosses, UI, and quirks — built directly around the **original 720 KB floppy disk files** in [`original/`](../original/) (`PCKELL.SET`, `SETUP.EXE`, `READ.ME`, `KELLOGG.INI`).

## Document Index

| Document | Scope |
|---|---|
| [01 — Architecture, Startup, Cheats & Persistence](01-Architecture) | `START.EXE` (inside `PCKELL.SET`) NE segment map, startup & memory check, CLI flags (`-I`, `-R`, `-T`, `+P`, `-S`), top-level state machine, hidden cheat codes & hotkeys, runtime `HISCORE.DAT` format & defaults, `KELLOGG.INI` |
| [02 — Archive Format (`PCKELL.SET` / `PCKELL.PRE`)](02-Archive-Formats) | `PCKELL.SET` PKZIP 1.x container (`APPEND.LST`, `SRB.LST`, `PCKELL.PRE`), flat 181-file `PCKELL.PRE` binary layout, complete asset inventory |
| [03 — Graphics, Assets & Rendering](03-Graphics-and-Rendering) | `.PCC` (PCX v5), `.ICO` (row-planar 16×16 tiles), `.SRB` (raw sprite sheets with hotspots, transparency & `+50` mirroring), 256-color palette partitioning & underwater blue-tint split, fonts (`FON_1`/`FON_1B`/`FON_2`), 70.086 Hz `320×176` + `320×24` HUD rendering pipeline |
| [04 — Levels, Tilemaps (`.MAP`), Areas (`.ARE`) & Collision](04-Levels-and-Maps) | `.MAP` (`TLE1`) big-endian format & 16-bit tile word bitfield, per-world hardcoded `TileProp` 8×8 quadrant & 1:2 slope tables, `.ARE` 64×64 spatial grid, spawns/doors/hidden 21-door warp room, complete 22-level directory & entity type catalog |
| [05 — Core Gameplay Loop, Physics, Characters & Input](05-Gameplay-and-Physics) | 120-byte Entity struct, 64-entity pool, 70 Hz gameplay loop, 16.16 fixed-point physics, all 4 playable characters (Tony, Smacks, Toucan Sam, Coco) & special abilities, collectibles, vitamins, keys, doors, platforms, hazards, keyboard & joystick input |
| [06 — Enemies & Bosses](06-Enemies-and-Bosses) | Complete enemy roster (all regular enemy types, behaviors, hitboxes, projectiles) and full state machines for all 3 bosses (`Krokodil`, `Schlange`, `Endgegner` Dragon) |
| [07 — UI, Menus, Overworld Map (`KARTE`), HUD & Dialogs](07-UI-Menus-and-Overworld) | Intro logos & hi-res title, Main Menu / Options / Manual / hidden Sound Test, Overworld Map (`KARTE`) 21-level coordinates & trails, Character Switcher (`WECH_`), `GAMEBAR` HUD pixel layout, bonus tally & credits, Chocos dialog box |
| [08 — Audio, Sound Blaster Mixer & TFMX Music/SFX](08-Audio-and-TFMX) | SUN-PROJECT 4-channel Sound Blaster software mixer, dynamic 8/12/20 kHz CPU benchmark selection, hybrid PC TFMX v1.5/Pro `.TFX`/`.SAM` format, complete subsong map, complete 18-entry SFX table |

### Reference Appendix & Executable Verifier
- [reference/chocos-dialogs.md](Reference-Chocos-Dialogs) — Verbatim UTF-8 extraction of all 63 Chocos tutorial & hint dialogs (`Data6:0x0304..0x5d82`).
- [reference/animations.md](Reference-Animations) — Decoded `Data6` animation sequences (`0x641c..0x65ae`, `0x6f48..0x6fd1`) and complete 32-file `.SRB` sprite ID registry.
- [reference/verify_assets.py](./reference/verify_assets.py) — Dependency-free Python 3 reference parser & validator operating directly on `original/PCKELL.SET` (verified 100% with 0 errors across all 181 files).

---

## Game Overview & Credits

- **Title:** *Tony & Friends in Kellogg's Land* (*Freegames #3*, 1994 German promotional freeware)
- **Developer / Publisher:** Factor 5 / Rauser Advertainment GmbH for Kellogg (Deutschland) GmbH
- **PC Programmers:** Matthias Wiederwach (game), Marc Kamradt (system / SUN-PROJECT audio)
- **Amiga Origin:** Ported directly from the Factor 5 Amiga 68000 version (Jan Jäckel / Michael Büttner). Map (`.MAP`), area (`.ARE`), and music (`.TFX`) files retain Amiga **big-endian** byte order and 50 Hz Paula-clock (`3,579,545 Hz`) TFMX timing.
- **Music & SFX:** Rudi Stember (TFMX)
- **Compiler & Runtime:** Borland Pascal 7.0 16-bit DPMI Protected Mode (`START.EXE` NE executable, packaged inside `PCKELL.SET`) linked with hand-written 386 x86 assembly modules (`Code3` game engine & Mode X blitters, `Code4` SUN-PROJECT Sound Blaster mixer & TFMX player).

---

## Original Floppy Disk Inventory (`/original/`)

These 4 files (718,999 bytes total — fitting a single 720 KB DD floppy disk) are the exact distribution written by `SETUP.EXE`'s *"Spiel kopieren"* routine:

| File | Size (bytes) | Role |
|---|---:|---|
| `PCKELL.SET` | 668,643 | PKZIP 1.x (Implode) archive containing `APPEND.LST`, `SRB.LST`, and `PCKELL.PRE` (**all 181 game assets & binaries**) |
| `SETUP.EXE` | 46,960 | Original DOS installer, floppy copier, and Sound Blaster configurator |
| `READ.ME` | 3,343 | Original German manual, troubleshooting, and CLI hints (`-I`, `+P`) |
| `KELLOGG.INI` | 53 | Sound Blaster hardware configuration (`[SB]` / `[SOUND]`) |

---

## Analysis Methodology & Provenance

- **REA (`rea-agents@7.0.0`)**: Used for archive inspection (`inspect-artifact` on `PCKELL.SET`) and binary inspection on `START.EXE` extracted from `PCKELL.PRE` (REA reported `START.EXE` as an unsupported NE executable while confirming Ghidra 12.2 native `arm64` decompiler healthy).
- **Ghidra 12.2 Headless (`x86:LE:16:Protected Mode`)**: Full NE segment import of `START.EXE` (from `PCKELL.SET`), internal relocation recovery, and iterative entity/audio jump-table discovery across all 5 code segments and `Data6`.
- **Executable Verification**: Every format specification is validated directly against `original/PCKELL.SET` via [`verify_assets.py`](./reference/verify_assets.py) (`181/181` `PCKELL.PRE` entries: `77/77` `.PCC`, `19/19` `.ICO`, `32/32` `.SRB` = 313 raw / 462 total frames, `22/22` `.MAP` + `.ARE` with `0` unparsed bytes, `3/3` `.TFX`/`.SAM`), visually confirmed via rendered PNGs, and verified in `DOSBox-X 2026.12.01`.
