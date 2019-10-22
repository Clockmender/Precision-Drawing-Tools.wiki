This section deals with the PDT Command Line, a system whereby PDT Operations & Tools can be entered s keyed text rather than using the buttons and input boxes.

The Menu:

![Command Line 1](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_command_1.png)

_Here the Cursor has been set with the command **cd-1.5,,** placing the cursor negative 1.5 in X from the selected vertex._

PDT has a **Command Input**, which activates when you press Return. this takes two letters, followed by numbers separated by commas “,”. Valid Primary letters are, can be capitals, or lower case:

* C = Cursor commands.
* D = Duplicate commands
* E = Extrude Geometry commands
* G = Grab, or move commands.
* N = New Vertex commands.
* P = Pivot commands.
* S = Split Edges.
* V = Extrude Vertices only, not their edges, or faces.

Valid Secondary letters are, can be capitals, or lower case:

* A = Absolute, or World coordinates and requires 3 numbers separated by 2 commas, zeros may be omitted, so cd2,,1 is valid.
* D = Delta, or incremental coordinates and has the same requirements as A.
* I = Direction and requires a distance and an angle, separated by a comma, from View Horizontal, so ei2,135.6 means extrude geometry 2 units at 135.6 degrees from positive view X axis. Valid Angle range is +-180.
* P = Use a percentage value to, for example, split an edge, so sp30 means split edge at 30% of the way along it.

### Principles:

To operate the Command Line, first you must RMB-click in the input box, then type, or amend the command there, then press _Return_ to activate the command. I will explore ways of capturing commands directly from the keyboard, maybe by using a “trigger” input first.

For example, key ALT+P first then the command, with a “watcher” routine to send subsequent inputs to the command line, I do not know if this is possible yet.

### Operations (First Letter):

**Cursor** Commands will use the _Plane_ setting for commands related to distance and angle and also will use the _Mode_ setting of either Current, or Selected. This setting related to whether incremental cursor changes are relative to the current position of the cursor, or the _Active_ vertex.

A command of **cp30** will place the cursor 30% of the way between two selected vertices for example. Error messages will tell you if your command is not a valid option, or if you do not have sufficient vertices/objects selected, or if you do not have sufficient values in your command. For example, **d** options (delta) require three values separated by two commas, **p** options require only one value. Mathematical Expressions are not evaluated in this way. In other cases, all missing values, or invalid values are converted to 0.

