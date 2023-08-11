_This page is up-to-date as of Parallax version 0.28.1_

When Parallax first starts up, you should see the Main Window, shown below.

![main_window](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/2b877173-ede6-4824-8560-c5f5308e29c0)

The main window consists of two View Ports (large black squares upon startup), four Stage Control Panels, the Calibration Panel, and the Transform panel, and the Message Log (white text box at the bottom). This allows you to control up to 4 probes and 2 cameras simultaneously.

## View Port

Right-clicking on a View Port will bring up a context menu. To start streaming a camera feed:

`Right click > Parallax > Cameras > (camera name)`

If you don't have any cameras plugged in, you will only see one option: MockCamera0, which streams white noise at the standard Parallax image resolution (4000,3000).

![mock_camera](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/6026b481-72e6-4ff1-96c6-f6b0958588c2)

This allows you to get familiar with using the View Port: left-click to select an image point, mouse wheel controls zoom, click-and-drag to pan, middle-click to home the view.

The View Port widget shows up in many features of Parallax, so it has its own documentation page with more details [here](todo).

## Control Panel

The Control Panel allows you to control a probe translation stage. To select a stage, click the drop-down menu and choose the serial number of the stage you want to control. Once a stage is selected, the Control Panel will begin to show the coordinates of the X, Y, and Z axes of the stage in microns:

![motor_coordinates](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/71336379-5e61-42f1-9bc7-34b49762a070)

To move the stage to a prescribed position, click the second button with the "cross hairs" icon to launch the Target Dialog, shown below

![target_dialog](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/f9380106-a501-43bf-95da-1004e52d5b7c)

The Target Dialog allows you to enter the X, Y, and Z coordinates of your target location. Clicking "Move" will move the probe stage through a [safe move](todo) to that location. Clicking "Randomize" will populate the coordinate values with random values (this is useful if, for example, you want to test out your triangulations, or introduce noise into your manual targeting prodecure to reduce bias).

The button at the bottom with the red "stop sign" icon is the Halt button. Clicking it will immediately halt this stage (and only this stage, see [Halting](todo) for more details). Another Halt button with identical functionality is included on the Control Panel itself (rightmost button).

The "crosshairs" icon at the top of the dialog is a drag-and-drop widget (drop only) for coordinate values. See [Drag-and-drop Coordinates](drag-and-drop) for more details.

The "Retract" button at the bottom-right of the Control Panel will retract the probe to position (Z=0), keeping the X and Z axes the same.

## Calibration Panel

In the center of the Main Window, you will find the Calibration Panel:

![calibration_panel](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/707e2f80-3918-47fb-bc6f-ad75ba4a0a87)

This section allows you to load, save, inspect, edit, generate, or use (triangulate) [calibrations](calibrations). To load a calibration into the application, click Load and select the calibration file (extension .pkl). This will populate the dropdown menu with the loaded calibration; you can have several calibrations loaded simultaneously, but only one will be active at any time.

Click the "gear" icon to open the Calibration Settings dialog:

![calibration_settings](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/03a04616-9c67-4cba-a4dd-dad5d7fcde6c)

Here, you can inspect (and for some fields, edit) the parameters of the active calibration. Parameters are organized into four tabs: General, Statistics (for the statistics of the reconstruction error), Intrinsics, and Extrinsics.

Clicking the Triangulate button will Triangulate the image points selected in the View Ports; the results will be reported (in microns) in the message log:

![triangulation_msglog](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/029dccac-13a7-4d1d-9e14-e4fbd96e2abd)

If you haven't selected an image point in both frames, you will get a warning message instead.

The most recently computed triangulation result will be available as [drag-and-drop coordinates] from the empty space in the Calibration Panel widget.

Clicking the Start button at the bottom-right will initiate the probe [calibration procedure](Calibration-by-Probe).

## Transform Panel

Just below the Calibration Panel, you'll find the Transform Panel:

![transform_panel](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/682ec5ef-3cf0-47f8-afa1-8d573dd62bb2)

Similar to the Calibration Panel, the Transform Panel allows you to load and save [transforms](transforms) from/into the application. Several transforms can be loaded simultaneously, but only one is active at time (selected from the drop-down menu at the top-left). To generate a new transform, click the "Generate" button. This will launch the [Rigid Body Transform Tool](Rigid-Body-Transform-Tool) - see that page for details on how to generate a transform.

Clicking the Apply button will launch a non-modal dialog to assist in mapping coordinates bidirectionally through the active transform:

![apply_transform](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/c6f2170f-6e3e-40fc-a41a-0049d3fd8431)

The left side represents the "from" coordinate system, while the right side represents the "to" system of the transform (the coordinate systems are named at the top of the dialog). Filling in the left coordinate fields (X,Y,Z) and clicking "map forward" will apply the transform directly, and auto-populate the right coordinate fields. To apply the inverse transform, fill in the right coordinate fields and click "map inverse" to auto-populate the left fields. Both coordinate widgets are endowed with [drag-and-drop coordinate](drag-and-drop-coordinates) functionality, so results can be easily transferred to/from other widgets in Parallax.