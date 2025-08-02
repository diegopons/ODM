# YOLO Object Detection Script

This script uses a pre-trained YOLOv3 model to detect objects in an image.

## Prerequisites

Make sure you have Python installed. You will also need the following libraries:

- OpenCV for Python
- NumPy

You can install them using pip:
```bash
pip install opencv-python numpy
```

## Setup

Before running the script, you need to download the following files and place them in the same directory as the `object_detection.py` script:

1.  **YOLOv3 Weights:**
    -   **Download from:** [https://pjreddie.com/media/files/yolov3.weights](https://pjreddie.com/media/files/yolov3.weights)
    -   **Save as:** `yolov3.weights`

2.  **YOLOv3 Config:**
    -   **Download from:** [https://raw.githubusercontent.com/pjreddie/darknet/master/cfg/yolov3.cfg](https://raw.githubusercontent.com/pjreddie/darknet/master/cfg/yolov3.cfg)
    -   **Save as:** `yolov3.cfg`

3.  **COCO Class Names:**
    -   **Download from:** [https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names](https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names)
    -   **Save as:** `coco.names`

## Usage

1.  Place an image file named `image.jpg` in the same directory as the script. You can change the filename in the `object_detection.py` script if you want to use a different image.

2.  Run the script from your terminal:
    ```bash
    python object_detection.py
    ```

A window will pop up showing the image with the detected objects, their bounding boxes, and their labels. Press any key to close the window.
