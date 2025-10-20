# Pulsar Star Classification using SVM

## Project Overview

Pulsars are a rare type of neutron star that are of considerable scientific interest. The goal of this project is to use machine learning to automatically and accurately classify pulsar candidates from observational data. This is treated as a binary classification problem, and this project implements a Support Vector Machine (SVM) to build a robust classifier.

---

## Dataset

The dataset contains 8 continuous predictor variables and a single binary target variable. The features are derived from integrated radio signal profiles and DM-SNR curves.

**Key Features:**
* Mean of the integrated profile
* Standard deviation of the integrated profile
* Excess kurtosis of the integrated profile
* Skewness of the integrated profile
* Mean of the DM-SNR curve
* Standard deviation of the DM-SNR curve
* Excess kurtosis of the DM-SNR curve
* Skewness of the DM-SNR curve
* **Target Variable:** `target_class` (1 for pulsar, 0 for non-pulsar)

---

## Project Workflow & Expected Output

1.  **Data Preprocessing:**
    * Loaded the dataset and performed an initial analysis.
    * **Treated missing values** to ensure the dataset is complete and ready for modeling.

2.  **Feature Scaling and Outlier Handling:**
    * **Standardized** the features to bring them onto a common scale, which is a crucial step for SVMs to perform effectively.
    * Identified and **handled outliers** that could negatively impact the model's performance.

3.  **Model Building and Tuning:**
    * Implemented a **Support Vector Machine (SVM)** classifier to distinguish between pulsars and non-pulsars.
    * **Tuned the model's hyperparameters** (such as `C` and `gamma`) to increase the efficiency and predictive accuracy of the classifier.

4.  **Model Evaluation:**
    * Evaluated the final model's performance using standard classification metrics like Accuracy, Precision, Recall, and the F1-score.

---

## Tools and Libraries

* **Python**
* **Pandas & NumPy** for data manipulation.
* **Matplotlib & Seaborn** for data visualization.
* **Scikit-learn** for feature scaling, model building (SVM), and evaluation.
* **Jupyter Notebook** for interactive development.