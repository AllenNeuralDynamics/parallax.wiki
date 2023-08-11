_This page is up-to-date as of Parallax version 0.28.1_

When Parallax first starts up, you should see the Main Window, shown below.

![main_window](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/2b877173-ede6-4824-8560-c5f5308e29c0)

The main window consists of two View Ports (large black squares upon startup), four Stage Control Panels, the Calibration Panel, and the Transform panel, and the Message Log (white text box at the bottom). This allows you to control up to 4 probes and 2 cameras simultaneously.

### View Port

Right-clicking on a View Port will bring up a context menu. To start streaming a camera feed:

`Right click > Parallax > Cameras > (camera name)`

If you don't have any cameras plugged in, you will only see one option: MockCamera0, which streams white noise at the standard Parallax image resolution (4000,3000).

![mock_camera](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/6026b481-72e6-4ff1-96c6-f6b0958588c2)

This allows you to get familiar with using the View Port: mouse wheel controls zoom, click-and-drag to pan, middle-click to home the view.

The View Port widget shows up in many features of Parallax, so it has its own documentation page with more details [here](todo).

### Control Panel

The Control Panel allows you to control a probe translation stage. To select a stage, click the drop-down menu and choose the serial number of the stage you want to control. Once a stage is selected, the Control Panel will begin to show the coordinates of the X, Y, and Z axes of the stage in microns:

(screenshot: stage coordinates)

To move the stage to a prescribed position, click the second button with the "cross hairs" icon to launch the Target Dialog, shown below

(screenshot: Target Dialog)




