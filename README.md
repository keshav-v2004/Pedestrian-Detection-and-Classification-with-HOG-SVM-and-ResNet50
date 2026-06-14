![Python](https://img.shields.io/badge/Python-3.10-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green)
![PyTorch](https://img.shields.io/badge/PyTorch-ResNet50-red)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange)

# Pedestrian Detection and Classification using HOG + SVM and ResNet50

Detect pedestrians with OpenCV's HOG+SVM detector and classify detected regions using a pre-trained ResNet50 model.

This Google Colab notebook demonstrates a pipeline for pedestrian detection using HOG (Histogram of Oriented Gradients) + SVM (Support Vector Machine) and subsequent classification of detected pedestrians using a pre-trained ResNet50 model.

## Project Overview

The project involves the following steps:
1.  **Environment Setup**: Mounting Google Drive, downloading ImageNet class labels, and installing necessary libraries.
2.  **Model Initialization**: Setting up HOGDescriptor for pedestrian detection and loading a pre-trained ResNet50 model for image classification.
3.  **Pedestrian Detection**: Applying HOG+SVM to identify pedestrians in images and drawing bounding boxes around them.
4.  **Image Classification**: Cropping the detected pedestrian regions and feeding them into ResNet50 to classify what is within the bounding box.
5.  **Visualization**: Displaying the detected pedestrians with bounding boxes and the top 5 classification predictions from ResNet50 for each cropped region.

## Setup and Requirements

To run this notebook, you will need:

*   **Google Colab Environment**: The notebook is designed to run in Google Colab.
*   **Google Drive Access**: The notebook requires access to a dataset stored in Google Drive. Specifically, it looks for images at `/content/drive/MyDrive/INRIA_dataset/INRIAPerson/Test/pos/*.png`.
    *   **Dataset**: You should have the INRIA Person dataset (or a similar dataset with positive pedestrian images) uploaded to your Google Drive. Ensure the path matches the `dataset_path` variable in the notebook.
*   **Python Libraries**: The following libraries are installed within the notebook:
    *   `scikit-image`
    *   `opencv-python`
    *   `matplotlib`

 ## Features

- Detect pedestrians using OpenCV HOG + SVM
- Extract pedestrian regions automatically
- Classify detected pedestrians using ResNet50
- Display Top-5 ImageNet predictions
- Visualize detections and confidence scores
- Run entirely in Google Colab

## How to Run the Notebook

1.  **Open in Google Colab**: Upload or open the `.ipynb` file in Google Colab.
2.  **Run All Cells**: Execute all cells in sequential order.
    *   The first cell will mount your Google Drive and download ImageNet class labels.
    *   The second cell will install the required Python packages.
    *   The third cell will initialize the HOG detector and load the ResNet50 model.
    *   The final cell (`1RwSt58PShZD`) will perform the pedestrian detection and classification on a randomly selected image from your dataset, displaying the results.

## Model Details

### HOG + SVM for Pedestrian Detection

HOG (Histogram of Oriented Gradients) is a feature descriptor used in computer vision and image processing for object detection. It counts occurrences of gradient orientation in localized portions of an image. This notebook uses `cv2.HOGDescriptor()` along with `cv2.HOGDescriptor_getDefaultPeopleDetector()` which is pre-trained to detect people.

### ResNet50 for Image Classification

ResNet50 (Residual Network with 50 layers) is a deep convolutional neural network architecture trained on the ImageNet dataset. It's known for its ability to classify images into 1000 different categories. In this notebook, a pre-trained ResNet50 model from `torchvision.models` is used to classify the image patches identified as pedestrians by the HOG+SVM detector.

## Example Output

The notebook will output images with bounding boxes around detected pedestrians and bar charts showing the top 5 classification probabilities for each detected person from the ResNet50 model.
<img width="713" height="495" alt="image" src="https://github.com/user-attachments/assets/3410736c-a2da-45f2-ba2d-04e9b2a953fa" />
<img width="828" height="665" alt="image" src="https://github.com/user-attachments/assets/ba4e5d6d-f5f7-4f5a-8d48-3e7072d10782" />
