# 🚦 UrbanFlow AI  
### Lane-Aware Adaptive Traffic Optimization System  
AI4Dev '26 Hackathon Submission  

---

## 📌 Project Overview

UrbanFlow AI is an AI-powered traffic optimization system designed to dynamically adjust signal timings based on real-time lane-wise vehicle density.

The system performs:

- 🚗 Real-time vehicle detection using YOLOv8
- 🛣 Lane-aware vehicle classification using geometric lane separation
- 📊 Queue depth estimation for density calculation
- 🚦 Adaptive signal timing logic
- 📈 Live monitoring dashboard using Streamlit

---

## 🎯 Problem Statement

Urban intersections often use fixed signal timers that fail to adapt to real-time traffic density.  
UrbanFlow AI introduces a lane-aware, adaptive signal control mechanism to reduce congestion and optimize traffic flow.

---

## 🧠 Key Features

- Real-time object detection (YOLOv8 Nano)
- Tilted lane separation logic
- Density classification (Normal / High / Very High)
- Dynamic signal time adjustment
- Streamlit dashboard UI
- GPU support (CUDA enabled)

---

## 🛠 Tech Stack

- Python 3.12
- PyTorch
- Ultralytics YOLOv8
- OpenCV
- Streamlit
- NumPy

---

## 🔄 System Workflow

CCTV Feed → YOLOv8 Detection → Lane Separation → Queue Depth Estimation → Signal Decision Engine → Live Dashboard

---

## 🚀 Installation Guide

### Step 1: Clone Repository


git clone https://github.com/rohithlakshman999-hue/UrbanFlow-AI-Traffic-Optimization.git

cd UrbanFlow-AI-Traffic-Optimization


### Step 2: Create Virtual Environment


python -m venv venv
venv\Scripts\activate


### Step 3: Install Dependencies


pip install -r requirements.txt


### Step 4: Run Application


streamlit run app.py


---

## 📦 Model Information

This project uses YOLOv8 Nano model.

The model will automatically download during first run if not available.

---

## 🎥 Demo Video

Watch working prototype here:

(Insert Google Drive / YouTube link here)

---

## 📁 Repository Structure


UrbanFlow-AI-Traffic-Optimization/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── tested_image/
└── utils/ (if any)


---

## ⚠️ Notes

- Virtual environment (venv) not included.
- Model weights (.pt) not included.
- Sample videos not included.
- Designed for demonstration purposes.

---

## 👤 Author

Rohith Lakshman G  
AI4Dev '26 Hackathon Participant  

---

## 📜 License

For academic and hackathon demonstration purposes.