# 🔥 Mob Rules — 3D Urban .io Game

A single-file 3D crowd-battle `.io` game built with **Three.js** and vanilla JavaScript. Lead your swarm across the Ember District, absorb rivals through exact-contact PvP, dodge traffic and high-tide waves, and dominate lobbies of up to 40 teams—with zero external image, 3D model, or audio assets.

🎮 **[Play Live Here](https://Nityant-Singhal.github.io/mob-rules-3d/)**

![Mob Rules Gameplay](screenshot-gameplay.png)
![Mob Rules Home Screen](screenshot-home.png)
![Mob Rules Challenges UI](screenshot-ui.png)

## ✨ Key Features 
- **Fair, Skill-Based PvP:** Every team starts with 1 runner (0 followers). Conversions happen strictly on direct unit contact—no AoE wipes, no stat upgrades, and AI difficulty only adjusts reaction speed.
- **Dynamic Urban Diorama (Ember District):** A 220×220 map featuring a 3-sided 4-lane highway with traffic lights and moving vehicles (capped at 3 kills per hit burst), 3 sports grounds, fixed pits, dynamic warning manholes, and a South-East coast with periodic High-Tide Waves and a Dead-End Pier.
- **Customization & Progression:** 10 procedural 3D species (Humans, Animals, Robots, Celestial) with morph-on-capture and species taunts, 44 unlockable full-body team colors, 54 persistent challenges, time-scaled Diamond revives, and 2-second `localStorage` auto-saves.
- **Flexible Match Setup:** Support for 6–40 teams, customizable timers (`00:20` to `12:00`), and 4 AI difficulty tiers.
- **Shared Powerups:** Unlock **+20 Recruits (`Q`)** and **5s Group Sprint (`E`)** at 30+ members (2 uses each per match, shared fairly by both player and AI).

## 🕹️ Controls
| Input | Action |
|---|---|
| **Mouse Cursor** *(Follow or Hold mode)* | Steer your mob toward the ground ring |
| **W A S D** / **Arrow Keys** | Alternative keyboard steering |
| **Q** | Spawn +20 Recruits *(unlocks at 30+ members)* |
| **E** / **Space** | 5s Group Sprint *(unlocks at 30+ members)* |
| **P** / **Esc** | Pause / Menu |
| **M** | Mute / Unmute Audio |

## 🛠️ Technical Highlights
- **GPU Instancing (`THREE.InstancedMesh`):** Procedurally merges primitive geometries into 10 instanced species pools (up to 1,400 active units + contact shadows) to maintain smooth 60 FPS on laptops.
- **O(n) Spatial Hash Grid:** Buckets active units into 6×6 world cells every frame for fast Boids separation and exact-contact PvP collision checks.
- **Smooth Physics & Camera:** Continuous ground-plane mouse raycasting with frame-rate-independent exponential damping for turning, swarm movement, and dynamic zoom.
- **Zero-Churn DOM Pooling:** Pre-allocated pools for floating team counters, metal recruit badges, and distance-scaled off-screen rival arrows.
- **Procedural Web Audio Engine:** Synthesizes all SFX and 4 looping synth music tracks directly via the Web Audio API.

## 🚀 Run Locally
No build tools or dependencies needed—just download `index.html` and open it in any modern browser.

📄 **Full Technical Spec & Rules:** See [`DOCUMENTATION.md`](DOCUMENTATION.md)

© 2026 Nityant Singhal. Released under the MIT License.
