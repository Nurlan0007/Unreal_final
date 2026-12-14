# Final Project – New Levels Explained

Two new levels: **L_UpsideDown** ("Shadow Jungle") and **L_Museum** ("Jungle Expedition Museum").
Both can be opened from the Main Menu (new buttons **SHADOW JUNGLE** and **MUSEUM**).

---

## 1. Shadow Jungle (`/Game/Endterm/Maps/L_UpsideDown`)

The jungle at night, turned into a 2.5D side-scroller with neon lighting.

### What changed from the original game (creative transformation)
| Area | Original game | Shadow Jungle |
|---|---|---|
| Camera | 3rd-person behind the player | Side camera (BP_SideScrollCam), player locked to one plane |
| Materials | Natural jungle textures | M_Neon (pulsing emissive), M_ShadowStone (fresnel rim), MI_Abyss |
| Lighting | Day sun | Purple moonlight, 14 neon point lights, torches |
| Post-process | Default | Purple grading, bloom, chromatic fringe, vignette, film grain |
| Story | Reach the relic | Escape the shadow version of the jungle |

### BP_SideScrollCam (new Blueprint)
```
Event BeginPlay
 → Get Character Movement (Get Player Character)
 → Set Plane Constraint Enabled (✔)
 → Set Plane Constraint Normal (0, 1, 0)          // player can only move in X and Z
 → Set Plane Constraint Origin (player location)
 → Set Ignore Look Input (✔)
 → Set View Target with Blend (self)              // this camera becomes the view

Event Tick
 → Target = Player location + (LeadX, Distance, Height)
 → VInterp To (Current: my location, Target, DeltaTime, FollowSpeed 5)
 → Set Actor Location
```
Movement uses the camera's yaw, so with a side camera A/D moves left/right automatically.

### 5 challenge sections (each one has a sign in the level)
1. **Neon Pit**: tipping platforms (BP_RotatingPlatform) over the abyss, ending at Checkpoint 1.
2. **Fire Bridge**: 3 fire traps with different StartDelay (0 / 0.7 / 1.4 s), then a jump pad (BP_ArrowBox) up to the ledge, plus a shield pickup.
3. **Crab Ledge**: 2 crabs patrolling between BP_Wall blockers; stomp them or jump over. Extra life, then Checkpoint 2.
4. **Boulder Run**: BP_Trigger starts the spline boulder (BP_EndBoulderA). The player hides in the red trench, the boulder rolls over, smashes the BP_Obstacle wall and falls into the gap.
5. **Crusher Tower**: climb the towers past 2 neon crushers (`BP_UpsideSpike`) to the goal. Wait until the crusher rises, then run under it.

### BP_UpsideSpike (new Blueprint, adapted from BP_SpikePole)
The original spike pole launches the player +X by 1800. In a 2.5D tower section that throws the player off the tower, so this version is a timing hazard instead:
```
Event Tick
 → b = Range + Range × sin((GameTime + StartDelay) × Speed)       // crusher height 0..400
 → Set Relative Location (Pillar, z = b + 190), (Tip, z = b + 20)
 → Branch: Horizontal Distance To player < 85
           AND (crusher bottom − player Z) < 90                   // crusher is on the player's head
   → Apply Damage (player, 10)                                    // same rule as the fire trap
```
StartDelay offsets the two crushers so they don't move together. The player's own AnyDamage logic handles the shield, lives and respawn.

**Reused mechanics (more than 5):** coins, extra life, shield, collectible spawner, checkpoints, rotating platform, fire trap, jump pad, crab enemy, wall blocker, spline boulder plus trigger plus obstacle, crusher (adapted spike pole), killing floor, lives and Game Over.

**Death and respawn:** BP_KillingFloor under the abyss. The character teleports to the last checkpoint (play-tested: falling from x 2150 respawned the player at Checkpoint 1, x 2800).

### Goal → Good Job → Main Menu
`BP_UpsideGoal` (copy of the reward pedestal, neon torus relic):
```
On Component Begin Overlap (Trigger)
 → Cast To BP_EndCharacter → Branch (not Used) → Set Used ✔
 → Game Instance: RunCoins += coins, HasCheckpoint = false
 → Spawn Emitter (P_Sparks) → Delay 1.0
 → Create Widget (WBP_GoodJob) → Add to Viewport
 → Set Show Mouse Cursor ✔ → Set Input Mode UI Only → Set Game Paused ✔
```
**WBP_GoodJob**: "GOOD JOB!", coins and deaths, and a **MAIN MENU** button (unpause, then Open Level L_MainMenu).

---

## 2. Jungle Expedition Museum (`/Game/Endterm/Maps/L_Museum`)

A bright gallery with 4 rooms in a row. Gold arrows on the carpet lead the way, and every exhibit has a sign (`BP_ExhibitSign`).

| Room | Exhibits |
|---|---|
| Lobby | Welcome sign, About the Game |
| 1. Materials Lab | Neon Pulse, Shadow Stone (fresnel), Hologram (translucent scanlines), Gold metal, Glass, Hex Pulse, Water pool, Fire particles, **Post-Process Booth** |
| 2. Hazards Hall | Jump pad, 2 fire traps, tipping platform, spike pole, **Boulder Run** (step on the red mark) |
| 3. Zoo & Treasure | Crab in a glass cage, coins, extra life, shield, spawner, checkpoint |
| Credits Hall | Credits, Thank You, External Assets, **exit portal** to the Main Menu |

**Requirement check**
- **At least 5 materials / visual techniques:** emissive pulse, fresnel rim, translucent hologram, glass, water, hex pulse, particles, bounded post-process. (8)
- **At least 8 Blueprint mechanics:** jump pad, fire trap, rotating platform, spike pole, spline boulder, trigger, obstacle, crab, coin, extra life, shield, spawner, checkpoint, portal, exhibit sign. (15)
- **At least 4 interactive exhibits:** jump pad, fire traps, tipping platform, boulder trigger, coins and pickups, checkpoint, post-process booth. (7)
- **Return to menu:** BP_LevelPortal (NextLevel = /Game/Endterm/Maps/L_MainMenu). Play-tested and working.

### BP_ExhibitSign (new Blueprint, reusable)
Variables `TitleText` and `BodyText` (Text, Instance Editable).
```
Construction Script
 → Title.SetText (TitleText)
 → Body.SetText (BodyText)
```
One Blueprint is placed 27 times with different text, and the text updates in the editor right away.

### Post-Process Booth
A PostProcessVolume with **Infinite Extent (Unbound) unchecked**, so it only affects the camera inside the box. Saturation is 0, with vignette, film grain and higher contrast. Walking through turns the screen into an old black-and-white film.

---

## 3. Main Menu changes
Two buttons were added. The PLAY and QUIT logic was not touched:
```
On Clicked (UpsideButton / MuseumButton)
 → Cast To BP_EndtermGameInstance (Get Game Instance) → ResetRun
 → Set Input Mode Game Only → Set Show Mouse Cursor ☐
 → Open Level (by Name) "/Game/Endterm/Maps/L_UpsideDown" / "L_Museum"
```

## What to say at the defense
- "Shadow Jungle is the same game seen differently: the camera, materials, lighting and post-process all change, but the gameplay reuses my existing Blueprints (traps, crabs, boulder, checkpoints, pickups)."
- "The side view comes from one Blueprint: a plane constraint on the Character Movement plus a camera that follows with VInterpTo."
- "The museum is a playable showcase. Every exhibit is a real working Blueprint, and one reusable sign Blueprint gives each one a name and description through the Construction Script."
- "The post-process booth shows the difference between an unbound PostProcessVolume (the whole level, as in Shadow Jungle) and a bounded one that only works inside its box."
