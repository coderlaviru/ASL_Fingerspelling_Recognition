
# ASL Fingerspelling Recognition
### Real-Time Sign Letter Recognition with Text and Speech Output

An AI-based desktop application that recognizes American Sign Language (ASL) alphabet gestures through a webcam and converts recognized hand signs into text and speech.

The system combines computer vision and machine learning to provide real-time static hand gesture recognition using an ordinary webcam.

## Project Overview

This project uses MediaPipe to detect hand landmarks and a trained Scikit-learn MLPClassifier to classify ASL alphabet gestures.

The recognized letters are displayed in a Tkinter desktop interface, where users can build and edit sentences, convert text into speech, and save completed sentences in an SQLite database.

## Features

- Real-time hand gesture detection through a webcam.
- Detection of 21 hand landmarks using MediaPipe.
- Extraction of 63 normalized hand landmark features.
- ASL alphabet classification using an MLPClassifier.
- Live prediction with confidence scores.
- 80% confidence threshold for accepting predictions.
- One-second gesture-holding mechanism.
- Sentence formation from recognized letters.
- Space, Delete and Clear controls.
- Text-to-speech functionality.
- SQLite database for saving recognized sentences.
- Local webcam processing.

## Dataset

The dataset used for training and evaluating the ASL Fingerspelling Recognition model is publicly available on Kaggle.

**Dataset Link:** [ASL Detection Dataset](https://www.kaggle.com/datasets/coderlaviru/asl-detection-dataset)

The dataset contains images representing ASL alphabet hand gestures and was used for training and evaluating the gesture recognition model.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| MediaPipe | Hand landmark detection |
| Scikit-learn | MLPClassifier model |
| OpenCV | Webcam capture and image processing |
| NumPy | Numerical feature processing |
| Tkinter | Desktop GUI |
| Pillow | Image display |
| pyttsx3 | Text-to-speech |
| SQLite | Sentence storage |
| Joblib | Model serialization |

## System Architecture

```text
        Webcam Input
             |
             v
     OpenCV Frame Capture
             |
             v
  MediaPipe Hand Landmarker
             |
             v
    Detect 21 Landmarks
             |
             v
  Extract 63 Normalized Features
             |
             v
    Trained MLPClassifier
             |
             v
    Letter + Confidence
             |
             v
     Confidence Filtering
       (Minimum 80%)
             |
             v
    1-Second Gesture Check
             |
             v
      Sentence Formation
             |
             v
       Tkinter Interface
          /       \
         v         v
    Text-to-     SQLite
     Speech      Storage
```

## Machine Learning Approach

The application follows a landmark-based classification approach rather than directly classifying raw webcam images.

1. Capture hand gesture images or live webcam frames.
2. Detect 21 hand landmarks using MediaPipe.
3. Normalize landmark coordinates relative to the wrist and hand scale.
4. Extract 63 numerical features (21 landmarks × 3 coordinates).
5. Standardize the extracted features using StandardScaler.
6. Train an MLPClassifier using Scikit-learn.
7. Save the trained model using Joblib.
8. Load the model into the desktop application for real-time predictions.

### Model Evaluation

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 99% |
| Macro Precision | 0.96 |
| Macro Recall | 0.99 |
| Macro F1-Score | 0.97 |
| Weighted Precision | 0.99 |
| Weighted Recall | 0.99 |
| Weighted F1-Score | 0.99 |
| Test Samples | 12,215 |

*Note: These are dataset-based evaluation results. Real-world performance may vary depending on lighting, camera quality, hand positioning and user differences.*

## Project Structure

```text
ASL-Fingerspelling-Recognition/
│
├── asl_tkinter.ipynb
│
├── asl_model.joblib
│
├── hand_landmarker.task
│
├── common.py
│
├── train.py
│
├── requirements.txt
│
├── README.md
│
├── .gitignore
│
└── asl.db
```

**File descriptions:**

- `asl_tkinter.ipynb` – Main desktop application and real-time recognition interface.
- `asl_model.joblib` – Trained machine learning classification model.
- `hand_landmarker.task` – MediaPipe hand detection model asset.
- `common.py` – Hand landmark feature extraction functionality.
- `train.py` – Dataset preparation, model training and evaluation.
- `requirements.txt` – Python dependencies.
- `asl.db` – SQLite database generated for storing recognized sentences.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ASL-Fingerspelling-Recognition.git
cd ASL-Fingerspelling-Recognition
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install opencv-python mediapipe numpy scikit-learn joblib pillow pyttsx3
```

### 4. Download the MediaPipe model asset

Download the Hand Landmarker model:

https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task

Place `hand_landmarker.task` in the project directory if it is not downloaded automatically by the application.

### 5. Run the application

Open and execute:

```text
asl_tkinter.ipynb
```

Make sure the trained model file `asl_model.joblib` is available in the expected project directory.

## How to Use

1. Launch the application.
2. Allow webcam access.
3. Position your hand in front of the camera.
4. Show a supported ASL alphabet gesture.
5. Hold the gesture for approximately one second.
6. The recognized letter is added to the sentence when confidence is at least 80%.
7. Use Space, Delete or Clear to edit the sentence.
8. Select Speak to convert the sentence into audio.
9. Select Save to store the sentence in the SQLite database.

## Current Limitations

- Supports static ASL alphabet gestures only.
- Dynamic letters J and Z are not supported.
- Processes one hand at a time.
- Does not translate complete ASL grammar or sentences.
- Recognition can be affected by lighting, background and camera quality.
- Prediction confidence does not guarantee correctness.

## Future Improvements

- Implement dynamic gesture recognition for J and Z.
- Extend recognition to common ASL words and expressions.
- Support two-hand gesture recognition.
- Improve model generalization using more diverse training data.
- Develop a web-based application.
- Build an Android/mobile application.
- Add multilingual speech output.
- Improve sentence formation and recognition stability.

## Applications

- Accessibility-focused communication.
- Educational tools for learning ASL.
- Sign language demonstration and practice.
- Human-computer interaction.
- Assistive communication technology.

## Author

**Lakshita**

GitHub: https://github.com/coderlaviru

LinkedIn: https://www.linkedin.com/in/lakshitasharma0107/

Dataset Link: [ASL Detection Dataset](https://www.kaggle.com/datasets/coderlaviru/asl-detection-dataset)---

*This project is an academic prototype for static ASL fingerspelling recognition and is not a complete sign language translation system.*
