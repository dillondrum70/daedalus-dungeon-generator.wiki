_Inherits from `MonoBehavior`_

# Description

The component that handles controls for orbiting camera in play mode.

# Private Properties

|Name |Type |Description |
|:---||:---|:---|
|grid |[[Grid]] |Reference to grid component. |
|turnSpeed |float |Speed at which the camera rotates around the center of the dungeon. |
|scrollspeed |float |Speed at which the camera zooms when scrolling. |
|dist |float |Distance away from the dungeon generator that the orbit camera starts at. |
|autoPan |bool |Whether or not the camera automatically rotates around the center of the dungeon. |
|panSpeed |float |How fast the orbit camera rotates around the dungeon. |

# Overrides

|Name |Return Type |Description |
|:---||:---|:---|
|Start() |void |Finds grid component. |
|Update() |void |Handles auto pan and zoom as well as polling for input for manual panning. |