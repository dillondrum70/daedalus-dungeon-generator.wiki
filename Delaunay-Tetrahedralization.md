## Overview

Delaunay Tetrahedralization is a method of adding points to a three dimensional graph and connecting them with lines in such a way that they form triangles, no lines overlap, and and the angles formed by said triangles are as large as possible (avoiding highly acute, small angles that cause lines to be close together).

## Triangulation

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/ad917907-18c0-4fd0-8b91-bed812388ae4)
[1]

A simpler algorithm is Delaunay Triangulation which operates in two dimensions making it easier to explain.  Where points in a tetrahedralization are contained by a tetrahedron's circumsphere, triangulation uses the circumcircle of triangles.  For reference, a tetrahedron is a shape comprised of four triangles and four points total.

## Process

1. Create a triangle that encompasses every point.

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/e8dac3e3-747e-45b0-9053-e3b24e22f302)
[2]

2. Create new triangles from edges if the added point lies within an existing triangle's circumcircle.

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/5e63f994-61d7-4326-af2b-5f01b802f1bb)
[2]

3. Remove edges shared by more than one circumsphere to prevent lines from overlapping.

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/0acc0f8c-7685-453d-8c4f-b7930163d5c4)
[2]

![image](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/0b9e7898-e7d8-4936-84d8-f8e35d8ae1de)
[2]

4. Repeat until all points are added to the graph.

5.  Remove all edges connected to the super-triangle.

## Image Citations

1. Inductiveload.  A Delaunay triangulation of a random set of 100 points in a plane. 13 Apr. 2007. Wikipedia, Self-Published, https://en.wikipedia.org/wiki/Delaunay_triangulation#/media/File:Delaunay_Triangulation_(100_Points).svg. Accessed 4 Sept. 2023. 

2. SCIco, director. Delaunay Triangulation. YouTube, YouTube, 9 May 2020, https://www.youtube.com/watch?v=GctAunEuHt4&amp;ab_channel=SCIco. Accessed 4 Sept. 2023. 






