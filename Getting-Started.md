A sample scene called S_Main can be found in the package folder under `DaedalusDungeonGenerator/Samples/Scenes`.  Scenes can not be opened from Unity packages because they are read-only, but you can copy the scene to your assets folder and open the scene that way.

![image](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/e3e8eb21-3edb-4974-9fc5-2e5700f0eecf)

To generate a dungeon, add a [[DungeonGenerator]] component to an object, set the different types of prefabs in the inspector (examples are included in the package with names corresponding to the variables), then open the editor tool under `Tools > Dungeon Editor` and hit generate.

If you get an error about the `/Samples/Scenes/` folder, do not worry.  Unity packages do not support scenes but it is not required for the package to work.

![DungeonGeneratorComponent](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/a0b99177-ffe0-4a0a-a55a-6f8b892d6fa9)

[[DungeonGenerator]] component added to a game object.

![DungeonGeneratorPrefabs](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/fbd914ea-9594-43ab-a4bc-92f25715d637)

Prefabs set in [[DungeonGenerator]].

![GameObject Structure](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/f13cbbbd-4920-4256-a910-5e7606d4e954)

The resulting prefab should have the above hierarchy architecture with dungeon assets under Paths and Rooms.  This will be automatically set during generation as long as `roomParent` and `pathParent` are null.