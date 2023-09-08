_Inherits from `MonoBehavior`_

# Descriptions

Defines a three dimensional grid of [[Cell]]s and has functionality to convert different data into indices in the grid.

# Private Properties

|Name |Type |Descriptions |
|:---|:---|:---|
|cells |[[Cell]][,,] | Structure that stores the actual 3D grid for the class. |
|drawGrid |bool |Toggles whether or not the grid is drawn in `OnDrawGizmos()`. |

# Public Properties

|Name |Type |Descriptions |
|:---|:---|:---|
|cellDimensions |Vector3 |Dimensions of cellin terms of width, height, and depth.  Hidden in inspector. |
|gridDimensions |Vector3 |Number of cells in seach direction in terms of width, height, and depth.  Hidden in inspector. |

# Public Methods

|Name |Return Type |Descriptions |
|:---|:---|:---|
|GetCell(int x, int y, int z) |ref [[Cell]] |Gets cell directly from 3D array using the separated int values of X, Y, and Z. |
|GetCell(Vector3Int indices) |ref [[Cell]] |Gets cell directly from 3D using a Vector3Int. |
|InitGrid(Vector3 cellDimensions, Vector3 cellCount) |void |Initializes grid with cell dimensions and count. |
|GetGridCenter() |Vector3 |Gets the center of the overall grid. |
|GetCenter(Vector3 pos) |Vector3 |Gets the world space center of the cell that contains the passed `pos`. |
|GetGridIndices(Vector3 pos) |Vector3Int |Gets the indices of the cell that contains the point passed in `pos`. |
|GetCenterByIndices(Vector3 indices) |Vector3 |Gets the center of a cell by its index. |
|CanPlaceRoom(Vector3Int roomIndex, [[Room]] room) |bool |Checks if you can place a room on the grid legally. |
|IsValidCell(Vector3Int index) |bool |Checks if the passed cell is within the grid dimensions. |
|IsCellEmpty(Vector3Int index) |bool |Checks if the cell contains something other than [[CellTypes]].NONE. |
|NotAdjacentToFilledRoom(Vector3Int index, [[Room]] room) |bool |Checks if the index is adjacent to a room that is not empty. |

# Overrides

|Name |Return Type |Descriptions |
|:---|:---|:---|
|OnDrawGizmos() |void |Draws grid cells as wireframes. |

