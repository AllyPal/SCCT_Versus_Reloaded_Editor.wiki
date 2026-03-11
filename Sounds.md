SCCT Versus includes several sound actors that can trigger music or ambient sounds in response to events.

## MusicTrigger
To trigger a song that will play when an event is triggered, you will use the `MusicTrigger`.

<img width="480" height="472" alt="MusicTrigger Properties" src="https://github.com/user-attachments/assets/ed81db9d-e729-4fc1-8e4b-4229685398ce"/>


| Property          | Description                                                       |
|-------------------|-------------------------------------------------------------------|
| `bInstigatorOnly` | If `True`, only the instigator hears the music.                   |
| `bToggle`         | Toggles the music ON or OFF each time the trigger is activated.   |
| `FadeInTime`      | Duration in seconds for the song to fade in.                      |
| `FadeOutTime`     | Duration in seconds for the song to fade out.                     |
| `Song`            | Specifies the sound asset to play when triggered.                 |

## SAmbientSoundTrigger
`SAmbientSoundTrigger` is used for ambient sounds that are triggered on or off, instead of playing constantly like the standard `AmbientSound` actor.

<img width="480" height="568" alt="SAmbientSoundTrigger Properties" src="https://github.com/user-attachments/assets/add2d174-a311-4bfb-aee0-a7d20b768d9b"/>


| Property      | Description                                                        |
|---------------|--------------------------------------------------------------------|
| `bInitialyOn` | If `True`, the ambient sound will be active when the level begins. |
| `bToggle`     | Toggles the sound ON or OFF each time the trigger is activated.    |

The sound itself is assigned in the `Sound` category, just like a standard `AmbientSound` actor.

## UAS Packages
Ubisoft introduced a custom sound package called `.uas` that is used alongside the normal Unreal `.uax` sound packages. The standard `.uax` packages still store most regular sounds, including short ambient sounds that you would typically play using the `AmbientSound` actor. However, longer ambient tracks and music used by a level are stored in `.uas` packages instead. These packages contain audio encoded using Ogg Vorbis.

Unfortunately, the version of UnrealEd that ships with the game does not include any tools for creating or modifying `.uas` packages, which means new ones cannot be created for custom maps. Because of this limitation, you must reuse an existing package from the stock game by copying it and renaming it to match your map.

When a map loads, the engine automatically searches for a `.uas` package that matches the map's filename inside the `Sounds` directory. For example, if the map file is `AquaD.sdc`, the engine will attempt to load `Sounds\AquaD.uas`. Because the engine only searches for this single package associated with the map name, only one `.uas` package can be used per map.

> [!TIP]
> Even if your finished map does not use any audio from a `.uas` package, you should still copy `TME30.uas` and rename it to match your map. A `.uas` package is required for the sounds played when objectives are triggered and for the music that plays when winning or losing. `TME30.uas` is recommended simply because it is the smallest `.uas` package included with the game.