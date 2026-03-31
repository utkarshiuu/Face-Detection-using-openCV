# Face Recognition

Simple face recognition demo using a webcam.

## Description

This simple script (`face_recognizer.py`) loads a reference image (`face_image.jpg`), encodes the face, then opens your webcam and tries to recognize that person in real time. A labeled rectangle is drawn around detected faces. Press `q` to quit.

## Requirements
    
- Python 3.8+

Install with typing this command on the terminal:

```
pip install face_recognition opencv-python numpy
```



## Usage

1. Place a reference image named `face_image.jpg` in the same folder as `face_recognizer.py`.
2. Run:

```
python face_recognizer.py
```

3. A window titled "Face Recognition" will open showing webcam feed. Press `q` to quit.


