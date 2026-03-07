To access the level properties, press `F6` or right-click an empty space in the map and select `Level Properties` from the context menu.

<img width="480" height="800" alt="image" src="https://github.com/user-attachments/assets/c6cb8436-afe0-4eb8-9789-f46381fd793b" />

### Audio
`Song` - Rarely used in actual maps, this plays a song immediately after the level loads, similar to how the main menu or lobby music is triggered.

### Death
`fDeathPawnHeight` - The Z-axis threshold below which a player instantly dies. For example, the Spy waves his arms and the screen fades to black, preventing long fall animations, as seen on maps like Vertigo Plaza. Keep at `0.0` if this feature is not needed for your map.

### Events
`Event` - The tag for the event you want to trigger.

`SendAtTime` - The time (in seconds) when the event is triggered. Negative values count backward from the end of the match (e.g., `-180` triggers when 3 minutes remain). This event will not trigger if the match has an infinite time limit, and values 0 or greater will never activate it.

### MapSnapshotInfo
Controls the in-game Strategic Map view (F7 by default), letting you see yourself and teammates.

#### MapFloors
An array containing each floor of the map. Add as many entries as your map requires.

`FloorMapTexture` - Assign the texture used for this floor on the minimap.

`FloorZ` - Minimum Z-axis value to be considered on this floor for the minimap.

#### SnapshotCamera
`FOV` - Field of view of the camera, usually left at `45.0`.

`Position` - The XYZ coordinates of the camera looking down at the map for the minimap. `Z` typically matches `TargetDistance` to determine coverage.

`RotationRow` - Rotation arrays for the snapshot camera, usually left at default values.

`TargetDistance` - Sets the effective coverage of the minimap, higher values increase the visible area.

### MotionTrackingTweak
`MTVOffset` and `MTVSlope` affect the appearance of Motion Tracking Vision. Most maps use the default values (`MTVOffset=52`, `MTVSlope=85`), though Ubisoft occasionally adjusted them on some maps, such as Club House. Enhanced maps use `MTVOffset=8` and `MTVSlope=8`, producing a darker Motion Tracking Vision image that makes Spies harder to see in dark areas.

> [!TIP]
> You can switch to Motion Tracking Vision in the UnrealEd viewport to preview how it will look in-game, without needing to start the level each time.
>
> <img width="596" height="22" alt="Motion Tracking Vision" src="https://github.com/user-attachments/assets/90c07106-51ff-46e8-abc6-2d54fe52564c"/>
