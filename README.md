# Eyevoke – An AI-Powered Blink-Based Communication Interface

## Overview

Eyevoke is an AI-powered assistive communication system designed to help individuals with speech and motor impairments communicate using intentional eye blinks.

The system uses a standard webcam to detect eye movements and converts selected sentences into speech without requiring additional hardware.

## Key Features

- Real-time eye blink detection
- Webcam-based communication
- Manual and Auto-Scroll communication modes
- Text-to-speech conversion
- Customizable communication sentences
- Adjustable auto-scroll speed
- Light and dark themes
- Single-face detection
- User-friendly interface

## Communication Modes

### Manual Mode

- Short blink: Navigate to the next sentence
- Long blink: Select and speak the sentence

### Auto-Scroll Mode

- Sentences are highlighted automatically
- Long blink: Select and speak the highlighted sentence

## Technology Stack

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- Flask
- Flask-CORS

### Computer Vision
- OpenCV
- MediaPipe
- NumPy
- Eye Aspect Ratio (EAR)

### Speech Conversion
- pyttsx3

## Project Structure

```text
Eyevoke/
├── backend/
│   ├── app.py
│   ├── eyevoke_autoscroll.py
│   └── eyevoke_manual_blink.py
├── frontend/
│   ├── assets/
│   ├── index.html
│   ├── script.js
│   └── style.css
└── README.md
```

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/Saidivya08/Eyevoke.git
cd Eyevoke
```

Install the required libraries using Python 3.10:

```bash
pip install opencv-python mediapipe==0.10.21 numpy pyttsx3 flask flask-cors
```

Start the backend server:

```bash
cd backend
python app.py
```

Open `frontend/index.html` in a web browser and select Start Communication.

## Applications

Eyevoke is designed to support individuals with limited motor control and communication difficulties, including people affected by ALS, stroke, cerebral palsy and locked-in syndrome.

## Project Objective

To provide an accessible, affordable and hardware-independent assistive communication interface that promotes independent communication.

## Repository Maintainer

**Saidivya**

GitHub: [Saidivya08](https://github.com/Saidivya08)

Developed as an academic team project.

---

*From a blink to a message — from silence to connection.*
