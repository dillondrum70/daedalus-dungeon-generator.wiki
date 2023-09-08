_Implements `IEquatable< [[Edge]] >` and `IComparable< [[Edge]] >`_

# Description

This static class is used to execute Delaunay Tetrahedralization on a list of points.

# Public Methods

### Static

|Name |Return Type |Description |
|:---|:---|:---|
|FindCircumCircleCenter([[Triangle]] tri) |[[Circumcircle]] |Finds circumcircle of passed triangle and returns it. |
|FindCircumCircleCenter(Vector3 pointA, Vector3 pointB, Vector3 pointC) |[[Circumcircle]] |Finds the circimcirle of passed points which represent a triangle. |
|FindCircumSphereCenter([[Tetrahedron]] tet) |Finds the circumsphere from the passed tetrahedron. |
|FindCircumSphereCenter(Vector3 pointA, Vector3 pointB, Vector3 pointC, Vector3 pointD) |[[Circumsphere]] |Finds the circumsphere given the points that represent a tetrahedron. |
|Tetrahedralize([[Tetrahedron]] superTetrahedron, List<Vector3> pointList) |List< [[Tetrahedron]] >|Derives the tetrahedralization of the list of points underneath the `superTetrahedron`.  These are later used to determine hallways. |