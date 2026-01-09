# 🧠 Brain Tumor Classification from MRI Images using Deep CNN

A deep learning–based medical imaging system that classifies **brain MRI scans** into **four tumor categories** using a **Convolutional Neural Network (CNN)**.  
This project demonstrates how Artificial Intelligence can assist radiologists in **early, accurate, and automated diagnosis**.

---

## 📌 Project Overview

Brain tumors are abnormal growths in the brain that require **early and precise diagnosis** for effective treatment. Manual MRI analysis is slow and subjective.  
This project uses **Deep Convolutional Neural Networks (CNNs)** to automatically classify MRI images into:

- **Glioma**
- **Meningioma**
- **Pituitary Tumor**
- **No Tumor**

Developed as a **Final Year B.Tech Project (2026)** at **Haldia Institute of Technology**.

---

## 🎯 Objectives

- Build a **CNN-based multi-class tumor classifier**
- Apply **image preprocessing & augmentation**
- Evaluate using:
  - Accuracy & Loss curves  
  - Confusion Matrix  
  - ROC–AUC  
  - Per-class accuracy  

---

## 🗂 Dataset

**Kaggle Brain Tumor MRI Dataset**

### Folder Structure
Brain Tumor/
│
├── Training/
│ ├── glioma/
│ ├── meningioma/
│ ├── pituitary/
│ └── notumor/
│
|── Testing/
|   ├── glioma/
|   ├── meningioma/
|   ├── pituitary/
|   └── notumor/
|
|── Outputs/
|
|── brain-tumor.ipynb
|
|── requirments.txt


### Dataset Properties

| Property | Value |
|--------|-------|
| Total Images | 7,000+ |
| Image Size | 256 × 256 |
| Classes | 4 |
| Image Type | MRI RGB |

---

## 🖼 Sample Dataset

![Dataset Distribution](Train_Test Img.png)

---

## 🔄 Preprocessing

- Resize to **256×256**
- Normalize pixel values
- Data Augmentation:
  - Rotation
  - Zoom
  - Width & height shift
  - Horizontal flip
- One-hot encoded labels

---

## 🧠 CNN Architecture

The deep CNN model contains:
- Convolution + ReLU layers
- MaxPooling
- Dropout
- Dense layers
- Softmax output (4 classes)

**Training setup**
- Optimizer: **Adam**
- Loss: **Categorical Crossentropy**
- Batch size: **32**
- Epochs: **40**

---

## 📈 Model Training Performance

### Accuracy Curve
![Accuracy](Accuracy Curve.png)

### Loss Curve
![Loss](Loss Curve.png)

Training accuracy reached **~99%** while validation accuracy stabilized around **96–97%**, indicating excellent generalization.

---

## 📊 Confusion Matrix

![Confusion Matrix](Confusion Matrix.png)


---

## 🧮 Per-Class Accuracy

![Per Class Accuracy](Per Class Accuracy.png)

---

## 📉 ROC Curve

![ROC Curve](ROC Curve.png)


---

## 🛠 Tech Stack

- Python  
- TensorFlow / Keras  
- NumPy  
- OpenCV  
- Matplotlib  
- Scikit-learn  

---

## 🚀 How to Run

1. Install libraries:
```bash
pip install tensorflow numpy matplotlib scikit-learn opencv-python
