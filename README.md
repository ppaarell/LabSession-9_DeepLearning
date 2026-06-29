# 🧠 Deep Learning: CIFAR-10 CNN & DeepFake LipSync

Welcome to the **Lab Session 9 Deep Learning Practice** repository! This project was developed as part of the Big Data & Data Analytics course at the **Social Computing & Big Data (SCBD) Laboratory, Telkom University**. 

This repository contains two primary machine learning implementations: an optimized Convolutional Neural Network (CNN) for image classification and an audio-driven DeepFake LipSync generator using Wav2Lip.

---

## 📂 Repository Structure

```text
├── Notebooks/
│   ├── CIFAR_10_CNN_DEEP_LEARNING_2025.ipynb   # Image classification notebook
│   └── DeepFake_LipSync.ipynb                  # Wav2Lip audio-video sync notebook
├── Assets/
│   ├── Practice 1.jpeg                         # Sample external image for CNN testing
│   ├── Practice 2.jpg                          # Sample external image for CNN testing
│   ├── taylorswift.mp4                         # Source video for LipSync
│   └── speech1.wav                             # Target audio for LipSync
├── Modul Mahasiswa Week 12 Deep Learning - 2025.pdf # Theoretical & practical guide
└── README.md
```

## 🖼️ Project 1: CIFAR-10 Image Classification (CNN)
An optimized CNN built from scratch to classify images into 10 categories (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck).

### ✨ Features
- Custom Architecture: Utilizes Conv2D, MaxPooling, Dropout, and Dense layers.
- Highly Optimized Pipeline: Implements tf.data.AUTOTUNE, data caching, prefetching, and mixed-precision (mixed_float16) to drastically reduce training time and prevent memory exhaustion (OOM).
- Smart Training: Uses CosineDecay for learning rate scheduling and EarlyStopping to restore the best model weights automatically.
- External Image Testing: Includes a built-in utility allowing users to upload their own images (e.g., Practice 1.jpeg) and run predictions directly against the trained model.

### 🛠️ Tech Stack
- TensorFlow / Keras
- NumPy
- Matplotlib (for plotting prediction confidence bars)
- PIL (Python Imaging Library for external uploads)

## 🗣️ Project 2: DeepFake Audio-Driven LipSync (Wav2Lip)
This project leverages the Wav2Lip neural network to perform highly accurate, audio-driven facial animation. It takes a source video containing a face and a target audio file, synthesizing a new video where the person's lip movements perfectly match the new audio.

### ✨ Features
- Automated Environment Setup: Automatically clones the Wav2Lip repository and downloads the required pretrained models (GANs, ResNet, etc.).
- Dynamic Video Resizing: Automatically downscales videos larger than 1080p to 720p to prevent processing crashes.
- Custom Inputs: Users can process their own videos and audio tracks. (Default examples: taylorswift.mp4 synced to speech1.wav).
- End-to-End Execution: Processes the data and provides a direct download link to the finalized result_voice.mp4.

### 🛠️ Tech Stack
- PyTorch
- Wav2Lip Pretrained Models
- OpenCV (cv2)
- FFmpeg / librosa / moviepy (for audio/video processing)

### 🚀 How to Run
Because both notebooks heavily rely on specific environment setups and GPU acceleration, Google Colab is highly recommended.

Running the CNN Classifier:
1. Open CIFAR_10_CNN_DEEP_LEARNING_2025.ipynb in Google Colab.
2. Go to Runtime > Change runtime type and select GPU (T4 or higher).
3. Run all cells sequentially.
4. When prompted by the file upload cell, you can upload Practice 1.jpeg or Practice 2.jpg to see the model predict external data.

Running the Wav2Lip DeepFake:
Open DeepFake_LipSync.ipynb in Google Colab.
1. Go to Runtime > Change runtime type and select GPU.
2. Run Step 1 to download all dependencies and pretrained models.
3. Run Step 2 to upload your source video (e.g., taylorswift.mp4).
4. Run Step 3 to upload your target audio (e.g., speech1.wav).
5. Run Step 4 to start the crunching process (Note: This may take a few minutes depending on the video length).
6. Run Step 5 to download your generated DeepFake video!

Developed by Farel Ramadhana | R&D Team, SCBD Laboratory 2025
