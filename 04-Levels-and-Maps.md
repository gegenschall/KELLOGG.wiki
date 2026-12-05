# 04 — Levels, Tilemaps (`.MAP`), Areas (`.ARE`) & Collision

> Back to [Index](Home) | Previous: [03 — Graphics & Rendering](03-Graphics-and-Rendering) | Next: [05 — Gameplay & Physics](05-Gameplay-and-Physics)

All `.MAP` and `.ARE` files retain **Amiga 68000 big-endian** byte order on disk and are byte-swapped to little-endian on load (`FUN_1010_15df`, `FUN_1010_1eb8`). Every field below has been verified with **0 unparsed bytes and 0 mismatches across all 22 levels**.

---

## 1. `.MAP` (`TLE1`) File Format (`FUN_1010_15df`)

```c
// Big-endian on disk; exact size == 10 + width * height * 2 (verified 22/22)
struct MapFile {
    char     magic[4];              // 0x00: "TLE1" (loader seeks straight to 0x04)
    uint16_t width;                 // 0x04: map width in 16x16 tiles (BE); Data6:0xb588 = width * 2
    uint16_t height;                // 0x06: map height in 16x16 tiles (BE); Data6:0xb58a = height
    uint16_t version;               // 0x08: 0x0009 in all 22 files (skipped)
    uint16_t tiles[height][width];  // 0x0A: row-major 16-bit tile words (BE on disk -> LE in RAM)
};
```

### Post-Load Fixups
1. **Top-Row Ceiling Clamp (`1010:171a..174a`):** ORs `0x1000` onto every tile in row `y = 0` so players cannot exit the top of the map.
2. **Collectible Tile Remapping (`FUN_1010_4d9a`):** Preserving upper flag bits `0xFE00`, remaps raw tile indices:
   - `2 → 400 (0x190)` (Flake variant 0)
   - `3 → 408 (0x198)` (Flake variant 1)
   - `4 → 416 (0x1A0)` (Flake variant 2)

### 16-Bit Tile Word Bitfield

| Bits | Mask | Accessor (`Code3`) | Meaning |
|---|---|---|---|
| `0..8` | `0x01FF` | `1010:4e34`, `4b4f`, `2beb` | **9-bit Tile Index (`0..511`)** into the 500-tile `.ICO` bank and 500-entry `TileProp` collision table. |
| `9` | `0x0200` | `1010:4d14` (`TEST AH, 0x02`) | **1-Bit Embedded Metadata Flag** read by entities from adjacent tiles:<br>• **`?` Hint Block (`88a2`):** 5 tiles `(tx..tx+4, ty)` encode a 5-bit MSB-first Chocos trigger ID (`1..31`).<br>• **Doors (`8b77`):** row `ty` `(tx..tx+4)` = 5-bit intra-level spawn index (`0..31`); row `ty+1` `(tx..tx+4)` = 5-bit secret warp level (`1..21`, `0` = stay in level).<br>• **Moving Platforms (`7bf1`, `7c32`):** `(tx, ty)` = wait-for-player / CW-CCW flip; `(tx+1, ty)` = 180° phase / reverse; `(tx+2, ty)` = spiked platform (`sprite += 3`, `-1 HP`). |
| `10` | `0x0400` | *(unused)* | Unused (only 6 editor-artifact tiles in `W1L0.MAP`). |
| `11` | `0x0800` | `1010:4d35` (`TEST AX, 0x0800`) | **Moving Platform Turnaround / Track Waypoint** (`FUN_1010_7f74`). |
| `12` | `0x1000` | `1010:4bf8`, `4c1c` | **Ceiling / Solid-from-Below Blocker** (head collision, Coco ceiling check, enemy jump ceiling). |
| `13` | `0x2000` | `1010:4d59` | **Climbable / Hangable Surface** (branches/vines/ceilings for Coco; also dynamically written by World 2 Snake Boss). |
| `14` | `0x4000` | `1010:4bd4`, `4c1c` | **Wall / Side Blocker** (player/enemy horizontal collision; combined `0x5000` blocks drop-through and bounces projectiles). |
| `15` | `0x8000` | *(unused)* | Unused (1 stray tile in `W1L7.MAP`). |

---

## 2. Per-World Tile Collision & Slope Properties (`Data6:0xb58c`)

Tile collision properties are **hardcoded per world in `Code3`** (not stored in `.MAP` or `.ARE`) into a 500-entry × 4-byte table (`uint16 display_tile`, `uint16 flags`):
- World 1: `FUN_1010_06a0` | World 2: `FUN_1010_0aa3` | World 3: `FUN_1010_1198`

### `TileProp.flags` Bitfield
1. **Bits `0..3` (`0x0F`) — 8×8 Sub-Tile Solid Quadrant Mask (`FUN_1010_4b4f`):**
   - `0x08` = Top-Left (`x%16 < 8, y%16 < 8`), `0x04` = Top-Right (`x%16 >= 8, y%16 < 8`)
   - `0x01` = Bottom-Left (`x%16 < 8, y%16 >= 8`), `0x02` = Bottom-Right (`x%16 >= 8, y%16 >= 8`)
   - Values used: `0x00` (passable), `0x0C` (top 8px solid — standard floor/platform & Coco upper-ceiling hang), `0x03` (bottom 8px solid — World 2 branches/snake & Coco lower-branch hang), `0x0F` (full 16×16 solid, World 2 only).
2. **Bits `4..6` (`0x70`) — 1:2 (26.5°) Slopes (`1010:61d9..629f`):**
   - `0x10` (`/` lower half): `y_surf = tile_y * 16 + 8 + ((15 - (x & 15)) >> 1)` (15 → 8)
   - `0x50` (`/` upper half): `y_surf = tile_y * 16 + 0 + ((15 - (x & 15)) >> 1)` (7 → 0)
   - `0x70` (`\` upper half): `y_surf = tile_y * 16 + 0 + ((x & 15) >> 1)` (0 → 7)
   - `0x30` (`\` lower half): `y_surf = tile_y * 16 + 8 + ((x & 15) >> 1)` (8 → 15)

### Complete Per-World `TileProp.flags` Assignment Tables

| World | `flags` | Tile Indices (Hex) |
|---|---|---|
| **World 1** | `0x0C` (75) | `0x5..0x7, 0x10..0x12, 0x14..0x17, 0x1c..0x27, 0x2c..0x2f, 0x34..0x37, 0x4d..0x4e, 0x54..0x55, 0x5c..0x5d, 0x67..0x68, 0x70..0x72, 0x91..0x98, 0x9a..0x9f, 0x100..0x101, 0x1ab..0x1b0, 0x1b2..0x1b7, 0x1b9..0x1be` |
| **World 1** | Slopes | `0x10`: `0x8, 0xc, 0x1a` \| `0x50`: `0x9, 0xd, 0x1b` \| `0x70`: `0xa, 0xe, 0x18` \| `0x30`: `0xb, 0xf, 0x19` |
| **World 2** | `0x03` (19) | `0x70..0x73, 0x95..0x9e, 0x11e..0x11f, 0x1cc, 0x1cf, 0x1d5` |
| **World 2** | `0x0C` (56) | `0x5..0x7, 0x10..0x12, 0x14..0x1f, 0x28..0x2f, 0x5c..0x5f, 0x82, 0x189..0x18f, 0x1ab..0x1b0, 0x1b2..0x1b7, 0x1b9..0x1be` |
| **World 2** | `0x0F` (8) | `0x106..0x107, 0x10e..0x10f, 0x168..0x16b` |
| **World 2** | Slopes | `0x10`: `0x8, 0xc, 0x20, 0x34, 0x56, 0x58, 0x6d, 0x90..0x92, 0x10d` \| `0x50`: `0x9, 0xd, 0x21, 0x35, 0x57, 0x59, 0x80, 0xa3, 0x120` \| `0x70`: `0xa, 0xe, 0x22, 0x36, 0x54, 0x5a, 0x7f, 0xcc, 0x11d` \| `0x30`: `0xb, 0xf, 0x23, 0x37, 0x55, 0x5b, 0x6a, 0x93..0x94, 0xb7, 0x108` |
| **World 3** | `0x0C` (46) | `0x5..0x7, 0x10..0x12, 0x14..0x17, 0x25, 0x52..0x54, 0x5c..0x5d, 0x6a..0x6b, 0xe7..0xe8, 0x118..0x119, 0x154..0x155, 0x16a..0x16c, 0x186, 0x1ab..0x1b0, 0x1b2..0x1b7, 0x1b9..0x1be` |
| **World 3** | Slopes | `0x10`: `0x8, 0xc, 0x1a, 0x111, 0x12c` \| `0x50`: `0x9, 0xd, 0x1b, 0x112, 0x12d` \| `0x70`: `0xa, 0xe, 0x18, 0xe9, 0x168` \| `0x30`: `0xb, 0xf, 0x19, 0xea, 0x169` |

### Hardcoded Special Tile IDs
- **Deadly Spikes / Hazards (`FUN_1010_444b`, falling player):** World 1: `0xB1` (`177`); World 2: `0x3F` (`63`), `0x67` (`103`), `0x68` (`104`); World 3: `0x156` (`342`). Deals `-2 HP` and bounces player.
- **Hidden Appearing Blocks (`FUN_1010_84f2`, head-bump or stand):** Tiles `5, 6, 7` animate backwards through `W*ANI.ICO` (`0x1B0→0x1AB`, `0x1B7→0x1B2`, `0x1BE→0x1B9`, 6 steps × 9 frames, SFX `8`).
- **Crumbling Blocks (`FUN_1010_85fd`, stand only):** Tiles `16, 17, 18` (`0x10..0x12`) animate forwards through `W*ANI.ICO` (`0x1AC→0x1B1`, `0x1B3→0x1B8`, `0x1BA→0x1BF` empty, 6 steps × 9 frames, SFX `8`).
- **Chocos `?` Hint Block (`FUN_1010_88a2`):** Tile `0x69` (`105`) hit from below while jumping.

---

## 3. `.ARE` Area & Entity File Format (`FUN_1010_1eb8`)

```c
// Big-endian on disk; verified 0 unparsed bytes across all 22/22 .ARE files
struct AreFile {
    // --- Header (0x000..0x01B, 28 bytes) ---
    uint16_t reserved[4];           // 0x000: always 0x0000
    uint16_t map_row_bytes;         // 0x008: == map_w * 2 (informational)
    uint16_t max_scroll_x;          // 0x00A: == map_w * 16 - 336 (informational)
    uint16_t max_scroll_y;          // 0x00C: == map_h * 16 - 208 (informational)
    uint16_t grid_w;                // 0x00E: == (map_w / 4) + 1 (64x64px cells)
    uint16_t grid_h;                // 0x010: == (map_h / 4) + 1
    uint16_t init_cam_x;            // 0x012: Amiga editor initial camera X
    uint16_t init_cam_y;            // 0x014: Amiga editor initial camera Y
    uint16_t water_y;               // 0x016: Global water surface Y in pixels -> Data6:0xc88e = water_y << 16
    uint16_t vitamin_count;         // 0x018: Total vitamins in level (0..6) -> Data6:0xc804
    uint16_t collectible_count;     // 0x01A: Total collectibles == (151+153+154) + 5*(102) -> Data6:0xc802

    // --- Spawn & Teleport Destination Table (0x01C..0x09B, 128 bytes) ---
    struct {
        uint16_t x;                 // Runtime X = x + 0x20 (32 px), stored at Data6:0xc808 + i*4
        uint16_t y;                 // Runtime Y = y + 0x30 (48 px), stored at Data6:0xc80a + i*4
    } spawns[32];                   // spawns[0] = level start; spawns[1..31] = door targets

    // --- Zero Padding (0x09C..0x15F, 196 bytes) ---
    uint8_t  zero_pad[196];         // Always 0x00 in all 22 files

    // --- Swapped Spatial Grid & Entity Pool (0x160..EOF -> Data6:0xc178) ---
    uint16_t cell_ptr[grid_h][grid_w]; // 0xFFFF = empty cell; else byte offset from 0x160 (>= 5000)
    uint16_t grid_pad[2500 - grid_w * grid_h]; // Fixed 5,000-byte grid table (0x160..0x14E7)

    // Packed Entity Lists (0x14E8..EOF):
    // Each non-empty cell points to N x 6-byte records terminated by 0xFFFF:
    // struct AreEntity {
    //     uint16_t type_and_state; // Low byte = Type ID (0..255); High byte = 0x00 on disk (0x01 = spawned in RAM)
    //     uint16_t offset_x;       // 0..63 within cell -> world_x = cell_x * 64 + offset_x
    //     uint16_t offset_y;       // 0..63 within cell -> world_y = cell_y * 64 + offset_y
    // };
};
```

### Runtime Streaming, Respawning & Unregistered Editor Markers
- **Streaming (`FUN_1010_b60d`):** Crossing a 64px camera boundary activates incoming 64×64 cells (marking high byte `0x01`).
- **Respawn vs Permanent:** Enemies and platforms reset high byte to `0x00` (`FUN_1010_b69a`) when scrolled off-screen (`CamX - 128 .. CamX + 448`, `CamY - 128 .. CamY + 304`), so they respawn on return. Permanent pickups (vitamins, keys, milk, giant flakes, cereal boxes) do **not** clear high byte `0x01`, preventing re-collection.
- **Unregistered IDs `201..222` (133 total):** Verified 133/133 exact match — every instance of type `200 + k` has `(world_x, world_y) == spawns[k]`. They are level-editor spawn markers ignored at runtime.
- **Hidden 21-Door Warp Room in `W1L0`:** `W1L0` contains a secret 3×7 grid of 21 unlocked doors (`tid=200`) at `(tx=198..230, ty=7, 12, 17)` whose row-1 bit-9 codes (`1..21`) warp directly to every main level `W1L1..W3L7`!

---

## 4. Complete Entity Type ID Catalog (`FUN_1010_3efd`, `Data6:0xc1e2`)

51 types registered in `Data6:0xc1e2 + id * 4` (`uint16 init_fn`, `uint8 z_layer`) plus 3 inline collectible types (`151, 153, 154`):

| ID (Hex) | Init (`Code3`) | Layer | Sprite `.SRB`/`.ICO` | Count (22 lvls) | Description |
|---:|:---:|:---:|:---|---:|:---|
| `1, 2` (`0x01..02`) | `6765` / `6771` | 1 | `A.SRB` | 180 | Walking Ant (R / L); auto-converts to **Snorkeling Ant** if spawned `Y >= water_y + 32` |
| `3, 4` (`0x03..04`) | `6799` / `6782` | 1 | `G.SRB` | 68 | Lobbing / Throwing Ant (R / L; bouncing arcing projectile) |
| `6, 7` (`0x06..07`) | `6f17` / `6f06` | 1 | `D.SRB` | 82 | Armored 2-HP Ant (R / L; 1st stomp stuns 140 f, 2nd kills) |
| `11, 12` (`0x0b..0c`) | `672a` / `6745` | 1 | `C.SRB` | 296 | Flying Ant (R / L; sine bobbing, ±128 px patrol) |
| `13, 14` (`0x0d..0e`) | `67b0` | 1 | `D.SRB` / `F.SRB` | 28 | Patrolling Shooter Ant (horizontal stompable shot) |
| `15, 18` (`0x0f, 0x12`) | `67de` / `67c7` | 1 | `E.SRB` / `F.SRB` | 73 | Stationary Shooter Ant (R / L) |
| `16, 17` (`0x10..11`) | `6701` / `6713` | 1 | `A.SRB` / `B.SRB` | 38 | Edge-Jumping Ant (R / L; leaps at ledges) |
| `19, 20` (`0x13..14`) | `72bd` | 1 | `I.SRB` | 56 | Ambush / Charging Ant (dashes 40 f when player near) |
| `31, 32` (`0x1f..20`) | `7588` / `7599` | 1 | `N.SRB` / `J.SRB` | 77 / 0 | Hopping Ant (R / L; `32` unused in `.ARE`) |
| `40` (`0x28`) | `7b3e` | 1 | `WOLKE.SRB` | 50 | Vanishing Cloud (disappears 30 f after bounce) |
| `41` (`0x29`) | `7ab3` | 1 | `BLUME.SRB` | 8 | Yellow Spring Flower (`vy = -6.3125 px/f`) |
| `71..82` (`0x47..52`) | `7ce3..7ed5` | 1 | `PLATFW1.SRB` | 107 | Moving Platforms: 3 visual styles × 4 paths (H, V, Small Circle, Large Circle); `74, 81, 82` unused |
| `101` (`0x65`) | `a99d` | 1 | `<char>*.SRB` (`0x198`) | 88 | Giant Flake Health Refill (`+6 HP`, max `12`) |
| `102` (`0x66`) | `79e4` | 1 | `VITAMIN.SRB` (`0x262`) | 110 | Breakable Cereal Box (shatters into 5 bouncing flakes) |
| `151, 153, 154` | `a0ef/fa/05` | inline | `<char>_W*.ICO` | 5,386 | Animated Tile Collectibles (Variants 0 / 1 / 2; 128-slot pool) |
| `152` (`0x98`) | `a933` | 1 | `VITAMIN.SRB` (`0x261`) | 44 | Milk Bottle (10 s Invincibility, `700` frames) |
| `157..162` (`0x9d..a2`) | `8976..89c6` | 1 | `VITAMIN.SRB` (`0x258..25d`) | 109 | Vitamins 1–6 (bitmasks `0x01..0x20`, `+50 pts` each) |
| `163` (`0xa3`) | `8a42` | 1 | `KEYS.SRB` (`0x25d`) | 1 | **Master Key** (`0x07` = all 3 keys; `W2L6` only) |
| `164..166` (`0xa4..a6`) | `8a51..8a6f` | 1 | `KEYS.SRB` (`0x260..25e`) | 64 | Keys 3 (`0x04`), 2 (`0x02`), 1 (`0x01`) |
| `194` (`0xc2`) | `8b48` | 0 | `DOORS.SRB` | 19 | **Level Exit Door** |
| `196..198` (`0xc4..c6`) | `8af7..8b15` | 0 | `DOORS.SRB` (`0x3a4..3a6`) | 68 | Key-Locked Teleport Doors 1 / 2 / 3 |
| `199` (`0xc7`) | `8b24` | 0 | `DOORS.SRB` (`0x3a8→3a3`) | 61 | Character-Switch Booth |
| `200` (`0xc8`) | `8b39` | 0 | `DOORS.SRB` (`0x3a7`) | 110 | Unlocked Teleport / Secret Warp Door |

---

## 5. Master 22-Level Directory

Level codes live at `Data6:0x6eda` (5-byte Pascal strings) and German names at `Data6:0x0010` (21-byte Pascal strings). Every level initializes its timer (`Data6:0xb572`) to **`599` seconds (`9:59`)** (`1010:15e3`).

| # | Code | Name | W | Map (W×H) | Water Y | TFMX | Collectibles | Vit | Enm | Plt | Doors | `?` | Notes |
|---:|:---|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| 0 | `W1L0` | `Anleitungslevel` | 1 | 250×42 | 464 | 4 | 115 | 6 | 5 | 11 | 26 | 16 | Tutorial; forced Tony; hidden 21-door warp room |
| 1 | `W1L1` | `Naturlevel 1` | 1 | 218×47 | 656 | 5 | 158 | 6 | 20 | 7 | 8 | 4 | Forced Tony; Tony/Smacks |
| 2 | `W1L2` | `Naturlevel 2` | 1 | 415×43 | 496 | 4 | 339 | 6 | 46 | 2 | 14 | 2 | Tony/Smacks |
| 3 | `W1L3` | `Naturlevel 3` | 1 | 105×65 | 880 | 5 | 197 | 6 | 21 | 27 | 2 | 1 | Heavy cloud level (25 clouds) |
| 4 | `W1L4` | `Naturlevel 4` | 1 | 186×100 | 1392 | 4 | 269 | 6 | 40 | 20 | 18 | 9 | Multi-room maze (15 teleport targets) |
| 5 | `W1L5` | `Naturlevel 5` | 1 | 210×70 | 960 | 5 | 392 | 6 | 34 | 6 | 4 | 3 | Tony/Smacks |
| 6 | `W1L6` | `Naturlevel 6` | 1 | 82×206 | 3072 | 4 | 504 | 5 | 65 | 6 | 8 | 0 | Tallest vertical level (206 tiles); 5 vitamins |
| 7 | `W1L7` | `Krokodil` | 1 | 100×100 | 416 | 8 | 0 | 0 | 0 | 4 | 1 | 1 | **BOSS 1** (`KROKO.SRB`); forced Smacks; unlocks Coco |
| 8 | `W2L1` | `Jungellevel 1` | 2 | 100×90 | 1296 | 0 | 203 | 6 | 28 | 4 | 13 | 6 | Forced Coco; Tony/Smacks/Coco |
| 9 | `W2L2` | `Jungellevel 2` | 2 | 170×75 | 1040 | 1 | 315 | 6 | 45 | 7 | 12 | 5 | Tony/Smacks/Coco |
| 10 | `W2L3` | `Jungellevel 3` | 2 | 250×52 | 544 | 0 | 287 | 6 | 50 | 2 | 13 | 4 | Tony/Smacks/Coco |
| 11 | `W2L4` | `Jungellevel 4` | 2 | 210×70 | 1104 | 1 | 365 | 5 | 25 | 0 | 8 | 0 | 5 vitamins |
| 12 | `W2L5` | `Jungellevel 5` | 2 | 152×96 | 1248 | 0 | 284 | 6 | 34 | 2 | 6 | 0 | Tony/Smacks/Coco |
| 13 | `W2L6` | `Jungellevel 6` | 2 | 270×79 | 1104 | 1 | 370 | 6 | 65 | 8 | 7 | 0 | Only level with Master Key (`tid 163`) |
| 14 | `W2L7` | `Schlange` | 2 | 100×100 | 1552 | 8 | 0 | 0 | 0 | 5 | 0 | 0 | **BOSS 2** (`BOSSNAKE.SRB` + `W2SNAKE.ICO`); forced Coco; unlocks Toucan Sam |
| 15 | `W3L1` | `Burglevel 1` | 3 | 160×80 | 1040 | 6 | 272 | 6 | 58 | 2 | 14 | 5 | Forced Toucan Sam; all 4 characters |
| 16 | `W3L2` | `Burglevel 2` | 3 | 500×50 | 409 | 7 | 537 | 6 | 74 | 24 | 14 | 0 | Widest map (500 tiles, 25,000 tiles total) |
| 17 | `W3L3` | `Burglevel 3` | 3 | 150×110 | 1680 | 6 | 474 | 6 | 72 | 7 | 15 | 0 | 32 breakable cereal boxes |
| 18 | `W3L4` | `Burglevel 4` | 3 | 122×115 | 1552 | 7 | 311 | 6 | 80 | 2 | 18 | 3 | All 4 characters |
| 19 | `W3L5` | `Burglevel 5` | 3 | 120×116 | 1664 | 6 | 351 | 5 | 98 | 5 | 16 | 0 | Highest enemy count (98); 5 vitamins |
| 20 | `W3L6` | `Burglevel 6` | 3 | 120×122 | 1664 | 7 | 193 | 4 | 38 | 12 | 40 | 0 | Door-maze castle (40 doors, 17 targets, 4 vitamins) |
| 21 | `W3L7` | `Endgegner` | 3 | 70×55 | 800 | 9 | 0 | 0 | 0 | 2 | 1 | 0 | **FINAL BOSS** (`DRAGON.SRB`); all 4 characters |
