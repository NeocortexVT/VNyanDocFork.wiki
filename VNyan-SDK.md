The VNyan SDK is used to turn your Unity projects into assets for VNyan. With the SDK, you can create props, worlds, plugins, and more. The VNyan SDK can also be used to convert VRM avatars to vsfavatar files. The VNyan SDK furthermore contains components needed for certain assets, and special components that give you additional control over your assets while using VNyan.

You can find the VNyan SDK under downloads on our [[Itch page|https://suvidriel.itch.io/vnyan]]. Once downloaded and extracted, you can add the SDK to your unity project by importing the .unitypackage file. When using the VNyan SDK, it is recommended to work in Unity version: **[Unity 2020.3.48](https://unity.com/releases/editor/whats-new/2020.3.48)** with **[UniVRM 0.104](https://github.com/vrm-c/UniVRM/releases/tag/v0.104.0)**. Issues may arise when the VNyan SDK is used with other versions of Unity or uniVRM. 

## VNyan Components
The following is an overview of all of the VNyan SDK's custom components and their variables.

### Anim Param Link
Used to link VNyan parameters to the float parameters of an animator. You can use these parameters to control blendtrees.
| Name | Type | Description |
| --- | --- | --- |
| VNyan Parameter Name | String | The name of the parameter in VNyan that should be linked with the animator. | 
| Animator Parameter Name | String | The name of the parameter in the animator that should be linked with the given VNyan parameter. | 
| Animator | Animator|  The animator object that needs to be controlled with the given VNyan parameter. | 
| Update Mode | - | Indicate at which events the Animator Parameter value should be updated. This setting has three options: <ul><li>**Every Frame** - The Animator parameter is updated every frame (default).</li><li>**On Enable** - Update the Animoator Parameter when the animation is triggered.</li><li>**On Awake** - Update the Animator Parameter only when the animated object is first loaded in.</li></ul> | 


### Avatar Bone Follower
Used to link GameObject to specific bone of the loaded avatar

### Avatar Object Follower
Links the GameObject's transform to a specific GameObject found inside the loaded Avatar

### Avatar Transform Link
Links the loaded avatar to the position and/or rotation of the GameObject. This can be used to create animations that move around the avatar

### Blendshape Param Link
Sets specific mesh blendshape value based on a parameter. This can be used to control blendshapes of non-Avatar meshes

### Call VNyan Trigger
Calls a Trigger-callback node in VNyan's Node Graph

### Camera Look At
Orients the GameObject to always look at the camera

### Droppable Object
Include this script on your game object to export the prop as a droppable object (with the extension `.vndrop`). You can set a separate game object to render on collision, allowing you to set up particle effects. You can also set whether the object should be sticky and whether they will destroy when colliding with your avatar or another object.

The script expects a Rigidbody applied to the game object to work. If you want the object to collide with your avatar or other objects, you must also add a collider (either a Box or Capsule collider). The collider will need you to set a Physic Material as well. If you want audio to play upon collision, you can add an Audio Source.

Droppable objects can collide with each other, meaning that they can pile up on top of each other over time. When making a droppable object, don't include other conflicting scripts on the object (like the Throwable Object script), otherwise collision with other dropped items might not function properly.

### Edible Item
Include this script in your GameObject when making Edible Items

### Injected Anim
Used to create vnanim-files. Place this inside an empty GameObject and link a Unity Humanoid anim-file

### Orientation Trigger
Triggers Unity Events based on GameObject's orientation in world space

### Particle Object
Used with destruction particles linked to Throwable Items

### Proximity Trigger
Triggers Unity Events based on GameObject's proximity to loaded Avatar's bone

### Set Browser Content

### Set Browser URL

### Set Layer

### Set Parameter

### Set Shader Float From Param

### Set Text Value

### Set Transform From Param

### Throwable Object


### UI Browser

### VNyan Camera

### World

### World Lightmap Settings

## Other Whitelisted Components
- uWindowCapture
- Cinemachine
- Embedded Browser
- VSFavatar

### VSeeFace SDK
[VSeeFace SDK](https://github.com/emilianavt/VSeeFaceSDK) can be used with VNyan for both avatars and other assets. If the avatar model is only to be used in VNyan then **[Unity 2020.3.48](https://unity.com/releases/editor/whats-new/2020.3.48)** and **[UniVRM 0.104](https://github.com/vrm-c/UniVRM/releases/tag/v0.104.0)** should be used. However, if the model is also required to work with VSeeFace, then it's recommended to use **Unity 2019.4.31** and **[UniVRM 0.89](https://github.com/vrm-c/UniVRM/releases/tag/v0.89.0)**

If you require any VNyan SDK components to work on a vsfavatar, you can add them to the whitelist export in `AvatarCheck.cs` (found [here in the VSF SDK](https://github.com/emilianavt/VSeeFaceSDK/blob/master/VSF%20SDK/AvatarCheck.cs)). Or disable this check from the vsfavatar export completely. Likely the model will not work in VSeeFace anymore, but should load without issue in VNyan.