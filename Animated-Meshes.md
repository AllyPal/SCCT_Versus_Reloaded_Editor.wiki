`SAnimatedMesh` is an actor used to play animations on a mesh. Unfortunately, Ubisoft did not include the Animation Browser in the release version of UnrealEd, which limits the ability to import or manage new animations.

However, you can reuse animated meshes that already exist in Ubisoft's packages or maps. This section explains how to work with those existing assets.

<img width="480" height="536" alt="SAnimatedMesh Properties" src="https://github.com/user-attachments/assets/7aa3b73e-4204-4c4d-ad22-c09abe4f51b2"/>

| Property                   | Description                                                                                           |
|----------------------------|-------------------------------------------------------------------------------------------------------|
| `ActorsToAttach`           | Specifies any actors that should be attached to this animated mesh.                                  |
| `Animations`               | List of animation names that the mesh will play.                                                      |
| `bAutoStart`               | If `True`, the animation sequence starts automatically when the level begins.                        |
| `bChainedAnims`            | If `True`, animations in the `Animations` array will play sequentially.                               |
| `LoopStatus_0forInfinite`  | Array corresponding to the `Animations` array. `0` loops the animation indefinitely, `1` plays once. |


