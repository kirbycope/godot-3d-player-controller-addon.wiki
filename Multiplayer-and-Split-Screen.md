## Local split screen

Run `scenes/demo/split_screen_demo.tscn` under the add-on folder. `SplitScreen` and `PlayerView` give each player a camera and viewport in the same world. Give each pad-controlled Player its own `input_device`. Test each pad on its own before testing simultaneous input. Local split screen doesn't need Steam.

## Steam multiplayer

Use a desktop build with GodotSteam and a signed-in Steam session. The solo demo and the Player scene don't need Steam.

1. Start from the supplied `LobbyExplorer` and `LobbyManager` examples. Point the lobby explorer at your title and world scenes.
2. Add a `SteamPeer` to the networked world to handle the lobby's peer session.
3. Use an instance of `player.tscn` as the `PlayerSpawner` template. Don't leave a second standalone local Player in that world.
4. Add `ProjectileSpawner` for replicated projectiles and `SyncedBody` for physics props that need synchronized transforms.
5. Test the host and client independently: spawn, camera ownership, disconnect cleanup, attacks, carried props, and joining an existing session.

The owning peer runs its Player's movement. Other copies receive replicated state. Use the add-on's existing Player interfaces and spawners rather than making an independent copy of a shared entity on every peer. The web demo isn't a Steam test client.

[Full multiplayer reference](https://github.com/kirbycope/godot-3d-player-controller-addon/blob/main/addons/3d_player_controller/README.md)