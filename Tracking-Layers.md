VNyan has many layers of animation that are blended and added to your model. From the initial base layer, there are separate layers for each type of tracking (Web Camera, ARKit, Leap Motion, and four VMC layers), the pose system, the animation system, the PoseLayer (used by the Expressive Body Tilt and other plugins), and the Additive Bone Rotation nodes. 

Unless otherwise specified, you should assume that all tracking layers are blended after the base layer. Some exceptions to this are the PoseLayer which applies between tracking and the Additive Bone Rotation nodes, and the Pose and Animation systems which can be set to apply the Leap Motion tracking afterwards.

***

## Base Layer
In the Base Layer window, you can apply a default Arm Angle onto the base layer of your model to position your arms out of T-Pose when no arm-tracking is used. You can also apply a Root Rotation, which will adjust your model's default angle if it is not facing in the desired direction. The Base Layer window also contains the toggle to enable or disable arm tracking during vsf-animations.

## Web Camera Tracking
he Web Camera Tracking window contains the configuration options for tracking through your system's webcam. Select your camera device to turn tracking on. You can change the camera settings in case a different mode works better for you. These settings are provided from your device itself, so you will only have what is available to your device. Running `VNyanCapture.exe`, you can find your device's recommended settings, and see if there are any issues when VNyan is trying to access your webcam. `VNyanCapture.exe` can be found in your VNyan install folder, under `\VNyan_Data\StreamingAssets\Mediapipe\`.

<details>

<summary><b>Click here for a detailed overview of adjustable tracking settings.</b></summary>

| Setting Name | Description |
| --- | --- |
| Use Eye Bones | Use eye bones to map eye tracking. |
| Link Eye Blinks | Force both eyes on your model to blink if one of them blinks. |
| Linked Blink Threshold | Adjust how sensitive Linked Eye Blinks' activation is, for example to allow winking. |
| Mirror Tracking | Inverts left and right during tracking; makes webcam tracking function as a mirror. |
| Convert ARKit Tracking to Simple Blendshapes | ??? |
| Plant Feet | Forces your model's feet to remain planted on the floor. |
| Track Blendshapes | Toggle whether webcam tracking should be used for facial tracking. |
| Track Hands | Enables hand tracking through webcam (Experimental) |
| Movement Range | Caps the overall movement range of your model. |
| Rotation Range | Caps the overall rotation range of your model. |
| Head Tilt Range | Caps the roll of the head rotation. |
| Nod Range | Caps the pitch of the head rotation. |
| Altitude Range | Caps how much your model can move up and down. |
| Depth Range | Caps how much your model can move forwards and backwards. |
| Pelvis Stiffness | Adjusts rotation of the hip bone. ??? |
| Maintain Hip Position | Adjusts movement of the hip bone. |
| Tracking Smoothing | Applies smoothing to reduce jitter in tracking data. |
| Body Smoothing | ??? |
| Blendshape Smoothing | ??? |
| Jitter Removal | Reduces jitter in model movement. **not recommended**. |
| Hand Offset X/Y/Z | Offset the standard hand position of the model. |
| Apply <bone> | Adjust how much webcam tracking contributes to specific bone movements. |
| Locomotion | ??? |
| Gaze Strength | ??? |

</details>

**VNyan supports ARKit blendshape and head tracking using your Web Camera.** Using this feature for expression tracking requires that your avatar has all 52 ARKit blendshape clips???. Note that *tongueOut* and *cheekPuff* blendshapes are currently not supported this way.

Under Blendshape Adjustment you can modify the weights and transformation curves of tracking values to blendshape values for tracking blendshapes. Transformation curves can be adjusted by dragging the purple squares around. Right-clicking adds or removes adjustable points on the curve. **Note that these values do not affect the ARKit tracking described below.**

Eye movements and blinks can be calibrated under Calibrate Eyes and Blinks. A window will pop up instructing you to look in specific directions before pressing a key to continue. Note that in order to cancel out of the calibration, you will have to close VNyan.


## ARKit Tracking
VNyan supports ARKit blendshape and head tracking from most popular phone trackers, such as VTube Studio, MeowFace or iFacialMocap. Using this feature for expression tracking requires that your avatar has the 52 ARKit blendshape clips. Select your tracking method and enter the IP address of your device found within your tracking app. Tracking will start as soon as it is found by VNyan. Connection status is indicated by the coloured dot, which will show red when it is unavailable and green when connected successfully. Make sure to configure your firewall to give VNyan access to the internet.

<details>

<summary>Click here for a detailed overview of adjustable tracking settings.</summary>

| Setting Name | Description |
| --- | --- |
| Use Eye Bones | Use eye bones to map eye tracking. |
| Linked Eye Blinks | Force both eyes on your model to blink if one of them blinks. |
| Linked Blink Threshold | Adjust how sensitive Linked Eye Blinks' activation is, for example to allow winking. |
| Mirror Tracking | Inverts left and right during tracking; makes ARKit tracking function as a mirror. |
| Convert ARKit Tracking to Simple Blendshapes | ??? |
| Plant Feet | Forces your model's feet to remain planted on the floor. |
| Track Blendshapes | Toggle whether webcam tracking should be used for facial tracking. |
| Movement Range | Caps the overall movement range of your model. |
| Rotation Range | Caps the overall rotation range of your model. |
| Head Tilt Range | Caps the roll of the head rotation. |
| Nod Range | Caps the pitch of the head rotation. |
| Altitude Range | Caps how much your model can move up and down. |
| Depth Range | Caps how much your model can move forwards and backwards. |
| Pelvis Stiffness | Adjusts rotation of the hip bone. ??? |
| Maintain Hip Position | Adjusts movement of the hip bone. |
| Smoothing | ??? |
| Jitter Removal | Reduces jitter in model movement. **not recommended**. |
| Apply <bone> | Adjust how much ARKit tracking contributes to specific bone movements. |
| Locomotion | ??? |
| Gaze Strength | ??? |

</details>

Under Blendshape Adjustment you can modify the weights and transformation curves of ARKit blendshapes as read by your ARKit tracking software. Transformation curves can be adjusted by dragging the purple squares around. Right-clicking adds or removes adjustable points on the curve. **Note that these values do not affect the ARKit webcam tracking described above.**

Eye movements and blinks can be calibrated under Calibrate Eyes and Blinks. A window will pop up instructing you to look in specific directions before pressing a key to continue. Note that in order to cancel out of the calibration, you will have to close VNyan.

## Leap Motion Tracking
VNyan supports hand and arm tracking through Leap Motion. Make sure you have the latest firmware for your device as VNyan requires at least the Gemini version of the Leap Motion Service.

For the best results with Leap Motion, it's recommended that you turn on the Arm Angle Setting to have your arms fall to the sides when tracking is lost - even when using Arm Sway.
- Hand Speed sliders apply a smoothing transition between when tracking is lost and found.
- Mirror Hands reverses the tracking between your left and right arms. Note that this will not be reflected in the Leap Motion nodes nor the builtin hand gesture parameters.

<details>

<summary>Click here for a detailed overview of adjustable Leap Motion settings.</summary>

| Setting Name | Description |
| --- | --- |
| Tracker Position | Indicate where the Leap Motion tracker is located. |
| Show Device | Shows a digital version of your Leap Motion tracker in front of your model to compare assumed placement and real placement. |
| Position <Dimension> | Adjust where Leap Motion is relative to your model. |
| Hand Distance | Indicate how far from your tracker your hands are located. |
| Scale | ??? |
| Rotation X/Y/Z | ??? |
| Track Blendshapes | Toggle whether webcam tracking should be used for facial tracking. |
| Hand Down Speed | Adjust how fast your model's hands move when tracking is lost. |
| Hand Up Speed | Adjust how fast your model's hands move when tracking is found. |
| Mirror Hands | Swap how your hands are mapped to your model; makes Leap Motion tracking function as a mirror. |
| Tracking Mode | Select whether Leap Motion should track your hole arms, only hand and finger movements, or only finger movements. |

</details>

## VMC Layers

# May need updating/expansion!

Virtual Motion Capture-protocol is supoorted in VNyan. You can use up to four simultaneous VMC layers that you can use to bring in tracking from external sources.

### VMC Tracker Mapping
Allows you to bind tracker names received through VMC-protocol to 32 different VNyan Tracker slots. The tracker slots can then be used with Props.

To use this feature your tracker needs to be able to send Tracker transforms through VMC-protocol. The VMC-addresses used are:
- `/VMC/Ext/Tra/Pos`
- `/VMC/Ext/Con/Pos`
- `/VMC/Ext/Hmd/Pos`

To see a list of your tracker names, load up your avatar and connect VMC-tracking. Then open the Monitor-window and scroll to the bottom to find the VMC Tracker list.