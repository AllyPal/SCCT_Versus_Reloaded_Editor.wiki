# Spawn Points

Spawn points define where players start when a level begins. These are configured using the `PlayerStart` and `STriggerPlayerStart` actors.

## PlayerStart

Since Versus maps support multiple players, you must place several `PlayerStart` actors throughout the level.

> [!TIP]
> To avoid spawn issues, create at least 3 spawn points for both the Spy and Mercenary teams. This ensures the game can correctly assign spawn points in 2v2 and 3v1 match configurations.

To define which team a `PlayerStart` belongs to, set the `TeamNumber` field:

| TeamNumber | Team      |
|------------|-----------|
| 0          | Spy       |
| 1          | Mercenary |

<img width="600" height="480" alt="PlayerStart Properties" src="https://github.com/user-attachments/assets/5c44f727-e870-44c7-922b-f1a46091e2d3"/>

## STriggerPlayerStart

`STriggerPlayerStart` works similarly to `PlayerStart`, but can be enabled or disabled dynamically through events. This is useful for linear sector maps where gameplay progresses through multiple areas (e.g., Orphanage, Station, or Missile Strike). Some maps may also use `STriggerPlayerStart` to define separate spawn points for the Deathmatch game mode.

To control an `STriggerPlayerStart`, assign it a `Tag`. When an event calls this tag, the spawn point will toggle between enabled and disabled.

<img width="600" height="512" alt="STriggerPlayerStart Properties" src="https://github.com/user-attachments/assets/0e2eb16f-d4be-47d0-b53a-eb8cd6bcceae" />
