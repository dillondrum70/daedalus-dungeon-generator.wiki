## Overview

A minimum spanning tree is the tree that connects all nodes in a graph while travelling the least distance overall.  I used Kruskal's Algorithm.

![MST Example 1](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/18a15de9-ab4c-4515-8f00-ccf412d9c8f3)

![MST Example 2](https://github.com/dillondrum70/daedalus-dungeon-generator/assets/70776550/8bb614e6-4964-43af-a639-cfff73b72ed5)

## Process

1. Sort all edges in the graph from shortest to longest.

2. Begin adding the shortest edges to the tree.  If a cycle is formed in the graph, discard the edge being inserted.

3. Repeat this process until all edges are visited.

