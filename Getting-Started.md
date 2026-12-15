## Install

Use **Godot 4.8 stable or newer**.

- **Release ZIP:** Download it from [Releases](https://github.com/kirbycope/godot-3d-player-controller-addon/releases/latest). Extract it next to your `project.godot`. The ZIP already contains `addons/`.
- **Asset Library:** Install [3D Player Controller](https://godotengine.org/asset-library/asset/5512). Keep both add-on directories and leave your own `project.godot` in place.
- **Manual:** Copy the repository's `addons/3d_player_controller/` and bundled `addons/controls/` into your project's `addons/`.

Both add-ons must be directly under `res://addons/`. You can instance the player without enabling the editor plugin. Enable **3D Player Controller** under **Project > Project Settings > Plugins** if you want the editor tools, including the Spell Tree editor.

## First scene

1. Create a `Node3D` level with a floor that has collision. Add lighting as needed.
2. Instance `res://addons/3d_player_controller/scenes/player.tscn` above the floor. It already includes a camera and HUD.
3. Run the scene and try moving, looking, jumping, and crouching. Press **F3** for the debug HUD.
4. Add and bake a `NavigationRegion3D` when you need click-to-move or NPC pathfinding.

## Explore the demo

Run `addons/3d_player_controller/scenes/demo/demo.tscn` from the repository project. Use its teleport panel to visit the pool, climbing wall, or glider tower. Talk to the Guide for a sample quest. Open `split_screen_demo.tscn` in the same directory to see local multiplayer.

[Next: Controls and Camera](https://github.com/kirbycope/godot-3d-player-controller-addon/wiki/Controls-and-Camera)