# 🕵️‍♂️ Indonesian Hoax News Detection

This repository contains a *Machine Learning* project based on *Natural Language Processing* (NLP) to classify Indonesian news text into valid news (facts) or hoaxes (misinformation). 

This project was built as a *Data Science* exploration to handle highly imbalanced text datasets and compare the performance of various classification algorithms.

## 📂 Dataset Description
The dataset used is a combination of two sources: news articles from **Kompas.com** (valid class) and **TurnBackHoax.id** (hoax class).
* **Total Data:** 16,130 rows of text
* **Class Distribution:** Highly imbalanced, with the ratio of hoax news being significantly larger than valid news.
* **Files:** `data_kompas.xlsx` and `data_turnbackhoax.xlsx`

## ⚙️ Methodology
1. **Text Preprocessing:** Removing null values and standardizing data types.
2. **Feature Extraction:** Utilizing **TF-IDF (Term Frequency-Inverse Document Frequency)** with `max_features=5000` to convert text into numerical vector matrices.
3. **Handling Imbalanced Data:** Implementing the `class_weight='balanced'` parameter across algorithms to automatically apply penalties/weights to prevent bias toward the majority class.

## 🚀 Algorithm Comparison & Evaluation Results
This experiment evaluates 4 *Machine Learning* algorithms. The testing results on 3,226 test data rows show outstanding performance:

| Algorithm | `class_weight` Parameter | Accuracy | Training Time |
| :--- | :---: | :---: | :---: |
| **Multinomial Naive Bayes** | Not Supported | 97.58% | **0.0105 seconds** |
| **Logistic Regression** | *Balanced* | 97.58% | Fast |
| **LinearSVC (SVM)** | *Balanced* | 99.38% | 0.1945 seconds |
| **Random Forest** | *Balanced* | **99.41%** | 2.2245 seconds |

**Conclusion:** Although *Random Forest* achieved the highest accuracy, the **LinearSVC (SVM)** and **Logistic Regression** models are considered the most efficient and optimal for implementation. They provide an excellent trade-off between near-perfect accuracy (>97%) and extremely lightweight computational time.

## 💻 How to Use
If you want to run this project locally:
1. Clone this repository: `git clone https://github.com/Krisna91/hoax-detection-project.git`
2. Ensure the Jupyter Notebook file (`project-NLP-detection.ipynb`) and the Excel files are located in the same directory/folder.
3. Run the cells sequentially using Jupyter Notebook or Visual Studio Code.

---
**Created by:**
Krisna Dwipayana | Data Enthusiast & IT Student (Universitas Bina Sarana Informatika)
