A `Mover` is a special `StaticMeshActor` that can move during gameplay. Movers are commonly used for doors, moving platforms, rotating fans, and other animated level elements.

Movers move along a predefined path made up of keyframes. Each keyframe stores the mover's position and rotation. During gameplay, the mover transitions between these keyframes when triggered.

Creating a mover generally involves three steps:
- Create the mover from a static mesh
- Define its keyframes
- Configure how it is triggered

## Creating a Mover
Movers must use a static mesh for their visual appearance.

- Open the **Static Mesh Browser** and select the mesh you want to use.
- Position the Builder Brush where you want the mover to appear.
- Click `Add Mover` in the left toolbar.

The mover will look like a normal static mesh, but in wireframe view its outline appears purple, while regular static meshes appear cyan.

Once the mover is placed, you can begin defining its keyframes.

> [!NOTE]
> You can right-click the `Add Mover` button to see all types and choose from `Mover`, `MoverRotating`, `SLift`, and `SLiftDoor`.
>
> <img width="208" height="102" alt="Mover Types" src="https://github.com/user-attachments/assets/b356284f-a7f4-470a-aa30-3bbcbccc97ed"/>

## Setting Keyframes
Keyframes define the positions the mover will move between.

Every mover begins with `Key 0`, which represents its default position.

For example, a door mover usually uses:
- `Key 0` - Door closed
- `Key 1` - Door open

### Creating Keys
- Place the mover where you want its starting position, this will be (`Key 0`).

<img width="452" height="682" alt="Mover Context Menu" src="https://github.com/user-attachments/assets/abad25d9-7383-42ee-89e9-a5394f6d059d" />

- Right-click the mover in the viewport, hover over the Mover submenu, and select `Key 1`.
- Move or rotate the mover to the desired position for `Key 1`.
- Once done, don't forget to set your Mover back to `Key 0`.



The editor records the mover's exact position and total rotation for each keyframe. If you rotate the mover multiple times while positioning it, the full rotation will be preserved.

You can create additional keyframes the same way by selecting another key and moving the actor.

<img width="480" height="856" alt="Mover Properties" src="https://github.com/user-attachments/assets/1f4c2662-fed2-43dc-9e7b-1c747eeb2c54"/>

## Common Mover Properties

| Property            | Description |
|---------------------|------------------------------------------------------------------------------------------------|
| `KeyNum`            | The keyframe currently being viewed or edited. Changing this value moves the mover to that stored position. This is the same as selecting a keyframe from the mover's right-click context menu.                                                        |
| `NumKeys`           | The total number of keyframes the mover will use. Any keys beyond this number will be ignored. |
| `MoveTime`          | Time in seconds for the mover to travel between keyframes.                                     |
| `StayOpenTime`      | How long the mover remains open before returning to its previous position.                     |
| `bTriggerOnceOnly`  | If set to `True`, the mover will only activate once.                                           |
| `MoverEncroachType` | Determines how the mover reacts if something blocks its movement. See table below.             |


### MoverEncroachType
| Value                         | Behavior                                                                                                       |
|-------------------------------|----------------------------------------------------------------------------------------------------------------|
| `ME_StopWhenEncroach`         | Stops moving if something blocks it.                                                                           |
| `ME_ReturnWhenEncroach`       | If the mover hits something, it returns to the previous keyframe.                                              |
| `ME_CrushWhenEncroach`        | Continues moving and crushes anything blocking it, instantly killing players.                                  |
| `ME_WaitAndRetryWhenEncroach` | If the mover hits something, it returns to the previous keyframe and tries again until the obstruction clears. |

> [!TIP]
> For doors, `ME_WaitAndRetryWhenEncroach` is usually the best default.
>
> It prevents doors from being bumped by a player and then remaining open until someone re-triggers them. Instead, the door will automatically try to close again if something blocks it.

### Mover Sounds
Movers have sound settings that allow them to play sounds when opening, closing, or while moving.

| Property           | Description                                                                      |
|--------------------|----------------------------------------------------------------------------------|
| `ClosedSound`      | Played when the mover finishes closing and arrives at its last keyframe.         |
| `ClosingSound`     | Played when the mover begins closing and starts moving toward its last keyframe. |
| `LoopSound`        | Sound that continuously loops.                                                   |
| `MoveAmbientSound` | Optional ambient sound played while the mover is moving.                         |
| `OpenedSound`      | Played when the mover finishes opening and arrives at its first keyframe.        |
| `OpeningSound`     | Played when the mover begins opening and starts moving from its first keyframe.  |

<img width="480" height="568" alt="Mover Sounds" src="https://github.com/user-attachments/assets/f5ce4448-5801-448b-ab33-11d6f372120d"/>

### Mover Events
Movers can send events when reaching specific states. **Closing** refers to moving toward `Key 0`, while **Opening** refers to moving from `Key 0` to another keyframe. The difference between `Closing`/`Closed` and `Opening`/`Opened` is the moment the event is triggered.

<img width="480" height="552" alt="Mover Events" src="https://github.com/user-attachments/assets/fd4810a1-7a34-4388-a8ba-c017d3d178a1"/>

| Property       | Description                                     |
|----------------|-------------------------------------------------|
| `ClosedEvent`  | Event triggered when the mover is fully closed. |
| `ClosingEvent` | Event triggered when the mover begins closing.  |
| `LoopEvent`    | Event triggered when the mover loops.           |
| `OpenedEvent`  | Event triggered when the mover is fully opened. |
| `OpeningEvent` | Event triggered when the mover begins opening.  |

## Trigger Behavior
The `InitialState` property (found in the Object category) determines how a mover reacts when it receives trigger events.

<img width="480" height="588" alt="Initial State" src="https://github.com/user-attachments/assets/24ba7785-5b0c-41d0-b39c-b9a44d7d3703" />

| Value                 | Behavior                                                                         |
|-----------------------|----------------------------------------------------------------------------------|
| `TriggerControl`      | Trigger opens the mover, Untrigger closes it.                                    |
| `TriggerToggle`       | Each Trigger swaps the mover between open and closed.                            |
| `TriggerOpenTimed`    | A Trigger opens the mover. After `StayOpenTime`, it closes automatically.        |
| `TriggerCloseTimed`   | A Trigger closes the mover. After `StayOpenTime`, it opens automatically.        |
| `TriggerOpenOnceOnly` | A Trigger opens the mover once and it remains open for the rest of the game.     |
| `TriggerCloseOnceOnly` | A Trigger closes the mover once and it remains closed for the rest of the game. |

> [!TIP]
> For doors, `TriggerOpenTimed` is usually the best default.
> The door opens when triggered and automatically closes after the `StayOpenTime` delay.


## SPresenceTrigger
Now that the mover is set up, it needs something to trigger it. A common way to do this is with an `SPresenceTrigger`.

`SPresenceTrigger` is an invisible actor with a cylindrical detection area. When a player enters this area, it sends an event that can trigger the door to open.

<img width="480" height="648" alt="SPresenceTrigger Properties" src="https://github.com/user-attachments/assets/76389e19-9194-443b-927c-e3fa4b91f4b8" />

| Property        | Description                                                                                                                |
|-----------------|----------------------------------------------------------------------------------------------------------------------------|
| `bDetectedGrab` | If the `SPresenceTrigger` is set to detect only Mercenaries, a Spy can normally grab a Mercenary and drag them into the trigger to activate it. If set to `False`, grabbed Mercenaries do not activate the trigger.                                                               |
| `bUntrigger`    | If `True`, the trigger sends an Untrigger event instead of a Trigger event.                                                |
| `DetectedClass` | Determines which actors activate the trigger: Spies (`SPawnAttaque`), Mercenaries (`SPawnDefense`), or both (`SBasePawn`). |

### Collision
| Property          | Description                             |
|-------------------|-----------------------------------------|
| `CollisionRadius` | Radius of the trigger's collision area. |
| `CollisionHeight` | Height of the trigger's collision area. |

> [!TIP]
> To visualize the trigger's collision radius and height, right-click the top of the viewport, hover over `Actors`, and select `Radii View`. Now, when the `SPresenceTrigger` is selected, its collision will appear as a red outline.
>
> <img width="392" height="160" alt="Radii View" src="https://github.com/user-attachments/assets/bbf51301-dd15-45be-96fa-ff3c9cc3dd58"/>

## Special Behaviors
Special Behaviors allow a mover to react differently depending on which actor triggered it. You can configure specific responses for certain actors without changing the mover's default behavior.

<img width="480" height="984" alt="Special Behaviors" src="https://github.com/user-attachments/assets/3d83f96f-d9cd-4ba4-bd7b-7333cd29f48c"/>

| Property         | Description                                                                                                                |
|------------------|----------------------------------------------------------------------------------------------------------------------------|
| `EventFromActor` | If the mover is triggered by this actor, it will use the associated Special Behavior settings instead of the default ones. |

For example, a hacking panel or button (`SInterrupteur`) could keep a door open longer than if the same door was triggered by a `SPresenceTrigger`.