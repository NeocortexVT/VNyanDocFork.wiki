# Value and Operation Nodes
Value and Operation nodes are node that either extract values, perform math functions, or change the data type of values. For instance, the Bone to Vector3 node converts bone transformation data to vector values, and the Decimal to Text node converts a decimal value to text.

Types of Value Nodes:
- [[Type Conversion Nodes|Value-Nodes#type-conversion-nodes]]
- [[Operation Nodes|Value-Nodes#operation-nodes]]
- [[Miscellaneous Value Nodes|Value-Nodes#miscellaneous-value-nodes]]
- [[Blendshape Processing Pipeline|Value-Nodes#blendshape-processing-pipeline]]

### Input and Output:
- **M** - Manual input
- **T** - Trigger output\*
- **S** - Socket input/output
<br />\*Value Nodes do not accept or send trigger signals, and so Value Nodes do not have Call or Listener sockets.

For more details on node input and output, see [[Input and Output methods|Node-Graphs#input-and-output-methods]]

# Type Conversion Nodes
Type conversion nodes convert the data type of a value. These nodes can be used to connect Value Sockets of different data types. Text to X nodes can be used to manually input values to Value Input Sockets.

***

# Operation Nodes
Operation nodes perform some kind of operation on the provided data, like manipulating text, accessing collections or performing math.
## Array Value
<details>
<summary>Retrieve the value at a specified index of a numerical array.</summary>
<br /><br />

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Array Name | M/S | String | The name of the numerical array to retrieve a value from. |
| Index | M/S | Int | The index whose value will be retrieved. If the index exceeds the array length, the node will not output a value.??? |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Value | S | Float | The decimal value found at the provided index of the specified array. |
</details>

***

# Miscellaneous Value Nodes

***

# Blendshape Processing Pipeline
The Blendshape Processing Pipeline is a special set of nodes that is used to carefully fine-tune the behavior of your blendshapes. These node chains are automatically evaluated every frame, and nodes do not need to be triggered explicitly for manipulations to take effect.