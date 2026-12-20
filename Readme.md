# Risk Alert Classifier

An end-to-end machine learning project for a digital banking early-warning system that identifies high-risk customers (`risk_status`: `0` = Low Risk, `1` = High Risk) likely to default on payments or engage in fraudulent behavior.

## Repository Structure

```text
|---Readme.md
├── Risk_Alert_Classifier_Theoretical Aspect.pdf   
├── Risk_Alert_Classifier.ipynb                 
├── Risk_Alert_Classifier_Dataset.xlsx
└── project_requirements.txt
```

## Dataset

* **File:** `Risk_Alert_Classifier_Dataset_4600.xlsx` (sheet: `Risk_Alert_Classifier_Dataset_4`)
* **Size:** 4,600 records, 19 columns, 0 duplicate rows
* **Class Imbalance:** `risk_status = 0` (4,043 / 87.89%) vs. `risk_status = 1` (557 / 12.11%)
* **Missing Values:** Present in `credit_score` (216), `annual_income_inr` (166), `credit_utilization_ratio` (147), `employment_type` (144), `age` (140), `monthly_spend_inr` (129), and `region` (102).

## Project Structure & Workflow

All conceptual notes, preprocessing, modeling, tuning, and charts are contained in **`Risk_Alert_Classifier_Executed_Updated.ipynb`**:

* **Part A — Conceptual Overview:** Logistic Regression, accuracy limitations on imbalanced data, Type-I vs. Type-II errors, Precision/Recall/F1/TPR/FPR, AUC-ROC, and imbalance challenges.
* **Part B — Data Preparation & EDA:** Stratified 80/20 train-test split, leakage-safe multivariate `KNNImputer` (with mode + one-hot encoding for categoricals and scaling for numeric features), plus EDA charts (target balance, missingness, credit score by risk).
* **Part C — Baseline Model:** Logistic Regression evaluation with confusion matrix heatmap, classification report, and Type-I/Type-II error breakdown.
* **Part D — Handling Class Imbalance:** Comparison of Baseline, Random Under-Sampling, Random Over-Sampling, SMOTE, and ADASYN using Recall, F1-Score, and ROC-AUC charts.
* **Part E — Tree-Based Models:** Untuned Decision Tree vs. Random Forest with train/test overfitting analysis.
* **Part F — Hyperparameter Tuning:** `RandomizedSearchCV` for Decision Tree and Random Forest, followed by `GridSearchCV` fine-tuning on Random Forest (trained on SMOTE-balanced data).
* **Part G — Evaluation & Visualizations:** ROC curve comparison, Top-10 Random Forest feature importances, and Precision-Recall curve comparison code.
* **Part H — Recommendations:** Business trade-offs and next steps (probability calibration, cost-based threshold tuning, and drift monitoring).

## How to Run

1. Place `Risk_Alert_Classifier_Dataset_4600.xlsx` in the same directory as the notebook.
2. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl scikit-learn
   ```

3. Open `Risk_Alert_Classifier_Executed_Updated.ipynb` in Jupyter / VS Code / Colab and run cells in order.

## Notes & Caveats

* The executed outputs in the notebook show near-perfect/perfect scores on the test split (e.g., Logistic Regression baseline and ROC-AUC), which should be double-checked for potential target leakage or overly separable synthetic columns before deploying to production.
* In Part G, the final Precision-Recall plotting cell uses `precision_recall_curve` and `average_precision_score`; make sure they are imported from `sklearn.metrics` if re-executing that cell standalone.
