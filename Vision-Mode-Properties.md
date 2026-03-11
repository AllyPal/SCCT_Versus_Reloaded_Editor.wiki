Some actors in your level have properties that affect how they appear in different vision modes, such as Thermal Vision, EMF Vision, or Motion Tracking Vision. These properties can be tweaked to achieve specific gameplay or visual effects.

## Advanced

<img width="480" height="756" alt="Advanced Properties" src="https://github.com/user-attachments/assets/9a6f9c85-7233-4e61-a37b-4ce211c34eb1"/>

| Property                    | Description                                                                                                                              |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `bSeeThroughInMotionVision` | If `True`, allows Motion Tracking Vision to track objects passing behind this actor. Typically used for transparent surfaces like glass. |

## Display

<img width="480" height="856" alt="Display Properties" src="https://github.com/user-attachments/assets/fff9a43e-9620-403a-b5ef-3e2912c86e46"/>


| Property              | Description                                                           |
|-----------------------|-----------------------------------------------------------------------|
| `bHideInNormalVision` | If `True`, the actor is only visible in Thermal Vision or EMF Vision. |

## EchelonHeat
Properties that control how an actor appears in Thermal Vision for Spies.

<img width="480" height="456" alt="EchelonHeat Properties" src="https://github.com/user-attachments/assets/7750174e-8dfb-4fab-b2b8-84be853e1e45"/>


| Property          | Description                                                                               |
|-------------------|-------------------------------------------------------------------------------------------|
| `bSideFadeEffect` | Enables a side fade effect in Thermal Vision.                                             |
| `HeatIntensity`   | Sets the thermal intensity of the actor, from `0.0` to `1.0`.                             |
| `HeatOpacity`     | Controls transparency in Thermal Vision, from `0.0` to `1.0`.                             |
| `HeatRadius`      | Adds a thermal radius around the actor, affecting nearby objects in Thermal Vision.       |

## EchelonEMF
Properties that control how an actor appears in EMF Vision for Mercenaries.

<img width="480" height="440" alt="EchelonEMF Properties" src="https://github.com/user-attachments/assets/6cd51c3a-ee0f-4ec2-bef1-4b6acdc623b9"/>


| Property       | Description                                                                                                               |
|----------------|---------------------------------------------------------------------------------------------------------------------------|
| `bEMFIsOn`     | If `True`, the actor will display the `EMFTexture` defined in any `EMFTextureModifier` or `SpecialVisionTextureModifier`. |
| `EMFIntensity` | Sets the EMF intensity of the actor, from `0.0` to `1.0`.                                                                 |
| `EMFOpacity`   | Controls transparency in EMF Vision, from `0.0` to `1.0`.                                                                 |

## Motion Tracking Vision
To customize the appearance of Motion Tracking Vision globally for this level, you can tweak parameters in the [Level Properties](Level-Properties#motiontrackingtweak) page.