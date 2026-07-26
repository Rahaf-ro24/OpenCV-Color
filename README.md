# Real-Time Color Detection and Tracking using OpenCV

This project is a Computer Vision application built with Python and OpenCV that detects and tracks specific colors (Blue, Red, and Black) in real-time using a webcam feed.

## 🌟 Features
- Real-Time Detection: Processes live webcam feed to identify colors using HSV color space.
- Multi-Color Tracking: Detects Blue, Red, and Black objects simultaneously with color-coded bounding boxes.
- Noise Reduction & Filtering: Optimized HSV thresholds to filter out skin tones (false positives) and background noise.

## 🛠️ Tech Stack & Libraries
- Language: Python 3.10
- Libraries: OpenCV (cv2), NumPy

## 🚀 How to Run
1. Clone the repository:
   ```bash'''
git clone https://github.com/Rahaf-ro24/OpenCV-Color.git
2. Activate your Conda environment:
conda activate opencv_env
3. Run the script:
python color_detection.py
