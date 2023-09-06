# Description

Implements IEquatable<T>

Represents a room used in the [[AStarNode]] and [[DungeonGenerator]]

# Public Properties

|Name|Type|Description|
|:---|:---|:---|
|cells |List< [[Cell]] > |List of all cells in the room, index 0 has the lowest X, Y, and Z value in the room. |
|center |Vector3 |Average position of all cells in the room, center of the entire room. |

### Static
|Name|Return Type|Description|
|:---|:---|:---|
|operator ==(Room lhs, Room rhs) |bool |Operator overload for ==, compares center and cell count. |
|operator !=(Room lhs, Room rhs) |bool |Operator overload, inverse of == overload. |

# Public Methods

|Name|Return Type|Description|
|:---|:---|:---|
|CalculateCenter() |void |Sets the center of the room by averaging the positions of all the cells. |
|HasAdjacentCell(Vector3Int index) |bool |If one of the cells in the room is next to the passed index, return true. |
|HasLevelAdjacentCell(Vector3Int index, out Cell adjacentCell) |bool | |
|ContainsIndex(Vector3Int index, out Cell outCell) |bool | |
|ClosestValidStartCell(Vector3 goalIndex, Grid grid) |Vector3Int | |
|Equals(Room other) |bool | |