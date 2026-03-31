# nexuss
## Project Overview

This project implements an end-to-end deep learning pipeline for drivable area segmentation using the nuScenes autonomous driving dataset. The main objective is to classify each pixel in a front-facing vehicle camera image as either drivable or non-drivable. This capability is essential for autonomous driving systems and advanced driver assistance systems (ADAS), where accurate road understanding directly impacts safe navigation decisions. The pipeline includes dataset construction, mask generation using map annotations, model training, evaluation, and real-time inference with post-processing.

The system begins by extracting camera images from nuScenes and generating pixel-level ground truth masks using drivable area polygons from the HD maps. These polygons are transformed from world coordinates into the camera image plane using ego vehicle pose and camera calibration matrices. The resulting binary masks represent drivable regions in each image. After preprocessing, images and masks are resized and organized into training, validation, and test sets using a stratified split based on drivable area coverage to maintain distribution consistency.



## Model Architecture

The segmentation model used in this project is DeepLabV3+ with a MobileNetV2 encoder. The architecture is designed for semantic segmentation tasks and balances accuracy with computational efficiency. The encoder extracts hierarchical feature representations from the input image, while the decoder refines spatial details using atrous spatial pyramid pooling (ASPP) to capture multi-scale contextual information.

The model accepts RGB images of size 512×256×3 and produces a single-channel binary segmentation map of the same spatial dimensions. The output indicates the probability of each pixel belonging to the drivable class. The model is trained from scratch without pretrained weights to ensure full learning from the dataset.

The loss function is a combination of Binary Cross Entropy with Logits Loss and Dice Loss. BCE handles pixel-wise classification, while Dice Loss improves region overlap and addresses class imbalance. Optimization is performed using the Adam optimizer with learning rate scheduling via cosine annealing.



## Dataset Used

The dataset used is nuScenes v1.0-mini, a widely used autonomous driving dataset containing camera images, LiDAR data, vehicle pose information, and HD maps. This project specifically uses front camera images and drivable area annotations derived from the nuScenes map expansion.

Each sample consists of a raw RGB image and a corresponding binary mask generated from drivable area polygons. These polygons are projected into the camera view using geometric transformations involving ego pose and camera intrinsics. The final dataset contains resized image-mask pairs used for supervised training.



## Setup and Installation Instructions

To run this project, install all required dependencies using pip. The main libraries include PyTorch, segmentation-models-pytorch, albumentations, OpenCV, scikit-learn, and nuScenes-devkit. The dataset must be downloaded separately and placed in a local directory. The root path should be updated in the code to point to the nuScenes dataset location. A GPU-enabled environment is recommended for faster training.



## How to Run the Code

First, execute the dataset preparation script to generate image-mask pairs. Next, run the training script to train the DeepLabV3+ model. After training, the best model weights are saved based on validation IoU performance. The evaluation script computes metrics such as IoU and Dice score on the test set. For inference, an input image can be passed to the model, which outputs a probability map, binary mask, and overlay visualization.



## Example Outputs and Results

The model produces segmentation masks highlighting drivable road regions in green overlays. During training, both loss and IoU metrics improve steadily across epochs, indicating effective learning. On evaluation, the model achieves strong IoU and Dice scores, demonstrating good overlap between predicted and ground truth masks. Real-time inference is supported, with post-processing steps such as morphological filtering and connected component analysis improving prediction quality by removing noise and small artifacts.
