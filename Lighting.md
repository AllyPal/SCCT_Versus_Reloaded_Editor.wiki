SCCT Versus uses several lighting systems, including Static Lights, Dynamic Lights, and shadow-casting Echelon Lights. Each type behaves differently and has different performance costs. This page explains how they work and when to use them.

## <img width="32" height="32" alt="Static Lights" src="https://github.com/user-attachments/assets/6d91f4b2-fe6d-4488-8dce-4795d171956e"/> Static Lights 

Static Lights are the primary lighting tool used in most levels.

They provide high-quality baked lighting for the environment using lightmaps for BSP and vertex lighting for static meshes. Because this lighting is pre-calculated, it has minimal impact on performance. Static lights cannot be turned on or off during gameplay and will not update when geometry or actors move.

To add a Static Light, simply right-click in the viewport, and select `Add Light Here`.

<img width="480" height="680" alt="Light Properties" src="https://github.com/user-attachments/assets/3e9edbfc-1d41-4137-a6ab-905e9c40aada"/>

### LightColor Properties
| Property          | Description                                                                                                                      |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `LightBrightness` | Controls the overall intensity of the light.                                                                                     |
| `LightHue`        | Controls the color of the light. Hue values cycle through the color spectrum (0 = red, 80 = green, 160 = blue, 255 = red again). |
| `LightSaturation` | Controls the strength of the color. Lower values produce stronger color tinting.                                                 |

### Lighting Properties
| Property                 | Description                                                                                            |
|--------------------------|--------------------------------------------------------------------------------------------------------|
| `bActorShadows`          | Enables the projector shadow cast by the Spy and Mercenary.                                            |
| `bAffectOwnZoneOnly`     | Limits the light to only affect actors within its current zone.                                        |
| `bApplyToInGameLighting` | Allows the light to affect gameplay actors (anything other than `StaticMeshActors`, which use baked lighting by default through `bStaticLighting=True`).                                                                                                    |
| `bApplyToStaticLighting` | Allows the light to contribute to baked lighting for BSP and `StaticMeshActors`.                       |
| `bCorona`                | Enables a glowing corona using the light's assigned skin texture.                                      |
| `bCoronaUsesOrientation` | The corona is only visible when viewed from a specific direction instead of all angles.                |
| `bDynamicLight`          | Converts the light into a dynamic light that updates during gameplay.                                  |
| `bSpecialLit`            | Restricts the light to only affect surfaces or meshes marked as Special Lit.                           |
| `LightCone`              | Controls the cone angle when using `LE_Spotlight`. Larger values widen the beam.                       |
| `LightEffect`            | Assigns the spatial lighting effect used by the light. See the Light Effect section below for details. |
| `LightRadius`            | Controls how far the light reaches. Larger values increase the illuminated area.                       |

### Light Icons
The editor icon for a light shows which lighting systems it affects.

| Icon                                                                                                                 | Description                                                                                                                                                            |
|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img width="32" height="32" alt="S Light" src="https://github.com/user-attachments/assets/a08e91cc-f207-4ca9-a330-2660fb16f47f"/>  | **Static lighting:** The light contributes to baked lighting (`bApplyToStaticLighting=True`).                                                            |
| <img width="32" height="32" alt="G Light" src="https://github.com/user-attachments/assets/cc5f6ea9-a8ae-416c-9ce8-e9a99dec2309"/>  | **In-game lighting:** The light affects gameplay actors (`bApplyToInGameLighting=True`).                                                                 |
| <img width="32" height="32" alt="SG Light" src="https://github.com/user-attachments/assets/1037a894-16b3-48c5-8936-dd5752d91158"/> | **Static + in-game lighting:** The light affects both baked lighting and gameplay actors (`bApplyToStaticLighting=True`, `bApplyToInGameLighting=True`). |

#### Light Effect
These are the most commonly used `LightEffect` types. Some other options are legacy effects from earlier Unreal Engine builds and no longer function correctly, these are the only ones you should generally use, avoid the others.

| `LightEffect`  | Description                                   |
|----------------|-----------------------------------------------|
| `LE_None`      | Standard omni-directional light.              |
| `LE_Spotlight` | Directional projector-style light.            |
| `LE_Sunlight`  | Parallel directional light used for sunlight. |

> [!NOTE]
> `LE_Sunlight` works as a parallel directional light originating from a Fake Backdrop material.
> If your zone does not contain a Fake Backdrop surface, sunlight will not function.


## <img width="32" height="32" alt="Dynamic lights" src="https://github.com/user-attachments/assets/091de80a-4ab8-457c-8da1-1c5c673d140f"/> Dynamic Lights
SCCT Versus supports two types of dynamic lighting:
- Standard Dynamic Lights - basic dynamic lights that do not cast shadows.
- Echelon Lights - a custom Ubisoft lighting system that produces dynamic shadow casting.

### Standard Dynamic Lights
Standard Dynamic Lights are the default dynamic lighting system.

<img width="480" height="632" alt="Dynamic Light Properties" src="https://github.com/user-attachments/assets/95487d1d-85bf-40e6-bef3-381089b60459"/>

To make a light dynamic, set `bDynamicLight=True` in the `Lighting` category.

These lights update in real time, do not cast shadows, and can pass through walls and floors up to their `LightRadius`. Because they are calculated in real time, using many dynamic lights can also impact performance.

> [!TIP]
> To prevent a dynamic light from affecting areas outside its intended space, set `bAffectOwnZoneOnly=True` and split your level into zones. This ensures the light won't pass through walls or floors into other zones.

### Echelon Lights

Echelon Lights are the signature shadow-casting lights used in SCCT Versus. They produce dynamic shadows and are responsible for the dramatic lighting seen throughout the game.

To create an Echelon Light, set `LightEffect=LE_ESpotShadow` in the `Lighting` category. These lights are inherently dynamic, so the `bDynamicLight` flag can be ignored once this effect is applied.

Once this effect is enabled, the standard `Lighting` properties are no longer used. Instead, all configuration is handled through the `EchelonLighting` category in the light's properties.

#### EchelonLighting Properties

<img width="480" height="568" alt="EchelonLighting Properties" src="https://github.com/user-attachments/assets/4c414162-f03b-48b8-abc9-7aa5bf1236ad"/>

| Property                  | Description                                                                                                      |
|---------------------------|------------------------------------------------------------------------------------------------------------------|
| `EchelonBias`             | Adjusts Z-bias to correct shadow artifacts. This usually requires trial and error.                               |
| `EchelonLightMaterial`    | Assign an `EchelonLightingMaterial` that defines how this Echelon Light behaves and allows you to assign projected textures.                                                                                                                                      |
| `EchelonNormalInfluence`  | Controls how strongly surface normals influence lighting. A value of `1` makes orientation very important, while lower values produce more even lighting. `0.9` is a common setting.                                                                                  |
| `EchelonRange`            | Maximum distance the light affects. Larger ranges significantly increase performance cost.                       |
| `NearPlaneRatio`          | Ratio between the light source size and the projection area. `1` works well for sunlight through windows, while `0.05` is typical for small projector-style lights.                                                                                                      |
| `ShadowZBufferHeightType` | Shadow map resolution for height. Higher values improve shadow quality but increase memory and performance cost. |
| `ShadowZBufferWidthType`  | Shadow map resolution for width. Same behavior as height. |
| `SpotHeight`              | Height of the illuminated area (in centimeters). |
| `SpotWidth`               | Width of the illuminated area (in centimeters). |

> [!IMPORTANT]
> Echelon Lights will **not affect objects using textures with an alpha channel**.

> [!TIP]
>You can view all Echelon Lights in your level by opening `Search for Actors` from the top toolbar. In the dialog, check the box `See Echelon Lights Only` to filter the results.
>
> <img width="502" height="285" alt="Search for Actors" src="https://github.com/user-attachments/assets/d29843f4-163e-43b1-b15a-11aea1d91875"/>

#### Lightbeam
Lightbeams are only available for Echelon Lights and provide a visible projected effect. These properties are found under the light's `LightBeam` category.

<img width="480" height="456" alt="Lightbeam Properties" src="https://github.com/user-attachments/assets/1c44f86a-891f-4448-a678-a239a967ae0f"/>

| Property               | Description                                                                                                                  |
|------------------------|------------------------------------------------------------------------------------------------------------------------------|
| `UsesLightBeam`        | Enable lightbeam projection. Set to `True` to activate.                                                                      |
| `LightBeamMesh`        | Assigns the static mesh used to create the beam. The default is `TestMapStaticM.Accessories.LightBeam`.                      |
| `LightBeamInitialAlpha`| Sets the initial transparency of the beam. `0` is invisible and `255` is fully opaque.                                           |
| `LightBeamFalloffScale`| Determines how quickly the beam fades with distance. A value of `0.5` means the beam fades out at 50% of the `EchelonRange`. |

## Unlit
Unlit is not a light type, but a property that affects how surfaces or actors respond to lighting. When a surface or actor is set to Unlit, it will appear fully bright and will ignore all lighting calculations.

For BSP surfaces, this option is available as `Unlit` under the **Flags** tab in `Surface Properties`.

<img width="522" height="286" alt="Surface Properties" src="https://github.com/user-attachments/assets/c48011bc-75d1-4469-954d-424fc99a35e6"/>

For actors such as `StaticMeshActor`, the equivalent property is `bUnlit` in the `Display` category.

<img width="480" height="856" alt="StaticMeshActor Properties" src="https://github.com/user-attachments/assets/e760a701-ca71-41b2-b31b-317f8c16d16d"/>

## Coronas
A corona is a 2D texture placed on the light source. Unlike a regular 2D sprite, which gets smaller as you move away, a corona stays the same size on your screen. This can be used to create subtle lighting effects and add atmosphere to your map.

To give a light a corona:
- In your Light's `Lighting` category, set `bCorona=True`.
- Go to the `Display` category. Under the `Skins` field, press `Add` to create `[0]`.
- With `[0]` selected, choose a texture in the Texture Browser.
- Back in the Light Properties, make sure `[0]` is selected, then press `Use` to assign the texture to the corona.

<img width="480" height="952" alt="Corona Properties" src="https://github.com/user-attachments/assets/112d9162-83d2-496e-b7a4-a4f2851d9824"/>

| Property               | Description                                                                                                                                                                                                                                                     |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `CoronaRotation`       | Controls the rate at which the corona rotates as the camera moves closer or farther from it. Values above `1.0` make the corona rotate faster, while values below `1.0` slow the rotation for a subtler effect.                                                 |
| `CoronaRotationOffset` | Determines the initial rotation of the corona. Standard Unreal rotation units use `65536` for a full circle, so `180° = 32768` and `45° = 16384`. Adjust to get the desired orientation at a specific distance.                                                 |
| `MaxCoronaSize`        | Sets the maximum size the corona can reach as the camera moves away.                                                                                                                                                                                            |
| `MinCoronaSize`        | Sets the minimum size the corona can shrink to as the camera approaches.                                                                                                                                                                                        |
| `UseOwnFinalBlend`     | Allows the corona to use a custom FinalBlend material. Set to `True` and assign your FinalBlend material to `Skins[0]` to override the default FinalBlend.                                                                                                      |

## Lightmaps
To adjust lightmap settings for a surface, right-click the surface and select `Surface Properties`, or press `F5` while a surface is selected. Then navigate to the `Pan/Rot/Scale` tab.

In this tab, you'll find a Lightmaps section with values for PS2 and Xbox. The PS2 value can be ignored, as the PC version uses the Xbox values.

<img width="522" height="286" alt="Lightmap Properties" src="https://github.com/user-attachments/assets/6b89c89f-ae17-49c9-8bd3-baa5a3176990"/>

Adjust the Xbox value to control lightmap resolution: lower values generate higher-resolution lightmaps when you rebuild the map's lighting.

For most surfaces, the default `32.0` is sufficient. To get more detailed baked lighting, lower the value (the highest resolution is `1.0`) and preview the results by rebuilding the map's lighting.

The `Select Matching Surfs` button selects all surfaces that share the current lightmap value. For example, if the current surface has a value of `32.0`, pressing this button will select every surface with `32.0`.

## Light Operations
These are additional UnrealEd operations added by Ubisoft for working with lights in SCCT Versus.

### Select Lights
From the top menu, go to `Edit` and choose `Select Lights...` to open a dialog listing all lights in your map.

<img width="314" height="458" alt="Select Lights..." src="https://github.com/user-attachments/assets/ee34aa5c-8c8a-41f3-bf7c-f25686b1bdff"/>

You can select from a variety of flags to filter lights by type. Choosing `None` shows lights with no lighting enabled, which are considered invalid and can be removed or fixed. While lights are ticked, press `Select` to select all ticked lights.

<img width="256" height="582" alt="Select Lights" src="https://github.com/user-attachments/assets/386cc5f9-fd76-46de-9c65-66d3b7b0a9c2"/>

### Modify Selected Lights
From the top menu, go to `Tools` and choose `Modify Selected Lights` to open a dialog for modifying selected lights.

<img width="530" height="318" alt="Modify Selected Lights" src="https://github.com/user-attachments/assets/553ffe0a-1b3a-4856-af9a-189262125b40"/>

You can add or multiply the selected lights' brightness, saturation, or radius. This is useful for quickly adjusting many lights at once.

<img width="316" height="180" alt="Modify Selected Lights Dialog" src="https://github.com/user-attachments/assets/861ec4ec-f5a4-4d45-8d42-4bed86e16660"/>

### Duplicate Selected Lights as In-Game Lights
From the top menu, go to `Tools` and choose `Duplicate Selected Lights as In-Game Lights`.

<img width="316" height="180" alt="Duplicate Selected Lights as In-Game Lights Dialog" src="https://github.com/user-attachments/assets/3574ac80-8580-4e6b-92eb-a7b1f313194d"/>

This works similarly to **Modify Selected Lights**, but instead of modifying the original lights, it duplicates them as In-Game Lights while applying the same add or multiply adjustments to brightness, saturation, or radius.