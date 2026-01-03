



---

# 🏷️ LabelMe Setup on Ubuntu (20.04 / 22.04)

This repository provides a **step-by-step guide** to install and use **LabelMe**, a popular image annotation tool, on **Ubuntu Linux**.
It is suitable for **computer vision, deep learning, and YOLO dataset preparation**.

---

## ✅ Supported Systems

* Ubuntu **20.04 / 22.04**
* Python **3.9+ (Recommended)**
* Works with **YOLO, Detectron, TensorFlow, PyTorch**

---

## 🚀 Installation Methods

---

## ✅ Method 1 (Recommended): Install using `pip`

### 🔹 Step 1: Update system

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv
```

---

### 🔹 Step 2: Create a virtual environment

```bash
python3 -m venv labelme_env
source labelme_env/bin/activate
```

---

### 🔹 Step 3: Install LabelMe

```bash
pip install --upgrade pip
pip install labelme
```

---

### 🔹 Step 4: Verify installation

```bash
labelme --version
```

---

### 🔹 Step 5: Run LabelMe

```bash
labelme
```

🎉 The GUI should open successfully.

---

## ✅ Method 2: Install using Conda (Optional)

```bash
conda create -n labelme python=3.9 -y
conda activate labelme
pip install labelme
labelme
```

---

## ❗ Common Ubuntu Issues & Fixes

### 🔴 Qt Plugin Error (`xcb`)

```bash
sudo apt install -y libxcb-xinerama0
```

---

### 🔴 OpenGL / libGL error

```bash
sudo apt install -y libgl1
```

---

### 🔴 Permission denied

Use **virtual environment** or:

```bash
pip install --user labelme
```

---

## 📁 LabelMe Usage Basics

### Open an image folder

```bash
labelme /path/to/images
```

### Open a single image

```bash
labelme image.jpg
```

---

## 💾 Annotation Output Format

* Annotations are saved as **JSON**
* One JSON file per image:

```
image_name.jpg
image_name.json
```

---

## 🔄 Convert LabelMe JSON → YOLO Format

### Install converter

```bash
pip install labelme2yolo
```

### Convert annotations

```bash
labelme2yolo --json_dir annotations/ --out_dir yolo_labels/
```

---

## 🧠 Pro Tips (Computer Vision Best Practices)

* Use **PNG** images for accurate annotation
* Keep **label names consistent** (case-sensitive)
* Use **Ctrl + Z** to undo
* Backup JSON files regularly
* Convert to YOLO **only after finalizing labels**
* Use **Python 3.10** for best compatibility

---

## ✅ Verify Setup

```bash
labelme
```

If the GUI opens → **Setup Successful** 🎯

---

## 📌 Future Extensions

* LabelMe → **YOLOv8 Training Pipeline**
* Polygon → Bounding Box Conversion
* Dataset Folder Structure for YOLO
* **CVAT vs LabelMe Comparison**
* Annotation Automation Tips

---

## 👨‍💻 Author

**Anoop Morya**
Computer Vision Engineer
Specialized in OCR, Object Detection, Robotics & AI Systems

---

## 📜 License

This guide is provided under the **MIT License**.

---

### ⭐ If this helped you

Please **star the repository** and share with the community 😊

---


