# Description

This is the entry point for the project.  This class has most of the functions that you will end up using at a high level.  It handles tying in all the other classes to generate the dungeon.

# Private Properties

|Name|Type|Description|
|:---|:---|:---|
|grid| [[Grid]]|Stores the reference to the grid component. |
|dungeonParent|Transform| Parent transform under which all prefabs spawned during generation.  This is also the prefab saved with the Editor Tool. |
|room| GameObject|This is the room spawned in grid cells marked by [[CellTypes]].ROOM. |
|roomParent| Transform|This is the transform parent under which room prefabs, walls, and pillars are spawned. |
|numRandomRooms| int|Number of random rooms spawned during every generation. |
|maxSize| Vector3|Maximum size in cells that the rooms can be randomized between in all three dimensions.  Random range is [`minSize`, `_**maxSize**_`].  Currently, the Y dimension is not properly supported. |
|minSize| Vector3| Minimum size in cells that the rooms can be randomized between in all three dimensions.  Random range is [`_**minSize**_`, `maxSize`].  Currently, the Y dimension is not properly supported.|
|pathParent| Transform| Parent object under which all hallway assets are placed.|
|hallPrefab| GameObject| Prefab spawned in cells marked by [[CellTypes]].HALLWAY.|
|stairsPrefab| GameObject| Prefab spawned in cells marked by [[CellTypes]].STAIRS.|
|stairSpacePrefab| GameObject| Prefab spawned in cells marked by [[CellTypes]].STAIRSPACE.|
|wallPrefab| GameObject| Prefab spawned during wall placement (both sides should probably be identical).|
|doorwayPrefab| GameObject| Prefab spawned between wall and hallway cells.|
|pillarPrefab| GameObject| Prefab spawned on corners of populated cells.|
|archPrefab| GameObject| Prefab spawned stretching between each pillar connecting them.|
|percentEnableLights| float| The percentage chance that a light will be enable when a wall is spawned.  Normalized [0, 1].|
|displayAlgorithmTime| bool| Whether or not algorithm time is displayed in console after finishing generation.|
|extraHallwaysFactor| float| Percentage of hallways excluded from the minimum spanning tree that will be added back to the map to add extra routes.  Normalized [0, 1]|
|rooms| List<[[Room]]>| List containing all rooms in the dungeon.|
|tetrahedrons| List<[[Tetrahedron]]>| List containing all tetrahedrons created during Delaunay Tetrahedralization.|
|superTetrahedron| [[Tetrahedron]]| The super triangle that encompasses the entire dungeon.|
|totalEdges| Dictionary<Vector3, List<[[Edge]]>>| Dictionary containing an adjacency list of edges with the keys being Vector3 points that the edges connect to.  Each point key is the center of a room and each each edge represents a hallway.  Duplicates are not included.|
|minAlgorithm| [[MinimumSpanningTree]]| Reference to a minimum spanning tree class object.|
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
|Start()|void  | Calls Setup().|
|OnDestroy()|void  | Calls Clear(), cleans up any remaining dungeon assests.|
|Setup()|void  | Gets reference to Grid component and finds or sets up the structure of game objects with dungeonParent and roomParent/pathParent as children of dungeonParent.|
|AlwaysDestroy(UnityEngine.Object obj)|void  | A custom destroy method for the given `obj` that will destroy a game object with Destroy in play mode and DestroyImmediate in editor.|
|GenerateRandomRooms()|void  | Determines random spaces in grid to place room then instantiates roomPrefab in each cell and adds it to the list of rooms.|
|CreateConnectedMap(ref Dictionary<Vector3, List<Edge>> edgeMap, ref List<Room> roomList)|void  | Uses Delaunay Tetrahedralization to create a map with good flow that is stored in the dictionary referenced by `edgeMap` (which would be `totalEdges`).  The points come from the centers of the rooms referenced by `roomList` (which would be `rooms`)|
|AddRandomHallways(ref List< [[Edge]] > minSpanTree, ref List< [[Edge]] > excluded)|void  | Adds random hallways to the minimum spanning tree referenced by `minSpanTree` from the list of edges excluded from the MST referenced by `excluded`.|
|ConvertEdgesBackToRooms(List< [[Edge]] > finalMap, ref List<Room> roomList, ref Dictionary<Room, List<Room>> adjacencyList)|void  | Converts `finalMap`, the list of edges in the final dungeon map, into a directed (no duplicate entries) adjacency list by looping over `roomList` (which references `rooms`) and creating new dictionary entries for `adajcencyList` (which references `roomMap`). |
|CarveHallways(ref Dictionary<Room, List<Room>> adjacencyList)|void  | Runs A* on the `adjacencyList` of rooms to find hallways between said rooms and place hallway prefabs (`hallPrefab`)|
|PlaceWalls()|void  | |
|PlacePillar(Vector3Int currentIndex)|void  | |
|RoomWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | |
|HallWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | |
|StairSpaceWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | |
|StairWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | |
|EmptyCellWall(Vector3Int currentIndex, Vector3Int adjacentIndex)|void  | |
|GetStairRotation(Vector3Int lastIndices, Vector3Int currentIndices)|Quaternion  | |
|GetWallRotation(Vector3Int lastIndices, Vector3Int currentIndices)|Quaternion  | |
|OnDrawGizmos()|void | |

# Public Methods

|Name|Return Type|Description|
|:---|:---|:---|
|void|Clear() | Delete the current dungeon, call `Setup()`, and reinitialize most of the [[DungeonGenerator]] data structures to prepare for another Generate().|
|void|Generate() | Executes the steps outline in [[Process]] using private members.  Prints debug log for duration of algorithm.|