# Description

A bitflag enum stored underneath [[Dungeon Generator]] that stores options for showing:
* Delaunay Tetrahedralization in red
* the map of all hallways in green
* and the minimum spanning tree of those hallways in magenta.

This enum is marked with the [Flags] attribute so you can choose to display as many or as few as you like at once.

|Name |Value |
|:---|:---|
|MIN_SPAN_TREE |1 |
|ROOM_MAP |2 |
|TETRAHEDRALIZATION|4 |