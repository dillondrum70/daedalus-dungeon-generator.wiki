The Editor Tool is used to run the generator in the editor, clear the generated dungeon, and save the generated dungeon to a new prefab file at a given location with a given name.

![Menu Location](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/83eac4c0-4359-4784-b736-259f4708e080)

Menu option that opens the editor.

![Editor Window](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/30a4ce9d-8a01-49f2-abac-c98109985d9a)

* **Run Generator** - Runs the 3D dungeon generator in editor or in play mode, runs DungeonGenerator.Generate()
* **Clear Dungeon** - Clears all memory from the dungeon component, runs DungeonGenerator.Clear()
* **Save Path** - Directory where the prefab of the dungeon will be saved (Read-Only in EditorWindow)
* **Choose Folder** - Opens a Folder Dialog and sets DungeonGenerator.savePath to the resulting folder path
* **File Name** - The name of the file that the dungeon layout will be saved to (without the .prefab extension)
* **Dungeon Parent Object** - This should remain untouched, but if an empty dungeon is being saved to the prefab when one has been generated, references may have gotten tangled up somehow causing the stored Dungeon Parent Object to be hidden in the hierarchy so this is exposed so the user can simply drag the actual Dungeon GameObject reference into the window to solve the issue
* **Save to Prefab** - Takes savePath and fileName, then saves the dungeon to a prefab at <Save Path> + "/" + fileName + ".prefab"

The resulting prefab should have the following hierarchy architecture with dungeon assets under Paths and Rooms:

![GameObject Structure](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/f13cbbbd-4920-4256-a910-5e7606d4e954)
