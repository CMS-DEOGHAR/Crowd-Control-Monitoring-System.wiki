
# 🛕 Welcome to Deoghar CMS Wiki

Welcome to the official documentation for the **Crowd Control Monitoring System (Deoghar CMS)**. This wiki serves as the single source of truth for our engineering team.

## 📌 Project Vision
To build a proactive, computer-vision-based monitoring system capable of estimating real-time crowd density, counting entry/exit flows, and predicting stampede-like situations at heavily crowded religious sites like the Deoghar Temple.

## 🏗️ System Architecture & Modules
Our project is divided into three main modules:
1. **[AI & Computer Vision Pipeline](AI-Pipeline)**: Handled by Amit (YOLOv10, ByteTrack, Density Heatmaps).
2. **[Backend APIs & WebSockets](Backend-Architecture)**: Handled by Anupriya (Node.js/FastAPI, WebRTC).
3. **[Frontend Authority Dashboard](Frontend-Dashboard)**: Handled by Minu (React/Vite, Real-time UI).
4. **[Datasets & Testing](Datasets-and-Testing)**: Handled by Neel (ShanghaiTech, UCF-QNRF).

*(Note: The links above will be active once we create those specific pages).*

## 🛠️ Tech Stack
* **AI Model:** YOLOv10 (Ultralytics), ByteTrack, FIDT/CSRNet.
* **Video Processing:** OpenCV, Supervision.
* **Backend:** FastAPI (Python) & Node.js.
* **Frontend:** React.js (Vite), Tailwind CSS.
* **Real-time Comms:** WebSockets / Socket.io.

## 🚀 Quick Start (Local Setup)
To run the AI model on your local machine:
1. Clone the repo: `git clone https://github.com/CMS-DEOGHAR/Crowd-Control-Monitoring-System.git`
2. Navigate to AI folder: `cd ai_models`
3. Activate virtual environment: `venv\Scripts\activate` (Windows)
4. Install requirements: `pip install -r requirements.txt`
5. Run the tracker: `python main.py`