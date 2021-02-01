# Movement Scripts (Camera2/MovementScripts/*.json)

The "known" format for movement scripts was changed from Camera Plus, it is no longer a list of movements, but of keyframes. If you try to load a Camera Plus movement script with Camera2 it will be converted to the new format automatically.

# Format

## syncToSong
When true, the movement script pauses when you pause the song and vice versa.

# Frames

## position / rotation
Should be obvious

## duration
Time in seconds over which the frame's values will be transitioned to coming from the previous state.

## holdTime
Time in seconds to wait before processing the next frame

## FOV (Optional value, Defaults to no change)
Can be used to change the cameras FOV

## transition (Optional value, Defaults to Linear)
Can be `Linear` or `Eased`