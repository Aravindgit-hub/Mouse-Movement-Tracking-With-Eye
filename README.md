# 👁️ Mouse Movement Tracking With Eye

Control your mouse cursor using just your eyes — no hands needed! This project uses your webcam, MediaPipe's face mesh, and PyAutoGUI to track eye movement and move the mouse pointer in real time. Blinking triggers a mouse click.

---

## 🎯 Features

- 🖱️ Move the mouse cursor using eye gaze
- 👁️ Blink to left-click
- 📷 Works with any standard webcam
- ⚡ Real-time face landmark detection using MediaPipe

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `OpenCV` | Webcam capture & frame rendering |
| `MediaPipe` | Face mesh & eye landmark detection |
| `PyAutoGUI` | Mouse movement & click automation |

---

### Install dependencies

```bash
pip install opencv-python mediapipe pyautogui
```

---

## ⚙️ Requirements

- Python 3.7+
- A working webcam
- Good lighting for accurate detection

---


## 📁 Project Structure

```
mouse-movement-tracking-with-eye/
│
├── main.py         
├── README.md        
└── .venv/          
```

---