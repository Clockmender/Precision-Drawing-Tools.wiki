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

# Modules.

## PDT - Command Line.

The purpose of this module is to be able to run Operations and Tools by simply typing in various commands. These commands consist of a Primary Letter, denoting the Operation and a secondary letter denoting the Mode. This menu is aimed primarily at the experienced user who wants a faster mode of working.

Modes of Operation, in terms of Edit, or Object modes for example still apply as they would if the buttons in PDT Design, _et al_ where used. Working Plane and Selection Type also still apply and have been duplicated in this menu.

What follows the two input letters depends on the command, for example a _Delta_ command would require three cartesian values separated by commas. Whereas a _Directional_ command would require two values of length and angle, again separated by commas. Blank values are interpreted as 0.

The Maths functions can be used to compute a value and send it to various Input fields, like Cartesian X for example. Output can also be sent to the Maths Output field, where it can be copied and pasted elsewhere.

There is a _Re-Run_ icon the the right of the command line field, which will re-submit the command currently typed in.

### Command Line Functions.

**1) Maths Function.**

This function is triggered by the command line input starting with "m". Second letter can be:

* x, y, z, a, d, p, o - these will send the output from the calculation to the appropriate Input field on the menu, with the letter being the first letter of the output field.

Function Name: **command_maths**

Function Location: **pdt_com_functions.py**

Function Variables: **Self, Context, PG (PDT Parameter Group), Expression and Output Field.** Output Field is sent as "mode" and worked in the function as "output_target". The results of the calculation are calculated into the field as "maths_result". Maths expressions are interpreted only against the calls in the Python Maths library, thus preventing any adverse results by interpreting any other library, or OS call.

This function is not used in any other part of PDT.

_This Document is still under construction._
