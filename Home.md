_Notice:  The documentation for this project is currently under construction_

# Overview

Daedalus Dungeon Generator is a plugin for Unity that can generate random dungeons using prefabs as puzzle pieces and assembling them inside a grid using Delaunay Tetrahedralization to determine efficient connections between rooms and A* to trace paths between  rooms.  This is a solo project.

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/633241fd-ebcd-49bb-bc53-d74dcc2e19c9)

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/cd0cf4f9-b2af-4994-82d3-b9db0a2418a0)

# Intent

This project was made as a final project for my AI in Games course at Champlain College.  I decided later on that the project could be helpful to others so I decided to clean it up, add some editor tools to expand its use cases, and add documentation to make it easier to use and learn.  In the future, I may revisit some features to optimize them and add extra functionality.

# Design

High level overviews of specific concepts

### [[Delaunay Tetrahedralization]]

### [[Minimum Spanning Tree]]

### [[A* Pathfinding]]

# [[Process]]

# [[Editor Tool]]


# Classes

### Runtime

* DungeonGenerator <- Entry point for the project

* Room

* AStar
  * AStarNode
  * Directions

* Grid
  * Cell
  * CellTypes

* DelaunayTriangulation
  * Edge
  * Triangle
  * Tetrahedron
  * Circumcircle
  * Circumsphere

* MinumumSpanningTree

* PriorityQueue

### Editor

* SaveDungeonEditor

### Sample

* DemoClass

* CameraOrbit

* PlayerMovement





