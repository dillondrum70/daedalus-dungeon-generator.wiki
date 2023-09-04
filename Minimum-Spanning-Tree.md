## Overview

A minimum spanning tree is the tree that connects all nodes in a graph while travelling the least distance overall.  I used Kruskal's Algorithm.

## Process

1. Sort all edges in the graph from shortest to longest.

2. Begin adding the shortest edges to the tree.  If a cycle is formed in the graph, discard the edge being inserted.

3. Repeat this process until all edges are visited.

