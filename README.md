To access the research paper, follow this link --> https://jhss.scholasticahq.com/article/122214-a-custom-convolutional-neural-network-to-streamline-oral-disease-detection-and-screening 

Dataset acquired from Kaggle's public oral disease dataset

# Oral Disease Detection using Deep Learning

> **An end-to-end medical imaging ML project** focused on automated detection of oral diseases from images, emphasizing model design, training pipelines, and real-world applicability.

This repository implements a **deep learning–based oral disease detection system** trained on labeled oral cavity images. The project explores the full ML lifecycle — from data preprocessing and model architecture selection to training, evaluation, and inference — with a strong focus on **applied computer vision for healthcare**.

---

## 🎯 Project Motivation

Oral diseases are often underdiagnosed due to limited access to specialists and delayed screening. Early detection using computer vision can:

* assist clinicians in preliminary screening
* reduce diagnostic latency
* improve access to care in low-resource settings

This project investigates:

> **Can convolutional neural networks reliably learn visual markers of oral disease from clinical images, and how do architectural and training choices affect performance?**

---

## 🧠 Technical Overview

* Supervised image classification using CNNs
* Binary / multi-class oral disease detection (depending on dataset labels)
* Trained and evaluated using PyTorch / TensorFlow-style workflows
* Emphasis on clean data pipelines and reproducibility

The notebook reflects an applied ML workflow similar to what’s expected in **production ML and applied research environments**.

---

## 🏗️ System Pipeline

```
Oral Image Dataset
        ↓
Image Preprocessing & Augmentation
        ↓
CNN Model Architecture
        ↓
Training & Optimization
        ↓
Validation & Evaluation
        ↓
Disease Prediction
```

---

## 📁 Repository Structure

```
.
├── model-1.ipynb            # Model definition, training, and evaluation
├── data/                    # Dataset (not included)
├── requirements.txt
└── README.md
```

The project is notebook-driven to allow rapid experimentation and visualization, mirroring many research and prototyping workflows.

---

## 🔍 Model Details

* Convolutional neural network with learned spatial feature extraction
* ReLU-based non-linearities
* Softmax / sigmoid output layer for disease classification
* Cross-entropy–based loss optimization

The architecture was selected to balance **performance, interpretability, and training efficiency**.

---

## 📊 Training & Evaluation

* Dataset split into training and validation sets
* Model trained over multiple epochs
* Performance monitored via accuracy and loss curves
* Evaluation performed on held-out data

This setup reflects standard practices in **medical imaging ML pipelines**.

---

## 🧪 Key Takeaways

* CNNs can learn discriminative visual patterns relevant to oral disease detection
* Data quality and preprocessing significantly impact model performance
* Even relatively compact architectures can achieve strong results with proper tuning

---

## 🛠️ Tech Stack

* Python
* Deep Learning Framework (TensorFlow / PyTorch)
* NumPy
* Matplotlib
* Jupyter Notebook

---

## 📈 Future Improvements

* Expand to multi-class disease classification
* Incorporate transfer learning (ResNet, EfficientNet)
* Add Grad-CAM / saliency maps for explainability
* Perform cross-dataset generalization testing
* Deploy as a lightweight screening API

---

## ⚠️ Disclaimer

This project is for **educational and research purposes only** and is not intended for clinical diagnosis.

---

## 📌 Author Note

This project was built to demonstrate **applied deep learning, computer vision, and end-to-end ML system design**, with particular interest in healthcare applications.

---

## 📜 License

MIT License

