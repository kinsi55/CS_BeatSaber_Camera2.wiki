With Camera Plus you could have multiple profiles and a different set of cameras per profile, with Camera2 you instead have your pool of all cameras and can enable or disable them per scene.

Currently, there are these scenes:

- Menu
- Playing
- Replay
- MultiplayerMenu
- MultiplayerPlaying
- FPFC
- Custom1 / Custom2 / Custom3

Scenes have a hierarchy to them, for example, if you do not specify a specific set of cameras for `Replay`s it will try to use the `Playing` scene instead, if that is empty too it will use `Menu`, and only if that happens to be empty as well will it resort to showing *all* cameras.

These hierarchies are:

- FPFC(If active) > MultiplayerMenu > Menu
- FPFC(If active) > MultiplayerPlaying > Playing > Menu
- FPFC(If active) > Replay > Playing > Menu

Custom scenes can be used to toggle to "special" views, as an example you could have a "Lightshow" cam you use for breaks as a streamer. If you are on a custom scene and want to switch to the scene that should be active right now you can do that by pressing "F1".