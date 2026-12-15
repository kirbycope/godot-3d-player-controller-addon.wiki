## Find the right place to change

| Area | Start here within the add-on |
| --- | --- |
| Core player and states | `scripts/player.gd`, `scripts/state.gd`, and the state scripts |
| Player and animation tree | `scenes/player.tscn` and `resources/animation/player_animation_tree.tres` |
| Camera and input HUD | `scripts/camera.gd`, `scenes/ui/player_controls.tscn`, and `resources/control_schemes/` |
| Equipment, inventory, and abilities | `scenes/equipment/`, `inventory/`, and `resources/abilities/` |
| Examples | `scenes/demo/` |

Override properties on your game's instance first. Cover entry and exit paths when adding a state or ability. Follow the [Mixamo workflow](https://github.com/kirbycope/godot-3d-player-controller-addon/blob/main/addons/3d_player_controller/README.md#adding-new-mixamo-animations) so a reimport doesn't replace your tuned clip.

## Run GUT

Use Godot 4.8 stable and GUT 9.7.1 from this repository's demo project, not from a game that consumes it. Follow the [GUT setup](https://github.com/kirbycope/godot-3d-player-controller-addon#testing), then run:

```sh
godot --headless --audio-driver Dummy --path . -s addons/gut/gut_cmdln.gd -gconfig=res://.gutconfig.json -gexit
```

Use `-gselect=test_player_fsm.gd` to narrow the run to a file or `-gunit_test_name=<function>` to target one test. For physics regressions, build the smallest scene that reproduces the issue and assert both state and behavior. For packaging changes, check a fresh install and the Web export as well as GUT.

[CI](https://github.com/kirbycope/godot-3d-player-controller-addon/actions) · [License](https://github.com/kirbycope/godot-3d-player-controller-addon/blob/main/LICENSE) · [Asset credits](https://github.com/kirbycope/godot-3d-player-controller-addon/blob/main/addons/3d_player_controller/CREDITS.md)