This section will deal with explaining what the various _Operations_ do. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes.

### Cursor:

This operation is concerned with placing the **Cursor** according to the various operators. it can place the Cursor by _Absolute_ coordinates, _Delta_ Coordinates, _Directional_ Coordinates and either relative to its current position or an _Active_ vertex, or Object.

### Pivot Point:

This operation is concerned with placing the **Pivot Point** according to the various operators. it can place the Cursor by _Absolute_ coordinates, _Delta_ Coordinates, _Directional_ Coordinates and either relative to its current position or an _Active_ vertex, or Object.

### Move:

This operation is concerned with moving Geometry, or Objects according to the various operators. geometry can be moved by _Absolute_ coordinates, _Delta_ Coordinates, _Directional_ Coordinates. in Edit mode, selected geometry is moved, in Object Mode selected Objects are moved.

_Example 1_: Move selected geometry 0.8 units at 34 degrees in front view, Set Operation to _Move_, set Working Plane to _Front(X-Z)_, set Distance to 0.8, set angle to 34, select geometry, click _Direction_ button.

![Move Geometry](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_18.png)

_You can see the geometry Before and After the move._

### New Vertex:

This operation is concerned with placing a New Vertex according to the various operators, the new vertex is set selected so it can then be manipulated.

_Example 1:_ Place a New Vertex and the intersection of two edges, set Operation to _New Vertex_, set Working Plane to _Front(X-Z)_, select two edges, click _Intersect_ button.

![New Vertex](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_19.png)

_A new Vertex has been placed at the intersection of the two Edges._

### Extrude Vertices:

This operation only extrudes the vertices from selected geometry, so if you select a Face, and use this operation, only the vertices of the face will be extruded. this can also be used to "chase" a single vertex around a path, for example the edge of a complex bracket.

_Example 1_: Extrude the vertices of a face, set operation to _Extrude Vertices_, select the face, set some delta offsets, click _Delta_ button.

![Extrude Vertices](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_20.png)

_Only the Vertices from the Face have been extruded as edges._

### Split Edges:

This operation will split edges according to the operator you use. It will result in the face having one more vertex per operation, so a quad becomes a 5 sided Ngon. This initial split point is halfway along the chosen edge(s). If the system detects that you are going to split connecting edges of a face, which would ruin the topology, an error is given and the operation does not complete.

_Example 1_: Split the edge of a face at 25% of the way along it, set Operation to _Split_, set Percent to 25, select one edge, click _Percent_ button.

_Example 2_: Split two edges of an extruded prism and move the split 0.8 in X, 0.4 in Z, set Operation to _Split_, set Working Plane to _Front(X-Z)_, set X to 0.8 & Z to 0.4, select two edges, click _Delta_ button.

![Split](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_21.png)

_You can see Before and after of the two examples described above._

### Duplicate Geometry:

This operation will duplicate geometry according to which operator is chosen.

_Example 1_: Duplicate selected geometry 3 units at 78 degrees in front view, set Operation to _Duplicate Geometry_, set working plane to _Front(X-Z)_, set Distance to 3 & Angle to 78, click _Direction_ button.

![Duplicate Geometry](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_22.png)

_You can see Before and After states of a Duplication._

### Extrude Geometry:

This operation will extrude geometry, not just the vertices as with Extrude Vertex, but faces and edges as well.

_Example 1_: Extrude selected face 1 in X, 0.5 in Y and 0.6 in Z, set Operation to _Extrude Geometry_, set Working Plane to _Front(X-Z)_, set X, Y & Z to 1,0.5,0.6 respectively, click _Delta_ button.

![Extrude Geometry](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_23.png)

_You can see the Top Face has been Extruded in all three axes as one operation._
