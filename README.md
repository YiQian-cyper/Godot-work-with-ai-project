# Code Kid Adventure in God's world

A 2D top-down pixel adventure game built with Godot 4.7.

## Features

- Choose a difficulty on the title screen: Easy / Medium / Hard.
- Two worlds connected by portals; player health carries over between maps.
- A slime enemy that chases and attacks the player.
- Player health system with half-heart damage display.
- Start screen with wandering background characters.
- Game over screen with Restart and Back buttons.

## Controls

- Move: WASD or arrow keys
- Attack: Space or J

## Running the project

1. Install Godot 4.7 (or newer).
2. Open the project in Godot by selecting `project.godot`.
3. Press `F5` to run.

## Project structure

- `scences/` — scenes (note: the folder is intentionally spelled `scences`).
- `scripts/` — GDScript files.
- `sprites/` — art assets, grouped by purpose.

## Exporting

Web and Windows presets are defined in `export_presets.cfg`. Web exports are
written to `build/web/`.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
