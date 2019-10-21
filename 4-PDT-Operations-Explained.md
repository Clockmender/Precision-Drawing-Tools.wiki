This section will deal with explaining what the various _Operations_ do. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes.

## Cursor:

This operation is concerned with placing the **Cursor** according to the various operators. it can place the Cursor by _Absolute_ coordinates, _Delta_ Coordinates, _Directional_ Coordinates and either relative to its current position or an _Active_ vertex, or Object.

## Pivot Point:

This operation is concerned with placing the **Pivot Point** according to the various operators. it can place the Cursor by _Absolute_ coordinates, _Delta_ Coordinates, _Directional_ Coordinates and either relative to its current position or an _Active_ vertex, or Object.

## Move:

This operation is concerned with moving Geometry, or Objects according to the various operators. geometry can be moved by _Absolute_ coordinates, _Delta_ Coordinates, _Directional_ Coordinates. in Edit mode, selected geometry is moved, in Object Mode selected Objects are moved.

_Example 1_: Move selected geometry 0.8 units at 34 degrees in front view, Set Operation to _Move_, set Working Plane to _Front(XZ)_, set Distance to 0.8, set angle to 34, select geometry, click _Direction_ button.

![Move Geometry](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_18.png)

_You can see the geometry Before and After the move._

## New Vertex:

This operation is concerned with placing a New Vertex according to the various operators, the new vertex is set selected so it can then be manipulated.

_Example 1:_ Place a New Vertex and the intersection of two edges, set Operation to _New Vertex_, set Working Plane to _Front(XZ)_, select two edges, click _Intersect_ button.

![Move Geometry](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_19.png)

_A new Vertex has been placed at the intersection of the two Edges._

## Extrude Vertices:

This operation only extrudes the vertices from selected geometry, so if you select a Face, and use this operation, only the vertices of the face will be extruded. this can also be used to "chase" a single vertex around a path, for example the edge of a complex bracket.

_Example 1_: Extrude the vertices of a Face, set operation to _Extrude Vertices_, select the face, set some delta offsets, click _Delta_ button.

![Move Geometry](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_20.png)

_Only the Vertices from the Face have been extruded as edges._

