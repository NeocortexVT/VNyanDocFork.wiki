VNyan's general settings can be found under `Menu > Settings` in the top right of your VNyan window. In the settings menu, you will find various options to configure your tracking, video and audio settings, service integrations, and more.

## [[Tracking Layers|Tracking Layers]]
VNyan has many layers of animation that are blended and added to your model. From the initial base layer, there are separate layers for each type of tracking (Web Camera, ARKit, Leap Motion, and four VMC layers), the pose system, the animation system, the PoseLayer (used by the Expressive Body Tilt and other plugins), and the Additive Bone Rotation nodes. 

Unless otherwise specified, you should assume that all tracking layers are blended after the base layer. Some exceptions to this are the PoseLayer, which is applied between tracking and the Additive Bone Rotation nodes, as well as the Pose and Animation systems, which can be configured so that Leap Motion tracking is applied afterwards.

Different tracking methods can be mixed to achieve the desired tracking result. However, tracking is applied in order, and tracking values from later tracking layers will overwrite those from earlier layers if applied. **The order, from first to last, that tracking layers are applied is: SteamVR > VMC 1 > VMC 2 > VMC 3 > VMC 4 > ARKit > Web Camera > Leap Motion**. If, for example, you want to use VMC tracking for body movements and iPhone ARKit tracking for facial expressions, then the `Apply` values for body parts under ARKit Tracking should be disabled.

Available tracking layers:

- [[Base Layer|Tracking-Layers#base-layer]]
- [[Web Camera Tracking|Tracking-Layers#web-camera-tracking]]
- [[ARKit Tracking|Tracking-Layers#arkit-tracking]]
- [[Leap Motion Tracking|Tracking-Layers#leap-motion-tracking]]
- [[VMC Layers|Tracking-Layers#vmc-layers]]

***

## [[Tracking Effects|Tracking Effects]]

Tracking Effects are special movement effects added to your model to make it look more alive. VNyan's [[animation nodes|Action-Nodes#animations]] contain options to temporarily disable these effects where they conflict or clash with the animation.

Available Tracking Effects:
- [[Expressive Body Tilt|Tracking-Effects#expressive-body-tilt]]
- [[Breathing Motion|Tracking-Effects#breathing-motion]]
- [[Arm Sway|Tracking-Effects#arm-sway]]

***

## [[Graphics|Graphics]]
Various settings to configure how VNyan is displayed and how it interacts with other graphical software.

Graphics settings options:
- [[Window Size|Graphics#window-size]]
- [[Graphics Settings|Graphics#graphics-settings]]
- [[UI Settings|Graphics#ui-settings]]
- [[Spout2 Sender|Graphics#spout2-sender]]
- [[NDI Sender|Graphics#ndi-sender]]
- [[Virtual Web Camera|Graphics#virtual-web-camera]]

***

## [[Audio|Audio]]
Settings for AudioLink and Lip Sync in VNyan, as well as volume sliders for the program as a whole, the built-in Bonk effect, and the built-in Confetti effect.

Audio settings options:
- [[AudioLink Input|Audio#audiolink-input]]
- [[Lip Sync Input|Audio#lip-sync-input]]

***

## [[Miscellaneous|Miscellaneous]]
- [[Camera Settings|Miscellaneous#camera-settings]]
- [[Position Settings|Miscellaneous#position-settings]]
- [[Springbone Wind Settings|Miscellaneous#springbone-wind-settings]]
- [[Websockets|Miscellaneous#websockets]]
- [[OSC Receiver Port|Miscellaneous#osc-receiver-port]]
- [[Additional Settings|Miscellaneous#additional-settings]]

***

## [[Integrations|Integrations]]
Settings for the various service integrations available for VNyan. To connect to Twitch, Pulsoid and Tiltify, you will first need to click the corresponding login buttons in the top left of VNyan's UI when the top menu is visible. For the other services, login details must be specified in their respective settings menus before pressing the login button.

Integration options:
- [[Twitch|Integrations#twitch]]
- [[Youtube|Integrations#youtube]]; Alternatively, you can use a Video ID. This ID can also be found from the URL: `https://www.youtube.com/watch?v=video_id_is_here`.
- [[Kick|Integrations#kick]]
- [[Tiltify|Integrations#tiltify]]
- [[Chaturbate|Integrations#chaturbate]]
- [[Lovense|Integrations#lovense]]
- [[Fansly|Integrations#fansly]]

**Known Issues:** <br />
For Twtich, Pulsoid and Tiltify, when the login button is clicked, a login page will open, prompting the user to log in. If this page is closed too soon after it is opened, the handler for these services will crash, and these pages cannot be re-opened until VNyan is restarted.