Static Meshes are 3D models typically created in external modeling applications such as 3ds Max or Blender, and then imported into the Unreal Editor. They are stored in video memory, making them very efficient and allowing them to be moved, rotated, and scaled while supporting more complex geometry than other types of objects.

## Static Mesh Browser
The **Static Mesh Browser** allows you to import Static Meshes using the ASCII Scene Export (ASE) format. You can also export an imported mesh by selecting it in a package and choosing `Export ASE`.  

<img width="640" height="524" alt="Static Mesh Browser" src="https://github.com/user-attachments/assets/0395a918-a910-4b47-a2ac-3ff816c6fc98"/>


ASE is an older standard, so some software like Blender does not provide ASE export by default. A Blender addon is available to export Static Meshes to ASE format [here](https://github.com/DarklightGames/io_scene_ase). Newer versions of 3ds Max still support exporting to ASE.


## Convert to Static Mesh
`Convert to Static Mesh` allows you to turn additive BSP geometry into Static Meshes. Subtractive brushes cannot be converted. You can also combine multiple selected Static Meshes into a single mesh if desired.

<img width="466" height="682" alt="Convert to Static Mesh" src="https://github.com/user-attachments/assets/eaf6e8b7-f50d-4270-ac5f-fde6b474c3b9"/>

- Select one or more brushes or Static Meshes in your map.  
- Right-click a selected item, hover over `Convert`, and choose `To Static Mesh`.  
- The **Convert to Static Mesh** dialog will appear.

<img width="458" height="394" alt="Convert to Static Mesh Options" src="https://github.com/user-attachments/assets/0a6b02f8-3c1c-4be6-bf9a-94abb58abc2f"/>

**New Static Mesh**
| Field     | Description                                                                        |
|-----------|------------------------------------------------------------------------------------|
| `Package` | Enter the package where the new Static Mesh will be saved.                         |
| `Group`   | Optional group name. Leave blank if you don’t want to assign a group.              |
| `Name`    | Name for the new Static Mesh. Must be unique across objects, packages, and groups. |

**Prefab**
| Option                        | Description                                                                                                                                                         |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Create Prefab for Selection` | Creates a Prefab from the selected objects, allowing you to undo the operation later. You must also provide a unique `Package`, `Group`, and `Name` for the Prefab. |

**Collision Objects**
| Option                                              | Description                                                                                                                                       |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `Group collision objects from selection`            | Groups all collision objects from the selected meshes into a single Collision Object. Avoid self-intersecting meshes to prevent collision issues. |
| `Set 1 selected actor as the collision object`      | Choose one mesh to act as the collision object. Other meshes are ignored.                                                                         |
| `Set 1st face of selection as the collision object` | Uses the first selected face as the collision object.                                                                                             |
| `Set grouped bounding box as the collision object`  | Uses a bounding box covering all selected meshes as the collision object.                                                                         |
| `No collision object`                               | Uses all meshes as collision, which is worse for performance.                                                                                     |

> [!TIP]
> You may sometimes want to keep geometry as BSP, as it allows for superior lightmaps compared to Static Mesh vertex lighting.

## Select Static Meshes
From the top menu, go to `Edit` and choose `Select Static Meshes...` to open a dialog listing all Static Meshes in your map.

<img width="314" height="458" alt="Edit Menu" src="https://github.com/user-attachments/assets/4b9dec8e-74b4-4a88-9def-96e4b3352876"/>

You can search by the mesh name to find specific instances. The search bar filters by Static Mesh names.

<img width="626" height="636" alt="Select Static Meshes" src="https://github.com/user-attachments/assets/97b18873-fca5-42db-abec-f7af42777fad"/>
