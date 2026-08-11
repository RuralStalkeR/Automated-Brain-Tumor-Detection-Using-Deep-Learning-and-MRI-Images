# Automated Brain Tumour Detection Using MRI & Deep Learning

An end-to-end deep learning pipeline for automated brain tumour classification from MRI scans using Convolutional Neural Networks, transfer learning, and Grad-CAM explainability.

---

## Overview

Brain tumours are abnormal growths of cells within the brain, and early detection is an important component of diagnosis and treatment planning. Magnetic Resonance Imaging (MRI) provides detailed soft-tissue information, but manually interpreting large numbers of scans can be time-consuming and dependent on specialist expertise.

This project develops an **automated MRI-based brain tumour classification system using deep learning**.

The system processes MRI images and uses convolutional neural networks to classify them into tumour and non-tumour categories. In addition to classification, the pipeline includes model evaluation and **Grad-CAM visualisation** to provide insight into the image regions influencing predictions.

The project was developed as a computer-aided detection research prototype and is intended to demonstrate the application of deep learning to medical image analysis.

---

## 🎯 Objectives

The primary objectives of this project are:

- Develop an automated brain tumour detection system using MRI images.
- Classify MRI scans into **Tumour** and **Non-Tumour** categories.
- Automatically learn discriminative visual features using CNNs.
- Investigate transfer learning using pretrained architectures.
- Reduce overfitting through augmentation and regularisation.
- Evaluate the model using clinically relevant classification metrics.
- Analyse model predictions using confusion matrices and ROC-AUC.
- Improve interpretability using Grad-CAM heatmaps.

---

## ✨ Key Features

- 🧠 **CNN-based MRI classification**
- 🔄 **Configurable model architectures**
  - Custom CNN
  - VGG16
  - ResNet50
- 🖼️ **224 × 224 image processing**
- 📈 **Data augmentation**
- ⚙️ **Adam optimisation**
- 🛑 **Early stopping**
- 📉 **Adaptive learning-rate scheduling**
- 💾 **Automatic model checkpointing**
- 📊 **Confusion matrix**
- 📋 **Classification report**
- 📈 **ROC curve and AUC**
- 🔥 **Grad-CAM explainability**
- 🎯 **Binary and multiclass-compatible pipeline**
- 🎲 **Reproducible training using fixed random seeds**

---

# 🏗️ System Architecture

```text
                         MRI Image
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Image Preprocessing  │
                 │                     │
                 │ • Resize 224×224    │
                 │ • Rescale [0,1]     │
                 │ • Augmentation      │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │  CNN Architecture   │
                 │                     │
                 │ ┌─────────────────┐ │
                 │ │ Custom CNN       │ │
                 │ │ VGG16            │ │
                 │ │ ResNet50         │ │
                 │ └─────────────────┘ │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Feature Extraction   │
                 │        +            │
                 │ Classification Head │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Tumour / Non-Tumour │
                 │     Prediction      │
                 └──────────┬──────────┘
                            │
              ┌─────────────┼──────────────┐
              ▼             ▼              ▼
          Metrics       ROC-AUC       Grad-CAM
              │             │              │
              ▼             ▼              ▼
        Classification   Model        Visual
           Report      Evaluation    Explanation
