The Sound Browser is where every sound used by a map is stored, organized, and configured. Each sound lives inside a package (for example `Amb_Aqua`) and can be sorted into groups such as `Ambiances`. From here you can preview sounds, edit their properties, and create special resources that control how sounds are chosen and played.

<img width="684" height="556" alt="Sound Browser" src="https://github.com/user-attachments/assets/c05ad1e2-a236-4b5c-9529-506c86b38efc" />

## Sound Properties

Right-clicking a sound and selecting `Properties` opens its properties. From here, there are **Flags** and override options.

<img width="373" height="274" alt="Sound Properties" src="https://github.com/user-attachments/assets/de5b71a0-4d3b-4181-bd86-9d398dff537a"/>

### Flags

| Flag              | Description                                                                                                                                                                                                                                                               |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `2D`              | Makes the sound play in 2D. Instead of existing at a point in the world, it always sounds like it is playing directly in your ears, no matter where you are in the level.                                                                                                 |
| `Loop`            | The sound will loop automatically.                                                                                                                                                                                                                                        |
| `Stream`          | Marks the sound as a stream. When set, the sound is stored as a stub in the Unreal package (a reference rather than the actual sound data) and its audio is encoded as Ogg Vorbis inside the `.uas` package instead. See the note below for how this works when building. |
| `Xbox HD Stream`  | Ignore this on the PC version. The Xbox version used to store certain streams in `.hds` files, which are not used on PC.                                                                                                                                                  |
| `4.0/5.1 Surround`| Ignore this for now. It is not expected to be used on the PC version.                                                                                                                                                                                                     |
| `Override radius` | Hardcodes a radius for this sound. If you assign this sound as the `Sound` on an actor, it will always force the `SoundRadius` to this value, even if the actor in the map has a different radius applied initially.                                                      |
| `Override volume` | Fine-tunes the sound's volume in dB. `0` is neutral (no change), and lower values make it quieter, down to `-96` for silence.                                                                                                                                             |

> [!TIP]
> When you import a WAV file, set its flag to `Stream`, and hit save, the `.uax` package will no longer store the audio. Instead, when you **Build UAS**, the `.uax` will point to the sound as a stream and the actual audio data will be placed inside the `.uas` package. You will often want to use this for larger ambient sounds tied to a major zone in your level, such as a long ambient loop for an outdoor courtyard, or for a music track.

## Resources
As well as plain sounds, you can create new resources that decide *how* sounds are picked and played. Create a resource by pressing navigating to `File`, then `New`. This will open the **New Resource** dialog, where you give it a `Name` and choose a type: `Random`, `Sequence`, or `Switch`.

<img width="365" height="134" alt="New Resource" src="https://github.com/user-attachments/assets/36eebcf4-832d-41e4-b436-53e19a0c4272"/>

### Random
A `Random` resource holds a pool of sounds, each with a `Weight`. When the resource plays, it picks one of the sounds at random based on those weights, so heavier sounds play more often. You can also leave some weight unassigned, which is shown as the **Probability of silence** at the bottom of the window, or select **Set Equal Probabilities** to spread the weight evenly across every sound.

<img width="425" height="289" alt="Random Properties" src="https://github.com/user-attachments/assets/1c94172e-b3d4-474a-a221-9748d21e7df3"/>

In this example, the random resource uses `aqua_ecranCracA` at `40`, `aqua_ecranCracB` at `40`, and `aqua_ecranCracC` at `20`, so the first two sounds play twice as often as the third when triggered.

### Sequence
A `Sequence` resource plays a list of sounds in order. You reference sounds from the package and, for each one, decide how it repeats using the `Repeat` and `Timed Loop` columns. You can tell a sound to play a set number of times in a row, or to keep repeating for a number of seconds. Use **Up** and **Down** to reorder the list.

<img width="425" height="264" alt="Sequence Properties" src="https://github.com/user-attachments/assets/93c68e8e-49cd-4ca9-88ab-d0269093003e"/>
 
In this example, the sequence resource plays `aqua_Punch` repeating for `2s`, then `aqua_fumeAigu` repeating for `10s`, one after the other.

### Switch

A `Switch` resource swaps between sounds based on a surface type. You will not need this for building maps. It was used by the developers to change footstep and bullet-impact sounds depending on the surface being walked on or shot, so you can safely ignore it.

<img width="425" height="264" alt="Switch Properties" src="https://github.com/user-attachments/assets/439f89ea-5a11-4437-8c22-c50a40a09056"/>


## UAS Packages
Ubisoft introduced a custom sound package called `.uas` that is used alongside the normal Unreal `.uax` sound packages. The standard `.uax` packages still store most regular sounds, including short ambient sounds that you would typically play using the `AmbientSound` actor. However, longer ambient tracks and music used by a level are stored in `.uas` packages instead. These packages contain audio encoded using Ogg Vorbis.

The version of UnrealEd that ships with the game does not include any tools for creating or modifying `.uas` packages. The Reloaded Editor removes this limitation: you can now build your own `.uas` packages directly, so you are no longer forced to reuse a stock package for your map.

When a map loads, the engine automatically searches for a `.uas` package that matches the map's filename inside the `Sounds` directory. For example, if the map file is `AquaD.sdc`, the engine will attempt to load `Sounds\AquaD.uas`. Because the engine only searches for this single package associated with the map name, only one `.uas` package can be used per map.

### Building a UAS Package
First, import your audio through `File` > `Import` and pick your WAV file.

<img width="518" height="256" alt="Build UAS" src="https://github.com/user-attachments/assets/64fa2bbf-17ec-4730-9816-28c0573da6b7"/>

Once it is imported, open its properties and set its flag to `Stream`, then save. This stores the sound as a stub in the `.uax` (a reference rather than the actual audio data) instead of storing the audio there directly.

<img width="373" height="274" alt="Stream" src="https://github.com/user-attachments/assets/75c15004-9699-4fb2-a371-4280a8b79ce0" />

Lastly, open the `File` menu in the Sound Browser and select `Build UAS`. 

You will be asked which packages to include: tick your map's dedicated ambient package (`Amb_<mapname>`, such as `Amb_Aqua`) along with `Interface`. The editor then encodes the streamed sounds as Ogg Vorbis into the `.uas` package named after your map, while the `.uax` keeps the references that point to them.

<img width="392" height="336" alt="Build UAS Dialog" src="https://github.com/user-attachments/assets/fd1e3d40-08eb-484d-9b3b-9a297f9bbdd3"/>

> [!TIP]
> Always include `Interface` and always build a `.uas`, even if your map has no streamed audio of its own. `Interface` holds the objective sounds and the win/lose music, which every map needs.

After selecting the packages, you will have the option to adjust the quality of the Ogg Vorbis compression, which defaults to `5.0`. This is a safe choice, as it matches what Ubisoft used for their maps, and going lower than that is not recommended. You can raise the quality if you want, at the cost of file size. After pressing OK, your UAS is built.

<img width="302" height="144" alt="OGG Vorbis Quality" src="https://github.com/user-attachments/assets/c04f3eec-9301-4fe2-8aec-8e854cae61aa"/>