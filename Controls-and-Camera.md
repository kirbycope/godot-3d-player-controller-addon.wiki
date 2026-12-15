## Keyboard and mouse

| Action | Default |
| --- | --- |
| Move / look | W/A/S/D / mouse |
| Jump | Space |
| Sprint / fast swim | Shift |
| Crouch / slide / dive | Ctrl |
| Attack / aim | Left click / right click |
| Interact or pick up | E |
| Cast / ability wheel | Tap / hold Q |
| Switch perspective | F5 |
| Debug HUD | F3 |
| Pause | Esc |

Pad mappings depend on `Player.control_scheme`. The shipped player uses the Tears of the Kingdom-style scheme. Follow the contextual HUD for the current layout.

## Customize input and camera

- Assign a `ControlScheme` resource to `Player.control_scheme`. Examples are under `resources/control_schemes/`. Missing InputMap actions are registered at runtime; check your project's existing bindings before adding duplicates.
- `PlayerControls` extends the bundled Controls HUD and adapts prompts to device and locomotion state. Cast progress, ammo, and boss health are separate readouts.
- Use the camera inside `player.tscn`. Try both perspectives before tuning the spring arm. The active control scheme determines lock-on versus free shoulder aiming.
- For a spyglass, enable it on the Player and use the scheme's Scope binding.

[Local controller assignment](https://github.com/kirbycope/godot-3d-player-controller-addon/wiki/Multiplayer-and-Split-Screen) · [Full controls reference](https://github.com/kirbycope/godot-3d-player-controller-addon/blob/main/addons/3d_player_controller/README.md)