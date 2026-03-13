Elevators in your level are handled primarily using the `SLift` actor, a specialized `Mover` that manages floor positions, doors, and switches automatically.

## SLift
`SLift` is created like a standard mover: select a StaticMesh, right-click the `Mover` button on the left toolbar for additional options, and choose `SLift`. It ensures doors stay synchronized with each floor and automatically activates the correct switches based on the elevator's position.

> [!NOTE]
> If you create an `SLift` using the Actor Browser and right-click in the viewport to select `Add SLift Here`, it will spawn with the default actor sprite. You will need to open its properties, go to the `Display` category, assign a `StaticMesh` for the elevator, and set `DrawType` to `DT_StaticMesh`.

If your level includes an elevator, using `SLift` is strongly recommended instead of a standard `Mover`.

### Setting Up the Elevator
In the `Mover` category, set key positions for each floor just like a standard mover, and adjust `MoveTime` if needed.

The `SLift` properties are divided into two main sections:

<img width="640" height="732" alt="SLift Properties" src="https://github.com/user-attachments/assets/700044d6-8448-4d42-9164-e4b5bbf7b1e7"/>

#### DoorsAndSwitches
For each floor, add a subsection and assign the external doors (`Mover`) along with the active switches (`SInterrupteur`). External doors remain on their respective floors and do not move with the elevator. Each door uses two keyframes, with `Key 0` representing Open and `Key 1` representing Closed. Set `KeyNum` to match the floor where the elevator starts: movers on the starting floor should be at `Key 0`, while all others should be at `Key 1`.

Assign the controlling switches for each floor by linking the appropriate `SInterrupteur` actors. This typically includes the switch inside the elevator and any call switches on other floors. In the `SInterrupteur` properties, under the `Interaction` category, set `TriggerMethode` to `TriggerToggle`, and configure their initial usability according to the elevator’s starting floor.

| Property   | Description                                                                                                                                                                     |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Doors`    | Add each `Mover` needed on this floor to the Doors array.                                                                                                                       |
| `Switches` | Link the relevant `SInterrupteur` actors that control the elevator on this floor. This typically includes the switch inside the elevator and any call switches on other floors. |

#### LiftDoors
Inner elevator doors use the special `SLiftDoor` actor. Each door should have two keyframes, with `Key 0` representing open and `Key 1` representing closed. These doors are linked to the `SLift` movement, and the elevator will not move until all inner doors are closed, ensuring the system remains synchronized.