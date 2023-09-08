## Overview

A minimum spanning tree is the tree that connects all nodes in a graph while travelling the least distance overall.  I used Kruskal's Algorithm.

![MST Example 1](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/ed555400-c66e-470e-a32a-2fe8d3cd26b7)

![MST Example 2](https://github.com/dillondrum70/GPR340-Dungeon_Generation/assets/70776550/4c8e5fbf-35cc-4819-ae4a-d9eacc527aba)

## Process

1. Sort all edges in the graph from shortest to longest.

2. Begin adding the shortest edges to the tree.  If a cycle is formed in the graph, discard the edge being inserted.

3. Repeat this process until all edges are visited.

