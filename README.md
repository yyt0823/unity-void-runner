# Terrain Survival — Unity 3D First-Person Game

![Unity](https://img.shields.io/badge/Unity-2022.3_LTS-black?logo=unity) ![C#](https://img.shields.io/badge/C%23-game_scripting-239120?logo=csharp) ![URP](https://img.shields.io/badge/Render_Pipeline-URP-blue) ![License](https://img.shields.io/badge/license-MIT-green)

A first-person survival game built from scratch in Unity where the player must **collect resources**, **aim and fire projectiles** to procedurally build platforms, and **outrun an expanding void** that consumes the terrain behind them.

> Built as part of McGill COMP 521 (Modern Computer Games) to explore real-time game systems, physics-driven interactions, and procedural environment generation.

---

## Gameplay

### Phase 1 — Collect
Explore a URP-lit terrain and collect 10 randomly spawned pickups before the void catches up.

![Phase 1 – Collecting](stage1.gif)

### Phase 2 — Build & Survive
Each pickup becomes one shot. Fire into the canyon to **procedurally spawn walkable platforms** exactly where your projectile lands. Fall in — game over.

![Phase 2 – Shooting platforms](stage2.gif)

---

## Technical Highlights

### Procedural Platform Spawning
When a projectile enters the `CavityVolume` trigger, its XZ impact position is snapped to a configurable grid and a platform prefab is instantiated at a fixed world height. The projectile then notifies its owner (`Shooter`) via a callback to free the one-bullet-at-a-time constraint.

```
Projectile → OnTriggerEnter(CavityVolume)
           → CavityVolume.Instantiate(platform at snapped XZ)
           → proj.Finish() → Shooter.NotifyProjectileFinished()
```

### Expanding Void (Dynamic Collider)
`ExpandingCavity` tracks the player's world Z position every frame and **grows its BoxCollider forward in real time** — anchored at a fixed back wall so it never retreats. A local-to-world scale correction ensures the collider length stays accurate regardless of parent transforms.

### Resource-Gated Shooting
Pickups double as ammo. `PickupManager` tracks a `collected` count; `Shooter` only instantiates a projectile if `inventory.loaded()` is true. This creates a tight loop: every missed shot is a platform you can't build.

### Footprint Trail System
`trail_generation` samples the player's position every `footprintInterval` units of travel and stamps a rotated prefab flat on the ground — giving players a visual history of where they've been.

### Platform Cleanup
`PlatTrack` uses `OnControllerColliderHit` to detect when the player steps onto a new platform and **destroys the previous one**, keeping the scene lean without a garbage-collection spike.

---

## Systems Overview

| System | Script | Pattern |
|---|---|---|
| Pickup collection & ammo | `PickupManager` | State machine (collect → shoot) |
| Random terrain spawning | `PickupSpawner` | Procedural placement on active Terrain |
| Projectile firing | `Shooter` + `Projectile` | Observer (NotifyProjectileFinished) |
| Cavity platform spawn | `CavityVolume` | Physics trigger + prefab instantiation |
| Growing void | `ExpandingCavity` | Real-time dynamic collider |
| Footprint trail | `trail_generation` | Distance-threshold sampling |
| Platform memory | `PlatTrack` | Controller collision callback |

---

## Controls

| Action | Input |
|---|---|
| Move | `WASD` |
| Look | Mouse |
| Jump | `Space` |
| Sprint | `Left Shift` |
| Fire | `Left Mouse Button` |

---

## Stack

- **Engine:** Unity 2022.3 LTS
- **Rendering:** Universal Render Pipeline (URP)
- **Input:** Unity Input System (new) + legacy bridge
- **UI:** TextMesh Pro
- **Language:** C#
- **Camera:** First-person rig via PlayerCameraRoot hierarchy
