Callback nodes listen for specific events (e.g. hotkey pressed, Twitch redeems, application start, etc.). For each occurrence of the event, callback nodes send a trigger signal to all nodes connected via its  (yellow) Call socket. Callback nodes may also have (red) Output Value Sockets. They do not have (teal) Listen sockets to receive a signal from other nodes (but see [[Timers|Callback-Nodes#timer]] and [[Triggers|Callback-Nodes#trigger]]). Different Callback nodes listen for events from VNyan internally, from your system, or even from places like your Twitch or YouTube streams.

Callback nodes have the following (manual) input options: 
| Name | Description |
| --- | --- |
| Input Field | The most flexible and most common of the different input methods. Depending on the context, can either take any numerical or any text input. Many Input Fields also allow you to specify a parameter as input ([see below](./Node-Graphs#Parameters)) |
| Dropdown | A dropdown menu with predetermined options. |
| Slider | A slider used for numerical input that must fall within a predefined range. Often accompanied with an Input Field to easily set precise values. |
| Checkbox | A checkbox to turn a specific option on or off. Values are a boolean True or False. |

**Callback nodes do not have Input Value Sockets.**

Callback nodes also have two different forms of output:
| Name | Description |
| --- | --- |
| Trigger Output* | Output from a node that sends a trigger signal to activate another node. This signal is sent through yellow Call Sockets described above. In particular, some [Gateway Nodes](./Gateway-Nodes) can send several different Trigger Outputs depending on certain conditions. Trigger outputs do not forward any values into the next node. |
| Socket | A red Output Value Socket described above. These sockets can be used to feed values directly to other nodes. To be able to to connect an output socket, its value type must match that of the input socket. If types do not match, [Value nodes](./Value-Nodes) can be used to convert them first. Output Value Sockets do not send a trigger signal, and so cannot be used to trigger other nodes. |

**\* Callback Nodes are limited to _one_ Trigger Output, i.e. one Call Socket.**

Types of Callback nodes:
- [[Local Callbacks|Callback-Nodes#local-callbacks]]
- [[Twitch Callbacks|Callback-Nodes#twitch-callbacks]]
- [[Youtube Callbacks|Callback-Nodes#youtube-callbacks]]
- [[Kick Callbacks|Callback-Nodes#kick-callbacks]]
- [[Chaturbate Callbacks|Callback-Nodes#chaturbate-callbacks]]
- [[Other Callbacks|Callback-Nodes#other-callbacks]]

# Local Callbacks
Local callbacks are callbacks originating from your own system, like hotkeys, your motion tracking system, or VNyan's trigger system.

## Hotkey
Sends a trigger when the specified hotkey is pressed.

**Input Values:**
| Name | Type | Description |
| --- | --- | --- |
| Set Hotkey | Hotkey | Click the button and press the key (combination) you want to set as hotkey. The node accepts most keyboard inputs except for TAB, Caps Lock, or punctuations like the semi-colon, period, etc. CTRL, ALT and SHIFT can be used as modifiers with other keys. |

**Note**

Running any application as Administrator in Windows can prevent hotkeys from being sent to the application.
<br /><br />

## Timer
Sends a trigger signal when a timer of the specified name runs out. Timers are started with the [[Start Timer|Action-Nodes#start-timer]] node. Timer nodes can be triggered by timers started on other graphs (see noted below).

**Input Values:**
| Name | Type | Description |
| --- | --- | ---|
| Timer Name | String | Name of the timer to to listen to as specified by a [Start Timer](./Action-Nodes#start-timer)  node. |

**Builtin Parameters**
| Name | Description |
| --- | --- |
| {*timer_name*} | A parameter that contains the named timer's value. The timer value can be read with a [Set Parameter](./Action-Nodes#set-param) node, where the Parameter value is set to {*timer_name*} (including curly brackets, replace *timer_name* with the name of your timer). |

**Note**

If there are multiple Timer callback nodes listening for the same timer, the nodes will trigger in the order that they were created. Whenever VNyan is opened, Timer node creation order is generally dictated by Graph order, so if you are using the same timer for multiple graphs, then these graphs should activate in order left to right.

In cases where two differently named Timer callback nodes are either wired into the same Action or Gateway node, two Timer nodes listen for the same timer, or multiple Timer nodes trigger nodes that would overwrite each other like Bone Rotation nodes, the *Timer that is created first in memory takes priority*. Order of execution is based on first the order that timers are wired, then on graph order. What matters is when the Timer is named and put into memory.
<br /><br />

## Trigger
Sends a trigger signal when a [[Call Trigger|Action-Nodes#call-trigger]] node is activated.

**Input Values:**
| Name | Type | Description |
| --- | --- | --- |
| Trigger Name | String | The name of the Trigger that a [Call Trigger](./Action-Nodes#call-trigger) node can call out to. |

**Output Values:**
| Name | Type | Description |
| --- | --- | --- |
| Value 1 | Int | An integer value provided by the Call Trigger. |
| Value 2 | Int | An integer value provided by the Call Trigger. | 
| Value 3 | Int | An integer value provided by the Call Trigger. |
| Text 1 | String | A string value provided by the Call Trigger. |
| Text 2 | String | A string value provided by the Call Trigger. |
| Text 3 | String | A string value provided by the Call Trigger. |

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
| Name | Type | Description |
| --- | --- | --- |
| Avatar | String | The file name of the avatar that was loaded in. This can be used to trigger specific effects based on which avatar was loaded in, for example using the [Case](./Gateway_nodes#Case) node. |
<br />

## World Loaded
Sends a trigger signal whenever a world is successfully loaded in.

**Output Values:**
| Name | Type | Description |
| --- | --- | --- |
| World | Output String | The file name of the world that was loaded in. This can be used to trigger specific effects based on which world was loaded in, for example using the [[Case|Gateway_nodes#Case]] node. |
<br />

## Collision
Sends a trigger signal whenever a specified type collision occurs.

**Input Values:**
| Name | Type | Description |
| --- | --- | --- |
| Collision Type | - | Which type of collision the node listens for. The node can listen for the following types of collisions: <ul><li>**Throwable** - When a [throwable item](./Action-Nodes#throw-item) collides with another object. </li><li> **Dropable** - When a [droppable item](./Action-Nodes#drop-item) collides with another object. </li><li>**Food** - When an [edible item](./Action-Nodes#food) collides with another object.</li><li>**Ground** - When an object collides with the ground.</li><li>**Liquid** - When VNyan's [water](./Action-Nodes#water) collides with an object. </li><li>**Slime** - When VNyan's [slime](./Action-Nodes#slime) collides with an object.</li><li>**Bubble** - When one of VNyan's [bubbles](./Action-Nodes#bubble) collides with an object. </li><ul> |
| Item Tag Filter | Input String | Filter to only send trigger signals if the colliding items have the specified Item Tag. Item Tags are assigned to items then their item spawn-node (e.g. [throw item](./Action-Nodes#throw-item) node) has an Item Tag value specified. If left empty, the Collision node will trigger on every item of the selected type. |

**Output Values:**
| Name | Type | Description |
| --- | --- | --- |
| Collision Type | String | A string containing the name of the collision type that activated the node. |
| Item Tag Filter | String | A string containing the name of the Item Tag Filter that was specified for the Collision node. |
<br />

## CObject Collision
Triggered on custom objects collision against anything
- **Collision Type** - Collision event type to listen to

**Builtin  Parameters**
- *\<message>* - Contains Custom Object's ID
- *\<message2>* - Contains Collision GameObject's name
- *\<message3>* - Contains Collision object's Tag or ID

## Leap Motion Status
Triggers whenever Leap Motion tracking status of either left or right hands change.
- **Hand** - Which hand to react to
- **Tracking Status** - Whether to react to when status is Detected or Lost

**Note**

If the Mirror Hands setting is enabled in your Leap Motion Tracking settings, this will not be reflected by the **Hand** setting and you will find that the node will trigger for the opposite hands. In those cases, flip the Left/Right setting around.

## VMC Status
Triggers on VMC Layer status change
- **VMC Layer** Select which layer to listen and trigger on status change
- **Tracking Status** Select whether to trigger on 'connected' or 'disconnected' status change.

# Twitch Callbacks

Twitch callbacks use the EventSub API and require authentication with Twitch. You must click Login Twitch in the UI and authenticate VNyan before these will work.
## Channel Points
Triggers on Twitch Channel Point redeem. Make sure to first create a redeem in Twitch's channel points page.

- **Redeem Name** - Case-sensitive name of the channel point redeem

**Builtin Parameters**
- *[message]* - Contains redeem message converted to number
- *&lt;username&gt;* - Contains user's Twitch display name
- *&lt;message&gt;* - Contains text passed along with redeem
- *&lt;message2&gt;* - Contains channel point redeem's name

## Bits
Triggers on bits received. Built-in parameter *[message]* contains amount of bits.
- **Min Bits** - Minimum amount of bits to trigger
- **Max Bits** - Maximum amount of bits to trigger

**Builtin Parameters**
- *[message]* - Contains amount of bits
- *&lt;username&gt;* - Contains user's Twitch display name
- *&lt;message&gt;* - Contains chat message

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
- **Min Raiders** - Minimum amount of raiders to trigger
- **Max Raiders** - Maximum amount of raiders to trigger

**Builtin Parameters**
- *&lt;username&gt;* - Contains user's Twitch display name

## Hype Train
Triggers on Hype Train status change.
- **Train Status** - Status of hype train to trigger.

## Commands
Triggers on chat commands starting with !-character.
- **Command** - Command to trigger
- **Userlevel** - Userlevel required to trigger
- **Allowed username** - Only allow specific username to trigger
- **Excluded username** - Exclude specific username from triggering

**Builtin Parameters**
- *&lt;username&gt;* - Contains user's Twitch display name

## Chat message
Triggers on every chat message

- **Userlevel** - Userlevel required to trigger
- **Allowed username** - Only allow specific username to trigger
- **Excluded username** - Exclude specific username from triggering

**Builtin Parameters**
- *&lt;username&gt;* - Contains user's Twitch display name
- *&lt;message&gt;* - Contains the chat message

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

- **Allowed username** - Exaxt username required to trigger
- **Userlevel** - Userlevel required to trigger

**Builtin Parameters**
- *\<username>* - Author of the message
- *\<message>* - Chat message

## Chaturbate Tips
Triggered when Chaturbate tips are received

- **Min Tokens** - Minimum tokens to trigger
- **Max Tokens** - Maximum tokens to trigger

**Builtin Parameters**
- *\[message]* - Contains amount of tokens
- *\<username>* - Contains user's name
- *\<message>* - Contains message passed along with tips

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
- **Command Text** - Node will trigger if received command equals the text

**Builtin Parameters**
- *[message]* - Contains the text after the command text, converted to a number.

**Note**

If **Command Text** is empty, then the node will trigger on *all* WebSocket messages received. This makes it possible to read the *[message]* parameter, which can open up other uses of WebSockets besides single text commands.