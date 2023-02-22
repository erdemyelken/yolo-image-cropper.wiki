This script is an implementation of an ImageCropper class that uses the YOLO object detection model to detect objects in input images and crop them to create output images. The output images are saved to a specified output folder.

Requirements
This script requires the following packages to be installed:

os
ultralytics
PIL
Usage
Specify the path to the YOLO model file (model_path)
Specify the path to the input folder (input_folder) containing the images to be processed
Specify the path to the output folder (output_folder) where the cropped images will be saved
Create an instance of the ImageCropper class
Call the detect_objects() method to process the input images and save the cropped images to the output folder
python
Copy code
if __name__ == "__main__":
    model_path = '../models/yolov8x.pt'
    input_folder = '../inputdata'
    output_folder = '../outputdata'

    cropper = ImageCropper()
    cropper.init(model_path, input_folder, output_folder)

    try:
        cropper.prepare_model()
        cropper.detect_objects()
    except Exception as e:
        print(f"Error: An error occurred while running the program: {e}")
        exit(1)

    print("Completed successfully.")
License
This script is released under the MIT License.
