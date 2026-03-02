# Heart-Disease-Prediction-ML 🫀

**Status:** Completed  
**Goal:** Build a binary classification model to predict the presence of heart disease while optimizing for Recall to minimize false negatives in a medical context.

## 📌 Overview
In healthcare diagnostics, missing a positive case (False Negative) is significantly more dangerous than a false alarm (False Positive). This project demonstrates the end-to-end machine learning workflow of predicting heart disease, with a specific focus on evaluating the model through the lens of patient safety (maximizing Recall/Sensitivity). 

## 📊 The Data
* **Source:** UCI Heart Disease Dataset (via Kaggle)
* **Size:** 1025 patients, 14 features
* **Features:** Includes patient demographics (age, sex) and clinical metrics (chest pain type, resting blood pressure, cholesterol, maximum heart rate).
* **Target:** `target` (0 = No Heart Disease, 1 = Heart Disease)

## 🛠️ Tech Stack
* **Language:** Python 3.13
* **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`
* **Environment:** VS Code, Jupyter Notebooks

## 🧠 Methodology
1. **Exploratory Data Analysis (EDA):** Verified dataset balance and mapped feature correlations using Seaborn heatmaps.
2. **Data Preprocessing:** Handled feature scaling using `StandardScaler` to ensure continuous variables (like cholesterol and blood pressure) were normalized for linear algorithms. Prevented data leakage by fitting the scaler strictly to the training data.
3. **Modeling:** Trained a baseline `LogisticRegression` model due to its high interpretability—a critical requirement for clinical environments. 
4. **Evaluation:** Evaluated performance using a Confusion Matrix, Classification Report, and ROC-AUC curve.

## 📈 Key Results
* **Recall for Heart Disease (Class 1):** [Insert your Recall score here, e.g., 0.88] 
* **Overall Accuracy:** [Insert Accuracy here, e.g., 0.85]
* **AUC Score:** [Insert AUC score from your chart, e.g., 0.91]

**Business Impact:** The model successfully identified [Insert %] of all actual heart disease cases in the unseen test set. By prioritizing Recall, this algorithm acts as a highly sensitive initial screening tool, ensuring at-risk patients are flagged for further medical review.

## 📂 Repository Structure
* `data/`: Contains the raw `heart.csv` dataset.
* `notebooks/`: Contains `01_heart_disease_model.ipynb` with full EDA, model training, and evaluation code.
* `requirements.txt`: List of dependencies for reproducibility.

## 🚀 How to Run
1. Clone the repository.
2. Create a virtual environment: `python -m venv venv`
3. Activate the environment and install dependencies: `pip install -r requirements.txt`
4. Open `notebooks/01_heart_disease_model.ipynb` and run the cells.