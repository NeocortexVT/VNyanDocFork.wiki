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

## Blendshape Binary
<details>
<summary>Set a blendshape to binary. A binary blendshape is set to 100% whenever the blendshape value exceeds a threshold, and to 0% when below, with no in-between states.</summary>
<br /><br />

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model before processing. |
| Blendshape List | M/S | String | A semi-colon-delimitered list of blendshapes to be set to binary. |
| Threshold | M/S | Int | The threshold value around which the blendshapes in Blendshape List will be activated or deactivated. |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model after processing. |
</details>

## Blendshape Constraint
<details>
<summary>Reduce the blendshape values of a list of blendshapes by the blendshape value of another blendshape. This can be used to automatically deactivate certain blendshapes when another blendshape is active, to avoid strange results. For example, expressions on the eyes can be deactivated whenever the model blinks. Blendshape constraining overwrites the original blendshape value, so the original value will need to be reapplied later if needed.</summary>
<br /><br />

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model before processing. |
| Blendshape Constraint | M/S | String | The blendshape whose values should be subtracted from the blendshapes listed in Constrained List. |
| Constrained List | M/S | String | A semi-colon-delimitered list of blendshapes to be constrained by the Blendshape Constraint. |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model after processing. |
</details>

## Blendshape Curve
<details>
<summary>Modify the activation curve of a list of blendshapes.</summary>
<br /><br />

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model before processing. |
| Blendshape List | M/S | String | A semi-colon-delimitered list of blendshapes of which the activation curve should be altered. |
| Multiplier Curve | M | - | The multiplier curve of the blendshape activation. The curve can be adjusted by dragging the purple squares. Additional points on the curve can be created by right-clicking in the window, and deleted by right-clicking a square. When the curve is created from two or fewer points, it is linear, otherwise it is polynomial(Cubic???). |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model after processing. |
</details>

## Blendshape Mapper
<details>
<summary>Copy the blendshape value of one blendshape onto another. The source blendshape retains its original blendshape value.</summary>
<br /><br />

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model before processing. |
| Active | S | Bool | A value indicating whether the node is active or not. Default: true. |
| Blendshape Condition | M/S | String | A blendshape that is used to determine if the blendshape mapping should be performed or not. When the blendshape value of Blendshape Condition lies between Min and Mex Threshold, the mapping will be performed. (optional) |
| Min Threshold | M/S | Int | The minimum value the blendshape in Blendshape Consdition must have for the mapping to be performed. |
| Max Threshold | M/S | Int | The maximum value the blendshape in Blendshape Consdition can have for the mapping to be performed. |
| Source Blendshape | M/S | String | The blendshape whose value will be copied onto the Target Blendshape. |
| Target Blendshape | M/S | String | The blendshape whose value is set to the blendshape value of Source Blendshape. |
| Multiplier | M/S | Float | A value by which the Source Blendshape's value will be multiplied before being copied to the Target Blendshape value. |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model after processing. |
</details>

## Blendshape Priority
<details>
<summary>Define the priority hierarchy of a set of blendshapes. The blendshape value of the highest-priority non-zero blendshape will be subtracted from the remaining blendshapes. This is similar to the [[Blendshape Constraint Node|Value-Nodes#blendshape-constraint]], but the Blendshape Constraint and Constrained List are more dynamic.</summary>
<br /><br />

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model before processing. |
| Blendshape Priority List | M/S | String | A semi-colon-delimitered list of blendshapes who are in a hierarchical relationship with one another, in order of highest to lowest priority. The blendshape value of the first blendshape in the list whose value is larger than 0 will be subtracted from all the blendshapes lower in the list. |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model after processing. |
</details>

## Blendshape Replacer
<details>
<summary>Replace one blendshape with another. The new blendshape receives the old blendshape's value, while the old blendshape is set to 0.</summary>
<br /><br />

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model before processing. |
| Blendshape Condition | M/S | String | A blendshape that is used to determine if the blendshape replacement should be performed or not. When the blendshape value of Blendshape Condition lies between Min and Mex Threshold, the replacement will be performed. (optional) |
| Min Threshold | M/S | Int | The minimum value the blendshape in Blendshape Consdition must have for the replacement to be performed. |
| Max Threshold | M/S | Int | The maximum value the blendshape in Blendshape Consdition can have for the replacement to be performed. |
| Blendshape to Replace | M/S | String | The blendshape whose value will be copied onto the Replace with Blendshape, and set to 0. |
| Target Blendshape | M/S | String | The blendshape whose value is set to the blendshape value of Blendshape to Replace. |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model after processing. |
</details>

## Blendshape Smooth
<details>
<summary>Smooth the behavior of all or a set of blendshapes, using linear interpolation. Overwrites any smoothing values on listed blendshapes set by earlier Blendshape Smooth nodes.</summary>
<br /><br />

**Input Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model before processing. |
| Blendshapes to Smooth | M/S | String | A semi-colon-delimitered list of blendshapes whose behavior will be smoothed. Smooths all blendshapes if left empty. If there is another Blendshape Smooth node earlier in the chain, only smoothing of blendshapes listed here are overwritten. |
| Smooth Amount | M/S | Float | The interpolation point between the target value and the original value in percentages. 0 = target value, i.e. no smoothing; 1 = starting value, effectively disabling the blendshape. |

**Output Values:**
| Name | Method | Type | Description |
| --- | --- | --- | --- |
| Values | S | Blendshape List | The complete list of blendshape clip values on the model after processing. |
</details>