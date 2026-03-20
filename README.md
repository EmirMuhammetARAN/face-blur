# Face Blur with OpenCV

This repository provides a simple Jupyter notebook for real-time face blurring using OpenCV and your webcam.

## Features
- Detects faces in webcam video stream
- Applies Gaussian blur to detected faces
- Uses OpenCV's built-in haarcascade for face detection (no extra files needed)

## Requirements
- Python 3.x
- OpenCV (`opencv-python`)

## Usage
1. Install OpenCV:
   ```bash
   pip install opencv-python
   ```
2. Open `face_blur.ipynb` in Jupyter Notebook or VS Code.
3. Run the notebook. The webcam will start, and faces will be blurred in real-time.

## Notes
- The haarcascade XML file is accessed via OpenCV's internal path (`cv.data.haarcascades`). You do not need to add it to the repo.
- Make sure your webcam is connected.

## License
This project is for educational purposes. OpenCV's haarcascade license is included with the library.
