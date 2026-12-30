================================================================================
                    MOB RULES â€” COMPLETE GAME DOCUMENTATION
                  (Human-Readable Blueprint & Technical Spec)
================================================================================

Document Purpose:
This file explains everything about "Mob Rules" in plain, well-organized
languageâ€”how to play, every rule and feature, how the code works under the hood,
and all exact game numbers. You can use this as a personal reference, a design
reference guide for future updates.


================================================================================
1. GAME OVERVIEW
================================================================================
- Game Title:        Mob Rules
- Genre:             3D Urban Crowd-Battle .io Game
- Platform:          Single-file HTML5 / CSS3 / JavaScript (Client-Side Only)
- Core Engine:       Three.js (r128 via CDN) â€” Zero external image/audio files
- Save System:       Browser localStorage (Key: "mob_rules_save_v5")
- Auto-Save:         Saves automatically every 2 seconds during gameplay, plus
                     immediately on purchases, challenge claims, and match end.
- Visual Theme:      Fiery crimson-ember frosted-glass UI over a warm golden-
                     hour low-poly 3D urban diorama.
- Performance Goal:  Smooth 60 FPS on laptops even with 40 active teams.


================================================================================
2. HOW TO PLAY (STEP-BY-STEP)
================================================================================
STEP 1: Customize on the Home Screen
  1. Enter your custom Team Name (default: "PseudoIntels233") or click the
     "Spin" button for a random funky name.
  2. Pick your Team Species from the 10-character roster (Human, Cat, Dog, etc.)
     and watch the live turntable preview update.
  3. Open "Colors" to buy/equip any of the 44 full-body team colors using Coins.
  4. Open "Challenges" to track 54 tasks and claim Diamond rewards.
  5. Open "Settings" to switch Mouse Mode (Follow Cursor vs. Hold Mouse Button),
     Graphics Quality, Music/SFX toggles, Master Volume, or Synth Music Track.

STEP 2: Configure Your Match
  1. Click the big "PLAY" button at the bottom of the Home Screen.
  2. Choose a Quick Timer Preset (1m, 2m, 3m, 5m, 7.5m, 10m) OR type exact
     Minutes (0â€“12) and Seconds (0â€“59) manually (clamped between 00:20 and 12:00).
  3. Slide the Total Teams selector between 6 and 40 teams.
  4. Choose Bot Difficulty: Very Easy, Easy, Medium (default), or Hard.
  5. Click "START MATCH".

STEP 3: Grow, Fight & Survive
  1. Fair 0-Start: Every team (you and all bots) starts with 1 lead runner (0
     followers).
  2. Touch neutral white pedestrians to convert them into your species & color.
  3. Pick up glowing Metal Recruits (Copper +5, Silver +10, Gold +15) for fast
     growthâ€”especially the guaranteed Gold (+15) at the Dead-End Pier tip.
  4. Hunt smaller rival mobs to absorb their units on direct contact. Avoid
     larger mobs!
  5. Once you reach 30+ members, your two Powerups unlock (Q: +20 Recruits,
     E: 5s Group Sprint, max 2 uses each).
  6. Win by having the largest crowd when the timer hits 00:00, OR by being the
     last surviving team on the map.


================================================================================
3. CONTROLS (KID-FRIENDLY MOUSE + OPTIONAL KEYBOARD)
================================================================================
Mouse / Touch Controls:
  - Move Cursor:       Steers your lead runner toward the glowing yellow ring
                       on the ground ("Follow Cursor" mode by default).
  - Hold & Drag:       Optional "Hold Mouse Button" mode in Settings.
  - On-Screen Clicks:  Every menu, powerup button (Q / E), pause, and mute
                       button can be clicked directly with the mouse.

Keyboard Controls (Optional):
  - W / A / S / D:     Steer Up / Left / Down / Right
  - Arrow Keys:        Alternative steering
  - Q:                 Activate +20 Recruits Powerup (requires 30+ members)
  - E or Spacebar:     Activate 5-Second Group Sprint (requires 30+ members)
  - P or Escape:       Pause / Resume Match
  - M:                 Toggle Mute (Music + SFX)


================================================================================
4. MAP SPECIFICATION: EMBER DISTRICT (SINGLE FLAGSHIP CITY)
================================================================================
Map Size: 220 x 220 world units (coordinates from -110 to +110 on X and Z).

Zone A â€” Central City & Sports Grounds:
  - 7 non-enterable residential/commercial buildings with varied heights and
    roof trims.
  - 8 solid trees acting as tactical choke points that split formations.
  - 3 Open Sports Grounds (turf speed modifier = 0.92x):
      1. Football Pitch     (x: -38, z: -42)
      2. Cricket Ground     (x: +38, z: -42)
      3. Basketball Court   (x: -38, z: +42)

Zone B â€” 3-Sided 4-Lane Highway Perimeter (North, West, East):
  - Road speed modifier = 1.12x (faster movement on asphalt).
  - 5 active moving Cars & Buses patrolling lanes.
  - 3 Painted Crosswalks with flashing Green/Red traffic lights that cycle
    (6.5s green / 4.0s red), temporarily pausing approaching vehicles so players
    can time crossings or herd rivals into traffic.

Zone C â€” South-East Coast, High-Tide Wave & Dead-End Pier:
  - Sandy beach & boardwalk (speed modifier = 0.85x) bordering ocean water.
  - Dead-End Wooden Pier extending into the water (tip at x: 90, z: 90) with a
    guaranteed Gold (+15) recruit spawn that respawns periodically.
  - High-Tide Wave: Rolls in every ~45 seconds for 4.2 seconds, accompanied by
    a HUD warning banner and wave sound, physically pushing any unit near the
    coast inland toward the city.

Zone D â€” Fatal Pits & Dynamic Manholes:
  - 3 Fixed Fatal Pits marked with bright yellow warning rims.
  - Dynamic Street-Corner Manholes: Spawn periodically (up to 3 active at once)
    with a 3-second pulsing orange warning ring before opening for 14 seconds.


================================================================================
5. CORE GAMEPLAY RULES & HARD INVARIANTS
================================================================================
1. Fair 0-Start:
   Every team spawns with exactly 1 lead anchor runner (0 followers).

2. No Crown / King-Transfer Mechanic:
   A lead anchor unit guides steering smoothly; if that unit is lost, another
   surviving unit seamlessly becomes the anchor without any crown UI.

3. Exact-Contact PvP:
   Only the specific rival units that physically touch/collide are converted
   (no cheap AoE wiping of an entire mob from a grazing touch).

4. Full Team Wipe Bonus:
   Converting a rival's final remaining unit grants +10 instant bonus recruits,
   triggers a brief 40ms hit-stop and subtle screen-shake, and awards extra
   coins at match end.

5. Morph-on-Capture:
   Any neutral white pedestrian or rival unit you capture immediately morphs
   into your team's Species AND Full-Body Color with a scale-bounce particle
   burst.

6. Species Chain-Reaction Taunts:
   Wiping out a rival team of a DIFFERENT species plays a cheeky procedural
   taunt sound + toast banner (e.g., "MEOW!", "WOOF!", "ZAP!") and makes your
   entire mob leap into the air in celebration.

7. Vehicle Kill Cap (Hard Invariant):
   Moving cars and buses kill a MAXIMUM of 3 units per hit burst (1.1s burst
   cooldown), so a single vehicle can never unfairly wipe a huge crowd.

8. Individual Pit / Manhole Cap (Hard Invariant):
   Only the individual units that step inside a pit or open manhole rim are
   eliminated; the rest of the crowd keeps running.

9. Shared Powerups (Player & Bots):
   - Locked until a team reaches >= 30 members.
   - Maximum 2 uses per powerup per match:
       * Q (+20 Recruits): Spawns 20 matching units around your lead runner.
       * E (Group Sprint): Boosts team speed from 16.8 to 26.5 for 5 seconds.
   - Bot teams follow the exact same 30+ unlock and 2-use limit.

10. Fair Bot Difficulty (No Stat Cheats):
    Difficulty only changes bot reaction interval (how fast bots re-evaluate
    threats, targets, and hazards)â€”never their speed or strength:
      * Very Easy: 0.48s reaction
      * Easy:      0.34s reaction
      * Medium:    0.22s reaction (Default)
      * Hard:      0.14s reaction


================================================================================
6. ROSTERS, SHOPS & REWARDS
================================================================================
A. 10 Playable Species (4 Categories):
   - Classic:   Human (run), Cat (hop), Dog (trot)
   - Animals:   Fox (trot), Wolf (trot), Bear (run)
   - Robots:    Unit-01 (run), Drone-Pup (float)
   - Celestial: Star-Kin (float), Nova-Wisp (float)

B. 44 Full-Body Team Colors (Color-Only Shop):
   - 100% skill-based PvP: NO hats, glasses, crowns, accessories, or 1â€“10 stat
     upgrades.
   - 4 Free Starters (Inferno Red, Ember Orange, Royal Cobalt, Emerald Leaf)
   - 40 Unlockable Shades priced from 150 Coins up to 6,000 Coins.
   - Guarantees unique shades across a full 40-team lobby.

C. Tiered Metal Recruits:
   - Copper: +5 units
   - Silver: +10 units
   - Gold:   +15 units (guaranteed spawn at Dead-End Pier tip + map spawns)

D. Match Coin Rewards Formula:
   - Placement Bonus: 1st = 450, 2nd = 260, 3rd = 160, 4th+ = 75 Coins
   - Wipe Bonus:      +90 Coins per rival team eliminated
   - Convert Bonus:   +2 Coins per unit converted

E. 54 Persistent Challenges (Subway Surfers Style):
   - Easy   (18 challenges): 1 Diamond each
   - Medium (16 challenges): 2â€“3 Diamonds each
   - Hard   (12 challenges): 4â€“5 Diamonds each
   - Expert  (8 challenges): 6â€“8 Diamonds each
   - Includes a "Claim All" button in the Challenges modal and a quick-claim
     banner on the End Screen.

F. Hard Time-Scaled Diamond Revive (Max 1 Revive Per Match):
   Cost scales based on which 10% decile of the match timer has elapsed:
     0â€“10%:   1 Diamond    |   50â€“60%:   8 Diamonds
     10â€“20%:  2 Diamonds   |   60â€“70%:  11 Diamonds
     20â€“30%:  3 Diamonds   |   70â€“80%:  14 Diamonds
     30â€“40%:  4 Diamonds   |   80â€“90%:  17 Diamonds
     40â€“50%:  6 Diamonds   |   90â€“100%: 20 Diamonds
   Reviving respawns you safely at the center with 30% of your peak crowd
   (minimum 5 units) and 2 seconds of invulnerability.


================================================================================
7. HOW IT IS MADE (TECHNICAL ARCHITECTURE)
================================================================================
Everything lives inside one self-contained HTML file (mob_rules.html) organized
into 12 clean sections inside an IIFE:

1. Geometry Merging (`mergeBufferGeometries`):
   Combines primitive Three.js shapes (boxes, spheres, cones, cylinders) into a
   single non-indexed BufferGeometry per speciesâ€”zero external 3D models needed.

2. Instanced Rendering (`THREE.InstancedMesh`):
   - One InstancedMesh pool per species (10 pools, up to 1,400 units max) plus
     one InstancedMesh pool for ground contact shadow blobs.
   - Pre-allocates `instanceColor` on every pool so Three.js r128 shares one
     PBR material (`unitMat`) cleanly with minimal draw calls.

3. Lighting & Diorama Aesthetics:
   - Directional sunlight with PCFSoftShadowMap (2048x2048 on High, 1024x1024
     on Balanced) + Hemisphere sky/ground fill light + horizon-matched Fog +
     ACESFilmicToneMapping.
   - Procedural 2D Canvas textures for grid ground and speckled asphalt.

4. Spatial Hash Grid (`CELL = 6`):
   - Every frame, active units are bucketed into 6x6 world-space grid cells.
   - Boids separation (spacing gap = 1.78) and exact-contact PvP checks only
     test units in the same or adjacent 3x3 cells, keeping collisions O(n) for
     smooth 60 FPS even with 40 teams.

5. Smooth Movement & Camera Physics:
   - Continuous per-frame cursor raycasting onto the ground plane so mouse
     steering never stalls as the camera moves.
   - Frame-rate-independent exponential damping (`1 - Math.exp(-k * dt)`) for
     turning, follower velocity, and 3/4 isometric camera zoom/follow.
   - Post-separation obstacle pass prevents corner/wall jitter.

6. Pooled 2D HUD & Off-Screen Edge Arrows:
   - 40 pre-created DOM elements for floating team pills, 40 for off-screen
     directional rival arrows (which scale larger when close and smaller when
     far), and 16 for floating metal recruit badgesâ€”zero DOM churn per frame.

7. Procedural Web Audio Engine:
   - Uses Web Audio API oscillators and gain envelopes to synthesize all SFX
     (clicks, pitch-escalating recruit pops, metal chimes, sprint whoosh, wipe
     thud, species taunts, car screech, wave rumble) and 4 looping synth music
     tracks (Inferno Drive, Ember Pulse, Crimson Bass, Solar Drift).


================================================================================
8. IDEAS FOR FUTURE VERSIONS (IF YOU EXPAND IT LATER)
================================================================================
- Add online multiplayer via WebSockets / WebRTC using the same spatial hash
  and exact-contact PvP rules.
- Add mobile virtual joystick overlay for touchscreens.
- Add seasonal map themes or weather toggles (rain, night headlights).
- Add replay / highlight clip export for 1st-place victories.
================================================================================
Â© 2026 Nityant Singhal. Released under the MIT License.