To generate a dungeon, add a [[DungeonGenerator]] component to an object, set the different types of prefabs in the inspector (examples are included in the package with names corresponding to the variables), then open the editor tool under `Tools > Dungeon Editor` and hit generate.

If you get an error about the `/Samples/Scenes/` folder, do not worry.  Unity packages do not support scenes but it is not required for the package to work.

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/74fc2808-745b-4382-9fc8-81c6f2e6e27f)

[[DungeonGenerator]] component added to a game object.

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/c4c07afd-03be-419e-9c9d-bfcb371741a4)

Prefabs set in [[DungeonGenerator]].

![GameObject Structure](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/93494b7d-1df0-42d2-ae56-7af045d138ae)

The resulting prefab should have the above hierarchy architecture with dungeon assets under Paths and Rooms.  This will be automatically set during generation as long as `roomParent` and `pathParent` are null.