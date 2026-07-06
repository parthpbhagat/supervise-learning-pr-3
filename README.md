# Risk Alert Classifier

An end-to-end Machine Learning project designed to classify banking customers into **Low-Risk** and **High-Risk** profiles. This early-warning risk alert system helps financial institutions minimize credit default rates and detect potential fraud.

---

## 📌 Project Overview & Pipeline

The project is structured sequentially across several Jupyter Notebooks (`PART B` to `PART H`), covering exploratory data analysis (EDA), data cleaning, class imbalance handling, model selection, hyperparameter evaluation, and business interpretation.

### 📁 Workspace Files & Structure

1. **`report.ipynb`**: Performs Exploratory Data Analysis (EDA) and generates an interactive HTML report using the **Sweetviz** library.
2. **`PART B: Dataset Understanding & Preparation`**: Handles data loading, stratified train-test splitting, categorical variable encoding, and missing value treatment using KNN Imputation.
3. **`PART C: Baseline Classification Model`**: Builds a baseline Logistic Regression model using one-hot encoding.
4. **`PART D: Handling Imbalanced Data`**: Explores techniques like Under-Sampling, Over-Sampling, SMOTE, and ADASYN to handle class imbalance.
5. **`PART E: ROC-AUC Curve`**: Evaluates model performance using Receiver Operating Characteristic (ROC) curves and Area Under the Curve (AUC) metrics.
6. **`PART F: Decision Tree vs Random Forest Model Comparison`**: Evaluates and compares advanced tree-based classifiers.
7. **`PART G: Model Evaluation & ROC Analysis`**: Synthesizes ROC-AUC curves for Logistic Regression, Decision Tree, and Random Forest models.
8. **`PART H: Final Analysis & Reporting`**: Summarizes the best models, evaluates business implications, and details the final recommendation.

---

## 📊 Dataset Profile

* **Total Records**: 4,600 customer profiles
* **Features**: 18 variables (Demographics, monthly income, credit score, credit utilization, missed payments, cash advance history, account tenure, etc.)
* **Target Variable**: `risk_status`
  * `0` - Low Risk (4,043 records, ~87.89%)
  * `1` - High Risk (557 records, ~12.11%)
* **Class Imbalance**: High (Requires advanced sampling techniques to prevent bias toward the majority class).

---

## 🛠️ Data Preprocessing & Cleaning

1. **Date Parsing**: Converted `last_transaction_date` into datetime and formatted as unix epoch seconds (`int64`) for machine learning models.
2. **Categorical Encoding**: Handled non-numeric columns (`gender`, `region`, `employment_type`) using `LabelEncoder` (and one-hot encoding `pd.get_dummies` in baseline checks).
3. **Imputation**: Solved missing values (like missing `credit_score` or `annual_income_inr`) using a **KNN Imputer (k=5)**, which estimates missing values based on the nearest neighbors.

---

## 🚀 Performance Metrics & Comparison

### Imbalance Handling Comparison (Logistic Regression)

| Method | Accuracy | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- | :--- |
| **Under-Sampling** | 87.83% | 49.75% | 90.09% | 64.10% |
| **Over-Sampling** | 87.50% | 49.02% | 90.09% | 63.49% |
| **SMOTE** | **94.02%** | **68.67%** | **92.79%** | **78.93%** |
| **ADASYN** | 88.48% | 51.28% | 90.09% | 65.36% |

* **SMOTE (Synthetic Minority Over-sampling Technique)** yielded the best balance between Precision and Recall.

### Model Evaluation & ROC Analysis (Unbalanced Training)

Evaluating models trained on the original dataset:

* **Logistic Regression (Label Encoded)**: AUC = `0.9519`, Accuracy = `96.74%`
* **Decision Tree**: AUC = `0.9185`, Accuracy = `97.28%`
* **Random Forest**: **AUC = 0.9999**, **Accuracy = 99.67%**

*Note: In `PART C` using One-Hot encoding, Logistic Regression achieved a baseline accuracy of `99.67%` and F1-Score of `98.63%`.*

---

## 💼 Business Interpretation & Recommendation

In a financial environment, classifying risk alerts comes with different operational and monetary costs depending on errors:

* **Type-I Error (False Positive)**: A safe (low-risk) customer is predicted as high-risk. 
  * *Business Impact*: Unnecessary credit lock/monitoring, increased operational checkups, and potential customer irritation.
* **Type-II Error (False Negative)**: A risky customer is predicted as low-risk.
  * *Business Impact*: High financial default loss, undetected fraud, and increased risk exposure.

**Final Recommendation**: The **Random Forest Classifier combined with SMOTE** is the best system solution. It achieves an outstanding **AUC-ROC of 0.9999** and keeps False Negatives to a minimum (highest Recall/F1-Score), protecting the business from credit risks.

---

## ⚙️ Installation & Usage

1. Clone or navigate to this workspace folder.
2. Install the required Python packages:
   ```bash
   pip install pandas numpy scikit-learn imbalanced-learn sweetviz openpyxl matplotlib
   ```
3. Run the EDA report script to generate the Sweetviz html file:
   ```python
   # Run cells inside report.ipynb
   ```
4. Step through the notebooks sequentially (`PART B` to `PART H`) in your Jupyter environment.
