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
|open |PriorityQueue<AStarNode>| The list of open nodes that have not been fully explored.|
|cloase |PriorityQueue<AStarNode>| The list of closed nodes that have been fully explored.  Uses a priority queue because it is easier to access elements by index when using the [] operator overload.|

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