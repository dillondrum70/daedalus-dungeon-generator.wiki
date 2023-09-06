# Overview

This page covers what steps DungeonGenerator takes to achieve its goal.

# Steps

### 1. Grid

The first part of the project that acts as the backbone for everything else is the Grid component.  This stores the state of all cells in the dungeon that way they can later be populated with assets.

![Grid Debug Draw](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/00a45fe7-3799-4775-8ed8-c33ee8c574f4) 

### 2. Place Rooms

Rooms of various sizes are spawned at random locations within the grid.  We spawn Room prefabs and scale them to fit the grid cell.  If you would like to modify the room's assets, you can visit the Room prefab and swap them out.  Then those assets will be instantiated in place of room cells.

![Randomly Placed Rooms](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/00d3cc80-a759-43bb-8925-94f66facca4c)

### 3. Delaunay Tetrahedralization

Delaunay Tetrahedralization is executed on the rooms treating their centers as the points in the graph.  These will later be used to create a layout of streamlined hallways.

![A Tetrahedron](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/2e1feaf8-254a-4635-94c4-955492fff7a1)

![Tetrahedralized Dungeon](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/46ef57c0-4e03-4255-b2ba-18248823fe43)

### 4. Minimum Spanning Tree & Random Hallways

Using the graph of all edges in the Delaunay Tetrahedralization,  we create a Minimum Spanning Tree of the different edges in said graph.  This way, players in this dungeon will have a fairly directed path throughout the entire dungeon (rather than needing to take long, winding hallways).  We store the edges excluded from the minimum spanning tree to then add a specific percentage back to the graph.  The amount of extra random hallways can be controlled under DungeonGenerator with extraHallwaysFactor.  These extra random hallways add some choice for the player so that there are multiple paths one can take to get to each room in the dungeon.

![MST Example 1](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/ed555400-c66e-470e-a32a-2fe8d3cd26b7)

![MST Example 2](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/4c8e5fbf-35cc-4819-ae4a-d9eacc527aba)

The green line represents the MST.

### 5. A*

After determining which rooms are connected, we loop through each edge (hallway), start at one end, and use A* to pathfind to the other end of the hallway.  The algorithm uses stairs to move upwards.  We use Manhattan Distance as our heuristic for finding H since we can only move in one of the four cardinal directions from any hallway and straight up or down since stairwells include 2 cells vertically.  There are also some extra generation rules we use like forcing paths to end on the same Y level in the grid as the room rather than ending above or below the target cell in the room.

![Dungeon Without Stairs](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/5cac1d31-2d9a-46aa-8f3c-d65d150fd68c)

Without stairs, the hallway cells are disconnected.

![Dungeon With Stairs](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/92ca9408-b8a1-4401-a480-66e1f9e8a55a)

* Red - Hallway
* Blue - Stairs
* Green - Space above staircase so player as room to climb the staircase

### 6. Place Assets

The last step is to place assets.  While many of the assets reside within the prefabs for rooms, hallways, and stairs that are placed earlier, there are other assets not part of those prefabs.  Walls and pillars are the main assets not placed during generation until this step.  Walls because depending on what the surrounding cells are, some hallways and room cells might not have walls on certain sides.  Pillars are placed here instead of in prefabs because stair cases must be rotated to face the correct direction.  This means that if the quartered sections of the pillars in the corners of room prefabs are not of order 4 symmetry, then the meshes will not line up properly causes graphical errors.  Having a separate step for pillars allows for more freedom on the art side.

![Asset Placement](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/396a875d-4641-4b5e-a2e2-a660087bd332)