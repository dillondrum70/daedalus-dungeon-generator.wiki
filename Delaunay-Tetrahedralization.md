## Overview

Delaunay Tetrahedralization is a method of adding points to a three dimensional graph and connecting them with lines in such a way that they form tetrahedrons (synonymous with tetrahedrals), no lines overlap, and and the angles formed by edges from said tetrahedronsare as large as possible (avoiding highly acute, small angles that cause lines to be close together).

## Triangulation

![Example Plot](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/76f107db-d59c-4a55-bbbd-2f1943ba7067)
[1]

A simpler algorithm is Delaunay Triangulation which operates in two dimensions making it easier to explain.  Where points in a tetrahedralization are contained by a tetrahedron's circumsphere, triangulation uses the circumcircle of triangles.  For reference, a tetrahedron is a shape comprised of four triangles and four points total.

## Triangulation Process

1. Create a triangle that encompasses every point.

![Super Tetrahedron](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/c5d61f86-3e33-473c-b8f4-cb262f92b44a)
[2]

2. Create new triangles from edges if the added point lies within an existing triangle's circumcircle.

![First Point](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/ee51d7b9-532c-4c4f-bf8d-722fbd853a06)
[2]

3. Remove edges shared by more than one circumsphere to prevent lines from overlapping.

![Second Point](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/e10b6075-2913-4512-bf00-31f747bf14b9)
[2]

![Edge Removal](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/90aa6b97-7ff2-436e-8820-d7e074bf11dc)
[2]

4. Repeat until all points are added to the graph.

5.  Remove all edges connected to the super-triangle.

## Tetrahedralization

Tetrahedralization is very similar to Triangulation.  It adds an extra dimmension.  Where a triangle is three edges, a tetrahedron is four triangles.  Hallways won't cross due to this process and closer rooms will be connected rather than rooms on opposite corners for example.

![A Tetrahedron](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/4b54e3de-4b9c-46bc-9ac5-4236f401c5d0)
[3]

![Tetrahedralized Dungeon](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/945ac73d-59b5-49a8-bbb0-439588fbbc65)
[3]

## Errors

Degenerate Tetrahedrons - Tetrahedrons become degenerate as the four points that comprise them approach the same plane.  This causes their circumsphere to grow exponentially until it is undefined as they lie on the same line.  Degenerate Triangles are a similar issue in Triangulation when the three points lie on the same line.  This phenomenon can cause the algorithm to fail.  Currently, there is not case to handle this issue, however it is a rare occurence and typically will only throw off the resulting tetrahedralization slightly.

## Image Citations

1. Inductiveload.  A Delaunay triangulation of a random set of 100 points in a plane. 13 Apr. 2007. Wikipedia, Self-Published, https://en.wikipedia.org/wiki/Delaunay_triangulation#/media/File:Delaunay_Triangulation_(100_Points).svg. Accessed 4 Sept. 2023. 

2. SCIco, director. Delaunay Triangulation. YouTube, YouTube, 9 May 2020, https://www.youtube.com/watch?v=GctAunEuHt4&amp;ab_channel=SCIco. Accessed 4 Sept. 2023. 

3. Taken directly from the project in its early stages.




