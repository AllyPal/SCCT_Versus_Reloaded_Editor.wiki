An alarm system requires two types of actors:

- `SAlarm` – the alarm controller.
- Detectors – actors that detect players and trigger the alarm.

Detectors send a Trigger event when they detect a player. If the `SAlarm` has a matching `Tag`, the alarm will activate.

## SAlarm
`SAlarm` is an invisible actor that controls alarm behavior. When triggered, it can display messages, lock doors or objectives, and trigger additional events.

<img width="480" height="616" alt="SAlarm Properties" src="https://github.com/user-attachments/assets/7957de78-27d9-4d86-ae34-df6d2061a5bd"/>

| Property | Description |
|----------|-------------|
| `AlarmDescription` | Message displayed on the HUD for Mercenaries when the alarm is active. |
| `AlarmDescriptionSpy` | Message displayed on the HUD for Spies when the alarm is active. |
| `Duration` | Duration of the alarm in seconds once it is triggered. |
| `Events` | Events triggered when the alarm activates. These events will be untriggered when the alarm ends. |
| `MessagePriority` | Controls how the alarm message behaves. See the table below for the different priority levels. 
| `MoversToLock` | Movers (such as doors) that will be locked while the alarm is active. |
| `ObjectiveTriggersToLock` | Objective triggers to lock while the alarm is active, such as `SComputerObjectiveTrigger` or `SFlag`. `SBombTargetObjectiveTrigger` cannot be locked. |

### MessagePriority Values
| Value | Behavior                                                                                                          |
|-------|-------------------------------------------------------------------------------------------------------------------|
| `0`   | Message mode. Displays a general HUD message such as "Doors Unlocked".                                            |
| `1`   | Same as `0`, but plays a single beep when the message appears.                                                    |
| `2-4` | Recommended for alarms that don't lock anything. No timer is displayed and Spies only see "You've been detected". |
| `5`   | Full alarm mode. Displays "You've been detected - Objectives locked", plays a beeping sound for both teams, and shows the alarm duration on the HUD.                                                                                                                        |

## Detectors
Detectors act as the sensors of the alarm system. When activated, they send an event that triggers the `SAlarm`.

Detectors can be temporarily disabled by Spies using chaff or sticky shockers (the duration can be adjusted in the `SGamePlayObject` category using the `StickyNeutralizationTime` property). They can also be disabled by receiving an event that matches their `Tag` field.

### SLaserTrigger
`SLaserTrigger` projects a laser beam forward from any surface it is placed on. If a player crosses the beam, the laser sends its event and triggers the alarm.

<img width="480" height="930" alt="SLaserTrigger Properties" src="https://github.com/user-attachments/assets/8e19afcd-85ce-400a-b21c-e7c5499128ff"/>

| Property | Description                                                                                             |
|----------|---------------------------------------------------------------------------------------------------------|
| `bHideLaserInNormalVision` | If `True`, the laser beam is hidden in normal vision. Spies can still see the beam in Thermal Vision, and Mercenaries can see it in EMF Vision.                                                                                                |
| `DetectedClass` | Actor type detected by the laser. Default is Spy (`SPawnAttaque`), but it can be changed to Mercenary (`SPawnDefense`). To detect both teams, use `SBasePawn`.                                                                                         |
| `LaserLength` | Length of the laser beam in centimeters. `1 cm = 1 Unreal Unit`.                                   |
| `SpawnPerCent` | Chance of the laser spawning when the map initializes. `100` = always present, `50` = 50% chance. |

### SCamera
`SCamera` detects players within a cone of vision. The player must be visible to the camera in order to trigger it.

<img width="480" height="600" alt="SCamera Properties" src="https://github.com/user-attachments/assets/5a6f496a-e7f6-42cb-bc15-388a6c69caee"/>

| Property | Description                                                                                        |
|----------|----------------------------------------------------------------------------------------------------|
| `bAutoWallSupport` | Automatically spawns a wall support and attaches the camera to the wall.                 |
| `DetectionDelay` | Time a player must remain detected before the camera triggers its event. If this value is higher, a player can briefly pass through the camera's view without being detected.                                                                       |
| `PatrolAngle` | Patrol sweep angle in degrees. For example, `90` means the camera rotates across a 90° range. |
| `RotationVelocity` | Speed at which the camera rotates during its patrol.                                     |
| `VisibilityConeAngle` | Width of the camera’s detection cone in degrees.                                      |
| `VisibilityMaxDistance` | Maximum distance the camera can detect players.                                     |


### SVolumetricSensor
`SVolumetricSensor` detects players inside one or more defined volumes. When a player enters a volume, the sensor sends its event to trigger the alarm.

<img width="480" height="568" alt="SVolumetricSensor Properties" src="https://github.com/user-attachments/assets/4d374782-cbcf-4de2-b8a7-46bac85248d9"/>


| Property | Description |
|----------|--------------------------------------------------------------------------------------------|
| `DetectedClass` | Actor type detected by the sensor. Default is Spy (`SPawnAttaque`), but it can be changed to Mercenary (`SPawnDefense`). To detect both teams, use `SBasePawn`.                                                                            |
| `DetectionDelay` | Time a player must remain inside the volume before the sensor triggers its event. If this value is higher, a player can briefly pass through the volume without triggering the alarm.                                                        |
| `MinDetectedVelocity` | Minimum player movement speed required for detection while inside the volume. |
| `Volumes` | List of `Volume` actors used as detection areas for this sensor.                          |

To create a `Volume`, position and size the builder brush where you want the volume, then click the `Volume` button in the left toolbar and select `Volume`. The new volume will match the builder brush's size and location.

<img width="222" height="212" alt="Volume" src="https://github.com/user-attachments/assets/14cc2576-bcbb-4000-bae7-2623230c658a"/>

> [!TIP]
> You can toggle the visibility of volumes in the editor by pressing `O`.