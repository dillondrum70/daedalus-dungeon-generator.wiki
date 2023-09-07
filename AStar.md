# Description

This static class holds all the functions and constants for the A* algorithm.

# Private Properties

### Static

|Name |Type |Description |
|:---|:---|:---|
|open |PriorityQueue< [[AStarNode]] >| The list of open nodes that have not been fully explored.|
|close |PriorityQueue< [[AStarNode]] >| The list of closed nodes that have been fully explored.  Uses a priority queue because it is easier to access elements by index when using the [] operator overload.|

### Constant

|Name |Type |Value |Description |
|:---|:---|:---|:---|
|stairCost |int |5 |Cost for A* to move to a node with stairs (as opposed to + 1 for a normal hallway).  This encourages the algorithm to use stairs only when necessary. |

# Public Properties

### Static

|Name |Type |Description |
|:---|:---|:---|
|constNorth |Vector3Int |Stores the value `Vector3Int.forward` which is the north value in worldspace for this project.  Property is not const because Vector3Int can not be const. |
|constSouth |Vector3Int |Stores the value `-Vector3Int.forward` which is the south value in worldspace for this project.  Property is not const because Vector3Int can not be const. |
|constEast |Vector3Int |Stores the value `Vector3Int.right` which is the east value in worldspace for this project.  Property is not const because Vector3Int can not be const. |
|constWest |Vector3Int |Stores the value `-Vector3Int.right` which is the west value in worldspace for this project.  Property is not const because Vector3Int can not be const.  |
|constUndefined |Vector3Int |Stores the value `Vector3Int.zero` which is the undefined value in worldspace for this project which is no direction because an undefined direction would be no direction.  Property is not const because Vector3Int can not be const. |

# Private Methods

### Static

|Name |Return Type |Description |
|:---|:---|:---|
|FindH(Vector3Int currentIndex, Vector3Int goalIndex) |float |Calculates the F value of the `currentIndex` to the `goalIndex` using Manhattan Distance. |
|CheckCell(AStarNode current, Vector3Int nextIndex, Vector3Int goalIndex, Room goalRoom, Grid grid) |Stack< [[AStarNode]] > |Check if we've reached the end of the A* path and return a solution.  Otherwise, add relevant nodes to `open` and run visiting steps. |
|TraceBackPath([[AStarNode]] adjecentEnd) |Stack< [[AStarNode]] > |Loops through parents of subsequent AStarNodes to trace the path back to the start starting at the node adjacent to the start node. |
|IndexInPath(Vector3Int index, [[AStarNode]] currentNode) |bool |Checks if the index of a grid cell is in the path.  Returns true if so. |
|DirectionCameFrom(Vector3Int parentIndices, Vector3Int currentIndices) |Vector3Int |Returns the direction the current path just came from based on the `parentIndices` and `currentIndices`.  This only works for cardinal directions and not vertically or diagonally.  The main use case is to prevent overlap of cells going backwards at the top of staircases. |

# Public Methods

### Static

|Name |Return Type |Description |
|:---|:---|:---|
|Run(Vector3Int startIndex, Vector3Int goalIndex, [[Room]] goalRoom, [[Grid]] grid) |Stack< [[AStarNode]] > |Main function that runs A* on a grid given a `startIndex`, `goalIndex`, `goalRoom` (to remove the need for looking up the room later when checking equality), and `grid` which has all these cells so we can mark them with [[CellTypes]] and see what is already in those cells.  The function returns a stack of [[AStarNode]]s that represents the final path from `startIndex` to `goalIndex`. |