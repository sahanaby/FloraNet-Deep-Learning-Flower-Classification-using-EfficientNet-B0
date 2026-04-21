# 🌸 FloraNet — Deep Learning Flower Classification using EfficientNet-B0

---

## 📌 Project Overview

**FloraNet** is a deep learning-based image classification system that identifies different flower species using **transfer learning** with the EfficientNet-B0 architecture. The model is trained on the **Flowers102 dataset** and optimized using a **two-phase training strategy** to improve performance and accuracy.

This project demonstrates practical implementation of:

* Deep Learning
* Transfer Learning
* Computer Vision
* Model Fine-Tuning
* PyTorch Framework

---

## 🚀 Key Features

* Classifies **102 different flower species**
* Uses **EfficientNet-B0 pre-trained model**
* Two-phase training strategy
* Data augmentation for improved generalization
* GPU (CUDA) support
* Top-1 and Top-5 accuracy evaluation
* Automatic best model saving
* Training and prediction visualization

---

## 🧠 Model Architecture

**Base Model:** EfficientNet-B0 (Transfer Learning)

**Custom Layers Added:**

* Dropout layer (Regularization)
* Fully connected layer (512 neurons)
* ReLU activation function
* Final classification layer (102 classes)

---

## 🏗 Training Strategy

### Phase 1 — Feature Extraction

* Backbone layers are frozen
* Only classifier head is trained
* Faster convergence and stable learning

### Phase 2 — Fine-Tuning

* All layers are unfrozen
* Entire model is trained
* Improves overall accuracy and performance

---

## 📊 Dataset

**Dataset Name:** Flowers102 Dataset

**Number of Classes:** 102

**Data Splits:**

* Training Set
* Validation Set
* Test Set

---

## 🛠 Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib
* CUDA (GPU Acceleration)

---

## 📈 Model Evaluation Metrics

The model performance is evaluated using:

* Top-1 Accuracy
* Top-5 Accuracy
* Training Loss
* Validation Loss

The best-performing model is automatically saved during training.

---

## 📷 Output

The project generates:

* Training and validation accuracy graphs
* Loss curves visualization
* Sample prediction images
* Saved trained model file

---

## 🎯 Applications

* Flower species recognition
* Plant identification systems
* Agriculture automation
* Botanical research
* AI-powered plant detection apps

---

## 👩‍💻 Author

**Name:** Sahana
**Field:** AI & Data Science Student
**Interests:** Deep Learning, Computer Vision, NLP, Machine Learning

---

## ⭐ Future Improvements

* Deploy model using Streamlit or Flask
* Convert model to web application
* Add real-time image prediction
* Improve model accuracy with larger datasets
* Deploy to cloud platform

---

## 📌 License

This project is developed for educational and research purposes.
