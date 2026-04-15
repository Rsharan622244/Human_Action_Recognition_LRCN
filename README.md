# 🎥 Human Activity Recognition (HAR) using Deep Learning

## 📌 Project Overview

This project focuses on recognizing human activities from video sequences using deep learning techniques. It leverages spatiotemporal learning to classify actions by analyzing sequences of frames.

We implemented and compared two powerful architectures:

* 🔹 ConvLSTM Model (captures spatial + temporal features)
* 🔹 LRCN Model (CNN + LSTM hybrid)

---

## 🎯 Objectives

* Detect human activities from videos
* Compare performance of ConvLSTM vs LRCN
* Reduce overfitting and improve generalization
* Build a scalable HAR system

---

## 🧠 Models Used

### 1️⃣ ConvLSTM

* Combines convolution and LSTM operations
* Learns spatial and temporal features together
* Suitable for video sequence prediction

### 2️⃣ LRCN (Long-term Recurrent Convolutional Network)

* CNN for feature extraction
* LSTM for sequence learning
* Efficient for activity recognition tasks

---

## 📂 Dataset

* The dataset consists of labeled video sequences of different human activities
* Each video is divided into frames and preprocessed before training

⚠️ Note: Dataset is not included in this repository due to size constraints

📊 Dataset
The model is trained using the UCF50 - Action Recognition Dataset : https://www.crcv.ucf.edu/data/UCF50.rar
Total Classes: 50
Format: Video (AVI)
Note: To run the notebook, download the dataset and place it in the /content/drive/MyDrive/UCF50 directory in the google drive

---

## ⚙️ Tech Stack

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn

---

## 🔄 Workflow

1. Video collection / dataset loading
2. Frame extraction from videos
3. Data preprocessing and normalization
4. Model building (ConvLSTM & LRCN)
5. Training and validation
6. Performance comparison
7. Prediction on new videos

---

## 📊 Results

* Both models successfully classify human activities
* ConvLSTM captures motion patterns effectively
* LRCN performs well with structured feature extraction
* Performance varies based on dataset size and tuning

---

## 🚀 How to Run

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Rsharan622244/Human_Action_Recognition_LRCN
cd Human_Action_Recognition_LRCN
```

### 2️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Run the notebook

```bash
jupyter notebook
```

Open the notebook and run all cells.

---

## 📁 Project Structure

```
├── HAR_Project.ipynb
├── requirements.txt
├── README.md
└── (dataset not included)
```

---

## ⚠️ Limitations

* Requires significant computational resources
* Performance depends heavily on dataset quality
* Not optimized for real-time deployment yet

---

## 🔮 Future Improvements

* Real-time activity detection
* Model optimization for edge devices
* Use of transformer-based video models
* Larger and more diverse datasets

---

## 👨‍💻 Author

**Rachuri Sharan**
4 th year(2025-26) B.Tech Student
NIT ANP

---

## ⭐ Acknowledgements

* TensorFlow & Keras documentation
* OpenCV community
* Research papers on HAR and deep learning

---

## 📌 Note

This project is developed for learning and research purposes. Feel free to fork and improve it!
