`SMapSettings` stores session parameters such as match length, team lives, respawn time, briefing text, and textures for the map thumbnail, briefing screen, and loading screens. These settings are generated automatically by the editor when the map is saved.

To access the map settings, right-click an empty space in the map and select `Map Settings` from the context menu.

This is easiest in Wireframe mode, since empty space is easier to select. In other rendering modes you may need to fly outside the map and right-click in empty space.

> [!NOTE]
> If you just opened a brand new map, selecting `Map Settings` will not work until you have saved the map to a file, then exited and reopened it.

<img width="800" height="520" alt="SMapSettings Properties" src="https://github.com/user-attachments/assets/87795cd4-0c23-4131-b833-e5f92c544245"/>

`MapName` - The name the engine displays for your level. Use all caps to match the Ubisoft standard.

`ExpliMapInBriefSentry` - The narrative briefing text that introduces the mission for the Mercenary team. This text is shared across all three game modes.

`ExpliMapInBriefSpy` - The narrative briefing text that introduces the mission for the Spy team. This text is shared across all three game modes.

`IsAmateur` - Unused property. Can safely be ignored.

`LegendMap` - The short mission description displayed on the map selection screen. It usually includes the date, time, location, and a brief narrative description of the map.

`LegendMapInBrief` - Lists the major zones of the map shown on the briefing minimap. Each numbered entry corresponds to a numbered marker on the minimap texture.

> [!TIP]
> Use the vertical bar (pipe) `|` character to create a new line in formatted text. This is required for `LegendMap` and `LegendMapInBrief` if you want the formatting to match Ubisoft's standard maps.

## Modes
`Modes` is an array containing the three supported game modes for the map: Story, Disk Hunt, and Deathmatch.

Each entry in the array represents one mode configuration. The order does not matter - Story can be placed in `[0]`, `[1]`, or `[2]`. However, the index you choose must match the corresponding entry in `ModeStrings`.

For example, if Story is placed in `Modes[1]`, then the Story text entries in `ModeStrings` must also be placed in `[1]`.

Add one entry for each game mode:
- `GM_Multi` - Story
- `GM_DiskHunt` - Disk Hunt
- `GM_DeathMatch` - Deathmatch

<img width="800" height="376" alt="SMapSettings Modes" src="https://github.com/user-attachments/assets/7a10c35d-48c0-429d-bbca-02bccb60c1eb"/>

`GameModeId` - Selects the game mode (`GM_Multi`, `GM_DiskHunt`, or `GM_DeathMatch`).

`Handicap` - Disk Hunt only. Number of active disks that spawn during the match.

`NumDisksMax` - Disk Hunt only. Maximum number of disks that can be selected as active. This is typically set to the total number of `SDisk` actors placed in the map.

`RespawnTime` - Respawn time in seconds. Supported values: 5-15 seconds.

`ScoreLimit` - Disk Hunt only. Number of disks required to win the match.

`SentriesLives` - Number of lives for the Mercenary team. Supported values: 0 (infinite) - 10.

`SpiesLives` - Number of lives for the Spy team. Supported values: 0 (infinite) - 10.

`TimeLimit` - Match length in minutes. Supported values: 0 (infinite) - 20 minutes.

## ModesStrings
`ModesStrings` is an array containing the text strings for the three supported game modes: Story, Disk Hunt, and Deathmatch. Each entry corresponds to the same index in the `Modes` array.

`ExplicationModeSentry` - Describes the main objective for the Mercenary team based on the game mode.

`ExplicationModeSpy` - Describes the main objective for the Spy team based on the game mode.

`ExpliModeInBriefSentry` - A detailed narrative describing the map for the Mercenary team. Typically includes the layout of the map (referencing minimap zones) and key features, written as if it were a briefing from the mission handler.

`ExpliModeInBriefSpy` - A detailed narrative describing the map for the Spy team. Typically includes the layout of the map (referencing minimap zones) and key features, written as if it were a briefing from the mission handler.

`LegendModeInBriefSentry` - This text is not displayed in-game on the PC version. It simply describes the game mode and is identical for both teams on all maps. You can leave it empty or copy the Ubisoft standard text.

`LegendModeInBriefSpy` - This text is not displayed in-game on the PC version. It simply describes the game mode and is identical for both teams on all maps. You can leave it empty or copy the Ubisoft standard text.

| Game Mode  | LegendModeInBriefSpy / LegendModeInBriefSentry |
| ---------- | ---------------------------------------------- |
| Story      | The spies must accomplish a certain number of mission objectives. The objectives can be of three kinds. The Mercenaries must prevent them or eliminate the spies. |
| Disk Hunt  | The spies must go through the level and collect a certain number of disks. The Mercenaries must prevent them or eliminate the spies. |
| Deathmatch | Both spies and mercenaries must eliminate the opposing team. |

<img width="800" height="344" alt="image" src="https://github.com/user-attachments/assets/68940375-9cb1-4caa-9314-8b4a3dd936b4"/>

## Textures
Four textures are stored inside your `SMapSettings`. These textures are used for the map thumbnail, briefing screen, and loading screens.

> [!NOTE]
> Textures should be prepared in **DirectDraw Surface (`.dds`) format** using **DXT compression** before importing them into the editor.
>
> You can also use **uncompressed RGBA8 textures** in **Targa (`.tga`) format**, but this is generally not recommended due to the significantly larger file size compared to DXT-compressed `.dds` textures.


<img width="362" height="282" alt="Import Texture" src="https://github.com/user-attachments/assets/d52cae3e-4370-4f99-be1a-e3a740d0f439"/>

When importing your texture:
- **Package** should be `<MapName>-i`. For example, if working on the `AquaD.sdc` map file, enter `AquaD-i`.
- **Group** should be left blank.
- **Name** should be one of the following depending on what you are importing: `Menu`, `Briefing`, `LoadingATT0`, or `LoadingDEF0`.

| Usage | Filename | Resolution | Compression |
|--------|--------|-----------|-------------|
| Map thumbnail | `Menu` | 256x256 | DXT5 |
| Briefing screen | `Briefing` | 256x256 | DXT5 |
| Spy loading screen | `LoadingATT0` | 512x512 | DXT1 |
| Mercenary loading screen | `LoadingDEF0` | 512x512 | DXT1 |

The `Menu` and `Briefing` textures are typically imported as **alpha** textures (`bAlphaTexture=True`) using **DXT5 compression**.

If you forget to enable **Alpha** when importing the `Menu` or `Briefing` textures, you can open the texture properties and manually set `bAlphaTexture=True`.

<img width="682" height="628" alt="Menu Texture Properties" src="https://github.com/user-attachments/assets/ef77b923-583d-4586-ac80-72137082f70a"/>


> [!TIP]
> The `Menu` texture uses a specific fade mask around the edges. To match the Ubisoft standard, apply the alpha mask shown below to your thumbnail before importing it into the editor.
>
> <img width="256" height="256" alt="SCCT Menu AlphaMask" src="https://github.com/user-attachments/assets/12317ec6-7ead-49ca-bc80-e2f48486816a"/>




After completing all your Map Settings, save the texture package containing your textures, then save and exit the map in the editor. This will generate your `SMapSettings` file, which is saved at:
```
Packages\Textures\<MapName>-i.utc
```

> [!TIP]
> When saving your `SMapSettings` textures, the editor may also create a file with the same name but with the extension `-i.utx`. This file is not used by the game and can be safely ignored. As good practice, delete the `-i.utx` file and keep only the `-i.utc` version.