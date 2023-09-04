_Notice:  The documentation for this project is currently under construction_

# Overview

Daedalus Dungeon Generator is a plugin for Unity that can generate random dungeons using prefabs as puzzle pieces and assembling them inside a grid using Delaunay Tetrahedralization to determine efficient connections between rooms and A* to trace paths between  rooms.  This is a solo project.

# Intent

This project was made as a final project for my AI in Games course at Champlain College.  I decided later on that the project could be helpful to others so I decided to clean it up, add some editor tools to expand its use cases, and add documentation to make it easier to use and learn.  In the future, I may revisit some features to optimize them and add extra functionality.

# Design

High level overviews of specific concepts

### [[Delaunay Tetrahedralization]]

### [[Minimum Spanning Tree]]

### [[A* Pathfinding]]

# Process

### 1. Grid

The first part of the project that acts as the backbone for everything else is the Grid component.  This stores the state of all cells in the dungeon that way they can later be populated with assets.

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/00a45fe7-3799-4775-8ed8-c33ee8c574f4) 

### 2. Place Rooms

### 3. Delaunay Tetrahedralization

### 4. Minimum Spanning Tree

### 5. Adding random hallways

### 6. A*

### 7. Place Assets

# Classes

### Runtime

* DungeonGenerator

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

* Save Dungeon Editor

### Sample

* DemoClass

* CameraOrbit

* PlayerMovement





