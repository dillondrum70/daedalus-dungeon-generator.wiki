## Overview

A* is a popular pathfinding algorithm often called a "best-first" search that often outperforms all other algorithms currently.  It uses a system of using a Priority Queue to choose the next node to visit based on the value F that is characterized by H + G where H is Manhattan Distance (in this case) to the goal and the distance from the start based on the current path, calculated by incrementing the g value for each node visited.  

Manhattan Distance, one of the heuristics of A* that guides its pathfinding, is calculated by assuming the algorithm can only move in one of the four cardinal directions on a rectangular grid as opposed to "as the crow flies."

This project uses a specialized version of A* in 3D to determine efficient paths for hallways.

![Dungeon Without Stairs](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/87c064eb-5972-4ea1-b1b1-cbeb54fb86f6)

## Stairs

With a 3D version of A*, the addition would normally include just the additional dimension, but for hallways, we need staircases.  As a result, I add 2 cells for staircases where the bottom cell contains the stairs and the upper cell is a space allowing a player to climb the stairs.  The staircases cost 5 H to travel to instead of the standard 1 H of a normal hallway to dissuade the algorithm from needlessly creating stairs.

![Dungeon With Stairs](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/e436ae63-4d07-47c6-ba58-ccd6c5b53b57)

## Process

1. Save a list of open nodes (in a Priority Queue that sorts for the lowest F value) and closed nodes.

2. Start with a given node and pop the node with the least F (closest to goal/shortest path so far) off the open list.  This will be the first node at the beginning.

3. Add the surrounding nodes by visiting all adjacent cells by adding them to the open lists, and add the cell to the visited list.  Stop searching if the next node is the goal.

4. Repeat steps 2 and 3 for each node until the goal is reached.  If open is empty before the goal is reached, then A* failed.  This may happen if there are no empty cells adjacent to a room because other hallways are taking up that space for example.