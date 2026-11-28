# CodeAlpha_DiseasePrediction
## Project Overview
A machine learning classification system designed to predict breast cancer diagnosis (Malignant vs. Benign) from diagnostic cell nuclei measurements.

## Dataset
* **Source:** Breast Cancer Wisconsin (Diagnostic) Dataset (569 patient records, 30 numerical features)
* **Preprocessing:** Removed non-predictive columns (`id`, `Unnamed: 32`), encoded target labels (`M` = 1, `B` = 0), performed an 80/20 train-test split, and standardized features using `StandardScaler`

## Models Compared & Evaluation Metrics
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Support Vector Machine (SVM)** | **98.25%** | **1.0000** | 0.9535 | **0.9762** | **0.9974** |
| **Logistic Regression** | 97.37% | 0.9762 | 0.9535 | 0.9647 | 0.9974 |
| **Random Forest** | 96.49% | 0.9756 | 0.9302 | 0.9524 | 0.9953 |

## Conclusion
* **Support Vector Machine (SVM)** achieved the highest overall test accuracy (**98.25%**) and precision (**100%**).
* Saved serialized model artifact as `disease_prediction_model.pkl`.
