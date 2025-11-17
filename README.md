# Breast Cancer Recurrence Predictor 🎗️

![Class Distribution](class_distribution.png)
*Figure: The dataset shows a significant imbalance between no-recurrence and recurrence events, necessitating advanced sampling techniques.*

## 📖 Overview
This project aims to predict whether a patient will experience a recurrence of breast cancer based on various clinical and pathological factors. 

The primary challenge addressed in this analysis is **Class Imbalance**. The dataset contains significantly fewer instances of recurrence events compared to non-recurrence events. To address this, the project implements and compares various resampling techniques to improve model sensitivity.

## 📊 Dataset
The dataset contains 286 instances and includes the following clinical features:
- **Age**: Patient age range.
- **Menopause**: Menopausal status.
- **Tumor-size**: Diameter of the tumor.
- **Inv-nodes**: Number of involved lymph nodes.
- **Node-caps**: Presence of node caps.
- **Deg-malig**: Degree of malignancy (1-3).
- **Breast**: Left or Right.
- **Breast-quad**: Quadrant of the breast.
- **Irradiat**: History of irradiation.
- **Class (Target)**: `no-recurrence-events` vs `recurrence-events`.

## 🛠️ Methodology
The project follows a standard machine learning pipeline with a focus on data balancing:

1.  **Data Preprocessing**: Handling missing values and performing One-Hot Encoding on categorical variables.
2.  **Baseline Modeling**: Training a Logistic Regression model on the raw, imbalanced data.
3.  **Handling Imbalance**: Applying three distinct techniques to rebalance the training data:
    * **Random Under Sampler**: Reducing the majority class.
    * **SMOTE (Synthetic Minority Over-sampling Technique)**: Generating synthetic examples for the minority class.
    * **SMOTE Tomek**: A hybrid approach combining SMOTE with Tomek Links cleaning.
4.  **Evaluation**: Comparing Precision, Recall, and F1-Scores across all approaches.

## 📈 Results
The notebook provides classification reports for each technique. By using sampling methods like SMOTE, the model attempts to improve the recall for the minority class (recurrence events), ensuring that potential recurrence cases are not missed by the classifier.

## 💻 Technologies Used
* Python
* Pandas & NumPy
* Seaborn & Matplotlib (Visualization)
* Scikit-learn (Modeling)
* Imbalanced-learn (`imblearn`)

## ⚙️ How to Run
1.  Clone the repository.
2.  Install dependencies:
    ```bash
    pip install pandas seaborn scikit-learn imbalanced-learn
    ```
3.  Run the Jupyter Notebook:
    ```bash
    jupyter notebook "Breast Cancer Recurrence Predictor.ipynb"
    ```

## 🔗 Credits
Dataset Source: 
Zwitter, Matjaz and Soklic, Milan. (1988). Breast Cancer. UCI Machine Learning Repository. https://doi.org/10.24432/C51P4M.
