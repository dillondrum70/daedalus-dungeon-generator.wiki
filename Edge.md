# Description

This class represents an edge of a triangle, tetrahedron, or other shape and is mainly characterized by two points that describe a line between them.

# Constructors

|Name |Description |
|:---|:---|
|Edge(Vector3 newPointA, Vector3 newPointB) |Constructor that takes in points. |

# Private Properties

|Name |Type |Description |
|:---|:---|:---|
|magnitude |float |Cached magnitude of the points for speed reasons.  The edge points should never change once set. |

# Public Properties

|Name |Type |Description |
|:---|:---|:---|
|pointA |Vector3 |First point in Edge. |
|pointB |Vector3 |Second point in Edge. |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
|Edge(Vector3 newPointA, Vector3 newPointB) |- |Constructor that takes in points. |
|SqrLength() |float |Returns the sqrMagnitude of the edge. |
|Length() |float |Returns the flat disatance between both points in the edge. |


# Overloads

|Name |Return Type |Description |
|:---|:---|:---|
|Equals([[Edge]] e) |bool |Compares `e` to `this` using == operator. |
|GetHashCode() |int |Returns the XOR of the hash code of both points. |
|IEquatable< [[Edge]] >.Equals([[Edge]] b) |bool |Override of IEquatable<T>.Equals that uses == operator. |
|CompareTo([[Edge]] other) |Compares the magnitude of each edge. |

# Operators

|Name |Return Type |Description |
|:---|:---|:---|
|operator ==([[Edge]] lhs, [[Edge]] rhs) |bool |Compares points to each other, allows for backwards edges to equal forward edges (flipped points). |
|operator !=([[Edge]] lhs, [[Edge]] rhs) |bool |Inverse of == operator. |