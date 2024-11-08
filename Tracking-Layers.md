VNyan has many layers of animation that are blended and added to your model. From the initial base layer, there are separate layers for each type of tracking (Web Camera, ARKit, Leap Motion, and four VMC layers), the pose system, the animation system, the PoseLayer (used by the Expressive Body Tilt and other plugins), and the Additive Bone Rotation nodes. 

Unless otherwise specified, you should assume that all tracking layers are blended after the base layer. Some exceptions to this are the PoseLayer which applies between tracking and the Additive Bone Rotation nodes, and the Pose and Animation systems which can be set to apply the Leap Motion tracking afterwards.

***

### Base Layer
Allows you to apply a default Arm Angle onto the base layer of your model to position your arms out of T-Pose. Root Rotation will turn the root of your model if you need to adjust your model's default angle.

### Web Camera Tracking
VNyan supports ARKit blendshape and head tracking using your Web Camera. Using this feature for expression trackig requires that your avatar has the 52 ARKit blendshape clips.

Select your camera device to turn tracking on. You can change the camera settings in case a different mode works better for you. These settings are provided from your device itself, so you will only have what is available to your device.

Note that *tongueOut* and *cheekPuff* blendshapes are currently not supported this way.

### ARKit Tracking
VNyan supports ARKit blendshape and head tracking from most popular phone trackers, such as VTube Studio, MeowFace or iFacialMocap. Using this feature for expression tracking requires that your avatar has the 52 ARKit blendshape clips.

Select your tracking method and enter the IP address of your device found within your tracking app. Tracking will start as soon as it is found by VNyan. Connection status is indicated by the coloured dot, which will show red when it is unavailable and green when connected successfully.

### Leap Motion Tracking
VNyan supports hand and arm tracking through Leap Motion. Make sure you have the latest firmware for your device as VNyan requires at least the Gemini version of the Leap Motion Service.

For the best results with Leap Motion, it's recommended that you turn on the Arm Angle Setting to have your arms fall to the sides when tracking is lost - even when using Arm Sway.
- Hand Speed sliders apply a smoothing transition between when tracking is lost and found.
- Mirror Hands reverses the tracking between your left and right arms. Note that this will not be reflected in the Leap Motion nodes nor the builtin hand gesture parameters.

### VMC Layers
VNyan can take in four simultaneous VMC layers that you can use to bring in tracking from external sources.

#### VMC Tracker Mapping
Allows you to bind tracker names received through VMC-protocol to 32 different VNyan Tracker slots. The tracker slots can then be used with Props.

To use this feature your tracker needs to be able to send Tracker transforms through VMC-protocol. The VMC-addresses used are:
- `/VMC/Ext/Tra/Pos`
- `/VMC/Ext/Con/Pos`
- `/VMC/Ext/Hmd/Pos`

To see a list of your tracker names, load up your avatar and connect VMC-tracking. Then open the Monitor-window and scroll to the bottom to find the VMC Tracker list.