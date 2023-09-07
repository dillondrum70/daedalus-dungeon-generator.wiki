# Description

[[AStarNode]] stores all data about each part of a graph in A* so that the algorithm can function.  These nodes are used to run A* then trace back the path through their parents.

# Public Properties

|Name |Type |Description |
|:---|:---|:---|
|parent |[[AStarNode]] |The parent node this node points backwards towards on the path to reach it. |
|h |float |Manhattan Distance to the goal from this [[AStarNode]]. |
|g |float |Cost to get to this node from start. |
|f |float |Sum of g and h |
|indices |Vector3Int |Index of this node in the grid. |
|nodeType |[[CellTypes]] |The cell type in this node so the algorithm knows what its valid next moves are. |

# Private Methods

|Name |Return Type |Description |
|:---|:---|:---|
| | | |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
| | | |