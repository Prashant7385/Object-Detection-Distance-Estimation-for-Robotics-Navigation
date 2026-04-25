# Object Detection + Distance Estimation for Robotics Navigation

## 👨💻 Author
- Name: Prashant Pandey  
- GitHub: https://github.com/Prashant7385  
- Email: pandeyprashant9975@gmail.com  

---

## 🚀 Project Overview
This project focuses on detecting navigation-relevant objects and estimating their distance from a robot using computer vision techniques.

The system combines:
- Object Detection (YOLOv8)
- Distance Estimation (Geometry-based)
- Edge Optimization (lightweight model + FPS measurement)

---

## 🎯 Objective
- Detect objects such as:
  - Stop Signs (implemented using BDD100K dataset)
- Estimate distance from camera
- Annotate output with:

Stop Sign, 3.2m

- Optimize model for real-time performance

---

## 📊 Dataset
- Dataset used: BDD100K (Berkeley DeepDrive Dataset)
- Only **traffic sign** class is used and mapped to:

stop_sign


⚠️ Note:
BDD100K does not provide explicit annotations for cones and barriers.  
This implementation focuses on stop signs while maintaining a scalable pipeline.

---

## 🧠 Methodology

### 1. Object Detection
- Model: YOLOv8 (Ultralytics)
- Transfer learning using pretrained weights
- Dataset converted from JSON → YOLO format

---

### 2. Distance Estimation
Distance is calculated using:


Distance = (Real Height × Focal Length) / Pixel Height


Where:
- Real height (stop sign) ≈ 0.75 m
- Focal length ≈ 800 px (approx)

---

## 3. Output
Example:

Stop Sign, 3.2m


---

## ⚙️ Optimization for Edge Devices
- Used YOLOv8n (nano version)
- Measured FPS using webcam
- Exported model to ONNX format

---

## 📁 Project Structure


project/
│
├── dataset/
├── raw/
├── models/
├── results/
├── runs/ (auto-generated)
├── notebook.ipynb
└── README.md


---

## ▶️ How to Run

### 1. Install dependencies

pip install ultralytics opencv-python numpy


### 2. Train model

python train.py


### 3. Run detection

python detect_distance.py


---

## 📊 Results
- Real-time detection achieved
- Approximate distance estimation
- FPS measured on CPU

---

## ⚠️ Limitations
- Only stop signs implemented (dataset limitation)
- Distance estimation depends on assumed focal length
- No stereo vision (monocular only)

---

## 🚀 Future Work
- Add cone and barrier datasets
- Improve distance accuracy with calibration
- Deploy on edge devices (Jetson Nano / Raspberry Pi)

---

## 📌 Conclusion
This project demonstrates a complete pipeline combining deep learning and geometry for robotics navigation, with real-time performance and scalability.

---

## ⭐ If you like this project
Give it a star on GitHub ⭐
