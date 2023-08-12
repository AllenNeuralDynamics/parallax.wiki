_This page is up-to-date as of Parallax version 0.28.2_

The Point Bank is a simple tool for storing the coordinate values of points in space. It is accessed via the Tools menu:

`Main Window > Tools > Point Bank`

![pointBank](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/92a15d25-6d1f-4652-823b-dd9b0855f4ff)

To add a new point manually, right-click in the blank space and select "New":

![new_point](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/fc7596ee-06c4-4580-aab1-ecee86145149)

This opens the Point Editor, where you can set the name, coordinate system, and XYZ coordinates of the point you want to save. The name and coordinate system are filled in with prescribed values (names are randomly given unique default values) in case you don't care to track them. Click "OK" to add the point to the list.

Points in the Point Bank can be edited or deleted (via right-click menu) or re-ordered (via click-and-drag).

The Point Bank supports [drag-and-drop coordinates](Drag‐and‐Drop-Coordinates), so you can transfer points to/from the Stage Control Panels, the Calibration Panel, etc.

Points in the Point Bank can be saved or loaded (as [Python pickle files](https://docs.python.org/3/library/pickle.html)) with the Save and Load buttons.
