_Inherits from `MonoBehavior`_

_Requires `Grid` component_

# Description

This is the entry point for the project.  This class has most of the functions that you will end up using at a high level.  It handles tying in all the other classes to generate the dungeon.

To generate a dungeon, add this component to an object, set the different types of prefabs in the inspector (examples are included in the package with names corresponding to the variables), then open the editor tool under `Tools > Dungeon Editor` and hit generate.

# Private Properties

|Name|Type|Description|
|:---|:---|:---|
|grid| [[Grid]]|Stores the reference to the grid component. |
|dungeonParent|Transform| Parent transform under which all prefabs spawned during generation.  This is also the prefab saved with the Editor Tool. |
|displayAlgorithmTime| bool| Whether or not algorithm time is displayed in console after each step of generation and displays total time at the end.|
|displayAStarAlgorithmTime | bool| Whether or not more specific timing details are logged for the A* algorithm.|
|debugMode| [[DebugMode]]| Stores current debug setting for what lines are drawn in `OnDrawGizmos`.|
|room| GameObject|This is the room spawned in grid cells marked by [[CellTypes]].ROOM.  Everything inside this prefab should fit within a 1x1 unity unit cube. |
|roomParent| Transform|This is the transform parent under which room prefabs, walls, and pillars are spawned. |
|numRandomRooms| int|Number of random rooms spawned during every generation. |
|maxSize| Vector3|Maximum size in cells that the rooms can be randomized between in all three dimensions.  Random range is [`minSize`, `maxSize`].  Currently, the Y dimension is not properly supported. |
|minSize| Vector3| Minimum size in cells that the rooms can be randomized between in all three dimensions.  Random range is [`minSize`, `maxSize`].  Currently, the Y dimension is not properly supported.|
|pathParent| Transform| Parent object under which all hallway assets are placed.|
|hallPrefab| GameObject| Prefab spawned in cells marked by [[CellTypes]].HALLWAY.  Everything inside this prefab should fit within a 1x1 unity unit cube. |
|stairsPrefab| GameObject| Prefab spawned in cells marked by [[CellTypes]].STAIRS.  Everything inside this prefab should fit within a 1x1 unity unit cube. |
|stairSpacePrefab| GameObject| Prefab spawned in cells marked by [[CellTypes]].STAIRSPACE.  Everything inside this prefab should fit within a 1x1 unity unit cube. |
|wallPrefab| GameObject| Prefab spawned during wall placement (both sides should probably be identical).  Everything inside this prefab should fit within a 1x1 unity unit cube. |
|doorwayPrefab| GameObject| Prefab spawned between wall and hallway cells.  Everything inside this prefab should fit within a 1x1 unity unit cube. |
|pillarPrefab| GameObject| Prefab spawned on corners of populated cells.  Everything in this prefab should be scaled to the same size as `roomPrefab`, `hallPrefab`, etc. |
|archPrefab| GameObject| Prefab spawned stretching between each pillar connecting them.  Everything in this prefab should be scaled to the same size as `roomPrefab`, `hallPrefab`, etc. |
|percentEnableLights| float| The percentage chance that a light will be enable when a wall is spawned.  Normalized [0, 1].|
|extraHallwaysFactor| float| Percentage of hallways excluded from the minimum spanning tree that will be added back to the map to add extra routes.  Normalized [0, 1]|
|rooms| List<[[Room]]>| List containing all rooms in the dungeon.|
|tetrahedrons| List<[[Tetrahedron]]>| List containing all tetrahedrons created during Delaunay Tetrahedralization.|
|superTetrahedron| [[Tetrahedron]]| The super triangle that encompasses the entire dungeon.|
|totalEdges| Dictionary<Vector3, List<[[Edge]]>>| Dictionary containing an adjacency list of edges with the keys being Vector3 points that the edges connect to.  Each point key is the center of a room and each each edge represents a hallway.  Duplicates are not included.|
|minSpanTree| List< [[Edge]] >| Stores the Minimum Spanning Tree for debug drawing later.|
|roomMap| Dictionary<[[Room]], List<[[Room]]>>| Dictionary containing an adjacency list of all rooms.  This list is of a directed graph so there are no duplicates (i.e. room 4 can have the value for room 5 but room 5 can not have room 4 in its list as long as that is true).|

# Public Properties

|Name|Type|Description|
|:---|:---|:---|
|cellDimensions| Vector3 | Dimensions of a singular cell in Unity units.  Width, Height, and Depth respectively in X, Y, and Z components.|
|gridDimensions| Vector3 | Dimensions of the entire grid in terms of cells.  Width, Height, and Depth respectively in X, Y, and Z components.|
|onDungeonClear| UnityEvent | Event that handles external functions at the beginning of `Clear()`.|
|onDungeonGenerate| UnityEvent | Event that handles external functions at the end of `Generate()`.|

# Private Methods

|Name|Return Type|Description|
|:---|:---|:---|
|Setup()|void  | Gets reference to Grid component and finds or sets up the structure of game objects with dungeonParent and roomParent/pathParent as children of dungeonParent.|
|AlwaysDestroy(UnityEngine.Object obj)|void  | A custom destroy method for the given `obj` that will destroy a game object with Destroy in play mode and DestroyImmediate in editor.|
|GenerateRandomRooms()|void  | Determines random spaces in grid to place room then instantiates roomPrefab in each cell and adds it to the list of rooms.|
|CreateConnectedMap(ref Dictionary<Vector3, List<Edge>> edgeMap, ref List<Room> roomList)|void  | Uses Delaunay Tetrahedralization to create a map with good flow that is stored in the dictionary referenced by `edgeMap`.  The points come from the centers of the rooms referenced by `roomList`>|
|AddRandomHallways(List<Edge> mst, ref List<Edge> excluded, out List<Edge> expandedTree)|void  | Copies `mst` into `expandedTree` then adds random hallways from the list of edges excluded from the MST referenced by `excluded`.|
|ConvertEdgesBackToRooms(ref List<Edge> finalMap, ref List<Room> roomList, out Dictionary<Room, List<Room>> adjacencyList)|void  | Converts `finalMap`, the list of edges in the final dungeon map, into a directed (no duplicate entries) adjacency list by looping over `roomList` and creating new dictionary entries for `adajcencyList` then outputs that list as an out parameter. |
|CarveHallways(ref Dictionary<Room, List<Room>> adjacencyList)|void  | Runs A* on the `adjacencyList` of rooms to find hallways between said rooms and place hallway prefabs (`hallPrefab`).|
|PlaceWalls()|void  | Places wall prefabs, torches, pillars, and other supporting assets.|
|PlacePillar(Vector3Int currentIndex)|void  | Called within `PlaceWalls()` and places pillars at `currnetIndex`.|
|RoomWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | Checks to place walls and doorways on a specific space between them if `currentIndex` is a [[CellTypes]].ROOM (i.e. if the adjacent cell at `adjacentIndex` is empty and the cell at `currentIndex` is a room, a wall will be spawned but if `adjacentIndex` is another room, it would not spawn a wall).|
|HallWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | Checks to place walls and doorways on a specific space between them if `currentIndex` is a [[CellTypes]].HALLLWAY.|
|StairSpaceWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void | Checks to place walls and doorways on a specific space between them if `currentIndex` is a [[CellTypes]].STAIRSPACE.|
|StairWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | Checks to place walls and doorways on a specific space between them if `currentIndex` is a [[CellTypes]].WALL.|
|EmptyCellWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | Checks to place walls and doorways on a specific space between them if `currentIndex` is a [[CellTypes]].NONE.|
|GetStairRotation(Vector3Int lastIndices, Vector3Int currentIndices)|Quaternion  | Uses the direction between `lastIndices` and `currentIndices` to return a Quaternion defining how a `stairPrefab` should be rotated such that it faces the correct direction.|
|GetWallRotation(Vector3Int lastIndices, Vector3Int currentIndices)|Quaternion | Uses the direction between `lastIndices` and `currentIndices` to return a Quaternion defining how a `wallPrefab` should be rotated such that it faces the correct direction.|

# Public Methods

|Name|Return Type|Description|
|:---|:---|:---|
|Clear() |void |Delete the current dungeon, call `Setup()`, and reinitialize most of the [[DungeonGenerator]] data structures to prepare for another Generate(). |
|Generate() |void |Calls StartCoroutine on GenerateDungeon.  Using a coroutine prevents Unity from hanging as the dungeon is generated on the main thread. |
|GenerateDungeon() |IEnumerator | Executes the steps outline in [[Process]] using private members.  Prints debug log for duration of algorithm.  Should be run as a coroutine so Unity does not pause during generation. |

# Overrides

|Name|Return Type|Description|
|:---|:---|:---|
|Start()|void  | Calls Setup().|
|OnDestroy()|void  | Calls Clear(), cleans up any remaining dungeon assests.|
|OnDrawGizmos()|void | Draws debug lines between the rooms to display which rooms are connected.|
