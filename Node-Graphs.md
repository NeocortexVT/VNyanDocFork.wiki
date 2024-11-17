# Node Graph System
VNyan uses an easy to use Node Graph-based interface allowing you to design chat interactions, model movements, and more!

## Graphs

VNyan graphs are separated pages for your node setups. They can be exported and loaded as JSON files, allowing you to share them with others.

The graph order can be rearranged using the arrows on the top right of the menu. At the bottom of the node graph window, you can toggle graphs on and off, preventing them from running, as well as rename them. The graph order can dictate the order that nodes execute, which may sometimes be relevant if two graphs are connected in some way by using the same parameters, triggers, or if they activate nodes that override each other.

You can navigate in graphs by dragging with the middle mouse button, and zooming in and out with the scroll wheel.

## Nodes
Nodes are the main building blocks of VNyan Graphs. They can have any number of input and/or output sockets depending on each node's function. Wires can be drawn between the output socket of one node and the input socket of another node. There is no limit to the amount of nodes that can be chained together, or how many nodes are connected with each socket (though connecting too many nodes to one socket may make it difficult to troubleshoot your graphs).

VNyan nodes have three types of sockets:
| Type | Color | Description |
| --- | --- | --- |
| Call sockets | Yellow | Output sockets send a signal to  |
| Listener Sockets | Teal | |
| Value Sockets | Red | |

ADD SOCKET OVERVIEW: CALL, LISTEN, INPUT SOCKETS

You can connect multiple wires to each socket. The order that nodes are wired into a socket generally dictates the order that the nodes execute. However, this is not always reliable and the order can sometimes change on application restart or when loading the graph (if the order is important for your graph setup, the **Ordered Execution** node should be used).

### Node Types
* [[Callback nodes|Callback Nodes]] - Nodes that send trigger on different events.
* [[Action nodes|Action Nodes]] - Nodes that apply an action or effect when triggered.
* [[Gateway nodes|Gateway Nodes]] - Conditional Nodes and Nodes with more specific or complex operations
* [[Value nodes|Value Nodes]] - Nodes used to manipulate input and output values from parameters or other nodes.

## [[Parameters|Parameters]]
Most node input fields are able to take in parameters. For text fields (like parameter or blendshape names), use text parameters with angled brackets like this: `<parameter>`. You can also combine text strings with parameters within text fields (for example, if you wanted the id to be `object[parameter]`). For number fields, use number parameters with square brackets like this: `[parameter]`.

### More Info
- [[Parameter Types|Parameters#parameters-types]]
- [[Data Types|Parameters#data-types]]
- [[Converting Parameters|Parameters#converting-parameters]]
- [[Built-in Parameters|Parameters#built-in-parameters]]
- [[OSC Parameters|Parameters#osc-parameters]]
- [[Hand Gestures|Parameters#hand-gestures]]