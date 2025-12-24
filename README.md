# Volleyball Detection using OpenCV

A computer vision project that detects volleyballs and players in video footage using OpenCV, color masking, and Haar Cascade classifiers. The system also counts and displays the number of players from each team in real-time.

## Project Overview

This project uses computer vision techniques to automatically detect and track:
- **Volleyball**: Detected using HSV color masking with yellow color range and contour detection
- **Players**: Detected using custom Haar Cascade classifier for full body detection
- **Team Counting**: Estimates player count for both teams

The system processes video input and identifies both the ball and players in real-time.

## Methodology

### Volleyball Detection
1. **Color-based Detection**: 
   - Converts video frames from BGR to HSV color space
   - Applies yellow color range mask (HSV: [20, 100, 100] to [35, 255, 255]) to isolate the volleyball
   - Uses morphological operations (opening and dilation) to reduce noise
   - Detects contours and filters by:
     - Area (100-800 pixels)
     - Circularity (0.7-1.2)
     - Radius (5-30 pixels)
   - Draws green circle around detected volleyball

### Player Detection
1. **Haar Cascade Classifier**:
   - Uses  `haar_full_body.xml` model for full body detection
   - Applies region of interest (ROI) mask to focus on court area (coordinates: 100, 150 to 1340, 700)
   - Converts masked frame to grayscale for detection
   - Uses `scaleFactor=1.1` and `minNeighbors=1` for detection sensitivity
   - Draws blue bounding boxes around detected players
   - Divides total detections by 2 to estimate players per team

## Technologies Used

- Python 3.x
- OpenCV (cv2)
- NumPy
- HaarCascade model

## Features

- Real-time volleyball detection using yellow color masking
- Full body player detection using Haar Cascades
- Region of Interest (ROI) masking to focus on court area
- Team player counting (splits detections between two teams)
- Visual feedback with bounding boxes and player counts
- Press 'd' to exit video playback
