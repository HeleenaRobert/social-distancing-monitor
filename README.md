# 🧍‍♂️ Social Distancing Monitor Using OpenCV & MobileNetSSD

![Banner](banner.png)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-blueviolet?logo=opencv)](https://opencv.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Made by Heleena Robert](https://img.shields.io/badge/Made%20by-Heleena%20Robert-8A2BE2?style=flat-square)](https://github.com/HeleenaRobert)

A real-time computer vision system that monitors social distancing violations in videos using the MobileNetSSD model.  
It detects people, calculates distances between them, and flags unsafe proximity with visual cues.

---

## 📜 Description

This project uses **object detection** and **centroid distance analysis** to highlight individuals who are not maintaining safe distances in a video feed.

Bounding box color codes:

- 🟩 **Green** → Safe distance maintained  
- 🟥 **Red** → Violation detected  

The system processes video files, applies annotations, and saves the result in the `output/` folder.

---

## 🚀 Features

- Real-time **people detection** using MobileNetSSD
- **Euclidean distance** computation between detected centroids
- Visual alerts with **dynamic bounding boxes**
- **Customizable** distance threshold
- Optional **live video display**
- Saves processed output with annotations

---

## 🛠️ Technologies Used

- Python 3
- OpenCV
- NumPy
- Pretrained MobileNetSSD (Caffe format)

---

## 📁 Project Structure

```plaintext
social-distancing-monitor/
│
├── models/
│   ├── MobileNetSSD_deploy.prototxt
│   └── MobileNetSSD_deploy.caffemodel
│
├── input/
│   └── input.mp4
│
├── output/
│   └── output.mp4
│
├── social_distancing.py
├── requirements.txt
├── banner.png
├── README.md
├── LICENSE
└── .gitignore
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/HeleenaRobert/social-distancing-monitor.git
cd social-distancing-monitor
```

### 2️⃣ Create a Virtual Environment (Optional but Recommended)

```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

1. Place your input video in the **`input/`** folder (default: `input/input.mp4`).  
2. Ensure the `.prototxt` and `.caffemodel` files are in the **`models/`** folder.  
3. Run the script:

   ```bash
   python social_distancing.py
   ```

4. Press **`q`** to quit early if live video display is enabled.  
5. Processed video will be saved in **`output/`** folder (default: `output/output.mp4`).  

---

## 📽️ Output Sample

The output video shows:

- People with **green boxes** if maintaining safe distance.
- People with **red boxes** if within unsafe proximity.
- Real-time FPS display.

---

## 📝 License

[MIT License](LICENSE)
© Heleena Robert  
Feel free to fork, use, and contribute ❤️

---

## 👤 Author

Developed by [Heleena Robert](https://github.com/HeleenaRobert)
