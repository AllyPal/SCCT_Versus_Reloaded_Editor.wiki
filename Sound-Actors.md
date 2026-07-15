SCCT Versus includes several sound actors that can trigger music or ambient sounds in response to events.

## SoundTrigger
To trigger a sound that will play when an event is triggered, you will use the `SoundTrigger`.

<img width="480" height="456" alt="SoundTrigger Properties" src="https://github.com/user-attachments/assets/a2a49bdb-7bf0-41ea-90f8-581cb141625d"/>

| Property          | Description                                                                                                                |
|-------------------|----------------------------------------------------------------------------------------------------------------------------|
| `Sound`           | Specifies the sound asset to play when triggered.                                                                          |
| `SoundPitch`      | Adjusts the pitch of the sound. `64.0` is the default (no change). Higher values increase pitch, lower values decrease it. |
| `SoundRadius`     | Maximum distance from the trigger at which the sound can be heard.                                                         |
| `SoundVolume`     | Volume of the sound from `0` (silent) to `255` (maximum).                                                                  |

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