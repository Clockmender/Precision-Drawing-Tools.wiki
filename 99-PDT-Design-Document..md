## Precision Drawing Tools (PDT) Design Document.
***

### PDT - Operations & Placements.

This section will list the PDT Design Operations and available **Placements** along with the
appropriate **Inputs**.

**Move Cursor.**

Valid Placements:
Absolute, Delta, Direction, Percent, Normal, Intersect, Arc Centre.

**Inputs:**

+ Absolute: _Cartesian X Y Z._
+ Delta: _Cartesian X Y Z._
+ Direction: _Distance, Angle, Flip Angle._
+ Percent: _Percent (%), Flip Percent._
+ Normal: _None._
+ Intersect: _Order (Object Mode Only)._
+ Arc Centre: _None._

**Selected/Current Mode** is taken into account for Delta & Direction Placements. **Working Plane** is used for Direction Placements. **Flip Angle** causes the angle to be flipped 180 degrees, so 45 becomes -135. **Flip Percent** causes the percentage to be calculated from the opposite end, so 25 could be seen as 75 from the original end point.

**Move Pivot Point.**

Valid Placements:
Absolute, Delta, Direction, Percent, Normal, Intersect, Arc Centre.

**Inputs:**

+ Absolute: _Cartesian X Y Z._
+ Delta: _Cartesian X Y Z._
+ Direction: _Distance, Angle, Flip Angle._
+ Percent: _Percent (%), Flip Percent._
+ Normal: _None._
+ Intersect: _Order (Object Mode Only)._
+ Arc Centre: _None._

**Selected/Current Mode** is taken into account for Delta & Direction Placements. **Working Plane** is used for Direction Placements. **Flip Angle** causes the angle to be flipped 180 degrees, so 45 becomes -135. **Flip Percent** causes the percentage to be calculated from the opposite end, so 25 could be seen as 75 from the original end point.

**Move.**

Valid Placements:
Absolute, Delta, Direction, Percent, Normal, Intersect, Arc Centre.

**Inputs:**

+ Absolute: _Cartesian X Y Z._
+ Delta: _Cartesian X Y Z._
+ Direction: _Distance, Angle, Flip Angle._
+ Percent: _Percent (%), Flip Percent._
+ Normal: _None._
+ Intersect: _Order (Object Mode Only)._
+ Arc Centre: _None._

**Selected/Current Mode** is **NOT** taken into account for Delta & Direction Placements. **Working Plane** is used for Direction Placements. **Flip Angle** causes the angle to be flipped 180 degrees, so 45 becomes -135. **Flip Percent** causes the percentage to be calculated from the opposite end, so 25 could be seen as 75 from the original end point.

**Add New Vertex.**

Valid Placements:
Absolute, Delta, Direction, Percent, Normal, Intersect, Arc Centre.

**Inputs:**

+ Absolute: _Cartesian X Y Z._
+ Delta: _Cartesian X Y Z._
+ Direction: _Distance, Angle, Flip Angle._
+ Percent: _Percent (%), Flip Percent._
+ Normal: _None._
+ Intersect: _Order (Object Mode Only)._
+ Arc Centre: _None._

**Selected/Current Mode** is **NOT** taken into account for Delta & Direction Placements. **Working Plane** is used for Direction Placements. **Flip Angle** causes the angle to be flipped 180 degrees, so 45 becomes -135. **Flip Percent** causes the percentage to be calculated from the opposite end, so 25 could be seen as 75 from the original end point.

**Extrude Vertices.**

Valid Placements:
Absolute, Delta, Direction, Percent, Normal, Intersect, Arc Centre.

**Inputs:**

+ Absolute: _Cartesian X Y Z._
+ Delta: _Cartesian X Y Z._
+ Direction: _Distance, Angle, Flip Angle._
+ Percent: _Percent (%), Flip Percent._
+ Normal: _None._
+ Intersect: _None._
+ Arc Centre: _None._

**Selected/Current Mode** is **NOT** taken into account for Delta & Direction Placements. **Working Plane** is used for Direction Placements. **Flip Angle** causes the angle to be flipped 180 degrees, so 45 becomes -135. **Flip Percent** causes the percentage to be calculated from the opposite end, so 25 could be seen as 75 from the original end point. **All Selected Entities** is used for this operation, if not checked, only the selected vertex is extruded.

**Split Edges.**

Valid Placements:
Absolute, Delta, Direction, Percent.

**Inputs:**

+ Absolute: _Cartesian X Y Z._
+ Delta: _Cartesian X Y Z._
+ Direction: _Distance, Angle, Flip Angle._
+ Percent: _Percent (%), Flip Percent._

**Selected/Current Mode** is **NOT** taken into account for Delta & Direction Placements. **Working Plane** is used for Direction Placements. **Flip Angle** causes the angle to be flipped 180 degrees, so 45 becomes -135. **Flip Percent** causes the percentage to be calculated from the opposite end, so 25 could be seen as 75 from the original end point. Absolute & Percent input only allows for one edge to be split at a time, not a multiple of edges making a face, for example. If the split would ruin the topology of a face, an error message is given and the operation aborted.

**Duplicate Geometry.**

Valid Placements:
Delta, Direction.

**Inputs:**

+ Delta: _Cartesian X Y Z._
+ Direction: _Distance, Angle, Flip Angle._

**Selected/Current Mode** is **NOT** taken into account for Delta & Direction Placements. **Working Plane** is used for Direction Placements. **Flip Angle** causes the angle to be flipped 180 degrees, so 45 becomes -135.

**Extrude Geometry.**

Valid Placements:
Delta, Direction.

**Inputs:**

+ Delta: _Cartesian X Y Z._
+ Direction: _Distance, Angle, Flip Angle._

**Selected/Current Mode** is **NOT** taken into account for Delta & Direction Placements. **Working Plane** is used for Direction Placements. **Flip Angle** causes the angle to be flipped 180 degrees, so 45 becomes -135.

### PDT - Design Tools.

This section will list the PDT Design Tools, their modes of operation and their required selections and inputs.

**Origin To Cursor.**

+ Modes of Operation: _Object & Edit._
+ Selections: _One object in either mode._
+ Inputs: _Working Plane._
+ Function: Sets the active object's origin to the cursor current location.

**Set A/D 2D**

+ Modes of Operation: _Object & Edit._
+ Selections: _Two vertices selected with the cursor, last one selected is considered the centre. Or two objects, active is considered to be the centre._
+ Inputs: _Working Plane._
+ Function: Sets the **Angle & Distance** inputs based upon the relationship of the two selected vertices/objects. Also sets the **X Y Z** cartesian inputs to the cartesian offset between the two selected vertices/objects.

**Set A/D 3D**

+ Modes of Operation: _Object & Edit._
+ Selections: _Three vertices selected with the cursor, last one selected is considered the centre. Or three objects, active is considered to be the centre._
+ Inputs: _None._
+ Function: Sets the **Angle** input based upon the relationship of the three selected vertices/objects in world space. Also sets the **Distance & X Y Z** cartesian inputs to the cartesian offset between the last two selected vertices/objects.

**Join 2 Verts.**

+ Modes Of Operation: _Edit._
+ Selections: _Two vertices._
+ Inputs: _None._
+ Function: Joins the two selected vertices into an edge.

**Bisect.**

+ Modes of Operation: _Edit._
+ Selections: _Two edges, or four vertices._
+ Inputs: _None._
+ Function: Creates a bisector of the angle subtended by the two edges, or imaginary lines between the four vertices. This bisector is split at the intersection.

**Edge To Face.**

+ Modes of Operation: _Edit._
+ Selections: _One edge and one face._
+ Inputs: _None._
+ Function: Extrudes an edge to the point of its intersection with a face, whether within the face, or not.

**Intersect All.**

+ Modes of Operation: _Edit._
+ Selections: _Many overlapping edges, optionally formed of faces._
+ Inputs: _None._
+ Function: Cuts all overlapping edges at their mutual intersections resulting in new edges, but no faces.

**Taper.**

+ Modes of Operation: _Edit._
+ Selections: _Many vertices, active vertex i considered to be the centre of rotation._
+ Inputs: _Angle & Rot Axis/Mov Axis._
+ Function: To "shear" geometry by angle rather than by offset. Selected Axis mode determines the rotational axis and the movement axis.

**Fillet.**

+ Modes of Operation: _Edit._
+ Selections: _One or many vertices, or edges._
+ Inputs: _Radius, Segments, Profile, Use Verts._
+ Function: To fillet either single vertices, groups of vertices, or edges using parameters are described above in the inputs section. With Use Verts selected, only the vertices are filleted rather than the edges they might make up.
+ Note: For Version 1.1.8 and beyond, Fillet also works with Fillet Intersect Checkbox.
    + Modes of Operation: _Edit._
    + Selection: _Two non-connected Edges, or four vertices representing 2 non-connected Edges._
    + Inputs: _Radius, Segments, Profile._
    + Function: To Intersect then fillet two non connected edges using parameters are described above in the inputs section. With Use Verts selected, only the intersection vertex is filleted.

_This Document is still under construction._
