_Implements IEquatable< T >_

# Description

Represents a room used in the [[AStarNode]] and [[DungeonGenerator]]

# Public Properties

|Name|Type|Description|
|:---|:---|:---|
|cells |List< [[Cell]] > |List of all cells in the room, index 0 has the lowest X, Y, and Z value in the room. |
|center |Vector3 |Average position of all cells in the room, center of the entire room. |

# Public Methods

|Name|Return Type|Description|
|:---|:---|:---|
|CalculateCenter() |void |Sets the center of the room by averaging the positions of all the cells. |
|HasAdjacentCell(Vector3Int **index**) |bool |If one of the cells in the room is next to the passed index, return true.  This works vertically as well. |
|HasLevelAdjacentCell(Vector3Int **index**, out Cell **adjacentCell**) |bool |If one of the cells in the room is next to the passed index AND on the same Y level as the passed index, return true. |
|ContainsIndex(Vector3Int **index**, out Cell **outCell**) |bool |Returns true if one of the cells in the room matches the passed index and returns that cell as an out parameter `outCell`. |
|ClosestValidStartCell(Vector3 **goalIndex**, Grid **grid**) |Vector3Int |Returns the indices of the closest cell in the room to the goal index that has an open side (one that A* can pathfind towards and is not taken up by another hallway). |

# Overloads

|Name|Return Type|Description|
|:---|:---|:---|
|Equals(Room **other**) |bool |Returns whether passed room is equal to this room. |

# Operators

|Name|Return Type|Description|
|:---|:---|:---|
|operator ==(Room lhs, Room rhs) |bool |Operator overload for ==, compares center and cell count. |
|operator !=(Room lhs, Room rhs) |bool |Operator overload, inverse of == overload. |