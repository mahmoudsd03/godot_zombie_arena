# Zombie Arena

Zombie Arena is an unfinished first-person 3D game prototype built with Godot 4.4
and GDScript for a computer graphics course. You move through a small arena with
obstacles while zombies navigate toward you.

## Features

- First-person movement, mouse look, and jumping
- Projectile shooting and reloading
- Zombies that use Godot's 3D navigation and deal damage on contact
- A HUD for health and ammunition, with a level restart when health reaches zero

## Run locally

1. Clone or download this repository.
2. In the Godot 4.4 Project Manager, select **Import** and open `project.godot`.
3. Wait for Godot to finish importing the project, then press **F5**.

## Controls

| Action | Input |
| --- | --- |
| Move | WASD or arrow keys |
| Look around | Mouse |
| Jump | Space |
| Shoot | Left mouse button |
| Reload | R |

## Project status

This is a single-arena coursework prototype. The repository version uses simple
Godot geometry for the zombie and weapon models, a plain arena floor, and a
crosshair drawn with Godot UI nodes.
