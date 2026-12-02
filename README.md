# Human Activity Recognition Using Machine Learning

## 📌 Project Overview

Human Activity Recognition (HAR) is a Machine Learning project that identifies and classifies human physical activities using smartphone sensor data collected through accelerometer and gyroscope sensors.

The project classifies six different human activities:
- WALKING
- WALKING_UPSTAIRS
- WALKING_DOWNSTAIRS
- SITTING
- STANDING
- LAYING

Multiple Machine Learning algorithms are implemented and evaluated to compare their performance in activity classification.

## 🎯 Objectives

- Build a machine learning model for human activity classification.
- Analyze smartphone sensor data.
- Implement and compare multiple classification algorithms.
- Evaluate model performance using different evaluation metrics.

## 📂 Dataset

The project uses the **UCI Human Activity Recognition Using Smartphones Dataset**.

The dataset contains sensor measurements collected from 30 volunteers performing six different physical activities.

**Dataset Features:**
- Accelerometer and gyroscope sensor measurements.
- 561 engineered features.
- Six activity classes.
- Training and testing datasets.

**Dataset Download (Google Drive):**
 Train.csv = https://drive.google.com/file/d/1IuKLZ5bTWZQrIDbP7550b3ju3hiXioPj/view?usp=drive_link

Test.csv = https://drive.google.com/file/d/1c8KESKy1lWlgO3_LnnkxVSmF31AouKpT/view?usp=drive_link


## 🤖 Machine Learning Algorithms Used

The following algorithms are implemented in this project:

1. Logistic Regression
2. Random Forest Classifier
3. Support Vector Machine (SVM)
4. Gaussian Naive Bayes

## ⚙️ Project Workflow

1. Dataset Loading
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Analysis
5. Model Training
6. Activity Prediction
7. Model Evaluation and Comparison

## 📊 Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 📁 Project Structure

```text
Human-Activity-Recognition/
│
├── HAR_Project.ipynb
├── README.md
└── dataset/
    ├── train.csv
    └── test.csv
```

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/your-username/Human-Activity-Recognition.git
```

2. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

3. Open the notebook using Jupyter Notebook or Google Colab.

4. Download the dataset from the Google Drive link provided above.

5. Update the dataset path in the notebook if required.

6. Run all the cells to train and evaluate the models.

## 🌍 Real-World Applications

- Fitness and activity tracking.
- Healthcare monitoring.
- Elderly activity monitoring.
- Rehabilitation systems.
- Smart wearable devices.

## 👨‍💻 Project Information

**Project Name:** Human Activity Recognition Using Machine Learning

**Domain:** Artificial Intelligence & Machine Learning

**Language:** Python

**Platform:** Google Colab

---

⭐ If you find this project useful, consider giving this repository a star!
