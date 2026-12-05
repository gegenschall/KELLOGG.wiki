# 07 — UI, Menus, Overworld Map (`KARTE`), HUD & Dialogs

> Back to [Index](Home) | Previous: [06 — Enemies & Bosses](06-Enemies-and-Bosses) | Next: [08 — Audio & TFMX](08-Audio-and-TFMX)

---

## 1. Intro Sequence (`Code2`)

Skipped entirely by `-I`. Pressing **Fire/Space** skips the current screen; pressing **`ESC`** sets `Data6:0x720a = 1` and skips **all** remaining intro screens.

1. **Rauser Advertainment Logo (`FUN_1008_157d`, skipped by `-R`):** Mode 12h (`640×480×16`), displays `RAUSER1.PCC` (`182×46`), `RAUSER2.PCC` (`228×21`), `RAUSER3.PCC` (`16×55`) with hardware CRTC split-screen reveal over 54 frames, triggers `TITEL2` subsong `0` at frame 45, flashes white (4 f), fades back (20 f), holds 100 f.
2. **Factor 5 Logo (`FUN_1008_1305`):** Mode 13h, `FACTOR5.PCC` (`320×199`) + `TITEL2` subsong `1`, fades in 20 f, holds 280 f (~4 s), fades out 20 f.
3. **Kellogg's Logo & Hi-Res Title (`FUN_1008_17a6`):** Plays `TITEL` subsong `0`. Shows `KELLOGGS.PCC` (`320×200`) with palette `0x20..0x2F` initially white, cross-fades to full color over 70 f (skipped by `-T`). Unless `-T` is set, switches to **360×480 Mode X** and reveals `KELL256A..D.PCC` via a 2-pass interlaced curtain wipe, then waits for keypress.
4. **Freeware / Copyright Notice (`FUN_1008_0bdb`):** Displays `MENU.PCC` top 160 px + 11 lines of German freeware notice (`"DIESES SPIEL IST INNERHALB DEUTSCHLANDS FREI KOPIERBAR..."`, Hotline `07121-930983`) in `FON_1`/`FON_1B`, waits for keypress, fades out 35 f.

---

## 2. Main Menu, Options, Manual, High Scores & Sound Test (`Code2`)

- **Main Menu (`FUN_1008_395c`):** Mode 13h, draws `MENU.PCC` (top 160 px) + `PARTY1.PCC` (`54×55` at `30, 80`) + `PARTY2.PCC` (`66×51` at `220, 83`). Bottom 40 px cycles 12 rolling credit blocks (`"FREEGAMES #3"` .. `"BEI KELLOGG UWE DITTMAR"`) every 140 frames (`FUN_1008_1e67`).
  - Five centered `FON_2` (`16×15`) menu items at `x = 160`:
    1. `HIGHSCORES` (`y = 45`) → `FUN_1008_25bd()` (8-entry table)
    2. `ANLEITUNG` (`y = 60`) → `FUN_1008_2ab5()` (3 text pages: Joystick, Keyboard, Special abilities) → launches Tutorial Level 0 (`W1L0`)
    3. `OPTIONEN` (`y = 75`) → `FUN_1008_360a()`: **only** 3 toggles: `MUSIK EIN/AUS` (`9ef4`), `EFFEKTE EIN/AUS` (`9ef5`), `EXIT` (no joystick calibration or difficulty menu)
    4. `START` (`y = 90`, default) → starts Level 1 (`W1L1`)
    5. `QUIT` (`y = 110`) → cleanly restores text mode `0x03` and exits
- **Hidden Sound Test (`FUN_1008_322b`, unlocked by typing `ILOVEKELLOGGS` on Main Menu):** Cycles and plays all 14 `ONGAME2.TFX` subsongs (`0..13`), `"STOP MUSIK"`, and `"FX 0"`..`"FX 14"`.
- **High Score Entry (`FUN_1008_2354`):** Triggered automatically upon returning to Main Menu after a game (`level != 0`) if score beats rank #8; lets player enter up to 8 uppercase letters and writes encrypted `HISCORE.DAT` (see [01 — Architecture](01-Architecture#6-hiscoredat-binary-format--encryption)).
- **Post-Level Bonus Tally (`FUN_1008_3d1a`):** Plays `ONGAME2` subsong `10` (`SCORE`). Shows current character's `ITE0..3.PCC` and `FAC0..3.PCC`, counts down collected flakes adding **`+10 pts`** each (SFX `13` every 6 ticks, extra life every `10,000` pts with SFX `12`), then reveals collected vitamins (`VIT1..6.PCC`, SFX `11`; collecting all `vitamin_count` awards **`+1 Extra Life`**).
- **Boss Clear Tally (`FUN_1008_4133`):** Announces freed friend (`"DU HAST COCO BEFREIT!"` / `"DU HAST TOUCAN SAM BEFREIT!"` / `"DU HAST DEN DRACHEN BESIEGT!"`), awards `5,000 / 10,000 / 15,000` pts; after Level 21 calls `FUN_1008_108a()` (**5-Page Victory & Full Credits Screen** with `TITEL` subsong `1`).

---

## 3. Overworld Map (`KARTE.PCC` + `KARTE0..9.PCC`, `FUN_1000_1494`)

- **Linear Progression:** 21 sequential nodes (`Level 1..21`; Tutorial Level 0 skips the map). No branching paths exist on the map. Plays `TITEL` subsong `1`.
- **Map Sprites:**
  - `KARTE.PCC` (`320×200`): Background island map.
  - `KARTE0` (`10×7`, active node) / `KARTE2` (`10×7`, completed node).
  - `KARTE1` (`6×4`, active stepping-stone) / `KARTE3` (`6×4`, completed stepping-stone).
  - `KARTE4..7` (blinking 16-frame character icon indexed by `b564`: `4`=Tony, `5`=Smacks, `6`=Toucan, `7`=Coco).
  - `KARTE8.PCC` (`34×37` drawn at `(190, 134)`): World 2 unlock overlay (`level > 7`).
  - `KARTE9.PCC` (`62×33` drawn at `(48, 100)`): World 3 unlock overlay (`level > 14`).
- **Animation:** Advances one stepping-stone every `25` frames (skipped if returning via `ESC`). Data stored at `Data6:0x68de..0x6ed9` (`screen_y = 202 - y_raw`):

| Lvl | Code | Name | Node `(x, y)` | Char Icon `(x, y)` | Trail Stepping Stones `(x, y)` |
|---:|:---|:---|---|---|
| 1 | `W1L1` | Naturlevel 1 | `(58, 162)` | `(53, 146)` | *(start)* |
| 2 | `W1L2` | Naturlevel 2 | `(113, 167)` | `(108, 151)` | `(68,165),(74,166),(81,166),(87,167),(94,167),(101,167),(107,167)` |
| 3 | `W1L3` | Naturlevel 3 | `(131, 137)` | `(126, 121)` | `(119,161),(122,155),(125,149),(128,144)` |
| 4 | `W1L4` | Naturlevel 4 | `(147, 165)` | `(142, 149)` | `(139,144),(142,150),(144,155),(146,160)` |
| 5 | `W1L5` | Naturlevel 5 | `(160, 155)` | `(155, 139)` | `(155,162)` |
| 6 | `W1L6` | Naturlevel 6 | `(177, 160)` | `(172, 144)` | `(168,158),(173,160)` |
| 7 | `W1L7` | Krokodil | `(202, 161)` | `(197, 145)` | `(187,163),(192,163),(197,163)` |
| 8 | `W2L1` | Jungellevel 1 | `(223, 127)` | `(218, 111)` | `(211,163),(215,160),(217,155),(218,149),(218,143),(220,137)` |
| 9 | `W2L2` | Jungellevel 2 | `(210, 106)` | `(205, 90)` | `(226,123),(226,117),(224,111),(219,109)` |
| 10 | `W2L3` | Jungellevel 3 | `(189, 106)` | `(184, 90)` | `(204,109),(199,109)` |
| 11 | `W2L4` | Jungellevel 4 | `(163, 111)` | `(158, 95)` | `(184,108),(178,110),(172,112)` |
| 12 | `W2L5` | Jungellevel 5 | `(137, 111)` | `(132, 95)` | `(158,113),(153,113),(147,113)` |
| 13 | `W2L6` | Jungellevel 6 | `(112, 111)` | `(107, 95)` | `(132,113),(127,113),(121,113)` |
| 14 | `W2L7` | Schlange | `(65, 121)` | `(60, 105)` | `(107,113),(102,116),(97,118),(92,120),(86,121),(80,122),(74,123)` |
| 15 | `W3L1` | Burglevel 1 | `(50, 89)` | `(45, 73)` | `(65,116),(63,110),(61,104),(56,99)` |
| 16 | `W3L2` | Burglevel 2 | `(83, 72)` | `(78, 56)` | `(58,89),(63,86),(68,82),(73,79),(78,75)` |
| 17 | `W3L3` | Burglevel 3 | `(136, 63)` | `(131, 47)` | `(92,73),(98,72),(103,72),(108,71),(113,70),(119,68),(125,67),(131,65)` |
| 18 | `W3L4` | Burglevel 4 | `(179, 55)` | `(174, 39)` | `(144,64),(149,63),(154,62),(159,61),(164,60),(169,59),(174,58)` |
| 19 | `W3L5` | Burglevel 5 | `(237, 59)` | `(232, 43)` | `(188,57),(194,57),(200,60),(206,64),(212,67),(218,67),(224,66),(229,63),(223,61)` |
| 20 | `W3L6` | Burglevel 6 | `(250, 68)` | `(245, 52)` | `(245,64)` |
| 21 | `W3L7` | Endgegner | `(259, 44)` | `(254, 28)` | `(256,65),(255,58),(256,51)` |

---

## 4. Character Switcher (`WECH_1..8.PCC`, `FUN_1008_2e6c`)

- **Display Order Quirk:** Internal IDs (`Data6:0xb564`) are `0=Tony, 1=Smacks, 2=Toucan Sam, 3=Coco`, but the switch UI displays **`TONY  SMACKS  COCO  TOUCAN`** at `x = 40, 100, 160, 220`, `y = 70` — swapping `2 ↔ 3` on entry and exit!
- **Portraits:** `WECH_1..4.PCC` (unlocked), `WECH_5..8.PCC` (locked/greyed). `WECH_9.PCC` is unused.
- **Unlock Progression:** Levels `0..7` → Tony + Smacks (`0x03`); Levels `8..13` → +Coco (`0x07`); Levels `14..21` → +Toucan Sam (`0x0F`).
- **Forced Start Characters (`FUN_1000_1494`):** `W1L0/W1L1` → Tony (`0`); `W1L7` → Smacks (`1`); `W2L1/W2L7` → Coco (`3`); `W3L1` → Toucan Sam (`2`).

---

## 5. Chocos Dialog System (`FUN_1000_20ce`, `1be7`, `1f07`)

- Pauses gameplay, switches music to `TITEL` subsong `2`, draws a 9-slice frame (`FRA_*.PCC`) at `(x=16, y=32, 18×7 tiles)` with animated `CHOCOS.PCC` (`80×80` at `(32, 48)`) + eye/mouth/hand overlays (`CHOCOS2..10.PCC`), and renders word-wrapped uppercase `FON_1`/`FON_1B` text (max 19 chars/line) with `- BUTTON WEITER -` / `- BUTTON ENDE -`.
- **All 63 verbatim German dialogs** (with trigger IDs and `Data6` offsets) are cataloged in **[reference/chocos-dialogs.md](Reference-Chocos-Dialogs)**.

---

## 6. In-Game HUD (`GAMEBAR.PCC` `320×25` + `GAMEBAR.SRB`, `FUN_1010_474d`)

Displayed in the bottom split-screen band (`screen_y = 176..199`; coordinates below are local to the `320×25` bar):

| Element | Variable | Local `(x, y)` | `.SRB` IDs & Behavior |
|---|---|---|---|
| **Cereal Icon** | Active char `.SRB` | `(58, 5)` | `0x030` |
| **Flakes Counter** (3 digits) | `Data6:0xc7fe` | `(75, 6)`, `(83, 6)`, `(91, 6)` | `0x1F4 + digit` (`0..9`) |
| **Keys** (3 slots) | `Data6:0xc806` (bits 0, 1, 2) | `(106, 4)`, `(122, 4)`, `(138, 4)` | Held: `0x203` (bit 0), `0x204` (bit 1), `0x202` (bit 2); empty: `0x206` + `0x200` at `x+8` |
| **Score** (6 digits) | `Data6:0xc7f6` (`uint32`) | `(162..202, 6)` (step `8 px`) | `0x1F4 + digit` |
| **Energy / Hearts** (6 hearts = 12 half-hearts) | `Data6:0xc7fa` (`0..12`) | Row 1: `(218, 4), (228, 4), (238, 4)`<br>Row 2: `(218, 13), (228, 13), (238, 13)` | `0x1FE` full, `0x1FF` half, `0x200` empty (animates 1 half-heart/frame) |
| **Character Face** | Active char `.SRB` | `(254, 5)` | `0x031` |
| **Lives** (1 digit) | `Data6:0xc7fc` (clamped `0..9`) | `(272, 6)` | `0x1F4 + min(lives, 9)` |
| **Timer (`M:SS`)** | `Data6:0xb572` (`599..0` s) | `M`: `(288, 6)` \| `SS`: `(299, 6), (307, 6)` | `0x1F4 + digit` |

*(Vitamins are not shown on the in-game HUD; they appear on the post-level bonus tally.)*
