# Wound-Detection-Using-YOLOv8

🎯 Objective

The aim of this project is to automatically detect wounds from medical images using deep learning.
The system identifies wound areas and highlights them with bounding boxes.

📂 Dataset Preparation

Wound images were collected and uploaded into Google Colab

The images were annotated (labeled) using Roboflow

Bounding boxes were drawn around wound areas in Roboflow

The dataset was exported in YOLO format for training

The dataset was then extracted and organized into training and validation folders

A data.yaml file was used to define dataset paths and class names

This ensured the images were properly labeled for the YOLOv8 model.

🤖 Model Used

YOLOv8 deep learning object detection model

A pre-trained YOLOv8 model was fine-tuned for wound detection

🏋️ Model Training

The model was trained using:

Image size: 640 × 640

Epochs: 25

Batch size: 8

CPU for training

The model learned to recognize wound regions from labeled images.

📊 Model Evaluation

The trained model was evaluated using:

Precision

Recall

Mean Average Precision (mAP)

These values showed good detection performance.

🖼️ Detection Results

The model detects wounds in medical images

Bounding boxes are drawn around detected wounds

✅ Conclusion (Simple Words)

This project uses AI to automatically detect wounds from images.
Roboflow helped in labeling the dataset properly, and YOLOv8 provided fast and accurate detection.
The system improves efficiency and reduces manual work in wound identification.
