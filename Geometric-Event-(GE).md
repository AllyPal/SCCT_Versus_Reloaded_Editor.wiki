Geometric Events (GEs) allow Spies to perform special moves and Mercenaries to interact with ladders.

## GE Mode
To add or edit GEs in the editor, enter GE Mode by clicking the GE button in the left toolbar. Exit GE Mode by switching back to Camera Movement mode.

<img width="66" height="196" alt="Geometric Event" src="https://github.com/user-attachments/assets/dd928308-e98d-4434-94a8-73aec979f643"/>

While in GE Mode, Unreal functions are limited; you can only view and edit Geometric Events and move the camera around the map.

## Creating GEs
To add a GE, hold `Shift` and press the key corresponding to the event, then left-click on the edge of a brush or StaticMesh where you want the GE. Wireframe mode makes it easier to place GEs precisely on edges.

| Geometric Event  | Key Shortcut     |
|------------------|------------------|
| Ledge Grab       | `Shift + L`      |
| Hand-over-hand   | `Shift + H`      |
| Pipe             | `Shift + P`      |
| Ladder           | `Shift + E`      |
| Zipline          | `Shift + Z`      |
| Fence            | `Shift + F`      |

## Editing GEs
You can select Geometric Events by clicking on them or dragging a selection box around them; you can edit them by selecting and moving their vertices.

> [!TIP]
> You can toggle the visibility of Geometric Events with the `G` key even if you are not in GE Mode. This is useful for modifying existing GEs. You can select, delete, or duplicate existing GEs, but you cannot add new GEs without entering GE Mode.

## Ledge Grab
Ledge Grab is the GE that allows the Spy to grab and hold onto ledges or climb obstacles, depending on their height. The Spy can move along a ledge, including around corners, pull themselves up to the next horizontal surface, and jump over lower obstacles.

To add a Ledge Grab GE, you must be in GE Mode. Hold `Shift + L` and left-click on the edge where you want the character to grab the StaticMesh or the brush.

<img width="773" height="391" alt="Ledge Grab GE Example" src="https://github.com/user-attachments/assets/3ba0f5ed-95fe-4500-a63e-55d01119078e"/>

### Ledge Grab Measurements

#### Grab Heights
| Measurement | Description |
|-------------|-------------|
| 208 units   | Minimum height for the Spy to grab a ledge from below |
| 320 units   | Maximum ledge height the Spy can grab from a stationary position |
| 448 units   | Maximum ledge height a Spy can grab if running and jumping; the move may be less smooth, so smaller heights are preferable |
| 512 units   | Required height for a coop move; allows two Spies to cooperate to reach a high platform. The second Spy needs an empty space 144 units deep on the platform |

#### Climbable Obstacles and Ledge Surfaces
| Measurement | Description |
|-------------|-------------|
| 115 units   | Minimum height for a climbable obstacle (if less than 115 the Spy will simply jump it) |
| 64 units    | Minimum surface size, from a ledge to a wall, to allow the Spy to pull themselves up and stand on a platform touching a wall |
| 32 units    | Minimum ledge length |

<img width="219" height="355" alt="Minimum Sizes for Ledge Grab GEs" src="https://github.com/user-attachments/assets/06152bde-fb11-40fa-9cd2-24e946d414f8"/>

#### Fence Jump
| Measurement  | Description |
|--------------|-------------|
| 88-128 units | Fence height that allows the Spy to perform the "fence jump" move. Recommended height: 96 units |

<img width="302" height="314" alt="Fence Jump Example" src="https://github.com/user-attachments/assets/5290c21d-a366-47b1-b3f0-e4b4df20daa4"/>

## Hand-over-hand
Hand-over-hand is the GE that allows the Spy to hang onto and move along horizontal pipes.

To add a Hand-over-Hand GE, enter GE Mode, hold `Shift + H`, and left-click on the edge where you want the GE to be placed.

| Measurement | Description |
|------------|-------------|
| 216 units | Minimum clearance required for the Spy to perform a Hand-over-Hand move |

<img width="418" height="426" alt="Hand-over-hand GE Example" src="https://github.com/user-attachments/assets/e8e78083-20a6-4e16-bf77-356dbe6a89c9"/>

## Pipe
The Pipe GE allows the Spy to climb vertical pipes.

To add a Pipe GE, enter GE Mode, hold `Shift + P`, and left-click on the edge where you want the GE to be placed.

Make sure to move the GE vertex of the horizontal segment so it points in the direction the Spy will approach to grab the pipe.

<img width="238" height="383" alt="Pipe GE Example" src="https://github.com/user-attachments/assets/cce1b6b8-c378-48b2-87ad-6cb8fd1fba34"/>

<img width="236" height="196" alt="Pipe GE Example" src="https://github.com/user-attachments/assets/f713af30-17f0-4e4f-bd9d-303df2636b96"/>

<img width="236" height="236" alt="Pipe GE Example" src="https://github.com/user-attachments/assets/b98ef941-62be-4534-821d-65cd67fc516e"/>

### Connecting Hand-over-Hand and Pipe GEs
You can connect horizontal and vertical pipes, as shown in the image. Ensure that vertices are snapped to the same position where a Pipe GE meets a Hand-over-Hand GE.

<img width="406" height="481" alt="Hand-over-Hand GE to Pipe GE Example" src="https://github.com/user-attachments/assets/6a84ea93-f590-417e-b847-11a237f419cb"/>

## Ladder
The Ladder GE allows Spies and Mercenaries to climb ladders.

To add a Ladder GE, enter GE Mode, hold `Shift + E`, and left-click on the edge where you want the GE to be placed.

Spies climb the ladder bars two by two, so the number of bars must be a multiple of 2, with a minimum of 8 bars.

<img width="238" height="484" alt="Ladder GE Example 1" src="https://github.com/user-attachments/assets/7c2538e8-38f2-493a-a24e-ba44bf56bb23"/>

<img width="245" height="360" alt="Ladder GE Example 2" src="https://github.com/user-attachments/assets/1c0b9033-4444-4007-9ebc-ae5766efc9a6"/>

<img width="283" height="300" alt="Ladder GE Example 3" src="https://github.com/user-attachments/assets/9930dab1-a38a-4b14-96e7-fb2e3a27f428"/>

## Zipline
The Zipline GE allows Spies to slide down sloping cables while hanging on.

To add a Zipline GE, enter GE Mode, hold `Shift + Z`, and left-click on the edge where you want the GE to be placed. Place the GE on the upper edge or face of the zipline mesh.

| Measurement | Description |
|-------------|-------------|
| 2 units     | Zipline radius |
| 384 units   | Maximum height from the floor at which a Spy can hang the zipline |
| 198 units   | Minimum clearance needed below the zipline for a Spy to hang |
| 161 units   | Minimum clearance needed below the zipline when the Spy is tucked |

<img width="456" height="465" alt="Zipline GE Example" src="https://github.com/user-attachments/assets/643e348f-a283-470d-91ed-a556b2169653" />

### Connecting Pipe and Zipline GEs
Vertical pipes can be connected to ziplines by snapping vertices at the same position where a Pipe GE meets the Zipline GE.

## Fence
The Fence GE allows Spies to climb across the top of a fence.

### Making a Fence Climbable
Climbable surfaces are defined by a flag in the texture, not by the GE itself.

To set a texture as climbable, right-click on the texture and select `Properties`. Inside the `Echelon` category, set `bClimbable` to `1`. Re-save the texture package.

<img width="682" height="628" alt="Texture Properties" src="https://github.com/user-attachments/assets/20e55894-8454-4516-b751-4c43ff7f6b8c"/>

### Placing a Fence GE
To add a Fence GE, enter GE Mode, hold `Shift + F`, and left-click on the edge at the top of the fence.

<img width="274" height="283" alt="Fence GE Example" src="https://github.com/user-attachments/assets/3dd04ef1-6dc9-4dd2-a282-82bfe9c3eac1"/>

### GE Activation Masks
GE activation masks allow GEs to be enabled or disabled during gameplay. This is used when level geometry changes, such as when an object is destroyed, moved, or becomes climbable later in the match.

To make a GE dynamic, it must be assigned a GE ID. Right-click a GE and hover over `Set GE ID` in the context menu.

<img width="720" height="360" alt="Set GE ID" src="https://github.com/user-attachments/assets/0a824ebb-9d4b-41f3-bf9b-16a86e2b5595"/>

For example, assign ID `1` to the initial set of GEs. When the object is destroyed, those GEs can be disabled and another set of GEs with a different ID (for example `2`) can be enabled instead.

### SGETrigger
`SGETrigger` is an actor that allows GE activation masks to be enabled or disabled during gameplay.

<img width="480" height="456" alt="SGETrigger Properties" src="https://github.com/user-attachments/assets/948dfd1f-f155-4634-a20e-233bd6619506"/>

`bToggle` - Determines how the GE mask behaves when the trigger is activated. If `True`, the trigger toggles the GE mask on or off each time it is triggered. If `False`, the trigger always enables the GE mask when activated.

`GEMask` - The GE activation mask affected by the trigger. This value must match the GE ID assigned using `Set GE ID`. The trigger affects all GEs that use the specified mask.

### Level Properties
You can set which GE mask is active when the level begins.

To access the level properties, press `F6` or right-click an empty space in the map and select `Level Properties` from the context menu.

`GEActivationMask` - Determines which GE mask is active when the level begins. GEs with no ID assigned are always enabled.

<img width="480" height="704" alt="Level Properties" src="https://github.com/user-attachments/assets/400825e9-6c30-43a6-94bb-32c9ce6ff48a"/>