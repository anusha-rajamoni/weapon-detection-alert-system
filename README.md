# Weapon Detection Alert System 🚨

A real-time weapon detection system that monitors CCTV or live video feeds using computer vision and deep learning, and triggers instant alerts when a weapon is identified.

## 🔍 Overview

This project uses object detection models to scan video streams in real time, flag potential weapons, and automatically notify relevant personnel via SMS, email, or an on-site alarm — helping reduce response time in security-critical environments.

## ✨ Features

- Real-time weapon detection from CCTV / live video feeds
- Deep learning–based object detection (YOLO)
- Computer vision preprocessing with OpenCV
- Instant alerting via SMS / email / alarm on detection
- Web-based interface to view live feed and detection status

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Detection Models | YOLO, TensorFlow, PyTorch |
| Computer Vision | OpenCV |
| Backend | Python, Flask |
| Frontend | HTML5, CSS3, JavaScript (ES6) |

## 📂 Project Structure

```
weapon-detection-alert-system/
├── static/              # CSS, JS, images
├── templates/           # HTML templates (Flask)
├── models/              # Trained YOLO weights / model files
├── app.py               # Flask application entry point
├── detector.py          # Detection & alerting logic
├── requirements.txt     # Python dependencies
└── README.md
```

## ⚙️ Setup & Installation

```bash
# Clone the repository
git clone https://github.com/anusha-rajamoni/weapon-detection-alert-system.git
cd weapon-detection-alert-system

# Create a virtual environment
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

Then open `http://localhost:5000` in your browser.

## 🚀 My Contribution

As the Frontend Developer on this project, I built the web interface that displays the live feed and detection alerts, and integrated it with the Flask backend serving the YOLO/OpenCV detection pipeline.

## 📌 Future Improvements

- Multi-camera feed support
- Mobile push notifications
- Detection confidence dashboard / analytics

## 📄 License

This project is for educational/academic purposes.
