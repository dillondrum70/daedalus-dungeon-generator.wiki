# Description

# Private Members

Grid grid
Transform dungeonParent
GameObject room
Transform roomParent
int numRandomRooms
Vector3 maxSize
Vector3 minSize
Transform pathParent
GameObject hallPrefab
GameObject stairsPrefab
GameObject stairSpacePrefab
GameObject wallPrefab
GameObject doorwayPrefab
GameObject pillarPrefab
GameObject archPrefab
GameObject archPillarPrefab
GameObject wallFaceOutPrefab
GameObject noTorchWall
float percentEnableLights
bool displayAlgorithmTime
float extraHallwaysFactor
List<Room> rooms
List<Tetrahedron> tetrahedrons
Tetrahedron superTetrahedron
Dictionary<Vector3, List<Edge>> totalEdges
MinimumSpanningTree minAlgorithm
Dictionary<Room, List<Room>> roomMap

# Public Members

Vector3 cellDimensions
Vector3 gridDimensions
UnityEvent onDungeonClear
UnityEvent onDungeonGenerate

# Private Methods

void Start()
void OnDestroy()
void Setup()
void AlwaysDestroy(UnityEngine.Object obj)
void GenerateRandomRooms()
void CreateConnectedMap()
void AddRandomHallways(ref List<Edge> minSpanTree, ref List<Edge> excluded)
void ConvertEdgesBackToRooms(List<Edge> finalMap)
void CarveHallways()
void PlaceWalls()
void PlacePillar(Vector3Int currentIndex)
void RoomWall(Vector3Int currentIndex, Vector3Int adjacentIndex)
void HallWall(Vector3Int currentIndex, Vector3Int adjacentIndex)
void StairSpaceWall(Vector3Int currentIndex, Vector3Int adjacentIndex)
void StairWall(Vector3Int currentIndex, Vector3Int adjacentIndex)
void EmptyCellWall(Vector3Int currentIndex, Vector3Int adjacentIndex)
Quaternion GetStairRotation(Vector3Int lastIndices, Vector3Int currentIndices)
Quaternion GetWallRotation(Vector3Int lastIndices, Vector3Int currentIndices)
void OnDrawGizmos()

# Public Methods

void Clear()
void Generate()