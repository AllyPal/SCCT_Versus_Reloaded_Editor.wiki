When releasing a new map, make sure you provide all necessary files and avoid modifying original packages to prevent compatibility issues. This section covers recommended naming conventions and which files to include in your map release.

## Map Filename
The map filename follows a specific convention. Original game maps typically use 3 letters followed by 2 numbers, while Enhanced SCCT Versus maps usually use letters only. The recommended format is the first 4 letters of the map name plus a suffix letter, using `D` for the default version (e.g., `AquaD` for Aquarius).

## Package Naming
All packages must have unique base names.

Unreal Engine does not internally use file extensions. The extension only helps users identify the file type. Internally, packages with the same base name are treated as the same package.

For example, these will conflict:
- `Packages\Textures\Aquarius.utx`
- `Packages\StaticMeshes\Aquarius.usx`

Even though the extensions differ, the engine sees both as `Aquarius`, which will cause problems.

### Recommended Package Naming
| Package Type   | Naming Pattern        | Example            |
|----------------|----------------------|--------------------|
| Textures       | `<MapName>_TXT.utx`  | `Aquarium_TXT.utx` |
| Static Meshes  | `<MapName>_STM.usx`  | `Aquarium_STM.usx` |
| Sounds         | `Amb_<MapName>.uax`  | `Amb_Aqua.uax`     |

> [!NOTE]
> Do not modify or rename original game packages or maps, as this can create compatibility issues or version mismatches for other players.

## Release Files
When releasing a map, create an archive containing:
- `Packages\Maps\<MapName>.sdc`
- `Packages\MapsEd\<MapName>.sdc` *(not required to play the map, but required to edit it later in UnrealEd)*
- `Packages\Textures\<MapName>-i.utc`
- `Packages\Sounds\<MapName>.uas` *(see [UAS Packages](Sounds#uas-packages) for details)*
- Any new packages created for the map, such as:
  - `Packages\Textures\<MapName>_TXT.utx`
  - `Packages\StaticMeshes\<MapName>_STM.usx`
  - `Packages\Sounds\Amb_<MapName>.uax`

> [!TIP]
> If `<MapName>-i.utx` is generated, it is not used by the game and can be safely deleted. Only the `.utc` version is required.

> [!WARNING]
> If you lose your `MapsEd` map file, you will no longer be able to make changes to the map in UnrealEd. The file generated in `Packages\Maps` cannot be converted back into a `MapsEd` file.  
>  
> As a best practice, keep your `MapsEd` file backed up or include it in your release archive. Losing the `Maps` file is not a problem, since a `MapsEd` file can easily generate a new one in the editor.
