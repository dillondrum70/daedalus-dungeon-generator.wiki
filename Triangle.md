# Description

This class stores data defining a triangle with three points.  It also contains methods that allow conversion between triangles and edges.

# Constructors

|Name |Description |
|:---|:---|:---|
|Triangle(Vector3 newPointA, Vector3 newPointB, Vector3 newPointC) |Constructor for the class that takes in three points. |

# Private Properties



# Public Properties

|Name |Type |Description |
|:---|:---|:---|
|isValid |bool |Only used in tetrahedralization, checks if the triangle is valid for tetrahedralization. |
|pointA |Vector3  |First point in triangle. |
|pointB |Vector3  |Second point in triangle. |
|pointC |Vector3  |Third point in triangle. |
|circumCircle |[[Circumcircle]] |Defines the circumcircle on which all three points of this triangle lie. |

# Private Methods



# Public Methods

