# 🖼️ AI Image Classifier (Streamlit + MobileNetV2)

This is a simple **web app built with [Streamlit](https://streamlit.io/)** that lets you upload an image and uses **MobileNetV2 (pre-trained on ImageNet)** to predict what’s in the image.

It runs entirely locally — no API keys required.

---

## 🚀 Features

- Upload `.jpg` or `.png` images from your computer.
- See the top-3 ImageNet predictions with confidence scores.
- Uses TensorFlow Keras’ `MobileNetV2` under the hood.
- Caches the model so it only loads once per session.

---

## 📦 Requirements

- Python **3.9+** (on macOS, make sure it’s compiled with OpenSSL, not LibreSSL).
- Virtual environment recommended.

Python packages used:

- `streamlit`
- `tensorflow` (includes `keras`)
- `opencv-python` (for image resizing)
- `pillow` (PIL for image handling)
- `numpy`

---

## 🛠️ Installation

1. **Clone this repo** (or copy the code):
   git clone https://github.com/Kostiantin/image_classifier.git
   cd image_classifier

2. Create and activate a virtual environment:
    python3 -m venv .venv
    source .venv/bin/activate   # macOS/Linux
    # or on Windows PowerShell:
    # .\.venv\Scripts\activate

3. Install the dependencies:
    pip install --upgrade pip setuptools wheel
    pip install streamlit tensorflow pillow opencv-python numpy

## ▶️ Running the App

    python -m streamlit run main.py


## 📝 How It Works

1. The app loads MobileNetV2 pre-trained on ImageNet.

2. When you upload an image and click “Classify Image”:

    - The image is resized to 224×224 and preprocessed.

    - MobileNetV2 predicts probabilities for 1,000 ImageNet classes.

    - The app displays the top-3 predictions with confidence scores.