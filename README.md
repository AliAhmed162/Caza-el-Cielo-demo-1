# Caza el Cielo — Demo 1

A 3D tactical shooter built in **Unreal Engine 5.8 (C++)**, set in the steampunk scrap village of **Scrapopolis** with an embedded **Indoor Shooting Range** and an endless swarm of **15 AI sky drones**.

---

## Download & Play (Windows `.exe`)

Because Unreal Engine 5 packaged builds exceed GitHub's 100 MB per-file commit limit, the complete standalone Windows build is attached directly under **[Releases → `v1.0-demo1`](https://github.com/AliAhmed162/Caza-el-Cielo-demo-1/releases/tag/v1.0-demo1)**:

1. Download **`Caza-el-Cielo-demo-1-Windows.zip`** (~1.0 GB) from the [Releases](https://github.com/AliAhmed162/Caza-el-Cielo-demo-1/releases) page.
2. Extract the ZIP archive anywhere on Windows 10/11 (64-bit).
3. Open the extracted `Windows/` folder and double-click **`MyProject.exe`**.

---

## Features (Demo 1)

- **Main World (`Scrapopolis`) + Embedded Indoor Shooting Range:** Seamless steampunk village map with an enterable indoor range (6 firing booths, armory desk, moving paper targets, and open exit into the village plaza).
- **Military Mercenary Bandit Character:** Over-the-shoulder tactical camera with smooth Aim Down Sights (`RMB`) and First-Person toggle (`V`).
- **8 Interactable Desk Weapons (`[ E ]` Box UI):**
  - Rifles (`AR4`, `KA-47`, `KA-74U` — 30 rounds, 3 shots to down a drone; `KA-Val` — 20 rounds, 3 shots)
  - Pistols (`Tactical Heavy Pistol`, `Compact .45 Pistol` — 7 rounds, 1 shot to down a drone)
  - `SMG-11` (25 rounds, 4 shots) & `Combat Tactical Shotgun` (6 rounds, 6 pellets)
- **Endless 15-Drone Sky Swarm:** 15 active Aeris & Legacy drones patrol across Close, Middle, and Far sky bands with glowing beacons and automatic endless respawning when shot down.

---

## Controls

| Key | Action |
| :--- | :--- |
| **`W A S D`** / Arrows | Move |
| **`Left Shift`** | Sprint |
| **`Space`** | Jump |
| **`E`** | Equip / Swap nearby desk weapon |
| **`Left Mouse`** | Fire |
| **`Right Mouse`** | Aim Down Sights (ADS) |
| **`R`** | Reload *(auto-reloads when empty)* |
| **`V`** | Toggle 3rd-Person / 1st-Person Camera |
| **`Alt + F4`** | Exit Game |

---

## Repository Contents

- `Source/` — C++ game module (`MercenaryCharacter`, `MercenaryHUD`, `MercenaryGameMode`, `WeaponTypes`, `WeaponPickupActor`, `SkyDroneActor`, `SkyDroneSpawner`)
- `Config/` — Unreal Engine 5.8 project & packaging configuration
- `MyProject.uproject` — UE 5.8 project descriptor
- **[Releases](https://github.com/AliAhmed162/Caza-el-Cielo-demo-1/releases)** — Complete playable standalone Windows build (`MyProject.exe` + cooked `.pak`/`.ucas`)

---

## Copyright & License

**Copyright © 2026 Ali Ahmed. All Rights Reserved.**

This project is **proprietary and not open source**—published strictly for academic project evaluation and portfolio showcase only. Copying, modifying, redistributing, or reusing the source code or builds without written permission is strictly prohibited. All third-party Unreal Engine & Fab assets remain the exclusive property of their respective creators and may not be extracted or reused.

See [LICENSE](./LICENSE) for full terms. Contact: `320240162@ejust.edu.eg` | `aliahmed1620062@gmail.com`
