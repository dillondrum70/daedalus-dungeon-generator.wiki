# Description

This struct has data specific to cells within a grid such as center, size, index within the grid, etc.  Cells make up a grid inside of [[Grid]].

# Public Properties

|Name |Type |Description |
|:---|:---|:---|
|center |Vector3 |World space center of the cell. |
|sizes |Vector3 |Size in Unity units of the grid cell. |
|index |Vector3 |Indices of this cell within [[Grid]]. |
|cellType |[[CellTypes]] |Specifies what is stored within this cell. |
|faceDirections |[[Directions]] |This property only matters for stairs, but it states which direction the cell faces so we know how to orient the stairs that are spawned. |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
|HasFreeLevelAdjacentCell([[Grid]] grid) |bool |Checks if there is a free adjacent cell on the same y level as this cell. |
|DrawGizmo() |void |Can be called from an `OnDrawGizmos()` function to draw a wireframe cube representing the cell. |

### Static

|Name |Return Type |Description |
|:---|:---|:---|
|DirectionCameFrom(Vector3Int parentIndices, Vector3Int currentIndices) |[[Directions]] |Calculates what direction a cell is coming from. |
|OppositeDirection([[Directions]] dir) |[[Directions]] |Returns the opposite direction of a given direction (i.e. returns south if north was passed). |