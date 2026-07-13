# Insect-Detection-System
 Intelligent Insect Detection and Food Safety Monitoring System using YOLO26 for Cloud Kitchens and Hotels.
 # Intelligent Insect Detection and Food Safety Monitoring System using YOLO26

## Overview
This project presents an AI-powered insect detection and food safety monitoring system designed for cloud kitchens, hotels, restaurants, and food storage facilities.

The system uses the YOLO26 object detection model to identify insects from images and provides automated food safety risk assessments based on the detected insect species.

Although developed and trained on a CPU-based system, the model is deployment-ready for NVIDIA Jetson Nano and other edge AI devices.
# 🚀 Features

- Real-time insect detection using YOLO26
- Detection of 33 insect species
- Food Safety Risk Assessment
- Confidence Score Reporting
- Detection Logging
- Detection Statistics Visualization
- Image-based Prediction
- Deployment-ready YOLO model
- Edge AI compatible architecture


# Project Structure
Insect-Detection-System
│
├── Insect_Project.ipynb
├── data.yaml
├── README.dataset
├── README.roboflow
├── train/
├── valid/
└── test/

#  Dataset

The dataset was downloaded from **Roboflow Universe** in YOLO26 format.

Dataset includes:

- Training Images
- Validation Images
- Testing Images
- YOLO Annotation Files

Classes: **33**

Example classes include:

- Caterpillar
- Puss moth
- Brown marmorated stink bug
- White-spotted longicorn beetle
- Spotted lanternfly
- Forest Bug

# 🧠 Model

Model: **YOLO26**

Framework:

- PyTorch
- Ultralytics

Image Size:

640 × 640

# ⚙️ Project Workflow

```
Dataset Collection
        │
        ▼
Data Preparation
        │
        ▼
YOLO26 Model Training
        │
        ▼
Model Validation
        │
        ▼
Image Detection
        │
        ▼
Food Safety Risk Assessment
        │
        ▼
Detection Logging
        │
        ▼
Performance Visualization

# Food Safety Risk Assessment

After detecting an insect, the system automatically generates:

- Risk Level
- Safety Score
- Recommended Action

Example:

Detected Insect

Puss moth

Risk Level

Low

Safety Score

30 / 100

Recommendation

Inspect dry food storage.

# Results

The trained model successfully performs:

- Insect Detection
- Bounding Box Localization
- Confidence Score Prediction
- Food Safety Classification
- Detection Visualization

---

# Technologies Used

- Python
- YOLO26
- PyTorch
- Ultralytics
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook


# 💻 Installation

Clone the repository

```bash
git clone https://github.com/vaishali0204/Insect-Detection-System.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook

```bash
jupyter notebook
```

Open

Insect_Project.ipynb

#  Sample Output

The model detects insects with bounding boxes and confidence scores and generates food safety recommendations.

Examples include:

- Detection Output
- Risk Assessment
- Detection Statistics


---

# Future Enhancements

- Live webcam detection
- NVIDIA Jetson Nano deployment
- ESP32-CAM integration
- Streamlit web application
- Cloud database integration
- Email/SMS alert system
- IoT-based monitoring dashboard

---

#  Author

**Vaishali**

AI | Computer Vision | Edge AI | IoT | Deep Learning

---

# If you found this project useful

Please consider giving this repository a ⭐ on GitHub.
