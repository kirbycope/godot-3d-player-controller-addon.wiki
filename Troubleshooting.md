| Symptom | Check first |
| --- | --- |
| Player scene won't load or Controls is missing | Confirm both add-ons are directly under `res://addons/`. Extract the release ZIP into the project root. |
| The editor reports parse errors | Check the actual engine version. Use Godot 4.8 stable or newer and let the project import. Investigate the first error before chasing missing-resource messages. |
| The Player falls through the floor | Check the floor collision shape, collision layers, and starting position. |
| Swimming doesn't start | Check the area's player mask, its box child named `CollisionShape3D`, and both body signals. Pass the area to the Player on entry and exit. |
| Click-to-move or NPCs don't follow the floor | Bake a navigation mesh that covers both the starting point and the destination. |
| Pad prompts or buttons differ from the guide | Check the scheme, contextual HUD, and any actions your project defined. For split screen, check each Player's `input_device`. |
| Steam won't connect | Verify GodotSteam, a signed-in desktop Steam session, `SteamPeer`, and the `PlayerSpawner` template. Don't use the web demo to test Steam. |
| Windows reports long paths | Extract under a short root, such as `C:/src/game`. Keep the ZIP's existing `addons/` layout. |

If the issue persists, try the same action in the demo. Include the add-on release or commit, exact Godot version, OS, renderer, input device, and the shortest reproduction steps you can find. For multiplayer, say whether the host, client, or both see it.

[Open an issue](https://github.com/kirbycope/godot-3d-player-controller-addon/issues)