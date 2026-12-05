# 01 — Architecture, Startup, Cheats & Persistence

> Back to [Index](Home) | Next: [02 — Archive Format](02-Archive-Formats)

---

## 1. `START.EXE` Binary & Segment Layout

`START.EXE` (148,480 bytes, packaged inside `original/PCKELL.SET` → `PCKELL.PRE`) is a **Borland Pascal 7.0 16-bit Protected-Mode NE executable** (`e_lfanew = 0x0E3E`, Linker 6.1, Target OS = 1, `CS:IP = 1:13A1`, `SS:SP = 7:7530`, `autoDS = 6`, imports `KERNEL` and `RTM`).

All addresses throughout this documentation use Ghidra's NE selector mapping:

| Ghidra Block | Selector | File Offset | Init Size | Alloc Size | Role |
|---|---|---:|---:|---:|---|
| `Code1` | `1000:xxxx` | `0x000F00` | `0x3E99` (16,025) | `0x3E99` | Entry point (`1000:13a1`), CLI flags, memory check, main gameplay supervisor (`FUN_1000_094f`), cheat mode, Overworld Map (`KARTE`), Chocos dialog engine, PCX/palette loader, `HISCORE.DAT` I/O, Borland `Crt` unit |
| `Code2` | `1008:xxxx` | `0x005E00` | `0x430D` (17,165) | `0x430D` | Intro logos, Main Menu, hidden Sound Test, Options, Manual (`Anleitung`), High Score UI, Character Switcher (`WECH_`), post-level & boss bonus tallies, 5-page Victory Credits |
| `Code3` | `1010:xxxx` | `0x00AD00` | `0xB6B6` (46,774) | `0xB6B6` | Core gameplay engine (hand-written 386 x86 assembly + Pascal wrappers): physics, entities, AI, all 3 bosses, `.MAP`/`.ARE`/sprite/`.ICO` loaders, VGA Mode X ring-buffer renderer, `GAMEBAR` HUD, IRQ0/IRQ9/joystick |
| `Code4` | `1018:xxxx` | `0x017900` | `0x3501` (13,569) | `0x3501` | `KELLOGG.INI` parser, SUN-PROJECT Sound Blaster 8-bit software mixer, TFMX v1.5/Pro player, asset VFS |
| `Code5` | `1020:xxxx` | `0x01B600` | `0x1BA5` (7,077) | `0x1BA5` | Borland Pascal 7.0 `System` RTL |
| `Data6` | `1028:xxxx` | `0x01D300` | `0x7048` (28,744) | `0xDA8C` (55,948) | Initialized globals (`0x0000..0x7047`: level names, song names, 63 Chocos dialogs, animation tables, map coordinates, CRTC tables) + BSS (`0x7048..0xDA8B`) |
| `Data7` | `1030:xxxx` | — | `0` | `0x7530` (30,000) | Stack segment (`SS:SP`) |

---

## 2. Startup Initialization Sequence (`entry` @ `1000:13a1`)

1. **DPMI & CRT Init:** `INITTASK()` → `FUN_1020_0007()` (Borland RTL) → `FUN_1000_386b()` (`Crt` unit).
2. **Asset Pack Mount (`FUN_1018_33e8`):** Prints German loading notice (`"Spiel ist geladen. Bitte um ein wenig Geduld..."`) and indexes all 178 game assets (in a reimplementation, read directly from `PCKELL.SET` → `PCKELL.PRE`, stripping the `"GAMEDATA\"` 9-char prefix used by `START.EXE` asset lookup calls).
3. **Globals, High Scores & CLI (`FUN_1000_3588`):**
   - Attempts to load runtime save `HISCORE.DAT` via `FUN_1000_344f()`; when absent (such as on a fresh install from floppy) or invalid, initializes the 8 hardcoded default entries via `FUN_1000_318b()`.
   - Allocates core engine buffers (entity pool `0x1E00`, tile props `0x800`, etc.) and sets defaults: music ON (`Data6:0x9ef4 = 1`), SFX ON (`Data6:0x9ef5 = 1`), cheat mode OFF (`Data6:0xc9e0 = 0`), Rauser logo ON (`9ede = 1`), title hi-res ON (`9edf = 1`), skip intro OFF (`9ee0 = 0`), Pel Panning fix OFF (`9efa = 0`).
   - Parses CLI arguments `-R`, `-T`, `-I`, `+P`.
4. **Palette Preload (`FUN_1000_2eed`):** Clears the 128-slot `.PCC` image table (`Data6:0x8ef2`), allocates 18 × 1,024-byte palette buffers (`9e8c..9ed0`), and loads 16 palettes from the `.PCC` assets.
5. **Sound Config (`FUN_1018_06d1`):** Parses `KELLOGG.INI` and checks `ParamStr(1) == "-S"`.
6. **Engine & Menu Init:** `FUN_1010_2818()` (engine/sprite tables) and `FUN_1008_42f8()` (menu credit scroller).
7. **Persistent Asset Load, Memory Check & Hardware Benchmark (`FUN_1000_0210`):**
   - Calls `FUN_1008_034f()` to preload all persistent `.PCC` sprites (`ITE0..3`, `FAC0..3`, `FON_1`, `FON_1B`, `FON_2`, `PARTY1..2`, `MENU`, `CHOCOS*`, `FRA_*`, `VIT1..6`, `GAMEBAR`, `FACTOR5`, `KELL256A..D`, `KELLOGGS`, `RAUSER1..3`).
   - **Free Heap Check (`1000:0219..036d`):** Requires `MemAvail >= 560,000` (`0x00088B80`) bytes after persistent assets load; otherwise prints the German insufficient-XMS message and exits.
   - Allocates a 128 KB DPMI global block (`Data6:0xb594`) for the 500-tile `.ICO` bank.
   - **CPU/VRAM Benchmark (`FUN_1010_aaff`):** Times 4,000 CPU iterations (`Data6:0x9ef6`), 1,000 VRAM writes (`Data6:0x9ef8`), and all 399 VGA scanline timestamps (`Data6:0xa944`) using PIT Channel 2 (`0x42`). Dynamically selects the software audio mixing rate (`20,000` / `12,000` / `8,000 Hz`; see [08 — Audio & TFMX](08-Audio-and-TFMX#2-sound-blaster-software-mixer-10180a111c83)).
   - Hooks IRQ0 (`INT 08h` → `1010:aa19`) via `FUN_1010_aae4()`.

---

## 3. Command-Line Flags

| Flag | Case-Sensitive? | Parsed At | Variable | Exact Behavior |
|---|---|---|---|---|
| `-I` / `-i` | No | `1000:366f..3795` (any arg) | `Data6:0x9ee0 = 1` | Skips the **entire** intro sequence (Rauser, Factor 5, Kellogg's, hi-res title, legal notice) straight to the Main Menu. |
| `-R` / `-r` | No | `1000:366f..3795` (any arg) | `Data6:0x9ede = 0` | Skips only the Rauser Advertainment animated logo (`FUN_1008_157d`). |
| `-T` / `-t` | No | `1000:366f..3795` (any arg) | `Data6:0x9edf = 0` | Skips the Kellogg's logo second fade phase and the `360×480` hi-res title screen (`KELL256A..D.PCC`). |
| `+P` / `+p` | No | `1000:366f..3795` (any arg) | `Data6:0x9efa = 1` | **VGA Pel Panning Fix** (`1010:ad96..ada7`): shifts Attribute Controller reg `0x13` value right by 1 (`0..3` instead of `0, 2, 4, 6`) for non-standard SVGA clones that stutter during scrolling. |
| `-S` | **Yes (uppercase, `ParamStr(1)` ONLY)** | `1018:09e1..0a09` | `Data6:0x8da0 = 0` | Disables the sound driver completely, ignoring `KELLOGG.INI`. |

---

## 4. Top-Level Application State Machine

```mermaid
stateDiagram-v2
    [*] --> Startup: entry (1000:13a1)
    Startup --> Intro: -I not set
    Startup --> MainMenu: -I set
    Intro --> MainMenu: Logos + Title + Notice (ESC skips all)

    MainMenu --> HighScores: HIGHSCORES (0)
    HighScores --> MainMenu
    MainMenu --> Options: OPTIONEN (2)
    Options --> MainMenu
    MainMenu --> SoundTest: Type ILOVEKELLOGGS
    SoundTest --> MainMenu
    MainMenu --> Manual: ANLEITUNG (1)
    Manual --> Gameplay: Level 0 (W1L0, skips KARTE)
    MainMenu --> OverworldMap: START (3), Level 1 (W1L1)
    MainMenu --> [*]: QUIT (4)

    OverworldMap --> MainMenu: ESC
    OverworldMap --> Gameplay: Fire / Space

    Gameplay --> Pause: P key
    Pause --> Gameplay
    Gameplay --> ChocosDialog: Hit ? tile (0x69)
    ChocosDialog --> Gameplay
    Gameplay --> CharSwitch: Enter Switch Door (tid 199)
    CharSwitch --> Gameplay
    Gameplay --> CheatLevelSelect: Cheat key 4
    CheatLevelSelect --> OverworldMap: Pick level 0..21

    Gameplay --> OverworldMap: ESC (if lives > 1; lvl 0 -> MainMenu)
    Gameplay --> GameOver: Lives == 0 OR ESC on last life (lives == 1)
    Gameplay --> BonusTally: Level Clear (c9c8 == -1)
    BonusTally --> OverworldMap: Next level (1..20)
    BonusTally --> VictoryCredits: Level 21 (Dragon) cleared
    VictoryCredits --> HighScoreEntry
    GameOver --> HighScoreEntry
    HighScoreEntry --> MainMenu: Save HISCORE.DAT
```

### Notable Original Engine Quirks
- **ESC on Last Life (`Code1.c:553`):** Pressing `ESC` during gameplay normally restores saved level-start score/items and returns to `KARTE` **without losing a life** (matching `READ.ME`). However, the condition `(c9d2 == 0 || lives != 1)` evaluates false when `lives == 1`, so pressing `ESC` on your **last life** triggers an **immediate Game Over** (`lives = 0`, `FUN_1008_2d34`).
- **Level Start Snapshot (`FUN_1000_0773`):** Score (`Data6:0x9ee8`) and total items (`Data6:0x9ee6`) are snapshotted when entering a level and restored upon dying or pressing `ESC`, preventing score/item farming by dying repeatedly.

---

## 5. Secret Cheat Codes & In-Game Debug Hotkeys

### Main Menu Typed Codes (`FUN_1008_395c`, `1008:3a7b..3b7e`)
The Main Menu maintains a 15-character rolling uppercase buffer (`Data6:0x71fa`) mapped through a **German QWERTZ** scancode table (`Code2:38d3 = "QWERTZUIOPASDFGHJKLYXCVBNM,.-"`, so physical `Y` and `Z` are swapped on US keyboards):

| Code | Code2 Offset | Effect |
|---|---|---|
| `PCENGINEBYNEON` | `1008:3924` | Sets `Data6:0xc9e0 = 1` (**Cheat Mode Enabled** for the remainder of the session). |
| `SMACKSAREGREAT` | `1008:3915` | Sets `Data6:0xc896 = 3` (**6 starting lives** instead of 3: `lives = 3 + c896`). |
| `ILOVEKELLOGGS` | `1008:3907` | Immediately opens the hidden **Sound & Music Test Menu** (`FUN_1008_322b`: 14 `ONGAME2` tracks + SFX `0..14`). |

### In-Game Cheat Hotkeys (`1000:0d1f..0d66`, active when `Data6:0xc9e0 != 0`)
There is **no** passive god mode or infinite lives flag — Cheat Mode enables 4 number-row hotkeys:

| Key | Scancode (`c898`) | ASM (`Code1`) | Effect |
|---|---|---|---|
| `1` | `0x02` | `MOV [0xc7fa], 0xc` | **Full Health** (12 half-hearts = 6 full hearts). |
| `2` | `0x03` | `MOV [0xc9c8], 0xffff` | **Instant Level Clear** (plays victory fanfare, opens bonus tally, advances level). |
| `3` | `0x04` | `MOV byte [0xc806], 0x7` | **Grant All 3 Keys** (sets Red + Green + Blue bits `0b111`). |
| `4` | `0x05` | `MOV [0xc9e2], 0xffff` | **Level Select Screen** (`1000:0d78..0f60`): switches to DOS text mode `0x03` (`"Willkommen im Kellogg's Cheat-Mode"`), **Up/Down** cycles levels `0..21` (wrapping), **Space/Fire** warps immediately. |

---

## 6. Runtime `HISCORE.DAT` Format & Hardcoded Defaults

`HISCORE.DAT` is not shipped on the floppy disk; it is created/updated at runtime by `FUN_1000_32dc` and loaded by `FUN_1000_344f` (always **130 bytes**):

```c
struct HiscoreRecord {          // 16 bytes (packed, little-endian)
    uint8_t  name_len;          // 0..8 (Pascal string length)
    char     name[8];           // CP437 uppercase name (zero-padded)
    uint32_t score;             // uint32 LE
    uint16_t total_items;       // uint16 LE (total flakes collected)
    uint8_t  level_reached;     // 1..21 (clamped to 21 if 22)
};

struct HiscoreFile {            // 130 bytes total
    uint8_t  encrypted[128];    // 8 x HiscoreRecord, XOR-obfuscated
    uint16_t checksum;          // sum(encrypted[0..127]) & 0xFFFF
};
```

### Symmetric XOR Obfuscation
For byte index `i` in `0..127`:
```python
key = ((i % 32) - 0x38) & 0xFF   # i.e. 0xC8..0xE7 repeating every 32 bytes
plaintext[i] = encrypted[i] ^ key
```
The 16-bit checksum is calculated over the **encrypted** bytes (`sum(encrypted) & 0xFFFF`). When `HISCORE.DAT` is absent or corrupt, `FUN_1000_318b` populates the 8 hardcoded defaults:

| Rank | Name | Score | Total Items | Level |
|---:|---|---:|---:|---:|
| 1 | `MATTHIAS` | 100,000 | 5,000 | 20 |
| 2 | `JAN` | 80,000 | 4,000 | 17 |
| 3 | `MARC` | 60,000 | 3,000 | 14 |
| 4 | `MICHAEL` | 40,000 | 2,000 | 12 |
| 5 | `URTE` | 20,000 | 1,000 | 10 |
| 6 | `PETER` | 10,000 | 700 | 8 |
| 7 | `ANTONY` | 5,000 | 400 | 6 |
| 8 | `BORIS` | 2,500 | 200 | 4 |

---

## 7. `KELLOGG.INI` Configuration (`FUN_1018_06d1`)

Plain ASCII INI file on the floppy disk (CRLF, max 20 chars/line, case-insensitive via `UpCase`):

```ini
[SB]
Adr=544
DMA=1
IRQ=7

[SOUND]
DRIVER=SB
```

- **Defaults:** Sound OFF (`Data6:0x8da0 = 0`), Base Port `544` (`0x220`, **decimal** in INI → `8da2`), IRQ `7` (`8da4`), DMA `1` (`8da6`).
- **Only Sound Blaster is active:** `DRIVER=SB` sets `Data6:0x8da0 = 1`. Fresh floppy copies made by `SETUP.EXE` initialize `DRIVER=none`.
