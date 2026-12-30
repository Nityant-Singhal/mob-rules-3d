<p align="center">
  <img src="screenshots/banner.svg" alt="Mob Rules 3D — Single-File 3D Urban .io Crowd Battle" width="100%" />
</p>

<p align="center">
  <a href="https://nityant-singhal.github.io/mob-rules-3d/"><img src="https://img.shields.io/badge/▶_Play_Live-F97316?style=for-the-badge&logoColor=white" alt="Play Live" /></a>
  <img src="https://img.shields.io/badge/Single_HTML_File-1C1924?style=for-the-badge" alt="Single HTML File" />
  <img src="https://img.shields.io/badge/Up_to_40_Teams-1C1924?style=for-the-badge" alt="Up to 40 Teams" />
  <img src="https://img.shields.io/badge/Three.js_InstancedMesh-1C1924?style=for-the-badge" alt="Three.js InstancedMesh" />
</p>

<p align="center">
  A single-file <strong>3D crowd-battle <code>.io</code> game</strong> built with <strong>Three.js</strong> and vanilla JavaScript. Lead your swarm across the <strong>Ember District</strong>, absorb rivals through exact-contact PvP, dodge traffic and high-tide waves, and dominate lobbies of up to 40 teams — zero external assets.
</p>

---

## Gallery

<p align="center">
  <img src="screenshot-gameplay.png" alt="Mob Rules 3D Gameplay in Ember District" width="96%" />
  <br/><sub><strong>Live Crowd Battle</strong> · Exact-contact PvP, traffic &amp; Ember District arena</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="screenshot-home.png" alt="Mob Rules 3D Home Screen" width="100%" />
      <br/><sub><strong>Home Screen &amp; Match Setup</strong> · 6–40 teams &amp; 4 bot tiers</sub>
    </td>
    <td width="50%" align="center">
      <img src="screenshot-ui.png" alt="Mob Rules 3D Challenges & Customization UI" width="100%" />
      <br/><sub><strong>Challenges &amp; Customization</strong> · 10 species, 44 colors &amp; 54 quests</sub>
    </td>
  </tr>
</table>

---

## Key Features

- **Fair, Skill-Based PvP** — Every team starts with 1 runner; conversions happen strictly on direct unit contact with no AoE wipes or pay-to-win stat upgrades.
- **Ember District (220×220)** — 4-lane highway with traffic lights and moving vehicles, 3 sports grounds, dynamic warning manholes, periodic High-Tide Waves, and a Dead-End Pier.
- **Customization & Progression** — 10 procedural 3D species (Humans, Animals, Robots, Celestial), 44 unlockable team colors, 54 persistent challenges, and 2-second `localStorage` auto-saves.
- **Shared Powerups** — Unlock **+20 Recruits (`Q`)** and **5s Group Sprint (`E`)** at 30+ members (2 uses each per match, shared fairly by player and bots).

---

## Controls

| Input | Action |
| :--- | :--- |
| **Mouse Cursor** *(Follow or Hold)* | Steer your mob toward the ground ring |
| **`WASD` / Arrow Keys** | Alternative keyboard steering |
| **`Q`** | Spawn +20 Recruits *(at 30+ members)* |
| **`E` / `Space`** | 5s Group Sprint *(at 30+ members)* |
| **`P` / `Esc`** | Pause / Menu |
| **`M`** | Mute / Unmute Audio |

---

## Under the Hood

- **GPU Instancing (`THREE.InstancedMesh`)** — 10 instanced species pools up to 1,400 units + contact shadows at smooth 60 FPS.
- **`O(n)` Spatial Hash Grid** — Fast 6×6 cell bucketing for Boids separation and exact-contact PvP checks.
- **Zero-Churn DOM Pooling & Web Audio** — Pooled HUD counters/arrows plus 4 synthesized looping synth tracks.

**Run Locally:** Download [`index.html`](index.html) and open it in any modern browser — no build step required.  
**Full Spec:** See [`DOCUMENTATION.md`](DOCUMENTATION.md).

---

<p align="center"><sub>© 2026 <strong>Nityant Singhal</strong> · Released under the MIT License.</sub></p>
