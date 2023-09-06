# Description

A public enum of different types of cells.  This is used to mark the cell as a certain room, hallway, or other type of cell.  Once marked, a cell may be treated differently during the placement of assets.

|Name |Value |Description |
|:---|:---|:---|
|NONE |0 |Has nothing in this cell. |
|ROOM |1 |Has a room in this cell. |
|HALLWAY |2 |Has a hallway in this cell. |
|STAIRS |3 |Has a staircase in this cell. |
|STAIRSPACE |4 |Has the space above a staircase in this cell that enables a player to walk up the stairs (always goes on top of a space marked as STAIRS). |