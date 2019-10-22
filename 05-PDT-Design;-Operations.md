The Menu for Operations:

![Operations](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_1.png)

This section of the menu deals with **Operations** and works with inputs from the **Variables** box.

### Absolute:

This button is used to place the Cursor, Pivot Point, New Vertex, etc. to Absolute (Global Coordinates). You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes.

Uses: X, Y & Z inputs from the Variables section as Absolute Values.

Selection: No selections are required, other than to manipulate geometry, or objects.

_Example 1_: Place Cursor at XYZ = 1,4,3 - Select _Cursor_ Operation, set X to 1, Y to 4, Z to 3 - Cursor is moved to these coordinates.

_Example 2_: Move Selected Object to 6,4,6 - Select _Move_ Operation, set X to 6, Y to 4, Z to 6 - Selected Object is moved to these coordinates.

### Delta:

This button is used to place the Cursor, Pivot Point, New Vertex, etc. to Delta (Incremental Coordinates). You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is important, because, if set to _View_, the interpretation of the Delta inputs, consisting of 3-axis coordinates, is in the view's _local_ axes, otherwise they are considered to be along the _global_ axes.

Uses: X, Y & Z inputs from the Variables section as Absolute Values.

Selection: In Edit Mode an Active vertex is required, this must be selected with the mouse, for many operations, others may be selected to manipulate geometry. In Object mode the same applies, but instead of _active_ vertex, an _active_ object.

_Example 1_: Place Cursor at 1,0,1 away from Selected Vertex, Set _Cursor_ Operation, set X to 1, Y to 0, Z to 1 - Cursor is placed at this offset from selected vertex.

_Example 2_: Place New Vertex at 1,0,1 away from Selected Vertex, Set _New Vertex_ Operation, set X to 1, Y to 0, Z to 1 - A New Vertex is placed at this offset from the selected vertex.

### Direction:

This button is used to place the Cursor, Pivot Point, New Vertex, etc. to Directional (Polar Coordinates). You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is critical to the interpretation of the Directional Inputs, consisting of a _Distance_ and an _Angle_, assumed to be in the view's local axes if in _view_ mode, or along the axes defined by the view setting; X & Y in the case of _Top_, etc.

Uses: Direction & Angle inputs and Flip Angle checkbox.

Checking **Flip Angle** check box will cause angle to flip 180 degrees.

Selection: In Edit Mode an Active vertex is required, this must be selected with the mouse, for many operations, others may be selected to manipulate geometry. In Object mode the same applies, but instead of _active_ vertex, an _active_ object.

_Example 1_: Place Cursor 1.6 units at -46.25 degrees from selected vertex in Front view. Set Plane to **Front(X-Z)**, set _Cursor_ Operation, set Distance to 1.6, set Angle to -46.25 - Cursor is placed at this offset relative to XZ plane.

_Example 2_: Move an Object(s) 2 units at 35.6 degrees in the Top View Pane. Set Plane to **Top(X-Y)**, set _Move_ Operation, set Distance to 2, set Angle to 35.6 - Selected Object(s) are moved at this offset relative to XY plane.

![New Vertex](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_2.png)

_Here a new vertex has been placed 1 unit in X and 1 unit in Z away from the selected vertex at the corner of the mesh, using the **Delta** Button, the new vertex is shown as Active._

### Percent:

This button is used to place the Cursor, Pivot Point, New Vertex, etc. to a Percentage value between two locations. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. The _Working Plane_ option is ignored as the two locations are considered in 3D space.

Uses: Percent input & Flip % checkbox.

Selection: Either two vertices, or two objects, can be bulk selected.

_Example 1_: Place Cursor at 45% of the separation between two vertices - Select _Cursor_ Operation, set Percent to 45 - Cursor is moved to 45% of the distance from the first vertex in your blend file, use Flip % to measure from the other vertex.

_Example 2_: Move Active Object to 25% of separation between itself and one other object - Select _Move_ Operation, set Percent to 25 - Selected Object is moved to 25% of the distance between the two objects starting from the active object, use Flip % to measure from the other object.

### Normal:

This button is used to place the Cursor, Pivot Point, New Vertex, etc. to a point where one location would intersect normally with two other locations. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. The _Working Plane_ option is ignored as the two locations are considered in 3D space.

Uses: All/Active checkbox.

Selection: Either three vertices including one Active vertex, or three objects including one Active object.

Checking All/Active checkbox will cause all _selected_ vertices, or objects to be affected in any of the geometry manipulators, otherwise only active vertex, or object is affected.

_Example 1_: Place Cursor at Normal intersection of 1 vertex with two others - Select _Cursor_ Operation, select two vertices representing a line, select third (active) vertex.

_Example 2_: Move Active Object at Normal intersection of Active Object with two others - Select _Move_ Operation, select two objects representing a line, select third (active) object.

![Normal Intersection](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_3.png)

_Cursor placed at Normal Intersection._

### Arc Centre:

This button is used to place the Cursor, Pivot Point, New Vertex, etc. to a point where one location would intersect normally with two other locations. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. The _Working Plane_ option is ignored as the three locations are considered in 3D space. Sets the _Distance_ input to the radius of the arc described by the three locations

Uses: All/Active checkbox.

Selection: Either three vertices, or three objects, can be bulk selected.

Checking All/Active checkbox will cause all _selected_ vertices, or objects to be affected in any of the geometry manipulators, otherwise only active vertex, or object is affected.

_Example 1_: Place Cursor at the Centre of an Arc drawn through three vertices - Select _Cursor_ Operation, select three vertices.

_Example 2_: Move Active Object to the Centre of an Arc drawn through three vertices - Select _Move_ Operation, select three objects, Active object is moved to Arc Centre.

![Arc Centre](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_4.png)

_Cursor Placed at Arc Centre of Selected Vertices._

### Intersection:

This button is used to place the Cursor, Pivot Point, New Vertex, etc. to a point where two imaginary, or real, lines would intersect, as defined by four vertices, two edges, or four objects. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is critical to the calculation of the intersection.

Uses: All/Active checkbox & Order when in Object Mode.

Selection: Either four vertices, two edges, or four objects, vertices must be selected individually in Edit Mode, with the first two representing the first intersection line and the second two the second intersection line if vertices are used.

Checking All/Active checkbox will cause the two _selected_ vertices, or objects, closest to the intersection to be affected in any of the geometry manipulators, otherwise only active vertex, or object is affected. if two _Edges_ are selected, All/Active has no effect and both edges would be cleaned to the intersection in a _Move_ operation for example.

If the objects, or vertices are not co-planar to the Working Plane, the intersection is calculated co-planar to the active feature. For a tapered face at an odd angle to a global plane, Blender tools can be used to orient the view so it is co-planar to your screen, then set _Working plane_ to View.

In Object mode, the Order selector is used to determine which objects represent which intersection line, this has no effect in Edit mode. This is a selector so for example Order 1,2,3,4 with four objects named Bolt1, Bolt2 Bolt3, Bolt4 would first put these in alphabetic order then use Bolt1 & Bolt2 for the first line, then Bolt3 and Bolt 4 for the second line. The order of the line's objects is not important, so 2,1,4,3 would have the same effect and is therefore not listed.

_Example 1_: Place Cursor at the Intersection of two edges in the front view - Select _Cursor_ Operation, set _Working Plane_ to Front, select two edges.

_Example 2_: Move Active Object to the Intersection of imaginary lines drawn through four objects in the Top view - Select _Move_ Operation, set _Working Plane_ to Top, select four objects, set Order, Active object is moved to Intersection.

![Intersection](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_5.png)

_Cursor Placed at intersection of Two Edges._

![Intersection](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_6.png)

_Intersection four Vertices, showing Before on the left and After on the Right, only Active Vertex has been moved._

