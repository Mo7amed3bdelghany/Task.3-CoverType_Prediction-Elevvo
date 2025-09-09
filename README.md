# 🌲 Covertype Prediction — Random Forest vs XGBoost

Predicting forest cover types (7 classes) from cartographic and environmental features using the classic UCI Covertype dataset.
We train and compare Random Forest and XGBoost, then report the best model.

Result (best model): ✅ Accuracy = 98.82%

## 📦 Dataset

- Source: UCI Machine Learning Repository — Covertype

- Samples: 581,012 Features: 54 (10 continuous + 44 binary) Task: Multiclass (7 classes)

- You can fetch the data in two ways:

  1. Via ucimlrepo (recommended, ID=31)

  2. Manual CSV (place in data/)

```python
# Option 1: fetch programmatically
from ucimlrepo import fetch_ucirepo
cov = fetch_ucirepo(id=31)
X = cov.data.features
y = cov.data.targets.squeeze()  # 'Cover_Type'
```
You can follow the steps from this notebook on Colab: [ucimlrepo.ipynb](https://colab.research.google.com/drive/1MjA7Euhc8x8RDOMEz_-Fj4FjkrnHX8o6?usp=sharing)

## 🔎 Workflow

1. Load data (via ucimlrepo or CSV).

2. Train/val/test split (e.g., stratified).
3. Preprocessing

   - Optional: standardize continuous features.

   - Keep binary indicators as-is.

4. Modeling

   - RandomForestClassifier

   - XGBClassifier (XGBoost)

   - Hyperparameter tuning (Grid/Random/Bayesian/Optuna).

5. Evaluation

   - Accuracy, macro F1, confusion matrix, classification report.


6. Model selection

   - Pick the best by validation score → test set report.



## 🧠 Why XGBoost performed best here

- Handles nonlinear interactions and high-cardinality signals well.

- Effective regularization (depth, subsample, colsample, learning rate).

- Robust to mixed binary/continuous features typical of Covertype.

## 🙌 Acknowledgements

- UCI Machine Learning Repository — Covertype dataset.

- XGBoost and scikit-learn teams & contributors.


### 📫 Contact

If you find this useful, give the repo a ⭐ and feel free to open an issue or PR!