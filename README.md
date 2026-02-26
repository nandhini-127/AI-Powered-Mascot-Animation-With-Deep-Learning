# 🎬 AI-Powered Mascot Animation with User Voice Integration

An AI-based system that generates an animated mascot video from a single uploaded image and synchronizes it with user-provided voice audio.

Users upload:
- 🖼 A mascot image  
- 🎤 A voice audio file  

The system generates a talking animated mascot video with the uploaded voice combined and synchronized.

---

## 🚀 Features

-  Upload custom mascot image
-  Upload user voice audio
-  Deep Learning-based mascot animation
-  Lip-sync animation generation
-  Automatic video creation
-  Voice-video synchronization
-  Flask-based web interface

---

## 🧠 System Workflow

### 1️⃣ Upload Inputs
- User uploads mascot image (.jpg / .png)
- User uploads voice audio (.wav / .mp3)

### 2️⃣ Image Processing
- CNN extracts mascot features
- Key facial regions are identified

### 3️⃣ Animation Generation
- Animation frames are generated
- Mouth movement is adjusted based on audio waveform

### 4️⃣ Audio-Video Synchronization
- User voice is processed
- Lip-sync animation is aligned with speech timing

### 5️⃣ Final Output
- Frames are converted into video
- User voice is merged with video
- Final animated talking mascot (.mp4) is generated

---

## 🛠 Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- Flask
- MoviePy
- NumPy
- Librosa (Audio Processing)
- HTML / CSS

---

## ⚙ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/nandhini-127/AI-Powered-Mascot-Animation-With-Deep-Learning.git
cd AI-Powered-Mascot-Animation-With-Deep-Learning
```
### 2️⃣ Create Virtual Environment (Recommended)

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install flask opencv-python tensorflow keras numpy moviepy librosa
```

### ▶ Running the Application

```bash
python app.py
```

### Open your browser and go to:

```bash
http://127.0.0.1:5000/
```

- Upload the mascot image and voice file to generate the animated video.

---

## 🎥 Output

- Generated animated video (.mp4)

- Talking mascot animation

- User voice synchronized with lip movement

---

## 📌 Supported Formats

- Image: JPG, PNG

- Audio: WAV, MP3

- Output: MP4

---

## 🔮 Future Enhancements

- Real-time voice recording

- 3D mascot animation

- Multi-language support

- Background music integration

- Cloud deployment (AWS / Heroku)

---


