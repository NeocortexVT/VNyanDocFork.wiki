Callback nodes listen for specific events (e.g. hotkey pressed, Twitch redeems, application start, etc.). For each occurrence of the event, callback nodes send a trigger signal to all nodes connected via its  (yellow) Call socket. Callback nodes may also have (red) Output Value Sockets. They do not have (teal) Listen sockets to receive a signal from other nodes (but see [[Timers|Callback-Nodes#timer]] and [[Triggers|Callback-Nodes#trigger]]). Different Callback nodes listen for events from VNyan internally, from your system, or even from places like your Twitch or YouTube streams.

Types of Callback nodes:
- [[Local Callbacks|Callback-Nodes#local-callbacks]]
- [[Twitch Callbacks|Callback-Nodes#twitch-callbacks]]
- [[Youtube Callbacks|Callback-Nodes#youtube-callbacks]]
- [[Kick Callbacks|Callback-Nodes#kick-callbacks]]
- [[Chaturbate Callbacks|Callback-Nodes#chaturbate-callbacks]]
- [[Other Callbacks|Callback-Nodes#other-callbacks]]

### Input and Output:
- **M** - Manual input
- **T** - Trigger output\*
- **S** - Socket input/output\*\*
<br />\*Callback Nodes exclusively have _one_ Call Socket that signals if the the Callback Node was activated or not. Trigger output will not be described in the overviews below.
<br />\*\*Callback Nodes do not have Input Socket Values, and so **S** will exclusively refer to Socket Output.

For more details on node input and output, see [[Input and Output methods|Node-Graphs#input-and-output-methods]]

# Local Callbacks
Local callbacks are callbacks originating from your own system, like hotkeys, your motion tracking system, or VNyan's trigger system.

## Hotkey
Sends a trigger when the specified hotkey is pressed.

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Set Hotkey | M | Hotkey | Click the button and press the key (combination) you want to set as hotkey. The node accepts most keyboard inputs except for TAB, Caps Lock, or punctuations like the semi-colon, period, etc. CTRL, ALT and SHIFT can be used as modifiers with other keys. |

**Note**

Running any application as Administrator in Windows can prevent hotkeys from being sent to the application.
<br /><br />

## Timer
Sends a trigger signal when a timer of the specified name runs out. Timers are started with the [[Start Timer|Action-Nodes#start-timer]] node. Timer nodes can be triggered by timers started on other graphs (see noted below).

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Timer Name | M | String | Name of the timer to to listen to as specified by a [Start Timer](./Action-Nodes#start-timer)  node. |

**Builtin Parameters**
| Name | Description |
| --- | --- |
| {*timer_name*} | A parameter that contains the named timer's value. The timer value can be read with a [Set Parameter](./Action-Nodes#set-param) node, where the Parameter value is set to {*timer_name*} (including curly brackets, replace *timer_name* with the name of your timer). |

**Note**

If there are multiple Timer callback nodes listening for the same timer, the nodes will trigger in the order that they were created. Whenever VNyan is opened, Timer node creation order is generally dictated by Graph order, so if you are using the same timer for multiple graphs, then these graphs should activate in order left to right.

In cases where two differently named Timer callback nodes are either wired into the same Action or Gateway node, two Timer nodes listen for the same timer, or multiple Timer nodes trigger nodes that would overwrite each other (for example multiple Bone Rotation nodes), the *Timer that is created first in memory takes priority*. Order of execution is based on first the order that timers are wired, then on graph order. What matters is when the Timer is named and put into memory.
<br /><br />

## Trigger
Sends a trigger signal when a [[Call Trigger|Action-Nodes#call-trigger]] node is activated.

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Trigger Name | M | String | The name of the Trigger that a [Call Trigger](./Action-Nodes#call-trigger) node can call out to. |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Value 1 | S | Int | An integer value provided by the Call Trigger. |
| Value 2 | S | Int | An integer value provided by the Call Trigger. | 
| Value 3 | S | Int | An integer value provided by the Call Trigger. |
| Text 1 | S | String | A string value provided by the Call Trigger. |
| Text 2 | S | String | A string value provided by the Call Trigger. |
| Text 3 | S | String | A string value provided by the Call Trigger. |

**Note**

[[Plugins|Plugins]] can use trigger signals to interact with VNyan's node graph system. Plugins can also use the Trigger node output values to send values to the node graph, which can then be forwarded by the Trigger node's Output Value Sockets.
<br /><br />

## Application Start
Sends a trigger signal when the application starts. This node can be used to automatically load in your avatar, set certain Blendshapes and parameters, spawn in props and custom objects, etc, on application start.

This node has no input our output values.
<br /><br />

## Avatar Loaded
Sends a trigger signal whenever an avatar is successfully loaded in.

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Avatar | S | String | The file name of the avatar that was loaded in. This can be used to trigger specific effects based on which avatar was loaded in, for example using the [Case](./Gateway_nodes#Case) node. |
<br />

## World Loaded
Sends a trigger signal whenever a world is successfully loaded in.

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| World | S | String | The file name of the world that was loaded in. This can be used to trigger specific effects based on which world was loaded in, for example using the [Case](./Gateway_nodes#Case) node. |
<br />

## Collision
Sends a trigger signal whenever a specified type collision occurs.

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- 
| Collision Type | M | Dropdown | Which type of collision the node listens for. The node can listen for the following types of collisions: <ul><li>**Throwable** - When a [throwable item](./Action-Nodes#throw-item) collides with another object. </li><li> **Dropable** - When a [droppable item](./Action-Nodes#drop-item) collides with another object. </li><li>**Food** - When an [edible item](./Action-Nodes#food) collides with another object.</li><li>**Ground** - When an object collides with the ground.</li><li>**Liquid** - When VNyan's [water](./Action-Nodes#water) collides with an object. </li><li>**Slime** - When VNyan's [slime](./Action-Nodes#slime) collides with an object.</li><li>**Bubble** - When one of VNyan's [bubbles](./Action-Nodes#bubble) collides with an object. </li><ul> |
| Item Tag Filter | M | String | Filter to only send trigger signals if the colliding items have the specified Item Tag. Item Tags are assigned to items then their item spawn-node (e.g. [throw item](./Action-Nodes#throw-item) node) has an Item Tag value specified. If left empty, the Collision node will trigger on every item of the selected type. |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Collision Type | S | String | A string containing the name of the collision type that activated the node. |
| Item Tag Filter | S | String | A string containing the name of the Item Tag Filter that was specified for the Collision node. |
<br />

## CObject Collision
Sends a trigger signal when custom objects collide against another object.

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Collision Type | M | - | Collision event type to listen to: <ul><li>**Collision Enter** - ???</li><li>**Trigger Enter** - ???</li><ul> |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| CObjectID | S | String | The ID of the custom object |
| Collision GameObject | S | String | The name of the object that the custom object collided with. |
| Collision Tag or ID | S | String | The tag or ID of the object that the custom object collided with. |


**Builtin  Parameters:**
| Name | Description |
| --- | --- |
| \<message> | See *CObjectID* Output Value |
| \<message2> | See *Collision GameObject* Output Value |
| \<message3> | See *Collision Tag or ID* Output Value |
<br />

## Leap Motion Status
Sends a trigger signal at the moment that the Leap Motion tracking status of either the left or right hand changes.

**Note**

If the Mirror Hands setting is enabled in your Leap Motion Tracking settings, this will not be reflected by the **Hand** setting and you will find that the node will trigger for the opposite hands. In those cases, flip the Left/Right setting around. ???Does this mean that the left hand setting sends a trigger signal when the IRL right hand tracking status changes???

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Hand | M | - | Set the hand for which the tracking status should be monitored. |
| Tracking Status | M | - | Set whether to send a trigger signal to when the tracking status is first Detected or Lost. |
<br />

## VMC Status
Sends a trigger signal at the moment that the VMC tracking status of a specified VMC Layer changes.

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| VMC Layer | M | - | Select the VMC layer for which the tracking status should be monitored. |
| Tracking Status | M | - | Select whether to send a trigger signal then the tracking status first switches to 'connected' or 'disconnected'. |
***

# Twitch Callbacks

Twitch callbacks use the EventSub API and require authentication with Twitch. You must click Login Twitch in the UI and authenticate VNyan before these will work. See the [[Integrations page|Integrations]] for more information on enabling Twitch integration. 

## Channel Points
Triggers on Twitch Channel Point redeem. Make sure to first create a redeem in Twitch's channel points page.

**Builtin Parameters**
- *[message]* - Contains redeem message converted to number
- *&lt;username&gt;* - Contains user's Twitch display name
- *&lt;message&gt;* - Contains text passed along with redeem
- *&lt;message2&gt;* - Contains channel point redeem's name

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Redeem Name | M | String | Case-sensitive name of the channel point redeem |

## Bits
Triggers on bits received. Built-in parameter *[message]* contains amount of bits.

**Builtin Parameters**
- *[message]* - Contains amount of bits
- *&lt;username&gt;* - Contains user's Twitch display name
- *&lt;message&gt;* - Contains chat message

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Min Bits | M | Int | Minimum amount of bits to trigger |
| Max Bits | M | Int | Maximum amount of bits to trigger |

## Subscriptions
Triggers once per subscription.

**Builtin Parameters**
- *&lt;username&gt;* - Contains user's Twitch display name

## Follows
Triggers on new follow.

**Builtin Parameters**
- *&lt;username&gt;* - Contains user's Twitch display name

## Raids
Triggers on incoming raids.

**Builtin Parameters**
- *&lt;username&gt;* - Contains user's Twitch display name

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Min Raiders | M | Int | Minimum amount of raiders to trigger |
| Max Raiders | M | Int | Maximum amount of raiders to trigger |

## Hype Train
Triggers on Hype Train status change.

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Train Status | M | - | Status of hype train to trigger. |

## Commands
Triggers on chat commands starting with !-character.

**Builtin Parameters**
- *&lt;username&gt;* - Contains user's Twitch display name

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Command | M | - | Command to trigger |
| Userlevel | M | - | Userlevel required to trigger |
| Allowed username | M | String | Only allow specific username to trigger |
| Excluded username | M | String | Exclude specific username from triggering |

## Chat message
Triggers on every chat message

**Builtin Parameters**
- *&lt;username&gt;* - Contains user's Twitch display name
- *&lt;message&gt;* - Contains the chat message

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Userlevel | M | - | Userlevel required to trigger |
| Allowed username | M | String | Only allow specific username to trigger |
| Excluded username | M | String | Exclude specific username from triggering |

## Ad Break
Triggered when an ad starts playing

**Builtin Parameters**
- *\[message]* - Length of the ad break in seconds

# Youtube Callbacks
## Youtube Command

## Youtube Chat

## Youtube Super Chat

## Youtube Sticker

## Youtube New Member

# Kick Callbacks
## Kick Command

## Kick Chat

## Kick Sub

# Chaturbate Callbacks
Chaturbate requires authentication via a Token URL. To login to Chaturbate, go to VNyan's `Settings > Chaturbate` and click "Generate Auth Token". Copy and paste the whole Token URL into the field.

## Chaturbate Chat
Triggers whenever a message is typed to Chaturbate Chat.

**Builtin Parameters**
- *\<username>* - Author of the message
- *\<message>* - Chat message

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Allowed username | M | String | Exaxt username required to trigger |
| Userlevel | M | - | Userlevel required to trigger |

## Chaturbate Tips
Triggered when Chaturbate tips are received

**Builtin Parameters**
- *\[message]* - Contains amount of tokens
- *\<username>* - Contains user's name
- *\<message>* - Contains message passed along with tips

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Min Tokens | M | - | Minimum tokens to trigger |
| Max Tokens | M | - | Maximum tokens to trigger |

## Chaturbate Follow
Triggers on new Chaturbate follow

**Builtin Parameters**
- *\<username>* - Contains follower's username

## Chaturbate Fanclub
Triggers when user joins Chaturbate fanclub

**Builtin Parameters**
- *\<username>* - Contains fanclup member's username

# Other Callbacks
## WebSocket
[[https://github.com/Suvidriel/VNyanDoc/blob/main/images/nodes/node_websocket.png|alt=WebsocketNode]]

Triggers on WebSocket Command. To use this node, you will need to activate the WebSockets Receiver under `Settings > Misc > WebSockets`. 

**Builtin Parameters**
- *[message]* - Contains the text after the command text, converted to a number.

**Note**

If **Command Text** is empty, then the node will trigger on *all* WebSocket messages received. This makes it possible to read the *[message]* parameter, which can open up other uses of WebSockets besides single text commands.
**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Command Text | M | String | Node will trigger if received command equals the text |
