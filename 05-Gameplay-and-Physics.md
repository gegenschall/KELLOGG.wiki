# 05 — Core Gameplay Loop, Physics, Characters & Input

> Back to [Index](Home) | Previous: [04 — Levels & Maps](04-Levels-and-Maps) | Next: [06 — Enemies & Bosses](06-Enemies-and-Bosses)

All game simulation runs at a fixed **70 Hz** (VGA Mode X VSYNC, `70.086 Hz` on real hardware; 1 second = `70` frames). All kinematics use **signed 16.16 fixed-point** (`1.0 px = 0x00010000`, `0.125 px = 0x00002000`).

---

## 1. Entity Pool & 120-Byte Entity Struct (`Data6:0xbd6e`, stride `0x78`)

- **Pool:** 64 slots × 120 bytes (`0x1E00` = 7,680 bytes) at far pointer `Data6:0xbd6e`/`0xbd70`.
- **Overflow Behavior (`FUN_1010_4185`):** If all 64 slots have `update_fn != 0`, sets VGA palette 0 to bright red and halts (`JMP $`).
- **Active List (`Data6:0xbd76`):** Double-buffered (`+0x000` / `+0x200`) array of 8-byte entries (`update_fn`, `render_fn`, `entity_offset`, `pad`) terminated by `0xFFFF`.
- **Player Entity:** Always spawned first (`FUN_1010_3ed3`), pointer stored in `Data6:0xc7f4`, `z_layer = 2`, `update_fn = 1010:4ee8`, `render_fn = 1010:661c`.

| Offset | Type | Field | Description |
|---:|---|---|---|
| `+0x00` | `int32` | `x_fp` | 16.16 fixed-point X (`+0x02` = signed int pixel X) |
| `+0x04` | `int32` | `y_fp` | 16.16 fixed-point Y (`+0x06` = signed int pixel Y; feet/anchor) |
| `+0x08` | `int32` | `vx_fp` | 16.16 horizontal velocity |
| `+0x0C` | `int32` | `vy_fp` | 16.16 vertical velocity |
| `+0x10` | `uint16` | `sprite_id` | Current `.SRB` sprite ID (`bit 15 set` / `0xFFFF` = invisible) |
| `+0x12` | `uint16` | `tag` | Class tag (`0x0064` = 100 for underwater Snorkeling Ants) |
| `+0x13` | `uint8` | `sprint_flag` | Player: `0xFF` when `\|vx\| > 2.5 px/f` (Tony sprint anim) |
| `+0x14` | `uint8` | `draw_flags` | `1` = solid white silhouette flash (VGA Set/Reset `0xFF`) |
| `+0x15` | `uint8` | `z_layer` | Update & render pass: `0` (doors), `1` (enemies/items/platforms), `2` (player/debris) |
| `+0x16` | `uint16` | `update_fn` | Near `Code3` update function (`0x0000` = free/despawned slot) |
| `+0x18` | `uint16` | `are_ptr` | Offset in `.ARE` pool (`0xFFFF` = dynamic; cleared on respawnable cull) |
| `+0x1A` | `uint16` | `render_fn` | Near `Code3` post-render / draw callback |
| `+0x1C` | `uint16` | `anim_period` | 70 Hz ticks per animation frame (`FUN_1010_4c79`) |
| `+0x1E` | `uint16` | `anim_timer` | Remaining ticks before next frame (`FUN_1010_4c9f`) |
| `+0x20` | `uint16` | `anim_start` | `Data6` offset of first frame word in animation sequence |
| `+0x22` | `uint16` | `anim_cur` | `Data6` offset of current frame word (`0xFFFF` loop / `0xFFFE` hold) |
| `+0x26` | `int8` | `facing` | `+1` = right, `-1` (`0xFF`) = left (adds `+50` / `+0x32` to Sprite ID!) |
| `+0x27` | `int8` | `move_dir` | Actual movement sign (`+1`/`-1`) for wall collision |
| `+0x28` | `uint16` | `input_mask` | Current frame combined keyboard/joystick bitmask |
| `+0x2A..32` | mixed | `state / hitbox` | Player: `+0x2a` ducking (`0xFF`), `+0x2b` uninterruptible spring (`0xFF`), `+0x2c..32` hitbox `[-10, -height, +10, 0]`; enemies/bosses/doors use as timers, bitmasks, states |
| `+0x34` | `uint16` | `invuln_timer` | Player invulnerability frames (`210` hit, `700` milk star) |
| `+0x37` | `int8` | `air_state` | Player: `0` = grounded, `+1` = falling, `-1` (`0xFF`) = rising/jumping |
| `+0x38` | `uint8` | `on_platform` | Player: `0xFF` standing on moving platform |
| `+0x3A` | `int8` | `slope_state` | Player: `0` = flat, `+1` = `/` slope, `-1` = `\` slope |
| `+0x3B` | `uint8` | `can_land` | Player: `0` = ignore floor on jump liftoff, non-zero = land enabled |
| `+0x3E` | `uint16` | `air_frames` | Frames spent falling (coyote time `<= 9`; Toucan flight gate `>= 20`) |
| `+0x40` | `uint16` | `jump_held` | Continuous frames jump button held (buffer `< 14` ground, `< 20` coyote) |
| `+0x4C..64` | `int32` | `physics` | `+0x4c` `accel_x`, `+0x50` `gravity_fall`, `+0x54` `decel_x`, `+0x58` `gravity_rise`, `+0x5c` `max_vx`, `+0x60` `max_vy`, `+0x64` `jump_vy` |
| `+0x6A` | `uint16` | `water_off` | Water buoyancy offset (`42` Tony/Coco, `22` Smacks, `14` Toucan) |
| `+0x6C` | `int32` | `flap_vy` | Toucan Sam decaying flap impulse |
| `+0x70` | `uint16` | `glide_timer` | Toucan Sam glide frames before next flap (`>= 20`) |
| `+0x72` | `uint16` | `height` | Player standing height (`40` px Tony/Smacks/Coco; `32` px Toucan Sam) |

---

## 2. Per-Frame 70 Hz Gameplay Loop (`FUN_1000_094f`, `1000:0c73..0d68`)

```mermaid
flowchart TD
    A["1. Level Timer (70 ticks -> -1s) & Intro Jingle Countdown"] --> B["2. Entity Update Pass: Layers 0 -> 1 -> 2 (FUN_1010_424e)\n(Player physics, HUD, camera delta, enemies, bosses, queue sprites)"]
    B --> C["3. Collectible Pool Anim (1010:a110) & Pickup Check (1010:a1ed)"]
    C --> D["4. Camera Scroll & Tile Strip Draw (1010:2977)"]
    D --> E["5. .ARE 64x64 Spatial Grid Spawning (1010:b60d)"]
    E --> F["6. Sprite Blit Pass (1010:b024) & Post-Render / Dirty Rects (1010:439f)"]
    F --> G["7. Audio Mixer Tick (1018:0a11) & Joystick Poll (1010:9f40)"]
    G --> H["8. Page Flip + 70 Hz VSync Wait (1010:3d10)\n(IRQ0 drains Keyboard ISR & sets water raster split)"]
    H --> I["9. Cross-Page Scroll Sync (1010:3a65) & Dirty-Rect Erase (1010:b0f1)"]
    I --> J["10. Check P (Pause), ESC (Map/GameOver), Cheat Keys 1-4"]
```

---

## 3. Player Physics & All 4 Playable Characters (`1010:4ee8..6688`)

### Shared Base Physics Constants (70 Hz, 16.16 Fixed-Point)

| Parameter | Field / Addr | Hex | Decimal |
|---|---|---:|---|
| Horizontal acceleration | `+0x4c` | `0x00002000` | `0.125` px/f² |
| Horizontal friction / deceleration | `+0x54` | `0x00002000` | `0.125` px/f² |
| Falling gravity | `+0x50` | `0x00002000` | `0.125` px/f² |
| Rising gravity | `+0x58` | `0x00002000` | `0.125` px/f² |
| Normal max walk speed | `+0x5c` | `0x00018000` | `1.5` px/f (`105` px/s) |
| Terminal fall speed | `+0x60` | `0x00040000` | `4.0` px/f (`280` px/s) |
| Normal jump impulse | `+0x64` | `0xFFFB6000` | `-4.625` px/f |
| Variable jump release clamp | `1010:5790` | `0xFFFE0000` | `-2.0` px/f (if Space/Up released & `spring == 0`) |
| Yellow Spring Flower impulse | `1010:4505` | `0xFFF9B000` | `-6.3125` px/f (uninterruptible) |
| Standing hitbox | `+0x2c..32` | `[-10, -h, +10, 0]` | `20 × 40` px (`20 × 32` px for Toucan; height halved when ducking) |
| Foot floor probes | `1010:4b4f` | `x ± 5` | Snaps landed Y to 8 px boundary (`& ~7`) |
| Wall side probes | `1010:6537` | `x ± 10` | Tested at `y-1`, `y-17`, and `y-33` (when `height > 32`) |
| Ceiling probes | `1010:6510/6522` | `y - height` | Also checks `y - height - 10` before starting jump |
| Coyote time | `1010:55fe` | `9` frames | Can still jump if falling `<= 9` frames and `jump_held < 20` |
| Ground jump buffer | `1010:56d1` | `14` frames | Jump button must be held `< 14` frames to re-jump |
| Look-down camera pan | `1010:5201` | `140` frames (2.0 s) | Holding Down 2.0 s smoothly pans camera `+32` px down |
| Idle animation trigger | `1010:5b33` | `210` frames (3.0 s) | Motionless on ground 3.0 s plays `Data6:0x645e` |
| Camera deadzone & speed clamp | `1010:6084` | X `129..191`, Y `89..151` | `62 × 62` px center box; scroll clamped to `±4.0` px/f |

### Exact Differences Between the 4 Playable Characters

Character ID is stored in `Data6:0xb564` (capability bitmask in `Data6:0xc92e`).

| ID | Character | Capability Bit | Height | Water Offset | Water Behavior | Special Ability |
|---:|---|---|---:|---:|---|---|
| `0` | **Tony** (Frosties) | `0x0001` | `40 px` | `42 px` | **Cannot swim** (`-2 HP` & bounce out) | **Sprint (`1010:659b`):** Holding **ALT (`0x10`)** while grounded raises max walk speed from `1.5` to **`3.0 px/f` (`0x30000`)** (enabling long running jumps!). Plays sprint anim `0x6430` when `\|vx\| > 2.5 px/f`. |
| `1` | **Smacks** (Frog) | `0x0002` | `40 px` | `22 px` | **Full Swimming & Diving:** Enters water (`\|= 0x4`, SFX `3`), buoyant upward drift `-0.125 px/f` to `water_y + wave + 22`, **Down** dives `+0.625 px/f` (`+0xA000`), **Jump** swims up `-1.0 px/f` and leaps out. | **Underwater Bubbles (`1010:65c6` → `8708`):** Pressing **ALT (`0x10`)** underwater spawns a bubble (max **2 active**, SFX `4`; `vx = ±2.5` decel `0x800`/f, rises ~1 px/f). Traps Snorkeling Ants (`tag == 100`, `±10 px`), floats them to the surface, and pops for **+50 pts**. |
| `2` | **Toucan Sam** (Bird) | `0x0008` | **`32 px`** | `14 px` | **Surface Float Only:** Floats safely on water surface without damage, **cannot dive**. | **Fly / Flap & Glide (`1010:55a7`, `530a`):** After falling `>= 20` frames (`+0x3e >= 20`), pressing **Jump (`0x22`)** initiates flight! Each **Flap** starts at **`vy = -1.5 px/f`** (`0xFFFE8000`) and decays by **`+0.125` (`+0x2000`)** per consecutive flap until exhausted at `-0.75` (`0xFFFF4000`, ~5–6 flaps), with ultra-low gravity **`+0.015625` px/f²** (`+0x400`). **Glide** caps fall at **`+1.0 px/f`**; after 20 glide frames (`+0x70 >= 20`), pressing Jump flaps again if `flap_vy < -0.875`. Holding Down cancels glide. |
| `3` | **Coco** (Monkey) | `0x0040` | `40 px` | `42 px` | **Cannot swim** (`-2 HP` & bounce out) | **Branch / Ceiling Hang & Climb (`1010:5723`, `5b47`):** Jumping into a tile with bit 13 (`0x2000`) while holding **Up (`0x02`)** grabs lower (`TileProp == 0x03`) or upper (`0x0C`) surfaces. Swings hand-over-hand at **`0.5 px/f`** (`0x8000`, 8-frame anim). **Space (`0x20`)** climbs up onto the ledge (35 frames). **Down + Jump** while standing on a `0x2000` tile climbs down underneath (35 frames). **Down** drops off. |

---

## 4. Health, Damage, Lives, Scoring, Timer & Collectibles

- **Health (`Data6:0xc7fa`):** Max **`12`** (6 full hearts / 12 half-hearts). Starts at `12`; level start/respawn restores to `6` if `< 6`.
  - **Damage:** `-1 HP` (`FUN_1010_451f`, spiked moving platforms) or `-2 HP` (`FUN_1010_45ea`, enemies, spikes, water, bosses, timeout). Plays SFX `14` (`0x0E`), knocks player horizontally at **`±1.5 px/f`** away from source, grants **`210` frames (3.0 s)** invulnerability (blinking every 2 frames).
  - **Pit Death (`1010:5b02`):** Falling below `CamY + 176` instantly sets HP = `0` and loses 1 life.
  - **Death Sequence (`1010:5fdc`):** Launches player at `vy = -2.0` (`+0x800` gravity, drifts `-1 px/f` left) with floating sparkle (`1010:4e8c`) for **`350` frames (5.0 s)**.
- **Milk Bottle Invincibility (`tid 152`, `FUN_1010_46b0`):** Grants **`700` frames (10.0 s)** invincibility (`[0xc7ea] = -1`); touching any regular enemy kills it instantly for `+50 pts`.
- **Lives (`Data6:0xc7fc`):** Starts at **`3`** (`6` with `SMACKSAREGREAT`; HUD clamps display to `9`).
  - **Every 50 collectibles (`[0xc88a]`):** Restores **`+2 HP`** (1 full heart, capped at 12) — does *not* directly add a life.
  - **Extra Lives:** Awarded on the post-level bonus tally screens every **`10,000` points** (`Data6:0x63f0`), AND **+1 Extra Life** for collecting all Vitamins (`[0xc804]`) in a level.
- **Scoring (`Data6:0xc7f6`, `uint32`):**
  - Enemy defeat / bubble pop / invincible kill: **+50 pts**
  - Vitamin pickup: **+50 pts**
  - End-of-level tally: **+10 pts** per collectible flake (`[0xc7fe]`)
  - Boss defeat: **5,000 pts** (World 1), **10,000 pts** (World 2), **15,000 pts** (World 3)
- **Level Timer (`Data6:0xb572`):** Always **`599` seconds (`9:59`)** (`1010:15e3`), decremented every `70` frames. Reaching `0` kills the player and shows `"TIME OUT"`.
- **Interactive Level Objects:**
  - **Animated Flakes (`tid 151/153/154`):** 128-slot lightweight pool (`Data6:0x9f02`), cycles 8 `.ICO` tiles (`400..423`), replaces with background (`424..426`) on pickup (`[px-32..px, py-48..py]`), `+1` flake, SFX `13`.
  - **Breakable Cereal Box (`tid 102`, `1010:79e4`):** Stomping shatters it (SFX `7`) into **5 bouncing Flake entities** (`1010:8326`, velocities `(-2,-3), (+2,-3), (-1,-2), (+1,-2), (0,-2)`, gravity `+0x3000`, collectible after 70 frames).
  - **Giant Flake (`tid 101`, `1010:a99d`):** `+6 HP` (3 hearts, capped at 12), SFX `12`.
  - **Vitamins 1–6 (`tid 157..162`):** ORs bits `0x01..0x20` into `Data6:0xc888`, `+50 pts`, SFX `11`.
  - **Keys (`tid 163..166`):** ORs bits `0x07` (Master), `0x04` (Key 3), `0x02` (Key 2), `0x01` (Key 1) into `Data6:0xc806`, SFX `12`.
  - **Doors (`tid 194, 196..200`, `1010:8b77`):** Entered when grounded, `vx == 0`, pressing **ALT (`0x10`)** inside `[door_x..door_x+32, door_y..door_y+50]`. Locked doors (`196..198`) require & consume matching key bit. Exit door (`194`) plays 70-frame walk-in anim (`sprite 0x2d`). Switch door (`199`) opens Character Selector. Unlocked/locked doors decode row 0 / row 1 bit-9 codes (see [04 — Levels & Maps](04-Levels-and-Maps#1-map-tle1-file-format-fun_1010_15df)).
  - **Moving Platforms (`tid 71..82`, `1010:7ce3..8325`):** Linear H/V move at **`±2.5 px/f`**, reverse at map bit-11 (`0x0800`) markers, pause **`70` frames**. Circular platforms orbit radius **`64 px`** (small) or **`96 px`** (large) using global angle `[0xb568]` (`+4/f mod 2048` = 512 f/rev). Map `(tx+2, ty)` bit 9 makes the platform **spiked** (`sprite += 3`, `-1 HP`). Dismount has a 20-frame re-grab cooldown; riding disabled underwater.
  - **Spring Flower (`tid 41`, `1010:7ab3`):** Depresses 8 px, rebounds `+1/f`, launches player `vy = -6.3125 px/f` (SFX `5`).
  - **Vanishing Cloud (`tid 40`, `1010:7b3e`):** Normal bounce (`-4.625 px/f`), dissolves and vanishes after **`30` frames**.

---

## 5. Input System (`1010:ae5e..af74`, `1010:9e14..a05a`)

### Keyboard (`INT 09h` ISR `1010:ae90` + Decoder `1010:aeb3`)
Raw scancodes from port `0x60` are pushed to a 32-byte ring buffer (`Data6:0x7566`) and drained at 70 Hz by IRQ0 into `Data6:0xc898` (last make scancode) and `Data6:0xc89a` (held bitmask):

| Bit | Mask | Key | Scancode | Game Action |
|---:|---:|---|---:|---|
| 0 | `0x01` | Down Arrow | `0x50` | Duck / Look down (2 s) / Dive (Smacks) / Drop off (Coco) |
| 1 | `0x02` | Up Arrow | `0x48` | Jump (OR'd with Space `0x22`) / Grab ceiling (Coco) |
| 2 | `0x04` | Right Arrow | `0x4D` | Move right |
| 3 | `0x08` | Left Arrow | `0x4B` | Move left |
| 4 | `0x10` | Alt (Button 1) | `0x38` | Sprint (Tony) / Bubble (Smacks) / Open Door |
| 5 | `0x20` | Space (Button 2) | `0x39` | Jump / Flap-Glide (Toucan) / Climb Up (Coco) |
| — | — | `P` / `ESC` | `0x19` / `0x01` | Pause / Return to Overworld Map (Game Over if `lives == 1`) |

### Analog Joystick (Direct Gameport `0x201`, `1010:9e14` & `9f40`)
- Auto-calibrated at startup via PIT Channel 2 timing of port `0x201` bits 0 & 1; deadzone thresholds set to **`0.5×` and `1.5×`** center time (`Data6:0x753a..7540`).
- Polled per frame into `Data6:0xc1a0` (buttons `(IN 0x201 & 0x30) ^ 0x30` → bits 4 & 5).
- Input combiner (`1010:af27`) returns `keyboard[0xc89a] | joystick[0xc1a0]` (also includes unused demo record/playback modes `2` and `3`).
