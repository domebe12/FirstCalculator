# Stroke Prediction

Machine Learning project using `PublicHospitalDataset.csv` (public hospital, 5,110 patients, ~5 % with stroke).

- **New model:** Stacking (Logistic Regression + SVM + Random Forest, Logistic Regression meta-model)
- **New metric:** Positive Likelihood Ratio (LR+)
- Algorithms: Logistic Regression, SVM (RBF), Decision Tree, Stacking
- Hyperparameter optimization: Optuna (TPE), objective PR-AUC in cross-validation
- Imbalance: strategy comparison with Friedman + Wilcoxon (Holm) tests; `class_weight` wins

## Files
- `Stroke_Prediction_Project.ipynb`: notebook with all the work (already executed)
- `PublicHospitalDataset.csv`: dataset
- `Report_Stroke_Prediction.docx`: short report
- `Presentation_Stroke.pdf`: presentation (10 min)

## How to run
1. `pip install -r requirements.txt`
2. Put `PublicHospitalDataset.csv` next to the notebook.
3. Open and run `Stroke_Prediction_Project.ipynb` (Run All, ~7 min).
