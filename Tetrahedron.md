# Description

This class contains four points that describe a tetrahedron which is made up of four triangles and six edges.

# Public Properties

|Name |Type |Description |
|:---|:---|:---|
|isInvalid |bool |Only used in tetrahedralization to check if it is a valid tetrahedron.
|pointA |Vector3 | First point in tetrahedron. |
|pointB |Vector3 | Second point in tetrahedron. |
|pointC |Vector3 | Third point in tetrahedron. |
|pointD |Vector3 | Fourth point in tetrahedron. |
|circumSphere |[[Circumsphere]] |The circumsphere of the current tetrahedron on which all four points lie. |

# Constructors

|Name |Description |
|:---|:---|
|Tetrahedron(Vector3 newPointA, Vector3 newPointB, Vector3 newPointC, Vector3 newPointD) |Sets points within class as the passed points. |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
|CircumsphereContainsPoint(Vector3 point) |bool |Checks if circumsphere contains the supplied point. |
|GetEdges() |[[Edge]] |Creates an array of edges from vertices. |
|ContainsEdge([[Edge]] edge) |bool |Check if edge is in tetrahedron by constructing edges from vertices. |
|GetTriangles() |[[Triangle]][]| Creates an array of triangles from vertices. |
|ContainsTriangle([[Triangle]] tri) |bool |Checks if tetrahedron contains triangle. |
|ContainsVertex(Vector3 vert) |bool |Checks if any of the vertices of the tetrahedron match the passed point. |
|DrawGizmos() |void |Draws tetrahedron when called from a components `OnDrawGizmos()` function. |