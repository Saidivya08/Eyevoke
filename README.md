# Eyevoke – An AI-Powered Blink-Based Communication Interface

## Overview

Eyevoke is a real-time, AI-powered assistive communication system designed to help individuals with speech and motor impairments communicate using intentional eye blinks.

The system uses computer vision and facial landmark detection to monitor eye movements through a standard webcam. Users can navigate communication sentences, select messages, and convert them into speech without using physical input devices.

Eyevoke aims to provide an accessible, affordable, and user-friendly communication solution without requiring additional specialized hardware.

---

## Key Features

### Blink-Based Interaction

- Real-time eye blink detection using a standard webcam
- Differentiation between natural and intentional blinks
- Hands-free communication
- Eye Aspect Ratio (EAR) based blink detection

### Dual Communication Modes

#### Manual Mode

- Short blink to navigate to the next sentence
- Long blink to select and speak the highlighted sentence
- Allows users to control navigation at their own pace

#### Auto-Scroll Mode

- Automatically highlights communication sentences
- Long blink to select and speak the highlighted sentence
- Adjustable scrolling speed
- Reduces the effort required for navigation

### Communication Interface

- Predefined communication sentences
- Add, edit, and delete custom sentences
- Simple and accessible user interface
- Light and dark theme support
- Flexible switching between communication modes

### Text-to-Speech Conversion

- Converts selected sentences into audible speech
- Supports offline speech generation
- Enables real-time communication

### Single-Face Detection

- Processes one user's facial landmarks at a time
- Helps maintain focused blink detection

### Real-Time Processing

- Continuous webcam-based monitoring
- Frame-based blink detection
- No additional specialized hardware required

---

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

### Additional Technologies

- Threading
- REST API
- MJPEG Video Streaming

### Development Tools

- Visual Studio Code
- Git
- GitHub

---

## How It Works

1. The webcam captures a live video feed.
2. MediaPipe detects facial and eye landmarks.
3. Eye Aspect Ratio (EAR) is calculated using eye landmark coordinates.
4. Blink duration is analyzed to identify intentional blink actions.
5. The selected communication mode determines the corresponding action.
6. The user navigates or selects a communication sentence.
7. The selected sentence is converted into speech using pyttsx3.

---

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
├── .gitignore
├── requirements.txt
└── README.md
```

---

## System Requirements

- Python 3.10.x
- Laptop or desktop computer
- Built-in or external webcam
- Adequate lighting conditions
- Web browser

---

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Saidivya08/Eyevoke.git
cd Eyevoke
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Start the Backend Server

```bash
cd backend
python app.py
```

The Flask backend runs at:

```text
http://127.0.0.1:5000
```

### 6. Launch the Frontend

Open `frontend/index.html` in a web browser.

Select **Start Communication** to begin using Eyevoke.

---

## Applications

Eyevoke is designed to support individuals with communication difficulties and limited motor control, including individuals affected by:

- Amyotrophic Lateral Sclerosis (ALS)
- Locked-in Syndrome
- Stroke-related motor impairments
- Cerebral Palsy
- Other motor and speech impairments

---

## Project Objective

To develop a low-cost, accessible, and intelligent assistive communication interface that enables individuals with limited motor abilities to express their needs independently through intentional eye blinks.

---

## Future Enhancements

- Caregiver and family notification system
- Personalized blink threshold calibration
- Multilingual communication support
- Mobile application development
- Standalone assistive communication device
- Smart home device integration

---

## Author

**Sri Sai Divya R**

CSE Undergraduate

GitHub: [Saidivya08](https://github.com/Saidivya08)

Developed as part of an academic team project.

---

*From a blink to a message — from silence to connection.*
