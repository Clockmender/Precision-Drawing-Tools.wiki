## There are a number of principles to be aware of before you begin working with PDT:

Be sure to check Page [**98 Latest Release Menus**](https://github.com/Clockmender/Precision-Drawing-Tools/wiki/98-PDT-Latest-Release-Menus) to see current layouts.

1) PDT is split into several sections and this list will grow as the add-on develops.
2) PDT has a concept of a **Working Plane** that applies in all Operations, i.e. those defined in the Design section and some in the Pivot Point section.
3) PDT has been designed to work as far as possible in Edit and Object modes with many commands equally applicable to both.
4) Certain Operations relating to **Cursor Placement** and **Pivot Point Placement** have been set to work in either Selected, or Relative Modes, these will be explained later.
5) PDT can be driven from its own Command Line input for _most_ operations.

The first thing to establish is the **Working Plane**, here a number of choices are available:

1) **Front(X-Z)** - Uses Global X and Z axes, if you want to work from the Back view, the working plane is also this as the axes remain the same.
2) **Top(X-Y)** - Uses Global X and Y axes, if you want to work from the Bottom view, the working plane is also this as the axes remain the same.
3) **Right(Y-Z)** - Uses Global Y and Z axes, if you want to work from the Left view, the working plane is also this as the axes remain the same.
4) **View** - This uses axes relative to your screen, no matter how the 3D View is rotated, X is always view-horizontal, Y is always view-vertical and Z is always view-depth.

![Working Plane](./wiki-images/pdt_setup_1.png)

_Setting the Working Plane._

Whatever your **View** is set to other than _View_, it does not matter how the view is oriented, inputs are always along global axes.

The second thing is whether you want Cursor, or Pivot Point locations to be based upon **Selected**, or **Current** values. Set _Selected_ if you want the Cursor to be placed relative to selected geometry, or _Current_ if you want it to be placed relative to its current location. For example, moving the cursor in _Current_ mode by a _Delta_ input of 1,3,2 will move the cursor relative to itself, so it moves this amount every time you activate the command.

![Cursor Mode](./wiki-images/pdt_setup_2.png)

_Setting the Cursor/Pivot Point Movement Mode._

Then you can set the type of Operation you want to undertake, these will be discussed on another page. There are a number of Operations, shown below:

1) Cursor.
2) Pivot Point.
3) Move.
4) New Vertex.
5) Extrude Vertices.
6) Split Edges.
7) Duplicate Geometry.
8) Extrude Geometry.

![Operation Mode](./wiki-images/pdt_setup_3.png)

_Setting the Operation Mode._

Setting the _Operation_ mode determines what the buttons below this command actually do, so for example to _move_ the _Cursor_ to _Absolute_ location, you would select _Cursor_ operation, set the input values for _X, Y & Z_ then click the **Absolute** button.

Below is a table showing which Options are available in which Modes, including Edit, or Object modes in Blender:

![Available Modes](./wiki-images/pdt_setup_4.png)

Note! Only Edit and Object Modes are supported by PDT at present, Further, only Mesh Objects are supported, not Curves for now.

Note! From Version 1.1.8, Menu widths will affect how the menus are arranged, with less items per row as the with decreases below a threshold set in the PDT Add-on's Preferences. Here are two sample Images:

<img src="./wiki-images/pdt_op_1.png" width="180"><br>

<img src="./wiki-images/pdt_op_2.png" width="200">

Note! PDT Add-on Preferences now also sets the Parts Library location and Debug mode.

<img src="./wiki-images/pdt_op_3.png" width="400">
