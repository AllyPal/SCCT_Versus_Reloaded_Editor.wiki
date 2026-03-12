Gameplay objects are interactive actors used throughout maps.

## SGamePlayObject
`SGamePlayObject` is the base actor used for most interactive objects in levels.

Most properties are optional. A simple `SGamePlayObject` may only require a Static Mesh and a few properties, while more advanced ones may use additional features.

It is commonly used to control lights, trigger events, or change the visual appearance of objects when triggered or damaged.

### Setting a Static Mesh

When you first add an `SGamePlayObject` to your level, it will appear only as the actor sprite icon.

To turn it into a Static Mesh, open its properties and go to the `Display` category. Change `DrawType` from `DT_Sprite` to `DT_StaticMesh`. You can then assign a `StaticMesh` in the same category.

The easiest way to do this is to select a mesh in the Static Mesh browser and press `Use` on the `StaticMesh` field. Alternatively, you can manually copy and paste a mesh reference into the field.

### SGamePlayObject Properties

<img width="640" height="628" alt="SGamePlayObject Properties" src="https://github.com/user-attachments/assets/70992a54-8cfb-42f9-b851-18b062bcce85"/>

| Property                   | Description                                                                                                                                                                                                                                                                                                                                                                                      |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bCanBeChaffed`            | Keep this disabled. Enabling it allows Chaff Grenades to trigger a security failure message on the Mercenary HUD, even on objects where chaff has no meaningful effect. You do not need to enable this manually. If any `STriggerLight` actors are assigned in `ObjectLights`, the game will automatically enable chaffing when the level starts so players can disable those lights with chaff. |
| `bDamageable`              | Determines whether the object can receive damage and be destroyed. If disabled, the object ignores all incoming damage.                                                                                                                                                                                                                                                                          |
| `bPickable`                | Allows the object to be picked up and thrown by a Spy. This feature exists in the code but is unfinished and was not used in shipped maps. It is strongly recommended not to use it.                                                                                                                                                                                                             |
| `bPushable`                | Allows players to push or kick the object using physics. This is commonly used for small props such as cans or other loose objects on the floor.                                                                                                                                                                                                                                                 |
| `bStickyDamageIsLikeChaff` | If enabled, damage from a Sticky Shocker will disable the object for the duration specified by `StickyNeutralizationTime`.                                                                                                                                                                                                                                                                       |
| `ObjectLights`             | List of `STriggerLight` actors controlled by this object. These lights can be toggled by triggers, disabled when the object is damaged, or turned off during a chaff malfunction.                                                                                                                                                                                                                |
| `StickyNeutralizationTime` | Duration in seconds that the object remains malfunctioning when shocked, if `bStickyDamageIsLikeChaff=True`.                                                                                                                                                                                                                                                                                     |
| `TriggeredMesh`            | Static Mesh applied when the object is triggered or enters a malfunction state (such as chaff).                                                                                                                                                                                                                                                                                                  |
| `TriggeredSkin`            | Material applied to the object's Static Mesh when it is triggered. This replaces the material in slot `0` of the mesh.                                                                                                                                                                                                                                                                           |

### SGPODamages Properties
The `SGPODamages` category contains all damage-related properties for `SGamePlayObject`.

<img width="640" height="948" alt="SGPODamages Properties" src="https://github.com/user-attachments/assets/5a805315-780e-4383-8191-cf1354254c99"/>

| Property                  | Description                                                                                                                                                                                                                                                 |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bCanDamageActor`         | Not to be confused with `bDamageable`. When enabled, this object can deal damage to other actors when it is destroyed.                                                                                                                                      |
| `DamageActorsPoints`      | Amount of damage dealt to other actors if `bCanDamageActor=True`.                                                                                                                                                                                           |
| `DamageActorRange`        | Radius within which other actors will receive damage when the object is destroyed.                                                                                                                                                                          |
| `DamageActorType`         | Type of damage applied to affected actors. Select from a list of `SDamageType`.                                                                                                                                                                             |
| `DamagedMeshes`           | Meshes that replace the original depending on the amount of damage the object has received.                                                                                                                                                                 |
| `DestroyOnEventFrom`      | If this actor receives an event from the specified actor, it will be destroyed.                                                                                                                                                                             |
| `HitPoints`               | Amount of health the object has when it spawns. This value decreases as the object receives damage (assuming `bDamageable=True`).                                                                                                                           |
| `OnResetEvent`            | Event sent when the actor resets and its damage is restored.                                                                                                                                                                                                |
| `OnResetEventType`        | Type of event sent when the reset occurs.                                                                                                                                                                                                                   |
| `PercentDamageRefillable` | Percentage of damage that can regenerate over time. For example, if set to `0.7`, the object can recover up to 70% of the damage it has taken.                                                                                                              |
| `ResetDamageTime`         | Time in seconds it takes for the object's damage to reset.                                                                                                                                                                                                  |
| `ShakeRange`              | Radius within which players experience a camera shake when the object is destroyed.                                                                                                                                                                         |
| `SpawnableObjects`        | Classes spawned when the object is destroyed (for example `SGrenadeExplosion` or particle emitters). Particle emitters may be shared between actors, so it is often better to trigger an instanced emitter instead.                                         |
| `TakeDamageTypes`         | If any types are specified, the object can only receive damage from those types. Common examples include `SDTBase` (Mercenary's weapon), `SDTSnipeShot` (Mercenary's weapon while sniping), `SDTStickyShocker`, `SDamage_Explosion`, and `SDamage_Charged`. |

#### DamagedMeshes
| Property            | Description                                                                                              |
|---------------------|----------------------------------------------------------------------------------------------------------|
| `bDisableCollision` | If `True`, removes collision from the object when this mesh is applied.                                  |
| `Event`             | Event to send when the `Percent` condition is reached.                                                   |
| `EventType`     | Type of event to send, options include: `Trigger`, `Untrigger`, `TriggerUntrigger` (alternates between Trigger and Untrigger, starting with Trigger), or `UntriggerTrigger` (alternates starting with Untrigger).                                              |
| `Percent`           | Amount of damage received before this mesh is displayed (e.g., 50 = half damaged, 100 = destroyed).      |
| `Skin`              | Material applied to slot `0` of the mesh when this damaged mesh is displayed.                            |
| `StaticMesh`        | Static Mesh to replace the original mesh when this damaged mesh is displayed.                            |

### SGPOSound Properties
The `SGPOSound` category allows sounds to be assigned for different interactions with the object.

<img width="640" height="500" alt="SGPOSound Properties" src="https://github.com/user-attachments/assets/5b63972c-dd78-4cf3-9760-8fe224b7c65c"/>

| Property          | Description                                   |
|-------------------|-----------------------------------------------|
| `BounceSound`     | Sound played when the object bounces.         |
| `DestroySound`    | Sound played when the object is destroyed.    |
| `TakeDamageSound` | Sound played when the object receives damage. |

## STriggerLight
`STriggerLight` is a dynamic light actor that can be turned on or off during gameplay. It is commonly used with `SGamePlayObject` actors to create lights that can be switched, damaged, or disabled.

See [Dynamic Lights](Lighting#-dynamic-lights) for more information about how dynamic lighting works.

Unlike the standard `Light` actor, `STriggerLight` is designed to respond to events and gameplay interactions.

You can find `STriggerLight` in the **Actor Class Browser** under:
```
Actor
└─ Light
    └─ STriggerLight
```


> [!TIP]
> When spawned, the light is automatically created as a Dynamic Light. The icon may display an **S** (Static Light) icon instead of the normal **D** (Dynamic Light) icon. This is only because the icon has not updated yet.
>
> To refresh the icons in your level, use:
> `Tools` → `Update All Light Symbols`

<img width="480" height="560" alt="STriggerLight Properties" src="https://github.com/user-attachments/assets/1dbef122-c81c-44c9-bfd8-f301d803d7f2"/>

| Property                 | Description                                                                                                                                                                               |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `AssociatedShadowActors` | Rarely used. Allows assigning Static Mesh actors that simulate a baked shadow when the light is active. This was mainly used with UE2's Standard Dynamic Lights that do not cast shadows. |
| `bInitiallyOn`           | Determines whether the light starts enabled when the level begins.                                                                                                                        |
| `DistAlwaysVisibleIn`    | Distance at which the light becomes always visible.                                                                                                                                       |
| `DistAlwaysVisibleOut`   | Distance at which the light stops being always visible.                                                                                                                                   |
| `GzzzitSound`            | Sound played when the light is disabled due to damage or chaff. This sound does not play if the light is simply turned off through a trigger event.                                       |

Like `SGamePlayObject`, `STriggerLight` has a `TriggerMethode` property under the `Interactions` category.  
This determines which trigger method is sent when the light is triggered. See the [Trigger Methods](Events#trigger-methods) section in the Events page for more information.

You can assign this `STriggerLight` to an `SGamePlayObject` using the `ObjectLights` field:

<img width="480" height="644" alt="SGameplayObject ObjectLights" src="https://github.com/user-attachments/assets/40f590f9-35d2-4e0f-9d46-f633d572be65"/>

When the `SGamePlayObject` is triggered or damaged, any lights listed in `ObjectLights` will toggle with it.