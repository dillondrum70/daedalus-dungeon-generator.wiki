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

# Public Methods