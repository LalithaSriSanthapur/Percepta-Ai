# 🧠 Percepta AI

<div align="center">

### AI-Powered Computer Vision for Real-Time Muscle Cramp Detection

Detecting muscle cramps before they become serious using AI, Computer Vision, and Pose Estimation.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111111?style=for-the-badge)
![MediaPipe](https://img.shields.io/badge/MediaPipe-FF6F00?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

</div>

---

# 📖 Overview

Percepta AI is an AI-powered computer vision system that detects potential muscle cramps by analyzing a person's posture and movement in real time.

Using pose estimation, object detection, and deep learning, the application continuously monitors body movements from a live camera feed, identifies abnormal muscle patterns, and predicts possible cramp events before they become severe.

This prototype was developed during a hackathon to demonstrate how AI can improve sports performance, physiotherapy, and preventive healthcare.

---

# ✨ Features

- 🎥 Real-time video processing
- 🦴 Human pose estimation
- 🤖 AI-powered cramp detection
- 📊 Live confidence scoring
- 📈 Interactive Streamlit dashboard
- ⚡ Fast real-time inference

---

# 🛠 Tech Stack

| Category | Technologies |
|-----------|--------------|
| Programming | Python |
| Computer Vision | OpenCV |
| Pose Estimation | MediaPipe Pose, MoveNet |
| Object Detection | YOLO |
| Machine Learning | PyTorch |
| Data Processing | NumPy, Pandas |
| Dashboard | Streamlit |

---

# 🏗 System Architecture

```text
                        ┌──────────────────────┐
                        │ 🎥 Camera / Webcam   │
                        └──────────┬───────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │ 🧍 Person Detection & Tracking   │
                  │        OpenCV + YOLO            │
                  └──────────┬──────────────────────┘
                             │
                             ▼
          ┌──────────────────────────────────────────┐
          │ 🦴 Pose Estimation                        │
          │ MediaPipe Pose + MoveNet                 │
          └──────────┬───────────────────────────────┘
                     │
                     ▼
      ┌──────────────────────────────────────────────┐
      │ 📌 Body Landmark / Keypoint Extraction        │
      └──────────┬───────────────────────────────────┘
                 │
                 ▼
      ┌──────────────────────────────────────────────┐
      │ 🧠 AI Cramp Detection Engine                 │
      │ • Feature Extraction                         │
      │ • Pattern Analysis                           │
      │ • Movement Classification                    │
      └──────────┬───────────────────────────────────┘
                 │
                 ▼
      ┌──────────────────────────────────────────────┐
      │ 📊 Confidence Score Generation               │
      └──────────┬───────────────────────────────────┘
                 │
                 ▼
      ┌──────────────────────────────────────────────┐
      │ 💻 Streamlit Dashboard                       │
      │ • Live Feed                                 │
      │ • Pose Skeleton                             │
      │ • Cramp Status                              │
      │ • Confidence (%)                            │
      └──────────┬───────────────────────────────────┘
                 │
                 ▼
        ┌─────────────────────────────┐
        │ 👤 Athlete / Physiotherapist │
        └─────────────────────────────┘
```

---

# 🔄 Workflow

```text
Start
   │
   ▼
Capture Live Camera Feed
   │
   ▼
Detect Human Body
   │
   ▼
Extract Pose Landmarks
   │
   ▼
Analyze Joint Angles
   │
   ▼
Run AI Cramp Detection Model
   │
   ▼
Generate Confidence Score
   │
   ▼
Display Results on Dashboard
   │
   ▼
End
```

---

# 📂 Project Structure

```text
Percepta-AI/
│
├── app.py
├── requirements.txt
├── README.md
│
├── models/
│
├── src/
│   ├── pose_detection.py
│   ├── cramp_detection.py
│   ├── inference.py
│   └── utils.py
│
├── assets/
│   ├── images/
│   └── demo.gif
│
└── dataset/
```

---

# 🚀 Future Improvements

- Train on larger datasets
- Improve prediction accuracy
- Mobile application
- Wearable integration
- Emergency alerts
- Injury analytics
- Cloud deployment

---

# 📄 License

This project is developed for educational and hackathon purposes.

---

<div align="center">

### ⭐ If you like this project, consider giving it a star!

Made with ❤️ using AI & Computer Vision.

</div>
