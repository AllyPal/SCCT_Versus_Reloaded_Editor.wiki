When creating a new level, there are three game modes to consider: Story, Disk Hunt, and Deathmatch. Story is the primary mode, but maps should ideally support Disk Hunt and Deathmatch as well. This ensures your map functions correctly if a player selects it in a different game mode.

# Story
Story supports three objective types:
- Computers (`SComputerObjectiveTrigger`)
- Hard Disks (`SFlag` / `SFlagDropZone`)
- Bombs  (`SBombTargetObjectiveTrigger`)

A map can use any of these objective types individually, or combine multiple objectives within the same level.

## SComputerObjectiveTrigger
`SComputerObjectiveTrigger` is used for computer objectives.

To add an `SComputerObjectiveTrigger` to your map, first select the actor in the **Actor Classes** browser.

<img width="640" height="520" alt="Actor Classes Browser" src="https://github.com/user-attachments/assets/853c8d26-f89f-4a67-bb8b-1bf9ca70ceb3"/>

Then, right-click in the viewport and choose `Add SComputerObjectiveTrigger Here` from the context menu.

> [!IMPORTANT]
> Place the computer so it does not intersect any collision geometry. If it intersects with other geometry, players will not be able to capture it. The correct height is approximately 78 units from the ground.

Edit the properties by pressing `F4` while the actor is selected, or by right-clicking it and choosing `SComputerObjectiveTrigger Properties`.

<img width="600" height="604" alt="SComputerObjectiveTrigger Properties" src="https://github.com/user-attachments/assets/8efe7693-16d4-46ec-a92b-188d04b9f3a4"/>

`DominationCaptureTime` - Time required for Spies to capture the objective trigger.

`TriggerName` - Name of the objective trigger, displayed on the HUD (e.g. `<TriggerName> : Neutralization in progress`).

> [!NOTE]
> The `CaptureTime` property does **not** affect `SComputerObjectiveTrigger` actors. Only `DominationCaptureTime` needs to be set.

To finish setting up this objective, link it to an `SObjective`. Refer to the [SObjective](#sobjective) section for instructions.

## SFlag
`SFlag` is used for hard disk objectives. The hard disk must be extracted into a drop zone (`SFlagDropZone`).

<img width="600" height="652" alt="SFlag Properties" src="https://github.com/user-attachments/assets/347af1e8-4e75-4f82-a9c1-a43e1ef743b5"/>

`DropZone` - Add the name of your `SFlagDropZone` actor to the list. You need at least 1 drop zone and can use up to 5. Multiple `SFlag` actors can share the same drop zones.

`ResetTime` - Time before the disk resets to its original location if it is dropped.

`TriggerName` - Name of the objective trigger, displayed on the HUD (e.g. `<TriggerName> : Data stolen`).

To finish setting up this objective, link it to an `SObjective`. Refer to the [SObjective](#sobjective) section for instructions.

### SFlagDropZone
`SFlagDropZone` is used for drop zones for hard disk (`SFlag`) objectives. Place an `SFlagDropZone` in the level. Link it via the `DropZone` field on a `SFlag`. No properties need to be configured on `SFlagDropZone`.

## SBombTargetObjectiveTrigger
`SBombTargetObjectiveTrigger` is used for bomb objectives.

<img width="600" height="540" alt="SBombTargetObjectiveTrigger Properties" src="https://github.com/user-attachments/assets/1607bd58-de7c-4a6c-93b0-6668f015e191"/>

`CaptureTime` - Time in seconds before the bomb explodes.

`TriggerName` - Name of the objective trigger, displayed on the HUD (e.g. `<TriggerName> : Under attack`).

To finish setting up this objective, link it to an `SObjective`. Refer to the [SObjective](#sobjective) section for instructions.

## SObjective
Each objective in a level is managed by an `SObjective`. All objective triggers (`SComputerObjectiveTrigger`, `SFlag`, `SBombTargetObjectiveTrigger`) must be linked to an `SObjective` to appear in-game.

<img width="600" height="584" alt="SObjective Properties" src="https://github.com/user-attachments/assets/5001c066-eb55-400b-b0b1-7baf9535accf"/>

`Description` - The objective description for the Spies team, shown in the Mission Status (F8 by default).

`DescriptionDEF` - The objective description for the Mercenaries team, shown in the Mission Status (F8 by default).

`ObjectiveName` - Displayed on the HUD when the objective is completed. (e.g. `<ObjectiveName> : Neutralized`)

`Triggers` - Link any objective triggers to this `SObjective`: `SComputerObjectiveTrigger`, `SFlag`, or `SBombTargetObjectiveTrigger`. This is done by adding fields (use the `Add` button) to the Triggers list and typing the exact name of each trigger.

> [!TIP]
> With an actor selected in the editor, press `Ctrl+B` to copy its name to the clipboard. This is useful when assigning an objective trigger to an `SObjective`'s `Triggers` field.

`TriggersERVisibilityZone` - Specify a `ZoneInfo` so that all triggers linked to this objective appear on Enhanced Reality (ER) even when the player is outside the `SObjective`'s zone. By default, the HUD shows a single icon at the `SObjective` location when outside its zone and displays all trigger locations only when inside the same zone.

## SMission
SMission can be placed anywhere in the map. It defines the game mode assigned to it and acts as a container for all `SObjective` actors. Think of it as a hierarchy:

```
SMission
 └─ SObjective
      ├─ SComputerObjectiveTrigger
      ├─ SFlag
      └─ SBombTargetObjectiveTrigger
```

<img width="600" height="728" alt="SMission Properties" src="https://github.com/user-attachments/assets/c8407390-7d05-4830-8d28-a06ff8ca9236"/>

`bChained` - Determines whether objectives are sequential (linear) or active simultaneously. If true, objectives are activated one by one like sector maps (e.g. Orphanage).

`AtResetEvent` - You can trigger events at the beginning of a Story game with the `AtResetEvent` field in the Events section. This event will only be sent once, when the level is initialized after loading.

`Description` - The mission description for the Spies team.

`DescriptionDEF` - The mission description for the Mercenaries team.

`GameMode` - Assign the game mode. Use `GM_Multi` for Story mode.

`MinimumObjectives` - The number of objectives the Spy team must neutralize to win the match in Story mode.

`Objectives` - Link all `SObjective` actors to this `SMission` by adding them to the Objectives list using the `Add` button and typing each objective's exact name.

### Sector Maps
Linear sector maps (e.g., Orphanage, Station, Missile Strike) use multiple `SMission` actors, one for each sector. This allows objectives to activate sequentially as the player progresses through the map.

- Create a separate `SMission` for each sector. Set `GameMode` to `GM_Undefined` and assign the objectives for that sector.
- Create a `SMission` for the overall Story mode. Set `GameMode` to `GM_Multi`. Add all sector `SMission` actors (Sector 1, Sector 2, Sector 3, etc.) to its Objectives list.
- Enable `bChained` on the overall Story `SMission`. This ensures later sector objectives don’t activate until the previous sector is completed. Keep `bChained` disabled on the individual sector SMission actors.

# Disk Hunt
Disk Hunt consists of one objective type: `SDisk`.

## SDisk
You need at least as many disks placed as the number of Spies required to collect them. To add some randomness, place more disks than will actually appear in the game. For example, a map might have 30 `SDisk` actors placed, but only 20 are active in the game.

`Group` - Assign disks to groups to influence spawn randomness. The engine picks random disks from Group 1, then Group 2, then Group 3, cycling back to Group 1 when all groups have been used.

`ResetTime` - Time before the disk resets to its original location if it is dropped.

> [!IMPORTANT]
> Place the disk with enough free space around it and avoid collision with the floor or other geometry. If it intersects with geometry, players will not be able to pick it up.

## SMission
SMission can be placed anywhere in the map. It defines the game mode assigned to it. Unlike Story mode, Disk Hunt does not use `SObjective` actors; all `SDisk` triggers are linked directly to the `SMission`.

<img width="600" height="1016" alt="SMission Properties" src="https://github.com/user-attachments/assets/4714e5e8-3813-4cb4-80fd-89ecf47f4765"/>

`AtResetEvent` - You can trigger events at the beginning of a Disk Hunt game with the `AtResetEvent` field in the Events section. This event will only be sent once, when the level is initialized after loading. A common use is disabling security systems, since Disk Hunt objectives are scattered disks rather than structured Story objectives.

`Description` - The mission description for the Spies team.

`DescriptionDEF` - The mission description for the Mercenaries team.

`Triggers` - Link all `SDisk` triggers here by adding fields (use the `Add` button) and typing the exact name of each trigger.

# Deathmatch
Deathmatch contains no objective actors and is simple to set up.

## SMission
SMission can be placed anywhere in the map.

<img width="600" height="696" alt="SMission Properties" src="https://github.com/user-attachments/assets/4403fe8e-38c5-4b49-8f1b-da71631ea5a2"/>

`AtResetEvent` - You can trigger events at the beginning of a Deathmatch game with the `AtResetEvent` field in the Events section. This event will only be sent once, when the level is initialized after loading. A common use is disabling security systems, since Deathmatch has no objectives.

`Description` - The mission description for the Spies team.

`DescriptionDEF` - The mission description for the Mercenaries team.

`GameMode` - Assign the game mode. Use `GM_DeathMatch` for Deatchmatch mode.