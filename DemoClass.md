_Inherits from `MonoBehavior`_

# Description



# Private Properties

|Name |Type |Description |
|:---|:---|:---|
|playerPrefab |GameObject |The player prefab spawned at the end of generation. |
|orbitCamera |Camera |Reference to camera orbiting the dungeon in play mode. |
|playerCamera |Camera |Reference to the first person camera attached to the `playerPrefab`. |
|dungeonGenerator |[[DungeonGenerator]] |Reference to dungeon generator component. |

# Private Methods

|Name |Type |Description |
|:---|:---|:---|
|OnDungeonClear() |void |Destroys the player when dungeon resets. |
|OnDungeonGenerate() |void |Creates new player once the dungeon generates. |

# Overrides

|Name |Type |Description |
|:---|:---|:---|
|Start() |void |Sets reference to orbitCamera. |
|OnEnable() |void |Finds dungeon generator component and registers `OnDungeonClear()` to `dungeonGenerator.onDungeonClear` and `OnDungeonGenerate()` to `dungeonGenerator.onDungeonGenerate`. |
|OnDisable() |void |Unregisters functions. |
|Update() |void |Handles player input for generating the dungeon and toggling to first person and orbit camera mode. |
