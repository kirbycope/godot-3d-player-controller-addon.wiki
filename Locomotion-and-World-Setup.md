The Player is a `CharacterBody3D`. `NodeStateMachine` runs movement states, and `AnimationTree` provides animation and root motion. Tune the Player instance and the relevant state before editing the whole animation graph.

| Feature | World setup |
| --- | --- |
| Ground and walls | Physics collision. Groups such as `GRASS`, `DIRT`, `STONE`, and `WOOD` choose footsteps. |
| Navigation | Bake a `NavigationRegion3D` for click-to-move and NPCs. |
| Water | An `Area3D` in the `WATER` group with a box child named `CollisionShape3D`. |
| Glider and thermals | Enable the paraglider; add a monitoring area in the `Updraft` or `Thermal` group for lift. |
| Respawn | Add a `Checkpoint` and a `KillZone` where appropriate. |

## Wire a water volume

Have the area mask detect the Player. On `body_entered`, call `player.enter_water(area)`; on `body_exited`, call `player.exit_water(area)`. Pass the same area both times, including when pools overlap. The [demo arena](https://github.com/kirbycope/godot-3d-player-controller-addon/blob/main/addons/3d_player_controller/scenes/demo/demo_arena.gd) shows the wiring. In multiplayer, only the owning peer changes swim state.

## Clearance, platforms, and riding

Crouch and slide lower the capsule. The Player waits for overhead clearance before raising it. Test tunnels against all three stance heights. Moving-platform masks and leave behavior are set on the Player; loose rigid props aren't treated as lifts.

A rideable calls `player.mount(self)`; `player.dismount()` ends the ride. The [Riding state](https://github.com/kirbycope/godot-3d-player-controller-addon/blob/main/addons/3d_player_controller/scripts/riding.gd) handles the player-side transition.