With Camera Plus you could have multiple profiles and a different set of cameras per profile, with Camera2 you instead have your pool of all cameras and can enable or disable them per scene.

Currently, there are these scenes:

- Menu
- MultiplayerMenu
- Playing
- Playing360
- PlayingModmap
- PlayingMulti
- Replay
- FPFC
- Custom1 / Custom2 / Custom3

Scenes have a hierarchy / priority order to them. These hierarchies are:

* Group 1
1. FPFC, If active

* Group 2 (If playing a song)
1. Replay / PlayingMulti
2. PlayingModmap / Playing360
3. Playing

* Group 3
1. MultiplayerMenu
2. Menu

The more "Specific" a scene is, the higher its priority is when deciding which scene should be used.

**Examples**:

- You dont have any cameras assigned to any scene => All cameras are active at all times

- You only have one camera which is assigned to the Menu scene, have FPFC active and are in the Multiplayer Menu => `FPFC`(empty) > `MultiplayerMenu`(empty) > `Menu` ends up used as it has a camera

- You are watching the replay of a Modmap and have cameras assigned to the `Replay` scene, as `Replay` has a higher priority than `PlayingModmap`, the `Replay` scene will be used

# Custom Scenes

Custom scenes can be used to toggle to "special" views, as an example you could have a "Lightshow" cam you use for breaks as a streamer. If you are on a custom scene and want to switch to the scene that should be active right now you can do that by pressing "F1".