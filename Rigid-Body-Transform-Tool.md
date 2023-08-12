_This page is up-to-date as of Parallax version 0.28.2_

The Rigid Body Transform Tool is used to generate a new [transform](transforms) - specifically, a [rigid body transform](https://en.wikipedia.org/wiki/Rigid_transformation) (and even more specifically, a _rototranslation_, since we are assuming all coordinate systems are right-handed). It is accessible from two places, either:

`Main Window > Tools > Rigid Body Transform Tool`

Or, by clicking the Generate button in the [Transform Panel](https://en.wikipedia.org/wiki/Rigid_transformation). The Rigid Body Transform window is shown below:

![rbt_tool](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/9e69f6f8-2371-4212-914b-655f7055eb14)

There are two ways to generate a new transform with this tool, and they are organized into two tabs:

## "From Correspondence" Tab

The first method involves specify correspondence points - the 3D coordinates of the same point in two different coordinate systems - and using them to optimize the transform parameters. The coordinates can come from various source: the motor coordinates of a probe stage, a triangulated object point, or the known geometry of fiducial markers (like the ticks on a [targeting reticle](https://www.microscope.com/accessories/reticles-micrometers/meiji-techno-ma256-5mm-line-divided-into-100-units.html) or the corners of a [checkerboard](https://www.microscopeworld.com/p-1429-reticle-checker-board-05mm-squares-400-total.aspx)).

To establish a set of correspondence points, first give names to the "From" and "To" coordinates systems by filling in those fields. Then, populate the coordinate fields with the X, Y, and Z coordinates from each system. Register this point by clicking the "right arrow" icon - the 6 coordinate values will disappear from the left-hand section and appear in the list in the right-hand section. You can delete an erroneous point, or clear the entire list, via the right-click menu.

Another way to populate the coordinate fields is via [drag-and-drop coordinates](drag-and-drop-coordinates). This allows you to quickly register points from, for example the stage motor coordinates and triangulated camera coordinates of your probe tip location.

Generally, the more correspondence points you provide, the more accurate your resulting transform will be (assuming your coordinates values are accurate, that is). The minimum number will depend on which transform model is being used, but generally for a rigid body transform, you'll need at least 5 correspondence points.

_Optional:_ You can save your correspondence points (independent of the transform) as a CSV file, or load up points from a previous run, by clicking the "Save" and "Load" buttons. This is useful if you want to experiment with other transform models/algorithms using the same correspondence set.

Once you've collected your correspondence points, give the transform a name ("Transform Name" field) and click "Generate Transform". The optimized transform, its name and coordinate system names, and the correspondence points themselves will be saved it the data object, which will appear in the drop-down menu of the [Transform Panel](https://github.com/AllenNeuralDynamics/parallax/wiki/Main-Window#transform-panel); you can then save the transform to disk from the Main Window.

## "From Composition" Tab

Another way to generate a new transform is by [compositing](https://en.wikipedia.org/wiki/Function_composition) other transforms together. This is achieved in the "From Composition" tab:

![composite_tab](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/a1881c8d-da02-4ca2-8e49-7335b011eff7)

Here, you can select a transform from the drop-down menu, optionally invert it, and add it to a composition chain. You can re-order the transforms in the list widget by dragging and dropping them, and then give your composite transform a name in the "Transform Name" field. Click "Generate" to generate the composition - the result will be a new transform whose "from" coordinate system is the "from" of the first transform in the chain, and whose "to" system is the "to" of the last transform.

_Note:_ If the coordinate systems in the chain don't match up at each intermediate composition, the application will display an error and the composition will be aborted.

Once you've generated a composited transform, it will appear as any other in the transform drop-downs throughout the application.