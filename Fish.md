SCCT Versus introduced several fish actors known as `SFish`, `SFish_Big`, and `SFish_Follow`. They were primarily used for the Aquarius map, where they appear in the various aquarium tanks.

Fish actors do not use engine physics or AI. Instead, they use simple scripted movement to swim around their assigned area.

## SFish
`SFish` is the standard fish actor. It swims around the area defined by its movement box, randomly changing direction and speed over time.

The movement box is centered on the actor's placed location. Fish with `bPilote=False` start at a random position inside this area.

Rotation values use Unreal rotation units, where `65536` equals `360°`.

<img width="338" height="686" alt="SFish Properties" src="https://github.com/user-attachments/assets/13963474-66ec-422a-8c0b-af644a2252ef"/>


| Property            | Description                                                                                              |
|---------------------|----------------------------------------------------------------------------------------------------------|
| `AnimsFish`         | Animation names: `[0]` plays while swimming forward, `[1]` plays while turning.                          |
| `bPilote`           | Marks this fish as a leader for `SFish_Follow` actors. Pilot fish start at their placed editor position. |
| `fAngleVmin`        | Minimum random pitch angle while swimming.                                                               |
| `fAngleVmax`        | Maximum random pitch angle while swimming.                                                               |
| `fEloignementMaxX`  | Half-size of the movement box along the X axis, in Unreal units.                                         |
| `fEloignementMaxY`  | Half-size of the movement box along the Y axis, in Unreal units.                                         |
| `fEloignementMaxZ`  | Half-size of the movement box along the Z axis, in Unreal units.                                         |
| `fRotHmin`          | Minimum horizontal turn rate, in rotation units per second.                                              |
| `fRotHmax`          | Maximum horizontal turn rate, in rotation units per second.                                              |
| `fSpeedMin`         | Minimum swim speed, in Unreal units per second.                                                          |
| `fSpeedMax`         | Maximum swim speed, in Unreal units per second.                                                          |
| `fTempsAvanceMin`   | Minimum duration of the forward swimming phase, in seconds.                                              |
| `fTempsAvanceMax`   | Maximum duration of the forward swimming phase, in seconds.                                              |
| `fTempsTourneMin`   | Minimum duration of the turning phase, in seconds.                                                       |
| `fTempsTourneMax`   | Maximum duration of the turning phase, in seconds.                                                       |
| `me`                | Unused. Referenced nowhere in the code.                                                                  |


## SFish_Big
`SFish_Big` is a larger fish variant designed for slower swimming creatures. It was used for animals such as manta rays, dolphins, and sharks in the Aquarius map.

It uses the same properties as `SFish`, but uses smoother movement designed for larger creatures. It does not introduce any additional properties.

## SFish_Follow
`SFish_Follow` is a follower fish used to create formations. It follows a leader `SFish` actor with `bPilote=True`.

The formation is created by placing the follower fish around the pilot fish in the editor. At runtime, each follower maintains its relative position to the leader.

> [!IMPORTANT]
> A `SFish_Follow` without a valid `Pilot`, or whose pilot does not have `bPilote=True`, will not move.

<img width="452" height="494" alt="SFish_Follow Properties" src="https://github.com/user-attachments/assets/b38d16ac-5419-4958-9c47-311abd18d371"/>

| Property          | Description                                                                                                                                                   |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `AnimsFish`       | Animation names: `[0]` plays while moving toward the formation position, `[1]` plays while idle.                                                              |
| `fRefreshTimeMin` | Minimum time between formation updates, in seconds.                                                                                                           |
| `fRefreshTimeMax` | Maximum time between formation updates, in seconds. Lower values make the followers update their position more frequently and follow the leader more closely. |
| `Pilot`           | Leader fish that this actor follows. Must be a `SFish` or `SFish_Big` with `bPilote=True`.                                                                    |