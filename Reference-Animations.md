# Animation Sequences & `.SRB` Sprite ID Reference

> Extracted directly from `START.EXE` `Data6:0x641c..0x65ae`, `Data6:0x6f48..0x6fd1`, and all 32 `.SRB` files inside `original/PCKELL.SET` (`PCKELL.PRE`).
> Back to [03-graphics-and-rendering.md](03-Graphics-and-Rendering#3-srb-raw-sprite-format-pckellset--pckellpre) | [05-gameplay-and-physics.md](05-Gameplay-and-Physics) | [Index](Home)

## Animation Sequence Format (`FUN_1010_4c79` / `FUN_1010_4c9f`)

Each animation sequence in `Data6` is a stream of 16-bit little-endian words:

```c
struct AnimSequence {
    uint16_t period_frames;  // Duration per frame in 70 Hz ticks (stored at entity[+0x1c])
    uint16_t sprite_ids[];   // Right-facing sprite IDs (when entity->facing == -1, engine adds +50 / +0x32!)
    uint16_t terminator;     // 0xFFFF = loop back to sprite_ids[0], 0xFFFE = hold on last frame
};
```

## Decoded `Data6` Animation Sequences

| `Data6` Addr | Description | Period (70 Hz ticks) | Frame Sprite IDs (Hex) | Mode |
|:---|:---|---:|:---|:---|
| `0x641c` | Player: Jump Rise | 4 | `0x008`, `0x008`, `0x008` | LOOP (`0xFFFF`) |
| `0x6426` | Player: Fall | 4 | `0x009`, `0x009`, `0x009` | LOOP (`0xFFFF`) |
| `0x6430` | Player: Tony Sprint | 4 | `0x00d`, `0x00e`, `0x00f`, `0x010` | LOOP (`0xFFFF`) |
| `0x643c` | Player: Smacks Swim | 10 | `0x019`, `0x01a`, `0x01b`, `0x01c` | LOOP (`0xFFFF`) |
| `0x6448` | Player: Duck / Crouch | 12 | `0x01d`, `0x01e`, `0x01f`, `0x01e` | HOLD (`0xFFFE`) |
| `0x6454` | Player: Toucan Flap | 4 | `0x022`, `0x022`, `0x022` | LOOP (`0xFFFF`) |
| `0x645e` | Player: Idle (3s motionless) | 25 | `0x017`, `0x018`, `0x017`, `0x016`, `0x017`, `0x016`, `0x017`, `0x016`, `0x017`, `0x018`, `0x017`, `0x016`, `0x017`, `0x00a`, `0x00a`, `0x00a`, `0x00a`, `0x00a` | LOOP (`0xFFFF`) |
| `0x6486` | Enemy: Snorkeling Ant (underwater) | 12 | `0x07f`, `0x080`, `0x081`, `0x082` | LOOP (`0xFFFF`) |
| `0x6492` | Enemy: Flying Ant (`C.SRB`) | 6 | `0x0ca`, `0x0cb`, `0x0cc`, `0x0cd` | LOOP (`0xFFFF`) |
| `0x649e` | Enemy: Walking / Edge-Jumping Ant (`A.SRB`) | 6 | `0x064`, `0x065`, `0x066`, `0x067` | LOOP (`0xFFFF`) |
| `0x64aa` | Enemy: Edge-Jumping Ant Leap (`B.SRB`) | 8 | `0x068` | HOLD (`0xFFFE`) |
| `0x64b0` | Enemy: Armored / Patrolling Shooter Walk (`D.SRB`) | 8 | `0x06c`, `0x06d`, `0x06e`, `0x06f` | LOOP (`0xFFFF`) |
| `0x64bc` | Enemy: Shooter Aim / Fire (`F.SRB`) | 7 | `0x071`, `0x072`, `0x0c9` | HOLD (`0xFFFE`) |
| `0x64c6` | Enemy: Shooter Recoil / Cooldown (`F.SRB`) | 12 | `0x073`, `0x074`, `0x075`, `0x074`, `0x075`, `0x074`, `0x074`, `0x075`, `0x076`, `0x077` | HOLD (`0xFFFE`) |
| `0x64de` | Enemy: Stationary Shooter Idle (`E.SRB`) | 12 | `0x06d` | HOLD (`0xFFFE`) |
| `0x64e4` | Enemy: Charging / Ambush Ant Idle (`I.SRB`) | 70 | `0x086`, `0x087` | LOOP (`0xFFFF`) |
| `0x64ec` | Enemy: Charging / Ambush Ant Dash (`I.SRB`) | 8 | `0x084`, `0x085` | LOOP (`0xFFFF`) |
| `0x64f4` | Enemy: Hopping Ant Idle (`N.SRB`) | 10 | `0x0c8` | HOLD (`0xFFFE`) |
| `0x64fa` | Enemy: Hopping Ant Jump (`J.SRB`) | 20 | `0x088`, `0x089` | HOLD (`0xFFFE`) |
| `0x6502` | Enemy: Lobbing / Throwing Ant Idle (`G.SRB`) | 12 | `0x079` | HOLD (`0xFFFE`) |
| `0x6508` | Enemy: Lobbing / Throwing Ant Windup (`G.SRB`) | 10 | `0x07a`, `0x07b`, `0x0c9` | HOLD (`0xFFFE`) |
| `0x6512` | Enemy: Lobbing / Throwing Ant Throw (`G.SRB`) | 12 | `0x07c`, `0x07d`, `0x07e` | HOLD (`0xFFFE`) |
| `0x651c` | Item: Bouncing Cereal Flake (`FROSTIES.SRB` etc.) | 8 | `0x190`, `0x191`, `0x192`, `0x193`, `0x194`, `0x195`, `0x196`, `0x197` | LOOP (`0xFFFF`) |
| `0x6530` | Effect: Floating Death Star / Sparkle (`GAMEBAR.SRB`) | 4 | `0x20c`, `0x20d`, `0x20e`, `0x20f`, `0x210`, `0x20f`, `0x20e`, `0x20d` | LOOP (`0xFFFF`) |
| `0x6544` | Player: Crouch / Special Loop | 8 | `0x01d`, `0x01e`, `0x01f`, `0x01e` | LOOP (`0xFFFF`) |
| `0x6550` | Enemy: Alternate Jump (`J.SRB`) | 15 | `0x088`, `0x089` | HOLD (`0xFFFE`) |
| `0x6558` | Enemy: Bubble / Projectile Loop (`L.SRB`) | 15 | `0x08c`, `0x08d`, `0x08e` | LOOP (`0xFFFF`) |
| `0x6562` | Enemy: Alternate Anim (`K.SRB`) | 15 | `0x08a`, `0x08b` | HOLD (`0xFFFE`) |
| `0x656a` | Enemy: Alternate Hold | 15 | `0x0ce` | HOLD (`0xFFFE`) |
| `0x6570` | Enemy: Alternate Hold 2 | 15 | `0x07f` | HOLD (`0xFFFE`) |
| `0x6576` | Platform: Vanishing Cloud Idle (`WOLKE.SRB`) | 5 | `0x19d` | HOLD (`0xFFFE`) |
| `0x657c` | Platform: Vanishing Cloud Dissolve (`WOLKE.SRB`) | 5 | `0x19d`, `0x19e`, `0x19f`, `0x1a0` | HOLD (`0xFFFE`) |
| `0x6588` | Boss 1 (Krokodil): Swim Patrol | 20 | `0x387`, `0x388`, `0x389`, `0x38a` | LOOP (`0xFFFF`) |
| `0x6594` | Boss 1 (Krokodil): Turn Around | 20 | `0x385` | LOOP (`0xFFFF`) |
| `0x659a` | Boss 1 (Krokodil): Brake / Hit / Wait | 100 | `0x384`, `0x386`, `0x384` | LOOP (`0xFFFF`) |
| `0x65a4` | Boss 1 (Krokodil): Water Leap | 30 | `0x38f`, `0x38e`, `0x38d` | HOLD (`0xFFFE`) |
| `0x6f48` | Boss 3 (Dragon): Wings | 5 | `0x38d`, `0x38d`, `0x38d`, `0x38d`, `0x38d`, `0x38d`, `0x38d`, `0x38e`, `0x38f`, `0x390`, `0x390`, `0x390`, `0x390`, `0x38f`, `0x38e`, `0x38d` | LOOP (`0xFFFF`) |
| `0x6f6c` | Boss 3 (Dragon): Head | 5 | `0x386`, `0x386`, `0x386`, `0x386`, `0x386`, `0x386`, `0x386`, `0x385`, `0x385`, `0x385`, `0x385`, `0x384`, `0x384`, `0x384`, `0x385`, `0x385` | LOOP (`0xFFFF`) |
| `0x6f90` | Boss 3 (Dragon): Tail | 5 | `0x38b`, `0x38b`, `0x38b`, `0x38b`, `0x38b`, `0x38b`, `0x38b`, `0x38a`, `0x38a`, `0x38a`, `0x38a`, `0x389`, `0x389`, `0x389`, `0x38a`, `0x38a` | LOOP (`0xFFFF`) |
| `0x6fb4` | Boss 3 (Dragon): Fireball Tier 0 | 5 | `0x39a`, `0x39b`, `0x39c` | LOOP (`0xFFFF`) |
| `0x6fbe` | Boss 3 (Dragon): Fireball Tier 1 | 5 | `0x39d`, `0x39e`, `0x39f` | LOOP (`0xFFFF`) |
| `0x6fc8` | Boss 3 (Dragon): Fireball Tier 2 | 5 | `0x3a0`, `0x3a1`, `0x3a2` | LOOP (`0xFFFF`) |

## Complete `.SRB` Sprite Registry (All 32 Files: 313 Source Frames → 462 Total Frames)

Source frames with `mirror_flag == 1` generate a horizontally flipped left-facing frame at `sprite_id = base_id + 50` (`+0x32`).

| File | Raw → Total Frames | Min ID | Max ID | Dimensions | Notes |
|:---|---:|:---:|:---:|:---|:---|
| `A.SRB` | 4 → 8 | `0x064` (100) | `0x099` (153) | 28x34 | Regular enemy / projectile sprites (non-boss levels) |
| `B.SRB` | 1 → 2 | `0x068` (104) | `0x09a` (154) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `C.SRB` | 5 → 9 | `0x0ca` (202) | `0x0ff` (255) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `D.SRB` | 4 → 8 | `0x06c` (108) | `0x0a2` (162) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `E.SRB` | 1 → 2 | `0x06d` (109) | `0x09f` (159) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `F.SRB` | 8 → 16 | `0x071` (113) | `0x0c6` (198) | 32x10, 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `G.SRB` | 7 → 14 | `0x079` (121) | `0x0c7` (199) | 16x16, 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `H.SRB` | 4 → 8 | `0x07f` (127) | `0x0b4` (180) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `I.SRB` | 4 → 7 | `0x084` (132) | `0x0b9` (185) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `J.SRB` | 2 → 2 | `0x088` (136) | `0x089` (137) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `K.SRB` | 2 → 2 | `0x08a` (138) | `0x08b` (139) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `L.SRB` | 3 → 3 | `0x08c` (140) | `0x08e` (142) | 32x15 | Regular enemy / projectile sprites (non-boss levels) |
| `N.SRB` | 1 → 1 | `0x0c8` (200) | `0x0c8` (200) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `O.SRB` | 1 → 2 | `0x0c9` (201) | `0x0fb` (251) | 32x32 | Regular enemy / projectile sprites (non-boss levels) |
| `BLUME.SRB` | 1 → 1 | `0x19a` (410) | `0x19a` (410) | 59x31 | Yellow trampoline flower (`0x19a`) |
| `WOLKE.SRB` | 4 → 4 | `0x19d` (413) | `0x1a0` (416) | 32x16 | Disappearing cloud (`0x19d..0x1a0`) |
| `VITAMIN.SRB` | 8 → 8 | `0x258` (600) | `0x262` (610) | 16x16, 16x32, 31x27 | Vitamins 1–6 (`0x258..0x25d`), Milk (`0x261`), Breakable Box (`0x262`) |
| `COCOPOPS.SRB` | 9 → 9 | `0x190` (400) | `0x198` (408) | 16x16, 30x30 | Coco cereal flakes (`0x190..0x197`) & Giant Flake (`0x198`) |
| `SMACKIES.SRB` | 9 → 9 | `0x190` (400) | `0x198` (408) | 16x16, 30x30 | Smacks cereal flakes (`0x190..0x197`) & Giant Flake (`0x198`) |
| `FROSTIES.SRB` | 9 → 9 | `0x190` (400) | `0x198` (408) | 16x16, 30x30 | Tony cereal flakes (`0x190..0x197`) & Giant Flake (`0x198`) |
| `LOOPS.SRB` | 9 → 9 | `0x190` (400) | `0x198` (408) | 16x16, 30x30 | Toucan Sam cereal flakes (`0x190..0x197`) & Giant Flake (`0x198`) |
| `TONY.SRB` | 28 → 53 | `0x000` (0) | `0x04a` (74) | 16x16, 32x56 | Player 0 (Tony); HUD item `0x30`, face `0x31` |
| `SMACKS.SRB` | 31 → 51 | `0x000` (0) | `0x04e` (78) | 16x16, 21x44, 23x44, 32x16... | Player 1 (Smacks); HUD item `0x30`, face `0x31` |
| `TOUCAN.SRB` | 34 → 60 | `0x000` (0) | `0x054` (84) | 16x16, 32x12, 32x20, 32x30... | Player 2 (Toucan Sam); HUD item `0x30`, face `0x31` |
| `COCO.SRB` | 34 → 63 | `0x000` (0) | `0x05e` (94) | 16x16, 32x56 | Player 3 (Coco); HUD item `0x30`, face `0x31` |
| `PLATFW1.SRB` | 6 → 6 | `0x12c` (300) | `0x131` (305) | 32x16, 48x16 | Moving platforms (normal & spiked variants, `0x12c+`) |
| `KEYS.SRB` | 4 → 4 | `0x25d` (605) | `0x260` (608) | 16x16 | Master Key (`0x25d`) & Keys 1–3 (`0x25e..0x260`) |
| `GAMEBAR.SRB` | 17 → 17 | `0x1f4` (500) | `0x206` (518) | 14x17, 16x16, 7x13, 9x8 | HUD digits (`0x1f4..0x1fd`), hearts (`0x1fe..0x200`), keys (`0x202..0x206`), sparkle (`0x20c..0x210`) |
| `KROKO.SRB` | 12 → 24 | `0x384` (900) | `0x3c1` (961) | 96x23, 96x24, 96x25, 96x29... | World 1 Boss: Krokodil (`0x384..0x3c1`) |
| `BOSSNAKE.SRB` | 16 → 16 | `0x384` (900) | `0x393` (915) | 16x35, 32x32, 43x16 | World 2 Boss: Giant Snake head (`0x384..0x393`) |
| `DRAGON.SRB` | 29 → 29 | `0x384` (900) | `0x3a2` (930) | 24x12, 24x17, 24x22, 26x35... | World 3 Boss: Endgegner Dragon + fireballs (`0x384..0x3a2`) |
| `DOORS.SRB` | 6 → 6 | `0x3a3` (931) | `0x3a8` (936) | 32x48 | Level exit, locked, char-switch & warp doors (`0x3a3..0x3a8`) |