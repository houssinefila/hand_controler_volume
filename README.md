Hand Gesture Volume Control 🎛️✋

This project allows you to control your system volume using hand gestures captured from your webcam.
By measuring the distance between your thumb and index finger, the system volume increases or decreases in real time.

📌 Features

Real-time hand tracking using MediaPipe

Volume control using pycaw (Windows only)

Smooth interpolation between finger distance and system volume

Visual feedback (circles, line, color changes)

Uses your default webcam

🧠 How It Works

The webcam captures live video

MediaPipe detects hand landmarks

The distance between:

Thumb tip (landmark 4)

Index finger tip (landmark 8)

That distance is mapped to the system volume range:

Fingers close → Low volume 🔉

Fingers far apart → High volume 🔊

🛠️ Technologies Used

Python

OpenCV – video capture & drawing

MediaPipe – hand landmark detection

NumPy – interpolation

pycaw – system audio control (Windows)

Math – distance calculation

📦 Requirements

Make sure you have Python 3 installed, then install dependencies:

pip install opencv-python mediapipe numpy pycaw comtypes


⚠️ Note:
pycaw works only on Windows.

▶️ How to Run

Connect a webcam

Run the script:

python hand_volume_control.py


Show your hand to the camera

Use:

Thumb + index finger distance to control volume

Press ESC to exit

🎯 Gesture Controls
Gesture	Action
Fingers close (< 50 px)	Minimum volume
Fingers far (> 200 px)	Maximum volume
Between 50–200 px	Smooth volume control
🖥️ Visual Indicators

Purple circles → Finger tips

Black line → Distance measurement

Red dot → Minimum volume

Green dot → Maximum volume

📂 File Structure
hand_volume_control.py
README.md

🚀 Future Improvements

Support for macOS & Linux

Gesture-based mute/unmute

Volume bar UI

Multi-hand support

Calibration mode

👤 Author

Houssine Fila
Data & BI enthusiast | Computer Vision beginner
