# PRODIGY_ML_03 — Cats vs Dogs Image Classification using SVM

## 📌 Overview

This project is part of the Machine Learning Internship at **[Prodigy Infotech](https://prodigyinfotech.dev?utm_source=chatgpt.com)**.

The objective of this task is to build an **Image Classification Model** using **Support Vector Machine (SVM)** to classify images of:

* Cats 🐱
* Dogs 🐶

The project uses image preprocessing, PCA dimensionality reduction, and an SVM classifier to achieve accurate predictions.

---

## 🚀 Features

* Image loading and preprocessing
* Automatic image resizing
* Grayscale feature extraction
* Dimensionality reduction using PCA
* SVM classification with RBF kernel
* Confusion Matrix visualization
* Accuracy and classification report
* Sample prediction visualization

---

## 🛠️ Technologies Used

* Python
* NumPy
* Matplotlib
* Scikit-learn
* OpenCV / Pillow

---

## 📂 Dataset

Dataset used: Dogs vs Cats Dataset

Download from Kaggle:
[Dogs vs Cats Dataset](https://www.kaggle.com/c/dogs-vs-cats/data?utm_source=chatgpt.com)

After downloading:

1. Extract `train.zip`
2. Place the extracted `train` folder in the project directory

Dataset structure:

```plaintext id="xtu4l5"
train/
 ├── cat.0.jpg
 ├── cat.1.jpg
 ├── ...
 ├── dog.0.jpg
 ├── dog.1.jpg
 └── ...
```

---

## ▶️ How to Run

### 1. Clone Repository

```bash id="9n4g6h"
git clone <your-github-repo-link>
cd <repo-folder>
```

### 2. Install Required Libraries

```bash id="7g0nhx"
pip install numpy matplotlib scikit-learn opencv-python pillow
```

### 3. Run the Project

```bash id="l3h0ja"
python task3.py
```

---

## ⚙️ Workflow

1. Load cat and dog images
2. Resize images to fixed dimensions
3. Convert images to grayscale
4. Flatten image pixels into feature vectors
5. Apply PCA for dimensionality reduction
6. Train SVM classifier
7. Evaluate model performance
8. Visualize predictions and confusion matrix

---

## 📊 Output

The project generates:

* Confusion Matrix
* PCA Variance Explained Graph
* Sample Predictions Grid

Generated files:

* `task03_results.png`
* `task03_sample_preds.png`

---

## 📈 Machine Learning Concepts Used

* Image Classification
* Support Vector Machine (SVM)
* Principal Component Analysis (PCA)
* Feature Extraction
* Supervised Learning

---

## 🎯 Model Performance

The model evaluates:

* Accuracy Score
* Precision
* Recall
* F1-Score

using Scikit-learn classification metrics.

---

## 📚 Learning Outcomes

Through this project, I learned:

* How image classification works
* Image preprocessing techniques
* PCA dimensionality reduction
* SVM model training and evaluation
* Visualization of ML model results

---

## 🙌 Acknowledgement

This project was completed as part of the Machine Learning Internship at **[Prodigy Infotech](https://prodigyinfotech.dev?utm_source=chatgpt.com)**.

---

## 📎 Project File

Python implementation file: 
