# Description

This static class holds all the functions and constants for the A* algorithm.

# Private Properties

|Name |Type |Description |
|:---|:---|:---|
| | | |

# Public Properties

### Static

|Name |Type |Description |
|:---|:---|:---|
|constNorth |Vector3Int| Stores `Vector3Int.forward`, the direction of north this algorithm uses in worldspace.  Not const because Vector3Int's can not be const.|
|constSouth |Vector3Int| Stores `-Vector3Int.forward`, the direction of south this algorithm uses in worldspace.  Not const because Vector3Int's can not be const.|
|constEast |Vector3Int| Stores `Vector3Int.right`, the direction of east this algorithm uses in worldspace.  Not const because Vector3Int's can not be const.|
|constWest |Vector3Int| Stores `-Vector3Int.right`, the direction of west this algorithm uses in worldspace.  Not const because Vector3Int's can not be const.|
|constUndefined |Vector3Int| Stores `Vector3Int.zero`, which is no direction because (naturally) an undefined direction will have no direction.  Not const because Vector3Int's can not be const.|

### Constant

|Name |Type |Value |Description |
|:---|:---|:---|:---|
|stairCost |int |5 |Cost for A* to move to a node with stairs (as opposed to + 1 for a normal hallway).  This encourages the algorithm to use stairs only when necessary. |

# Private Methods

|Name |Return Type |Description |
|:---|:---|:---|
| | | |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
| | | |