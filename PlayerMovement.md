_Inherits from `MonoBehavior`_

# Description

Controls player movement in first person view in play mode.

# Private Properties

|Name |Type |Description |
|:---|:---|:---|
|turnSpeed |float |Speed at which the player yaws. |
|lookDownMaxAngle |float |Maximum angle at which the player can look down.  Measured in degrees. |
|lookUpMaxAngle |float |Maximum angle at which the player can look up.  Measured in degrees. |
|freezeCam |bool |Freezes camera rotation.  Used for debug and other purposes. |
|moveSpeed |float |Speed at which player moves. |
|maxUpwardMoveAngle |float |Max angle a surface can be for a player to be able to walk up it.  Measured in degrees. |
|forwardDir |Vector3 |Initialized as `Vector3.forward` and is calculated based on colliders the player is on to help calculate which direction their move forces should be applied (i.e. up a slope). |
|rightDir |Vector3 |Initialized as `Vector3.right` and is calculated based on colliders the player is on to help calculate which direction their move forces should be applied (i.e. up a slope). |
|rb |Rigidbody |Reference to rigidbody component. |
|colliders |List< Collision > |Colliders the player is in contact with, used to calculate vertical movement direction. |
|rotY |float | Used to calculate first person camera rotation. |

# Overrides

|Name |Return Type |Description |
|:---|:---|:---|
|PlayerStart() |void |Sets up references for camera and rigidbody, locks cursor to window. |
|Update() |Handles all player movement and rotation as well as inputs pertaining to those features. |
|OnCollisionStay(Collision collision) |void |Handles addition of colliders to list of colliders used for calculating movement direction. |
|OnCollisionExit(Collision collision) |void |Resets forwardDir and rightDir when exiting a collision. |