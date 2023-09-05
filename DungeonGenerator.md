# Description

This is the entry point for the project.  This class has most of the functions that you will end up using at a high level.  It handles tying in all the other classes to generate the dungeon.

# Private Members

|Name|Type|Description|
|:---|:---|:---|
|grid| Grid| |
|dungeonParent| Transform| |
|room| GameObject| |
|roomParent| Transform| |
|numRandomRooms| int| |
|maxSize| Vector3| |
|minSize| Vector3| |
|pathParent| Transform| |
|hallPrefab| GameObject| |
|stairsPrefab| GameObject| |
|stairSpacePrefab| GameObject| |
|wallPrefab| GameObject| |
|doorwayPrefab| GameObject| |
|pillarPrefab| GameObject| |
|archPrefab| GameObject| |
|archPillarPrefab| GameObject| |
|wallFaceOutPrefab| GameObject| |
|noTorchWall| GameObject| |
|percentEnableLights| float| |
|displayAlgorithmTime| bool| |
|extraHallwaysFactor| float| |
|rooms| List<Room>| |
|tetrahedrons| List<Tetrahedron>| |
|superTetrahedron| Tetrahedron| |
|totalEdges| Dictionary<Vector3, List<Edge>>| |
|minAlgorithm| MinimumSpanningTree| |
|roomMap| Dictionary<Room, List<Room>>| |

# Public Members

|Name|Type|Description|
|:---|:---|:---|
|cellDimensions| Vector3 | |
|gridDimensions| Vector3 | |
|onDungeonClear| UnityEvent | |
|onDungeonGenerate| UnityEvent | |

# Private Methods

|Name|Return Type|Description|
|:---|:---|:---|
|Start()|void  | |
|OnDestroy()|void  | |
|Setup()|void  | |
|AlwaysDestroy(UnityEngine.Object obj)|void  | |
|GenerateRandomRooms()|void  | |
|CreateConnectedMap()|void  | |
|AddRandomHallways(ref List<Edge> minSpanTree, ref List<Edge> excluded)|void  | |
|ConvertEdgesBackToRooms(List<Edge> finalMap)|void  | |
|CarveHallways()|void  | |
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
|void|Clear() | |
|void|Generate() | |