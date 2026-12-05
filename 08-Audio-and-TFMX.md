# 08 — Audio, Sound Blaster Mixer & TFMX Music/SFX

> Back to [Index](Home) | Previous: [07 — UI, Menus & Overworld](07-UI-Menus-and-Overworld)

All music and sound effects use Chris Hülsbeck's **TFMX v1.5 / Pro** synthesizer architecture (composed by Rudi Stember), mixed in software into 4 Amiga-style channels by Marc Kamradt's **SUN-PROJECT** Sound Blaster driver (`Code4` `1018:0a11..277c`).

---

## 1. `KELLOGG.INI` & Hardware Configuration (`FUN_1018_06d1`)

- Parses `[SB]` (`Adr=<decimal>`, `DMA=<dec>`, `IRQ=<dec>`) and `[SOUND]` (`DRIVER=SB`).
- Defaults: disabled (`Data6:0x8da0 = 0`), Port `544` (`0x220`), IRQ `7`, DMA `1`.
- Despite a leftover header string at `1018:0a2f` (`"Pro Audio Spektrum Plus Driver Version 0.05ß"`), `START.EXE` **only** supports Sound Blaster 8-bit DMA mono output.

---

## 2. Sound Blaster Software Mixer (`1018:0a11..1c83`)

- **Command Dispatcher (`FUN_1018_0a11`):** Indexes jump table `Code4:0x0a78` by `(AH + 1) * 2`:
  - `AH = 0` (`1018:1a10`): Mixes active channels into a **1,000-byte** circular 8-bit unsigned mono DMA buffer (`16 KB` volume LUT + `4 KB` clipping LUT) and fires the **50.0 Hz** TFMX tick callback (`1018:1d08`) every `sample_rate / 50` samples.
  - `AH = 1 / 2`: Driver init / deinit.
  - `AH = 6` (`1018:1b67`): Uploads raw `.SAM` signed 8-bit PCM bank into the 64 KB sample buffer.
  - `AH = 11` (`1018:1b8d`): Starts/stops 8-bit auto-init ISA DMA on Sound Blaster DSP (`0x40` time constant, `0x14 0xFF 0xFF`).
  - `AH = 12` (`1018:1be2`): Configures **4 channels** and Amiga NTSC Paula base clock **`3,579,545 Hz` (`0x369E9A`)**, computing fixed-point period-to-step divisor `((3579545 << 16) / sample_rate)`.
  - `AH = 16` (`1018:1c43`): Registers `1018:1d08` as the 50.0 Hz (`500` deci-Hz) callback.
- **Dynamic Mixing Sample Rates (`FUN_1000_0210` @ `1000:03af..0423`):** Selected from the startup PIT2 CPU (`Data6:0x9ef6`) and VRAM (`Data6:0x9ef8`) benchmark:
  - **In-game (`Data6:0x8da8`):** `20,000 Hz` (fast) → `12,000 Hz` (`VRAM > 4000` or `CPU > 3000`) → `8,000 Hz` (`VRAM > 7000` or `CPU > 6000`).
  - **Title/Menu (`Data6:0x8daa`):** `20,000 Hz` → `12,000 Hz` (`CPU > 10000`) → `8,000 Hz` (`CPU > 15000`).

---

## 3. Hybrid PC TFMX Format (`.TFX` + `.SAM`) (`1018:1c84..277c`)

Each music bank consists of a `.TFX` score file and a `.SAM` **signed 8-bit raw PCM** sample bank.

### `.TFX` Binary Layout (Hybrid Endianness!)
The PC port uses standard **Amiga big-endian** TFMX v1.5/Pro data **except** for two PC-custom additions at `0x1D0` and `0x200`:

| Offset | Endianness | Size | Description |
|---:|---|---:|---|
| `0x000..0x009` | ASCII | 10 B | Magic: `"TFMX-SONG "` |
| `0x00A..0x0FF` | Big-Endian | 246 B | Standard TFMX header / song text comments |
| `0x100..0x13F` | Big-Endian | 64 B | `uint16 subsong_start[32]` (first trackstep index) |
| `0x140..0x17F` | Big-Endian | 64 B | `uint16 subsong_end[32]` (last trackstep index) |
| `0x180..0x1BF` | Big-Endian | 64 B | `uint16 subsong_tempo[32]` |
| **`0x1D0..0x1D3`** | **Little-Endian (PC!)** | 4 B | `trackstep_offset` (read as `uint16 LE` at `1018:2463`) |
| **`0x1D4..0x1D7`** | **Little-Endian (PC!)** | 4 B | `pattern_ptr_table_offset` (read as `uint16 LE` at `1018:24b1`) |
| **`0x1D8..0x1DB`** | **Little-Endian (PC!)** | 4 B | `macro_ptr_table_offset` (read as `uint16 LE` at `1018:267d`) |
| **`0x200..trackstep_off-1`** | **Big-Endian (PC!)** | `N × 8 B` | **Embedded SFX Descriptor Table** (`FUN_1018_26e4`): `{ uint8 note, uint8 macro, uint8 (vol<<4)\|ch, int8 detune, uint8 0x03, uint8 prio, uint16 duration }` |
| `trackstep_off..` | Big-Endian | var | Standard TFMX 8-track tracksteps, pattern pointer table, macro pointer table (31 macro opcodes `0x00..0x1E` @ `Data6:0x6366`), patterns & macros |

### Verified `.TFX` / `.SAM` File Inventory

| Bank | `.TFX` Size | `.SAM` Size | `trackstep_off` | Embedded SFX Slots | Patterns | Macros |
|---|---:|---:|---:|---:|---:|---:|
| `ONGAME2` | 20,108 B | 53,406 B | `0x0290` | 18 (`0x200..0x28F`) | 124 (`0x4C0C`) | 36 (`0x4DFC`) |
| `TITEL` | 4,568 B | 35,358 B | `0x0210` | 2 (`0x200..0x20F`) | 27 (`0x1144`) | 10 (`0x11B0`) |
| `TITEL2` | 724 B | 11,086 B | `0x0200` | 0 | 3 (`0x02C0`) | 2 (`0x02CC`) |

> **Reimplementation Note:** Standard open-source TFMX players (`libtfmx`, `uade`, `tfmxplay`) expect big-endian offsets at `0x1D0..0x1DB`. Simply byte-swap the three `uint32` pointers at `0x1D0..0x1DB` from little-endian to big-endian (and trigger SFX via the 8-byte descriptors at `0x200 + sfx_id * 8` using standard TFMX macro triggering on channel 3) to play all music and SFX cleanly at 44.1/48 kHz!

---

## 4. Complete Subsong Map

| Bank | Subsong | Tracksteps (Tempo) | Sound Test Label (`Data6:0x01de`) | Used In |
|---|---:|---|---|---|
| `TITEL2` | `0` | `0..1` (5) | — | Rauser Logo jingle (frame 45) |
| `TITEL2` | `1` | `2..3` (5) | — | Factor 5 Logo & Rauser lead-in |
| `TITEL` | `0` | `0..15` (2) | — | Kellogg's Logo, Hi-Res Title, Main Menu |
| `TITEL` | `1` | `16..25` (3) | — | Overworld Map (`KARTE`), Char Switch (`WECH_`), Victory Credits |
| `TITEL` | `2` | `26..28` (2) | — | Chocos Dialog (`1000:20ce`), High Score Entry |
| `ONGAME2` | `0` | `0..14` (3) | `URWALD 1` | Jungel Levels 1, 3, 5 (`W2L1`, `W2L3`, `W2L5`) |
| `ONGAME2` | `1` | `15..29` (3) | `URWALD 2` | Jungel Levels 2, 4, 6 (`W2L2`, `W2L4`, `W2L6`) |
| `ONGAME2` | `2` | `30..31` (3) | `TONY` | Tony start/clear fanfare (`335` frames = 4.8 s) |
| `ONGAME2` | `3` | `32..32` (3) | `GAME OVER` | Game Over (`1000:1244`) |
| `ONGAME2` | `4` | `34..45` (2) | `NATUR1` | Tutorial + Natur Levels 2, 4, 6 (`W1L0`, `W1L2`, `W1L4`, `W1L6`) |
| `ONGAME2` | `5` | `46..57` (2) | `NATUR2` | Natur Levels 1, 3, 5 (`W1L1`, `W1L3`, `W1L5`) |
| `ONGAME2` | `6` | `58..70` (2) | `BURG1` | Burg Levels 1, 3, 5 (`W3L1`, `W3L3`, `W3L5`) |
| `ONGAME2` | `7` | `71..81` (3) | `BURG2` | Burg Levels 2, 4, 6 (`W3L2`, `W3L4`, `W3L6`) |
| `ONGAME2` | `8` | `82..87` (3) | `ENDGEGNER` | Boss 1 (`Krokodil`, `W1L7`) & Boss 2 (`Schlange`, `W2L7`) |
| `ONGAME2` | `9` | `88..94` (2) | `ENDGEGNER 2` | Final Boss (`Dragon`, `W3L7`) |
| `ONGAME2` | `10` | `105..111` (2) | `SCORE` | Post-level & Boss Bonus Tally screens |
| `ONGAME2` | `11` | `112..113` (3) | `SMACKS` | Smacks start/clear fanfare (`370` frames = 5.3 s) |
| `ONGAME2` | `12` | `115..116` (3) | `TOUCAN-SAM`* | **Played for Coco (`b564 == 3`, `215` frames = 3.1 s)** in `FUN_1000_094f`! |
| `ONGAME2` | `13` | `118..119` (3) | `COCO`* | **Played for Toucan Sam (`b564 == 2`, `335` frames = 4.8 s)** in `FUN_1000_094f`! |

*\*Quirk: In `FUN_1000_094f` (`1000:0a6c..0a9f`), internal `b564 == 2` (Toucan Sam) plays subsong `13` and `b564 == 3` (Coco) plays subsong `12`, swapped relative to the Sound Test string table at `Data6:0x02da..0x02ef`.*

---

## 5. Complete SFX ID Table (`ONGAME2.TFX` `0x200 + id * 8`)

Triggered by writing `id` to `Data6:0x9efe` and calling `FUN_1018_0679` → `FUN_1018_26e4`. Every SFX plays on **Channel 3**, volume `15`, invoking **Macro `id`**:

| SFX ID | Prio / Dur | `.SAM` Offset & Len | Call Sites | Game Event |
|---:|---|---|---|
| **`0`** (`0x00`) | `0x60` / 14 | `0x00014` (`32` B synth) | `1010:5714` | **Player Jump** |
| `1` (`0x01`) | `0x60` / 14 | `0x00B8C` (`2,812` B) | *(Sound Test only)* | Unused in gameplay |
| `2` (`0x02`) | `0x53` / 6 | `0x01CE0` (`264` B) | *(Sound Test only)* | Unused in gameplay |
| **`3`** (`0x03`) | `0x61` / 21 | `0x01AE0` (`2,012` B) | `1010:5470`, `9475`, `9487` | **Toucan Wing Flap / Krokodil Leap Splash** |
| **`4`** (`0x04`) | `0x48` / 9 | `0x01688` (`1,112` B) | `1010:8733` | **Smacks Underwater Bubble Fire** |
| **`5`** (`0x05`) | `0x61` / 8 | `0x0001E` (`22` B synth) | `1010:7b38` | **Yellow Spring Flower High Bounce** |
| `6` (`0x06`) | `0x58` / 6 | `0x01AE0` (`2,108` B) | *(Sound Test only)* | Unused in gameplay |
| **`7`** (`0x07`) | `0x59` / 7 | `0x00004` (`552` B) | `1010:6981`, `6bea`, `7018`, `738d`, `74f4`, `7817`, `7aa2`, `8df4`, `9583`, `96d3` | **Enemy Stomp/Defeat, Cereal Box Shatter, Boss Hit** |
| **`8`** (`0x08`) | `0x53` / 8 | `0x01688` (`1,112` B) | `1010:85a0`, `86ab` | **Appearing / Crumbling Block Trigger** |
| `9` (`0x09`) | `0x50` / 5 | `0x0B02C` (`8,306` B) | *(Sound Test only)* | Unused in gameplay |
| `10` (`0x0A`) | `0x50` / 5 | `0x0B02C` (`8,306` B) | *(Sound Test only)* | Unused in gameplay |
| **`11`** (`0x0B`) | `0x65` / 31 | `0x02018` (`52` B synth) | `1010:8a2d`, `1008:4017` | **Vitamin Pickup & Bonus Vitamin Reveal** |
| **`12`** (`0x0C`) | `0x64` / 31 | `0x00084` (`20` B synth) | `1010:8ad0`, `a995`, `aa11`, `1008:3f25`, `405e` | **Key Pickup, Milk Star, Giant Flake Heal, Extra Life** |
| **`13`** (`0x0D`) | `0x62` / 5 | `0x0348A` (`16` B synth) | `1010:8494`, `a270`, `1008:3eed` | **Flake Pickup & Bonus Score Tally Tick** |
| **`14`** (`0x0E`) | `0x69` / 47 | `0x00504` (`2,752` B) | `1010:453d`, `4608` | **Player Damage / Hurt** |
| `15` (`0x0F`) | `0x70` / 3 | `0x01840` (`40` B) | *(Unused)* | Unused |
| **`16`** (`0x10`) | `0x70` / 5 | `0x01688` (`1,112` B) | `1010:8d5e` | **Door Open / Warp** |
| `17` (`0x11`) | `0x70` / 5 | `0x02FCE` (`166` B) | *(Unused)* | Unused |
