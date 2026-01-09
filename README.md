![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange.svg)
![CNN](https://img.shields.io/badge/Model-CNN-purple.svg)
![Medical AI](https://img.shields.io/badge/Domain-Medical%20AI-red.svg)
![Accuracy](https://img.shields.io/badge/Accuracy-97%25-brightgreen.svg)
![License](https://img.shields.io/badge/License-Academic-lightgrey.svg)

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
🔗 https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

### Folder Structure
![Folder Structure](FolderStructure.png)

### Dataset Properties

| Property | Value |
|--------|-------|
| Total Images | 7,000+ |
| Image Size | 256 × 256 |
| Classes | 4 |
| Image Type | MRI RGB |

---

## 🖼 Sample Dataset

![Dataset Distribution](Outputs/Train_Test%20Img.png)

---

## 📈 Model Training Performance

### Accuracy Curve
![Accuracy](Outputs/Accuracy%20Curve.png)

### Loss Curve
![Loss](Outputs/Loss%20Curve.png)

Training accuracy reached **~99%** while validation accuracy stabilized around **96–97%**, indicating excellent generalization.

---

## 📊 Confusion Matrix
![Confusion Matrix](Outputs/Confusion%20Matrix.png)

---

## 🧮 Per-Class Accuracy
![Per Class Accuracy](Outputs/Per%20Class%20Accuracy.png)

---

## 📉 ROC Curve
![ROC Curve](Outputs/ROC%20Curve.png)

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
jupyter notebook brain-tumor.ipynb
