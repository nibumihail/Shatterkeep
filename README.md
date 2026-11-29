# 🏰 Shatterkeep

A 2D medieval physics-based catapult siege game built in **Construct 3**, featuring progressive fortress destruction, wind physics, tactical ammo management, and a final boss encounter.

## 🎮 Gameplay & Features

- **Physics-Based Siege Mechanics:** Built with Construct 3's Box2D physics engine—damage is dynamically calculated from impact velocity, allowing structures to collapse realistically.
- **Tactical Weapon System (Limited Ammo):**
  - **Heavy Boulder (`[1]`):** High mass and impact damage; designed to shatter heavy stone pillars and deal high damage to the Boss.
  - **Triple Cannonball (`[2]` + `Space`):** Splits mid-air into 3 lighter projectiles; effective against wooden beams and exposed goblins, but weak against stone.
  - **Gunpowder Bomb (`[3]` + `Space` or on impact):** Detonates into a radial shockwave with screen shake, damaging clustered defenses and triggering chain reactions.
- **3 Progressive Levels:**
  1. **Level 1 – The Outpost:** Calm wind, stone guard wall, and a 2-story goblin tower.
  2. **Level 2 – The Powder Depot:** Strong headwind (`-5.5`), fortified double structure, armored goblin captain, and strategically placed explosive TNT barrel.
  3. **Level 3 – The Goblin King's Citadel:** Tailwind (`+4`), 3-story stronghold, a vertically oscillating stone shield (`Sine` behavior), and the **Goblin King Boss**.
- **Visual & Audio Polish:** Custom 2D hand-painted cartoon sprites, cracked block states below 50% HP, debris & fire particle effects, star rating system (`★☆☆` – `★★★`), background music, and full SFX.
- **Optimized Visual Scripting:** Complete game logic implemented in **38 events** (within Construct 3 Free Edition limits), sharing a single event sheet across all playable levels.

---

## 🕹️ Controls

| Input | Action |
| :--- | :--- |
| **Left Click + Drag & Release** | Aim catapult trajectory and set launch power |
| **`1` / `2` / `3`** | Switch between Heavy Boulder, Triple Cannonball, and Bomb |
| **`Space`** | Activate mid-air ability (Split Shot / Manual Bomb Detonation) |
| **`R`** | Quick restart current level |

---

## 🛠️ Tech Stack

- **Engine:** Construct 3 (Event Sheets visual programming)
- **Behaviors:** Physics (Box2D), Sine, Fade, ScrollTo (Camera Shake)
- **Audio:** Construct 3 Audio Plugin (background music + impact/explosion SFX)

---

## ▶️ How to Open & Run

Because this repository hosts the Construct 3 source project (`.c3p`):

1. Download **`Shatterkeep.c3p`** from this repository.
2. Open [Construct 3 Editor](https://editor.construct.net/) in your browser.
3. Click **Open local file** and select `Shatterkeep.c3p`.
4. Press **Preview (`Play`)** from `MainMenu` to start the game.
