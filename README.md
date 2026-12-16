# Deepfake Detector

## Installation

Clone the repository:

```bash
git clone https://github.com/priyanshi-717/Deepfake-Detector-TL.git
cd Deepfake-Detector-TL
```

Install dependencies:

```bash
pip install -r requirements.txt
```



### 📖 Detailed Description

AI-generated faces and deepfake videos are everywhere today. In this project, you will build a **Deepfake Detection Web App** that takes an image or short video, extracts faces frame-by-frame, and predicts whether the media is **Real or AI-Manipulated**, highlighting suspicious confidence scores.

**1st-Year Friendly Approach:** You do **not** need to train massive Vision Transformers from scratch! You will start by learning how face detection and pre-trained deep learning models work (using HuggingFace / PyTorch), build an end-to-end **Streamlit or Gradio web app**, and then optionally fine-tune or compare two models in Week 3.

### 🎯 Pre-requisites & What You’ll Learn

- **Pre-requisites:** Basic Python. Curiosity about AI & Computer Vision—all ML/PyTorch basics are covered in Week 1!
- **What You’ll Learn:** Video/image processing with OpenCV, face cropping (MediaPipe/MTCNN), using pre-trained CNN/ViT deepfake classifiers from HuggingFace, evaluating accuracy/false positives, and deploying an interactive AI demo.
### 📅 4-Week Roadmap (Learn + Build)

- **Week 1 — Python CV & ML Foundations (Learn)**
    - Set up Python, Google Colab (free GPU!), OpenCV, and PyTorch/HuggingFace `transformers`.
    - Learn how images are represented as tensors and how CNNs / Vision Transformers classify images.
    - *Milestone:* Load a sample video, extract frames, and crop faces automatically using OpenCV/MediaPipe.
- **Week 2 — Pre-Trained Detector MVP (Core MVP)**
    - Run an open-source pre-trained deepfake image/face classifier (from HuggingFace) on cropped faces.
    - Build a simple **Streamlit** app where a user uploads an image and gets a Real vs. Fake confidence score.
    - *Milestone:* Working image deepfake detector web app.
- **Week 3 — Video Analysis & Model Comparison (Tinker Twist)**
    - Extend the pipeline to short videos: sample N frames, run face detection + classification on each, and aggregate scores across time.
    - Test on a small public benchmark subset (e.g., FaceForensics++ samples or Celeb-DF) and visualize where the model succeeds or fails.
    - *Milestone:* Video-ready detector + accuracy/confusion matrix report.
- **Week 4 — Polish, Deploy & Demo**
    - Deploy your app to **HuggingFace Spaces** or **Streamlit Cloud** (free!).
    - Write a clear README explaining the pipeline and record your 2-minute demo video.

---

### 📚 Learning & Implementation Resources

- **Deep Learning Basics (Beginner-Friendly):** 3Blue1Brown — Neural Networks · PyTorch 60-Minute Blitz
- **Pre-Trained Models & Hosting:** HuggingFace Transformers Docs · Streamlit Quickstart
- **Face Extraction:** MediaPipe Face Detector (Python)
- **Datasets (Small Samples):** Kaggle Deepfake Detection Datasets

---

### 📦 Deliverables

- [ ]  End-to-end face-extraction + Real/Fake classification pipeline (image + short video)
- [ ]  Deployed Streamlit / HuggingFace Spaces web app
- [ ]  GitHub repo with accuracy notes + 2-minute demo video

---

## Contributor: Divisha (@divishakh)

## Proposed Methodology

### Overall Pipeline

Input Video/Image → Frame Extraction → Face Detection → Face Cropping → Pre-trained Classifier → Real/Fake Score

### Week 1: Foundations and Face Extraction

**1. Environment setup**
- Python and Google Colab, with OpenCV, PyTorch, NumPy and MediaPipe.
- Project structure: `notebooks/`, `src/`, `data/sample/`, `outputs/`.

**2. Image processing (OpenCV)**
- Load an image and display it with its dimensions (height, width, channels).
- Convert between BGR and RGB, since OpenCV loads BGR while MediaPipe and matplotlib expect RGB.
- Resize and crop images.
- Convert an image to a PyTorch tensor (HWC → CHW, scaled to 0-1) to understand how images are represented as tensors.

**3. Video processing (OpenCV)**
- Load a sample video with `cv2.VideoCapture` and read its FPS.
- Extract frames at a fixed interval (one frame per second) and display selected frames.
- Save the extracted frames in a separate directory.

**4. Face detection and cropping (MediaPipe)**
- Detect faces in each extracted frame.
- Convert MediaPipe's relative bounding boxes to pixel coordinates and draw them on the frame.
- Crop each face with a small margin and save it separately.
- Handle edge cases: no face detected (skip the frame), multiple faces, and faces near the frame edge.
- Test on multiple images and videos.

**Expected output:** a working pipeline that turns an input video into saved face images.

### Concepts Studied
- Images as pixel arrays and tensors.
- CNNs: learned filters that extract features for image classification.
- Vision Transformers: split an image into patches and use attention across them.
- Pre-trained models: reuse features learned on large datasets instead of training from scratch.

### Upcoming Weeks (Plan)
- **Week 2:** run a pre-trained HuggingFace deepfake classifier on cropped faces and build a Streamlit image demo.
- **Week 3:** extend to video by sampling N frames, aggregating scores over time, and evaluating on a small benchmark with a confusion matrix.
- **Week 4:** deploy the app to HuggingFace Spaces or Streamlit Cloud and record a demo.

### Tech Stack
Python, OpenCV, MediaPipe, PyTorch, NumPy, HuggingFace Transformers, Streamlit
