# Image Cropper

This Python script uses YOLO (You Only Look Once) model to detect objects in input images and crops the images based on the detected objects. The cropped images are saved in an output folder.

Dependencies
This script requires the following libraries to be installed:

[ultralytics](https://github.com/ultralytics/yolov5)

[Pillow](https://python-pillow.org/)

# Usage

1. Install the dependencies by running pip install -r requirements.txt.

2. Download the YOLOv5 model from the [official ultralytics repo](https://github.com/ultralytics/yolov5/releases) or use your own custom model.

3. Place the input images in the input_folder.

4. Run the script with the following command:

'python image_cropper.py'

The cropped images will be saved in the 'output_folder'.

# Configuration
You can configure the script by modifying the following variables:

model_path: Path to the YOLOv5 model file.

input_folder: Path to the folder containing input images.

output_folder: Path to the folder where cropped images will be saved.

# License
This script is released under the [MIT License](https://opensource.org/licenses/MIT).
