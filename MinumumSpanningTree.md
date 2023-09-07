# Description

This is a static class that can be used to find the minimum spanning tree of a list of edges..

# Public Methods

### Static Methods

|Name |Return Type |Description |
|:---|:---|:---|
|DerriveMST(out List< [[Edge]] > excluded, Vector3 start, Dictionary<Vector3, List< [[Edge]] >> map) |List< [[Edge]] > |Takes in a point to start at for developing the minimum spanning tree, a dictionary of all the edges from Delaunay Tetrahedralization, and the returns the minimum spanning tree of a list of edges and a list of all the left over edges so we know what hallways to add back randomly later on.  In `map`, the key of each KeyValuePair is the center of a room and the value is the list of edges connected to that room. |

# Private Methods

### Static Methods

|Name |Return Type |Description |
|:---|:---|:---|
|Visit(Vector3 v, HashSet<Vector3> visited, Dictionary<Vector3, List< [[Edge]] >> adjacencyList, PriorityQueue< [[Edge]] > frontier) |void |Visits a node during minimum spanning tree and pushes new ones to the frontier.  `v` is the point (center of a room) used as a key in `adjacencyList` that is being visited.  `visited` is the hased set of rooms that have been visited represented by their centers.  `frontier` is the frontier being used in `DerriveMST(...)`.