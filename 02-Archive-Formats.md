# 02 — Archive Format (`PCKELL.SET` & `PCKELL.PRE`)

> Back to [Index](Home) | Previous: [01 — Architecture](01-Architecture) | Next: [03 — Graphics & Rendering](03-Graphics-and-Rendering)

Every game asset and binary ships inside a single file on the original 720 KB floppy disk: **`PCKELL.SET`** (668,643 bytes). Reading `PCKELL.SET` directly gives you clean, uncompressed raw pixel sprites (`.SRB`) and every tile, image, level, area, music, and audio sample file with zero DOS installer steps required.

---

## 1. `PCKELL.SET` Outer Container (PKZIP 1.x)

`PCKELL.SET` is a standard **PKZIP 1.x archive** (`PK\x03\x04`) compressed using **Method 6 (Implode)** (note: Python's built-in `zipfile` lacks Implode support, whereas Info-ZIP `unzip`, `7z`, `libarchive`, Rust `zip`/implode, or a ~150-line Shannon-Fano/LZ77 Implode decoder unpack it cleanly).

It contains exactly **3 members**:

| Member | Uncompressed Size | Role |
|---|---:|---|
| `APPEND.LST` | 1,945 B | Ordered list of the 178 game asset filenames (using `.BOB` names for the 32 sprites) |
| `SRB.LST` | 314 B | Ordered list of the 32 `.SRB` raw source sprite filenames |
| `PCKELL.PRE` | 2,328,934 B | Flat sequential packfile containing **all 181 files** (178 game assets + 3 DOS binaries) |

---

## 2. `PCKELL.PRE` Flat Packfile Layout

`PCKELL.PRE` (2,328,934 bytes uncompressed) is a sequential stream of 181 length-prefixed records with no header and no trailing directory — parse until exact EOF (`offset == 2,328,934`):

```c
// Repeated 181 times until exact EOF (0x238966 == 2,328,934):
struct PreEntry {
    uint8_t  name_len;          // Borland Pascal string[255] length byte (1..12)
    char     name_buf[255];     // Uppercase 8.3 ASCII filename in [0..name_len-1]; remainder is uninitialized padding
    uint32_t file_size;         // Little-endian payload byte length
    uint8_t  data[file_size];   // Raw file bytes
};
```

### Asset Lookup Convention
Inside `START.EXE`, asset loading calls pass `"GAMEDATA\<NAME>"` (e.g., `"GAMEDATA\W1L1.MAP"`, `"GAMEDATA\TONY.BOB"`). Strip the leading `"GAMEDATA\"` prefix, uppercase the name, and map `.BOB` requests to the corresponding `.SRB` member in `PCKELL.PRE`.

---

## 3. Complete `PCKELL.PRE` File Inventory (181 Files)

| Extension | Count | Format | Description |
|---|---:|---|---|
| `.SRB` | 32 | Raw Indexed Sprites | Source sprites (**313 raw frames → 462 frames** with `+50` horizontal mirrors): 4 playable characters (`TONY`, `SMACKS`, `TOUCAN`, `COCO`), 4 cereals (`FROSTIES`, `SMACKIES`, `LOOPS`, `COCOPOPS`), 14 enemies (`A..L, N, O`), `BLUME`, `WOLKE`, `VITAMIN`, `PLATFW1`, `KEYS`, `GAMEBAR`, `DOORS`, 3 bosses (`KROKO`, `BOSSNAKE`, `DRAGON`) |
| `.PCC` | 77 | PCX v5 (8-bit RLE) | Screens (`MENU`, `KARTE`, `KELLOGGS`, `FACTOR5`, `KELL256A..D`), logos (`RAUSER1..3`), HUD (`GAMEBAR`), fonts (`FON_1`, `FON_1B`, `FON_2`), Chocos UI (`CHOCOS*`, `FRA_*`), overworld/switch icons (`KARTE0..9`, `WECH_1..9`, `FAC0..3`, `ITE0..3`, `VIT1..6`, `PARTY1..2`), and 8 palette-only `1×1` files (`W1..W3`, `TONY`, `SMACKS`, `TOUCAN`, `COCO`, `ANTS`) |
| `.ICO` | 19 | Raw Row-Planar 16×16 | World tilesets (`W1..W3.ICO`, 400 tiles each), animated blocks (`W1..W3ANI.ICO`, 21 tiles each), character collectibles (`{FROS,SMAC,LOOP,COCO}_W{1,2,3}.ICO`, 27 tiles each), snake boss tiles (`W2SNAKE.ICO`, 32 tiles) |
| `.MAP` | 22 | `TLE1` Big-Endian | 22 level tilemaps (`W1L0..W1L7`, `W2L1..W2L7`, `W3L1..W3L7`) |
| `.ARE` | 22 | Big-Endian Area Data | 22 level headers, water height, 32 spawn points, 64×64 spatial grid & entity lists |
| `.TFX` | 3 | Hybrid PC TFMX | Music & SFX score data (`ONGAME2.TFX`, `TITEL.TFX`, `TITEL2.TFX`) |
| `.SAM` | 3 | Signed 8-bit Raw PCM | TFMX sample banks (`ONGAME2.SAM`, `TITEL.SAM`, `TITEL2.SAM`) |
| `.EXE` / `.OVL` | 3 | DOS Binaries | `START.EXE` (148,480 B), `RTM.EXE` (108,686 B), `DPMI16BI.OVL` (65,312 B) — original DOS runtime binaries, not needed by a modern reimplementation |

*(Note: `WECH_9.PCC` is present in `PCKELL.PRE` but never loaded by `START.EXE`.)*
