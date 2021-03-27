# Movement Scripts (Camera2/MovementScripts/*.json)

The "known" format for movement scripts was changed from Camera Plus, it is no longer a list of movements, but of keyframes. If you try to load a Camera Plus movement script with Camera2 it will be converted to the new format automatically.

# Example Movement Script Setup / Configuration

![MovementScriptExample](../raw/master/Screenshots/movementScriptExample.jpg)

# Format

## syncToSong
When true, the movement script pauses when you pause the song and vice versa.

## loop
When true (default), the movement script will only play once and stay on the last keyframe (Useful for creating something like a "Intro" animation when starting a song)

# Frames

## position / rotation
Should be obvious

## duration
Time in seconds over which the frame's values will be transitioned to coming from the previous state.

## holdTime
Time in seconds to wait before processing the next frame

## FOV (Optional value, defaults to no change)
Can be used to change the cameras FOV

## transition (Optional value, defaults to Linear)
Can be `Linear` or `Eased`