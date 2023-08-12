The View Port is a graphical display widget with extended functionality, used in several features of Parallax. The Main Window has two View Ports by default; here they are showing two camera feeds during an experiment:

![view_ports](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/8e114e46-09fd-4104-bb87-1de6c6afeb0d)

It is also used in the Checkerboard Tools (mono and stereo) and the Generate Template Tool.

The View Port can display images and video from a variety of sources, but most commonly it is used to display a video feed from a camera. To select a camera feed to view, do:

`Right-click > Parallax > Cameras`

And select your camera by name and serial number. If no supported cameras are connected, then you will only see one option: MockCamera, which displays white noise for the purpose of experimenting with the GUI (and also debugging).

Mouse wheel up/down over the View Port will zoom in and out. There is no limit to the zoom scale, and you can easily zoom in to the scale of individual pixels:

![pixels](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/6e698d63-7508-45c3-b53f-e9087d5216ba)

To reset the zoom to full-frame, middle-click over the View Port. Clicking and dragging will pan the view.

Left-clicking will place a Pixel Cursor over the image:

![cursor](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/100d1cfc-5799-4b1d-8767-b5c28f281203)

The Pixel Cursor defines the pixel coordinates used in calibrations and triangulations.

## Focus Controllers

The Modular Insertion System features a remote focusing system controlled by the open-source [mis-focus-controller](https://github.com/AllenNeuralDynamics/mis-focus-controller). This provides a USB interface which can be controlled by Parallax. To select a controller / channel for a particular camera, right-click the view port through which that camera is streaming and select:

`Right-click > Parallax > Focus Controllers > (Controller Serial # and Channel)`

Then, focus/defocus for this camera is controlled by Control + mouse wheel over the View Port, and Control + Shift + mouse wheel enables fine-tuned control of the focus.

## Filters

The video feed in the View Port can be processed with a video filter. To enable one, navigate to:

`Right-click > Parallax > Filters > (select filter)`

Filters are image processing functions which convert each frame in the stream into a new frame, typically either a processed version of the frame, or an overlay. Parallax currently supports 4 different filters:

* Brightness and Contrast: Software processing of image brightness and contrast
* Difference: Each output frame is the absolute difference between the last two input frames. Useful for basic background subtraction while detecting motion
* Checkerboard (fast): This uses OpenCV's [findChessboardCorners](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) to quickly detect checkerboard corners in each frame. Good for debugging, or moving checkerboards (?), but we recommend using the smoothed version below for accuracy.
* Checkerboard (smooth): Uses a larger convolution window and a 5-frame boxcar filter to achieve more accurate corner detection with less jitter. Much better for camera calibrations - one drawback is that the 5-frame boxcar introduces a ~1 second latency between pose updates and the settling of the corners.

An example of the Checkerboard detector (smooth version) is shown below:

![image](https://github.com/AllenNeuralDynamics/parallax/assets/1569715/f99c6684-bdd9-4d92-b2b8-284aa512f9da)

## Detectors

Detectors are similar to filters in that they operate in real-time on a series of video frames, but instead of generating a new frame as output, the output is the pixel coordinate of a detected object, namely the probe tip. A detector on a View Port will automatically update the position of the Pixel Cursor so that it can be used in a calibration procedure, or in triangulation.

To select a probe detector for the View Port, do:

`Right-click > Parallax > Detectors > (select detector)`

Currently, 2 different probe detectors are supported in Parallax:

* Template Match - This implements OpenCV's [matchTemplate](https://docs.opencv.org/3.4/d4/dc6/tutorial_py_template_matching.html) to find the most likely match with a given template. Selecting the template file from the dialog window that pops up after selecting. To generate a template, use the [Generate Template Tool](generate-template).
* SLEAP - [SLEAP](https://sleap.ai/) is a machine-learning-based object detector and pose estimator. If you have a SLEAP model trained on your image data, you can load it into this detector and track objects in real-time through the View Port. See [here](sleap) for more details on using SLEAP within Parallax.

## PyQtGraph features

Since the View Port is based on [PyQtGraph's GraphcisView](https://pyqtgraph.readthedocs.io/en/latest/api_reference/widgets/graphicsview.html), it inherits many of its great features, and some of these are exposed through the right-click menu of the View Port:

* View all - reset the zoom (same as middle-click)
* X-axis, Y-axis: set the extent of the viewing window manually
* Export: Save the current frame as a PNG file.
