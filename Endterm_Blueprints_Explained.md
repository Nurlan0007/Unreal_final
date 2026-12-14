# Endterm Project: Every Blueprint and Every Node Explained

> UE5 Blueprint project: 4 levels (Main Menu → Jungle → Boss Arena → Reward).
> All new logic is in `/Game/Endterm/`. The original Blueprints and levels were **not changed**. Every new actor is a **child Blueprint** or a new Blueprint.

---

## Contents

0. [Big picture](#0-big-picture)
1. [Systems shared by all levels](#1-systems-shared-by-all-levels)
   - 1.1 BP_EndtermGameInstance
   - 1.2 Game Modes
   - 1.3 BP_EndCharacter (player)
   - 1.4 WBP_EndHUD
   - 1.5 Collectibles (Coin, Extra Life, Protection)
   - 1.6 BP_CollectibleSpawner
   - 1.7 BP_LevelPortal
   - 1.8 WBP_EndGameOver (lose state)
2. [Level 1: L_MainMenu](#2-level-1--l_mainmenu)
3. [Level 2: L_Jungle](#3-level-2--l_jungle)
4. [Level 3: L_BossArena](#4-level-3--l_bossarena)
5. [Level 4: L_Reward](#5-level-4--l_reward)
6. [Requirement checklist](#6-requirement-checklist)
7. [Defense cheat sheet](#7-defense-cheat-sheet)

**How to read the node chains**

```
Event / Node name        (pin values in brackets)
 → next node             ← comment
```
- `→` is the white **execution wire** (the order nodes run in).
- Things in brackets are **data pins** (the inputs you plug in).
- ✔ / ☐ is a checkbox pin that is ticked or unticked.

---

## 0. Big picture

```mermaid
flowchart LR
    A[L_MainMenu<br/>Play / Quit] -->|Play: ResetRun + Open Level| B[L_Jungle<br/>10+ challenges]
    B -->|BP_LevelPortal| C[L_BossArena<br/>Boss state machine]
    C -->|Boss dies → spawns portal| D[L_Reward<br/>Reward pedestal]
    D -->|Back to Menu| A
    B -. lives = 0 .-> G[WBP_EndGameOver]
    C -. lives = 0 .-> G
    G -->|Retry| B
    G -->|Menu| A
```

**Main idea:** levels are switched with **Open Level**. Open Level destroys every actor in the old level, including the player and their variables. So everything that must **survive between levels** (lives, coins, deaths, checkpoint) is stored in the **Game Instance**, which lives as long as the game runs.

---

## 1. Systems shared by all levels

### 1.1 BP_EndtermGameInstance

**Parent class:** GameInstance
**Where it's set:** Project Settings → Maps & Modes → **Game Instance Class = BP_EndtermGameInstance**

**Variables**

| Name | Type | Default | Meaning |
|---|---|---|---|
| RunLives | Integer | 3 | Lives left in this run |
| RunCoins | Integer | 0 | Coins banked from finished levels |
| Deaths | Integer | 0 | How many times the player died (shown on YOU WIN) |
| BossDefeated | Boolean | false | True after the boss dies |
| HasCheckpoint | Boolean | false | Is there a saved checkpoint? |
| CheckpointLevel | String | "" | Which level the checkpoint belongs to |
| CheckpointLocation | Vector | 0,0,0 | Where to respawn |

**Function ResetRun** (called when the player presses Play):
```
ResetRun
 → SET RunCoins = 0
 → SET RunLives = 3
 → SET Deaths = 0
 → SET BossDefeated = false
 → SET HasCheckpoint = false
 → SET CheckpointLevel = ""
```
**Why:** without this, a second run would start with the lives and coins left over from the first one.

**How other Blueprints reach it** (the same pattern everywhere):
```
Get Game Instance → Cast To BP_EndtermGameInstance → (As BP Endterm Game Instance) → Get/Set variable
```
Inside a widget, use **Get Game Instance** from the Widget category. It works the same way.

---

### 1.2 Game Modes

| Game Mode | Used in | Default Pawn | Why |
|---|---|---|---|
| **GM_Menu** | L_MainMenu | None | The menu only shows a camera and a widget; no character is needed |
| **GM_Endterm** | L_Jungle, L_BossArena, L_Reward | **BP_EndCharacter** | Spawns our child character at the Player Start |

Set in each level: **World Settings → GameMode Override**.

---

### 1.3 BP_EndCharacter (the player)

**Parent class:** `BP_ThirdPersonCharacter` (your original character). Because it's a **child**, it inherits running, jumping, the spin attack, coins and the camera. We only **add** new logic.

**New variables**

| Name | Type | Meaning |
|---|---|---|
| SpawnLocation | Vector | Where to respawn after a death |
| CanbeHit | Boolean | Short invincibility after a hit (stops one hazard hitting many times in a row) |
| isdead | Boolean | True when lives reach 0 (stops more damage) |
| protection / hasprotection | Boolean | Shield is active (set by BP_Protection) |
| shieldbarrier | Static Mesh Component ref | The visible glass sphere |

**New component:** `ShieldMesh`
- Mesh: Sphere, material `M_Glass`, scale (2, 2, 2.4)
- Visible ☐ (hidden at start), Cast Shadow ☐
- Collision: **NoCollision** (the barrier is only visual; it must not block or overlap anything)

---

#### Event BeginPlay

```
Event BeginPlay
 → Get Player Controller (Player Index 0)          ← stored for later nodes
 → InitShield                                      ← custom event (below)
 → Get Enhanced Input Local Player Subsystem (PC)
 → Add Mapping Context (IMC_Default, Priority 0)   ← movement and jump keys work
 → Create Widget (Class: WBP_EndHUD, Owning Player: PC)
 → Add to Viewport                                 ← Lives / Coins on screen
 → Set Input Mode Game Only (PC)
 → Set Show Mouse Cursor ☐ (PC)
 → SET SpawnLocation = Get Actor Location          ← first respawn point is where the level starts
 → Get Game Instance → Cast To BP_EndtermGameInstance
 → Branch ( HasCheckpoint AND
            Equal, Case Insensitive (CheckpointLevel, Get Current Level Name) )
      True → SET SpawnLocation = CheckpointLocation
           → Set Actor Location (CheckpointLocation, Teleport ✔)
 → SET CanbeHit = false
 → Delay (1.5)
 → SET CanbeHit = true                             ← 1.5 s spawn protection
```

| Node | Why it's there |
|---|---|
| Add Mapping Context | Enhanced Input won't read keys until a mapping context is added |
| Create Widget + Add to Viewport | Shows the HUD. The widget's Owning Player is the controller |
| Set Input Mode Game Only + hide cursor | After the menu (UI Only), control must go back to the game |
| Branch with "Equal (Case Insensitive)" | Only respawn at the checkpoint if it belongs to **this** level |
| Teleport ✔ | Moves the actor without sweeping, so it can't get stuck on walls on the way |

---

#### Custom events for the shield

```
Custom Event InitShield
 → SET shieldbarrier = ShieldMesh        ← BP_Protection uses the variable "shieldbarrier"

Custom Event HideShield
 → Set Visibility (Target: shieldbarrier, New Visibility ☐)

Custom Event ClearShield
 → SET protection = false
 → SET hasprotection = false
 → HideShield
```

**Why InitShield:** the original `BP_Protection` calls `Set Visibility` on a variable named `shieldbarrier`. If that variable is empty, you get an **"Accessed None"** error. InitShield fills it with our ShieldMesh component.

---

#### Event AnyDamage: lives, shield, respawn, Game Over

All hazards call **Apply Damage** on the player, and that fires this event.

```
Event AnyDamage (Damage, DamageType, InstigatedBy, DamageCauser)
 → Get Player Controller 0
 → Branch ( CanbeHit AND NOT isdead )                 ← ignore hits while invincible or dead
   True:
   → SET CanbeHit = false
   → Branch ( Damage < 9999  AND  (protection OR hasprotection) )

     ── TRUE: the shield absorbs a normal hit ──────────────
     → SET protection = false
     → SET hasprotection = false
     → HideShield                                     ← the glass sphere disappears
     → Launch Character (0, 0, 700, XY Override ☐, Z Override ✔)   ← small knock-up
     → Delay (1.5)
     → SET CanbeHit = true

     ── FALSE: a real death ────────────────────────────────
     → ClearShield                                     ← the shield is lost on death too
     → Cast To BP_EndtermGameInstance
     → SET RunLives = RunLives − 1
     → SET Deaths  = Deaths + 1
     → Spawn Emitter at Location (P_Explosion, Get Actor Location)
     → Disable Input (PC)
     → Stop Movement Immediately (Character Movement)
     → Branch ( RunLives <= 0 )
         True  (GAME OVER):
           → SET isdead = true
           → Delay (0.8)
           → Create Widget (WBP_EndGameOver, PC) → Add to Viewport
           → Set Show Mouse Cursor ✔
           → Set Input Mode UI Only (PC, Widget to Focus: Game Over widget)
           → Set Game Paused ✔
         False (RESPAWN):
           → Start Camera Fade (to black)
           → Delay
           → Set Actor Location (SpawnLocation, Teleport ✔)
           → Start Camera Fade (back to clear)
           → Enable Input (PC)
           → Delay (1.5)
           → SET CanbeHit = true
```

**Two kinds of damage**

| Damage | Who deals it | Result |
|---|---|---|
| **10** | Crab, fire trap, boss staff | A "hit". The shield can block it. Without a shield you lose a life |
| **100000** | Killing floor (water or pits), boulders | "Instant death". `Damage < 9999` is false, so the shield can't block it, and ClearShield removes it |

---

### 1.4 WBP_EndHUD

**Designer:** two text blocks at the top of the screen: **Lives** and **Coins**.
(The Apples, Mask and Boxes texts are set to **Collapsed**, and their logic was deleted when we removed those features.)

**Logic (Event Tick or bindings):**
```
Lives text  ← Get Game Instance → Cast To BP_EndtermGameInstance → RunLives → To Text
Coins text  ← Get Owning Player Pawn → Cast To BP_ThirdPersonCharacter → Coins → To Text
```
The coins on screen are the ones picked up **in this level**. The portal adds them to `RunCoins` at the end of the level.

---

### 1.5 Collectibles (3 types)

#### a) BP_Coin (original, unchanged)
```
OnComponentBeginOverlap → Cast To BP_ThirdPersonCharacter → Coins + 1 → Destroy Actor
```

#### b) BP_EndExtraLife (child of your `BP_ExtraLife`)
**The parent** (unchanged) already has:
```
OnComponentBeginOverlap (Sphere)
 → Cast To BP_ThirdPersonCharacter (Other Actor)
 → ApplyEffect (Character)
 → Destroy Actor
```
**The problem:** the parent's ApplyEffect casts to `BP_MyGameInstance`, which isn't our game instance, so it did nothing.

**The child overrides only ApplyEffect** (My Blueprint → Functions → Override → ApplyEffect; it appears as an event):
```
Event ApplyEffect (Character)
 → Get Game Instance → Cast To BP_EndtermGameInstance
 → SET RunLives = RunLives + 1
 → Print String ("Extra life! Lives: " + RunLives, Duration 3.0)
```
**Placed:** 8 in L_Jungle, one per section.

#### c) BP_Protection (your shield Blueprint, unchanged)
```
OnComponentBeginOverlap
 → Cast To BP_ThirdPersonCharacter
 → SET protection / hasprotection = true
 → Set Visibility (shieldbarrier, ✔)      ← the glass sphere appears around the player
 → Destroy Actor
```
It works with our character because of `InitShield` (1.3) and the `Damage < 9999` branch in AnyDamage.

**Placed:** 4 in L_Jungle (after the bridge, high ledge, boulder start, final platform) and 1 in L_BossArena.

---

### 1.6 BP_CollectibleSpawner

**Variables:** `SpawnCount` (Integer), `SpawnRadius` (Float), `CollectibleType` (Boolean: true = Protection, false = Coin)

```
OnComponentBeginOverlap (Box)
 → Get Actor Location                        ← centre of the burst
 → Cast To BP_ThirdPersonCharacter (Other Actor)   ← only the player triggers it
 → Do Once                                    ← fires only the first time
 → For Loop (First 0, Last SpawnCount)
     Loop Body:
     → Spawn Actor from Class
          Class    = Select (CollectibleType ? BP_Protection : BP_Coin)
          Location = spawner location
          Collision Handling = Always Spawn
     → Cast To BP_collectible (Return Value)
     → FlytoTarget (Target point =
          Rotate Vector Around Axis (
              Vector  = Make Vector (SpawnRadius, 0, 0),
              Angle   = ToFloat(Index × (360 / SpawnCount)),
              Axis    = (0, 0, 1))
          + spawner location)
```
**In plain words:** step on it once, and it shoots `SpawnCount` coins out **in a circle**. Each one gets an equal slice of 360°.

---

### 1.7 BP_LevelPortal (finishing a level)

**Variables:** `NextLevel` (String), `Used` (Boolean)

```
OnComponentBeginOverlap (Trigger)
 → Cast To BP_ThirdPersonCharacter (Other Actor)
 → Branch ( NOT Used )                ← stops it firing twice
 → SET Used = true
 → Get Game Instance → Cast To BP_EndtermGameInstance
 → SET RunCoins = RunCoins + Character.Coins    ← bank this level's coins
 → SET Character.Coins = 0
 → SET HasCheckpoint = false          ← the next level starts at its Player Start
 → Spawn Emitter at Location (P_Sparks)
 → Disable Input (Player Controller 0)
 → Start Camera Fade (From 0, To 1, Duration 0.8, Hold When Finished ✔)
 → Delay (0.9)
 → Open Level (by Name) (String To Name (NextLevel))
```

| Instance | NextLevel |
|---|---|
| Portal at the end of L_Jungle | `L_BossArena` |
| Portal spawned when the boss dies | `L_Reward` |

---

### 1.8 WBP_EndGameOver (lose state)

**Designer:** a "GAME OVER" title and two buttons: **Retry** and **Menu**.

```
On Clicked (RetryButton)
 → Get Owning Player
 → Get Game Instance → Cast To BP_EndtermGameInstance
 → SET RunLives = 3
 → Set Game Paused ☐
 → Set Input Mode Game Only (Owning Player)
 → Set Show Mouse Cursor ☐
 → Open Level (by Name) (Get Current Level Name)     ← restart this level

On Clicked (MenuButton)
 → Set Game Paused ☐
 → Open Level (by Name) ("/Game/Endterm/Maps/L_MainMenu")
```
**Why unpause first:** Set Game Paused stays on after Open Level, so the new level would load frozen.

---

## 2. Level 1: L_MainMenu

**Game Mode:** GM_Menu (no player character)
**Placed actors:** jungle scenery, a light, and **BP_MenuDirector** (an actor with a Camera component).
**Removed:** the ambient sound or music (you asked for no background sound).

### BP_MenuDirector

```
Event BeginPlay
 → Get Player Controller (0)
 → Set View Target with Blend (PC, New View Target: self, Blend Time 0)
       ← the screen now shows this actor's camera
 → Create Widget (WBP_MainMenu, Owning Player: PC)
 → Add to Viewport
 → Set Show Mouse Cursor ✔ (PC)
 → Set Input Mode UI Only (PC, Widget to Focus: menu widget)

Event Tick (DeltaSeconds)
 → Add Actor World Rotation (Delta Rotation: Yaw = DeltaSeconds × 4)
       ← the camera slowly turns, 4° per second
```

| Node | Why |
|---|---|
| Set View Target with Blend | There's no pawn to own a camera, so we tell the controller to view through this actor |
| Set Input Mode UI Only | Mouse clicks go to the buttons, not the game |
| Multiplying by DeltaSeconds | The same speed on fast and slow PCs |

### WBP_MainMenu

**Designer:** a title plus the **Play** and **Quit** buttons.

```
On Clicked (PlayButton)
 → Get Game Instance → Cast To BP_EndtermGameInstance
 → ResetRun                         ← 3 lives, 0 coins, no checkpoint
 → Get Owning Player
 → Set Input Mode Game Only
 → Set Show Mouse Cursor ☐
 → Open Level (by Name) ("/Game/Endterm/Maps/L_Jungle")

On Clicked (QuitButton)
 → Quit Game
```
**Why the full path `/Game/Endterm/Maps/...`:** a short name can fail when the map is in a subfolder. A failed Open Level silently loads the default map instead.

---

## 3. Level 2: L_Jungle

**Game Mode:** GM_Endterm. This is the main gameplay level (4–6 minutes). It's built as a long path of **sections**. Each section has 1 extra life, plus coins, shields and checkpoints between sections.

### 3.1 The challenges, in order

| # | Challenge | Blueprint(s) | What the player must do |
|---|---|---|---|
| 1 | Island jumps over water | BP_KillingFloor under the water | Jump island to island; falling in = death |
| 2 | Stairs and climb | Static meshes | Platforming |
| 3 | Crab arena | **BP_EndCrab** | Jump on crabs or avoid them |
| 4 | Fire-trap bridge | 3 × **BP_EndFireTrap** | Cross while the flames are off |
| 5 | Two tipping platforms | 2 × BP_RotatingPlatform | Keep moving; they rotate after you land |
| 6 | High path or low path | BP_ArrowBox / 2 × BP_EndCrab | Bounce up, or fight through crabs |
| 7 | Side-view section | **BP_CameraZone**, BP_SpikePole | Fixed side camera; time the spike pole |
| 8 | Boulder chase | **BP_EndBoulderA** + trigger | Run from the boulder; it smashes the wall |
| 9 | Boulder across the path | **BP_EndBoulderB** + trigger | Time your run past it |
| 10 | Final climb to the portal | Platforms, BP_LevelPortal | Reach the portal |
| + | Coin spawners, 3 checkpoints | BP_CollectibleSpawner, BP_EndCheckpoint | Rewards and save points |

**Collectibles in L_Jungle:** 52 coins · 8 BP_EndExtraLife · 4 BP_Protection.

---

### 3.2 BP_KillingFloor (original): water and pits

```
OnComponentBeginOverlap (Box)
 → Cast To BP_ThirdPersonCharacter (Other Actor)
 → Apply Damage (Damaged Actor: character, Base Damage 100000)
```
100000 means certain death: the shield can't block it (see AnyDamage).

---

### 3.3 BP_EndCrab (child of BP_Crab): enemy

**The parent** already moves the crab back and forth (Tick and Speed). The child sets `Speed = 3` and adds a **HurtBox** (Box Collision) component.

```
OnComponentBeginOverlap (HurtBox)
 → Cast To BP_EndCharacter (Other Actor)
 → Branch ( NOT Is Falling (Character Movement)  AND  NOT IsFlipped )
     True → Apply Damage (character, 10)
       ← it only hurts if you walk into it, not when you land on it

Event AnyDamage
 → Spawn Emitter at Location (P_Explosion, Get Actor Location)
 → Destroy Actor
       ← the player's spin attack applies damage to the crab, and it explodes
```

| Node | Why |
|---|---|
| Is Falling | When you are in the air (jumping onto the crab) you don't get hurt; this rewards jumping |
| IsFlipped | A crab you jumped on is stunned and harmless |

---

### 3.4 BP_EndFireTrap (child of BP_FireTrap): fire hazard

**Variables:** `Burning` (Boolean), `StartDelay` (Float, different on each trap so they don't fire together)

```
Event BeginPlay
 → Deactivate (P_Explosion)                ← flames off at start
 → SET Burning = false
 → Delay (0.5 + StartDelay)
 → FireLoop
 → BurnCheck

Custom Event FireLoop                       ← flames on for 1 s, off for 2.2 s, forever
 → Activate (P_Explosion, Reset ✔)
 → SET Burning = true
 → Delay (1.0)
 → Deactivate (P_Explosion)
 → SET Burning = false
 → Delay (2.2)
 → FireLoop                                 ← calls itself = loop

Custom Event BurnCheck                       ← checks damage 5 times per second
 → Delay (0.2)
 → Branch ( Burning
            AND Get Horizontal Distance To (Get Player Character 0) < 90
            AND Get Vertical Distance To   (Get Player Character 0) < 220 )
     True  → Apply Damage (Get Player Character 0, 10) → BurnCheck
     False → BurnCheck
```

| Node | Why |
|---|---|
| Custom event calling itself after a Delay | A simple timer loop, without a Timeline |
| Horizontal distance < 90 | The damage area is only the flame itself. This was made smaller after "I take damage from far away" |
| Vertical distance < 220 | You can't be hurt from a platform high above |

**Placed:** 3 traps on the bridge at X = 6050 / 6500 / 6950, Z = 410, scale (1.5, 1.5, 1).

---

### 3.5 BP_RotatingPlatform (original): tipping platforms

```
OnComponentBeginOverlap (OverlapZone)
 → Branch ( NOT bRotated )
 → SET bRotated = true
 → Timeline RotatePlatform (output: RotationAlpha)
     Update → Add Local Rotation (PlatformMesh, Make Rotator (Roll 0, Pitch RotationAlpha))
```
You land, and the platform starts tipping, so you have to jump on quickly. There are 2 at X = 9150 / 9600, scale 3. A safe plank comes after them.

---

### 3.6 BP_ArrowBox (original): bounce pad on the high path

```
OnComponentBeginOverlap (TopTrigger)
 → Cast To BP_ThirdPersonCharacter
 → Launch Character (0, 0, 1500, Z Override ✔)    ← a big jump up to the high path
 → Spawn Emitter (explosion effect)
```

---

### 3.7 BP_CameraZone: camera switching

**Components:** `Zone` (Box Collision) plus a `Camera` placed to look at the section from the side.

```
OnComponentBeginOverlap (Zone)
 → Cast To BP_ThirdPersonCharacter (Other Actor)
 → Set View Target with Blend (Get Player Controller 0, New View Target: self, Blend Time 1.0)
       ← smooth 1-second move to the side camera

OnComponentEndOverlap (Zone)
 → Cast To BP_ThirdPersonCharacter (Other Actor)
 → Set View Target with Blend (Get Player Controller 0, New View Target: character, Blend Time 1.0)
       ← back to the normal follow camera
```
**Key fact:** Set View Target works on **any actor with a camera component**. The controller simply looks through it.

---

### 3.8 BP_SpikePole (original): side-scroller hazard

```
Event BeginPlay
 → Timeline SpikeMovement (output: zOffset)
     Update → Set Relative Location (Cylinder, Make Vector (0, 0, zOffset))   ← the pole moves up and down

OnComponentBeginOverlap (Box)
 → Cast To BP_ThirdPersonCharacter
 → Launch Character (1800, 0, 0)      ← pushes the player away
```

---

### 3.9 BP_EndBoulderA / BP_EndBoulderB (children of BP_Spline1 / BP_Spline2): spline hazard

**Components (from the parent):** `Spline` (the path), `Sphere` (the boulder mesh with collision)
**Variables:** `CanMove` (Boolean), `DistanceAlongSpline` (Float), `SplineSpeed` (Float: A = 420, B = 380)

**Construction Script (child):** sets the spline points so the path follows our jungle track.

**Started by:** a trigger box (BP_Trigger) in the level. When the player overlaps it → SET `CanMove = true` on the boulder.

```
Event Tick (DeltaSeconds)
 → Branch ( CanMove )
     True:
     → SET DistanceAlongSpline = DistanceAlongSpline + DeltaSeconds × SplineSpeed
     → Set Relative Transform (Sphere,
           Location/Rotation = Get Transform at Distance Along Spline (Spline, DistanceAlongSpline),
           Scale = Get Relative Scale 3D (Sphere))
       ← each frame the boulder moves a little further along the path

OnComponentBeginOverlap (Sphere)
 → if Other Actor is the player   → Apply Damage (100000)     ← crushed = instant death
 → if Other Actor is the obstacle → Destroy Actor (obstacle)  ← the boulder smashes the wall
```

| Node | Why |
|---|---|
| Get Transform at Distance Along Spline | Turns "how far along the path" into a world position |
| × DeltaSeconds | The same speed at any FPS |
| SplineSpeed 420 / 380 | Slowed down after your feedback that it was too fast |

**This is the "spline hazard that interacts with obstacles" requirement.**

---

### 3.10 BP_EndCheckpoint: checkpoint

**Components:** `Trigger` (Box), `Flag` (Static Mesh), `Glow` (Point Light)
**Variables:** `Activated` (Boolean)

```
OnComponentBeginOverlap (Trigger)
 → Cast To BP_EndCharacter (Other Actor)
 → Branch ( NOT Activated )                 ← each checkpoint works once
 → SET Activated = true
 → loc = Get Actor Location + Make Vector (0, 0, 100)   ← a bit above the ground
 → Get Game Instance → Cast To BP_EndtermGameInstance
 → SET HasCheckpoint = true
 → SET CheckpointLevel = Get Current Level Name
 → SET CheckpointLocation = loc
 → Character → SET SpawnLocation = loc       ← used right away on the next death
 → Set Material (Flag, Element 0, M_Metal_Gold)  ← the flag turns gold
 → Set Light Color (Glow, green)
 → Spawn Emitter at Location (P_Sparks, loc)
```
**Why save it in two places:**
- **SpawnLocation (character):** a fast respawn without reloading the level.
- **Game Instance:** survives Open Level (e.g. Retry), and BeginPlay reads it back.

**Placed:** 3 in L_Jungle, between the big sections.

---

### 3.11 End of L_Jungle

**BP_LevelPortal** with `NextLevel = L_BossArena` (logic in 1.7).

---

## 4. Level 3: L_BossArena

**Game Mode:** GM_Endterm
**Layout:**
- A bridge into a round arena, with the **BP_EndBoss** in the middle.
- A spiral of **8 stone steps** (BossSteps) around the boss, because its head is about 840 units high and a normal jump only reaches about 250.
- 24 coins (bridge, a ring of radius 1900, the steps) and 1 BP_Protection (Shield_Arena).
- No sounds (the boss hit sounds were removed).

### 4.1 E_BossState (Enumeration)

| Value | Meaning |
|---|---|
| Idle | Waits; the staff is harmless |
| Attack | Spins with the staff; touching the staff hurts you |
| Vulnerable | Dizzy; its head can be hit |
| Hurt | Was just hit (short reaction) |
| Dead | Defeated |

```mermaid
stateDiagram-v2
    [*] --> Idle : BeginPlay + 2 s
    Idle --> Attack : after Delay (2.2 − 0.35×Stage)
    Attack --> Vulnerable : SpinTime ≥ SpinDuration
    Vulnerable --> Idle : after Delay (3.2 − 0.4×Stage) and no hit
    Vulnerable --> Hurt : player lands on head
    Hurt --> Idle : HP > 0
    Hurt --> Dead : HP ≤ 0
    Dead --> [*] : spawns portal to L_Reward
```

### 4.2 BP_EndBoss (copy of BP_Boss; the original is untouched)

**Components:** `Body` (mesh), `Staff` (mesh), `StaffDownPoint` (Scene Component, the staff's attack pose), `Box` (the staff's damage box), `HurtTrigger` (the weak point on its head)

**Variables**

| Name | Type | Meaning |
|---|---|---|
| State | E_BossState | Current state |
| HP / MaxHP | Float | 5 / 5 |
| Stage | Float | MaxHP − HP = 0…4, the difficulty level |
| Canbehurt | Boolean | True only while Vulnerable |
| SpinSpeed / SpinDuration / SpinTime | Float | Attack settings |
| StaffUpLoc | Vector | The staff's start position |
| BodyScale | Vector | Normal body scale (for the squash effect) |
| HPWidget | WBP_EndBossHP ref | The HP bar on screen |

---

#### Event BeginPlay
```
Event BeginPlay
 → SET MaxHP = 5
 → SET HP = 5
 → SET StaffUpLoc = Get Relative Location (Staff)
 → SET BodyScale  = Get Relative Scale 3D (Body)
 → Create Widget (WBP_EndBossHP, Owning Player: Get Player Controller 0)
 → SET HPWidget = Return Value
 → Add to Viewport (HPWidget)
 → Delay (2.0)                         ← the player gets 2 s to look around
 → EnterIdle
```

#### Custom Event UpdateHUD (refreshes the HP bar and the status text)
```
UpdateHUD
 → Set Percent (HPWidget.HPBar, HP / MaxHP)          ← 5/5 = 100 %, 4/5 = 80 % …
 → Switch on E_BossState (State)
     Idle       → Set Text (StateText, "The guardian is watching you...")
     Attack     → Set Text (StateText, "SPIN ATTACK! Stay away from the staff!")
     Vulnerable → Set Text (StateText, "DIZZY! Jump on its head!")
     Hurt       → Set Text (StateText, "HIT!")
     Dead       → Set Text (StateText, "DEFEATED")
```

#### Custom Event EnterIdle
```
EnterIdle
 → SET State = Idle
 → SET Canbehurt = false
 → SET Stage = MaxHP − HP                ← 0 at full HP, 4 at the last hit point
 → UpdateHUD
 → Delay ( 2.2 − 0.35 × Stage )          ← 2.2 s → 0.8 s: less rest each stage
 → Switch on E_BossState (State)
     Idle → EnterAttack                  ← only attack if still Idle (safety check)
```

#### Custom Event EnterAttack
```
EnterAttack
 → SET State = Attack
 → SET SpinTime = 0
 → SET SpinSpeed    = 200 + 90 × Stage   ← 200 → 560 degrees per second
 → SET SpinDuration = 2.5 + 0.6 × Stage  ← 2.5 s → 4.9 s
 → UpdateHUD
 → Spawn Emitter at Location (P_Sparks, Get Actor Location)
 → Move Component To (Staff,
        Target Relative Location = Get Relative Location (StaffDownPoint),
        Target Relative Rotation = Get Relative Rotation (StaffDownPoint),
        Over Time 0.3)                   ← the staff swings down into attack position
```

#### Event Tick: the actual spinning
```
Event Tick (DeltaSeconds)
 → Switch on E_BossState (State)
     Attack:
       → Add Actor World Rotation (Yaw = DeltaSeconds × SpinSpeed)
       → SET SpinTime = SpinTime + DeltaSeconds
       → Branch ( SpinTime >= SpinDuration )
           True → EnterVulnerable
     Vulnerable:
       → Add Actor World Rotation (Yaw = DeltaSeconds × 25)   ← slow, dizzy wobble
```

#### Custom Event EnterVulnerable
```
EnterVulnerable
 → SET State = Vulnerable
 → SET Canbehurt = true
 → UpdateHUD
 → Spawn Emitter at Location (P_Steam_Lit, Actor Location + (0, 0, 250))  ← "dizzy" smoke above its head
 → Delay ( 3.2 − 0.4 × Stage )           ← 3.2 s → 1.6 s window to hit it
 → Switch on E_BossState (State)
     Vulnerable → EnterIdle              ← the player missed the window
```

#### Staff damage: OnComponentBeginOverlap (Box)
```
OnComponentBeginOverlap (Box)
 → Cast To BP_ThirdPersonCharacter (Other Actor)
 → Switch on E_BossState (State)
     Attack → Apply Damage (character, 10)     ← only hurts while spinning
```

#### Weak point: OnComponentBeginOverlap (HurtTrigger)
```
OnComponentBeginOverlap (HurtTrigger)
 → Cast To BP_ThirdPersonCharacter (Other Actor)
 → Switch on E_BossState (State)
     Vulnerable → Launch Character (character, 0, 0, 950, Z Override ✔)  ← bounce off its head
                → TakeHit
```

#### Custom Event TakeHit
```
TakeHit
 → SET State = Hurt
 → SET Canbehurt = false
 → SET HP = HP − 1
 → UpdateHUD
 → Set Relative Scale 3D (Body, BodyScale × (1.4, 1.4, 0.5))   ← squash effect
 → Spawn Emitter at Location (P_Sparks)
 → Delay (0.6)
 → Set Relative Scale 3D (Body, BodyScale)                    ← back to normal
 → Branch ( HP <= 0 )
     True  → Die
     False → EnterIdle                    ← next round, now harder (Stage +1)
```

#### Custom Event Die
```
Die
 → SET State = Dead
 → UpdateHUD                               ← "DEFEATED"
 → Spawn Emitter at Location (P_Explosion, Scale 4,4,4)
 → Get Game Instance → Cast To BP_EndtermGameInstance → SET BossDefeated = true
 → Delay (1.5)
 → Remove from Parent (HPWidget)           ← the HP bar disappears
 → Spawn Actor from Class (BP_LevelPortal,
        Transform: Actor Location + (0, 0, −390),   ← on the floor, reachable
        Collision Handling: Always Spawn)
 → Destroy Actor (self)
```

### 4.3 How the difficulty rises (table)

| Hits taken | Stage | Idle wait | Spin speed | Spin time | Dizzy window |
|---|---|---|---|---|---|
| 0 | 0 | 2.20 s | 200°/s | 2.5 s | 3.2 s |
| 1 | 1 | 1.85 s | 290°/s | 3.1 s | 2.8 s |
| 2 | 2 | 1.50 s | 380°/s | 3.7 s | 2.4 s |
| 3 | 3 | 1.15 s | 470°/s | 4.3 s | 2.0 s |
| 4 | 4 | 0.80 s | 560°/s | 4.9 s | 1.6 s |

### 4.4 WBP_EndBossHP

**Designer:** `HPBar` (Progress Bar, red fill) and `StateText` (Text Block) at the top centre.
Both are marked **Is Variable ✔**, so BP_EndBoss can get them from the HPWidget reference. The boss does all the updates (UpdateHUD), so the widget has no logic of its own.

---

## 5. Level 4: L_Reward

**Game Mode:** GM_Endterm
**Layout:** a calm area with a path of 19 coins leading to a glowing **BP_RewardPedestal**. There are no enemies. This is the **win state**.

### 5.1 BP_RewardPedestal

**Components:** `Trigger` (Box), pedestal mesh, glow
**Variables:** `Used` (Boolean)

```
OnComponentBeginOverlap (Trigger)
 → Get Player Controller (0)
 → Cast To BP_ThirdPersonCharacter (Other Actor)
 → Branch ( NOT Used )
 → SET Used = true
 → Get Game Instance → Cast To BP_EndtermGameInstance
 → SET RunCoins = RunCoins + Character.Coins    ← bank the last coins
 → SET Character.Coins = 0
 → Spawn Emitter at Location (P_Explosion)      ← celebration effect
 → Delay (1.0)
 → Create Widget (WBP_YouWin, Owning Player: PC)
 → Add to Viewport
 → Set Show Mouse Cursor ✔ (PC)
 → Set Input Mode UI Only (PC, Widget to Focus: YouWin widget)
 → Set Game Paused ✔
```

### 5.2 WBP_YouWin

**Designer:** a "YOU WIN!" title, `StatsText` (Text Block, Is Variable ✔) and a **Back to Menu** button.

```
Event Construct
 → Get Game Instance → Cast To BP_EndtermGameInstance
 → Set Text (StatsText,
      To Text (
        Replace (
          Append( "Coins collected:  " + ToString(RunCoins), "|", "Deaths:  " + ToString(Deaths) ),
          From "|"  To  <new line> )))
       ← result:
          Coins collected:  N
          Deaths:  N

On Clicked (MenuButton)
 → Set Game Paused ☐
 → Open Level (by Name) ("/Game/Endterm/Maps/L_MainMenu")
```
**Why Replace "|" with a new line:** typing a new line straight into a Blueprint string pin is awkward, so we write `|` and swap it for a line break.

---

## 6. Requirement checklist

| Requirement | Done with |
|---|---|
| 4 levels | L_MainMenu, L_Jungle, L_BossArena, L_Reward |
| ≥ 10 challenges | L_Jungle table (3.1) plus the boss fight |
| ≥ 3 collectible types | BP_Coin, BP_EndExtraLife, BP_Protection |
| Spawners | BP_CollectibleSpawner (For Loop + Spawn Actor in a circle) |
| Checkpoints and respawn | BP_EndCheckpoint → SpawnLocation + Game Instance; AnyDamage teleports you back |
| Win state | BP_RewardPedestal → WBP_YouWin |
| Lose state | RunLives ≤ 0 → WBP_EndGameOver |
| Spline hazard that hits obstacles | BP_EndBoulderA/B move along a spline and destroy the wall |
| Camera switching | BP_CameraZone (Set View Target with Blend) and BP_MenuDirector |
| Boss state machine | E_BossState + Switch on Enum in BP_EndBoss |
| Boss HP bar | WBP_EndBossHP, Set Percent (HP / MaxHP) |
| Rising difficulty | Stage = MaxHP − HP changes speed, duration and windows |
| Reward pedestal | BP_RewardPedestal |
| Original BPs untouched | Everything new is a child or new BP in `/Game/Endterm` |

---

## 7. Defense cheat sheet

1. **Why a Game Instance?** Open Level destroys every actor, including the player. The Game Instance lives for the whole game, so lives, coins, deaths and the checkpoint go there.
2. **Why child Blueprints?** We must not change the originals. A child inherits all the parent's logic and only adds to or overrides it (for example, BP_EndExtraLife overrides only ApplyEffect).
3. **How does damage work?** Hazards call **Apply Damage**, and the player's **Event AnyDamage** handles everything. Damage 10 is a normal hit (the shield can block it). Damage 100000 is an instant death (water, pits, boulders).
4. **Why CanbeHit?** Overlaps can fire many times in a row. A short invincibility window (Delay 1.5) stops you losing several lives at once.
5. **Checkpoint:** it saves the location on the character (fast respawn) and in the Game Instance (survives reloads). BeginPlay checks that the checkpoint is for this level, then teleports the player there.
6. **Spline boulder:** on each Tick, Distance += Speed × DeltaSeconds, then Get Transform at Distance Along Spline moves the sphere. Its overlap kills the player or destroys the obstacle.
7. **Camera switch:** a trigger box plus **Set View Target with Blend**: to the zone camera on enter, back to the character on exit.
8. **Boss:** a state machine with the E_BossState enum. Every event first sets State, and Tick and the overlaps use **Switch on Enum**. So the staff only hurts in Attack, and the head can only be hit in Vulnerable.
9. **Difficulty:** Stage = MaxHP − HP. Spin speed and duration go up, and the rest time and dizzy window go down.
10. **HP bar:** Set Percent = HP / MaxHP, updated in UpdateHUD after every state change.
11. **Win and lose:** the pedestal shows YOU WIN with stats from the Game Instance. 0 lives shows GAME OVER with Retry (lives back to 3, reload the level) and Menu.
