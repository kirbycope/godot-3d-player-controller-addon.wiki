## Equipment and pickups

The shipped player has an Inventory and radial menu. Start with a supplied equipment scene and test pickup, equip, stow, and drop. A visible mesh by itself is not an `Equipment` pickup: keep the attachment name and offsets with the equipment scene.

For a melee item, start from a shipped weapon. Test hit detection separately from the blade's physics collision. For a firearm or bow, start from its shipped scene and matching ammo or projectile. Verify combat offline before wiring the networked projectile spawner.

## Health, stamina, and abilities

Health and mana come from `Health`. Stamina is a separate movement pool used for activities such as sprinting, climbing, and swimming. Try the example Stealth and Heal resources under `resources/abilities/` before adding custom abilities to `Abilities.abilities` or a spell tree.

## Quests and persistence

Use a `Quest` resource with a stable ID, objectives, and rewards. `QuestLog` tracks progress. The demo Guide is a working example: accept the errand, swim, then return.

A checkpoint sets where the Player respawns; it does not by itself write a save. Wire your level to `SaveGame` if you want persistence. The demo writes to `user://savegame.json`.

[Inventory and spell resources](https://github.com/kirbycope/godot-3d-player-controller-addon/tree/main/addons/3d_player_controller/inventory) · [Full gameplay reference](https://github.com/kirbycope/godot-3d-player-controller-addon/blob/main/addons/3d_player_controller/README.md)