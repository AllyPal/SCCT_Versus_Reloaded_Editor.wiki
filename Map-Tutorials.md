This game includes a tutorial system used in **Visit a Map** that guides players through your level while displaying helpful tips along the way. The system works by placing a path for the player to follow and defining areas where tutorial messages appear on the HUD.

## SHelpPath
`SHelpPath` defines the visual path that guides the player through your map during a tutorial. This actor only appears when the level is played in **Visit a Map** under the **Tutorials** section.

After adding the actor to your level, it will initially appear using `DT_Sprite`. To display it as a Static Mesh instead, open the actor's properties and go to the `Display` category. Change `DrawType` from `DT_Sprite` to `DT_StaticMesh`, then assign a `StaticMesh` in the same category.

There is no additional configuration required. Simply place `SHelpPath` actors along the route you want the player to follow to form the tutorial path. These are typically used to create a visible path across the floor, with smaller markers placed at locations where tutorial tips will appear.

## SZoneTips
`SZoneTips` is the actor responsible for displaying tutorial messages on the HUD. Like `SHelpPath`, it only appears when the level is played in **Visit a Map** under the **Tutorials** section.

By default, this actor uses `DT_None` as its `DrawType`, which makes it invisible in the editor. To make it easier to select and position, change the `DrawType` to `DT_Sprite` in the `Display` category. 

> [!TIP] 
> If you've added an `SZoneTips` actor to your level and can't find it after deselecting it (since it is invisible by default), you can use the `Search for Actors` button in the top toolbar. This opens a window where you can locate and reselect the `SZoneTips` actor.

Since the sprite should not appear in-game, open the `Advanced` category and set `bHidden=True`. This keeps the actor visible in the editor while preventing it from appearing during gameplay.

<img width="480" height="520" alt="image" src="https://github.com/user-attachments/assets/3ed855ed-3518-4861-bf5d-ea29c3fdf221" />


| Property                  | Description                                                                                                                     |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `bShowOnlyWithIngameHelp` | Set this to `True`. This ensures the actor only appears during **Visit a Map** tutorials and not during normal multiplayer matches. |
| `bStayPermanently`        | Set this to `False` so the actor is only active during tutorial mode.                                                           |
| `sMessage_ATT`            | The tutorial message displayed to Spies.                                                                                        |
| `sMessage_DEF`            | The tutorial message displayed to Mercenaries.                                                                                  |

In most cases you can use the same message for both teams. Ubisoft generally designed **Visit a Map** tutorials with the Spy perspective in mind, since both teams share the same tutorial path.

> [!TIP]
> To visualize the collision radius and height of an `SZoneTips` trigger, right-click in the viewport, hover over `Actors`, and enable `Radii View`.
>
> When an `SZoneTips` actor is selected, its collision will appear as a red outline.
>
> If needed, you can adjust the size of this trigger by modifying `CollisionRadius` and `CollisionHeight` in the `Collision` category.
>
> <img width="392" height="160" alt="Radii View" src="https://github.com/user-attachments/assets/bbf51301-dd15-45be-96fa-ff3c9cc3dd58"/>

> [!NOTE]
> `sMessage_ATT` and `sMessage_DEF` are arrays with two elements (`[0]` and `[1]`). The game concatenates them with a space when displaying the message. In practice, you can place your entire message in `[0]` and leave `[1]` empty, since the text length is not limited.

## SEndZoneTip
This is an actor you will likely never need to use. It behaves similarly to `SZoneTips`. The actor starts invisible, so you may want to set its `DrawType=DT_Sprite` in order to see and select it in the editor. As with `SZoneTips`, set `bHidden=True` in the `Advanced` category to keep the sprite visible in the editor but hidden during gameplay.

<img width="480" height="428" alt="SEndZoneTip Properties" src="https://github.com/user-attachments/assets/a07e9a81-a377-47ca-82e7-f7a9f6798eeb"/>

| Property       | Description                                                                                         |
|----------------|-----------------------------------------------------------------------------------------------------|
| `EndGameDelay` | When a player enters the actor's collision radius, the game will end after this delay (in seconds). |

Like `SZoneTips`, this actor also includes properties for tutorial messages (`sMessage_ATT` and `sMessage_DEF`) and visibility settings such as `bShowOnlyWithIngameHelp` and `bStayPermanently`. In practice, assigning a message is not recommended, since the game ends shortly after the actor is triggered.

Ubisoft used this actor in their tutorial maps to automatically end the session without requiring the player to complete an objective. It is unlikely to be useful in a typical multiplayer map, but is included here for completeness.