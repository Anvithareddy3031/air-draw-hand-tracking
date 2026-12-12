# Hand Gesture Air Canvas

Draw in the air with your hand, using only a webcam. MediaPipe Hands tracks the hand in the browser and a small Flask app serves the page.

## Features
- Live hand landmark tracking
- **Draw** with your index fingertip
- **Erase** to clear the canvas
- **Energy** effect triggered by pinching thumb and index finger

## Run
```bash
pip install flask
python app.py
```
Open http://127.0.0.1:5000 and allow camera access. MediaPipe loads from a CDN, so you need internet.

**Built with:** Python, Flask, JavaScript, MediaPipe, HTML canvas
