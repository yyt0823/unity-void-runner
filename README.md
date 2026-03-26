# COMP 521 – Assignment 1: Unity First-Person Game

A first-person 3D game built in Unity (URP) for McGill COMP 521.

## Gameplay

### Stage 1 – Collect
Explore the terrain and collect all 10 pickup items scattered across the map.

![Stage 1 – Collecting items](stage1.gif)

### Stage 2 – Shoot
Once all items are collected, use left-click to fire projectiles into the valley. Each projectile that hits the cavity spawns a platform, letting you cross the gap.

![Stage 2 – Shooting platforms](stage2.gif)

## Controls

| Action | Input |
|--------|-------|
| Move | WASD |
| Look | Mouse |
| Jump | Space |
| Sprint | Left Shift |
| Shoot | Left Mouse Button |

## Features

- First-person controller with Cinemachine-style camera
- Pickup collection system with UI counter
- Projectile shooting with one-bullet-at-a-time constraint
- Cavity volume that spawns walkable platforms on projectile impact
- Expanding cavity that grows behind the player (fall = game over)
- Terrain with trees and environment

## Tech Stack

- Unity 2022.3 LTS
- Universal Render Pipeline (URP)
- Unity Input System
- TextMesh Pro
