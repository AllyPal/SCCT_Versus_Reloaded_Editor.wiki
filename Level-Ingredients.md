Level ingredients are predefined, reusable objects found throughout levels. Some are essential for a playable map, while others provide optional interactivity.

## SAmmoStock
`SAmmoStock` is the ammo box used by Mercenaries to refill their weapon ammunition. Simply place one in your level and it is ready to use.

The only properties you may want to adjust are in the `Interactions` category:

| Property             | Description     |
|----------------------|-----------------|
| `bInteractInFront`   | Restricts interaction to the front of the object. Useful to prevent the interaction prompt from appearing through walls if the ammo box is placed directly against one. |
| `fInteractionHeight` | Height of the interaction prompt. Recommended value for `SAmmoStock` is `60.0`. Enhanced maps try to remain consistent across levels.                                  |
| `fInteractionRadius` | Distance at which the interaction prompt becomes available. Recommended value for `SAmmoStock` is `120.0`. Enhanced maps try to remain consistent across levels.         |

## SInfirmary
`SInfirmary` is the medical kit used to restore health for both Spies and Mercenaries. Simply place one in your level and it is nearly ready to use.

By default, `SInfirmary` does **not** have collision enabled. It is strongly recommended to enable this.

Under the `Collision` category, set `bBlockActors=True` and `bBlockPlayers=True`.

<img width="480" height="836" alt="SInfirmary Properties" src="https://github.com/user-attachments/assets/7f2adfd7-fd9b-4300-9107-047d28a295ab"/>

| Property             | Description |
|----------------------|-------------|
| `bInteractInFront`   | Recommended to enable. Medkits are typically placed on walls and should not be usable from behind. |
| `fInteractionHeight` | Height of the interaction prompt. Recommended value for `SInfirmary` is `120.0`. Enhanced maps try to remain consistent across levels.                                                                                                                     |
| `fInteractionRadius` | Distance at which the interaction prompt becomes available. Recommended value for `SInfirmary` is `60.0`. Enhanced maps try to remain consistent across levels.                                                                                            |

## SCamNetwork
`SCamNetwork` is used for the Camera Network (Cam. Net.) gadget available to the Mercenary team, allowing them to view a set of cameras around the map. It is **critical** to include at least one `SCamNetwork` in your map; without any cameras, Mercenaries attempting to use the gadget will become softlocked.

You can find `SCamNetwork` in the **Actor Class Browser** under:
```
Actor
└─ SBasicGamePlayObject
    └─ SOrientableObject
        └─ SStickyCam
            └─ SCamNetwork
```

By default, `SCamNetwork` does **not** have collision enabled. It is strongly recommended to enable this.

Under the `Collision` category, set `bBlockActors=True` and `bBlockPlayers=True`.

<img width="480" height="828" alt="SCamNetwork Properties" src="https://github.com/user-attachments/assets/6dfab49b-fce6-44a8-8919-9c5d827ea981" />

| Property    | Description                                                                                                                                       |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `bFirstCam` | If `True`, this camera will be the first displayed when a Mercenary enters the gadget. Only one camera on the map should have this set to `True`. |
| `CamName`   | Name displayed on the Mercenary HUD for this camera. Usually reflects the room or area the camera covers.                                         |
| `NextCam`   | Assign the `SCamNetwork` that should be next in the list. Pressing the "Next Camera" key switches to this camera.                                 |
| `PrevCam`   | Assign the `SCamNetwork` that should be previous in the list. Pressing the "Previous Camera" key switches to this camera.                         |

> [!TIP] 
> It's recommended to create a linear loop for your camera network. For example, with three cameras `SCamNetwork1`, `SCamNetwork2`, and `SCamNetwork3`:  
> - `SCamNetwork1`
>   - `NextCam=SCamNetwork2`
>   - `PrevCam=SCamNetwork3`
> - `SCamNetwork2`
>   - `NextCam=SCamNetwork3`
>   - `PrevCam=SCamNetwork1`
> - `SCamNetwork3`
>   - `NextCam=SCamNetwork1`
>   - `PrevCam=SCamNetwork2`

### Adjusting Constraints
By default, `SCamNetwork` cameras can rotate freely, which may allow unrealistic movements for wall-mounted placements. To limit rotation, adjust the vectors in the `Constraint` category.

<img width="480" height="684" alt="SCamNetwork Constraint Properties" src="https://github.com/user-attachments/assets/b7bea943-8afd-450f-993e-cd31a5d193af"/>

| Constraint        | Description                                                                        |
|-------------------|------------------------------------------------------------------------------------|
| `PitchConstraint` | Limits the camera's up/down rotation. `Y` = minimum angle, `Z` = maximum angle.    |
| `RollConstraint`  | Usually set to `0.0` and can be ignored, as cameras typically do not roll.         |
| `YawConstraint`   | Limits the camera's left/right rotation. `Y` = minimum angle, `Z` = maximum angle. |

These settings ensure the camera rotates realistically, preventing full 360° spins or unnatural movement beyond its mount. For example, a wall-mounted camera can be limited to look only up/down and left/right within its allowed range.

## SVitre
`SVitre` (French for "window") is a breakable glass window that can be destroyed during gameplay.

Simply place the actor where you want the window. You can resize it using the `DrawScale` or `DrawScale3D` settings under the `Display` category if needed.

<img width="480" height="964" alt="SVitre Properties" src="https://github.com/user-attachments/assets/0289eb86-875c-4ad0-a1a5-9352a8dbd029"/>

It is possible to replace the `StaticMesh` for this actor. However, using the generic `SGamePlayObject` may be preferable if you need more customization, as `SVitre` always spawns the same destruction emitter effect, which was designed for its default mesh.

## SExtincteur
`SExtincteur` is a fire extinguisher that can be placed in maps. When damaged, it releases a spray that temporarily obscures Mercenaries' vision.

Simply place the actor where you want it in the map. No properties need to be adjusted.

## SProjoFixe
`SProjoFixe` is a spotlight actor that Mercenaries can control by moving its direction left, right, up, or down, similar to an `SCamNetwork`.

You can find `SProjoFixe` in the **Actor Class Browser** under:
```
Actor
└─ SBasicGamePlayObject
    └─ SOrientableObject
        └─ SProjoFixe
```

When you begin using the light, it spawns an Echelon Light, which is used to illuminate the area. You can configure the light in the `EchelonLighting` category of `SProjoFixe` properties. For more information, see [Echelon Lights](Lighting#echelon-lights). Constraints work the same way as with `SCamNetwork`; you can limit rotation to prevent full 360° movement.

### Persistent Light Mode
SCCT Versus Reloaded added the ability for `SProjoFixe` to keep its Echelon Light active even when a Mercenary is not using it.

One limitation is that when a Mercenary enters the interaction radius, the light must temporarily turn off so the interaction prompt can appear.

To enable this behavior, set `HitPoints=1` in the `SGPODamages` category.

<img width="480" height="972" alt="SProjoFixe Properties" src="https://github.com/user-attachments/assets/7bd69918-ad06-437f-b881-89737d6fb587"/>

| Property        | Description                                                                                                                            |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `CameraOffset`  | XYZ vector offset applied when a Mercenary uses the spotlight. Adjust this so it feels like a first-person view from the light itself. |

You can use any `StaticMesh` for this actor. If you need a default placeholder, Ubisoft used `Missile.Bunker.Bunk_Bunk_Projo` with a `CameraOffset` of `X=35.0, Y=0.0, Z=100.0`.

## SSprinkler
`SSprinkler` is a sprinkler that can be placed in levels. By default it is off, but it can be activated by an event.

The `SSprinkler` actor spawns as a default sprite. You should hide it so that it is invisible in-game, otherwise you will see the actor icon.

Under the `Display` category, set `bHidden=True`.

<img width="480" height="536" alt="SSprinkler Properties" src="https://github.com/user-attachments/assets/70642d0b-9c20-45d4-a170-1b4ad8049be2" />


| Property           | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| `Duration`         | Time in seconds the sprinkler remains on when triggered.                                        |
| `WetVolumeHeight`  | Height of the cylindrical volume where the puddles and rain effect appear.                      |
| `WetVolumeRadius`  | Radius of the cylindrical volume.                                                               |
| `WetVolumeZOffset` | Z-axis offset of the volume from the actor icon. The actor position determines where the sprinkler effect spawns; the volume determines where puddles (`SFlaque`) appear and where Mercenaries see water droplets when standing in it.              |

By default, sprinklers can be damaged, which will also activate them. To prevent this, set `bDamageable=False` under the `SGamePlayObject` category.

## SFlaque
`SFlaque` (French for "puddle") is a predefined puddle actor, primarily used by `SSprinkler` when activated. It produces splashes and electrocutes anyone standing on it if a Spy tases it. Similarly, any BSP surface or static mesh material with `SurfaceType` set to `SURFACE_MediumWater` will inherit these behaviors, behaving like an `SFlaque.`

Simply place the actor where you want a puddle. You can resize it using the `DrawScale` or `DrawScale3D` settings under the `Display` category if needed.

## SBallTrap
`SBallTrap` is likely not something you will use in a typical map. When activated by an event, this actor begins throwing a specified projectile class, such as frag grenades.

<img width="480" height="456" alt="SBallTrap Properties" src="https://github.com/user-attachments/assets/1cd7f29e-9f95-4773-a6cc-d7baa9ebf2f9"/>

| Property          | Description                                                        |
|-------------------|--------------------------------------------------------------------|
| `fFireRate`       | Adjusts how frequently the trap fires the projectile while active. |
| `iVelocityMax`    | The maximum velocity the projectile can be thrown at.              |
| `iVelocityMin`    | The minimum velocity the projectile can be thrown at.              |
| `ProjectileClass` | The type of projectile that will be thrown.                        |