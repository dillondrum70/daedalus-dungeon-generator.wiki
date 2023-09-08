_Implements `IEquatable< [[Triangle]] >`_

# Description

This class stores data defining a triangle with three points.  It also contains methods that allow conversion between triangles and edges.

# Public Properties

|Name |Type |Description |
|:---|:---|:---|
|isValid |bool |Only used in tetrahedralization, checks if the triangle is valid for tetrahedralization. |
|pointA |Vector3  |First point in triangle. |
|pointB |Vector3  |Second point in triangle. |
|pointC |Vector3  |Third point in triangle. |
|circumCircle |[[Circumcircle]] |Defines the circumcircle on which all three points of this triangle lie. |

# Constructors

|Name |Description |
|:---|:---|
|Triangle(Vector3 newPointA, Vector3 newPointB, Vector3 newPointC) |Constructor for the class that takes in three points and calculates the circumcircle's center. |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
|CircumcircleContainsPoint(Vector3 point) |bool |Tests whether or not the given point is within the circumcircle of this triangle. |
|GetEdges() |[[Edge]][] |Creates an array of edges using the points that make up the triangle. |
|ContainsEdge([[Edge]] edge) |bool |Checks if the triangle contains the given edge. |
|DrawGizmos() |void |Called within `OnDrawGizmos()` in components for debugging purposes.  Draws the triangle's edges. |

# Overloads

|Name |Return Type |Description |
|:---|:---|:---|
|Equals(Triangle t) |bool |Overload for Equals function that uses == operator. |
|GetHashCode() |int |Gets the bitwise XOR of the points in the triangle. |

# Operators

|Name |Return Type |Description |
|:---|:---|:---|
|operator ==(Triangle lhs, Triangle rhs) |bool |Tests the equivalence of points, which points are in which variables (i.e. pointA vs pointB) does not matter as long as the same three points are contained in each triangle in some form. |
|operator !=(Triangle lhs, Triangle rhs) |bool | The inverse of the == operator. |
