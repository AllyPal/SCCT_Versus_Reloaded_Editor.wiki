SoftBody actors are used to simulate cloth physics, such as curtains, flags, and hanging fabric. SoftBody actors use the `DT_SoftBody` draw type instead of rendering with a mesh. This draw type is automatically assigned when the actor is spawned. 

Instead of using a mesh, SoftBody actors render using a texture applied to the simulated cloth surface. You can assign this texture in the `Display` category using the `Texture` property.

The base class for all SoftBody actors is `ESoftBodyActor`. This class itself is not placeable and only serves as the parent for specific SoftBody actor types, such as `ESBPatchActor`.

> [!IMPORTANT]
> Do not duplicate SoftBody actors. Always create a new one instead.
>
> Duplicating a SoftBody actor will cause multiple `ESoftBodyActor` instances to reference the same internal `ESoftBody` object.

<img width="480" height="1024" alt="ESoftBodyActor Properties" src="https://github.com/user-attachments/assets/2057339f-7e79-452b-ad86-4432a3236f19" />


`Attach` is an array that allows actors to be attached to specific points on the SoftBody cloth grid.

| Property        | Description                                                                                                                                                                                                                               |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `AttachedActor` | The actor that will be attached to the cloth.                                                                                                                                                                                             |
| `Hook`          | Index of the cloth point where the actor attaches. The cloth is simulated as a grid defined by `nbU` (columns) and `nbV` (rows). The index starts at the top-left point and increases across the row before moving to the next row below. |
| `TargetX`       | Offset or orientation modifier applied to the attached actor along the X axis. Negative values can flip the attachment direction.                                                                                                         |
| `TargetY`       | Offset or orientation modifier applied to the attached actor along the Y axis. This can affect how the attached actor rotates relative to the cloth.                                                                                      |

| Property | Description                                                                                                                                                                                            |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `attachFlipZ`     | Flips the vertical orientation used when solving attachment constraints. This can affect how attached actors orient themselves relative to the cloth.                                         |
| `attachPreferX`   | Biases the attachment solver toward the X axis when resolving attachment constraints. This can influence how attached actors move relative to the cloth, though the effect is usually subtle. |
| `BulletHitFactor` | Strength of the physical reaction when the cloth is hit, such as when shot by a Mercenary or tased by a Spy.                                                                                  |
| `collActor`       | If `True`, the SoftBody can collide with actors such as players.                                                                                                                              |
| `collSound`       | Sound played when an actor collides with the SoftBody.                                                                                                                                        |
| `dragForce`       | Air resistance applied to the cloth simulation. Higher values reduce motion more quickly.                                                                                                     |
| `EnergyFactor`    | Controls how much energy is preserved in the simulation. Higher values can result in more movement.                                                                                           |
| `friction`        | Friction applied when the cloth interacts with other surfaces.                                                                                                                                |
| `Gravity`         | Direction and strength of gravity affecting the cloth. Typically only the Z axis is used (e.g. `Z=-980`).                                                                                     |
| `hitDamping`      | Reduces the motion caused by impacts such as bullets or explosions.                                                                                                                           |
| `nbIter`          | Number of physics simulation iterations. Ubisoft typically used `3`. Higher values can improve stability but may significantly impact performance.                                            |
| `nbNormalizeIter` | Additional normalization passes used to stabilize the cloth structure. Ubisoft typically used `2`, and changing this is rarely necessary.                                                     |
| `shotSound`       | Sound played when the SoftBody is hit, such as when shot by a Mercenary or tased by a Spy.                                                                                                    |
| `windMax`         | Maximum wind force applied to the cloth.                                                                                                                                                      |
| `windMin`         | Minimum wind force applied to the cloth.                                                                                                                                                      |
| `windUPan`        | Speed of wind animation along the U axis.                                                                                                                                                     |
| `windUScale`      | Scale factor affecting wind movement along the U axis of the texture.                                                                                                                         |
| `windVPan`        | Speed of wind animation along the V axis.                                                                                                                                                     |
| `windVScale`      | Scale factor affecting wind movement along the V axis of the texture.                                                                                                                         |

## ESBPatchActor
`ESBPatchActor` is the most commonly used SoftBody actor. It is typically used for curtains or other hanging cloth surfaces that react to players, wind, weapon impacts, and explosions.

| Property | Description                                                                                                      |
|----------|------------------------------------------------------------------------------------------------------------------|
| `FixedBottom` | Fixes the bottom edge of the cloth so it cannot move.                                                       |
| `FixedBottomLeft` | Fixes the bottom-left corner of the cloth so it cannot move.                                            |
| `FixedBottomRight` | Fixes the bottom-right corner of the cloth so it cannot move.                                          |
| `FixedLeft` | Fixes the left edge of the cloth so it cannot move.                                                           |
| `FixedRight` | Fixes the right edge of the cloth so it cannot move.                                                         |
| `FixedTop` | Fixes the top edge of the cloth so it cannot move.                                                             |
| `FixedTopLeft` | Fixes the top-left corner of the cloth so it cannot move.                                                  |
| `FixedTopRight` | Fixes the top-right corner of the cloth so it cannot move.                                                |
| `nbU` | Number of cloth segments along the **U axis** (horizontal).                                                         |
| `nbV` | Number of cloth segments along the **V axis** (vertical).                                                           |
| `scaleU` | Number of times the texture repeats along the **U axis**.                                                        |
| `scaleV` | Number of times the texture repeats along the **V axis**.                                                        |
| `ULength` | Length of each segment along the **U axis**, in Unreal units. The total width of the cloth is `nbU x ULength`.  |
| `VLength` | Length of each segment along the **V axis**, in Unreal units. The total height of the cloth is `nbV x VLength`. |

<img width="480" height="640" alt="ESBPatchActor Properties" src="https://github.com/user-attachments/assets/cca6f225-2674-4784-95c5-ce4d120948bf"/>

## ESBStripeDoorActor
`ESBStripeDoorActor` is similar to `ESBPatchActor`, but instead of simulating a single cloth surface, it simulates multiple vertical cloth strips. This is typically used for hanging strap-style door coverings.

This actor does not introduce any additional properties. Since it inherits from `ESBPatchActor`, it uses the same properties. The main difference is that the cloth is simulated as individual vertical strips rather than a single continuous surface.

<img width="480" height="636" alt="ESBPatchDoor Properties" src="https://github.com/user-attachments/assets/5181364b-bc06-4d47-a3b2-16af11f624a6"/>

## ESBRopeActor
`ESBRopeActor` is a SoftBody actor that simulates a single rope. It was not used in any official Ubisoft maps, but it appears to function correctly.

<img width="480" height="492" alt="ESBRopeActor Properties" src="https://github.com/user-attachments/assets/8816ff33-8952-476e-8a90-ad7bc534af3a"/>

| Property | Description                                                                                             |
|----------|---------------------------------------------------------------------------------------------------------|
| `Length` | Length of each rope segment, in Unreal units.                                                           |
| `nbSeg`  | Number of rope segments. For example, `nbSeg=8` with `Length=16` creates a rope that is 128 units long. |
| `Radius` | Thickness of the rope.                                                                                  |

## ESBChainActor
`ESBChainActor` is a SoftBody actor intended to simulate a chain. It inherits from `ESBRopeActor`, so it includes all of the rope properties listed above.

Unlike other SoftBody actors, which use textures, this actor uses a Static Mesh for each chain link.

<img width="480" height="528" alt="ESBChainActor Properties" src="https://github.com/user-attachments/assets/271d86dd-92b6-4c60-95e6-65b13f54ce2b"/>

| Property   | Description                           |
|------------|---------------------------------------|
| `LinkMesh` | Static mesh used for the chain links. |

`nbSeg` controls how many chain links are generated. `Length` controls the spacing between each link.