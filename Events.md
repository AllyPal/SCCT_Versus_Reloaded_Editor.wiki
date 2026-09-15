Events are used to trigger actions in a map, such as switching lights on or off, raising alarms, opening doors, or disabling a camera network.

# Events & Tags
Two properties control how actors send and receive events.

<img width="480" height="504" alt="Events" src="https://github.com/user-attachments/assets/79b68cba-9520-4aad-8980-03d3c1ed658b" />

`Event` - Sends an event to other actors.

`Tag` - Receives events sent by other actors.

When an actor sends an event, all actors with a matching Tag will react to it.

Event names can be any string. Use clear and descriptive names to make level logic easier to understand and debug.

## Trigger / Untrigger
Actors can respond to two types of events:

- Trigger - activates or enables an actor.
- Untrigger - deactivates or disables an actor.

Different actors use these events in different ways. Some actors only react to Trigger events, some react to both Trigger and Untrigger events, and others only react to Untrigger events.

This behavior is controlled by the actor's `TriggerMethode`.

### Trigger Methods
Several trigger modes define how actors send or respond to events.

<img width="480" height="756" alt="TriggerMethods" src="https://github.com/user-attachments/assets/e7ed9093-2a80-423d-aa1f-ddf979323461" />


#### TriggerToggle
Actors in `TriggerToggle` mode change state each time they receive a Trigger event. For example, a button controlling a machine sends a Trigger event, and the machine toggles ON or OFF every time it is received. Pressing the button repeatedly alternates the machine between ON and OFF, and multiple switches can safely send the same Trigger event without causing synchronization issues.

#### TriggerControl
Actors in `TriggerControl` mode respond differently to Trigger and Untrigger events: a Trigger event turns the actor ON, while an Untrigger event turns it OFF. This ensures the actor always ends in the correct state and is especially useful when multiple actors must remain synchronized.

#### UntriggerOnly
Actors in `UntriggerOnly` mode send only Untrigger events. This is commonly used for reset behavior. For example, a normal switch may send Trigger events to turn a machine ON, while a reset switch sends Untrigger events to force it OFF, guaranteeing that the machine is disabled regardless of its current state.

#### Summary
| Switch Type                   | Machine Type   | Description                                                  |
|-------------------------------|----------------|--------------------------------------------------------------|
| TriggerToggle                 | TriggerToggle  | Each press toggles the machine ON or OFF                     |
| TriggerControl                | TriggerControl | Trigger turns the machine ON, Untrigger turns it OFF         |
| TriggerToggle + UntriggerOnly | TriggerControl | One switch turns the machine ON, another always turns it OFF |

## SMagicEvent
The `SMagicEvent` actor is useful for creating scripted events. It allows a single incoming event to trigger multiple different events in response, with options for delays, toggles, or defined Trigger/Untrigger states.

<img width="480" height="868" alt="SMagicEvent Properties" src="https://github.com/user-attachments/assets/3b0c4a14-8842-4036-aa7e-44c439c3c4a3"/>

To set it up, create at least one `EventGroup` in the `Groups` section by pressing the Add button, then add one or more event entries in the property list.

| Property    | Description                                                                                                                                                                                                                                                                                                                                                                                                               |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Delay`     | Time between when the SMagicEvent receives an event and when the event is sent.                                                                                                                                                                                                                                                                                                                                           |
| `Event`     | Name of the event to send. Each SMagicEvent can send multiple events.                                                                                                                                                                                                                                                                                                                                                     |
| `Type`      | Type of event to send: `Trigger`, `Untrigger`, `TriggerUntrigger` (alternates between Trigger and Untrigger, starting with Trigger), or `UntriggerTrigger` (alternates between Untrigger and Trigger, starting with Untrigger).                                                                                                                                                                                           |
| `ValidOn`   | Determines whether this event is sent when the SMagicEvent receives a `Trigger` or an `Untrigger`.                                                                                                                                                                                                                                                                                                                        |
| `Repeat`    | Controls how many times the `EventGroup` can be triggered: `0` allows unlimited repeats, `1` allows it once, `2` twice, and so on. Once the count runs out the group is disabled permanently. Negative values disable it immediately.                                                                                                                                                                                     |
| `Sequence`  | If `True`, the group will trigger one event per activation in sequence rather than triggering all events at once. Each time the `SMagicEvent` receives a trigger, the next event in the list is called. Once the end of the list is reached, it loops back to the beginning. The sequence only advances when the next event's `ValidOn` matches the incoming trigger, otherwise nothing is sent and the position is held. |
| `StopActor` | Specifies an actor whose trigger acts purely as a cancel. It aborts any remaining events that haven't been called yet, and doesn't activate any group itself.                                                                                                                                                                                                                                                             |

## SMessageTrigger
`SMessageTrigger` displays a large HUD message to both the Spy and Mercenary. It is primarily used in sector-based maps, for example, to notify players when a new sector is activated, such as "Go to Sector 2."


<img width="480" height="488" alt="SMessageTrigger Properties" src="https://github.com/user-attachments/assets/d198f745-9a0b-4824-bf00-7f945a9d1bce"/>

| Property      | Description                                                                        |
|---------------|------------------------------------------------------------------------------------|
| `DisplayTime` | Duration in seconds the message is displayed on the HUD.                           |
| `MessageMerc` | Text displayed on the Mercenary HUD.                                               |
| `MessageSpy`  | Text displayed on the Spy HUD.                                                     |
| `Priority`    | Message priority when multiple messages are queued. Higher values are shown first. |

## SShaker
`SShaker` is an actor that triggers a screen-shake effect on the player camera for large explosions or heavy impacts.

<img width="480" height="696" alt="SShaker Properties" src="https://github.com/user-attachments/assets/af4d10b6-19b0-47a4-8471-5b1f24e9b7e3"/>

In the `ShakeEvents` property, you can define one or more shake configurations that trigger when specific actors send events. To set it up, create at least one entry in the `ShakeEvents` array by pressing the `Add` button.

| Property      | Description                                                                                                                                           |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bShake`      | Enables or disables camera shake effects. Set `bShake=True` to allow shakes when the event sender matches.                                            |
| `bTilt`       | Enables or disables camera tilt effects. Set `bTilt=True` to allow tilts when the event sender matches.                                               |
| `EventSender` | Specifies the actor that must trigger the event for the shaker to respond. If the event comes from a different actor, the shaker ignores it.          |
| `FadeOut`     | Duration in seconds over which the effect fades out after being applied.                                                                              |
| `speed`       | How quickly the effect reaches its target value. Higher values are faster.                                                                            |
| `strenght`    | The intensity of the effect. Higher values are stronger.                                                                                              |
| `Zone`        | Specifies a `ZoneInfo` to which the effect applies. If the player is not in the specified zone, the effect will not occur even if the sender matches. |

# SNotifyNoise
`SNotifyNoise` is an actor that generates noises displayed on the Mercenary's reticle.

<img width="480" height="440" alt="SNotifyNoise Properties" src="https://github.com/user-attachments/assets/3cd88ce9-5105-482f-bec2-da25ac424ccd"/>

| Property         | Description                                                                                                                                                                                                         |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bEnabled`       | Determines whether the actor is active when the level starts. Can also be activated or deactivated via Trigger/Untrigger events.                                                                                    |
| `fIntensity`     | Intensity of the noise. Values of 0.01 or lower will not appear on the Mercenary reticle. Maximum is 1.0, which reaches the ~15 meter detection range. Lower values reduce how far the noise is visible on the HUD. |
| `fTimeRateInSec` | Interval, in seconds, at which the noise updates or triggers on the Mercenary reticle.                                                                                                                              |
