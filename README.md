# 🤟 Sign Language Detection System

A real-time sign language detection system built with Python, OpenCV, and MediaPipe. It captures video from a webcam, tracks hand landmarks, and (in progress) classifies hand gestures into sign language letters/words.

---

## ✨ Features

- Real-time webcam capture using OpenCV
- Hand landmark detection and tracking (MediaPipe)
- Modular structure (`hand_tracking.py` + `main.py`)
- gesture classification and on-screen prediction display

---

## 🛠️ Tech Stack

| Tool        | Purpose                   |
| ----------- | ------------------------- |
| Python 3.11 | Core language             |
| OpenCV      | Video capture and display |
| MediaPipe   | Hand landmark detection   |
| NumPy       | Numerical operations      |

---

## 📁 Project Structure

```
SignLanguageProj/
├── hand_tracking.py   # Hand detection / camera test module
├── main.py            # Main entry point
├── requirements.txt   # Project dependencies
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11
- A working webcam
- Windows, macOS, or Linux

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/Varun-bit3526/SignLanguageProj.git
   cd SignLanguageProj
   ```

2. **Create and activate a virtual environment**

   ```bash
   # Windows
   py -3.11 -m venv .venv
   .venv\Scripts\activate

   # macOS / Linux
   python3.11 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install opencv-python mediapipe numpy
   ```

### Run

```bash
py -3.11 hand_tracking.py
```

Press **`q`** to quit the camera window.

---

## 🎥 Troubleshooting: Camera Not Opening

If you see this error on Windows:

```
cv::VideoCapture::open VIDEOIO(DSHOW): backend is generally available but can't be used to capture by index
```

Try the following:

1. **Specify the backend explicitly**
   ```python
   cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)
   ```
2. **Try a different camera index** (`1` or `2`) if you have multiple cameras.
3. **Try the Media Foundation backend**
   ```python
   cap = cv2.VideoCapture(0, cv2.CAP_MSMF)
   ```
4. Close other apps using the camera (Zoom, Teams, etc.).
5. Enable camera access: **Settings → Privacy & security → Camera**.

---

## 🗺️ Roadmap

- [✅] Set up project and virtual environment
- [✅] Webcam capture test with OpenCV
- [✅] Hand landmark detection with MediaPipe
- [✅] Dataset collection (landmarks or images per sign)
- [✅] Train a gesture classification model
- [✅] Real-time prediction overlay

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 👤 Author

**Varun**
GitHub: [@Varun-bit3526](https://github.com/Varun-bit3526)

---

## 🙏 Acknowledgements

- [OpenCV](https://opencv.org/)
- [MediaPipe](https://developers.google.com/mediapipe)
