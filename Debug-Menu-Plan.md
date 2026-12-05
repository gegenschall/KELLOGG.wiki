# Debug-Only Standalone Asset Inspector Plan

> **Rule:** Built **strictly** as a separate debug-only executable (`kellogg_inspector`) when `KELLOGG_ENABLE_DEBUG_UI=ON` and `CMAKE_BUILD_TYPE != Release`. The game app (`kellogg` / `kellogg_platform`) stays 100% free of debug UI code and Dear ImGui, and Release builds never fetch, compile, or link any debug tool dependencies.

---

## 1. Complete Separation & Compile-Time Isolation

- **Standalone Tool Target (`src/tools/inspector/`):**
  - `kellogg_inspector` links against `kellogg_assets`, `kellogg_engine`, `kellogg_presentation`, `SDL3::SDL3-static`, and `kellogg_imgui` (Dear ImGui `v1.93.1` + `imgui_impl_sdl3` + `imgui_impl_sdlrenderer3`).
  - `kellogg_platform` and `kellogg` (`src/app/main.cc`) never reference Dear ImGui, debug flags, or inspector headers, and only ever implement real game behavior.
- **CMake Gating ([`CMakeLists.txt`](../CMakeLists.txt) & [`CMakePresets.json`](../CMakePresets.json)):**
  - `debug` and `sanitize` presets set `KELLOGG_ENABLE_DEBUG_UI=ON` → builds both `kellogg` and `kellogg_inspector`.
  - `release` and `headless` presets set `KELLOGG_ENABLE_DEBUG_UI=OFF` → ImGui is never fetched and `kellogg_inspector` is not created.
  - `CMakeLists.txt` additionally guards `if(KELLOGG_BUILD_APP AND KELLOGG_ENABLE_DEBUG_UI AND NOT CMAKE_BUILD_TYPE STREQUAL "Release")`.

---

## 2. Inspector Tabs (Incremental Across Milestones)

### Phase A — Asset Inspector (Implemented in Milestone 2)
1. **Archive Browser (`PCKELL.SET` / `PCKELL.PRE`):**
   - Filterable list of all 181 entries by type (`.PCC`, `.SRB`, `.ICO`, `.MAP`, `.ARE`, `.TFX`, `.SAM`) with byte sizes and one-click jump to the matching viewer tab.
2. **`.PCC` Image & Palette Viewer:**
   - Zoomable (`1×`–`4×`) nearest-neighbor preview + 16×16 palette swatch grid (VGA6 & RGB8 on hover) + stitched `KELL256A..D` (`320×480`) title illustration button.
3. **`.SRB` Sprite Sheet Viewer:**
   - Frame scrubber (`sprite_id`, `width×height`, `origin_x/y`, `+50` mirror tag), hotspot crosshair toggle, world/character gameplay palette selector, underwater tint toggle, and white hit-flash toggle.
4. **`.ICO` Tileset Viewer:**
   - Individual `.ICO` sheets or full 500-slot combined world tile bank (`0..399` world, `400..426` character collectibles, `427..447` `W*ANI`, `460..491` `W2SNAKE`), underwater tint toggle, and tile index tooltip.
5. **`.MAP` + `.ARE` Level Viewer:**
   - All 22 levels (`W1L0..W3L7`) with click-drag panning, zoom, character palette override, `water_y` split line, tile flag overlays (`0x4000` wall, `0x1000` ceiling, `0x2000` climbable, `0x0800` turnaround, `0x0200` meta), `spawns[0..31]`, and interactive `.ARE` entity hover tooltips.
6. **Fonts & HUD Preview:**
   - Live editable `FON_1`/`FON_1B` (`8×7`) and `FON_2` (`16×15`) text preview plus interactive `GAMEBAR` HUD preview (character, flakes, keys, score, half-hearts, lives, timer).
7. **`.TFX` / `.SAM` Audio Inspector:**
   - Subsong start/end/tempo table, embedded SFX descriptor table (`0x200`), and raw signed 8-bit PCM waveform viewer.

### Phase B — Future Inspection Capabilities (Milestones 3–7)
- Per-world `TileProp` 8×8 solid-quadrant & 1:2 slope overlays in the Level tab (Milestone 3).
- `Data6` 70 Hz animation sequence playback in the `.SRB` tab (Milestone 4).
- Interactive TFMX subsong & SFX playback in the Audio tab (Milestone 7).
