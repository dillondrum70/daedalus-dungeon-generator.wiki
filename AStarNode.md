_Implements IComparable< [[AStarNode]] >_

# Description

[[AStarNode]] stores all data about each part of a graph in A* so that the algorithm can function.  These nodes are used to run A* then trace back the path through their parents.

# Public Properties

|Name |Type |Description |
|:---|:---|:---|
|parent |[[AStarNode]] |The parent node this node points backwards towards on the path to reach it. |
|h |float |Manhattan Distance to the goal from this [[AStarNode]]. |
|g |float |Cost to get to this node from start. |
|f |float |Sum of `g` and `h`. |
|indices |Vector3Int |Index of this node in the grid. |
|extraStairIndex |Vector3Int |The index of the stair space which tells us if the algorithm is sending the stairs upwards or downwards. |
|nodeType |[[CellTypes]] |The cell type in this node so the algorithm knows what its valid next moves are. |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
|AStarNode(Vector3Int valIndices, float valG, float valH, [[AStarNode]] valParent = null, [[CellTypes]] valType = [[CellTypes]].HALLWAY) |- |Constructor for nodes that takes input for all of the values except it calculates `f`.|

# Overrides

|Name |Return Type |Description |
|:---|:---|:---|
|CompareTo(AStarNode other) |int |Compares two nodes using == operator. |

# Operators

|Name |Return Type |Description |
|:---|:---|:---|
|operator ==(AStarNode lhs, AStarNode rhs) |bool |Checks equivalence by checking f values and indices. |
|operator !=(AStarNode lhs, AStarNode rhs) |bool |Inverse of == operator. |
|operator <(AStarNode lhs, AStarNode rhs) |bool |Returns true if `lhs.f` is less than `rhs.f`. |
|operator >(AStarNode lhs, AStarNode rhs) |bool |Returns true if `lhs.f` is greater than `rhs.f`. |
|operator <=(AStarNode lhs, AStarNode rhs) |bool |Returns true if `lhs.f` is less than or equal to `rhs.f`. |
|operator >=(AStarNode lhs, AStarNode rhs) |bool |Returns true if `lhs.f` is greater than or equal to `rhs.f`. |