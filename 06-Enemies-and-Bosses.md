# 06 — Enemies & Bosses

> Back to [Index](Home) | Previous: [05 — Gameplay & Physics](05-Gameplay-and-Physics) | Next: [07 — UI, Menus & Overworld](07-UI-Menus-and-Overworld)

---

## 1. Regular Enemy Roster (`Code3` `1010:6701..79e3`)

### Shared Enemy Rules
- **Contact Damage:** Player touching body hitbox (`[enemy.x - 5 .. enemy.x + 5, enemy.y - 25 .. enemy.y]`) takes **`-2 HP`** (`FUN_1010_45ea`, SFX `14`) and `±1.5 px/f` knockback.
- **Stomp Defeat:** Falling player (`air_state > 0`) intersecting `[enemy.x - 20 .. enemy.x + 20, enemy.y - 29 .. enemy.y - 21]` bounces upward (`FUN_1010_44af`, `-4.625 px/f`), plays SFX `7`, awards **`+50 pts`** (`0x32`), and kills the enemy (unless unstompable or armored).
- **Milk Invincibility (`[0xc7ea] != 0`):** Touching any regular enemy instantly defeats it for **`+50 pts`** (even Snorkeling Ants and Armored Ants in 1 hit).
- **Respawning:** Scrolling an enemy off-screen (`CamX - 128 .. CamX + 448`, `CamY - 128 .. CamY + 304`) resets its `.ARE` spawned byte to `0` (`FUN_1010_b69a`) so it respawns if the player returns.

### Complete Enemy Behavior Table

| `.ARE` Type IDs | Sprites (`.SRB`) | Anim Addr (`Data6`) | HP | Stompable? | Movement & Attack Pattern |
|---|---|---|---:|:---:|---|
| `1` (R), `2` (L) | `A.SRB` (`0x64..67`) | `0x649e` | 1 | Yes | **Walking Ant:** Walks at **`1.0 px/f`**, gravity `+0x1800`, turns at walls (`0x4000`), ledges, and slopes. |
| `1`, `2` *(underwater)* | `H.SRB` (`0x7f..82`) | `0x6486` | 1 | **No** | **Snorkeling Ant:** Any Type `1`/`2` spawned at **`Y >= water_y + 32`** automatically becomes a Snorkeling Ant (`tag = 0x64`, `flags = 0x400`). Patrols **`±128 px`** horizontally with no gravity. **Unstompable** — defeated only by **Smacks' bubbles** (floats to surface & pops for `+50 pts`) or Milk invincibility! |
| `3` (R), `4` (L) | `G.SRB` (`0x79..7e`) | `0x6502` / `08` / `12` | 1 | Yes | **Lobbing / Throwing Ant:** Stationary. When player is on same Y within `±100 px`, winds up and fires a **Bouncing Arcing Projectile (`1010:78e4`, sprite `0x95`/`0xc7`)** on frame 21 (`vx = ±3.0`, `vy = -3.0`, gravity `+0x3000`, bounces off floors losing `1.0` vy/bounce until `< 0.5`; **unstompable**, `-2 HP`). Resets on frame 110. |
| `6` (R), `7` (L) | `D.SRB` (`0x6c..70`) | `0x64b0` | **2** | Yes (2×) | **Armored / 2-HP Ant (`1010:6f23`):** Walks `1.0 px/f`, turns at walls/ledges/slopes. **1st stomp** stuns it (`1010:700b`, sprite `0x70`/`0xa2`) for **`140` frames (2.0 s)**; **2nd stomp** kills it (`+50 pts`). |
| `11` (R), `12` (L) | `C.SRB` (`0xca..cd`) | `0x6492` | 1 | Yes | **Flying Ant:** Ignores gravity & ledges, patrols **`±128 px`** at `1.0 px/f`, bobs vertically via sine table `Data6:0xad64` (`>> 5`). |
| `13`, `14` | `D.SRB` / `F.SRB` | `0x64b0` / `bc` / `c6` | 1 | Yes | **Patrolling Shooter Ant:** Walks `1.0 px/f`; when player is on same Y within `±100 px`, halts, faces player, fires a **Horizontal Shot (`1010:781d`, sprite `0x94`/`0xc6`, `vx = ±2.0`, `-2 HP`, STOMPABLE to destroy & bounce!)** on frame 14, recoils on frame 70, resumes patrol on frame 180. |
| `15` (R), `18` (L) | `E.SRB` / `F.SRB` | `0x64de` / `bc` / `c6` | 1 | Yes | **Stationary Shooter Ant:** Same horizontal shot attack as `13`/`14`, but locked in place (`flags = 0x60`). |
| `16` (R), `17` (L) | `A.SRB` / `B.SRB` | `0x649e` / `aa` | 1 | Yes | **Edge-Jumping Ant:** Walks `1.0 px/f`; instead of turning at ledges, leaps forward with **`vy = -2.0 px/f`** (`0xFFFE0000`). |
| `19`, `20` | `I.SRB` (`0x84..87`) | `0x64e4` / `ec` | 1 | Yes | **Charging / Ambush Ant (`1010:72fe`):** Waits motionless until grounded player is on same Y within `±100 px`, then faces player and dashes at **`1.4286 px/f`** (`0x16DB6`) for **`40` frames**. |
| `31` (R), `32` (L) | `N.SRB` / `J.SRB` | `0x64f4` / `fa` | 1 | Yes | **Hopping Ant (`1010:75aa`):** Waits **`140` frames (2.0 s)** on ground, then hops straight up with **`vy = -4.0 px/f`** (`0xFFFC0000`, gravity `+0x1800`). (`32` unused in `.ARE`.) |

---

## 2. Boss 1: Krokodil (`W1L7`, `KROKO.SRB`, `1010:9272..9657`)

- **Spawn (`FUN_1010_958e`):** Hardcoded for Level 7 (`W1L7`), forced character **Smacks**. Spawns at `X = 200`, `Y = water_y` (`416`), facing right (`+1`).
- **HP:** **`9`** (`Data6:0xc9e4` counts hits `0 → 9`). **Reward:** `+5,000 pts` + unlocks **Coco**.

```mermaid
stateDiagram-v2
    [*] --> SwimPatrol: State 1 (anim 0x6588)
    SwimPatrol --> WaterLeap: timer >= 140 AND 420 <= X <= 840
    SwimPatrol --> Brake: timer >= 210 AND (X <= 320 OR X >= 940 OR passed player)
    Brake --> TurnAround: State 0 (70 f) AND 295 <= player.x <= 965
    TurnAround --> SwimPatrol: State 2 (30 f, flip facing)
    WaterLeap --> SwimPatrol: State 3 (100 f, vy=-3.0, grav=+0x1000)
    SwimPatrol --> HitSubmerge: Player stomps snout
    Brake --> HitSubmerge: Player stomps snout
    HitSubmerge --> WaterLeap: Frame 35 AND hits < 9
    HitSubmerge --> Death: Frame 35 AND hits == 9 (sink below CamY+250)
```

- **State Details (`ES:[DI+0x2c]`):**
  - **State 1 (Swim Patrol, `939c`):** Accel `±0x800`/f up to `±1.0 px/f`, bobs on water surface.
  - **State 0 (Brake, `932a`):** Decel `0x800`/f to `0`, waits `70` frames.
  - **State 2 (Turn, `9440`):** `30` frames, flips facing. *(Invulnerable & deals no damage during States 2 & 3!)*
  - **State 3 (Water Leap, `9468`):** Plays SFX `3` on frames 1 & 70, `vy = -3.0 px/f`, gravity `+0x1000` (cap `+2.5`), preserves `vx`, lasts `100` frames.
  - **State 4 (Hit/Submerge, `92b7`):** Flashes white every 4 frames (`draw_flags = 1`), submerges (`vy = +2.0` decel `0x2000`/f). At frame `35`, increments hit counter `[0xc9e4]`: if `< 9` leaps back out (State 3); if `== 9` enters **Death (`9272`)**, sinking (`vy += 0x400`, cap `2.0`) until `Y > CamY + 250` → Victory!
- **Hitboxes (States 0 & 1 only):**
  - **Weakpoint (`951b`):** Falling player, `kroko.y - 8 <= player.y <= kroko.y`, snout zone **`[x+20..x+50]`** (facing right) or **`[x-50..x-20]`** (facing left). Bounces player (`44af`), SFX `7`.
  - **Body Damage (`94de`):** `[x-50..x+50, y..y+10]` → `-2 HP`.

---

## 3. Boss 2: Schlange / Giant Snake (`W2L7`, `BOSSNAKE.SRB` + `W2SNAKE.ICO`, `1010:8dad..9271`)

- **Spawn (`FUN_1010_8f0d`):** Hardcoded for Level 14 (`W2L7`), forced character **Coco**.
- **HP:** **`10`** (`Data6:0x7516 = 10`). **Reward:** `+10,000 pts` + unlocks **Toucan Sam**.
- **Dual-Entity Tile-Carving Mechanics:**
  - **Speed:** Shared `Data6:0x7512 = 1.0 px/f` (`0x10000`).
  - **Head Entity (`1010:8f9f`):** Spawns at `(912, 496)`, sprites `0x388..0x38f` (2-frame anim per cardinal heading `0..3`). Every 16 px aligned (`(x | y) & 0xF == 0`), scans adjacent map tiles for invisible path markers `>= 0x1E0` (`1010:8e50`), turns to follow them, and **stamps snake body tiles (`tile - 0x14`, IDs `0x1CC..0x1D5` from `W2SNAKE.ICO`) directly into the `.MAP`**, setting `0x2000` (climbable for Coco!) on horizontal segments (`0x1CC`) and `0x4000` (solid wall) on vertical segments (`0x1CE`).
  - **Tail Entity (`1010:9170`):** Spawns at `(912, 704)`, trails behind the head following body tiles via `Data6:0x65ae..0x689a` lookup tables, **erasing snake body tiles back to background** (`[SI+3] + 0x1CB`, clearing collision flags to `0`).
- **Hitboxes & Victory:**
  - **Stomp Weakpoint (`8dad`):** Active when head invuln `ES:[DI+0x42] == 0`, falling player, `head.x <= player.x <= head.x + 32`, `head.y - 8 <= player.y <= head.y`. Bounces player (`44af`), SFX `7`, sets **`140` frames (2.0 s)** flash/invuln timer.
  - **Body Damage (`8e0e`):** When invuln == `0`, `[head.x - 5 .. head.x + 5, head.y .. head.y + 10]` → `-2 HP`.
  - **HP Decrement & Death (`8fc6..8fe6`):** When the 140-frame flash finishes, decrements `[0x7516]`. At `0 HP`, stops snake (`[0x7512] = 0`), flashes for **`400` frames**, then triggers Victory!

---

## 4. Boss 3: Endgegner / Dragon (`W3L7`, `DRAGON.SRB`, `1010:9658..9b0b`)

- **Spawn (`FUN_1010_96f1`):** Hardcoded for Level 21 (`W3L7`), any character. Dormant (`[0x7536] == -1`) until player climbs above **`Y < 380`**.
- **HP:** **`9`** (`Data6:0x751c = 9`). **Reward:** `+15,000 pts` + **5-Page Victory & Credits Ending (`FUN_1008_108a`)**!
- **4-Part Composite Boss:**
  - **Body / Master (`993e`):** Spawns at `(944, 300)`, vertically sine-bobs (`Data6:0xad64`, phase `+= 21 mod 2016`, `±16 px`).
  - **Head (`9871`, anim `0x6f6c`), Wings (`97c9`, anim `0x6f48`), Tail (`97e6`, anim `0x6f90`):** Positioned relative to Body via offset table `Data6:0x6fd2` (3 poses indexed by `[0x752e] = 0, 12, 24`).

```mermaid
stateDiagram-v2
    [*] --> Dormant: Wait player.y < 380
    Dormant --> FlyBy: State 0x02 (vx = -2.5 px/f)
    FlyBy --> RespawnRight: X < CamX - 300 (50% Swoop Y=290 / 50% Fireball Y=250..344)
    RespawnRight --> FlyBy
    FlyBy --> Telegraph: X < player.x + 100 (100% swoop / 75% fireball)
    Telegraph --> SwoopDive: State 0x08 (70 f) -> Swoop Mode (dx=-2, dy=+1 until Y>380)
    Telegraph --> FireballBreath: State 0x08 (70 f) -> Fireball Mode (140 f, shoots every 16 f)
    SwoopDive --> FlyBy
    FireballBreath --> FlyBy
    FlyBy --> Death: HP == 0 (210 f explode apart)
    Telegraph --> Death: HP == 0
    SwoopDive --> Death: HP == 0
    FireballBreath --> Death: HP == 0
```

- **Fireball Velocities (`1010:9815`, spawned every 16 frames during the 140-frame breath = ~8–9 fireballs):**
  - Aim Tier `0` (`dragon.y > 280`, anim `0x6fb4`): `vx = -2.0`, `vy = +0.5`
  - Aim Tier `1` (`dragon.y > 310`, anim `0x6fbe`): `vx = -1.25`, `vy = +0.5`
  - Aim Tier `2` (else, anim `0x6fc8`): `vx = -1.5`, `vy = +2.0`
  - Fireballs despawn at `Y >= 380`.
- **Hitboxes & Death:**
  - **Damage (`9658`):** Head, Body, Tail, and Fireballs each have a `16×16` hurtbox `[x-8..x+8, y-8..y+8]` → `-2 HP` (disabled on dragon parts while flashing `[0x7526] != 0`).
  - **Stomp Weakpoint — HEAD ONLY (`9696`):** Falling player, `head.x ± 20`, `head.y - 14 <= player.y <= head.y - 6`, while `[0x7526] == 0`. Bounces player (`44af`), SFX `7`, sets **`70`-frame** flash timer `[0x7526]`, decrements `[0x751c]`.
  - **Death (`9ae4..9b0b`):** At `0 HP`, sets `[0x751e] = 210` frames. Body drops `+3 px/f` while `[0x751a] += 3` violently pulls Head, Wings, and Tail apart! Triggers level clear at frame 70 and transitions to the Victory Ending at frame 0.
