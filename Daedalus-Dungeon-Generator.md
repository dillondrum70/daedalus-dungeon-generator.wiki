# Overview

Daedalus Dungeon Generator is a plugin for Unity that can generate random dungeons using prefabs as puzzle pieces and assembling them inside a grid using Delaunay Tetrahedralization to determine efficient connections between rooms and A* to trace paths between  rooms.  This is a solo project.

# Intent

This project was made as a final project for my AI in Games course at Champlain College.  I decided later on that the project could be helpful to others so I decided to clean it up, add some editor tools to expand its use cases, and add documentation to make it easier to use and learn.  In the future, I may revisit some features to optimize them and add extra functionality.

# Design

High level overviews of specific concepts

### [[Delaunay Tetrahedralization]]

Delaunay Tetrahedralization is a method of adding points to a graph and connecting them with lines in such a way that they form triangles, no lines overlap, and and the angles formed by said triangles are as large as possible (avoiding highly acute, small angles that cause lines to be close together).

A simpler algorithm is Delaunay Triangulation which operates in two dimensions making it easier to explain.  Where points in a tetrahedralization are contained by a tetrahedron's circumsphere, triangulation uses the circumcircle of triangles.

### Minimum Spanning Tree

### A* Pathfinding

### Lights

# Process

### Grid

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/00a45fe7-3799-4775-8ed8-c33ee8c574f4) 

### Place Rooms

### Delaunay Tetrahedralization

### Minimum Spanning Tree

### A*

### Place Assets

# Classes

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





