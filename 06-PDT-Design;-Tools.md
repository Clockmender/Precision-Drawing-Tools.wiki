The Menu for PDT Tools:

![PDT Tools](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_7.png)

This section of the menu deals with the Tools, which work with their own variables, in some cases, they also use the Working Plane.

### Set A/D 2D:

This button is used to measure the angle relative to horizontal in the Working Plane subtended by two vertices, or two objects. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is important, because, if set to _View_, the output will be calculated relative to the views local axes, however the view is oriented, otherwise it works with the global axes for the view.

Output: Sets the Distance, Angle, X, Y & Z input variables.

Selection: in Edit Mode select two vertices with your mouse, the Active vertex is considered to be the centre of rotation, or fulcrum point. In Object Mode the Active object is similarly considered.

_Example 1_: Set the Input variables to two vertices in Edit Mode in Front view, set _Working Plane_ to Front, select the rotational vertex, select the centre vertex. The Distance variable is set to the apparent separation fo the two vertices in the front view, the Angle is set to the apparent angle relative to horizontal in the front view, the X, Y & Z inputs are set to the delta offset between the two vertices in the _view_ axes.

_Example 2_: Set the Input variables to two objects in Object Mode in Top view, set _Working Plane_ to Top(X-Y), select the rotational object, select the centre object. The Distance variable is set to the apparent separation of the two objects in the top view, the Angle is set to the apparent angle relative to horizontal in the top view, the X, Y & Z inputs are set to the delta offset between the two vertices in the _view_ axes.

![2D Measure](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_8.png)

_Parameters set from two Vertices in Front Working Plane._


### Set A/D 3D:

This button is used to measure the angle subtended by three vertices, or three objects. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is irrelevant because the angle is calculated in 3D space.

Output: Sets the Distance, Angle, X, Y & Z input variables.

Selection: in Edit Mode select three vertices with your mouse, the Active vertex is considered to be the centre of rotation, or fulcrum point. In Object Mode the Active object is similarly considered.

_Example 1_: Set the Input variables to three vertices in Edit Mode, select the two rotational vertices, select the centre vertex. The Distance variable is set to the real separation of the first vertex and centre vertex in the front view, the Angle is set to the real angle between the three vertices, X, Y & Z inputs are set to the delta offset between the first and centre vertices.

_Example 2_: Set the Input variables to three objects in Object Mode, select the two rotational objects, select the centre object. The Distance variable is set to the real separation of the first vertex and centre vertex in the front view, the Angle is set to the real angle between the three vertices, X, Y & Z inputs are set to the delta offset between the first and centre objects.

### Join 2 Vertices:

This button is used to join two disconnected vertices that do not form part of the same face. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is irrelevant. This Tool works only in Edit Mode.

Selection: Select two vertices by any method.

Example_1: Join two vertices, select two vertices that do not form part of the same face. If the vertices do form part of the same face you should use the standard Blender _Join_ command (hotkey j).

![Join 2 Verts](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_9.png)

_The two Vertices have been joined to form, in this case, a Closed Loop, Before on the Left, After on the Right._

### Origin To Cursor:

This button is used to set the Object Origin to the current Cursor location. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is irrelevant. This Tool works in Edit & Object Modes.

Selection: None required in Edit Mode, select one object in Object Mode.

_Example 1_: Set Object Origin to 1,3,2 in Edit Mode, set X, Y & Z inputs to 1,3,2 respectively, set _Operation_ to Cursor, click _Absolute_ button to move cursor. Click _Origin To Cursor_ Tool, Origin is moved, but geometry is not moved from its absolute position in World Space.

### Taper:

This button is used to set the Object Origin to the current Cursor location. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is irrelevant. This Tool works only in Edit Mode.

Uses: Move/Rot Axis Selector.

Selection: Select vertices to be moved, then select fulcrum vertex with SHIFT+Mouse, active vertex is considered the rotational centre.

_Example 1_: Taper the end of a cube in front view - 25 degrees, set Angle to -25 degrees (25 degrees clockwise), select all vertices to be tapered, SHIFT+Mouse select centre of rotation point vertex, set Move/Rot selector to _RotY,MovX_, set Working Plane to Front(X-Z), click _Taper_.

The significance of _RotY,MovX_ is that the Y axis is used as the rotation axis and vertices will be moved along the X axis, in View _Working Plane_ Mode, remember these are then _Local_ axes, not _Global_ ones.

![Taper 1](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_10.png)

_Before, the face is at 90 degrees to horizontal._

![Taper 2](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_11.png)

_After the face is now at 65 degrees to horizontal._

### Intersect All:

This button is used to cut edges at any point they intersect with other selected edges. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is irrelevant. This Tool works only in Edit Mode.

Selection: Select a set of Edges by any method.

_Example 1_: Cut a set of edges at every point where they overlap, or intersect, select required edges, click _Intersect All_ button.

![Intersect All 1](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_12.png)

_Selected Edges Before._

![Intersect All 1](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_13.png)

_Selected Edges After, some have been removed._

![Intersect All 3](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_14.png)

_Selected Edges After Extrusion._

### Bisect:

This button is used to form a Bisecting Edge between two other co-planar edges. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is irrelevant. This Tool works only in Edit Mode.

Selection: Select two Edges by any method.

_Example 1_: Bisect two edges, select 2 co-planar edges, click _Bisector_ button.

![Bisector](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_15.png)

_Bisected Edges, Before on Left, After on Right, you can see both Bisectors have been drawn._

### Edge To Face:

This button is used to project an edge to its intersection with a disconnected face. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is irrelevant. This Tool works only in Edit Mode.

Selection: Select only one edge and one disconnected face.

The intersection point need to lie within the area of the face.

Example_1: Extend one edge to a disconnected face, select one edge and one face, click Edge To Face.

![Edge To Face](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_16.png)

_Edge Extended, Before on Left, After on Right._

### Fillet:

This button is used to fillet the corners of geometry, either closed edge loops, or edges. You can see a full list of available options in the table on [Page 3](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/3-Before-You-Begin.) of this Wiki for both Edit and Object modes. Here the _Working Plane_ setting is irrelevant. This Tool works only in Edit Mode.

Uses:  Radius, Segments & Profile inputs & Use Vertices checkbox.

Selection: Any number of vertices, or edges by any method.

The Profile settings is the same as for Blender Bevel command, i.e. ranges from 0 to 1, 0.05 is a convex fillet, 0.5 is a concave fillet.

Example 1: Fillet a closed loop of edges at each corner radius 0.5, 6 segments, profile 0.5, select corner vertices to be filleted, set _Radius_ to 0.5, set _Segments_ to 6, set Profile to 0.5, check Use Vertices.

![Fillet 1](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_17.png)

_The image shows two Before and Afters, in the bottom set Use Vertices was checked, in the top set it was not, this is how to fillet edges._

![Fillet 2](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_design_24.png)

_Another Before and After, you can see the settings used to produce this._

Tip! Using an **even** number of segments will result in better topology (no tris) where three bevels meet at 90 degree offsets, for example.
