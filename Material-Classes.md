SCCT Versus introduces several new material classes and custom material properties that are not part of standard Unreal Engine 2. This page covers these materials and their properties.

## Echelon Material Properties
Several new properties exist in materials under the `Echelon` category for Textures but they will also appear in other material classes.

<img width="682" height="628" alt="Material Properties" src="https://github.com/user-attachments/assets/b3ee5a3e-9df6-461e-83e0-896f13e6f376"/>

| Property                | Description                                                                                                                             |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| `bClimbable`            | Marks the surface as climbable (e.g., fences or lattice). To allow climbing over the top, a [Geometric Event (GE)](Geometric-Event-(GE)) must also be assigned. |
| `bEchelonLightThrough`  | If `True`, Echelon lights can shine through this material.                                                                              |
| `bHideInEMFVision`      | If `True`, hides this material when viewed in EMF Vision.                                                                               |
| `bHideInThermalVision`  | If `True`, hides this material when viewed in Thermal Vision.                                                                           |
| `bNoSplitJump`          | Prevents Spies from performing a split jump on this surface when set to `1`.                                                            |
| `bNoStickyCam`          | Prevents Sticky Cams from being placed on this surface when set to `1`.                                                                 |
| `OcclusionType`         | Defines the sound occlusion behavior of the surface.                                                                                    |
| `SurfaceType`           | Defines the type of sound produced when the surface is walked on or impacted.                                                           |

## LitSpecularMaterial
`LitSpecularMaterial` is a material class that adds specular highlights to surfaces, giving them a shiny or reflective appearance.

<img width="682" height="638" alt="LitSpecularMaterial Properties" src="https://github.com/user-attachments/assets/0db17f19-405e-47a2-a397-a6ea8533eba8"/>

| Property           | Description                                                                                                     |
|-------------------|------------------------------------------------------------------------------------------------------------------|
| `Diffuse`          | The standard diffuse texture applied to the surface.                                                            |
| `Specular`         | The specular texture, typically using a `TexEnvMap` to create highlights.                                       |
| `SpecularityMask`  | Mask controlling which areas of the surface receive specular highlights. Often the same as the diffuse texture. |
| `TwoSided`         | If `True`, the material will render on both sides of a surface.                                                 |

## HeatTextureModifier
`HeatTextureModifier` allows a material to have a separate texture for Thermal Vision while keeping a standard material for normal vision.

| Property            | Description                                                                                                             |
|---------------------|-------------------------------------------------------------------------------------------------------------------------|
| `HeatTexture`       | Texture to display when viewed in Thermal Vision.                                                                       |
| `bUseTextureAsHeat` | This property should be left set to `True` to enable the heat texture for Thermal Vision.                               |
| `HeatTextureType`   | Choose `HEATTEX_Cool` or `HEATTEX_Heat`. Cool surfaces show the generic thermal base; heat surfaces show the assigned `HeatTexture`.                                                                                                                                  |
| `Material`          | Standard material used for all other vision modes.                                                                      |


## EMFTextureModifier
`EMFTextureModifier` allows a material to have a separate texture for EMF Vision while keeping a standard material for normal vision.

<img width="682" height="640" alt="EMFTextureModifier Properties" src="https://github.com/user-attachments/assets/44c97156-8d3b-4d28-8abe-366886f409f1"/>

| Property      | Description                                                                                   |
|---------------|-----------------------------------------------------------------------------------------------|
| `EMFIsOn`     | This property should be left set to `True` to enable the EMF texture for EMF Vision.          |
| `EMFTexture`  | Texture to display when viewed in EMF Vision.                                                 |
| `Material`    | Standard material used for all other vision modes.                                            |


## SpecialVisionTextureModifier
`SpecialVisionTextureModifier` combines both Thermal and EMF textures in one material. It merges the functionality of `HeatTextureModifier` and `EMFTextureModifier`.

<img width="682" height="622" alt="SpecialVisionTextureModifier Properties" src="https://github.com/user-attachments/assets/d2527d66-75f1-4431-9028-fee13af8e9b9"/>

| Property            | Description                                                                                       |
|---------------------|---------------------------------------------------------------------------------------------------|
| `bUseTextureAsHeat` | This property should be left set to `True` to enable the heat texture for Thermal Vision.         |
| `HeatTextureType`   | Choose `HEATTEX_Cool` or `HEATTEX_Heat`. Cool surfaces show the generic thermal base; heat surfaces show the assigned `HeatTexture`.                                                                                                            |
| `HeatTexture`       | Texture to display when viewed in Thermal Vision.                                                 |
| `EMFIsOn`           | This property should be left set to `True` to enable the EMF texture for EMF Vision.              |
| `bInvertEMFTexture` | Usually left on `True` so that black pixels of the texture do not glow when viewed in EMF Vision. |
| `EMFTexture`        | Texture to display when viewed in EMF Vision.                                                     |
| `Material`          | Standard material used for all other vision modes.                                                |

## EchelonLightingMaterial
`EchelonLightingMaterial` is a material used with Echelon Lights. When assigned, the light can project textures and animated effects using this material. See [Echelon Lights](Lighting#echelon-lights) for more information about how Echelon lighting works.

<img width="682" height="586" alt="image" src="https://github.com/user-attachments/assets/5d364bf4-95a2-4f37-b49b-aad577bbe0e9"/>

| Property                   | Description                                                                                                                                         |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `AttenuationType`          | Controls how the projected light fades over distance. Options include `EchAtten_None`, `EchAtten_Linear`, and `EchAtten_Late`.                      |
| `ProjectedLightingTexture` | Texture projected by the Echelon Light. This also defines the shape of the lightbeam.                                                               |
| `ProjectedEffectTexture`   | Animated effect texture projected within the lightbeam to create moving light patterns. This is only visible if the light has `UsesLightBeam=True`. |

This material is assigned on the Light actor in the `EchelonLighting` category using the `EchelonLightingMaterial` property.

<img width="480" height="568" alt="Light Properties" src="https://github.com/user-attachments/assets/633662c6-9d29-42fc-abb1-0747924e1645"/>

## Material Operations
SCCT Versus adds several new right-click operations in the Texture Browser for working with materials:

<img width="304" height="298" alt="Material Operations" src="https://github.com/user-attachments/assets/62be9c1d-4407-4f1b-8078-903eb30c199b" />


| Operation                                    | Description                                                                                        |
|----------------------------------------------|----------------------------------------------------------------------------------------------------|
| **Select surfaces or SM with this material** | Highlights all surfaces or Static Meshes in the level using the selected material.                 |
| **See materials that use this material**     | Lists all materials that reference the selected material, helping identify dependencies or usage.  |
| **Replace Material**                         | Replaces the selected material with another material across all surfaces that use it.              |
| **Replace NULL References**                  | Finds and replaces surfaces or meshes that reference a missing (NULL) material.                    |

### Find and Replace Material
The Find and Replace Material operation allows you to replace a material on either BSP or StaticMeshes, depending on which option you select. First, select the material you want to replace, then choose the material to replace it with.

<img width="568" height="178" alt="Find and Replace Material" src="https://github.com/user-attachments/assets/7d5f4ae8-fb12-4ca6-8595-e2c6bb402d7c"/>

Replacing a material on StaticMeshes directly modifies the StaticMesh package, not your map. Avoid doing this on original game packages; if you replace a material in one of your own packages, make sure to re-save the StaticMesh package after making the change.

> [!NOTE]
> Exporting DirectDraw (.dds) textures from the Texture Browser does not work in this editor, as Ubisoft broke this functionality.



