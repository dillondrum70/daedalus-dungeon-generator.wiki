_Inherits from `EditorWindow`_

# Description

The editor window in which the [[Editor Tool]] and its logic resides.  Only accessible in Unity Editor due to preprocessor commands.

# Private Properties

|Name |Type |Description |
|:---|:---|:---|
|obj |[[EditorProperties]] |Object that stores data for serialized properties for the editor window.
|editorObject |SerializedObject |Serialized object of `obj`. |
|savePath |SerializedProperty |Serialized property for `obj._savePath`. |
|filePath |SerializedProperty |Serialized property for `obj._filePath`. |
|dungeonParent |SerializedProperty |Serialized property for `obj._dungeonParent`.  Underneath `obj._dungeonParent`, there should always be a Rooms empty game object and a Paths empty game object.  These should be automatically added upon first running the generator and will be recreated if destroyed. |
|generator |[[DungeonGenerator]] |Reference to dungeon generator. |

### Constant

|Name |Type |Description |
|:---|:---|:---|
|DUNGEON_GAMEOBJECT_NAME |string |Name of the game object with the [[DungeonGenerator]] component. |
|DUNGEON_PARENT_NAME |string |Name of the game object that all of the dungeon assets reside under. |

# Private Methods

|Name |Return Type |Description |
|:---|:---|:---|
|SavePrefab() |void |Saves `dungeonParent` game object and its parents to a prefab. |

### Static

|Name |Return Type |Description |
|:---|:---|:---|
|ShowDungeonEditor() |void |Creates editor window from menu item at `Tools/Dungeon Editor`. |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
|Reload() |void |Sets up serialized properties and gets reference to dungeonParent. |

# Overrides

|Name |Return Type |Description |
|:---|:---|:---|
|OnEnable() |void |Calls `Reload()` and subscribes that function to `AssemblyReloadEvents.afterAssemblyReload` so references are not broken when switching from editor to play mode. |
|OnDisable() |void |Calls `Reload()` and unsubscribes that function to `AssemblyReloadEvents.afterAssemblyReload` so references are not broken when switching from play mode to editor. |
|OnGUI() |void |Draws buttons and other UI elements in editor window. |