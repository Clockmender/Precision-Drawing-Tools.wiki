### Example Models will be shown here, built Exclusively with PDT, Offset Edges and MeasureIt Add-ons.

This first one may not look too remarkable, except that it is totally accurate to dimensions, not approximately, taken from tracing a reference image.

![Examples 1](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_examples_1.png)

The draught angles on this half-casting are exactly 5 degrees, the length of sides between the radii are exactly to a dimension. All intersect points of faces have been placed accurately using PDT, not guessed from a zoomed in view. All fillets are exactly to a dimension and exactly in the right place.

Most of the accuracy of this model would be either impossible, or so very complicated, to achieve with Blender on its own. With PDT and Offset Edges, it was quick and easy to achieve this kind of topology, suitable for mechanical models, at a very high level of precision (constrained only by the storage of coordinates in Blender). You can also see the Pivot Point of this model, stored in its Custom Property.

### Example 1:

**Stage 1:**

This example has been executed from the PDT Command Line sections.

* Place Vertex at 0,0,0 – Command _na,,_
* Extrude 20 at 0 degrees – Command _ei20_, Working Plane set to _Front(X-Z)_
* Place Cursor at fillet radius centre. – Command _ci22.5,90_
* Spin 85 Degrees – Blender Spin -85 degrees
* Extrude 50 at 85 degrees – Command _ei50,85_

![Examples 2](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_examples_2.png)

**Stage 2:**

* Duplicate first Vertex 150 in X 100 in Z – Command _dd150,,100_
* Extrude 100 at 180 degrees – Command _ei100,180_
* Intersect Corner – **Operation** = _Move_, All/Active Selected, click **Intersect**
* Extrude 100 in Y – Command – _ei100,90_ Working Plane set to _Top(X-Y)_
* Bevel Corner – Blender Command Bevel, 25mm
* Offset Edges 2.5 – Offset Edges Extrude Command.

![Examples 3](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_examples_3.png)

**Stage 3:**

* Spin in Top View – Blender Spin Command, 62.5 degrees
* Extrude 47.5 at 27.5 degrees – Command _ei47.5,27.5_
* Spin in Top View – Blender Spin Command, 27.5 degrees
* Extrude 30 at 0 degrees – Command _ei30_,
* Complete highlighted faces using standard Blender techniques to get this:

![Examples 5](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_examples_5.png)

Then simply extrude the two front face corners level with the cursor in X and then selected vertices to make the faces with F key.

This model is accurate to dimensions, draught angles and corner radii. All the command line inputs could be replaced by using the **Operation** options and **Command** buttons instead.

Optionally, to improve topology, one could rationalise the top faces to this:

![Examples 6](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_examples_6.png)

It would depend on what we wanted to do ultimately with the top faces, like maybe cut holes in them.

### Example 2:

Take this mesh, we have no idea at what angle the mesh lies, since it was drawn to a delta measurement not a directional measurement:

![Examples 7](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_examples_7.png)

We now want to make it longer along the angle at which it lies, by a known amount, so we first use the _Set A/S 2D_ tool to set the angle:

![Examples 8](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_examples_8.png)

You can see the angle was 9.9935 degrees, we then input the distance we require in the _Distance_ input box, set **Operation** to _Move_ and click the **Direction** command to get this:

![Examples 9](https://github.com/Clockmender/Precision-Drawing-Tools/blob/v.1.1.5/wiki-images/pdt_examples_9.png)

You can see the selected vertices have been moved exactly 3000mm at exactly 9.9935 degrees. This is one of the main reasons why PDT exists, to do just this type of precise alteration of geometry.
