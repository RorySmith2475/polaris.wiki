This page explains the basics of OpenCV. For a more advanced features, check out __________

## Installation
We will be using OpenCV 3 in Ubuntu 16.04. A good installation tutorial can be found at [Install OpenCV 3.4.4](https://www.learnopencv.com/install-opencv-3-4-4-on-ubuntu-16-04/). Currently there is no fast way to install OpenCV. If you find a better tutorial feel free to use it as long as its for OpenCV 3.
## Basics
OpenCV contains tools used for image processing. Input can be taken from a either a live video feed or from a saved video/image. For video input, each frame is processed at separately.

The following takes a live video feed and displays it.


Alsways include the header `#include "opencv2/core.hpp"`. Other common headers are:
* `#include "opencv2/videoio.hpp"`
* `#include "opencv2/omproc.hpp"`
* `#include "opencv2/highgui.hpp"`
* `#include "opencv2/objdetect.hpp"`

