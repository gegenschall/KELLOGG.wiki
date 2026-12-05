# 03 — Graphics, Assets & Rendering

> Back to [Index](Home) | Previous: [02 — Archive Format](02-Archive-Formats) | Next: [04 — Levels & Maps](04-Levels-and-Maps)

---

## 1. `.PCC` Image & Palette Format (`FUN_1000_2a90`, `FUN_1000_2979`)

All **77 `.PCC` files** in `PCKELL.SET` (`PCKELL.PRE`) are standard **ZSoft PCX Version 5** (`manufacturer = 0x0A`, `version = 5`, `encoding = 1` RLE, `bpp = 8`, `nplanes = 1`) with a standard 769-byte trailing VGA 256-color palette (`0x0C` sentinel + 768 bytes of 8-bit RGB `0..255`).

- **Image Dimensions:** `width = xmax - xmin + 1`, `height = ymax - ymin + 1` (all files have `xmin = ymin = 0`). Each scanline RLE-decodes `bytes_per_line` (`header[66..67]`) bytes; bytes `0..width-1` are the pixels.
- **6-Bit VGA DAC Conversion (`FUN_1000_2979`):** The game reads the last 768 bytes and shifts every R, G, B channel right by 2 (`c6 = c8 >> 2`, range `0..63`). To display accurately in 8-bit RGB, scale `c6 * 255 // 63` (or `(c6 << 2) | (c6 >> 4)`).
- **Palette-Only `.PCC` Files (899–900 bytes):** `ANTS.PCC`, `COCO.PCC`, `SMACKS.PCC`, `TONY.PCC`, `TOUCAN.PCC`, `W1.PCC`, `W2.PCC`, `W3.PCC` are valid `1×1` PCX v5 images used solely to carry 256-color palettes.
- **Hi-Res Title Illustration (`KELL256A..D.PCC`):** Four `160×240` quadrants stitched into a **`320×480`** image using `KELL256A.PCC`'s palette:
  - `KELL256A.PCC` → Top-Left `(0, 0)` | `KELL256B.PCC` → Top-Right `(160, 0)`
  - `KELL256C.PCC` → Bottom-Left `(0, 240)` | `KELL256D.PCC` → Bottom-Right `(160, 240)`
  - Displayed in tweaked **360×480 Mode X** (`FUN_1000_211c`, CRTC table `Data6:0x63c6..0x63de`, centered by `+16` px).

![Decoded KELL256A..D 320x480 Title Screen](images/title_320x480.png)

---

## 2. `.ICO` Tileset Format (`FUN_1010_1b17`, `FUN_1010_2b43`)

All **19 `.ICO` files** are headerless arrays of **16×16** 8-bit tiles (**256 bytes per tile**).

### Row-Planar (Per-Scanline Mode X) Pixel Layout
Each scanline `y` (`0..15`) occupies 16 bytes at `tile_offset + y * 16`, grouped by VGA Mode X plane (`x % 4`):
- Bytes `0..3`: Plane 0 (`x = 0, 4, 8, 12`)
- Bytes `4..7`: Plane 1 (`x = 1, 5, 9, 13`)
- Bytes `8..11`: Plane 2 (`x = 2, 6, 10, 14`)
- Bytes `12..15`: Plane 3 (`x = 3, 7, 11, 15`)

```python
raw_index = tile_bytes[y * 16 + (x & 3) * 4 + (x >> 2)]
# Above water: palette[raw_index & 0x7F]
# Underwater:  palette[raw_index]        (raw_index already has bit 7 set: 144..175)
```

### 500-Slot Runtime Tile Bank (`Data6:0xb590`, 128 KB)

| Slot Range | Count | Source File(s) | Purpose |
|---|---:|---|---|
| `0..399` (`0x000..0x18F`) | 400 | `W1.ICO`, `W2.ICO`, `W3.ICO` (102,400 B) | Main world terrain & background tiles |
| `400..426` (`0x190..0x1AA`) | 27 | `{FROS,SMAC,LOOP,COCO}_W{1,2,3}.ICO` (6,912 B) | Active character's spinning cereal collectibles: 3 variants × 8 frames (`400..407`, `408..415`, `416..423`) + 3 empty background replacement tiles (`424`, `425`, `426`). **Reloaded dynamically on character switch (`FUN_1010_24da`)!** |
| `427..447` (`0x1AB..0x1BF`) | 21 | `W1ANI.ICO`, `W2ANI.ICO`, `W3ANI.ICO` (5,376 B) | Animated crumbling/appearing blocks: 3 variants × 7 frames (`0x1AB..0x1B1`, `0x1B2..0x1B8`, `0x1B9..0x1BF`; 7th tile is empty). |
| `460..491` (`0x1CC..0x1EB`) | 32 | `W2SNAKE.ICO` (8,192 B) | World 2 Boss (`W2L7`) Giant Snake body tiles dynamically stamped into the tilemap. |

---

## 3. `.SRB` Raw Sprite Format (`PCKELL.SET` / `PCKELL.PRE`)

All **32 sprite sheets** on the floppy disk are stored as uncompressed row-major indexed pixel frames in `.SRB` ("Source Raw Bob") files (**313 source frames → 462 total sprite frames** after generating horizontal mirrors). See [reference/animations.md](Reference-Animations) for the complete sprite ID registry.

### Exact Binary Layout (Little-Endian)

```c
struct SrbFile {
    char      orig_dev_path[256];       // Ignored dev path e.g. "H:\WIWA\ENGINE\GAMEDATA\A.BOB\0..."
    uint16_t  total_output_frames;      // Expected frame count after applying mirror_flag (== 462 across all 32 files)
    SrbFrame  frames[];                 // Sequential until EOF
};

struct SrbFrame {
    uint16_t  sprite_id;                // Base (right-facing) sprite ID (0..999)
    uint16_t  origin_x;                 // Hotspot X relative to top-left (draw at screen_x - origin_x)
    uint16_t  origin_y;                 // Hotspot Y relative to top-left (draw at screen_y - origin_y; usually feet)
    uint16_t  width;                    // Pixel width
    uint16_t  height;                   // Pixel height
    uint8_t   mirror_flag;              // If 1: also generate horizontally flipped frame with id = sprite_id + 50 (0x32)
    uint8_t   transparent_color;        // Raw pixel value treated as transparent (varies per frame!)
    uint8_t   reserved;                 // Always 0x00
    uint8_t   pixels[width * height];   // Row-major palette indices (0..127)
};
```

### Decoding Rules (Verified 32/32 Files, 462/462 Frames)
1. **Transparency:** Any pixel byte `b == transparent_color` is transparent (`alpha = 0`). Note that `transparent_color` varies by frame (e.g., `0, 1, 2, 16, 21, 31, 80, 254, 255`) — always check the per-frame header field rather than assuming `0`.
2. **Palette Index Mapping:** Opaque `.SRB` pixels store raw indices `0..127`. For unified underwater-tint lookup with the 256-entry gameplay palette below:
   - **Above water:** `palette[b & 0x7F]`
   - **Underwater (`world_y >= water_y_base + water_wave`):** `palette[(b + 128) & 0xFF]` (entries `128..191` are blue-tinted; `192..255` stay untinted, so HUD icons and player highlights `112..127` stay crisp!).
3. **Horizontal Mirroring (`mirror_flag == 1`):** Emit a second frame with `sprite_id = base_id + 50` (`+0x32`), pixels reversed left-to-right on every row (`x → width - 1 - x`), and **identical** `origin_x` / `origin_y`. All game animation logic expects left-facing sprites at `base_id + 50`.
4. **White Hit Flash (`entity->draw_flags == 1`):** When an entity (such as a boss taking damage) has `draw_flags == 1`, draw every opaque pixel as solid white (`palette[127] = (255, 255, 255)`).

![Decoded TONY.SRB Sprite Sheet](images/tony_sheet.png)

---

## 4. 256-Color Palette Partitioning & Underwater Raster Tint (`FUN_1010_24da`)

During gameplay, the active 256-color palette (`Data6:0x9e8c`) is composited from five `.PCC` files into indices `0..127`, then mirrored into `128..255` with indices **`128..191` mathematically blue-tinted**:

| Normal (`0..127`) | Underwater (`128..255`) | Source `.PCC` Band | Used By | Underwater Tint? |
|---|---|---|---|---|
| `0..15` | `128..143` | Active character `.PCC [0..15]` | Player sprite (`TONY`/`SMACKS`/`TOUCAN`/`COCO.SRB`) | **Yes** |
| `16..31` | `144..159` | `ANTS.PCC [16..31]` | Enemies (`A..O`), `KROKO`, `BOSSNAKE`, `KEYS`, `VITAMIN`, `DOORS`, `PLATFW1`, cereal tiles & cereal `.SRB`s | **Yes** |
| `32..47` | `160..175` | `W1`/`W2`/`W3.PCC [32..47]` | World tiles (`W*.ICO`, `W*ANI.ICO`, `W2SNAKE.ICO`) & `DRAGON.SRB` | **Yes** |
| `48..63` | `176..191` | Active character `.PCC [48..63]` | Unused / blank | **Yes** |
| `64..79` | `192..207` | `CHOCOS.PCC [64..79]` | Chocos portrait, dialog frame (`FRA_*.PCC`), dialog font | No |
| `80..95` | `208..223` | Active character `.PCC [80..95]` | Unused / blank | No |
| `96..111` | `224..239` | `GAMEBAR.PCC [96..111]` | Split-screen HUD (`GAMEBAR.PCC`, `GAMEBAR.SRB`) | No |
| `112..126` | `240..254` | Copy of active character `[0..14]` | Player highlights immune to water tint | No |
| `127` | `255` | Pure white `(63, 63, 63)` | Hit-flash silhouette | No |

### Underwater Blue-Tint Formula (`1010:273d..27d8`)
On DOS hardware, the VSYNC ISR sets VGA DAC PEL Mask `0x3C6 = 0x7F` above water (masking bit 7) and a scanline-timed PIT IRQ0 writes `0x3C6 = 0xFF` at `screen_y = water_y_base + water_wave - cam_y` (unmasking bit 7).

Exact 6-bit underwater tint formula for `i = 128..191` (x86 signed truncating `IDIV`):
```python
r_water = int((r6 * 2) / 7)
g_water = int((g6 * 2) / 5)
b_water = int(((b6 - 40) * 2) / 3) + 40
```

![Rendered W1L1 Scene with Underwater Raster Split](images/w1l1_preview.png)

*(This mid-frame `0x3C6` raster split explains why `READ.ME` warned of horizontal stripes on buggy S3 VGA cards.)*

---

## 5. Fonts (`FON_1.PCC`, `FON_1B.PCC`, `FON_2.PCC`)

| Font | Sheet Size | Glyph Size | Advance | Transparency | Character Map (CP437) |
|---|---|---|---|---|---|
| `FON_1.PCC` (`9ed4`) | `320×7` | `8×7` (9 px horizontal stride) | `9 px` (`8 px` in `1008:0a5b`) | Index `0` transparent | `'ABCDEFGHIJKLMNOPQRSTUVWXYZäöüß '` (31 chars, `1008:089f` / `1000:18e5`) |
| `FON_1B.PCC` (`9ed6`) | `320×7` | `8×7` (9 px horizontal stride) | `9 px` (`8 px` in `1008:0a5b`) | Index `0` transparent | `'1234567890;:!"%/()=?,.-@#'` (25 chars, `1008:08bf` / `1000:1905`) |
| `FON_2.PCC` (`9ed8`) | `320×45` | `16×15` (`20×3` grid) | `16 px` | Opaque blit (no key) | `'ABCDEFGHIJKLMNOPQRSTUVWXYZ.,:!?-        1234567890'` (50 chars, `1008:068f`) |

---

## 6. Display Modes & 70.086 Hz Rendering Pipeline

### Original Video Modes
- **Mode 13h (`320×200×256` linear):** Menus, Overworld Map (`KARTE`), Logos (`FACTOR5`, `KELLOGGS`), Character Select (`WECH_`), High Scores, Credits.
- **Mode 12h (`640×480×16` planar):** Rauser Advertainment animated intro (`RAUSER1..3.PCC`).
- **Mode X Hi-Res (`360×480×256`):** `KELL256A..D.PCC` title illustration (`320×480` centered `+16` px).
- **Mode X Gameplay (`320×200×256` unchained):** All in-game rendering.

### Gameplay Viewport & Composition
- **Frame Rate:** Locked to **70.086 Hz** (standard VGA `320×200` VSYNC; 1 frame per VSYNC, level timer ticks once every `70` frames).
- **Playfield Viewport:** **`320 × 176` pixels** (`screen_y = 0..175`), single background tile layer (no foreground tile layer over sprites).
- **Bottom HUD Bar:** **`320 × 24` pixels** (`screen_y = 176..199`, `GAMEBAR.PCC` + `GAMEBAR.SRB` elements), locked independently of camera scroll.
- **Sprite Draw Order:** 3-pass Z-sort by `entity->z_layer` (`+0x15`): **Layer 0** (doors) → **Layer 1** (enemies, platforms, items) → **Layer 2** (player & death sparkles).
- **Fades & Transitions:** Smooth 8.8 fixed-point palette fades (`FUN_1000_261a` / `25b2`) over 20 frames (menus), 35 frames (levels/map), or 70 frames (intro). In-level door warps fade only playfield bands `0..63` & `128..191`, leaving the HUD visible. **No palette cycling is used.**
