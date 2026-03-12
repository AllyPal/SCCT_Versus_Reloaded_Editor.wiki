Zones and Volumes define areas in a map that affect gameplay or trigger special behaviors, such as showing location names, applying damage, or controlling ambient effects.

## ZoneInfo
The `ZoneInfo` actor works the same as in standard Unreal Engine 2 with no major modifications. However, SCCT Versus Reloaded adds support for the `LocationName` property under the `ZoneInfo` category.

<img width="480" height="360" alt="ZoneInfo Properties" src="https://github.com/user-attachments/assets/6d13102e-39f9-4a13-8f17-0cd464b1e750"/>

This label will be displayed on the Spy and Mercenary's HUD if the player has `Show location on HUD` enabled in their Reloaded Settings.

## Volume
The `Volume` actor works the same as the standard Unreal Engine 2, just like `ZoneInfo`. However, if you need more precision for your location names on the HUD, you can create volumes around a single zone to display multiple location names.

<img width="218" height="86" alt="Volume" src="https://github.com/user-attachments/assets/81b02818-d05d-4725-ac20-7768e257f7dc"/>

To create a volume, shape and position it with the builder brush, then click the `Volume` button on the left toolbar and select `Volume`.

<img width="480" height="476" alt="Volume Properties" src="https://github.com/user-attachments/assets/88fa3b40-a9a6-40ea-b816-010996cf3852"/>

| Property          | Description                                                                        |
|-------------------|------------------------------------------------------------------------------------|
| `LocationName`    | Text displayed on the HUD as the location name.                                    |
| `LocationPriority`| If two volumes overlap, the one with the higher priority will be shown on the HUD. |

Volumes always override the location name assigned from the `ZoneInfo` when the player is inside them.

> [!TIP]
> When creating a level, try to assign your `LocationName` to all your spawn points via `ZoneInfo`. If a player spawns inside a volume, the volume `LocationName` will not trigger immediately; only entering or leaving a volume updates the HUD, so relying on volumes alone can lead to incorrect location names at spawn.


## SDamageVolume
`SDamageVolume` is a special volume actor used to deal damage to players. You can configure which team it affects, the type of damage, and the amount of hit points.

<img width="480" height="528" alt="SDamageVolume Properties" src="https://github.com/user-attachments/assets/f5e80178-de52-4bf7-af07-17b8c8e28ca8"/>

| Property       | Description                                                                                                                                                                            |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bActive`      | Determines whether the damage volume is active. If not, it must be triggered via an event.                                                                                             |
| `bToggle`      | If true, the volume toggles ON/OFF each time it is triggered; if false, it remains active once triggered.                                                                              |
| `DamagedClass` | Specifies which class is affected: everyone (`SBasePawn`), Spies (`SPawnAttaque`), or Mercenaries (`SPawnDefense`).                                                                    |
| `DamageType`   | The type of damage applied (e.g., generic: `SDTBase`, knockout: `SDamage_Charged`, taser: `SDTStickyShocker`, or fall: `SFell`).                                                   |
| `HitPoints`    | The amount of damage applied to a player entering the volume.                                                                                                                          |
| `Period`       | The interval, in seconds, at which the damage is reapplied while the player remains inside. For example, a `Period` of 1.0 means the player receives damage every second while inside. |

## ERainVolume
`ERainVolume` is a volume used to create rain within a specific area. You need to carefully size and position the volume, as the rain does not collide with geometry. If the volume intersects a surface, the rain will pass straight through it.

<img width="480" height="632" alt="ERainVolume Properties" src="https://github.com/user-attachments/assets/533c5373-6239-43b6-b5a5-00366b04a797"/>

| Property              | Description                                                                                                                                                                                       |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `m_DistanceToCamera`  | Distance from the camera at which the rain begins to render. For example, a value of 200 means the rain starts 200 units away.                                                                    |
| `m_maxDistFromCamera` | Maximum distance at which the rain volume is rendered.                                                                                                                                            |
| `m_RainFadeScale`     | Controls the visual fading of the rain as it falls. Lower values make the rain appear fainter/darker, higher values make it more visible.                                                         |
| `m_RainFalloff`       | Adjusts rain intensity falloff across the volume.                                                                                                                                                 |
| `m_RainSize`          | XYZ vector defining the size of the rain volume. `Z` is 1:1 with Unreal units, but `X`/`Y` should be divided by 2. For example, to fill a 512x512x512 BSP brush, use `X=256`, `Y=256`, `Z=512`.   |
| `m_RainMaterial`      | The material used to render the rain.                                                                                                                                                             |
| `m_RainMatScale`      | Scaling factor for the rain material.                                                                                                                                                             |
| `m_RainThickness`     | Visual thickness of the rain.                                                                                                                                                                     |

## SAlarmZoneInfo
`SAlarmZoneInfo` is a modified version of `ZoneInfo` that can automatically detect intruding Spies when they enter the zone.

Ubisoft never used this actor in their final maps, and it is generally not recommended for use in maps. A better approach is to use a `Volume` with an `SVolumetricSensor`, which provides more flexible detection behavior.

One unusual behavior of `SAlarmZoneInfo` is that if a Mercenary is inside the zone when a Spy enters, the alarm will not fully activate. The alarm message still appears, but linked events will not trigger, and any objective triggers or movers will not lock.

Additionally, detection is based on the **player camera** entering the zone rather than the Spy character itself, which can feel misleading to players.

<img width="480" height="348" alt="SAlarmZoneInfo Properties" src="https://github.com/user-attachments/assets/cbf58dcf-6745-44eb-bcdb-b56a5b819a7d"/>


| Property           | Description                                                                           |
|--------------------|---------------------------------------------------------------------------------------|
| `bDetectIntruders` | If `True`, the zone detects Spies entering the area and sends a trigger for an alarm. |